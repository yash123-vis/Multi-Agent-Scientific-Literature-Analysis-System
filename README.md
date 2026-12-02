<div align="center">

<img src="assets/multi-agent-scientific-literature-analysis-banner.png" alt="Multi-Agent Scientific Literature Analysis System — agentic and generative AI research workflow" width="100%">

# Multi-Agent Scientific Literature Analysis System

### Generative AI for Scientific Literature Search, Analysis & Synthesis

**Ask a research question. Retrieve relevant evidence. Compare findings. Generate a structured research report.**

[GitHub Repository](https://github.com/yash123-vis/Multi-Agent-Scientific-Literature-Analysis-System)

<p>
  <img src="https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/Generative%20AI-LLM%20powered-7B61FF" alt="Generative AI">
  <img src="https://img.shields.io/badge/Agents-LangGraph-1C7C54" alt="Agent orchestration">
  <img src="https://img.shields.io/badge/RAG-Document%20retrieval-0F9D8A" alt="RAG">
  <img src="https://img.shields.io/badge/Focus-Scientific%20Research-2563EB" alt="Scientific research">
</p>

[Overview](#-overview) · [How it works](#-how-it-works) · [Features](#-features) · [Architecture](#-system-architecture) · [Setup](#-getting-started) · [Evaluation](#-evaluation) · [Roadmap](#-roadmap)

</div>

---

## 🔍 Overview

The **Multi-Agent Scientific Literature Analysis System** is an agentic Generative AI application that helps users explore scientific topics, search research literature, analyse papers, compare findings, and prepare structured summaries.

A traditional chatbot usually receives a prompt and generates an answer in one step. This project takes a more organised approach: it can break a research question into smaller tasks, select tools, retrieve information from configured sources, and combine the results into a report.

### The problem it addresses

Research work often involves several repetitive activities:

- Finding relevant papers across multiple sources.
- Reading abstracts and extracting key information.
- Comparing datasets, methodologies, and evaluation metrics.
- Identifying agreements, disagreements, and limitations.
- Keeping track of which source supports each statement.

The assistant aims to bring these activities into one workflow. It is designed to **support researchers**, not replace expert judgement or peer review.

## 🧭 How it works

The workflow can be understood in six simple steps:

| Step | What happens | Example |
|---|---|---|
| 1. Ask | The user enters a research question | “How is federated learning used in medical imaging?” |
| 2. Plan | The planner breaks the question into smaller tasks | Search methods, datasets, and evaluation |
| 3. Retrieve | Tools collect relevant material | PubMed, web search, uploaded PDFs |
| 4. Analyse | The system extracts useful details | Models, datasets, results, limitations |
| 5. Synthesise | Findings from different sources are compared | Similarities, differences, research gaps |
| 6. Report | A structured response is generated | Literature summary with references |

### Visual workflow

<img src="assets/research-workflow.svg" alt="Workflow: research question, planner, retrieval tools, analysis, synthesis, and research report" width="100%">

## ✨ Features

The project is organised into two groups. This distinction is important: the first group describes the starter workflow; the second group contains enhancements to implement and test.

### Starter workflow

- **Planner-based tool selection:** route a research request to an appropriate workflow.
- **Scientific literature search:** retrieve paper information through configured PubMed tools.
- **Web search:** gather relevant information from configured search tools.
- **Document Q&A (RAG):** retrieve information from user-provided research documents.
- **Research synthesis:** organise information into methods, datasets, findings, and limitations.
- **Structured report generation:** prepare readable literature-review style outputs.
- **LangGraph orchestration:** coordinate the workflow through connected processing steps.

### Planned research enhancements

- **Multi-agent paper review:** assign separate agents to inspect methodology, results, and limitations.
- **Claim-to-source mapping:** connect important statements to the papers that support them.
- **Evidence checking:** flag statements that are not adequately supported by retrieved sources.
- **Adaptive retrieval:** refine search queries when initial results are insufficient.
- **Ensemble synthesis:** compare independent analyses before generating the final report.
- **Research evaluation:** measure retrieval relevance, citation coverage, and factual consistency.

> Do not mark a planned enhancement as completed until it is implemented and tested in your own repository.

## 🏗️ System architecture

The following diagram describes the intended high-level architecture. The exact nodes and integrations should be updated to match the implementation.

```mermaid
flowchart TD
    A(["User research question"]) --> B["Planner agent"]
    B --> C{"Select research tools"}
    C --> D["Scientific database search"]
    C --> E["Web search"]
    C --> F["Local document RAG"]
    D --> G["Collect retrieved evidence"]
    E --> G
    F --> G
    G --> H["Analyse papers and documents"]
    H --> I["Compare methods, results and limitations"]
    I --> J["Synthesis agent"]
    J --> K["Evidence / citation review"]
    K --> L(["Structured research report"])
    L --> M["Human review"]
```

### Agent responsibilities

```mermaid
flowchart LR
    P["Planner"] --> R["Retrieval agent"]
    R --> A["Analysis agent"]
    A --> S["Synthesis agent"]
    S --> V["Evidence reviewer"]
    V --> O["Report generator"]
```

| Agent / component | Responsibility |
|---|---|
| Planner | Understand the request, break it into tasks, and select tools |
| Retrieval | Search scientific databases, web sources, and local documents |
| Analysis | Extract research methods, datasets, findings, and limitations |
| Synthesis | Compare findings and organise a coherent summary |
| Evidence reviewer *(planned)* | Check whether important claims are supported by retrieved sources |
| Report generator | Format the result into a structured research report |

## 💡 Example use cases

### 1. Literature review

**User question**

> Prepare a literature review on federated learning for medical image analysis. Compare the datasets, model architectures, evaluation metrics, limitations, and open research questions.

**Expected report sections**

- Scope of the review
- Relevant papers retrieved
- Comparison of methods and datasets
- Common findings and conflicting results
- Limitations and research gaps
- References and source links

### 2. Compare research approaches

**User question**

> Compare Graph Neural Networks and gradient-boosted trees for fraud detection. Explain their data requirements, strengths, evaluation metrics, and limitations.

### 3. Explore a research gap

**User question**

> Review research on demand forecasting under distribution shift. Identify commonly used datasets, forecasting methods, evaluation strategies, and possible research gaps.

### 4. Ask questions about uploaded papers

**User question**

> Based only on the papers I uploaded, compare how each study handles class imbalance. Include the evidence and source for each comparison.

## 🧰 Technology stack

| Layer | Technology | Purpose |
|---|---|---|
| Language | Python | Core application |
| Agent orchestration | LangGraph | Manage multi-step workflows |
| Generative AI | LLM API | Reasoning, extraction, and generation |
| Retrieval | RAG | Find relevant information in documents |
| Literature source | PubMed E-utilities | Scientific paper search |
| Web retrieval | Configured search tool | Find relevant online sources |
| Data handling | Pandas | Process and organise retrieved information |
| Evaluation | Python metrics and review sets | Test retrieval and response quality |

The exact LLM provider, vector database, and interface depend on the configuration in your implementation.

## 📁 Suggested project structure

Use this as a clean target structure. Adjust it to the actual files in your codebase rather than creating empty folders just to match the diagram.

```text
Multi-Agent-Scientific-Literature-Analysis-System/
│
├── agents/
│   ├── planner.py
│   ├── retrieval_agent.py
│   ├── analysis_agent.py
│   ├── synthesis_agent.py
│   └── reviewer_agent.py
│
├── tools/
│   ├── pubmed_search.py
│   ├── web_search.py
│   └── document_retrieval.py
│
├── graph/
│   ├── state.py
│   ├── nodes.py
│   └── workflow.py
│
├── data/
│   └── sample_documents/
│
├── evaluation/
│   ├── test_questions.json
│   └── evaluate_outputs.py
│
├── assets/
│   ├── multi-agent-scientific-literature-analysis-banner.png
│   └── research-workflow.svg
│
├── app.py
├── config.py
├── requirements.txt
├── .env.example
├── .gitignore
└── README.md
```

## ⚙️ Getting started

### Prerequisites

- Python 3.10 or later
- Git
- An API key for the LLM provider configured in the application
- Internet access for online search and PubMed retrieval

### 1. Clone the repository

After creating your own GitHub repository, replace the placeholder below with your GitHub username.

```bash
git clone https://github.com/<YOUR-USERNAME>/Multi-Agent-Scientific-Literature-Analysis-System.git
cd Multi-Agent-Scientific-Literature-Analysis-System
```

### 2. Create a virtual environment

**Windows PowerShell**

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
```

**macOS / Linux**

```bash
python3 -m venv .venv
source .venv/bin/activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure environment variables

Create a `.env` file in the project root. Use the variable names required by your code and selected LLM provider.

```env
OPENAI_API_KEY=your_api_key_here
```

Keep credentials private. Never commit `.env`, API keys, access tokens, or private research documents to GitHub.

### 5. Run the application

For a starter implementation that uses `app.py`:

```bash
python app.py
```

If your application uses a different entry point, replace this command with the correct one.

## 📊 Evaluation

A research assistant should be evaluated on the quality of its retrieved evidence and generated synthesis—not simply on whether the answer sounds convincing.

| Evaluation area | What to measure |
|---|---|
| Retrieval relevance | Precision@k, Recall@k, nDCG@k |
| Citation coverage | Share of factual claims linked to a source |
| Evidence faithfulness | Whether cited sources actually support the claims |
| Completeness | Whether the answer covers the requested methods, datasets, and limitations |
| Contradiction handling | Whether conflicting findings are identified |
| Robustness | Behaviour on vague, multi-part, and domain-specific questions |
| Efficiency | Response time, token usage, and estimated cost |

### Recommended experiment

Compare these approaches on the same set of research questions:

1. **Direct LLM:** answer the question without retrieval.
2. **Basic RAG:** retrieve a fixed number of sources, then generate an answer.
3. **Agentic workflow:** plan the task, select retrieval tools, and synthesise the evidence.
4. **Agentic workflow with reviewer:** add an independent evidence-review stage.

Record the dataset, question set, model configuration, and evaluation method. Report measured results rather than assuming that more agents always improve quality.

## 🔬 Research direction

This project can be extended into an applied research study around **Generative AI, agentic workflows, statistical AI, and evidence-grounded synthesis**.

One possible research question is:

> Does a multi-agent evidence-review workflow improve the factual consistency and source coverage of AI-generated scientific literature reviews compared with a single-agent RAG baseline?

Possible experiments:

| Experiment | Comparison | Possible measures |
|---|---|---|
| Multi-agent review | Single-agent vs. multiple independent reviewers | Factual consistency, human evaluation |
| Adaptive retrieval | Fixed retrieval vs. iterative query refinement | Recall@k, citation coverage |
| Conflicting evidence | Standard synthesis vs. explicit disagreement detection | Contradiction detection rate |
| Domain transfer | Evaluate on different scientific fields | Domain-wise quality |

These topics have a thematic connection to statistical AI, ensemble learning, trustworthy AI, and Generative AI. They are relevant to research interests publicly described by Professor Qiang Sun, but this project is independently developed and does not imply his supervision, endorsement, or use of his specific methods.

## 🗺️ Roadmap

Update these checkboxes as you implement and test each feature.

- [ ] Reproduce and understand the starter workflow
- [ ] Configure literature and web search tools
- [ ] Add document ingestion for research PDFs
- [ ] Build a structured paper comparison table
- [ ] Add parallel paper-analysis agents
- [ ] Implement claim-to-source mapping
- [ ] Add evidence and citation review
- [ ] Add adaptive retrieval
- [ ] Create a benchmark question set
- [ ] Compare single-agent, RAG, and multi-agent approaches
- [ ] Build a simple Streamlit interface
- [ ] Add report export to Markdown / PDF

## ⚠️ Limitations and responsible use

- This application is a research-support prototype, not an autonomous scientific authority.
- Search results and abstracts may omit important details from full papers.
- A citation being present does not guarantee that it supports the associated claim.
- LLM outputs may contain factual errors, omissions, or misleading interpretations.
- Human review is required before using generated material in academic, clinical, financial, or other high-stakes decisions.
- Follow publisher terms, API policies, dataset licences, and copyright restrictions. Only process documents you are authorised to use.

## 🤝 Contributing

Contributions are welcome. Useful areas include:

- New literature and document connectors
- Retrieval and reranking improvements
- Citation and evidence verification
- Reproducible evaluation datasets
- Domain-specific research workflows
- Tests, documentation, and usability improvements

Please include a clear description of the change and relevant tests with each pull request.

## 📚 Acknowledgements

This project is based on adapting and extending the open-source **Agentic AI Research Assistant** starter repository:

[denizalacam/agentic-ai-research-assistant](https://github.com/denizalacam/agentic-ai-research-assistant)

Retain the upstream licence and required copyright notices when reusing its code. Clearly describe your own modifications and do not present inherited code as entirely original work.

## 📄 License

Review the upstream repository's `LICENSE` file before redistributing modified code. Preserve applicable licence terms and notices, and add your own licence only when it is compatible with the upstream terms.

---

<div align="center">

### Search research. Connect evidence. Generate insight.

**Multi-Agent Scientific Literature Analysis System**

</div>
