# Advanced Track — AI Infrastructure Engineering

- Position: **After the 30-week AI Architect core programme**
- Status: Curriculum blueprint; detailed lessons, labs and environment validation are planned.
- Scope: The 12-stage AI Infrastructure Engineering path.
- Outcome: Design, provision, scale, secure and operate infrastructure for distributed AI training, inference, retrieval and internal developer platforms.

This is a substantial specialisation, not an extra requirement for completing the 30-week core. Take it after the core capstone, or use it as a follow-on professional development track. It deliberately goes deeper into GPU platforms, distributed systems, high-performance networking and infrastructure operations than Module 9.

## Why this track exists

The core programme teaches you to design enterprise AI systems and deploy/operate their main components. This advanced track teaches you to build the platform underneath those systems: compute provisioning, GPU scheduling, distributed workloads, model/data infrastructure, serving, FinOps, observability, multi-tenancy and self-service developer experience.

The target is not to memorise products or write YAML in isolation. For each stage, learn the underlying system, build a small working version, measure it, introduce realistic failure/load, and document the operational trade-offs.

## How to take the track

Work through the stages in order. Stages 1–3 establish compute and network foundations; 4–5 build scalable data and artifact layers; 6–9 operate serving and its economics; 10–12 turn these capabilities into a governed platform used by multiple teams.

For every stage, keep five pieces of evidence:

1. A short architecture/design note with assumptions and constraints.
2. Reproducible infrastructure and application configuration.
3. A runnable lab and recorded test/benchmark results.
4. Failure, recovery, security and cost observations.
5. A decision record explaining when this design is justified and when a simpler option is better.

### Environment strategy

- **Mac (Apple Silicon):** use for development, small data experiments, simulations, local Kubernetes where suitable, control-plane/API work and dashboards. It does not reproduce NVIDIA CUDA, MIG, NCCL or GPU Operator behaviour.
- **AWS cloud lab:** use temporary EKS and NVIDIA GPU capacity for GPU-specific and multi-node exercises. Prefer short-lived environments, budgets, quotas and automated teardown.
- **Local/cloud-neutral tools:** use containers, Terraform, Kubernetes manifests, test workloads and synthetic data to keep as much of the learning reproducible as possible.
- **Scale progressively:** begin with one node, a small model and manageable datasets. Increase to multi-node or large-scale tests only when a stage's learning objective requires it.

The large numbers in example social-media exercises (5 TB datasets, 10 billion vectors, 50 simultaneous model downloads, eight-GPU collectives) are scale illustrations, not mandatory first-pass acceptance criteria. First prove the architecture on small workloads; then measure how it behaves as load grows.

### Version and hardware caveats

- Prefer current PyTorch FSDP2 APIs and Ray Train V2 for new exercises. The older FSDP1 and Ray Train V1 paths are legacy/deprecated; use them only when a comparison or migration lesson explicitly requires them.
- GPU sharing mechanisms are not interchangeable. NVIDIA GPU time-slicing interleaves workloads but does not provide MIG-equivalent memory or fault isolation; it cannot guarantee that sharing workloads will avoid out-of-memory failures. Check the GPU model's MIG support and the current NVIDIA compatibility matrix before planning a lab.

---

## Stage 1 — GPU Cluster Orchestration and Provisioning

**Goal:** provision GPU-capable infrastructure predictably and schedule workloads onto the correct hardware with enforceable resource boundaries.

### Learn

- Kubernetes scheduling: requests/limits, node labels, node affinity, taints and tolerations, topology spread and priority classes.
- NVIDIA GPU Operator, device plugin, drivers, container toolkit and GPU feature discovery.
- GPU partitioning and sharing: MIG versus time-slicing; hardware support, isolation properties and trade-offs. Time-slicing does not provide memory or fault isolation and is not an OOM-prevention guarantee.
- GPU-aware quotas and workload classes for inference, training, evaluation and interactive development.
- Terraform for reproducible cloud infrastructure, including networking, node groups, IAM and teardown.
- GPU instance selection, capacity availability, availability zones and cost constraints.

