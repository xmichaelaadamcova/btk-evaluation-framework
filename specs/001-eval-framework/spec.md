# Feature Specification: Unified Evaluation Framework

**Feature Branch**: `N/A (wrapper repo)`
**Created**: 2026-04-08
**Status**: Draft
**ENGID Initiative**: None
**Epic**: Pending creation
**Input**: User description: "investigate possible already existing approaches in our evaluation tools, identify use cases for evaluation and design proper tooling for robust benchmarking framework supporting ONNX, Ambarella, Rockchip, NXP backends with RPC endpoint, streaming image loading, documented datasets, and uniform machine-parsable reports"

## Existing Landscape

The following child repositories already provide relevant building blocks:

| Repository | Relevant Capability | Gap |
|---|---|---|
| `eval-system-proto` | gRPC service definitions: Extractor, Identification, Matcher | Backends are IFace/FAISS only; no Ambarella/Rockchip/NXP |
| `inno-eval` | Core statistics, reports, pipeline orchestration, dataset readers | Not a standalone service; no RPC server |
| `inno-alfred` | YAML-driven accuracy testing, IFace annotation stages | IFace-specific; no pluggable backend |
| `inno-batman` | Dataset conversion, DVC import, external annotator CSV format | Tool for production teams; not an evaluation service |
| `inno-face-evaluation` | Face identification/verification YAML config pipeline | Face-only; no embedded hardware backends |
| `inno-fingerprint-evaluation` | Fingerprint identification pipeline | Fingerprint-only |
| `inno-evalibrary` | Reference gRPC system implementations (dummy, IFace, native) | Examples only; not production-ready |
| `sfe_toolkit` | ONNX-backed inference for 7+ modalities | Rust library; no evaluation orchestration |

The new framework extends and unifies these rather than replacing them.

---

## User Scenarios & Testing

### User Story 1 - Benchmark a Model on Target Hardware (Priority: P1)

An evaluation engineer measures a model's accuracy on a specific hardware backend
(ONNX CPU as baseline, then Ambarella, Rockchip, or NXP) using a standard benchmark
dataset. A single configuration change swaps the backend; the evaluation flow and
report format remain identical.

**Why this priority**: This is the core value proposition — enabling before/after
integration accuracy measurement across compute backends with comparable results.

**Independent Test**: Run an evaluation on the visa-to-visa dataset with the ONNX CPU
backend and verify a complete report with FRR@FAR metrics is produced.

**Acceptance Scenarios**:

1. **Given** an ONNX CPU backend and the visa-to-visa dataset configured, **When** the
   user submits an evaluation run via the RPC endpoint, **Then** a report is produced
   with accuracy metrics (FRR@FAR, ROC curve) matching the known ONNX CPU baseline.
2. **Given** the same dataset and scenario with an Ambarella backend configured,
   **When** the evaluation runs, **Then** the report uses identical field names and
   structure as the ONNX CPU report, enabling direct comparison.
3. **Given** an unreachable or misconfigured backend, **When** an evaluation is
   submitted, **Then** a clear error is returned identifying the backend and the
   configuration issue, with no partial or corrupt report written.

---

### User Story 2 - Run a Quick Model Check in Under 10 Minutes (Priority: P2)

A developer iterating on a model selects the designated fast dataset for that model
and gets an accuracy signal within 10 minutes without running the full benchmark suite.

**Why this priority**: Fast feedback loops are critical during model development and
prevent bottlenecks when engineers need rapid iteration signals.

**Independent Test**: Run the fast dataset for any registered model; verify completion
within 10 minutes and a valid report is produced.

**Acceptance Scenarios**:

1. **Given** a model with a registered fast dataset, **When** a fast evaluation is
   requested, **Then** it completes within 10 minutes on reference hardware and
   produces a complete report.
2. **Given** a model without a fast dataset defined, **When** a fast evaluation is
   requested, **Then** the system responds with the available datasets for that model
   and their estimated run times.

