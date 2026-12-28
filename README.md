<div align="center">
  <img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:0D1117,50:123047,100:0891B2&height=190&section=header&text=Rutvik%20Waghmare&fontSize=48&fontColor=FFFFFF&desc=AI%20Evaluation%20%7C%20ML%20Systems%20%7C%20Software%20Engineering&descAlignY=65&descSize=16" alt="Rutvik Waghmare — AI and software engineering"/>
  <a href="https://github.com/rooootvik"><img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&size=20&duration=3000&pause=1000&color=58D5E8&center=true&vCenter=true&width=850&height=50&lines=AI+Evaluation+%26+Benchmark+Engineering;Deterministic+Coding+Agent+Evaluation;RLHF+%2F+SFT+Data+Quality+Pipelines;Computer+Vision+%26+Multimodal+Systems;Full-Stack+Engineering+%26+iOS+Architecture" alt="AI evaluation, deterministic benchmarks, RLHF and SFT, vision and software architecture"/></a>
  <br/>
<a href="https://www.linkedin.com/in/rutvikw/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
  <a href="https://github.com/rooootvik/portfolio"><img src="https://img.shields.io/badge/Portfolio%20source-0891B2?style=for-the-badge&logo=github&logoColor=white" alt="Portfolio source"/></a>
  <a href="https://github.com/rooootvik?tab=repositories"><img src="https://img.shields.io/badge/Repositories-181717?style=for-the-badge&logo=github&logoColor=white" alt="Repositories"/></a>
  <!-- Add a mailto badge here only if you want to publish a professional email. -->
</div>

---

## 01 / Engineering Profile

```text
$ role       Senior AI/ML Data Engineer @ Amazon | AI Benchmark Engineer | Software Developer
$ focus      Coding-agent evaluation, adversarial testing, RLHF / SFT
$ build      Reproducible tasks, independent graders, ML and vision pipelines
$ standard   Evidence over assertions; correctness before release
```

I work on **evaluation infrastructure for AI systems**: translating realistic engineering requirements into measurable tasks, investigating agent failures, and validating outputs through independent tests and statistical comparisons. My work spans enterprise GenAI, RAG and ML data pipelines, graph machine learning, multimodal data quality, systems verification and application architecture.

### Professional experience

| Organisation | Role and focus |
| :--- | :--- |
| Amazon | Senior AI/ML Data Engineer — LLM evaluation and A/B benchmarks, Bedrock RAG, AWS-based ETL, SageMaker data preparation, compliance audits and MLOps automation. |
| Invisible Technologies / Meridial Marketplace | AI Benchmark Engineer & Evaluator — Frontier coding and reasoning benchmarks, adversarial task design, independent graders and reproducible evaluation workflows. |
| Handshake | Coding-agent evaluation (work focus) — Repository-grounded tasks, reference solutions, deterministic tests, side-by-side model comparisons and behavioural grading. |
| DataAnnotation | AI Evaluator — Coding and multimodal evaluation, localised language assessment, adversarial prompting and safety review. |
| Label Your Data | QA Annotator & Project Manager — Motion and pose annotation QA, gold-standard guidelines, workflow automation and remote team coordination. |

**Education:** B.Tech in Information Technology — Netaji Subhas Institute of Technology (NSIT), Delhi, 2018–2022.

## 02 / Evaluation Architecture

```mermaid
flowchart LR
    A[Engineering specification] --> B[Pinned repository and isolated environment]
    B --> C[Agent execution]
    C --> D[Tests and independent grading]
    C --> E[Execution trace review]
    D --> F[Reproducibility and calibration]
    E --> F
    F --> G[Failure taxonomy and evaluation evidence]
    G --> H[Quality gates or reviewed training data]
    classDef input fill:#123047,stroke:#38BDF8,color:#FFFFFF
    classDef quality fill:#134E4A,stroke:#2DD4BF,color:#FFFFFF
    class A,B input
    class D,F,H quality
```

This is a conceptual evaluation workflow, not a claim that all the components form one deployed platform.

## 03 / Featured Engineering Work