### Practice

Create a small EKS cluster with a general-purpose node group and a GPU node group. Deploy two workload classes with different scheduling rules—for example, latency-sensitive inference and batch training. Enforce namespace quotas and demonstrate that a workload cannot land on an unsuitable node. Where supported hardware is available, configure and inspect MIG; compare it with time-slicing rather than assuming they provide equivalent isolation.

### Evidence

- Terraform configuration and documented cluster architecture.
- Scheduling manifests, quota policy and negative tests.
- GPU discovery and workload placement evidence.
- Cost estimate and automated cluster teardown procedure.

## Stage 2 — Distributed Training Frameworks

**Goal:** understand how training workloads distribute computation, data, parameters and checkpoints across workers.

### Learn

- Distributed Data Parallel (DDP), collectives, data sharding and gradient synchronisation.
- FSDP2 and parameter/gradient/optimizer-state sharding. Use current FSDP2 APIs for new work; treat FSDP1 examples as legacy.
- DeepSpeed ZeRO concepts and where it fits relative to FSDP.
- Ray clusters and Ray Train V2 for distributed training and fine-tuning orchestration. Ray Train V1 is deprecated; keep examples on the V2 path.
- Slurm as a workload manager for shared HPC/GPU clusters.
- Data parallelism versus tensor, pipeline and model parallelism.
- Checkpointing, fault tolerance, worker replacement and elastic execution.

### Practice

Start with a small training or fine-tuning job. Run a single-worker baseline, then a multi-worker experiment using available cloud capacity. Use Ray Train or native PyTorch distributed execution to distribute the work; record throughput, scaling efficiency, communication overhead and checkpoint recovery. Add an autoscaling Ray cluster experiment that starts workers for a bounded batch job and tears them down afterward.

### Evidence

- Reproducible training configuration and worker topology.
- Single-worker versus multi-worker benchmark.
- Checkpoint/restart demonstration.
- Explanation of when DDP, FSDP2, DeepSpeed, Ray Train or Slurm is the appropriate layer.

## Stage 3 — High-Performance Networking for AI

**Goal:** understand how network topology and communication performance affect multi-GPU and multi-node workloads.

### Learn

- GPU node/network topology and locality.
- Collective communication patterns such as all-reduce, all-gather and reduce-scatter.
- NCCL and its transport choices.
- RDMA fundamentals, InfiniBand and RoCE.
- GPUDirect RDMA concepts, congestion, oversubscription and topology awareness.
- Benchmarking compute time separately from communication time.
- NCCL tuning methodology: measure first, change one variable, compare and retain reproducible results.

### Practice

Run available NCCL tests on a supported multi-GPU or multi-node environment. Profile communication and computation, inspect the network path, and compare baseline versus tuned configurations. If RDMA-capable hardware is unavailable, complete the topology and benchmark analysis with a lower-cost network lab and mark the RDMA exercise as cloud/hardware-dependent.

### Evidence

- Network topology diagram.
- NCCL baseline and benchmark results.
- Bottleneck analysis with evidence.
- Tuning record explaining which changes helped, did not help or were hardware-specific.

## Stage 4 — Vector Database Scaling and Sharding

**Goal:** operate vector retrieval as a distributed data system, understanding the trade-offs among recall, latency, memory, disk, consistency and availability.

### Learn

- Vector database architecture and control-plane/data-plane responsibilities.
- Milvus and Qdrant architecture, ingestion and query paths.
- HNSW, DiskANN and relevant quantisation/indexing strategies.
- Partitioning, sharding, replicas, read/write paths and consistency models.
- Metadata filtering, compaction, index build/refresh, backpressure and failure recovery.
- Capacity estimation: raw vector footprint, index overhead, RAM, NVMe and object storage.
- Benchmarking recall/quality against p50/p95/p99 latency, throughput and cost.

