<h1 align="center">Marouane Achbari · Marwan ACH</h1>

<p align="center">
  <b>Senior Java &amp; DevOps Developer · DevSecOps · Oracle Certified (Java SE 17 &amp; 21, Java EE 7) · VMware Spring Certified · PhD Researcher in AI &amp; Cybersecurity · Adjunct Lecturer</b><br>
  <i>Ten years of shipping Java to production. Now teaching machines to detect attacks and fix them on their own.</i>
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/marouaneachbari/"><img src="https://img.shields.io/badge/LinkedIn-marouaneachbari-0A66C2?logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="https://www.researchgate.net/profile/Marouane-Achbari-2"><img src="https://img.shields.io/badge/ResearchGate-Marouane%20Achbari-00CCBB?logo=researchgate&logoColor=white" alt="ResearchGate"></a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Java-8%20→%2011%20→%2017%20→%2021%20→%2025-ED8B00?logo=openjdk&logoColor=white" alt="Java 8 to 25">
  <img src="https://img.shields.io/badge/Spring%20Boot-6DB33F?logo=springboot&logoColor=white" alt="Spring Boot">
  <img src="https://img.shields.io/badge/Kubernetes-326CE5?logo=kubernetes&logoColor=white" alt="Kubernetes">
  <img src="https://img.shields.io/badge/DevSecOps-shift--left-critical" alt="DevSecOps">
  <img src="https://img.shields.io/badge/Oracle%20Certified-Java%20SE%2017%20%C2%B7%2021%20%C2%B7%20Java%20EE%207-F80000?logo=oracle&logoColor=white" alt="Oracle Certified Professional Java SE 17 and 21">
  <img src="https://img.shields.io/badge/VMware%20Certified-Spring%20Professional-6DB33F?logo=spring&logoColor=white" alt="VMware Spring Certified Professional">
  <br>
  <img src="https://img.shields.io/badge/Ph.D.%20(year%203)-AI%20%C3%97%20Cybersecurity%20%C2%B7%20Mohammed%20V%20University%20%C2%B7%20IPSS-006233" alt="Ph.D. year 3, AI and Cybersecurity, Mohammed V University, IPSS">
  <img src="https://img.shields.io/badge/M.S.%20Software%20Engineering-Arizona%20State%20University-8C1D40" alt="M.S. Software Engineering, Arizona State University">
</p>

---

```java
public record Engineer(String name, int yearsInJava, List<String> javaVersions,
                       List<String> oracleCertified, String research) {}

var me = new Engineer(
    "Marouane Achbari",
    10,
    List.of("8", "11", "17", "21", "25"),   // lambdas → modules → records → virtual threads → whatever's next
    List.of("Java SE 17", "Java SE 21", "Java EE 7", "MySQL 8.0", "OCI DevOps", "OCI GenAI", "OCI AI Vector Search", "VMware Spring", "SAFe 6"),
    "AI in cloud configuration management & DevSecOps"
);
```

## 🚀 Featured projects

**AI agent security**

