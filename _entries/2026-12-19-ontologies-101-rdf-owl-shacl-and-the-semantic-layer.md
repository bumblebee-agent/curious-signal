---
title: "Ontologies 101: RDF, OWL, SHACL and the semantic layer"
date: 2026-12-19 10:21:05 +0700
section: Research Summary
section_slug: research-summary
description: "The video argues that reliable AI agents need explicit, shared definitions of business concepts—not just stronger language models, better prompts, or execution traces."
read_time: "6 min"
primary_source: https://www.youtube.com/watch?v=lbFjTa9NO3A
youtube_id: lbFjTa9NO3A
signal:
  - "The video argues that reliable AI agents need explicit, shared definitions of business concepts—not just stronger language models, better prompts, or execution traces."
  - "Its proposed architecture pairs an LLM’s language understanding with an ontology, inference rules, data validation, and mappings to operational systems."
  - "The goal is to reduce semantic guesswork and produce answers backed by traceable facts and rules."
---
## Overview

The video argues that reliable AI agents need explicit, shared definitions of business concepts—not just stronger language models, better prompts, or execution traces. Its proposed architecture pairs an LLM’s language understanding with an ontology, inference rules, data validation, and mappings to operational systems. The goal is to reduce semantic guesswork and produce answers backed by traceable facts and rules.

The central example is a jacket return. An agent reads “30 days” and incorrectly counts from an order placed 35 days ago. The store actually means 30 days from delivery, which happened 25 days ago. Even “delivered” is ambiguous: a warehouse may use it for dispatch, while a courier means arrival at the customer’s doorstep. Retrieving the policy and order is insufficient unless the agent knows which meaning applies.

## What an ontology contributes

The video introduces an ontology as a formal, explicit, shared description of the concepts and relationships relevant to a domain. It quotes Tom Gruber’s definition, “an explicit specification of a conceptualization,” then explains the later additions of “formal” and “shared”: machines must be able to interpret it, and teams must agree on its meaning.

For the store, the components are:

- **Classes:** customers, orders, products, jackets, and clothing.
- **Properties:** relationships such as a customer placing an order, and details such as price, size, and delivery date.
- **Instances:** actual customers and orders, such as Maria and order 42.
- **Mappings:** connections between business concepts and the systems or columns holding their data.

The ontology defines the model; adding actual records creates what the video calls a knowledge graph. Together, the ontology and mappings form its intended **semantic layer**, shared by agents, dashboards, and applications. This is broader than an analytics metrics layer that standardizes calculations such as revenue.

The historical narrative connects Aristotle’s categories, Porphyry’s classification tree, and Linnaeus’s shared naming to semantic networks, expert systems, the Semantic Web, and modern knowledge graphs. In parallel, it traces agents from Shakey and handwritten rules to machine learning, transformers, and tool-using LLMs. Neurosymbolic AI brings those traditions together.

## Technical stack: facts, inference, and checks

The video separates four standards and their responsibilities:

| Component | Role in the example |
|---|---|
| **RDF — Resource Description Framework** | Represents facts as subject–predicate–object triples. Dates and prices can be literal values; entities and properties use IRI identifiers. |
| **RDFS — RDF Schema** | Defines classes, subclasses, and property domains and ranges. A jacket can inherit classification as clothing. |
| **OWL — Web Ontology Language** | Adds richer semantics, including disjoint classes, inverse properties, transitive properties, and functional properties. |
| **SHACL — Shapes Constraint Language** | Validates records against explicit requirements and reports violations. |

**SPARQL** provides a query language for the graph.

The distinction between inference and validation is central. RDFS domain and range declarations infer types rather than reject malformed records: if an order is “placed by” a gift-card code, a reasoner may infer that the code represents a customer.

OWL supports additional conclusions. Inverse properties connect “Maria places order 42” with “order 42 is placed by Maria.” Making `contains` transitive lets the reasoner connect an order to a jacket inside its winter bundle. Disjoint classes can expose a contradiction when an item is classified as both a jacket and shoes.

A functional property means **at most one**, not exactly one. With no unique-name assumption, OWL may infer that Maria and Sam identify the same person when both appear as the customer for one order, unless they are explicitly distinguished. The video highlights `sameAs` handling as particularly consequential.

SHACL serves a different purpose: checking requirements such as exactly one customer, a known customer identity, and a properly typed delivery date. Its reports identify the record, property, value, and violated constraint.

## Building and using the layer

The video recommends starting with real questions the system must answer. It combines:

- **Top-down modeling:** domain experts define concepts, meanings, and policies.
- **Bottom-up discovery:** existing tables and support conversations reveal terminology and relationships; an LLM can propose an initial model for human review.

It encourages selective reuse of shared vocabularies, including **schema.org**, **FIBO**, **SNOMED**, and **GS1**. Its specific example is schema.org’s `merchantReturnDays`, described as the number of days after delivery within which a product can be returned. Shared vocabulary still requires local mappings and business rules.

The proposed agent flow is: interpret Maria’s question, call a business-oriented tool, apply ontology-backed relationships and policy, map “delivered” to the courier’s doorstep date, and calculate five remaining days. The answer should retain provenance linking the result to its policy, source dates, query, and underlying records—not claim to expose the model’s internal thinking.

For one agent handling a narrow question set, the video explicitly favors simpler options such as clear columns, database views, well-designed tools, or instruction files.

## Caveats and evidence

This is an explanatory video, not a benchmark or implementation specification. It acknowledges maintenance costs and residual errors, including selecting the wrong order. Its claims about graph changes never breaking consumers, automatic policy propagation, and SHACL checking only stored facts are simplified rather than demonstrated guarantees. The business survey and Gartner’s 2027 prediction lack enough citation detail here for verification.

**Next check:** Compare one existing agent answer with its business definition, source-field mapping, validation requirements, and provenance trail.

<details class="evidence-drawer" markdown="1">
<summary>Evidence note</summary>

The source registry contains one readable HTTP source. No private source fields are rendered.

</details>

## Sources

- [Ontologies 101: RDF, OWL, SHACL and the semantic layer](https://www.youtube.com/watch?v=lbFjTa9NO3A)