### Practice

Build a vector search workload with a manageable dataset, then increase its size in stages. Compare an in-memory HNSW configuration with an on-disk DiskANN option where supported. Add replicas or shards, introduce node loss or load, and measure the impact of consistency and filter selectivity. Compare the scaled design with the simpler single-node baseline.

### Evidence

- Dataset and embedding characteristics.
- Index/sharding/replica configuration.
- Recall-versus-latency-versus-cost benchmark report.
- Failure and recovery test.
- Scale-out decision record; no fixed 10-billion-vector target is required.

## Stage 5 — Model Registry and Artifact Caching

**Goal:** treat model weights, tokenizers, adapters and related artifacts as versioned, governed infrastructure assets.

### Learn

- Model registry concepts: lineage, versioning, aliases, approval status and reproducibility.
- MLflow Model Registry and Hugging Face Hub enterprise/access patterns.
- S3 object storage, multipart upload, lifecycle policies and regional placement.
- OCI artifacts and model packaging options.
- Artifact integrity: checksums, provenance, access control and signing concepts.
- Shared/local caching proxies, cache warming, cache invalidation and concurrent download control.
- Model startup time, network egress, disk throughput and cache hit-rate measurement.

### Practice

Register and version a model artifact with its tokenizer/configuration and metadata. Store it in object storage, build or configure a shared cache for inference nodes, and launch several test replicas. Compare cold starts, warm starts, concurrent downloads and cache failures. Demonstrate rollback to a previous approved artifact.

### Evidence

- Registry record with lineage and promotion state.
- Artifact manifest, integrity check and access policy.
- Cache architecture and measured startup/download results.
- Rollback and cache invalidation test.

## Stage 6 — LLMOps and Serving Platforms

**Goal:** run model inference as a production platform with queue-aware scaling, controlled rollouts and predictable latency.

### Learn

- KServe and Kubernetes-based inference deployment.
- vLLM and SGLang serving architecture.
- GPU scheduling and model placement.
- Karpenter node provisioning, NodePools, capacity types and disruption/draining behaviour.
- KEDA and queue/LLM-metric-driven workload scaling.
- Readiness, liveness, model loading, warm pools and cold-start latency.
- Blue/green and canary model rollouts, rollback, traffic splitting and compatibility.
- Scale-to-zero trade-offs: idle cost versus model load time, accelerator capacity and latency SLOs.

### Practice

Deploy a small model-serving workload in a cloud GPU environment. Generate synthetic traffic, observe queue depth and serving metrics, and configure an autoscaling policy. Test a rollout to a new model version, observe the impact, and roll back when a quality or latency gate fails. Experiment with Spot capacity only where graceful interruption handling and workload restart behaviour are demonstrated.

### Evidence

- Serving deployment manifests and architecture diagram.
- Load test with queue, throughput and latency measures.
- Autoscaling and disruption/drain test.
- Canary/rollback evidence and operating runbook.

## Stage 7 — Data Pipelines and Feature Stores

**Goal:** maintain AI data products continuously and update only the information affected by source changes.

### Learn

- Apache Spark Structured Streaming and Ray Data.
- Streaming ingestion, event time, checkpoints, replay and delivery guarantees.
- Change Data Capture (CDC), webhooks and source-system change events.
- Idempotency, deduplication, ordering, tombstones and deletion propagation.
- Incremental parsing, chunking, embedding and indexing for RAG.
- Knowledge graph/entity relationship updates when source documents change.
- Feature-store concepts and Feast: offline/online stores, point-in-time correctness and feature serving.
- Data quality, lineage, schema evolution and backfills.

### Practice

Build a document-change pipeline that detects inserts, updates and deletes. Use stable IDs and content hashes to identify changed documents; reprocess only affected chunks and embeddings; update graph entities/relationships; and propagate deletions. Replay events and deliver duplicates/out-of-order changes to prove that the pipeline converges correctly. Add a small Spark or Ray Data processing stage. Use Feast only for a feature-store use case rather than forcing it into a document-RAG design.

