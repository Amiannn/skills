---
name: qwen-sglang-mtp
description: Configure and benchmark Qwen native MTP2/MTP4/MTP6 with SGLang. Use for Qwen4 or Qwen3.8 serving, H200 concurrency, context and memory limits, acceptance telemetry, and Uni-Agent/verl rollouts.
---

# Qwen + SGLang native MTP

Reuse the verified local MTP path without treating its parameters as universal
Qwen defaults. This skill configures inference acceleration, not RL optimization.

## Required routing

- For Qwen4 on H200, Video2Wiki, MTP6 or a Mamba cache bottleneck, read
  [Video2Wiki serving and replay](references/video2wiki-h200.md).
- For Book Agent or Uni-Agent reproduction, read
  [the historical verified stack](references/verified-stack.md).
- For performance comparisons, scaling, completion audits, or a slowdown read
  [measurement.md](references/measurement.md).
- For Nano4 login/allocation use `nano4-workflow` if available. On other hardware
  follow the site's existing allocation workflow, not Nano4-specific defaults.

## Workflow

1. Identify the exact checkpoint/revision, architecture, SGLang version, container,
   and harness. The reference Qwen/Qwen3.8-27B model ID comes from local logs;
   verify its availability and native MTP support for a new setup. Do not replace
   the user's requested model or assume every Qwen checkpoint has an MTP head.
2. Reproduce the pinned setup when asked to reproduce prior runs. For a new stack,
   inspect installed `sglang.launch_server --help`, model configuration, and
   official version-specific docs. NEXTN/MTP flags and scheduler constraints
   can change. Separate native MTP from methods needing a separate draft model.
3. Prefer existing library features and the project's launcher. Keep patches
   narrowly version-locked; require `git apply --check` or an already-applied
   reverse check. Do not upgrade a shared environment to make a patch apply.
4. Check client workers, router admission, resolved engine capacity and actual
   simultaneous decode separately. Compare ordinary calls and long sequential
   sessions. Video2Wiki uses eight slots per H200. Higher burst concurrency
   did not consistently shorten the mixed workload.
5. Preserve task prompt, tools, reward, sampling, model precision, and context
   policy for a decoding comparison. Treat context protocol headroom as accounting,
   not permission to silently shorten the user's reading task.
6. Verify a complete model and tool round trip, finish reasons, token usage
   and MTP counters. For training rollouts also check token IDs, masks and
   logprobs. Report any missing telemetry.
7. Start with a scoped smoke for an unverified configuration. Expand only to the
   authorized batch. Preserve failing traces and report the failed fraction.
   Do not infer that acceptance rate or speculative speedup improves KG quality.

## Read-only artifact audit

Run `python scripts/summarize_run.py /path/to/downloaded/run` relative to this
skill directory. It summarizes saved Book Agent terminal states, rewards,
tool usage, and declared benchmark metrics without changing files, authenticating,
starting GPUs, or claiming a full semantic/token-alignment validation.

The project has a stricter validator and reporter; see measurement.md. Hand off
effective MTP settings, workload/concurrency, completion count, tokens/s, GPU-hour
denominator, memory headroom, and any telemetry or inference/train mismatch.