---

### User Story 3 - Discover Datasets and Their Purpose (Priority: P3)

A new team member (or CI system) queries the dataset catalog to find which datasets
cover which evaluation scenarios, their modality, and whether they are designated
for periodic benchmarking.

**Why this priority**: Without a discoverable catalog, teams use the wrong datasets
or duplicate effort creating new ones; this is a known friction point.

**Independent Test**: Query the dataset catalog and verify every entry has all
required documentation fields populated.

**Acceptance Scenarios**:

1. **Given** the dataset catalog, **When** it is queried, **Then** each dataset entry
   includes: name, description, evaluation scenario, modality, annotation format,
   approximate run time, and periodic-benchmarking flag.
2. **Given** the catalog, **When** filtered by scenario (e.g., age-related), **Then**
   only datasets tagged for that scenario are returned.
3. **Given** a newly registered dataset missing required fields, **When** it is
   validated, **Then** registration is rejected with the list of missing fields.

---

### User Story 4 - Evaluate at Scale on a Resource-Constrained Device (Priority: P4)

An integration engineer runs a large-scale evaluation on an embedded device with
limited RAM. The framework streams images in configurable batches so that evaluation
is possible even when the full dataset does not fit in memory.

**Why this priority**: Embedded targets (Ambarella, Rockchip, NXP) have constrained
memory; bulk dataset loading is not feasible on these devices.

**Independent Test**: Run an evaluation where the dataset size exceeds available
device RAM; verify the run completes without out-of-memory failure.

**Acceptance Scenarios**:

1. **Given** a dataset larger than available device RAM and streaming enabled,
   **When** the evaluation runs, **Then** images are delivered in configurable
   batches and the full evaluation completes without memory errors.
2. **Given** a streaming evaluation interrupted mid-stream, **Then** the error is
   reported with the index of the last successfully processed image.

---

### User Story 5 - Integrate Evaluation into CI/CD (Priority: P5)

A DevOps engineer consumes evaluation reports in an automated pipeline. All reports
— regardless of modality, scenario, or backend — share a uniform schema and are
machine-parsable without custom per-modality parsing logic.

**Why this priority**: Uniform, parsable reports enable automated regression
detection; non-uniform reports require manual inspection per modality.

**Independent Test**: Parse a report file programmatically and assert all expected
metric fields (FRR, FAR, thresholds, metadata) are present with consistent keys.

**Acceptance Scenarios**:

1. **Given** reports from two different backends for the same model/dataset/scenario,
   **When** they are compared programmatically, **Then** all metric keys match and
   differences are expressed as deltas on the same fields.
2. **Given** a completed evaluation of any modality or scenario, **When** the report
   is parsed, **Then** it conforms to the shared report schema with no extra
   custom parsing required.

---

### Edge Cases

- What happens when the inference backend returns no result for an image (extraction failure)?
- How are corrupted or missing images handled mid-stream?
- What if two backends produce templates with different vector dimensionalities — can their scores still be compared?
- How are evaluation results stored if the target device has no persistent storage?

---

## Requirements

### Functional Requirements

- **FR-001**: The framework MUST expose a gRPC RPC endpoint that accepts image
  batches and evaluation configuration and returns structured evaluation results,
  extending the existing `eval-system-proto` service definitions.
- **FR-002**: The framework MUST support a pluggable inference backend interface
  with two integration patterns: (a) **SDK-linked** — ONNX Runtime (CPU and GPU)
  is linked directly into the evaluator as a library; (b) **Network service** —
  Ambarella, Rockchip, and NXP targets expose a gRPC/TCP inference server on-device
  that the evaluator connects to over the network. The backend interface contract
  MUST be identical from the evaluator's perspective regardless of integration
  pattern.
- **FR-003**: The backend MUST be selectable via configuration file or CLI flag with
  no code changes required to switch between backends.
