# Slai Model Lab

Slai Model Lab is a multi-track model-training, live-model-runtime, and experimentation system that accompanies [Slai Agent Runtime](https://github.com/huong8373tt-beep/slai.agent.runtime).

The Lab covers text, speech, image, video, multimodal, and homegrown models. Its language-model work focuses on full-parameter supervised fine-tuning (SFT) under tight VRAM limits. The same resident model can pause training to answer a live request and then resume. Some profiles also train a shallow predictor alongside the main model. The Lab supports checkpointing, recovery, and candidate evaluation.

This repository records experiments, engineering milestones, and research directions.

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

Slai Agent Runtime works in software, device, and service environments. That work produces task results, feedback, reusable material, successful paths, failures, and evidence.

Model Lab studies how selected experience can support training workflows and candidate-model evaluation.

```text
real-world Runtime work
→ reviewable experience and selected material
→ supervised fine-tuning on selected examples
→ evaluation and regression checks
→ validated capability for later Runtime work, or rollback
```

Training material and candidate capabilities are selected and evaluated before use.

## Live Slai in the training environment

`lab_slai_body` keeps a local Slai Agent Runtime inside the training environment. During a training run, Slai remains available for direct conversation, inference, and Runtime task execution.

Training and live interaction belong to the same model system. The Runtime, training process, checkpoints, and recovery paths support a longer lifecycle in which Slai can be used, trained, saved, resumed, evaluated, and continued or rolled back.

```text
live Slai conversation, inference, and task execution
+ ongoing model training
+ task, memory, and tool capabilities
+ checkpoints, recovery, and candidate evaluation
```

Real work can provide experience, Slai can help organize and evaluate it, and training can improve candidate capability within versioned recovery boundaries.

## How the language models learn

**Full-parameter SFT** is the main training method. The current chat profiles compute the supervised loss only on the assistant’s replies, but update the model’s own weights throughout the language network. The exact scope depends on the model: Qwen4 keeps its external PLE lookup table read-only, and the Muse text profile freezes the vision modules.

**Shallow prediction** is an auxiliary task. In the Qwen4 and Qwen3.8 profiles, a small prediction head learns to anticipate the next token from early-layer activations sampled during SFT. Qwen4 also learns which experts to prefetch. Training the predictor does not automatically enable it during live replies.

**NF4** lets the Lab keep selected weights in 4-bit form to reduce VRAM use. In the resident training profiles, those weights can still be updated directly.

**LoRA and QLoRA** are optional adapter-based alternatives on supported backends. The current training profiles for all three models listed below use SFT without adapters.

## Recorded experiment lines

- **Consumer-GPU experimentation:** local training and live model-runtime work on an RTX 4070 SUPER with 12 GB VRAM.
- **BF16 full-parameter long runs:** Qwen3.5-4B BF16 full-parameter training beyond **20,000 steps**, with checkpoints and resume records.
- **NF4 resident full-parameter experiments:** Qwen3.5-9B NF4 resident training (`seq512` / `batch4`), Qwen3-14B NF4 resident training (`seq1024`), and Qwen14B NF4 resident full-parameter continuation routes under constrained VRAM.
- **Recent three-model live regression:** Qwen4-35B-A3B mixed MoE, Qwen3.8-27B joint2 dense, and Muse 30B, with formal training-entry validation, live replies, and automatic resume on the same consumer-GPU platform.
- **Image-model runtime work:** FLUX.2-klein 9B NF4 resident inference with BF16 chunked transient compute, including 512×512 and 1024×1024 probes.
- **Speech, vision, video, and multimodal work:** speech-training paths and data workflows; image, video, and multimodal experiment material and stress-test routes.
- **Homegrown-model work:** smaller self-built models, code and corpus training, and experiments with model structures and training strategies.
- **Long-run operation:** training profiles, queues, metrics, checkpoints, safe stopping, resume, and evaluation loops.

## Measured speed snapshots

### Three-model regression snapshot

Final regression measurements were taken on one RTX 4070 SUPER with 12 GB VRAM and 32 GB system memory. All three tests used `lab.cmd`, Model Lab's standard training launcher, with the original training settings. These short runs kept the 300-second interaction-priority window, live inference, and automatic training resumption enabled, with checkpoint saving disabled.

Training throughput is reported from steady completed updates. Decode throughput is measured from recorded model replies. "Hot request" is the throughput of an interaction request while the model is resident; TTFT is time to first token. All three runs completed without OOM.

| Model | Train spec | Updates | Steady training | Stable decode | Hot request | TTFT | VRAM peak (allocated / reserved) | Live replies | Auto-resume |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| **Qwen4-35B-A3B mixed MoE** | 4 × 2,048 | 5 | **456.13 tok/s** | **77.80 tok/s** | 26.11 tok/s | 1.82 s | 8.75 / 10.26 GiB | 4/4 | ✅ |
| **Qwen3.8-27B joint2 dense** | 3 × 512 | 9 | **280.92 tok/s** | **31.96 tok/s** | 23.24 tok/s | **0.90 s** | 10.79 / 10.98 GiB | 4/4 | ✅ |
| **Muse 30B** | 1 × 256 | 12 | **96.96 tok/s** | **33.94 tok/s** | 29.09 tok/s | 2.06 s | 10.39 / 11.17 GiB | 4/4 | ✅ |

The Qwen4 run uses resident experts for the live training/inference handoff. This regression snapshot is a short, controlled comparison rather than a claim about every workload or context length; longer contexts, checkpointing, memory pressure, and different request mixes can change throughput.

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

## Collaboration

We welcome conversations around AI and agent research, continual learning, model training and optimization, model-runtime systems, compute-efficient experimentation, and research infrastructure.