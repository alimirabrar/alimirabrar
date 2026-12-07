# Mir Abrar Ali

**AI Engineer · LLMs, RAG, Document Intelligence & Voice AI**

Hyderabad, India · [LinkedIn](https://linkedin.com/in/mir-abrar-ali)

I build and evaluate applied AI projects, with a focus on making document extraction and conversational-agent behavior measurable.

My portfolio demonstrates applied AI evaluation and hands-on Azure Databricks lakehouse engineering with PySpark, Delta Lake, Unity Catalog, and MLflow.

## What I focus on

- **Applied AI product engineering:** Multimodal document workflows, spreadsheet copilots, voice interfaces and resilient inference services.
- **Document intelligence:** OCR and LLM-based extraction, typed validation, and data-quality measurement.
- **LLM evaluation:** field-level accuracy, coverage, error analysis, and repeatable test cases.
- **Voice-agent evaluation:** tool-use checks, response requirements, and latency budgets for structured conversation traces.

## Featured projects

### [KASHFARA — Applied AI Product Suite](https://github.com/alimirabrar/kashfara)

**Flagship project** · [Product website](https://kashfara.com) · [Source code](https://github.com/alimirabrar/kashfara)

An end-to-end AI application suite bringing together bilingual document intelligence, AI-assisted spreadsheet workflows and conversational voice interfaces for enterprise use cases.

| Product | Engineering highlights | Demo |
| --- | --- | --- |
| **Kashfara Vision** | Arabic/English OCR, multi-format document ingestion, classification, structured field extraction, source-linked bounding boxes, resume/JD matching, editable digital forms and citation-grounded Q&A. | [Explore Vision](https://kashfara.com/demo) |
| **Kashfara Spreadsheet** | Excel/CSV workspace with in-cell AI prompts, selection-aware assistance, structured cell and style updates, charts and analytical reports. | [Explore Spreadsheet](https://kashfara.com/spreadsheet/demo) |
| **Kashfara Voice Studio** | Configurable recruitment and sales conversation demos, audio input/output, transcript handling and WebSocket-based voice inference. | [Explore Voice Studio](https://kashfara.com/voice-studio/demo) |

**Engineering deep dive**

- **Inference reliability:** Multi-provider orchestration, capability-aware routing, provider health and quota monitoring, bounded execution budgets and JSON recovery.
- **Trustworthy extraction:** Evidence matching, coordinate normalization, explicit review states, citation validation and document prompt-injection isolation.
- **Full-stack delivery:** Next.js API routes, typed data contracts, interactive React workspaces and serverless deployment architecture.

**Technology:** TypeScript · Next.js · React · Tailwind CSS · Gemini · Groq · PDF.js · Tesseract.js · SheetJS · Zod · Vercel

[Inference orchestration](https://github.com/alimirabrar/kashfara/blob/main/src/services/ai/inference-orchestrator.ts) · [Evidence verification](https://github.com/alimirabrar/kashfara/tree/main/src/services/evidence) · [API architecture](https://github.com/alimirabrar/kashfara/tree/main/src/app/api) · [Architecture decision records](https://github.com/alimirabrar/kashfara/tree/main/docs/adr)

The public implementation contains the application, API routes and inference integration for the demos, using external model providers.

### [Voice Agent Evaluation Playground](https://github.com/alimirabrar/voice-agent-evaluation-playground)
A model-agnostic Python CLI that evaluates structured agent traces for expected tool use, required phrases, and latency budgets. Includes synthetic fixtures and unit tests; it does not record audio or call a model.

### [Document Extraction QA Bench](https://github.com/alimirabrar/document-extraction-qa-bench)
A Python evaluator for structured extraction results against synthetic ground truth. It reports exact and normalized field accuracy, coverage, extra fields, and strict document pass rate. It does not process PDFs.

### [Azure Databricks Document Intelligence Lakehouse](https://github.com/alimirabrar/azure-databricks-docintel-lakehouse)
OCR and Azure OpenAI structured extraction with Pydantic validation, Delta medallion tables, and MLflow-tracked accuracy.

### [IBM AI Enterprise Workflow Capstone](https://github.com/alimirabrar/ibm-ai-workflow-capstone)
Streaming revenue-prediction capstone project.

## Technical areas

**AI application engineering:** Multimodal AI · Agentic workflows · Evidence-grounded extraction · Model orchestration · TypeScript · Next.js · React · Serverless APIs

Python · SQL · LLMs · RAG · Azure OpenAI · Azure Databricks · PySpark · Pydantic · MLflow · FastAPI

## Current focus

Developing Kashfara as a portfolio of AI applications for document processing, spreadsheet automation and voice interactions, with an emphasis on reliable inference and verifiable outputs.

Building clearer evaluation workflows for document extraction and voice-agent systems, using synthetic examples and explicit limitations.

## Connect

[LinkedIn](https://linkedin.com/in/mir-abrar-ali) · Hyderabad, India