<table>
<tr>
<td width="50%" valign="top">
<h3><a href="https://github.com/rooootvik/llm-regression-gate">LLM Regression Gate</a></h3>
<p><strong>Public repository · Statistical release gates</strong></p>
<p>Dependency-free Python CLI that reconciles baseline and candidate cases, applies paired bootstrap non-inferiority gates, and emits deterministic CI-ready decisions.</p>
<ul>
<li>Quality, latency, cost and pass-rate policies</li>
<li>Overall and category-level regression detection</li>
<li>Strict validation, advisory and blocking gates</li>
</ul>
<p><strong>v0.2.0 evidence:</strong> 64 passing tests; 98.77% branch-enabled coverage on the local verification run; successful GitHub Actions workflow.</p>
<a href="https://github.com/rooootvik/llm-regression-gate/actions"><img src="https://img.shields.io/github/actions/workflow/status/rooootvik/llm-regression-gate/ci.yml?branch=main&amp;style=flat-square&amp;label=CI" alt="CI status"/></a>
<a href="https://github.com/rooootvik/llm-regression-gate/releases"><img src="https://img.shields.io/github/v/release/rooootvik/llm-regression-gate?style=flat-square" alt="Latest release"/></a>
<br/><a href="https://github.com/rooootvik/llm-regression-gate/releases/tag/v0.2.0">Release</a> · <a href="https://github.com/rooootvik/llm-regression-gate/actions/runs/49444108603">CI evidence</a>
</td>
<td width="50%" valign="top">
<h3><a href="https://github.com/rooootvik/llm-eval-lab">LLM Evaluation Lab</a></h3>
<p><strong>Public project · Evaluation reliability</strong></p>
<p>Reproducible statistical analysis of pairwise model preferences, annotation agreement, response-order bias and latent rankings.</p>
<ul>
<li>Krippendorff's nominal alpha and Bradley–Terry modelling</li>
<li>Matched-item comparison before and after rater filtering</li>
<li>Synthetic fixtures and regression tests</li>
</ul>
<p><strong>Recorded experiment:</strong> alpha 0.289 → 0.357 on the same 167 synthetic comparisons; 11 tests passed in the recorded verification. This is not evidence of improvement on real raters or models.</p>
<img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&amp;logo=python&amp;logoColor=white" alt="Python"/>
<img src="https://img.shields.io/badge/Statistics-Rater%20Agreement-0891B2?style=flat-square" alt="Rater agreement"/>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<h3>Coding-Agent Benchmark Engineering</h3>
<p><strong>Selected professional work · Evaluation and task design</strong></p>
<p>Work on repository-grounded engineering tasks and repeatable agent evaluations, including controlled execution environments, grader guidance and trace-based failure analysis.</p>
<ul>
<li>Realistic requirements and verifiable acceptance criteria</li>
<li>Containerised, reproducible task environments</li>
<li>Repeated trials and behavioural failure analysis</li>
<li>Evidence grounding, scope control and confidence calibration</li>
</ul>
<img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&amp;logo=docker&amp;logoColor=white" alt="Docker"/>
<img src="https://img.shields.io/badge/Git-F05032?style=flat-square&amp;logo=git&amp;logoColor=white" alt="Git"/>
<img src="https://img.shields.io/badge/LLM-Evaluation-0E7490?style=flat-square" alt="LLM evaluation"/>
</td>
<td width="50%" valign="top">
<h3>Graph Neural Network Evaluation</h3>
<p><strong>Selected professional work · Fraud detection</strong></p>
<p>Worked with a relation-aware GNN benchmark for camouflage-resistant fraud detection, contrasting learned neighbour selection and relation aggregation with GraphSAGE and alternative aggregation methods.</p>
<ul>
<li>Independent held-out ROC-AUC and macro recall verification</li>
<li>Baseline and ablation comparison across two datasets</li>
<li>Checkpoint and prediction validation</li>
<li>Graph homophily and data-integrity checks</li>
</ul>
<img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&amp;logo=pytorch&amp;logoColor=white" alt="PyTorch"/>
<img src="https://img.shields.io/badge/Graph%20ML-GNN-7C3AED?style=flat-square" alt="Graph ML"/>
<img src="https://img.shields.io/badge/Evaluation-Ablation%20Studies-0891B2?style=flat-square" alt="Ablation studies"/>
</td>
</tr>
</table>

### Selected evaluation and systems work

