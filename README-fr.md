# semantic-graph-rag

## Overview / Vue d’ensemble

**semantic-graph-rag** is an experimental GraphRAG architecture that combines generative AI with semantic web technologies to enable structured, explainable, and context-aware querying of heterogeneous document collections.

**semantic-graph-rag** est une architecture expérimentale de type GraphRAG combinant l’IA générative et les technologies du web sémantique afin de permettre l’interrogation structurée, explicable et contextuelle de collections de documents hétérogènes.

This project explores the integration of:
Ce projet explore l’intégration de :

* Large Language Models (LLMs) / Modèles de langage (LLM)
* Knowledge Graphs (RDF / OWL) / Graphes de connaissances
* SPARQL querying / Requêtes SPARQL
* Vector embeddings / Représentations vectorielles

The objective is to move beyond traditional RAG by introducing **semantic reasoning and explicit knowledge representation**.
L’objectif est de dépasser le RAG traditionnel en introduisant **le raisonnement sémantique et la représentation explicite des connaissances**.

---

## Key Features / Fonctionnalités

* Hybrid retrieval (vector search + graph traversal)
  Recherche hybride (vectorielle + graphe)
* RDF-based knowledge representation
  Représentation des connaissances en RDF
* SPARQL querying for structured reasoning
  Requêtes SPARQL pour le raisonnement structuré
* Explainable AI through graph context
  IA explicable via le contexte du graphe
* Modular pipeline (ingest → process → index → query)
  Pipeline modulaire

---

## Architecture

The system follows a modular pipeline approach:
Le système suit une architecture modulaire :

```
ingest/     → data ingestion (PDF, HTML, APIs)
process/    → transformation (cleaning, RDF conversion)
export/     → graph + vector indexing
config/     → configuration files
bin/        → scripts and automation
logs/       → execution logs
```

Core components / Composants principaux :

* Vector store (embeddings)
* Triple store (ex: Fuseki)
* LLM interface (Azure OpenAI / AWS Bedrock / autres)
* Orchestration layer (fusion et routage des requêtes)

---

## Use Cases / Cas d’usage

* Academic knowledge assistants (ex: postdoc onboarding)
* Enterprise document intelligence
* Regulatory and legal document exploration
* Recherche sémantique sur données structurées et non structurées

---

## Example Workflow / Flux de traitement

1. Ingest documents (PDF, HTML, APIs)
   Ingestion des documents
2. Extract and normalize content
   Extraction et normalisation
3. Convert structured elements into RDF
   Conversion en RDF
4. Generate embeddings
   Génération des embeddings
5. Store:

   * RDF in a triple store
   * embeddings in a vector database
6. Query:

   * semantic graph (SPARQL)
   * vector similarity
7. Fuse results using an LLM

---

## Technology Stack / Technologies

* RDF / RDFS / OWL
* SPARQL (Apache Jena Fuseki)
* Vector databases (OpenSearch, FAISS)
* LLM providers (Azure OpenAI, AWS Bedrock)
* Python / Bash / Java

---

## Installation (conceptual)

```bash
git clone https://github.com/<your-org>/semantic-graph-rag.git
cd semantic-graph-rag
```

Setup dependencies according to the selected stack.
Configurer les dépendances selon la pile technologique choisie.

---

## Roadmap

* [ ] GraphRAG query orchestration layer
* [ ] RDF extraction automation pipeline
* [ ] Hybrid ranking strategies
* [ ] Explainability interface (visualisation graphe)
* [ ] Integration with enterprise data sources

---

## License

Licensed under the Apache License, Version 2.0.
Sous licence Apache 2.0.

See the [LICENSE](LICENSE) file for details.

---

## Author

Michel Héon, PhD
Cotechnoe Inc.

---

## Notes

This project is part of ongoing R&D on **semantic AI architectures** combining RAG and knowledge graphs.
Ce projet s’inscrit dans des travaux de R&D sur les architectures d’IA sémantique combinant RAG et graphes de connaissances.
