# 🔐 Cloud-Native Supply Chain Security: Syft, Grype & Cosign

[![Security Standard](https://img.shields.io/badge/Security-SLSA%20Level%203-blue?style=for-the-badge&logo=securityscorecard)](https://slsa.dev)
[![SBOM Generator](https://img.shields.io/badge/SBOM-Anchore%20Syft-007ACC?style=for-the-badge)](https://github.com/anchore/syft)
[![Vulnerability Scanner](https://img.shields.io/badge/Scanner-Grype%20%7C%20Trivy-orange?style=for-the-badge)](https://github.com/anchore/grype)
[![Artifact Signing](https://img.shields.io/badge/Cryptographic%20Signing-Sigstore%20Cosign-purple?style=for-the-badge&logo=sigstore)](https://sigstore.dev)
[![Compliance Score](https://img.shields.io/badge/Defender%20Secure%20Score-Lifted%2065%25%20%E2%86%92%2085%25-success?style=for-the-badge)](https://learn.microsoft.com)

Production implementation of modern **Software Supply Chain Security (SSDF / SLSA Level 3)** by **Gunjan Kumar Gaurav** (Cloud and DevOps Engineer).

> 📈 **Measurable Business Impact:**  
> By integrating automated **Syft SBOM generation** and **Cosign cryptographic artifact signing** into build pipelines, our cloud environment compliance score tracked through **Microsoft Defender for Cloud surged from 65% to 85% within two quarters**.

---

## 🏛️ End-to-End Trust Chain Architecture

```mermaid
flowchart LR
    A["Source Code & Dependencies"] --> B["Distroless Minimal Docker Build"]
    B --> C["Syft SBOM Generator<br/>(SPDX & CycloneDX JSON)"]
    C --> D["Grype & Trivy CVE Gate<br/>(Fails on Critical/High)"]
    D --> E["Cosign Cryptographic Signing<br/>(OIDC / Azure Key Vault KMS)"]
    E --> F["OCI Registry / ACR<br/>(Image + Signature + Attached SBOM)"]
    F --> G["Kubernetes Cluster Admission<br/>(Kyverno Policy Enforcer)"]
    G --> H{"Signature & SBOM Valid?"}
    H -- Yes --> I["✅ Deployed to Production"]
    H -- No --> J["❌ Admission Denied & Alert Fired"]
```

---

## 🛠️ Security Framework Tools

| Component | Tool | Standard | Enforcement |
|---|---|---|---|
| **SBOM Engine** | `Anchore Syft` | SPDX 2.3 & CycloneDX 1.5 JSON | Generated on every build |
| **Vulnerability Analysis** | `Anchore Grype` + `Aqua Trivy` | NVD, GHSA, CVE databases | Blocks on CVSS >= 7.0 |
| **Artifact Signing** | `Sigstore Cosign` | Keyless OIDC / Azure Key Vault KMS | Mandatory signature tag |
| **Cluster Admission** | `Kyverno ClusterPolicy` | Zero Trust Pod Admission | Rejects unsigned pods |
| **Compliance Tracking** | `Microsoft Defender for Cloud` | NIST SP 800-218 SSDF | Secure Score Metric |

---

## 📂 Repository Layout

```text
├── azure-pipelines-supply-chain.yml   # Multi-stage Azure DevOps supply chain pipeline
├── .github/workflows/
│   └── supply-chain-security.yml      # GitHub Actions equivalent workflow
├── docker/
│   └── Dockerfile                     # Distroless multi-stage hardened container
├── policies/
│   ├── kyverno-verify-signature.yaml  # Cluster admission rule enforcing signature
│   └── kyverno-require-sbom.yaml      # Cluster admission rule enforcing SBOM attestation
├── scripts/
│   ├── generate-and-sign.sh           # Local pipeline execution utility
│   └── verify-artifact.sh             # Cosign verification script
└── README.md
```

---

## Step-by-Step Execution Guide

### Prerequisites
- **Docker** (`24+`)
- **Syft**, **Grype**, **Trivy**, and **Cosign** CLIs
- **kubectl** (for applying Kyverno admission policies to AKS/Kubernetes)

### Execution Steps
1. **Clone the repository**
   ```bash
   git clone https://github.com/gunjankumargaurav7350/supply-chain-security-sbom-cosign.git
   cd supply-chain-security-sbom-cosign
   ```
2. **Build the hardened distroless container image**
   ```bash
   docker build -f docker/Dockerfile -t my-app:v1.0.0 .
   ```
3. **Verify shell script syntax**
   ```bash
   bash -n scripts/generate-and-sign.sh
   bash -n scripts/verify-artifact.sh
   ```
4. **Generate SPDX SBOM & run Grype + Trivy vulnerability gates**
   ```bash
   chmod +x scripts/*.sh
   ./scripts/generate-and-sign.sh my-app:v1.0.0
   ```
   Outputs `sbom-spdx.json` and scans the SBOM/image for `HIGH`/`CRITICAL` CVEs.
5. **Sign and verify artifact signature with Cosign**
   ```bash
   cosign generate-key-pair
   cosign sign --key cosign.key <registry>/my-app:v1.0.0
   ./scripts/verify-artifact.sh <registry>/my-app:v1.0.0
   ```
6. **Enforce SBOM & signature admission policies on Kubernetes**
   ```bash
   kubectl apply -f policies/kyverno-verify-signature.yaml
   kubectl apply -f policies/kyverno-require-sbom.yaml
   ```
7. **Run via CI/CD**
   - **GitHub Actions:** [.github/workflows/supply-chain-security.yml](./.github/workflows/supply-chain-security.yml)
   - **Azure DevOps:** [azure-pipelines.yml](./azure-pipelines.yml) & [azure-pipelines-supply-chain.yml](./azure-pipelines-supply-chain.yml)

---

## 👤 Author
**Gunjan Kumar Gaurav**  
*Cloud and DevOps Engineer*  
[LinkedIn Profile](https://linkedin.com/in/gunjan-gaurav) • [GitHub](https://github.com/gunjankumargaurav7350)
