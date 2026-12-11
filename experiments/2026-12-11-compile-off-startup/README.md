# Compile-off startup recovery

Hypothesis: DeepSeek-V4.1-Flash-1017 is stalling during engine initialization while vLLM compilation is enabled, despite the model reporting that torch.compile is unsupported. Setting the compilation mode to `NONE` should bypass torch.compile initialization while preserving the existing CUDA Graph configuration.

Changed variable: `--compilation-config.mode`, set to `NONE`. The candidate keeps `cudagraph_mode`, `custom_ops`, and capture sizes unchanged.

Purpose: recover API readiness, not claim a performance improvement.

Acceptance: all three ranks start on the same candidate profile; logs show compilation disabled; `/health` returns HTTP 200 and `/v1/models` lists both model names. If this boot does not become ready or logs show a new failure, retain the failure receipts and restore the promoted profile.

Base and image identity are in `base.json`; `candidate.json` is the one-variable overlay.
