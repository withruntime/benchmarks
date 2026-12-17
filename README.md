# Runtime benchmarks

Benchmarks of [Runtime](https://withruntime.com) against the services it replaces, like for like: the same CPUs and
memory, the same jobs, the same moment. Each folder holds its method, the workflows or scripts anyone can rerun, and
the raw results.

| Product | Benchmark | Latest |
|---|---|---|
| [CI runners](ci/) | Real open-source CI jobs on GitHub's `ubuntu-latest` and Runtime, 2 vCPU each | 15 Dec 2026: 1.35× faster on average, up to 1.89× |
| [CI runners](ci/#famous-open-source-projects-2-vcpu-on-both-sides) | Famous open-source projects' CI jobs, GitHub `ubuntu-latest` and Runtime, 2 vCPU each | 17 Dec 2026: 1.43× faster on average, up to 1.85× (Terraform) |
