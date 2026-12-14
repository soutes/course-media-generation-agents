# Production AI Agents for Generative Media - Coursework

Course repository for DataTalksClub + Nebius **Production AI Agents for Generative Media** (2026 cohort).

## Module 1 - Homework 1: GPU Media Worker

### Creative Idea
Generated 10 travel and brand visual assets for **Encontrar Passagem** (`encontrarpassagem.com.br`), a Chrome extension that automatically monitors flight prices across date combinations and alerts users when fares drop.

### Setup and Measurements
- **Model:** `Efficient-Large-Model/Sana_1600M_1024px_diffusers`
- **Modality:** Image (`512x512`, 20 steps, guidance scale 4.5)
- **Execution mode:** Nebius Serverless AI Endpoint
- **GPU:** `L40S` (`gpu-l40s-a`, `1gpu-8vcpu-32gb` preemptible, `$0.7492/h` in `eu-north1`)
- **Readiness wait (`ready_wait_s`):** `41.83 s` (with ~`90 s` container startup)
- **Measured latencies (10 generations in one run):**
  `[7.1291, 3.5518, 3.6925, 3.5329, 3.6094, 3.3763, 3.6571, 3.2756, 3.5642, 3.358]` seconds
- **Median generation time per asset:** `3.558 s`
- **Projected cost per asset at N = 1000:** `$0.000768` (`$0.027435 / 1000 + $0.000740`)

### Files
- [module-01/nb-homework-1.ipynb](module-01/nb-homework-1.ipynb) - 10-asset benchmark and `N = 1000` cost calculation
- [module-01/nb-first-generation-local.ipynb](module-01/nb-first-generation-local.ipynb) - exploration and Instagram 4:5 post generation
- [module-01/runs/homework-1/20261207T160839Z/metrics.json](module-01/runs/homework-1/20261207T160839Z/metrics.json) - recorded timings and asset hashes
- [module-01/runs/exploration/share-card.png](module-01/runs/exploration/share-card.png) - module share card

## Module 2 - Homework 2: Media Agent

### Summary and Measurements
- **Q1 (Endpoint tool calls):** `3` (`start_endpoint`, `generate_image`, `stop_endpoint`)
- **Q2 (Job images generated with `MAX_OPTIONS = 4`):** `4` (first call with 6 prompts triggered `ModelRetry`; second call generated 4 keyframes)
- **Q3 (Job cost per image on spot H100 at `$2.07/h`):** `$0.03` (`209.3 s` elapsed -> `$0.1204 / 4 = $0.0301`)
- **Q4 (Judge with shorter brief `Must not show: people or faces`):** `2` `PASS` out of 3
- **Q5 (Judge consistency across 5x3 calls with full brief):** `15 / 15` matches
- **Q6 (`Card(max_batches=1)` reviews):** `2` reviews (`0` clips generated, gated by `RETRY`)

### Learning in Public (Encontrar Passagem)
Added a strict cinematography judge (`ep_judge`) using an ARRI Alexa 85mm f/2.0 visual brief to catch and reject artificial 3D/CGI gloss and oversaturated colors on generated travel assets.

### Files
- [module-02/03-gpu-tools.ipynb](module-02/03-gpu-tools.ipynb) - Endpoint + Job GPU tools with cleanup
- [module-02/04-judge-loop.ipynb](module-02/04-judge-loop.ipynb) - Judge consistency, gate tests, Q4-Q6, and cinematography judge
- [module-02/out/jobs/images-20261214-134739/metrics.json](module-02/out/jobs/images-20261214-134739/metrics.json) - Job execution metrics