| Project | What it does | Built with |
|---|---|---|
| [**WARDEN**](https://github.com/ma7bor/warden) | Keeps an AI penetration-testing agent inside its signed scope: a gate, an egress proxy and kernel rules it can't switch off. Blocks 46 of the 51 network-scope violations in an offline replay of the ScopeJudge dataset; misuse inside an allowed app needs other controls. | Rust · eBPF |
| [**Toolscope**](https://github.com/ma7bor/toolscope) | Gives each MCP tool call only the files, programs and hosts it needs, enforced by the Linux kernel, so a prompt-injected agent can't read your SSH keys. Research prototype. | Go · eBPF LSM |
| [**agent-guard**](https://github.com/ma7bor/agent-guard) | Scans the instruction files that coding agents trust (`CLAUDE.md`, `AGENTS.md`, MCP configs) for hidden or malicious orders before the agent starts. | JavaScript |
| [**agent-gate**](https://github.com/ma7bor/agent-gate) | Two small study implementations: labels that stop untrusted text from steering an agent's tool calls, and a kill switch replicated with Raft, tested in simulation with crashes and network failures. | Python |

**AI infrastructure, cryptography and containers**

| Project | What it does | Built with |
|---|---|---|
| [**moe-a2a-bench**](https://github.com/ma7bor/moe-a2a-bench) | Benchmarks the all-to-all traffic behind Mixture-of-Experts inference over NCCL and NVSHMEM. Its CUDA combine kernel is 1.4× faster than PyTorch ops on 2× T4. | Python · CUDA |
| [**pqscan**](https://github.com/ma7bor/pqscan) | Finds cryptography that a quantum computer would break, in code, key files and live TLS/SSH servers, and writes a CBOM or SARIF report. | Rust |
| [**ocidiff**](https://github.com/ma7bor/ocidiff) | Runs the same containers through runc, crun and youki and shows where they disagree: 18 of 110 cases. | Go |

## 🌍 Open-source contributions

**30 merged pull requests in 15 projects** (December 2026):

| Project | Contribution | Merged |
|---|---|---|
| [microsoft/PyRIT](https://github.com/microsoft/PyRIT) | AI red teaming: detect more leaked credentials, internal hosts and invisible characters | [#5325](https://github.com/microsoft/PyRIT/pull/5325), [#5339](https://github.com/microsoft/PyRIT/pull/5339), [#5340](https://github.com/microsoft/PyRIT/pull/5340), [#5342](https://github.com/microsoft/PyRIT/pull/5342) |
| [sonos/tract](https://github.com/sonos/tract) | Neural network inference in Rust: correct empty slices | [#4006](https://github.com/sonos/tract/pull/4006) |
| [spcl/HPCAgent-Bench](https://github.com/spcl/HPCAgent-Bench) | ETH Zürich benchmark of AI agents on HPC code: the timer audit also refuses Fortran clock and process calls | [#332](https://github.com/spcl/HPCAgent-Bench/pull/332) |
| [multikernel/sandlock](https://github.com/multikernel/sandlock) | Process sandbox: network rules for IPv4-mapped IPv6 addresses | [#402](https://github.com/multikernel/sandlock/pull/402) |
| [CrossGL/crosstl](https://github.com/CrossGL/crosstl) | GPU shader translator: correct CUDA, HIP, Metal, GLSL and WGSL output | [#3249](https://github.com/CrossGL/crosstl/pull/3249), [#5220](https://github.com/CrossGL/crosstl/pull/5220), [#5221](https://github.com/CrossGL/crosstl/pull/5221), [#5223](https://github.com/CrossGL/crosstl/pull/5223), [#5332](https://github.com/CrossGL/crosstl/pull/5332), [#5335](https://github.com/CrossGL/crosstl/pull/5335), [#5371](https://github.com/CrossGL/crosstl/pull/5371), [#5380](https://github.com/CrossGL/crosstl/pull/5380), [#5445](https://github.com/CrossGL/crosstl/pull/5445) |
| [hierynomus/sshj](https://github.com/hierynomus/sshj) | Java SSH library: post-quantum ML-DSA keys | [#1094](https://github.com/hierynomus/sshj/pull/1094) |
| [cbomkit/sonar-cryptography](https://github.com/cbomkit/sonar-cryptography) | Detect the Java KEM and KDF APIs, correct key types in the CBOM | [#582](https://github.com/cbomkit/sonar-cryptography/pull/582), [#583](https://github.com/cbomkit/sonar-cryptography/pull/583) |
| [RustCrypto/KEMs](https://github.com/RustCrypto/KEMs) | Erase X25519 decapsulation keys from memory | [#438](https://github.com/RustCrypto/KEMs/pull/438) |
| [securego/gosec](https://github.com/securego/gosec) | Go security scanner: fewer false alarms in rule G115 | [#1850](https://github.com/securego/gosec/pull/1850) |
| [cloud-custodian/cloud-custodian](https://github.com/cloud-custodian/cloud-custodian) | Azure metric filter: percentile option | [#11382](https://github.com/cloud-custodian/cloud-custodian/pull/11382) |
| [ansible-collections/community.general](https://github.com/ansible-collections/community.general) | Terraform module: report pending changes | [#13425](https://github.com/ansible-collections/community.general/pull/13425), [#13591](https://github.com/ansible-collections/community.general/pull/13591) |
| [eunomia-bpf/agentsight](https://github.com/eunomia-bpf/agentsight) | AI agent observability: export tool calls to OpenTelemetry | [#285](https://github.com/eunomia-bpf/agentsight/pull/285) |
| [redixhq/redix](https://github.com/redixhq/redix) | Redis-compatible server in Rust: correct replies for LMPOP, LINSERT and BITPOS | [#1](https://github.com/redixhq/redix/pull/1), [#2](https://github.com/redixhq/redix/pull/2), [#9](https://github.com/redixhq/redix/pull/9) |
| [dfa1/rocksdb-ffm](https://github.com/dfa1/rocksdb-ffm) | Validate keys passed as Java memory segments | [#405](https://github.com/dfa1/rocksdb-ffm/pull/405) |
| [cilium/tetragon](https://github.com/cilium/tetragon) | eBPF security monitoring: upgrade notes | [#6166](https://github.com/cilium/tetragon/pull/6166) |

Also: [Soup](https://github.com/MakazhanAlpamys/Soup) (LLM fine-tuning): judge-URL diagnostics and tests from [#2253](https://github.com/MakazhanAlpamys/Soup/pull/2253), landed through #3295, credited in CONTRIBUTORS.

## 🎓 Education

| Degree | Field | Institution |
|---|---|---|
| **Ph.D.** in Computer Science (2024 – now, third year) | AI &amp; Cybersecurity: *Integration of AI in Cloud Configuration Management and DevSecOps* | Mohammed V University, Rabat · IPSS research team |
| **M.S.** | Software Engineering | Arizona State University |

🧪 **Research team:** Intelligent Processing and Security of Systems (IPSS), Mohammed V University, Rabat

## 📚 Academic profile

PhD researcher in Computer Science, applying **artificial intelligence to cloud configuration management, DevSecOps, microservices security and resilient cloud-native systems**. I combine research and teaching with years of industry work designing Java/Spring microservices, CI/CD workflows, cloud infrastructure and security automation.

**Publications**
- 📘 Co-author of a **Springer book chapter on AI-enabled microservices security**
- 📄 Co-author of **peer-reviewed research on AI in software development**
- 🔗 Full list: [ResearchGate](https://www.researchgate.net/profile/Marouane-Achbari-2)

## 👨‍🏫 Teaching &amp; mentoring

**Adjunct Lecturer / Professeur vacataire**: programming, data analysis, cybersecurity and artificial intelligence for undergraduate and graduate students.

- 🐳 **Cloud &amp; virtualisation labs:** Docker, Vagrant
- 🛡️ **Cybersecurity:** network access control, ACL / CBAC, web security (XSS)
- ☕ **Java:** programming and concurrency
- 🧑‍🔬 Practical sessions, lab exercises and **student-project supervision**
- 🤝 **Mentoring:** designing hands-on exercises and helping learners turn software-engineering and security concepts into working projects

## 🏅 Certifications

| | Certification | Exam |
|---|---|---|
| ☕ | **Oracle Certified Professional: Java SE 21 Developer** | 1Z0-830 |
| ☕ | **Oracle Certified Professional: Java SE 17 Developer** | 1Z0-829 |
| ☕ | **Oracle Certified Professional: Java EE 7 Application Developer** | 1Z0-900 |
| 🐬 | **Oracle Certified Professional: MySQL 8.0 Database Developer** | 1Z0-909 |
| ☁️ | **Oracle Cloud Infrastructure 2025 Certified DevOps Professional** | |
| 🤖 | **Oracle Cloud Infrastructure 2025 Certified Generative AI Professional** | |
| 🔎 | **Oracle Cloud Infrastructure AI Vector Search Certified Professional** | |
| 🌱 | **VMware Spring Certified Professional** | |
| 🧭 | **Certified SAFe® 6 Practitioner** (Scaled Agile, Inc.) | |

## 🔬 Research: detect → decide → remediate

I'm in the **third year of a PhD in Computer Science (AI &amp; Cybersecurity)** at **Mohammed V University, Rabat**, in the **IPSS** research team. My thesis is on **integrating AI into cloud configuration management and DevSecOps**: closing the loop between *seeing* a misconfiguration or an attack and *fixing* it, without waiting for a human at 3 a.m.

```mermaid
flowchart LR
    A[Telemetry & cloud config<br/>logs · traces · IaC · CVE feeds] --> B[AI detection<br/>drift · misconfig · anomaly + LLM triage]
    B --> C{Risk & confidence}
    C -- high --> D[Automatic remediation<br/>patch · rollback · isolate]
    C -- uncertain --> E[Human-in-the-loop<br/>explained alert]
    D --> F[Verify in CI/CD<br/>tests · policy · SAST/DAST]
    E --> F
    F --> A
```

**Research interests**
- ⚙️ AI-driven **cloud configuration management**, configuration **drift detection** and **continuous compliance**
- 🔐 **DevSecOps automation**, **Infrastructure-as-Code security** and security testing in CI/CD pipelines
- 🧩 **AI-enabled microservices security**, threat detection and security across the software lifecycle
- 🏭 **IIoT and Cyber-Physical Systems security**: real-time detection and **autonomous response**
- 🤖 **Trustworthy and agentic AI for software engineering**, including LLM-based tools and workflows

## 🧰 Skills

| Area | Stack |
|---|---|
| **Languages** | Java 8 / 11 / 17 / 21 / 25 · JavaScript · TypeScript · **Python** · SQL · NoSQL · HTML5 · CSS3 · XML · Kotlin · Go (basics) |
| **Backend** | Java EE (J2EE) · Spring Boot · **Quarkus** · **Helidon** · Spring MVC · Spring Data · Spring Security · Spring Batch · Spring Cloud · Hibernate ORM · REST &amp; SOAP · Tomcat · Apache Camel · Nginx |
| **Architecture** | Microservices · Event-driven · Domain-Driven Design · Monolith modernization · Load balancing · Clustering · Distributed systems |
| **APIs** | REST API design · GraphQL · API Gateway · Swagger / OpenAPI |
| **Messaging &amp; distributed systems** | Apache Kafka (Kafka Streams, Kafka Connect) · RabbitMQ · Redis · Hazelcast · ZooKeeper · Consul · Resilience4j (circuit breaker, retry, bulkhead) · Distributed caching · Saga &amp; outbox patterns |
| **Frontend** | Angular (2+) · React · Bootstrap 4/5 · Material Design · PrimeNG |
| **Data** | MySQL · PostgreSQL · Oracle · MongoDB · Redis · Liquibase · DBeaver |
| **JVM performance &amp; memory** | JVM tuning · Heap sizing &amp; memory-leak analysis · Heap / thread dump analysis · JIT · Escape analysis |
| **Garbage collectors** | Serial · Parallel · CMS · G1 · ZGC (generational) · Shenandoah · Epsilon · GC log analysis &amp; pause-time tuning |
| **Low latency** | Quarkus · Helidon (SE / MP) · GraalVM native image · Virtual threads (Project Loom) · Reactive (Mutiny, Project Reactor) · Lock-free concurrency |
| **Profiling &amp; benchmarking** | JFR (Java Flight Recorder) · JDK Mission Control · async-profiler · VisualVM · JMH · JMeter · Gatling |
| **Data performance** | Query &amp; index optimization · Connection pooling (HikariCP) · Caching strategies (Redis) |
| **Testing &amp; quality** | JUnit 5 · Mockito · Integration &amp; E2E testing · JMeter · SonarQube · Checkstyle · PMD · FindBugs |
| **Build &amp; VCS** | Maven · Gradle · Jenkins · Git · GitHub · GitLab · Bitbucket |
| **Linux &amp; networking** | Linux administration · Networking · Bash scripting |
| **Cloud &amp; DevOps** | AWS · Oracle Cloud (OCI) · Docker · Kubernetes · Helm · OpenShift · CI/CD (Jenkins, GitLab CI) · GitOps (Argo CD, FluxCD) · Vagrant · Terraform · Ansible · Istio · Cilium |
| **Observability** | Prometheus · Grafana · ELK stack · Jaeger · OpenTelemetry |
| **Security &amp; DevSecOps** | OWASP · OAuth 2.0 · JWT · SAST · DAST · Container scanning · Secrets hygiene · Policy as code |
| **AI engineering** | AI harnesses &amp; agents · Evals · LLM fine-tuning (LoRA, SFT) · RAG · Vector search · Generative AI on OCI |
| **BPM &amp; workflow** | **BPMN 2.0** · DMN · CMMN · **Camunda** (7 &amp; 8 / Zeebe, Cockpit, Tasklist, Forms) · **Flowable** · REST &amp; Java integration · Human-task and long-running process orchestration |
| **Forward Deployed Engineering** | **Python** (FastAPI, pandas, scripting &amp; automation) · Customer-facing delivery · Rapid prototyping &amp; demos · Data and system integration · LLM / AI integration into client workflows · Turning field feedback into product requirements |
| **Ways of working** | Scrum · Kanban · SAFe · Jira · Confluence · Trello |
| **Tools &amp; OS** | IntelliJ IDEA · Eclipse · VS Code · Linux/Unix · macOS · Windows |
| **Leadership** | Technical leadership · Mentoring · Code review · Architecture design · Performance tuning |

## 📂 Earlier work and training projects

- **DevOps / Cloud:** [devops-capstone-project](https://github.com/ma7bor/devops-capstone-project) · [CI-CD-pipelines-project](https://github.com/ma7bor/CI-CD-pipelines-project) · [Build-and-Deploy-a-Guestbook-App](https://github.com/ma7bor/Build-and-Deploy-a-Guestbook-App-Public) · [deployCrudAppK8s](https://github.com/ma7bor/deployCrudAppK8s)
- **Infrastructure as Code:** [EC2-terraform](https://github.com/ma7bor/EC2-terraform) · [s3-bucket-operations](https://github.com/ma7bor/s3-bucket-operations) · [configureEc2-withVolume](https://github.com/ma7bor/configureEc2-withVolume)
- **Kubernetes:** [mongodb_k8s](https://github.com/ma7bor/mongodb_k8s) · [nginx-k8s](https://github.com/ma7bor/nginx-k8s) · [mysql-init-backup-k8s](https://github.com/ma7bor/mysql-init-backup-k8s)
- **Java &amp; Spring Boot:** [Springboot-login-logout-restapi](https://github.com/ma7bor/Springboot-login-logout-restapi) · [Springboot-mongodb-angularCRUD](https://github.com/ma7bor/Springboot-mongodb-angularCRUD) · [fundsTransfer](https://github.com/ma7bor/fundsTransfer) · [refactoring](https://github.com/ma7bor/refactoring)

## 🤝 Let's talk about

Secure Java platforms at scale · self-healing pipelines · AI agents that are safe to give a terminal to · fine-tuning models on a budget.

<p align="center">
  <a href="https://www.linkedin.com/in/marouaneachbari/">LinkedIn</a> ·
  <a href="https://www.researchgate.net/profile/Marouane-Achbari-2">ResearchGate</a>
</p>

<p align="center"><i>"The best incident is the one that was fixed before anyone got paged."</i></p>
