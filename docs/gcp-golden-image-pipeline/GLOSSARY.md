# Glossary (Ubiquitous Language)

* **Tier 1 (Platform Golden Image):** Monthly base Compute Engine custom image published by Central Platform in `platform-images-prod` containing hardened OS, baseline security agents, and compliance configurations.
* **Tier 2 (Team Golden Image):** Custom image built from Tier 1 containing shared team-level tooling, monitoring agents, runtime baselines, and common configs required by all services the team owns.
* **Tier 3 (Service VM Image):** Custom image built from Tier 2 containing service-specific dependencies, libraries, and runtime configurations for a single microservice.
* **OS Track (`linux` | `windows`):** Independent build, verification, and Image Family lineage for each operating system. Linux uses SSH + Bash + `cloud-init`; Windows uses WinRM-over-IAP + PowerShell + `GCESysprep`.
* **Image Family:** A GCP Compute Engine mutable pointer (e.g., `team-golden-linux`) that always resolves to the latest non-deprecated, promoted image in that family.
* **Candidate Image (`-cand`):** A newly captured custom image undergoing Stage 2 post-capture boot/smoke/CVE verification, not yet attached to a production Image Family.
* **Promoted Image:** A verified `CANDIDATE` image cloned into a production GCP Image Family (`team-golden-{os}` or `svc-{name}-{os}`).
* **Pinned Image ID:** An immutable, versioned GCP image resource name (e.g., `t3-orders-linux-20261206-a1b2c3d`) committed to a service repo's `image-pin.auto.tfvars` or `image.yaml` file for deterministic rollouts and rollbacks.
* **Soak Window / Promotion Gate:** A controlled pause (fixed wait timer + peer approval in GitHub Actions Environments) between Tier 2 verification passing and fan-out to Tier 3 builds.
* **Hotfix Cascade:** An out-of-band `workflow_dispatch` pipeline execution triggered by a zero-day CVE that bypasses standard monthly scheduling and the Tier 2 wait timer.
* **CVE Waiver (`.cve-ignore`):** A Git-tracked, peer-reviewed, time-boxed exception (max 30 days) permitting a specific Critical/High CVE with a fix available to bypass the promotion gate.
* **Demote Workflow:** An automated GitHub Actions workflow (`demote-image`) that marks a faulty `PROMOTED` image as `DEPRECATED` in GCP, immediately reverting the Image Family pointer to the prior `PROMOTED` image.
