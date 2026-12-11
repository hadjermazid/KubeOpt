# KubeOpt

**KubeOpt** is an offline, cloud- and orchestrator-agnostic static fleet optimizer for Kubernetes and heterogeneous compute clusters. It combines Multi-Scenario Vector Bin Packing, Two-Phase Simulated Annealing, and a 100-permutation Monte Carlo `kube-scheduler` stress gate to generate scheduler-safe **Karpenter v1 Static NodePools** without custom schedulers or workload affinity patches.

## Architecture at a Glance

```
K8s Manifests + EC2 Catalog (63 SKUs)
  ──▶ Lossless O(k²) Pareto Pruning + Two-Phase SA (src/kubeopt/)
  ──▶ 100-Trial Monte Carlo kube-scheduler Gate & α Capacity Backoff
  ──▶ Karpenter v1 Static NodePools + PreferNoSchedule Surge Fallback ($0/hr idle)

```

* **Zero Lock-In Core:** `src/kubeopt/` depends exclusively on Python's standard library and NumPy—operating on abstract demand, capacity, price, and eligibility matrices with no AWS or Kubernetes runtime calls.

## Repository Map

| Path | Role & Contents | 
| ----- | ----- | 
| **`src/kubeopt/`** | Agnostic core optimizer (`annealing.py`, `pareto.py`, `validator.py`, `baselines.py`, `models.py`). | 
| **`src/kubeopt_catalog/`**, **`src/kubeopt_policy/`**, **`src/tools/`** | AWS `eu-west-1` EC2/pricing collectors, 100-trial Monte Carlo simulator (`scheduler_sim.py`), `safe_kubeopt_core.py`, and Karpenter NodePool generator. | 
| **`datasets/real_manifests/`** & **`artifacts/`** | Production-representative `W1–W8` manifests, `catalog_eu_west_1.json`, live benchmark logs, and CSV/Markdown reports (`prefix_delegation` & `standard_secondary_ip`). | 
| **`.github/workflows/verify-benchmark.yml`** & **`tests/`** | Clean-machine CI (`ubuntu-24.04`, `ubuntu-26.04`) running live Kind + KWOK + Karpenter benchmarks, `macos-latest` unit tests, and small-instance CP-SAT verification (`exact_reference.py`). | 
| **`terraform/`** & **`manifests/`** | AWS EKS + Karpenter Infrastructure-as-Code, observability stack, and generated NodePool manifests. | 
| **`docs/reports/`** & **`docs/validation/`** | Complete technical documentation, live benchmark results, architectural feasibility proofs, and stage-by-stage validation evidence logs. | 

## Technical Reports (`docs/reports/`)

All mathematical proofs, live Kind + KWOK + Karpenter benchmark results, and architectural trade-offs live in `docs/reports/`:

| Report | Scope | 
| ----- | ----- | 
| **KubeOpt Core Optimizer** | Problem formulation (MS-VCS-VBP), bin-packing theory, Pareto pruning, Two-Phase Simulated Annealing, and configuration reference. | 
| **Technical Validation Report** | Live Kind + KWOK + Karpenter v1.14.1 benchmark methodology, `W1–W8` results across both AWS VPC CNI modes, and Cost-of-Safety analysis. | 
| **Dynamic Mode Feasibility Report** | Economic, algorithmic, and Kubernetes control-plane proofs explaining why KubeOpt remains strictly offline. | 

## Scope & Winning Lanes

* **Static & Non-Karpenter Clusters:** Fixed managed node groups, on-premises/air-gapped infrastructure, and stateful or compliance workloads where live node consolidation is forbidden.

* **Offline FinOps & HPC/HTC Partition Sizing:** Pre-deployment fleet sizing, Savings Plan family evaluation, instance shortlist curation, and heterogeneous CPU/RAM/BW partition design for converged Kubernetes + HPC workflows.

* **Strict Offline Boundary:** KubeOpt does not replace live elastic autoscaling. Pair KubeOpt's offline sizing with unmodified **HPA + VPA + Dynamic Karpenter** for elastic workloads.

## Quick Start & Reproducibility

### 1. Install Dependencies

```bash
./scripts/install_deps.sh
source .venv/bin/activate
```

### 2. Run Unit Tests & Core Demo

```bash
pytest -v tests/kubeopt/test_scheduler_sim.py tests/kubeopt/test_safe_kubeopt_tools.py
python demo/demo_two_phase.py
```

### 3. Reproduce the Full Live Benchmark (Kind + KWOK + Karpenter)

**Prerequisites:** `Python 3.12+`, `Docker`, `kubectl`, and `kind`.

```bash
./scripts/setup-kind-karpenter-kwok.sh
./scripts/run_safe_kubeopt_benchmark.sh
./scripts/setup-kind-karpenter-kwok.sh --teardown
```

> Automated clean-machine executions and downloadable benchmark logs are available directly in the [Verify KubeOpt Benchmark](https://github.com/hadjermazid/KubeOpt/actions/workflows/verify-benchmark.yml) GitHub Actions workflow.
