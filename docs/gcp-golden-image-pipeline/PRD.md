# Product Requirements Document: Automated 3-Tier GCP VM Golden Image Pipeline

* **Version:** 2.0 (Final — Engineering Ready, Post-Goldfish Review)
* **Target Platform:** Google Cloud Platform (Compute Engine) — Linux & Windows
* **Orchestration:** GitHub Actions + GCP Cloud Build Private Pools + HashiCorp Packer

---

## 1. Executive Summary & Problem Statement

The Central Platform team publishes hardened Linux and Windows Golden Images (Tier 1) monthly. Layering team-wide tooling (Tier 2) and service-specific dependencies (Tier 3) onto those base images manually introduces configuration drift, slows security patching, and creates inconsistent VM baselines across services.

This product delivers an automated, immutable, 3-tier VM image factory that:
1. Detects new monthly (or hotfix) Tier 1 Platform images across **Linux and Windows**.
2. Builds, verifies (pre- and post-finalization), and gates **Tier 2 Team Golden Images**.
3. Fans out to build, verify, and independently promote **Tier 3 Service VM Images**, opening automated GitOps PRs with immutable Image IDs in downstream service repositories.

---

## 2. Goals, Non-Goals & Success Metrics

### Goals
* **Zero-touch monthly cadence:** Detect Tier 1 releases and produce verified Tier 2 candidates automatically within 24 hours.
* **Dual-OS parity:** First-class, standardized pipelines for both Linux and Windows images.
* **Strict immutability:** No in-place patching of running VMs; all OS, team-tool, and service-dependency updates flow through image rebuilds.
* **Isolated blast radius:** A failing Tier 3 service build never blocks security patches for healthy services.
* **Fast recovery:** Sub-5-minute rollback for any faulty Tier 2 or Tier 3 image.

### Non-Goals (v1)
* Multi-cloud image builds (AWS/Azure).
* Automated production VM rollouts (this pipeline stops at opening a GitOps PR with the pinned Image ID; existing deployment pipelines handle progressive rollout).
* Real-time (<5 min) event-driven Tier 1 detection via Eventarc (deferred to v2; v1 uses daily polling + manual hotfix dispatch).

### Success Metrics (SLAs / SLOs)
| Metric | Target |
|---|---|
| **Tier 1 Detection Latency (Standard)** | <= 24 hours (daily cron); <= 5 minutes via manual Hotfix dispatch |
| **Tier 2 Build, Verify & Promote Time** | <= 35 min (Linux), <= 50 min (Windows, including `GCESysprep` + clone) |
| **Tier 3 Fan-Out Build Time** | <= 30 min per service (parallelized via GitHub Actions matrix) |
| **Pipeline Build Success Rate** | >= 98% (excluding legitimate CVE or smoke-test failures) |
| **Rollback Execution Time** | <= 5 minutes (Demote workflow + Git revert) |
| **Orphaned / Unmanaged Image Leakage** | 0% (100% of images tracked by lifecycle labels and protected GC) |

---

## 3. System Architecture, Topology & Contracts

### 3.1 GCP Project & Repository Topology
* **GCP Projects:**
  * `platform-images-prod` (Central Platform): Hosts Tier 1 images (`platform-golden-{linux|windows}`). Grants `roles/compute.imageUser` to the Team Image Factory project.
  * `team-image-factory` (Owned by your team): Hosts Cloud Build Private Pools, ephemeral builder/test VMs, Tier 2 & Tier 3 custom images, and the GCS SBOM/audit bucket. Grants `roles/compute.imageUser` to downstream service projects.
  * `svc-{name}-{env}` (Service Projects): Consume promoted Tier 3 images via immutable Image URIs.
* **Repository Strategy (Monorepo Factory + Polyrepo Deployments):**
  * **`team-image-factory` (Monorepo):** Contains Tier 2 Packer templates, shared Bash/PowerShell modules, Tier 3 service dependency overlays, `.cve-ignore`, GitHub Actions workflows, and `services-registry.yaml`.
  * **Service Deployment Repos (Polyrepo):** Each service owns its deployment repo containing a standardized machine-readable pin file (`image-pin.auto.tfvars` for Terraform or `image.yaml`).

### 3.2 3-Tier Cascade Flow
```text
[Tier 1: Platform Golden Image] (platform-images-prod / platform-golden-{linux|windows})
        |
        v (Daily GitHub Actions Cron OR Manual Hotfix Dispatch)
[Tier 2 Pipeline: GitHub Actions] --(WIF)--> [GCP Cloud Build Private Pool (Packer)]
        |                                       |- Stage 1: Provision + Secret Scrub + Finalize (cloud-init / GCESysprep)
        |                                       |- Captures CANDIDATE image
        |                                       `- Stage 2: Ephemeral Test VM (Boot + Goss/Pester + Trivy rootfs scan)
        v
[GitHub Actions Promotion Gate] (Fixed wait timer + Peer Approval; timer bypassed on Hotfix)
        |
        v (Clones CANDIDATE -> PROMOTED in family team-golden-{linux|windows}; deletes CANDIDATE)
