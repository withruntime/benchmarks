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

Famous open-source projects' own CI jobs, each pinned to one commit and replayed unchanged on GitHub's `ubuntu-latest`
(2 vCPU) and Runtime's `runtime-2cpu` (2 vCPU, 8 GB), raced at the same moment on the same size. 3 runs a side, median
job time from GitHub's own job records. Pairs raced 15 and 17 Dec 2026.

| Project | Job | GitHub | Runtime | Faster |
|---|---|---:|---:|---:|
| langchain-ai/langchain | build (libs/core, Python 3.13) | 55 s | 33 s | 1.67× |
| fastapi/fastapi | test (Python 3.13) | 194 s | 121 s | 1.60× |
| tauri-apps/tauri | test (x86_64 Linux) | 675 s | 460 s | 1.47× |
| ollama/ollama | race | 508 s | 372 s | 1.37× |
| react/react | test (stable, development, shard 1/5) | 340 s | 253 s | 1.34× |
| astral-sh/ruff | cargo-clippy | 198 s | 156 s | 1.27× |
| excalidraw/excalidraw | test | 637 s | 519 s | 1.23× |
| django/django | ubuntu-free-threading (Python 3.15t) | 485 s | 400 s | 1.21× |
| BurntSushi/ripgrep | test (stable) | 74 s | 64 s | 1.16× |
| sveltejs/svelte | Tests (Node 24) | 166 s | 146 s | 1.14× |
| microsoft/TypeScript | build | 349 s | 310 s | 1.13× |
| vitejs/vite | test (Build&Test, Node 24) | 333 s | 295 s | 1.13× |

Runtime was 1.31× faster on average over these projects, up to 1.67×. Each run's times, commit, workflow and job are in
[`results/2026-12-17-famous-2vcpu.json`](results/2026-12-17-famous-2vcpu.json); each project's replay is its own workflow in
[`.github/workflows/`](../.github/workflows/), named for the project.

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
