<h1 align="center">Marouane Achbari · Marwan ACH</h1>

<p align="center">
  <b>Senior Java Engineer · DevSecOps · PhD Candidate in AI &amp; Cybersecurity</b><br>
  <i>Ten years of shipping Java to production. Now teaching machines to detect attacks and fix them on their own.</i>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Java-8%20→%2011%20→%2017%20→%2021-ED8B00?logo=openjdk&logoColor=white" alt="Java 8 to 21">
  <img src="https://img.shields.io/badge/Spring%20Boot-6DB33F?logo=springboot&logoColor=white" alt="Spring Boot">
  <img src="https://img.shields.io/badge/Kubernetes-326CE5?logo=kubernetes&logoColor=white" alt="Kubernetes">
  <img src="https://img.shields.io/badge/DevSecOps-shift--left-critical" alt="DevSecOps">
  <img src="https://img.shields.io/badge/PhD-AI%20%C3%97%20Cybersecurity%20(year%203)-6f42c1" alt="PhD year 3">
  <img src="https://img.shields.io/badge/Ph.D.-Mohammed%20V%20University%20%C2%B7%20IPSS%20Lab-006233" alt="Ph.D., Mohammed V University, IPSS Lab">
  <img src="https://img.shields.io/badge/M.S.%20Software%20Engineering-Arizona%20State%20University-8C1D40" alt="M.S. Software Engineering, Arizona State University">
  <img src="https://img.shields.io/badge/open%20to-collaborations-success" alt="Open to collaborations">
</p>

<p align="center">
  <a href="https://www.researchgate.net/profile/Marouane-Achbari-2"><img src="https://img.shields.io/badge/ResearchGate-Marouane%20Achbari-00CCBB?logo=researchgate&logoColor=white" alt="ResearchGate"></a>
</p>

---

```java
public record Engineer(String name, int yearsInJava, List<String> javaVersions, String research) {}

var me = new Engineer(
    "Marouane Achbari",
    10,
    List.of("8", "11", "17", "21"),          // lambdas → modules → records → virtual threads
    "AI-driven attack detection & automatic remediation"
);
```

## 🎓 Education

| Degree | Field | Institution |
|---|---|---|
| **Ph.D.** (third year, in progress) | Artificial Intelligence &amp; Cybersecurity · IPSS Lab | Mohammed V University in Rabat |
| **M.S.** | Software Engineering | Arizona State University |

📄 Publications and preprints: **[ResearchGate](https://www.researchgate.net/profile/Marouane-Achbari-2)**

## 🔬 Research: detect → decide → remediate

I'm in the **third year of a PhD in Artificial Intelligence and Cybersecurity** at **Mohammed V University in Rabat**, in the **IPSS Lab**. My work closes the loop between *seeing* an attack and *fixing* it, without waiting for a human at 3 a.m.

```mermaid
flowchart LR
    A[Telemetry<br/>logs · traces · CVE feeds] --> B[AI detection<br/>anomaly + LLM triage]
    B --> C{Risk & confidence}
    C -- high --> D[Automatic remediation<br/>patch · rollback · isolate]
    C -- uncertain --> E[Human-in-the-loop<br/>explained alert]
    D --> F[Verify in CI/CD<br/>tests · policy · SAST/DAST]
    E --> F
    F --> A
```

**Research interests:** ML/LLM-based intrusion and anomaly detection · automated vulnerability remediation · AI agents with guardrails (harnesses, evals, sandboxes) · securing the ML supply chain.

## 🧰 What I build with

| Area | Stack |
|---|---|
| **Backend (10 yrs)** | Java 8 / 11 / 17 / 21 · Spring Boot · Spring Security · Microservices · REST · Kotlin · Go |
| **Frontend** | Angular · TypeScript |
| **DevOps** | Docker · Kubernetes · OpenShift · Terraform (AWS) · CI/CD · GitOps · Observability |
| **DevSecOps** | Shift-left security · SAST / DAST · dependency & container scanning · secrets hygiene · policy as code |
| **AI engineering** | AI harnesses & agents · evals · LLM fine-tuning (LoRA / QLoRA, SFT, preference tuning) · RAG |

## 🌍 Open-source contributions

| Project | Contribution | Status |
|---|---|---|
| [CrossGL/crosstl](https://github.com/CrossGL/crosstl) | Metal codegen: scalar geometric calls ([#3249](https://github.com/CrossGL/crosstl/pull/3249)) | ✅ merged |
| [CrossGL/crosstl](https://github.com/CrossGL/crosstl) | CUDA: 64-bit `uint64_t` atomics ([#5220](https://github.com/CrossGL/crosstl/pull/5220)) | 🔄 in review |
| [Soup](https://github.com/MakazhanAlpamys/Soup) (LLM fine-tuning from one YAML) | Judge-URL diagnostics + regression tests ([#2253](https://github.com/MakazhanAlpamys/Soup/pull/2253), landed via #3295) | ✅ on main · credited in CONTRIBUTORS |

## 📂 Featured work

- **DevOps / Cloud:** [devops-capstone-project](https://github.com/ma7bor/devops-capstone-project) · [CI-CD-pipelines-project](https://github.com/ma7bor/CI-CD-pipelines-project) · [Build-and-Deploy-a-Guestbook-App](https://github.com/ma7bor/Build-and-Deploy-a-Guestbook-App-Public) · [deployCrudAppK8s](https://github.com/ma7bor/deployCrudAppK8s)
- **Infrastructure as Code:** [EC2-terraform](https://github.com/ma7bor/EC2-terraform) · [s3-bucket-operations](https://github.com/ma7bor/s3-bucket-operations) · [configureEc2-withVolume](https://github.com/ma7bor/configureEc2-withVolume)
- **Kubernetes:** [mongodb_k8s](https://github.com/ma7bor/mongodb_k8s) · [nginx-k8s](https://github.com/ma7bor/nginx-k8s) · [mysql-init-backup-k8s](https://github.com/ma7bor/mysql-init-backup-k8s)
- **Java & Spring Boot:** [Springboot-login-logout-restapi](https://github.com/ma7bor/Springboot-login-logout-restapi) · [Springboot-mongodb-angularCRUD](https://github.com/ma7bor/Springboot-mongodb-angularCRUD) · [fundsTransfer](https://github.com/ma7bor/fundsTransfer) · [refactoring](https://github.com/ma7bor/refactoring)

## 🤝 Let's talk about

Secure Java platforms at scale · self-healing pipelines · AI agents that are safe to give a terminal to · fine-tuning models on a budget.

<p align="center"><i>"The best incident is the one that was fixed before anyone got paged."</i></p>
