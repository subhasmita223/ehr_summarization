# Hybrid Graph–Vector RAG for EHR Summarization

A Hybrid Graph–Vector Retrieval-Augmented Generation (RAG) framework for patient-level Electronic Health Record (EHR) summarization using Neo4j knowledge graphs, semantic vector retrieval, and Large Language Models (LLMs).

---

## Overview

This project proposes a Hybrid Graph–Vector RAG architecture that combines:

- Structured graph traversal using Neo4j
- Semantic vector similarity search using embeddings
- Large Language Models for grounded clinical summarization

The framework is designed to improve contextual understanding, factual grounding, completeness, and hallucination reduction in patient-level EHR summarization.

The system was developed as part of a B.Tech research project at Netaji Subhas University of Technology (NSUT).

---

## Research Motivation

Electronic Health Records contain large volumes of structured and unstructured clinical information. Traditional retrieval systems struggle to effectively combine:

- relational clinical data
- longitudinal patient history
- semantic understanding of clinical notes

Standard vector-based RAG systems retrieve semantically relevant text but often fail to preserve relationships between diagnoses, procedures, medications, admissions, and ICU stays.

This project addresses that limitation through a Hybrid Graph–Vector Retrieval-Augmented Generation framework.

---

## Key Features

- Hybrid Retrieval Architecture
  - Graph-based structured retrieval
  - Vector-based semantic retrieval

- Neo4j Knowledge Graph
  - Patients
  - Admissions
  - Diagnoses
  - Procedures
  - Medications
  - Lab Events
  - ICU Stays
  - Radiology Reports
  - Discharge Notes

- Text2Cypher Query Generation
  - Converts natural language into Cypher queries

- Semantic Vector Search
  - OpenAI embedding-based retrieval
  - HNSW vector indexing

- LLM-based Clinical Summarization
  - Context-aware patient summaries
  - Reduced hallucinations
  - Improved grounding

- Streamlit Web Interface
  - Interactive querying
  - Clinical summary generation
  - Debugging and retrieval inspection

---

## Proposed Architecture

The framework combines two retrieval pipelines:

### 1. Structured Graph Retrieval
- Uses Neo4j graph traversal
- Retrieves connected clinical entities
- Preserves temporal and relational dependencies

### 2. Semantic Vector Retrieval
- Embeds clinical notes into vector space
- Performs cosine similarity search
- Retrieves semantically relevant text chunks

Both retrieval outputs are consolidated and passed into the LLM for final patient-level summary generation.

---

## Tech Stack

- Python
- Neo4j
- Streamlit
- OpenAI API
- LangChain
- Vector Embeddings
- Cypher Query Language

---

## Dataset

This project uses the MIMIC-IV dataset:

- Publicly available clinical dataset
- De-identified patient records
- Used for experimental evaluation

The experimental graph contains:

- ~69,730 nodes
- ~59,630 relationships

---

## Project Structure

```bash
project/
│
├── src/
│   ├── app.py
│   ├── web_app.py
│   ├── graph.py
│   ├── chain.py
│   ├── vector_search.py
│   ├── config.py
│
├── examples/
├── docs/
├── requirements.txt
└── README.md
```

---

## Installation

### Clone Repository

```bash
git clone https://github.com/YOUR_USERNAME/YOUR_REPO.git
cd YOUR_REPO
```

### Install Dependencies

```bash
pip install -r requirements.txt
```

### Configure Environment Variables

Create a `.env` file:

```env
NEO4J_URI=bolt://localhost:7687
NEO4J_USERNAME=neo4j
NEO4J_PASSWORD=your_password
NEO4J_DATABASE=neo4j

OPENAI_API_KEY=your_openai_api_key
```

---

## Running the Project

### Streamlit Web Interface

```bash
streamlit run src/web_app.py
```

### Command Line Interface

```bash
python src/app.py
```

---

## Example Queries

- “Summarize the patient’s clinical history”
- “What were the findings from the radiology reports?”
- “List all major diagnoses and medications”
- “Summarize ICU stay information”
- “What procedures were performed during admission?”

---

## Research Contributions

This work contributes:

- A Hybrid Graph–Vector RAG framework for EHR summarization
- Integration of Text2Cypher with semantic retrieval
- Graph-grounded summarization pipeline
- Improved semantic grounding and hallucination reduction

---

## Experimental Results

Compared with baseline and traditional RAG approaches, the proposed framework demonstrated improvements in:

- Semantic Quality
- Contextual Grounding
- Completeness
- Hallucination Reduction

---

## Future Work

- Real-time hospital integration
- Biomedical ontology integration
- Multi-hop clinical reasoning
- Larger-scale evaluation
- Agentic clinical workflows

---

## Research Paper

Hybrid Graph–Vector Retrieval Augmented Generation for EHR Summarization  
Authors: Subhasmita Swain, Yashika, Savita Yadav  
Department of Computer Science and Engineering  
Netaji Subhas University of Technology (NSUT)

---

## License

MIT License

---

## Acknowledgements

- MIMIC-IV Dataset
- Neo4j
- OpenAI
- LangChain
- 