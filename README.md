# Slai Model Lab

<p align="center">
  <strong>SLΛI MODEL LAB</strong><br>
  <em>Train small. Run continuously. Learn from real work.</em>
</p>

Slai Model Lab is the public research record for Slai's personal-model experiments: model training, live inference, low-VRAM optimization, checkpoint recovery, and evaluation.

The implementation remains private. This repository records selected measurements and engineering milestones without exposing the Agent Runtime's private control plane.

## The practical target

The lab is built around a deliberately constrained machine:

| Resource | Configuration |
|---|---:|
| GPU | NVIDIA GeForce RTX 4070 SUPER, **12 GB VRAM** |
| System memory | **32 GB RAM** |
| Operating mode | Resident training with live inference |

The point is to make useful model work possible on a consumer GPU through memory-aware loading, quantized/resident weights, checkpoint discipline, and careful handoff between training and live use.

## Recorded speed snapshots

These are observed local snapshots, not universal model benchmarks. Throughput depends on sequence length, batch shape, prompt length, generated length, quantization, thermals, and whether training and live inference share the machine.

| Model | Training throughput | Live inference | Notes |
|---|---:|---:|---|
| **Qwen4-35B** | **500+ tokens/s** in the faster resident-training workload; an earlier stable window measured **422 tokens/s** | **70–80 tokens/s** in the short-context live path; longer prompts are lower | 35B-class model operated within a 12 GB VRAM / 32 GB RAM setup |
| **Qwen3.8-27B** | **300+ tokens/s** in the stable training workload; a recorded window measured **289.57 tokens/s** | **30+ tokens/s** sustained generation | Dense-model route on the same consumer-GPU machine |

One recorded Qwen4 window used 6 × 1536-token samples per step and averaged 422 tokens/s across completed steps. One Qwen3.8 window used 3 × 512-token samples per step and averaged 289.57 tokens/s. These details keep the headline numbers tied to workload shape.

## What the lab demonstrates

- **Low-VRAM operation:** useful training and inference on a 12 GB consumer GPU.
- **Resident training plus live use:** the model can remain available for real-time interaction while a training run continues, subject to workload and memory pressure.
- **Memory-aware execution:** quantized/resident routes, chunked transient compute, and controlled sequence/batch shapes keep larger candidates within the available memory envelope.
- **Long-run reliability:** checkpoints, safe stopping, resume, metrics, and rollback are part of the experiment.
- **Practical throughput:** the useful result is maintaining a workable training/inference loop on modest hardware.

## Recorded experiment lines

- Qwen4-35B resident training and live inference on RTX 4070 SUPER 12 GB.
- Qwen3.8-27B training and sustained live generation on the same machine.
- Qwen3.5-4B BF16 full-parameter training beyond **20,000 steps**, with checkpoint and resume records.
- NF4 resident full-parameter experiments with Qwen3.5-9B, Qwen3-14B, and Qwen14B continuation routes.
- Image-model runtime work, including FLUX.2-klein 9B NF4 resident inference with BF16 chunked transient compute.
- Speech, vision, video, multimodal, and smaller homegrown-model experiments.

## Live model lifecycle

```text
training → live inference → real work → reviewed feedback
     ↘ checkpoint / resume / evaluate ↗
```

Fast adaptation and longer-term training are kept separate:

```text
selected near-term feedback → QLoRA adapter → evaluate → keep or roll back
selected experience → candidate training → regression checks → promote or roll back
```

## Relationship to Slai Agent Runtime

[Slai Agent Runtime](https://github.com/huong8373tt-beep/huong8373tt-beep) carries real tasks through tools, environments, tests, review, and verification. Model Lab investigates locally deployed candidates that may support later Runtime work.

The Runtime is private. Public records here describe outcomes and operating conditions, not the private orchestration or continuity implementation.

## Public records

- [Slai public engineering profile](https://github.com/huong8373tt-beep/huong8373tt-beep)
- [Harbor evaluation runs](https://hub.harborframework.com/users/huong8373tt-beep/jobs)
- [Public benchmark submissions](https://github.com/huong8373tt-beep/huong8373tt-beep#public-evaluations-and-benchmark-records)

*Measurements are workload-dependent snapshots from a single local configuration; they should be read as engineering records, not independently audited benchmark rankings.*

## Collaboration

We welcome conversations around personal models, continual learning, compute-efficient training, low-VRAM inference, model-runtime systems, and research infrastructure.