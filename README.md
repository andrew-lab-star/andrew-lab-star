# ![Andrew Lim — Senior AI/ML Backend Engineer](banner.svg)

<p align="center"><a href="https://andrew-lab-star.github.io/"><strong>Explore my portfolio</strong></a> &nbsp; · &nbsp; <a href="https://andrew-lab-star.github.io/Andrew-Lim-Resume.pdf"><strong>Download my résumé (PDF)</strong></a> &nbsp; · &nbsp; <a href="mailto:andrewlim1946@outlook.com"><strong>Email me</strong></a></p>

## About me

I’m Andrew, a backend engineer based in **Atherton, California**. Over the past **10+ years**, I’ve worked on three different ways to make healthcare data useful. At Tempus, I connected genomic results with clinical records. At Health at Scale, I built APIs that matched patients with providers. At Microsoft, I work on turning conversations into draft clinical notes.

One question I like to ask in a design review is **“What happens if this event arrives twice?”** For a clinical audio pipeline, a retry should recover a missed step without duplicating work. That’s why I pay as much attention to message handling, tracing, and failure recovery as I do to model quality.

## How I build clinical AI systems

![Illustrative workflow from clinical audio through context retrieval and drafting to clinician review](workflow.svg)

- **Capture the conversation.** I use asynchronous Python services and Kafka to coordinate live audio streams and downstream workers.
- **Find the relevant context.** I combine keyword and vector search so retrieval can match both exact clinical terms and related concepts.
- **Prepare a draft for review.** I assemble model context, manage token budgets, and validate structured output before it reaches a clinician.

## Selected results

| Project | Engineering change | Result |
| --- | --- | --- |
| **Microsoft** · Dragon Copilot | Made Kafka handlers safe to retry and isolated failed messages | Processing failures fell from **2.0% to 0.8%** |
| **Microsoft** · Clinical AI inference | Batched requests and cached repeated work | P95 API latency fell from **1,200 to 900 ms** |
| **Health at Scale** · Precision Navigation | Tuned database queries and provider ranking services | P95 latency fell from **900 to 700 ms** |
| **Tempus** · Tempus O | Optimized clinical and molecular data processing | Each batch finished **30 minutes sooner** |

## Skills & tools

| Area | Technologies and practices |
| --- | --- |
| **Languages** | Python, Go, Rust, Java, SQL, JavaScript, TypeScript |
| **Backend** | FastAPI, Flask, Django, Pydantic, REST APIs, asynchronous processing, microservices |
| **Machine learning** | PyTorch, Hugging Face, scikit-learn, ClinicalBERT, transformers, feature engineering, model evaluation |
| **LLMs & search** | GPT-4, Azure OpenAI, RAG, embeddings, Elasticsearch, BM25, vector search, structured generation |
| **Data pipelines** | Apache Kafka, Spark, Airflow, Pandas, ETL, schema validation |
| **Storage** | PostgreSQL, MongoDB, Redis |
| **Infrastructure** | Azure, AKS, AWS, Docker, Kubernetes, Linux, CI/CD |
| **Healthcare** | HL7 FHIR, EHR integration, clinical NLP, entity extraction, genomic data integration |
| **Reliability** | Pytest, integration testing, distributed tracing, performance profiling, incident response |

<details>
<summary><strong>Engineering leadership & education</strong></summary>

I mentor engineers, review system designs, and work with data scientists, product teams, and clinicians on production AI workflows.

**Stanford University** · B.S. in Computer Science · 2012–2016

</details>