| Area | Engineering focus |
| :--- | :--- |
| **Agent behaviour and architectural review** | Assessing whether changes are supported by source evidence, whether scope is justified, and whether reports are reproducible. |
| **Compiler and build-system evaluation** | Reviewing compiler-driver and runtime configuration reasoning, cross-compilation assumptions, regression-test proposals and verification limitations. |
| **Full-stack agent evaluation** | Reviewing changes in large TypeScript applications, state management, asynchronous cleanup, build constraints and dependency integrity. |
| **Digital design verification** | Work with timing-constraint tasks covering clock domains, min/max I/O timing, board and pad delays, and static timing analysis in OpenSTA/Yosys flows. |

These descriptions summarise technical scope. Client task contents, private repositories, hidden labels, internal grading materials and model-specific traces are not distributed here. Agent-generated solutions are not represented as my own upstream contributions.

<details>
<summary><strong>Additional applied AI and software projects</strong></summary>

| Project | Architecture |
| :--- | :--- |
| CLI Coding Agent Evaluation Harness | Isolated Git sandboxes, automated grading, structured telemetry and token-efficiency reporting. |
| Automated Joint & Pose Action Tracker | Python and MediaPipe landmarks to structured pose/action descriptions for annotation workflows. |
| Video Segmentation & Action Analysis | Python video slicing and Gemini multimodal subject-action analysis. |
| Real-Time Face Mask Detection | OpenCV frame processing and TensorFlow classification. |
| Natural Language to Architectural Layout Generator (GBRT) | Natural-language constraints to structured 2D interior layouts. |

</details>

<!-- expanded-work -->
### Enterprise AI, data engineering and applied software

| Project | Engineering scope |
| :--- | :--- |
| **LLM evaluation & RAG** | Conversational AI evaluation harnesses, A/B benchmarks and retrieval-augmented generation with vector databases. Stack: Amazon Bedrock, RAG, Vector databases. |
| **Serverless ETL & MLOps** | Orchestrated text-data processing for ML fine-tuning, automated compliance audits and quality-control workflows. Stack: AWS Glue, Airflow, Step Functions, SageMaker, Python, SQL. |
| **Scalable AI middleware** | Python API backend for LLM request handling, Redis rate limiting and containerised deployment. Stack: FastAPI, Redis, Docker. |
| **Real-time analytics pipeline** | REST API ingestion, JSON normalisation, relational schema design and KPI reporting. Stack: PostgreSQL, SQL, REST, Excel. |
| **Multimodal RLHF & safety evaluation** | Voice, video, screen-sharing and localised language evaluations, with adversarial safety testing and comparative review. Stack: RLHF, SFT, Red teaming. |
| **Conversational AI agent** | Bidirectional chat with LLM API integration and backend conversation-history management. Stack: Node.js, Express, Socket.IO. |

<details>
<summary><strong>Additional application and academic projects</strong></summary>

- **Video annotation co-pilot:** Label Studio and Gemini API automation for action-segmentation prompt drafting.
- **NLP and customer insights:** Customer-feedback analysis and Power BI sentiment trends; academic NLTK and scikit-learn classifiers.
- **Huffman file compression:** Lossless C++ text compression and decompression with a binary symbol table.
- **Full-stack applications:** E-commerce, digital project marketplace, simulated cryptocurrency trading and interactive RGB colour game.
- **Algorithms and distributed computing:** Sorting visualisation, Hadoop/HDFS workflows and Spark/MapReduce coursework.

</details>
<!-- /expanded-work -->

## 04 / Technical Stack

### AI / ML & Computer Vision

<img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&amp;logo=pytorch&amp;logoColor=white" alt="PyTorch"/>
<img src="https://img.shields.io/badge/Graph%20Neural%20Networks-334155?style=for-the-badge" alt="Graph neural networks"/>

<div align="center">
<img src="https://img.shields.io/badge/TensorFlow-FF6F00?style=for-the-badge&logo=tensorflow&logoColor=white" alt="TensorFlow"/>
<img src="https://img.shields.io/badge/OpenCV-5C3EE8?style=for-the-badge&logo=opencv&logoColor=white" alt="OpenCV"/>
<img src="https://img.shields.io/badge/MediaPipe-0097A7?style=for-the-badge" alt="MediaPipe"/>
<img src="https://img.shields.io/badge/LangChain-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white" alt="LangChain"/>
<img src="https://img.shields.io/badge/Gemini%20API-4285F4?style=for-the-badge&logo=google&logoColor=white" alt="Gemini API"/>
<img src="https://img.shields.io/badge/LLM%20Evaluation-0E7490?style=for-the-badge" alt="LLM Evaluation"/>
<img src="https://img.shields.io/badge/RLHF-7C3AED?style=for-the-badge" alt="RLHF"/>
<img src="https://img.shields.io/badge/SFT-4338CA?style=for-the-badge" alt="SFT"/>
</div>