- **FR-004**: The framework MUST support streaming image loading, delivering images
  in configurable batch sizes to support evaluation on memory-constrained devices.
- **FR-005**: Evaluation datasets MUST be stored in a dedicated, persistent, shared
  location accessible to all evaluation targets.
- **FR-006**: Each dataset MUST be registered in a dataset catalog with: name,
  description, evaluation scenario, modality, annotation format, approximate run
  time, and a flag indicating suitability for periodic benchmarking.
- **FR-007**: The framework MUST support the following evaluation scenarios out of
  the box: visa-to-visa, visa-to-wild, and age-related.
- **FR-008**: For each registered model, a fast dataset MUST be designated that
  completes evaluation in ≤10 minutes on reference hardware (ONNX CPU).
- **FR-009**: All evaluation reports MUST conform to a shared schema, be
  machine-parsable (JSON primary format), and include: backend identifier, dataset
  name, scenario, model identifier, timestamp, and all task-specific metrics.
- **FR-010**: The framework SHOULD additionally produce human-readable reports
  (Markdown or plain text) alongside the machine-parsable output.
- **FR-011**: The framework MUST support evaluation for any modality for which an
  inference backend is configured; it MUST NOT be limited to face biometrics.
- **FR-012**: ONNX Runtime CPU results MUST serve as the canonical accuracy baseline;
  the report format MUST support expressing per-metric delta between a run and its
  designated baseline.

### Key Entities

- **EvaluationRun**: A single benchmark execution combining a backend, dataset,
  scenario, model, and producing a report.
- **InferenceBackend**: A configured compute target — one of ONNX CPU, ONNX GPU,
  Ambarella, Rockchip, NXP.
- **Dataset**: A named, versioned collection of annotated images with documented
  purpose, scenario, and modality.
- **EvaluationScenario**: A named evaluation protocol: visa-to-visa, visa-to-wild,
  age-related, or custom.
- **EvaluationReport**: Structured JSON output from a run containing metrics,
  backend metadata, and optional baseline delta.
- **DatasetCatalog**: A registry of all available datasets with their metadata,
  scenario tags, and run-time estimates.

---

## Success Criteria

### Measurable Outcomes

- **SC-001**: An end-to-end evaluation run on the visa-to-visa scenario completes and
  produces a valid report within 30 minutes on any supported backend.
- **SC-002**: The designated fast dataset for any registered model completes
  evaluation in ≤10 minutes on reference hardware (ONNX CPU).
- **SC-003**: Reports from any two supported backends for the same model/dataset/
  scenario share identical metric field names, enabling diff-free programmatic
  comparison.
- **SC-004**: 100% of datasets in the catalog have all required documentation fields
  populated at registration time.
- **SC-005**: Streaming evaluation successfully processes a dataset larger than
  available device RAM on at least one resource-constrained target without failure.
- **SC-006**: A new engineer locates the correct dataset for a given evaluation
  scenario in ≤5 minutes using the dataset catalog.

---

## Assumptions

- The existing gRPC service definitions in `eval-system-proto` are the foundation
  for the RPC endpoint and will be extended, not replaced.
- ONNX Runtime CPU is the canonical accuracy baseline; deviations on other backends
  are expected and measured, not treated as errors.
- The existing NAS storage (`/mnt/nas.brno/image_db` or equivalent) is the target
  persistent dataset location; cloud storage is out of scope for v1.
- Dataset versioning continues via DVC, consistent with existing tooling in
  `inno-batman` and `inno-alfred`.
- "Any modality" is scoped to modalities already supported by `sfe_toolkit`: face,
  iris, palm, person, object, visual code, and tattoo.
- The ONNX GPU backend targets CUDA-capable devices; AMD/ROCm is out of scope.
- `inno-eval` continues to provide the statistics and reporting layer; this framework
  adds the backend-abstraction and RPC service layer on top of it.
