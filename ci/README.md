# CI race: GitHub Actions runners, raced on real open-source CI

Real CI jobs from popular open-source projects, each pinned to one commit and replayed unchanged on two GitHub Actions
runners of the same size, at the same moment. Job times come from GitHub's own job records (`started_at` to
`completed_at`), not from either runner.

## Results, 15 Dec 2026: 2 vCPU on both sides

GitHub's standard `ubuntu-latest` (x64, 2 vCPU) against [Runtime](https://withruntime.com/ci)'s 2 vCPU, 8 GB runner
(`runs-on: runtime-2cpu`; dispatched on 15 Dec as `runs-on: runtime`, the same size that day). 3 runs a side, median job time.

| Project | GitHub | Runtime | Faster |
|---|---:|---:|---:|
| rasbt/LLMs-from-scratch | 174 s | 92 s | 1.89× |
| ggml-org/llama.cpp | 958 s | 590 s | 1.62× |
| beego/beego | 330 s | 250 s | 1.32× |
| prometheus/prometheus (UI) | 183 s | 145 s | 1.26× |
| bytedance/deer-flow | 230 s | 199 s | 1.16× |
| tokio-rs/tokio | 231 s | 210 s | 1.10× |
| agentscope-ai/agentscope | 720 s | 671 s | 1.07× |

Runtime was 1.35× faster on average, up to 1.89×. Each run's times are in [`results/`](results/).

Why: each of Runtime's vCPUs is a whole CPU core. On GitHub's 2 vCPU runner the two vCPUs behaved as two threads of one
core: sysbench's all-core score was 1.05× its single-core score there, against 1.98× on Runtime, the same day.

## Famous open-source projects, 2 vCPU on both sides

Famous open-source projects' own CI jobs, each from a private copy of the project's repository at the commit shown, the
workflow unchanged, on GitHub's `ubuntu-latest` (2 vCPU) and Runtime's `runtime-2cpu` (2 vCPU, 8 GB), raced at the same
moment on the same size. 3 runs a side, median job time from GitHub's own job records, green runs only. Raced 17 Dec 2026.

| Project | Job | GitHub | Runtime | Faster |
|---|---|---:|---:|---:|
| hashicorp/terraform | unit-tests | 270 s | 146 s | 1.85× |
| tauri-apps/tauri | test (x86_64 Linux) | 771 s | 471 s | 1.64× |
| ollama/ollama | linux (CPU preset) | 1297 s | 791 s | 1.64× |
| BurntSushi/ripgrep | test (stable) | 93 s | 57 s | 1.63× |
| langchain-ai/langchain | build (libs/core, Python 3.13) | 53 s | 33 s | 1.61× |
| microsoft/TypeScript | build | 399 s | 279 s | 1.43× |
| fastapi/fastapi | test (Python 3.13) | 167 s | 119 s | 1.40× |
| astral-sh/ruff | cargo-clippy | 197 s | 141 s | 1.40× |
| ollama/ollama | test | 235.5 s | 168 s | 1.40× |
| react/react | test (stable, development, shard 1/5) | 328 s | 243 s | 1.35× |
| vitejs/vite | test (Build&Test, Node 24) | 375 s | 287 s | 1.31× |
| django/django | ubuntu-free-threading (Python 3.15t) | 526 s | 408 s | 1.29× |
| ollama/ollama | race | 443 s | 368 s | 1.20× |
| excalidraw/excalidraw | test | 586 s | 502 s | 1.17× |
| sveltejs/svelte | Tests (Node 24) | 162 s | 145 s | 1.12× |

Runtime was 1.43× faster on average over these projects, up to 1.85× (hashicorp/terraform). Each run's times, commit,
workflow, job and run ids are in [`results/2026-12-17-famous-after-2vcpu.json`](results/2026-12-17-famous-after-2vcpu.json); each
project's job is its own workflow in [`.github/workflows/`](../.github/workflows/), named for the project. The earlier
race of these projects is in [`results/2026-12-17-famous-2vcpu.json`](results/2026-12-17-famous-2vcpu.json).

## Run it yourself

Every workflow in [`.github/workflows/`](../.github/workflows/) is one job, `workflow_dispatch` only, with the runner as an input:

```sh
gh workflow run tokio.yml -f runs_on='"ubuntu-latest"' -f tag=mine
gh workflow run tokio.yml -f runs_on='"runtime-2cpu"' -f tag=mine
```

Copy this repository, point `runs_on` at any runner you want to compare, and read each job's time from its run. No
secrets are needed: each replay checks out a public project at a pinned commit. GitHub gives `ubuntu-latest` 2 vCPU in a
private repository and 4 vCPU in a public one: race 2 vCPU against `runtime-2cpu` from a private copy, or a public
fork's 4 vCPU against `runtime-4cpu`.