### Programming Languages

<div align="center">
<img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python"/>
<img src="https://img.shields.io/badge/Swift-F05138?style=for-the-badge&logo=swift&logoColor=white" alt="Swift"/>
<img src="https://img.shields.io/badge/C%2B%2B-00599C?style=for-the-badge&logo=cplusplus&logoColor=white" alt="C++"/>
<img src="https://img.shields.io/badge/Java-E76F00?style=for-the-badge&logo=openjdk&logoColor=white" alt="Java"/>
<img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript"/>
<img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black" alt="JavaScript"/>
<img src="https://img.shields.io/badge/SQL-336791?style=for-the-badge" alt="SQL"/>
</div>

### Frameworks / Web / iOS

<div align="center">
<img src="https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=white" alt="React"/>
<img src="https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white" alt="Node.js"/>
<img src="https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=nextdotjs&logoColor=white" alt="Next.js"/>
<img src="https://img.shields.io/badge/SwiftUI-007AFF?style=for-the-badge&logo=swift&logoColor=white" alt="SwiftUI"/>
<img src="https://img.shields.io/badge/iOS-000000?style=for-the-badge&logo=apple&logoColor=white" alt="iOS"/>
<img src="https://img.shields.io/badge/MVVM-475569?style=for-the-badge" alt="MVVM"/>
<img src="https://img.shields.io/badge/MCP-181717?style=for-the-badge" alt="MCP"/>
</div>

### MLOps / Data Tooling

<div align="center">
<img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white" alt="Docker"/>
<img src="https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white" alt="Git"/>
<img src="https://img.shields.io/badge/GitHub%20Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white" alt="GitHub Actions"/>
<img src="https://img.shields.io/badge/Pytest-0A9EDC?style=for-the-badge&logo=pytest&logoColor=white" alt="Pytest"/>
<img src="https://img.shields.io/badge/Ruff-475569?style=for-the-badge&logo=ruff&logoColor=white" alt="Ruff"/>
<img src="https://img.shields.io/badge/Mypy-3776AB?style=for-the-badge" alt="Mypy"/>
<img src="https://img.shields.io/badge/Label%20Studio-A16207?style=for-the-badge" alt="Label Studio"/>
<img src="https://img.shields.io/badge/CVAT-0F766E?style=for-the-badge" alt="CVAT"/>
<img src="https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white" alt="MySQL"/>
</div>

<!-- expanded-stack -->
### Cloud, MLOps and data infrastructure

AWS Bedrock · SageMaker · AWS Glue · Step Functions · Apache Airflow · FastAPI · Redis · PostgreSQL · MongoDB · Spark · Hadoop · Power BI · scikit-learn · NLTK · Express.js · Socket.IO
<!-- /expanded-stack -->

## 05 / GitHub Engineering Telemetry

<div align="center">
  <a href="https://github.com/rooootvik"><img width="49%" src="https://github-readme-stats.vercel.app/api?username=rooootvik&amp;show_icons=true&amp;theme=tokyonight&amp;hide_border=true" alt="GitHub contribution statistics"/></a>
  <a href="https://github.com/rooootvik"><img width="49%" src="https://streak-stats.demolab.com?user=rooootvik&amp;theme=tokyonight&amp;hide_border=true" alt="GitHub contribution streak"/></a>
  <br/><br/>
  <a href="https://github.com/rooootvik?tab=repositories"><img width="65%" src="https://github-readme-stats.vercel.app/api/top-langs/?username=rooootvik&amp;layout=compact&amp;langs_count=10&amp;theme=tokyonight&amp;hide_border=true" alt="Public repository language distribution"/></a>
  <br/>
  <sub>Language statistics reflect public repository code distribution, not proficiency. Telemetry images rely on third-party services.</sub>
</div>

---

<div align="center">
  <a href="https://www.linkedin.com/in/rutvikw/">LinkedIn</a> · <a href="https://github.com/rooootvik?tab=repositories">Engineering repositories</a>
  <br/>
  <img width="100%" src="https://capsule-render.vercel.app/api?type=waving&amp;color=0:0D1117,50:123047,100:0891B2&amp;height=100&amp;section=footer" alt="Footer banner"/>
</div>
