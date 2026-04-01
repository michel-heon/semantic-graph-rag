# semantic-graph-rag

## Vue d'ensemble

**semantic-graph-rag** est une architecture expérimentale de type GraphRAG combinant l'IA générative et les technologies du web sémantique afin de permettre l'interrogation structurée, explicable et contextuelle de collections de documents hétérogènes.

Ce projet explore l'intégration de :

* Modèles de langage (LLM)
* Graphes de connaissances (RDF / OWL)
* Requêtes SPARQL
* Représentations vectorielles (embeddings)

L'objectif est de dépasser le RAG traditionnel en introduisant **le raisonnement sémantique et la représentation explicite des connaissances**.

---

## Fonctionnalités

* Recherche hybride (vectorielle + traversée de graphe)
* Représentation des connaissances en RDF
* Requêtes SPARQL pour le raisonnement structuré
* IA explicable via le contexte du graphe
* Pipeline modulaire (ingestion → traitement → indexation → requête)

---

## Architecture

Le système suit une architecture modulaire :

```
ingest/     → ingestion des données (PDF, HTML, APIs)
process/    → transformation (nettoyage, conversion RDF)
export/     → indexation graphe + vecteurs
config/     → fichiers de configuration
bin/        → scripts et automatisation
logs/       → journaux d'exécution
```

Composants principaux :

* Entrepôt de vecteurs (embeddings)
* Entrepôt de triplets (ex : Fuseki)
* Interface LLM (Azure OpenAI / AWS Bedrock / autres)
* Couche d'orchestration (fusion et routage des requêtes)

---

## Cas d'usage

* Assistants de connaissances académiques (ex : intégration postdoc)
* Intelligence documentaire en entreprise
* Exploration de documents réglementaires et juridiques
* Recherche sémantique sur données structurées et non structurées

---

## Flux de traitement

1. Ingestion des documents (PDF, HTML, APIs)
2. Extraction et normalisation du contenu
3. Conversion des éléments structurés en RDF
4. Génération des embeddings
5. Stockage :
   * RDF dans un entrepôt de triplets
   * Embeddings dans une base de données vectorielle
6. Requête :
   * Graphe sémantique (SPARQL)
   * Similarité vectorielle
7. Fusion des résultats via un LLM

---

## Technologies

* RDF / RDFS / OWL
* SPARQL (Apache Jena Fuseki)
* Bases de données vectorielles (OpenSearch, FAISS)
* Fournisseurs LLM (Azure OpenAI, AWS Bedrock)
* Python / Bash / Java

---

## Installation (conceptuelle)

```bash
git clone https://github.com/michel-heon/semantic-graph-rag.git
cd semantic-graph-rag
```

Configurer les dépendances selon la pile technologique choisie.

---

## Feuille de route

* [ ] Couche d'orchestration des requêtes GraphRAG
* [ ] Pipeline d'extraction RDF automatisé
* [ ] Stratégies de classement hybride
* [ ] Interface d'explicabilité (visualisation du graphe)
* [ ] Intégration avec des sources de données d'entreprise

---

## Licence

Sous licence Apache 2.0.

Voir le fichier [LICENSE](LICENSE) pour les détails.

---

## Auteur

Michel Héon, PhD
Cotechnoe Inc.

---

## Notes

Ce projet s'inscrit dans des travaux de R&D sur les **architectures d'IA sémantique** combinant RAG et graphes de connaissances.
