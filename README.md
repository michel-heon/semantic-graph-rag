# semantic-graph-rag

## Overview

**semantic-graph-rag** is an experimental GraphRAG architecture that combines generative AI with semantic web technologies to enable structured, explainable, and context-aware querying of heterogeneous document collections.

This project explores the integration of:

* Large Language Models (LLMs)
* Knowledge Graphs (RDF / OWL)
* SPARQL querying
* Vector embeddings

The objective is to move beyond traditional RAG by introducing **semantic reasoning and explicit knowledge representation**.

---

## Key Features

* Hybrid retrieval (vector search + graph traversal)
* RDF-based knowledge representation
* SPARQL querying for structured reasoning
* Explainable AI through graph context
* Modular pipeline (ingest → process → index → query)

---

## Architecture

The system follows a modular pipeline approach:

```
ingest/     → data ingestion (PDF, HTML, APIs)
process/    → transformation (cleaning, RDF conversion)
export/     → graph + vector indexing
config/     → configuration files
bin/        → scripts and automation
logs/       → execution logs
```

Core components:

* Vector store (for embeddings)
* Triple store (e.g., Fuseki)
* LLM interface (Azure OpenAI / AWS Bedrock / others)
* Orchestration layer (query routing and fusion)

---

## Use Cases

* Academic knowledge assistants (e.g., postdoc onboarding)
* Enterprise document intelligence
* Regulatory and legal document exploration
* Semantic search over structured + unstructured data

---

## Example Workflow

1. Ingest documents (PDF, HTML, APIs)
2. Extract and normalize content
3. Convert structured elements into RDF
4. Generate embeddings for unstructured content
5. Store:

   * RDF in a triple store
   * embeddings in a vector database
6. Query:

   * semantic graph (SPARQL)
   * vector similarity
7. Fuse results using an LLM

---

## Technology Stack

* RDF / RDFS / OWL
* SPARQL (Apache Jena Fuseki)
* Vector databases (e.g., OpenSearch, FAISS)
* LLM providers (Azure OpenAI, AWS Bedrock)
* Python / Bash / Java (depending on modules)

---

## Installation (conceptual)

```bash
git clone https://github.com/<your-org>/semantic-graph-rag.git
cd semantic-graph-rag
```

Setup dependencies according to the selected stack (LLM provider, triple store, vector DB).

---

## Roadmap

* [ ] GraphRAG query orchestration layer
* [ ] RDF extraction automation pipeline
* [ ] Hybrid ranking strategies
* [ ] Explainability interface (graph visualization)
* [ ] Integration with enterprise data sources

---

## License

Licensed under the Apache License, Version 2.0.

See the [LICENSE](LICENSE) file for details.

---

## Author

Michel Héon, PhD
Cotechnoe Inc.

---

## Notes

This project is part of ongoing research and development on **semantic AI architectures** combining RAG and knowledge graphs.
