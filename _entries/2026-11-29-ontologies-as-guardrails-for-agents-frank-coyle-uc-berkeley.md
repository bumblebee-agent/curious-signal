---
title: "Ontologies as Guardrails for Agents — Frank Coyle, UC Berkeley"
date: 2026-11-29 22:16:40 +0700
section: Research Summary
section_slug: research-summary
description: "The source material is a technical presentation outlining the convergence of probabilistic AI LLMs/Agentic AI and formal logical systems Ontologies , termed Neurosymbolic AI."
audio: /audio/2026/11/ontologies-as-guardrails-for-agents-frank-coyle-uc-berkeley.mp3
duration: "3 min 39 sec"
read_time: "5 min"
primary_source: https://www.youtube.com/watch?v=438fSpJ-FjE
youtube_id: 438fSpJ-FjE
signal:
  - "The source material is a technical presentation outlining the convergence of probabilistic AI LLMs/Agentic AI and formal logical systems Ontologies , termed Neurosymbolic AI."
  - "The core thesis is that LLMs operate as probabilistic \"brains in a box\" that require external logical constraints, guardrails, and structured knowledge graphs to ensure factual accuracy, safety, and operational control."
  - "The presentation details the agent loop architecture, model-specific hook systems, ontology development methodologies, and a specific stack of validation/query tools."
---
## 1. Executive Overview
The source material is a technical presentation outlining the convergence of probabilistic AI (LLMs/Agentic AI) and formal logical systems (Ontologies), termed **Neurosymbolic AI**. The core thesis is that LLMs operate as probabilistic "brains in a box" that require external logical constraints, guardrails, and structured knowledge graphs to ensure factual accuracy, safety, and operational control. The presentation details the agent loop architecture, model-specific hook systems, ontology development methodologies, and a specific stack of validation/query tools.

## 2. Core Architecture & Data Flow
### 2.1 LLM Operational Model
- **Mechanism**: Tokens in → Tokens out. Operates in a multi-dimensional latent space defined by embeddings (e.g., 4,096-dimensional vectors).
- **Fact Storage**: LLMs do not store facts; they map tokens to probabilistic points in latent space.
- **Hallucinations**: Inherent to the probabilistic nature of the system, not a software flaw.
- **Computational Power**: LLMs enable Turing-complete loop control via sequence, conditionals, and iteration.

### 2.2 Agent Loop Data Flow
The agent loop is modeled as a sequential data flow diagram with explicit guardrail insertion points:
1. **Input**: User prompt tokenized and fed to LLM alongside available tool definitions.
2. **LLM Processing**: LLM evaluates request and outputs tool selection + parameters.
3. **Stop Reason Evaluation**: System checks `stop_reason`. If `stop_reason == "tool_use"`, execution proceeds; otherwise, loop terminates or handles other reasons (e.g., token limits).
4. **Pre-Tool Validation**: Input shape and parameters are validated before execution.
5. **Tool Execution**: External code runs the specified tool.
6. **Post-Tool Validation**: Output is examined for semantic correctness and shape compliance.
7. **Response Generation**: LLM receives validated results and generates the final user-facing response.

## 3. Model-Specific Integration Points (Hooks)
Frontier models (specifically Claude/Anthropic) expose event-driven hooks for external guardrail implementation without core code modification:
- `session_start` / `session_end`
- `user_prompt_submit`
- `permission_request`
- `pre_tool_use` (Triggers before tool execution; ideal for input validation)
- `post_tool_use` (Triggers after execution; ideal for output validation)

## 4. Ontology & Knowledge Graph Framework
### 4.1 Development Ladder
1. **Taxonomy/Glossary**: Establish shared terminology and synonyms.
2. **Ontology**: Define classes, attributes, and hierarchies to enable reasoning.
3. **Knowledge Graph**: Populate with domain-specific facts and details.
4. **Guardrails/Constraints**: Enforce rules, policies, and logical boundaries.

### 4.2 Reference Ontologies & Standards
- `schema.org`: Standardized web vocabulary (orders, customers, etc.).
- `FOAF` (Friend of a Friend): Social network knowledge representation.
- `SCOs`: Conceptual organization of terms.
- `PROV-O`: Provenance tracking (entities, activities, agents).
- `ODRL`: Policy and governance definition.

### 4.3 Semantic Reasoning & Properties
- **RDFS**: Defines `domain` and `range` for properties to enable inference (e.g., `orders` property infers left entity = customer, right entity = product).
- **OWL (Web Ontology Language)**:
  - `transitive property`: Inference cascades (e.g., Denver → Colorado → USA).
  - `inverse property`: Bidirectional relation mapping (e.g., `orders` ↔ `ordered_by`).
  - `functional property` & `owl:sameAs`: Enforces single-value constraints and merges duplicate entity references.
- **First-Class Relations**: In knowledge graphs, relations themselves are entities capable of holding properties (e.g., `creator`, `timestamp`, `source`).

## 5. Guardrail & Validation Tool Stack
| Tool | Role/Qualifier | Configuration/Function |
| :--- | :--- | :--- |
| **Pydantic** | Data Validation | Catches format errors; enforces field constraints (e.g., regex matching for refund fields). |
| **Shackle** | JSON Shape Validation | Enforces structural compliance; validates min/max counts and required fields. |
| **Sparkle** | Knowledge Graph Query | Query language for traversing and interrogating ontology relationships. |
| **Swirl** | Rule/Policy Engine | Defines logical rules and policy constraints for the knowledge base. |
| **TO Explorer** | Ontology Mapping Utility | Web-based tool (Code Supreme AI) that maps domain descriptions to existing ontologies (`FOAF`, `SCOs`, `PROV-O`) to assist in taxonomy initialization. |

## 6. Risks & Implementation Constraints
- **Probabilistic Uncertainty**: LLM outputs are inherently non-deterministic; guardrails must be applied at every loop iteration.
- **Hook Volatility**: Model-specific hooks (e.g., Anthropic's event system) are subject to change over time; integration requires version monitoring.
- **Ontology Definition Ambiguity**: Lack of standardized definitions (e.g., categorical disputes like "hot dog vs. sandwich") can cause reasoning failures. Explicit glossary alignment is required before ontology construction.
- **Validation Overhead**: Inserting validation at `pre_tool_use` and `post_tool_use` adds latency; performance trade-offs must be evaluated.
- **Read-Only Directive**: Source setup commands and tool references are documented for architectural awareness only. No deployment, installation, or execution is authorized.

## 7. Recommended Next Steps (Read-Only)
- **Architecture Review**: Map existing agent loops to the `pre_tool_use`/`post_tool_use` hook structure to identify current guardrail gaps.
- **Tool Compatibility Check**: Verify if current LLM providers support the documented hook events (`session_start`, `pre_tool_use`, etc.) or require custom middleware.
- **Ontology Audit**: Compare existing internal taxonomies against `schema.org`, `FOAF`, and `PROV-O` to identify reusable terms and reduce duplication.
- **Validation Stack Assessment**: Evaluate `Pydantic` and `Shackle` configurations against current JSON payload schemas to ensure shape and semantic constraints are enforced.
- **Query Capability Test**: Run read-only queries against the knowledge graph using `Sparkle` to verify relation inference and `owl:sameAs` merging behavior.

<details class="evidence-drawer" markdown="1">
<summary>Evidence note</summary>

The source registry contains one readable HTTP source. No private source fields are rendered.

</details>

## Sources

- [Ontologies as Guardrails for Agents — Frank Coyle, UC Berkeley](https://www.youtube.com/watch?v=438fSpJ-FjE)
