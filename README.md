# radiance-patches

Apache-2.0 patch series for [StillDeadcode/radiance](https://codeberg.org/StillDeadcode/radiance) tuned for **AMD RDNA4 (`gfx1201`, RX 9070 16 GB, 245 W cap)** + Ryzen 7 9700X + 64 GB DDR5 on Ubuntu 26.04.1 (ROCm/HIP, `llama-swap`).

## Upstream Status (`v2.12.0` / `45bdf760b6`)

Two of the original three Pareto items landed upstream in `v2.12.0` and require no patch:
- **4-bit attention KV cache:** Upstream via `kv-cache-dtype: i4r` (5.70 KiB/tok; 311K tokens in 1.96 GiB VRAM on Qwen4-35B-A3B).
- **Persistent NVMe prefix + DeltaNet checkpoint cache:** Upstream via `prefix-cache-save: <path>.pcs` (0.5 s reload of 76.6K tokens + 20 DeltaNet snapshots on `SIGTERM` restart).

## Included Patches

### `patches/v2.12.0/0001-sched-add-hybrid-agree-hybrid-depth-and-cross-sessio.patch`
Extends `--draft-hybrid` (DFlash2 + prompt lookup) with:
- `--draft-hybrid-agree N` (`0..64`, default `0`): Requires the first `N` lookup tokens to match the draft head before replacing it.
- `--draft-hybrid-depth N` (`0..64`, default `0`): Sets the lookup draft cap when hybrid wins (clamped to `--num-speculative-tokens` / `verify_rows_ - 1` so GBNF tool-call grammars never overflow).
- `--draft-hybrid-corpus-tokens N` (`0..4194304`, default `0`): Lightweight O(1) cross-session suffix ring buffer ingested once per finished request, feeding `--draft-hybrid` when in-prompt lookup misses.
- `--draft-hybrid-corpus-file PATH`: Optional mode-`0600` binary persistence across restarts (`SIGTERM` / `llama-swap` swaps).

## Apply & Build

```bash
cd ~/code/radiance-main
git checkout -b tmasabari/rdna4-patches 45bdf760b6
git am ~/code/radiance-patches/patches/v2.12.0/0001-sched-add-hybrid-agree-hybrid-depth-and-cross-sessio.patch

ninja -C build radiance
ctest --test-dir build -R "^(config_test|sched_test)$" --output-on-failure
```

## Recommended `radiance.yaml` Delta (`qwen4-35b-a3b-iq3r-s-v4-df2-1215.rad`)

```yaml
kv-cache-dtype: i4r
prefix-resume: nearest
prefix-cache-save: /home/tmasabari/.cache/radiance/qwen4-35b.pcs
checkpoint-draft-window: true
draft-hybrid: on
draft-hybrid-match: 8
draft-hybrid-agree: 1
draft-hybrid-depth: 7
draft-hybrid-corpus-tokens: 262144
draft-hybrid-corpus-file: /home/tmasabari/.cache/radiance/qwen4-35b-corpus.bin
```

Validate before serving:
```bash
./build/bin/radiance --config ./radiance.yaml --check
```

## Verified RX 9070 Benchmarks (`v2.12.0` + Patch 0001, Tool-Calling Agent Workload)

| Scenario | Cold Corpus | Warm / Reloaded Corpus (`1.1M` `.bin`) |
|---|---|---|
| Opening turn (15,243 prompt, 4,096 cached) | 147.64 t/s | **198.19 t/s (+34.2%)** |
| Second turn (17,335 prompt, 15,232 cached) | 175.77 t/s | **221.30 t/s (+25.9%)** |
| Long generation (26K–33.5K output) | 303.19 t/s | **294.97 t/s** |
| Peak repetitive copy decode | — | **328.86–430.60 t/s** |
| Cold/delta prefill (26K–33K uncached) | 8,893.13 t/s | **9,005.49 t/s** |

## License

Apache-2.0 (matching upstream `StillDeadcode/radiance`).