### Evidence

- Event/data-flow architecture.
- Incremental update and delete-propagation tests.
- Replay, duplicate and recovery test.
- Cost/latency comparison against a full re-index.
- Feature-store design note, where applicable.

## Stage 8 — AI FinOps and GPU Multiplexing

**Goal:** make accelerator allocation and AI workload economics observable, attributable and controllable.

### Learn

- Cost per request, token, training run, tenant and service.
- GPU utilisation, memory utilisation, fragmentation and idle capacity.
- MIG, GPU time-slicing, vGPU and fractional-GPU concepts.
- Run:ai or equivalent workload scheduling/fair-share concepts.
- Spot/preemptible capacity, job queues, quotas and capacity reservations.
- Chargeback/showback, budgets, alerts and cost attribution.
- Fairness and noisy-neighbour trade-offs.

### Practice

Create two or more workload classes or tenants sharing a GPU pool. Compare dedicated allocation, time-slicing and MIG where supported. Observe throughput, tail latency, memory pressure and interference under contention. Add budgets/quotas and a per-tenant cost dashboard. Demonstrate that time-slicing does not itself provide memory or fault isolation; test and document OOM and noisy-neighbour behaviour.

### Evidence

- GPU utilisation and cost model.
- Sharing policy and workload isolation comparison.
- Contention and OOM test report.
- Per-tenant showback dashboard and quota policy.

## Stage 9 — Observability and Silicon-Level Tracing

**Goal:** connect application and model behaviour to the state of the underlying accelerator and cluster.

### Learn

- OpenTelemetry traces, metrics, logs and context propagation.
- Prometheus, Grafana, alerting and dashboard design.
- NVIDIA DCGM and DCGM Exporter.
- GPU utilisation, memory, power, clocks, temperature, errors and supported profiling metrics.
- Inference metrics: queue depth, TTFT, TPOT, tokens/sec, batch size, KV-cache use and failures.
- Kubernetes/node metrics and workload/tenant attribution.
- Profiling tools and methods for diagnosing kernel, communication and memory bottlenecks.
- Correlating request traces with model, pod, node and GPU metrics.

### Practice

Deploy DCGM Exporter on supported GPU nodes and collect metrics with Prometheus. Build dashboards that correlate GPU metrics with inference queue depth and per-workload service metrics. Instrument a request path with OpenTelemetry and trace the journey from gateway to serving process. Add alerts and runbooks for high queue depth, memory pressure, thermal/power anomalies and failed workloads.

### Evidence

- GPU and application observability architecture.
- Dashboard and alert definitions.
- Correlated trace/metric example.
- Incident simulation and diagnostic runbook.

## Stage 10 — CI/CD and Continuous Training for ML

**Goal:** automate model/data changes while preventing unvalidated models or datasets from reaching production.

### Learn

- CI/CD versus continuous training and continuous evaluation.
- Dataset/model/pipeline versioning with DVC and MLflow.
- Reproducible training pipelines, lineage and experiment tracking.
- Triggered training from new data or scheduled policies.
- Golden datasets, evaluation thresholds, safety/quality gates and human approvals.
- Shadow tests, canary promotion, rollback and artifact reproducibility.
- Data drift, model drift and retraining justification.

### Practice

Build a pipeline that triggers a bounded fine-tuning or training job when an approved dataset version changes. Register the resulting artifact, run automated quality and safety evaluations, compare with the current production baseline and block promotion if acceptance thresholds are not met. Demonstrate successful promotion, failed promotion and rollback.

### Evidence

- Versioned data/model/pipeline lineage.
- Automated train → evaluate → register → promote workflow.
- Evaluation gate that blocks a regression.
- Rollback and reproducibility report.

## Stage 11 — Multi-Tenancy and Security Isolation

