# Slai Model Lab

**Can you keep using a model while you train it on your own hardware?**

Slai Model Lab is a closed-source research project that accompanies [Slai Agent Runtime](https://github.com/huong8373tt-beep). We study local training, live interaction, and evaluation on consumer hardware. This repository records experiments, engineering milestones, and research directions.

## Current context

Slai Agent Runtime currently uses capable cloud-model APIs for most engineering work. Model Lab focuses on a longer-term goal: helping people train, run, and evaluate models on their own hardware as local computing power increases, hardware efficiency improves, and models become more accessible.

The longer-term aim is a complete personal loop: real work informs model improvement and evaluation, and validated capabilities return to later Runtime work.

```text
Slai Agent Runtime
→ carries goals through real tasks, tools, environments, tests, and verification

Slai Model Lab
→ trains, runs, recovers, and evaluates candidate models for later Runtime work
```

## From real work to model improvement

The Runtime helps people carry out real tasks. The Lab studies which experiences are useful for training and whether a candidate model performs better on later tasks. In early robotics experiments, the Lab has already used measured outcomes from simulation in language-model training updates.

```text
real-world Runtime work
→ reviewable experience and selected material
→ supervised fine-tuning on selected examples
→ evaluation and regression checks
→ validated capability for later Runtime work, or rollback
```

Training material and candidate capabilities are selected and evaluated before use.

## Live Slai in the training environment

On supported profiles, you can ask a question during a training run. Training pauses, the same resident model answers, and training resumes without a restart. You can also save a checkpoint, return to it in another session, and compare candidate models before deciding which one to keep.

## Model training capabilities

The Lab supports full-parameter supervised fine-tuning (SFT), adapter-based training, inference, checkpoint recovery, and candidate evaluation. Training scope and memory requirements vary by model and experiment. A central question is how large a model can remain practical to train and use on a consumer GPU.

## Recorded experiment lines

- **Consumer-GPU experimentation:** local training and live model-runtime work on an RTX 4070 SUPER with 12 GB VRAM.
- **BF16 full-parameter long runs:** Qwen3.5-4B BF16 full-parameter training beyond **20,000 steps**, with checkpoints and resume records.
- **Larger language models:** local training and continuation experiments with Qwen3.5-9B and Qwen3-14B under limited VRAM.
- **Live interaction during training:** Qwen4-35B-A3B, Qwen3.8-27B, and Muse 30B on the same consumer GPU.
- **[Cloud GPU tests](#cloud-gpu-tests):** training and text generation with a 95B model on two NVIDIA T4s and a 125B model on one AMD Radeon GPU.
- **Image generation:** FLUX.2-klein 9B inference at 512 × 512 and 1024 × 1024.
- **Speech and video:** speech training, text-to-video, image-to-video, and audiovisual generation.
- **Embodied AI:** motion learning and interaction with a simulated robot.
- **Homegrown-model work:** smaller self-built models, code and corpus training, and experiments with model structures and training strategies.
- **Long-run operation:** training profiles, queues, metrics, checkpoints, safe stopping, resume, and evaluation loops.

## Measured speed snapshots

### Three-model regression snapshot

These short tests ran in the standard training environment on one RTX 4070 SUPER with 12 GB VRAM and 32 GB of system memory. Each used a 300-second interaction-priority window, live inference, and automatic training resumption. Checkpoint saving was off. Train spec lists batch size × sequence length.

Training throughput is reported from steady completed updates. Decode throughput is measured from recorded model replies. "Hot request" is the throughput of an interaction request while the model is resident; TTFT is time to first token. All three runs completed without OOM.

| Model | Train spec | Updates | Steady training | Stable decode | Hot request | TTFT | VRAM peak (allocated / reserved) | Live replies | Auto-resume |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| **Qwen4-35B-A3B** | 4 × 2,048 | 5 | **456.13 tok/s** | **77.80 tok/s** | 26.11 tok/s | 1.82 s | 8.75 / 10.26 GiB | 4/4 | ✅ |
| **Qwen3.8-27B** | 3 × 512 | 9 | **280.92 tok/s** | **31.96 tok/s** | 23.24 tok/s | **0.90 s** | 10.79 / 10.98 GiB | 4/4 | ✅ |
| **Muse 30B** | 1 × 256 | 12 | **96.96 tok/s** | **33.94 tok/s** | 29.09 tok/s | 2.06 s | 10.39 / 11.17 GiB | 4/4 | ✅ |

Throughput varies with context length, checkpointing, memory pressure, and the mix of training and live requests.

### Extended training and live interaction

In a separate Qwen4-35B-A3B experiment, we followed the same training sequence across **five runs** on one RTX 4070 SUPER with 12 GB VRAM. The December 19–27, 2026 snapshot covers steps 0–786, with no gaps or duplicates.

| Metric | Recorded result |
|---|---:|
| Training records | 787 |
| Non-padding training tokens | 6,447,104 |
| Supervised label tokens | 5,065,398 |
| Resumptions from checkpoints | 4 |
| Completed live requests | 238 |

Each of the 238 distinct requests ended normally with a non-empty reply. In every case, the same run recorded further training activity. This measures availability and continuity, not answer quality.

### Cloud GPU tests

On December 29, 2026, we trained two compressed text models and generated replies during short cloud runs. The models and workloads differed, so the speeds are not a head-to-head GPU comparison.

| Cloud hardware | Model | Training updates | Training (input tok/s) | Decoding (tok/s) |
|---|---|---:|---:|---:|
| Kaggle · 2 × NVIDIA T4 | NemoChonk Nano 95B Preview | 2 | **30.82** | **17.76** |
| AMD Radeon Cloud · 1 × 48 GB GPU | Qwen3.8-Flash-Next 125B | 7 | **283.26** | **11.76–12.23** |

- **Dual T4:** On the same synthetic data, training throughput rose from 26.40 to 30.82 tok/s. All 3,072 tokens generated between updates matched the baseline.
- **AMD:** Training resumed from a checkpoint and processed 229,376 tokens. In both evaluations, the model answered all eight short questions but matched none of the expected answers exactly.

## Video and audiovisual experiments

A resident generation test on a single 12 GB RTX 4070 SUPER produced **121 frames at 1280 × 720 and 24 fps** (5.04 seconds) with 48 kHz stereo audio. The request took **113.31 seconds** with the model already loaded and conditioning cached. Peak GPU memory was 9.04 GiB allocated and 10.66 GiB reserved.

### Video decoding performance

In two 121-frame comparisons on December 26, 2026, decoding time fell by about **32%**. The timings below cover decoding only.

| Workload | Previous | Updated | Speedup |
|---|---:|---:|---:|
| Image-to-video decoding | 47.88 s | 32.36 s | **1.48×** |
| Text-to-video decoding | 47.92 s | 32.36 s | **1.48×** |

For each test, the raw and cropped frames were byte-identical to their respective baselines, verified by SHA-256.

## Embodied AI and robotics

A **46-axis simulated robot** gives us a way to study what a model can learn from the physical consequences of an action. By December 27, 2026, the parallel simulation environments had recorded **over 947 million physics steps** in aggregate.

An early experiment used both successful and unsuccessful attempts in subsequent language-model training. The next question is whether that experience helps on unfamiliar tasks in simulation.

## Design directions

### A longer model lifecycle

```text
training → deployment → inference
```

Model Lab develops a longer lifecycle:

```text
training → live use → real tasks → reviewed experience
→ candidate training
→ evaluation → later use or rollback
```

Real-world experience enters later work through screening, deduplication, evaluation, regression checks, and versioned rollback.

### A practical path for personal models

The Lab investigates what individuals and small teams can train, run, recover, and evaluate with limited VRAM and compute budgets.

As personal hardware, cost efficiency, and accessible models improve, personally deployed models can take on more capability alongside cloud APIs. The Runtime, experience, training, evaluation, and later use form one practical loop.

## Open to joining a team

I’m the independent developer behind Slai. **I’m looking for a full-time role on a team working on AI agents, agent runtimes, developer tools, or model training and inference on consumer hardware.** I’m also interested in embodied AI.

I decide which questions to pursue and how to judge the results. Slai writes the code and runs the tests. Take the live interaction experiment above: getting a reply was only half the test. Did training continue afterward? We checked all 238 requests and found further training activity after every one.

What’s your team working on? You can reach me at [wlyo@outlook.com](mailto:wlyo@outlook.com) or visit [my GitHub profile](https://github.com/huong8373tt-beep#open-to-joining-a-team). I also welcome research collaborations and technical partnerships, especially around continual learning, evaluation, and training with limited GPU memory.
