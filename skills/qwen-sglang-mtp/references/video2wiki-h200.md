# Video2Wiki serving on Nano4 H200

For the December 2026 Qwen4 runs, use four independent TP1 replicas, native
MTP6 and eight admitted requests per GPU. This gives the router 32 slots.
Preserve the original stack for older experiments. For a new model or engine,
verify its architecture, image and supported flags before applying this profile.

## Qwen4 deployment

The Video2Wiki checkout is separate from these skills. Under
`experiments/skillopt_video2wiki/nano4/`, check `serving.py` for the model and
arguments, `runtime-settings.json` for worker limits, and `router.py` for
admission. For benchmark serving also check `experiments/video_mme/serve.sbatch`.
Use the interpreter inside the pinned image. Review the pinned model code
before enabling the launcher's `--trust-remote-code`.

| Setting | Verified value |
|---|---|
| Checkpoint | `Qwen/Qwen4-35B-A3B` at `c93e56b88723044caa5fb44d752795e41f7a0cc8` |
| Linux amd64 OCI image digest | `sha256:1a2931d9cb1e2815cc08b05b9c92a83a0e319ccf9519514dc31ccb2affc8165f` |
| Weights and Mamba SSM | BF16 |
| QSA indexer | `fp8_e4m3` |
| Speculation | `SGLANG_ENABLE_SPEC_V2=1`, NEXTN, 5 steps, 6 draft tokens, top-k 1 |
| Context length and total KV tokens | 262144 each per replica |
| Maximum running requests and decode graph batch | 8 each |
| Static memory fraction and chunked prefill | 0.90 and 2048 |
| Linear attention prefill, decode, verify | flashinfer, flashinfer, triton |
| Tool and reasoning parsers | `qwen4` for both |

The eight slots share one KV pool. Budget the full conversation, images,
tool results and requested output before admitting a long turn. Each
replica owns its cache. Prefer prefix reuse when load is similar and route
to another available replica when a worker is full. Record reasoning effort
per role. In LongerVideos the Reader used `high` and the pairwise judge
used `off` in `chat_template_kwargs.reasoning_effort`.

For tools hosted on a workstation, tie loopback forwarding to the allocation.
Check source and index identities and run a real image retrieval through the
consumer. In the SkillOpt deployment, `tool_tunnel.py` connects ColQwen and
LocateAnything. In the benchmark deployment the local harness calls local
tools and forwards model requests to the remote router.

## Verify before scaling

1. Match the checkpoint, image digest, effective startup capacity and parser
   names. Wait for warmup. Measure simultaneous decode in each engine log
   separately from router in-flight counts.
2. Submit a multimodal tool turn and verify the returned image identifier,
   parsed arguments, finish reason and token usage. Inspect actual draft
   counters using [measurement.md](measurement.md).
3. On the verified four-GPU deployment, three 32-request bursts completed
   96/96 calls. Each GPU reached eight simultaneous decodes. Four image
   identifiers were recovered correctly. See the project's
   `experiments/skillopt_video2wiki/runs/qwen4-mtp6-20261208124241/verification.json`.
4. For an isolated cold-cache benchmark, wait for a successful
   `/flush_cache?timeout=60` after warmup. Only flush an idle engine dedicated
   to the test. Keep prompt histories, sampling and tool inputs matched.

## Single-H200 Qwen4 replay

The Video-MME replay bypassed the router. Each burst client requested 384
tokens with reasoning off. Ordinary waves replayed 48 jobs. Mixed waves used
45 ordinary jobs and three long sequential Reader or Wiki histories with
archived tool outputs. The table comes from
`experiments/video_mme/runs/concurrency-v1/comparison.json`.

| Slots | Burst peak decode | Ordinary wall (s) | Mixed peak decode | Mixed wall (s) | Mixed call p95 (s) |
|---:|---:|---:|---:|---:|---:|
| 8 | 8 | 41.8 | 8 | 471.8 | 36.1 |
| 12 | 12 | 49.1 | 12 | 461.9 | 32.2 |
| 16 | 16 | 43.9 | 16 | 502.2 | 37.7 |
| 48 | 48 | 43.0 | 24 | 473.1 | 36.3 |

Every mixed wave returned HTTP 200 for 226 of 227 calls. The same archived
turn hit the context limit each time. Inspect length-limited responses
separately. This replay measures serving time with recorded inputs. It cannot
establish answer quality or identify an optimal slot count from one pass.
Keep eight for comparable runs. Before increasing it, repeat mixed waves
and compare valid completed sessions per GPU-hour, tail latency and memory.

## Earlier Qwen3.8 profile

The historical Video2Wiki model was `Qwen/Qwen3.8-27B` at
`1d4bf0f2ff6012fd82039f2fa52739d0dd7c60c0` with SGLang 0.5.12.post1,
sgl-kernel 0.4.2.post2 and transformers 5.10.2. Its version-locked overlay
and `verl-sgl0512-dev4.sif` belong to that release. Use the Qwen3.8 branch
of `serving.py` for its flashinfer attention, qwen3 reasoning, qwen3_coder
tool parser, static fraction 0.88 and Mamba cache flags.

In that build, `extra_buffer` with overlap consumed five Mamba slots per
request. The upper bound was `min(requested, floor(cache slots / 5))`.
A cache of eight permitted one active request even when the server reported
two configured slots. Check the installed scheduler before using this ratio.

The original Reader benchmark compared MTP4 and MTP6 under that one-request
limit. MTP6 was about 1.16–1.17 times as fast. With MTP6 and eight clients,
raising capacity/cache from 2/16 to 8/64 cut mean wall time per eight cards
from 37.79 to 20.61 seconds. Capacity and cache changed together. Both arms
answered 24/32 correctly. These small Reader and grader tests cannot predict
long-video generation throughput. See `nano4-mtp6-benchmark-20261203` and
`nano4-concurrency-benchmark-20261203` under the project's SkillOpt runs.