**Goal:** operate shared AI infrastructure without allowing one team or workload to compromise another team's security, availability or resource allocation.

### Learn

- Kubernetes namespaces, RBAC, ResourceQuota and LimitRange.
- NetworkPolicy and service identity.
- Pod security, admission policy and workload identity.
- GPU quotas, scheduling priority, fair sharing and noisy-neighbour containment.
- vClusters and virtual control-plane trade-offs.
- Storage, secrets, model endpoint and data-plane isolation.
- Tenant-specific budgets, audit and data residency.
- Soft versus hard multi-tenancy and when dedicated clusters are warranted.

### Practice

Create two isolated team environments in one cluster. Apply RBAC, resource quotas, network policies, storage boundaries and GPU scheduling policies. Run a noisy or runaway workload for Team A and demonstrate that Team B's inference service retains its resource allocation and service objectives. Test cross-tenant access attempts and record any residual shared-kernel, shared-node or control-plane risks.

### Evidence

- Threat model and tenant isolation architecture.
- Access-control and network-policy tests.
- Noisy-neighbour/fairness test.
- Audit and incident-response evidence.
- Explicit decision on namespace isolation, vCluster or dedicated-cluster boundaries.

## Stage 12 — Internal Developer Platforms (IDPs)

**Goal:** provide a self-service, policy-governed experience so AI/ML engineers can provision supported environments without opening infrastructure tickets for every routine task.

### Learn

- Platform engineering, paved roads and developer experience (DevEx).
- Backstage software catalog, templates/scaffolder and plugin model.
- Kubernetes operators/controllers and platform APIs.
- Self-service environment provisioning, approvals, quotas and lifecycle.
- GPU notebook environments, PersistentVolumeClaims and storage lifecycle.
- Standard templates for model serving, training jobs, data pipelines and evaluations.
- Golden paths, documentation, ownership, service health and platform adoption metrics.

### Practice

Build a small Backstage portal or equivalent self-service interface. Let a user request an approved notebook environment with a selected CPU/GPU profile, storage size and time-to-live. The workflow must enforce team quotas, approval policy where necessary, namespace and identity boundaries, storage limits, and automatic cleanup. Add at least one template for a model-serving or training workload.

### Evidence

- Self-service portal and template definitions.
- Provision/deprovision workflow.
- Policy and quota enforcement tests.
- Developer journey and platform operations documentation.
- Platform adoption and provisioning-time measures.

---

## Final project — Self-Service AI Platform

Integrate the twelve stages into one coherent platform. A team member should be able to request a governed environment, train or fine-tune a model, register and cache its artifacts, deploy it behind a serving endpoint, monitor GPU and application behaviour, understand its cost, and promote changes only after evaluation.

The platform should demonstrate:

- Infrastructure as code and reproducible cluster provisioning.
- GPU scheduling, quotas and appropriate isolation.
- A distributed training or fine-tuning workflow with checkpoint/recovery.
- A model registry and shared artifact cache.
- A scalable serving endpoint with load-aware scaling and a safe rollout.
- A vector/knowledge retrieval service with a measured scale-out design.
- Incremental document/embedding/graph update pipeline.
- Per-tenant cost and resource attribution.
- GPU/application observability and an incident runbook.
- Evaluation-gated model promotion and rollback.
- Multi-tenant access, network and workload isolation.
- A self-service developer portal with approved templates and lifecycle management.

### Architecture defence

Be able to explain the system's scheduling model, hardware/network assumptions, distributed training strategy, retrieval scaling limits, artifact lifecycle, serving SLOs, autoscaling behaviour, data freshness model, GPU economics, observability strategy, tenant isolation and platform developer experience. Document what you deliberately did not build and why.

## Resource catalogue — starting points

These are official documentation entry points and resource candidates, not a frozen tool/version mandate. At the start of each stage, check current release documentation, compatibility matrices, supported hardware and deprecation notices before choosing versions.

