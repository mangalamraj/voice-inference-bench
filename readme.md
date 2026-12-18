# Voice Inference Bench

**A reproducible benchmarking toolkit for real-time voice AI inference.**

Measure how speech models and inference configurations trade off **quality, latency, throughput, and reliability** using repeatable workloads.

> Initial focus: benchmark Hopper inference, while keeping the architecture open to other providers. This is an independent project, not an official Hopper product.

## What is voice inference?

Inference is running an already-trained AI model on an input and measuring the output it produces. In voice AI, this includes:

- **STT (speech-to-text):** audio in, transcript out.
- **TTS (text-to-speech):** text in, generated speech out.
- **Speech LLM / audio understanding:** audio or speech in, an answer or structured result out.

This project benchmarks the inference layer; it is not a complete voice-agent QA platform.

## What the project will do

1. Replay the same audio or text workloads against selected models and configurations.
2. Capture outputs, request timings, errors, and available usage data.
3. Evaluate output quality against reference data where possible.
4. Compare runs and surface quality, latency, throughput, and reliability trade-offs.
5. Detect regressions when a model or configuration changes.

## Roadmap

### V0 — Benchmark foundation
**Build the local engine before using API credits.**
- Define dataset, experiment, and result schemas.
- Add a provider interface and a mock provider.
- Implement STT metrics such as WER and CER.
- Build a CLI that runs mock experiments and saves JSON results.

**Done when:** a complete benchmark can run locally with repeatable fixture data.

### V1 — Hopper STT benchmark
- Add a Hopper STT adapter using its current API documentation.
- Run a small, documented audio dataset with reference transcripts.
- Capture transcripts, request duration, errors, and WER/CER.
- Save model ID and request settings with every run.

**Done when:** the same dataset can be benchmarked against a real Hopper STT endpoint.

### V2 — Workload replay and latency analysis
- Add warm-ups, repeated runs, and latency percentiles (p50/p95/p99).
- Support streaming measurements when available, including time-to-first-text and chunk timing.
- Compare fresh versus reused connections where the client and endpoint support it.
- Record concurrency, throughput, timeouts, and error rate.

**Done when:** reports explain how workload shape and client configuration affect observed performance.

### V3 — TTS benchmark
- Add a Hopper TTS adapter and text/voice test dataset.
- Measure time-to-first-audio, total generation time, output duration, and real-time factor.
- Store generated audio and support human listening review for quality.

**Done when:** identical text inputs can be compared across TTS configurations.

### V4 — Speech LLM and audio-understanding tests
- Add audio question-answering and structured-output scenarios.
- Evaluate task correctness against expected answers or labels.
- Track latency, errors, and available usage/cost information.

**Done when:** speech-model outputs can be evaluated with repeatable task tests.

### V5 — Regression testing and reports
- Save a baseline and compare candidate runs against it.
- Flag quality or performance regressions using configurable thresholds.
- Export JSON/CSV reports and add a CI-friendly command.

**Done when:** a developer can rerun a benchmark after a change and automatically identify regressions.

### V6 — Dashboard and provider adapters
- Build a dashboard for datasets, experiments, traces, and comparisons.
- Add other providers through the same adapter interface.
- Show quality-versus-latency-versus-cost trade-offs without hiding individual metrics.

**Done when:** developers can compare supported providers and configurations using the same workload.

## Initial architecture

```text
Dataset + Experiment Config
          |
          v
     Benchmark Runner
          |
          v
    Provider Adapter
          |
          v
  Model / Inference API
          |
          v
 Result + Timing Collector
          |
          v
 Quality & Performance Evaluators
          |
          v
 JSON Report / Run Comparison
```

## Proposed stack

- **Core and CLI:** Python, `uv`, Typer, Pydantic
- **Metrics:** JiWER for WER/CER, plus purpose-built timing calculations
- **Storage (initial):** local files and JSON; database/dashboard can come later
- **Integrations:** provider adapters, starting with Hopper

## Example future commands

```bash
voicebench dataset validate ./datasets/stt-demo.yaml
voicebench run ./experiments/hopper-stt.yaml
voicebench compare runs/run-a.json runs/run-b.json
```

## Measurement principles

- Use identical inputs and settings when comparing configurations.
- Separate output quality from speed; a faster result is not automatically better.
- Report client-observed latency separately from provider-reported timings. Do not claim to measure internal GPU execution time without provider telemetry.
- Use enough samples and repetitions before drawing conclusions from percentiles.
- Respect provider rate limits and use conservative, explicitly enabled concurrency.
- Document dataset source, licensing, and recording consent.

## Status

Early-stage project. The roadmap describes planned work; features should be marked complete only after they are implemented and validated.