[Tier 3 Fan-Out: GitHub Actions Matrix via services-registry.yaml]
        | (Independent per service)             |- Stage 1: Provision service deps + Secret Scrub + Finalize
        |                                       |- Stage 2: Ephemeral Test VM (Service Smoke + Trivy rootfs scan)
        |                                       `- Clones CANDIDATE -> PROMOTED in family svc-{name}-{os}
        v
[GitOps Pinning (GitHub App)] --> Automated PR per service repo updating image-pin.auto.tfvars / image.yaml
```

### 3.3 Dual-OS Build Specifications & Guardrails
| Capability | Linux Track | Windows Track |
|---|---|---|
| **Packer Communicator** | SSH over IAP Tunnel | WinRM over HTTPS + IAP Tunnel (`winrm_timeout: 15m`) |
| **Builder Disk Type** | `pd-ssd` (min 20 GB) | `pd-ssd` (min 60 GB — mandatory to prevent `GCESysprep` timeouts) |
| **Provisioning** | Modular versioned Bash scripts | Modular versioned PowerShell scripts |
| **Secret Handling** | `tmpfs` (RAM-only mount), unmounted pre-capture | In-memory PowerShell variables, scrubbed pre-capture |
| **Image Finalization** | `cloud-init clean`, clear `/tmp`, shell history, SSH host keys | `GCESysprep`, clear `%TEMP%`, PowerShell history, event logs |
| **Post-Capture Verification** | Ephemeral test VM running Goss / PyTest + Trivy `rootfs` | Ephemeral test VM running Pester + Trivy `rootfs` |

---

## 4. Domain Model, Naming & Lifecycle State Machine

### 4.1 Strict Naming Convention
GCP enforces lowercase letters, numbers, and hyphens (max 63 characters).
* **Tier 2:** `t2-{os}-{YYYYMMDD}-{shortsha}` (e.g., `t2-linux-20261206-a1b2c3d`)
* **Tier 3:** `t3-{svc}-{os}-{YYYYMMDD}-{shortsha}` (e.g., `t3-orders-linux-20261206-a1b2c3d`)
* **Candidate Suffix:** Append `-cand` during verification (e.g., `t2-linux-20261206-a1b2c3d-cand`).

### 4.2 Image Lifecycle State Machine
Every image carries standardized GCP labels: `tier` (`t2`|`t3`), `os` (`linux`|`windows`), `source-image-id`, `git-sha`, `build-type` (`scheduled`|`hotfix`|`independent`), and `lifecycle-state`.

| State | GCP Representation | Transition Mechanics |
|---|---|---|
| **`BUILDING`** | Ephemeral builder VM in Cloud Build Private Pool | Pipeline start. |
| **`CANDIDATE`** | Custom image created with `-cand` suffix (no production family) | Stage 1 Packer build + finalization succeeds. |
| **`PROMOTED`** | **Cloned** into a new GCP image attached to the production Image Family (`gcloud compute images create --source-image=<cand> --family=<family>`), followed by deletion of the `-cand` image | Stage 2 post-capture boot/smoke tests + CVE gate pass (+ Human/Wait gate for Tier 2). |
| **`DEPRECATED`** | GCP `deprecate` status set (excluded from Image Family resolution) | Age > 90 days **OR** manual Demote workflow. |
| **`DELETED`** | Permanently removed from GCP | Age > 180 days **AND** verified not referenced by any active MIG, Instance Template, or VM across service projects. |

---

## 5. Functional Requirements

### FR-1: Tier 1 Detection & Triggering
* **FR-1.1:** A daily GitHub Actions cron workflow shall query `platform-golden-linux` and `platform-golden-windows` in `platform-images-prod` and compare the resolved Image ID against the latest `PROMOTED` Tier 2 image's `source-image-id` label.
* **FR-1.2:** If a delta is detected, the workflow shall automatically trigger the Tier 2 build for the corresponding OS track.
* **FR-1.3:** Authorized engineers shall be able to trigger an expedited `workflow_dispatch` with `build_type=hotfix` to immediately initiate a Tier 1 -> Tier 2 -> Tier 3 cascade.

### FR-2: Two-Stage Build, Verification & Tier 2 Promotion Gate
* **FR-2.1 (Stage 1 — In-Build Assertions):** Packer shall execute provisioning scripts, verify zero credential files/history remain on disk, run OS finalization (`cloud-init clean` or `GCESysprep`), and capture the `CANDIDATE` image.
* **FR-2.2 (Stage 2 — Post-Capture Verification):** The pipeline shall boot an ephemeral test VM from the `CANDIDATE` image to validate that finalization did not break OS boot, then execute:
  1. **Smoke Tests:** Goss/PyTest (Linux) or Pester (Windows) verifying services, agents, and package versions.
  2. **CVE & SBOM Scan:** Run Trivy in `rootfs` mode inside the test VM, upload the SBOM (CycloneDX/SPDX) and JSON report to GCS, and fail if any Critical or High CVE *with a fix available* lacks a valid `.cve-ignore` waiver.
  3. **Teardown:** Destroy the ephemeral test VM regardless of pass/fail status.