### GPU, Kubernetes and infrastructure

- [NVIDIA GPU Operator](https://docs.nvidia.com/datacenter/cloud-native/gpu-operator/latest/)
- [NVIDIA GPU Operator — MIG](https://docs.nvidia.com/datacenter/cloud-native/gpu-operator/latest/gpu-operator-mig.html)
- [NVIDIA GPU Operator — GPU sharing/time-slicing](https://docs.nvidia.com/datacenter/cloud-native/gpu-operator/latest/gpu-sharing.html)
- [Terraform documentation](https://developer.hashicorp.com/terraform/docs)
- [Kubernetes scheduling](https://kubernetes.io/docs/concepts/scheduling-eviction/)
- [Kubernetes multi-tenancy](https://kubernetes.io/docs/concepts/security/multi-tenancy/)

### Distributed training and networking

- [Ray Train](https://docs.ray.io/en/latest/train/)
- [PyTorch DistributedDataParallel](https://docs.pytorch.org/docs/stable/notes/ddp.html)
- [PyTorch FSDP2](https://docs.pytorch.org/docs/main/distributed.fsdp.fully_shard.html)
- [DeepSpeed](https://www.deepspeed.ai/)
- [Slurm documentation](https://slurm.schedmd.com/documentation.html)
- [NVIDIA NCCL documentation](https://docs.nvidia.com/deeplearning/nccl/user-guide/docs/)
- [NVIDIA Magnum IO](https://developer.nvidia.com/magnum-io)

### Vector infrastructure and model artifacts

- [Milvus architecture](https://milvus.io/docs/architecture_overview.md)
- [Milvus DiskANN](https://milvus.io/docs/disk_index.md)
- [Qdrant documentation](https://qdrant.tech/documentation/)
- [MLflow Model Registry](https://mlflow.org/docs/latest/ml/model-registry/)
- [Hugging Face Hub documentation](https://huggingface.co/docs/hub/)
- [Amazon S3 multipart uploads](https://docs.aws.amazon.com/AmazonS3/latest/userguide/mpuoverview.html)
- [OCI image and distribution specifications](https://opencontainers.org/)

### Serving, data and platform operations

- [KServe documentation](https://kserve.github.io/website/)
- [KServe generative inference autoscaling](https://kserve.github.io/website/docs/model-serving/generative-inference/autoscaling)
- [vLLM documentation](https://docs.vllm.ai/)
- [SGLang documentation](https://docs.sglang.ai/)
- [Karpenter documentation](https://karpenter.sh/docs/)
- [KEDA documentation](https://keda.sh/docs/)
- [Apache Spark Structured Streaming](https://spark.apache.org/docs/latest/streaming/index.html)
- [Ray Data](https://docs.ray.io/en/latest/data/)
- [Feast documentation](https://docs.feast.dev/)
- [DVC documentation](https://dvc.org/doc)

### FinOps, observability, security and IDP

- [NVIDIA DCGM Exporter](https://docs.nvidia.com/datacenter/cloud-native/gpu-telemetry/latest/dcgm-exporter.html)
- [OpenTelemetry concepts](https://opentelemetry.io/docs/concepts/)
- [Prometheus documentation](https://prometheus.io/docs/)
- [Grafana documentation](https://grafana.com/docs/)
- [Backstage software templates](https://backstage.io/docs/features/software-templates/)
- [Backstage Kubernetes plugin](https://backstage.io/docs/features/kubernetes/)

## Completion standard

This track is complete only when the final platform project is reproducible, its main failure modes have been tested, cost and performance claims are supported by measurements, and the architecture defence explains the trade-offs. Reading the documentation or deploying a demo once is not sufficient.

A stage may be marked **hardware-dependent** when a specialised GPU, RDMA fabric or multi-node cluster is unavailable. In that case, complete the architecture and measurement design, run the closest reproducible lower-cost lab, and record what still needs validation on the target hardware.
