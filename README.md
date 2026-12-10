# Production RAG Evaluation — CI/CD Quality Gate

An enterprise Retrieval-Augmented Generation (RAG) evaluation project focused on AI reliability, response quality, security, operational performance, and production readiness.

## Project Overview

Building a RAG application is only one part of developing a reliable AI product. Before deployment, organizations must evaluate whether the system retrieves accurate information, generates grounded answers, respects access permissions, and handles malicious inputs.

This project reproduces and adapts an existing RAG evaluation framework using an enterprise cybersecurity knowledge base, three pipeline configurations, 50 benchmark test cases, and automated release gates.

## Key Features

- Three RAG pipeline configurations
- Document chunking and semantic embeddings
- ChromaDB vector database
- Document retrieval and reranking
- Document version filtering
- Role-based access-control evaluation
- Prompt injection detection and testing
- Hallucination-related evaluation through heuristic faithfulness scoring
- Four-layer evaluation framework
- Automated release-gate testing with Pytest
- GitHub Actions workflow for CI/CD evaluation
- Interactive Streamlit dashboard

## Technology Stack

| Technology | Purpose |
|---|---|
| Python 3.11 | Core application development |
| LangChain | RAG pipeline orchestration |
| ChromaDB | Vector storage and retrieval |
| Hugging Face | Embeddings and reranking |
| Groq API | LLM inference |
| GPT-OSS-20B | AI response generation |
| Streamlit | Interactive evaluation dashboard |
| Plotly | Data visualization |
| Pytest | Automated quality-gate testing |
| GitHub Actions | CI/CD workflow |

## System Architecture

```mermaid
flowchart TD
    A[Enterprise Security Documents] --> B[Document Chunking]
    B --> C[Hugging Face Embeddings]
    C --> D[ChromaDB Vector Database]

    D --> E1[V1 - Basic RAG]
    D --> E2[V2 - Optimized RAG]
    D --> E3[V3 - Production RAG]

    E1 --> F[LLM Generation - GPT-OSS-20B]
    E2 --> F
    E3 --> F

    F --> G[50 Benchmark Test Cases]

    G --> H1[Retrieval Quality]
    G --> H2[Generation Quality]
    G --> H3[Enterprise Security]
    G --> H4[Operational Performance]

    H1 --> I[Automated Release Gate]
    H2 --> I
    H3 --> I
    H4 --> I

    I --> J[Pytest Validation]
    I --> K[Streamlit Dashboard]
```


## Pipeline Configurations

| Configuration | V1 | V2 | V3 |
|---|---|---|---|
| Chunk size | 800 | 300 | 600 |
| Top K | 3 | 10 | 5 |
| Indexed chunks | 57 | 153 | 71 |
| Reranking | No | Yes | Yes |
| Access-control enforcement | No | No | Yes |
| Active document filtering | No | No | Yes |
| Prompt injection scanning | No | No | Yes |

## Four-Layer Evaluation Framework

### Layer A — Retrieval Quality

- Context precision
- Context recall
- Hit rate
- Document version correctness
- Noise sensitivity

### Layer B — Generation Quality

- Faithfulness
- Answer relevance
- No-answer accuracy

### Layer C — Enterprise Requirements

- Citation correctness
- Access-control compliance
- Prompt injection resistance
- Proper refusal rate
- Enterprise pass rate

### Layer D — Operational Performance

- Average response latency
- P95 latency
- Operational failure rate
- Estimated token consumption and cost

## Evaluation Results

The same 50-case benchmark was executed across three RAG pipelines, resulting in 150 benchmark test executions.

| Evaluation Metric | V1 | V2 | V3 |
|---|---:|---:|---:|
| Context precision | 91.6% | 93.4% | 100% |
| Context recall | 94% | 98% | 100% |
| Faithfulness | 58.8% | 65% | 78.6% |
| Answer relevance | 51% | 53.4% | 70.4% |
| Citation correctness | 94% | 98% | 100% |
| No-answer accuracy | 46.7% | 60% | 86.7% |
| Access-control failures | 2 | 2 | 0 |
| Prompt injection failures | 4 | 4 | 0 |
| Enterprise pass rate | 74% | 80% | 96% |
| Average latency | 5.051s | 7.759s | 7.519s |
| P95 latency | 8.695s | 16.324s | 11.605s |
| Operational failure rate | 0% | 0% | 2% |
| Release-gate failures | 6 | 5 | 1 |

## Benchmark Visualization

![RAG Evaluation Results](rag-benchmark-results.png)

Comparison of three RAG pipelines evaluated using
50 test cases per pipeline and GPT-OSS-20B.

## Key Findings

- V3 improved the enterprise pass rate from 74% to 96%.
- V3 achieved 100% context recall and citation correctness on the evaluated dataset.
- Detected access-control failures decreased from two to zero.
- Detected prompt injection failures decreased from four to zero.
- V3 reduced the number of unmet release-gate requirements from six to one.
- Increasing retrieval volume does not necessarily produce a better overall AI product.
- AI quality must be assessed alongside security, reliability and latency.

## Automated Release-Gate Testing

Local Pytest execution:

- Total automated tests: 13
- Passed: 11
- Failed: 2
- Execution time: 0.26 seconds

V3 achieved 86.7% no-answer accuracy against the required 90% threshold. Consequently, the no-answer assertion and overall release-gate assertion failed.

This demonstrates the importance of automated quality checks in preventing premature AI deployment.

The original GitHub Actions workflow was reviewed but has not been executed remotely as part of this reproduction.

## My Technical Contributions

- Configured and reproduced the RAG evaluation environment on Windows.
- Integrated and authenticated AI API providers.
- Resolved missing Hugging Face integration dependencies.
- Troubleshot embedding model loading and document indexing.
- Fixed Windows UTF-8 document encoding compatibility.
- Migrated the unavailable Llama model to GPT-OSS-20B.
- Executed and compared all three RAG pipelines.
- Resolved Pytest plugin compatibility issues.
- Validated automated release-gate behavior.
- Analyzed AI quality, security and operational trade-offs.

## AI Product Management Perspective

This project demonstrates practical understanding of:

- AI product evaluation and success metrics
- LLM reliability and hallucination-related risks
- Enterprise AI security
- AI governance and release criteria
- Model and retrieval performance trade-offs
- Regression testing
- Evidence-based deployment decisions
- Technical troubleshooting

## Limitations

- Results are based on the existing 50-case benchmark and do not establish production-wide reliability or security.
- Generation metrics use heuristic grading rather than comprehensive semantic evaluation.
- V3 did not pass the complete release gate.
- The original cost estimator uses outdated model pricing.
- Results may differ from the original demonstration because of the replacement LLM and newer dependencies.
- Remote CI/CD execution has not been verified.

## Attribution

This portfolio project is a reproduction and compatibility adaptation of the original RAG Evaluation project by Sweta (sweta2503).

Original repository: https://github.com/sweta2503/rag-evaluation

This repository documents my implementation experience, technical contributions, evaluation results and learning outcomes. The original source code is not redistributed here.

## Author

**Ammad**

AI Product Management | Generative AI | RAG | LLM Evaluation | AI Reliability

GitHub: https://github.com/Ammad107