* **FR-2.3 (Tier 2 Gate):** Upon passing Stage 2, the workflow shall pause at a **GitHub Actions Environment Gate** configured with a fixed wait timer (e.g., 4 hours) and required peer approval before cloning `CANDIDATE` -> `PROMOTED` and fanning out to Tier 3. In `hotfix` mode, a separate `tier2-hotfix` environment bypasses the wait timer and requires single-approver sign-off.

### FR-3: Tier 3 Fan-Out, Independent Promotion & GitOps Pinning
* **FR-3.1:** Tier 2 promotion shall read `services-registry.yaml` and dispatch a parallelized GitHub Actions matrix for all services matching that OS track.
* **FR-3.2:** Each Tier 3 job shall build against the latest `PROMOTED` Tier 2 image, execute Stage 1 + Stage 2 verification, and promote **independently** (a failure in Service A never blocks Service B).
* **FR-3.3:** Upon Tier 3 promotion, a dedicated **GitHub App** (`contents: write`, `pull-requests: write`) shall open or update a PR in the service's `deployment_repo`, updating `pin_file_path` with the immutable Image ID and attaching the SBOM/CVE summary in the PR description.

### FR-4: Independent Rebuilds & Rollback
* **FR-4.1:** Merging changes to Tier 2 or Tier 3 overlays in the monorepo shall trigger independent builds against the current upstream `PROMOTED` image without waiting for Platform's monthly release.
* **FR-4.2:** A `demote-image` GitHub Actions workflow shall accept an Image ID, mark it `DEPRECATED` in GCP (immediately reverting the Image Family pointer to the previous `PROMOTED` image), and post an audit alert. Service rollbacks are executed by reverting the GitOps PR.

---

## 6. Security, IAM & Compliance Requirements

### 6.1 Least-Privilege IAM Role Matrix
| Principal | Target Project | Required Roles |
|---|---|---|
| **GitHub Actions WIF SA** | `team-image-factory` | `roles/cloudbuild.builds.editor`, `roles/compute.imageAdmin`, `roles/storage.objectAdmin` (audit bucket) |
| **Cloud Build Private Pool Worker SA** | `team-image-factory` | `roles/compute.instanceAdmin.v1`, `roles/iam.serviceAccountUser`, `roles/iap.tunnelResourceAccessor`, `roles/secretmanager.secretAccessor` |
| **Cloud Build Private Pool Worker SA** | `platform-images-prod` | `roles/compute.imageUser` |
| **GC Workflow SA** | `svc-{name}-{env}` | `roles/compute.viewer` (inspect active MIGs/Templates/VMs) |
| **GC Workflow SA** | `team-image-factory` | `roles/compute.imageAdmin` |

### 6.2 Security Controls
* **Zero Long-Lived Credentials:** OIDC Workload Identity Federation (WIF) for GitHub Actions -> GCP; dedicated GitHub App for cross-repo PRs. No JSON keys or PATs.
* **Private Network Isolation:** All Packer builder and ephemeral test VMs run inside Cloud Build Private Pools with no external IPs; outbound package access routes through Cloud NAT or internal Artifact Registry mirrors.
* **Auditable CVE Waivers:** `.cve-ignore` entries require `cve_id`, `justification`, `approver`, and `expiry_date` (hard cap: 30 days). Expired waivers automatically fail the build.

---

## 7. Non-Functional Requirements

* **Concurrency & Orphan Prevention:** GitHub Actions `concurrency` groups per `(tier, os, service)` must set `cancel-in-progress: false` on active Packer/Cloud Build jobs so running builder VMs are never orphaned. Only jobs idling at the human approval gate may be superseded by a `hotfix`.
* **Observability & Alerting:** Emit build duration, pass/fail status, CVE counts, and promotion events to Cloud Monitoring and Slack/PagerDuty. Alert immediately on Tier 2 failures or >20% Tier 3 fan-out failure.
* **Automated Garbage Collection:** A weekly GitHub Actions job enforces `DEPRECATED` (90d) and `DELETED` (180d) transitions, skipping any image referenced by an active VM, MIG, or Instance Template.

---

## 8. Phased Rollout Plan

1. **Phase 1 — Foundation & Linux MVP (Weeks 1–3):** Provision `team-image-factory` project, WIF, Cloud Build Private Pools, GitHub App, Tier 2 Linux Packer + 2-stage verification, and 2 pilot Linux Tier 3 services.
2. **Phase 2 — Windows Track Parity (Weeks 4–5):** Implement WinRM-over-IAP, `pd-ssd` guardrails, PowerShell modules, `GCESysprep`, Pester post-capture verification, and 1–2 pilot Windows Tier 3 services.
3. **Phase 3 — Fleet Onboarding & Drills (Weeks 6–8):** Onboard remaining services into `services-registry.yaml`, enable weekly GC, and execute a simulated Zero-Day Hotfix drill and Sub-5-Minute Rollback drill.
