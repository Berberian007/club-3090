# Agent-Venus-35BA3B on `vllm-qwen4`: overlays for DFlash-2 on two cards

The overlays of `vllm/agent-venus-35ba3b-dual` (`../compose/dual/mxfp4-fp8ple/dflash2-fp8.yml`), recorded in
`scripts/lib/profiles/patches.yml`. Every `.py` here is a WHOLE-FILE copy of a file in the image
`vllm/vllm-openai@sha256:63a160daa7b2c7eac713d2097c6d84d52d4ccf9a935788acdd610a563d39d286`, changed and mounted
read-only over the original. **They are tied to that digest:** on any other image they would silently replace
newer code. Re-derive them on a re-pin (each `.diff` applies to the stock file with `patch -p1 --fuzz=0`).

| File | Mounted over | What changed |
|---|---|---|
| `dflash2/model.py` | `vllm/models/qwen4_exp/nvidia/model.py` | the Qwen4 target taps the hidden states a DFlash drafter reads (`qwen4_dflash2_taps.diff`) |
| `dflash2/config.py` | `vllm/model_executor/models/config.py` | `dflash` added to the Qwen4Exp speculative-method whitelist (same diff) |
| `routed-experts/routed_experts.py` | `vllm/model_executor/layers/fused_moe/routed_experts.py` | stock file plus a loader rename for MXFP4 stacked experts (`routed_experts.diff`) |
| `config.routedexperts.json` | the checkpoint's `config.json` | two edits to the published config (IteraCompute/Agent-Venus-35BA3B-MXFP4 @f7dc2078): quantization target `FusedMoE` -> `RoutedExperts`, and `re:.*mtp\..*` added to `ignore` |

Each was needed to boot:

- Without the target rename the experts load unquantized and the cards run out of memory.
- Without the extra `ignore` the BF16 MTP head does not load.
- Without the loader rename the MXFP4 expert weights are not found.
- Without the two DFlash-2 files the image refuses `dflash` for Qwen4.

The downloaded weights are not modified.

## Provenance and licence

- `dflash2/`: derived from the diff in `tonyd2wild/Qwen4-35B-A3B-RTX3090` @`f096eab` (Apache-2.0). Changed lines are
  tagged `[t2w-dflash-taps]`.
- `routed-experts/`: the rename is ported from vLLM 0.36.
- The patched files are part of vLLM, Copyright contributors to the vLLM project, Apache License 2.0.

The compose also mounts the shared `club3090-w8` overlay from `models/qwen4-35b-a3b/vllm-qwen4/patches/club3090-w8/`
(`patches.yml` `vllm-qwen4-club3090-w8`, same pinned image digest: int8 per-channel LM head / hyper-connections /
shared experts + pinned host input embedding). None of the DFlash or routed-experts files collide with it.
