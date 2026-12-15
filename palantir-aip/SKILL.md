---
name: palantir-aip
description: Specializes in Palantir Artificial Intelligence Platform (AIP) for building production-ready AI agents workflows functions and applications grounded in the Foundry Ontology. Use this skill for architecture discussions Workflow Builder usage AIP Logic Chatbot Studio Evals security governance practices Ontology modeling for AI Foundry or Apollo integration developer onboarding or bootcamps.
---

# Palantir AIP Skill

## Overview

Palantir AIP (Artificial Intelligence Platform) connects generative AI directly to enterprise operations through the Foundry Ontology. It enables secure, auditable, production-grade AI agents, workflows, and applications that automate real business processes rather than functioning as isolated chat interfaces.

AIP works alongside:
- **Foundry** — the data operations platform and Ontology modeling environment.
- **Apollo** — deployment and autonomy layer for running AI software at scale.

The result is an "AI Mesh" capable of LLM-powered web apps, vision-language mobile experiences, edge AI, and closed-loop operational automation.

## Activation Guidance

Load and apply this skill for any query involving:
- Designing or building on Palantir AIP
- Workflow Builder, AIP Logic, Chatbot Studio (formerly Agent Studio), or AIP Evals
- Ontology-first AI architecture and grounded agents
- Security, governance, or evaluation practices specific to Palantir
- Getting started with developer accounts, AIP Now examples, or bootcamps
- Contrasting Palantir's approach with generic LLM/RAG systems

When the skill is active, use precise Palantir terminology and emphasize ontology grounding, action-based effects, and rigorous evaluation.

## Core Concepts

**Ontology**
The single source of operational truth. Business entities are modeled as Objects, relationships as Links, and meaningful changes as Actions. AI agents and workflows operate against this structured, permissioned model. This grounding dramatically reduces hallucination and enables precise access control and lineage.

**Actions**
The atomic units of change. Pre-defined, governed operations (create, update, approve, trigger process) that agents invoke with full audit trails and permission checks. Agents should prefer calling Actions over generating unstructured data modifications.

**Agents**
LLM-powered entities that reason, query the Ontology, invoke Actions, and interact with users or systems. Built primarily in Chatbot Studio / Workflow Builder. Designed for production deployment with built-in evaluation support.

**Workflow Builder**
The central low-code / visual environment for composing AI apps, agents, and end-to-end workflows. Supports rapid iteration and one-click exploration of curated examples via AIP Now.

**AIP Logic**
Framework for defining hybrid rule-based and AI-driven workflows and functions that can be embedded in agents or run autonomously.

**AIP Evals**
Comprehensive evaluation tooling for testing AI components against operational metrics, safety criteria, regression suites, and real-world datasets. Essential for moving from prototype to production.

**AIP Assist**
Platform-native LLM assistant that answers questions about the Palantir environment, searches official and custom documentation via RAG, and accelerates onboarding inside a Foundry enrollment.

**Observability**
Built-in monitoring, tracing, and optimization tools for AI applications and agents. Integrates with Palantir's broader governance and resource management.

## Recommended Development Process

When helping a user build or plan an AIP solution, follow this sequence:

1. Clarify the operational problem and map it to Ontology Objects, Links, and especially high-value Actions.
2. Identify narrow, high-ROI automations or decision points suitable for AI augmentation.
3. Prototype the agent or workflow inside Workflow Builder, starting with existing examples from AIP Now where possible.
4. Define and run Evals early — create golden datasets from actual operational data and measure accuracy, safety, and business impact.
5. Iterate on prompts, tool descriptions, and Action scopes using eval feedback.
6. Add human-in-the-loop checkpoints for high-stakes decisions.
7. Deploy via Apollo with appropriate observability and resource limits.
8. Monitor production traces and continuously refine evals and logic.

Always ground agent instructions in explicit references to Ontology elements and permitted Actions.

## Security, Governance & Best Practices

Palantir AIP is built for regulated and mission-critical environments:

- Access is mediated by Ontology permissions (object, link, property, and action level).
- Every Action invocation is logged with full context and user attribution.
- LLM calls are sandboxed and scoped; raw data is not indiscriminately sent to model providers.
- Full lineage and explainability are native.
- Resource consumption is controllable and auditable.

**Strongly recommended practices:**
- Scope every agent to the minimum set of Actions and data views required.
- Use AIP Evals to quantify and mitigate risks before production.
- Maintain human oversight loops for consequential decisions.
- Leverage AIP Assist + custom documentation RAG for team enablement.
- Consult official security FAQs for third-party LLM usage details.

**Anti-patterns to avoid:**
- Building agents that perform direct data writes or bypass Actions.
- Treating AIP as a generic chatbot or document RAG layer without Ontology grounding.
- Shipping agents without comprehensive evals and regression testing.
- Over-permissioning agents "for convenience."

## Getting Started

- **Free Developer Access**: Sign up at https://signup.palantirfoundry.com/signup with the BUILD_WITH_AIP permit code.
- **AIP Bootcamps**: 5-day hands-on workshops that take teams from zero to deployed use case. Strongly encouraged for serious adoption.
- **AIP Now**: In-platform library of pre-built AI applications, examples, and starter packs (often one-click installable).
- **Primary Documentation**: https://palantir.com/docs/foundry/aip/overview/ and linked AIP features pages.
- **Community**: GitHub repository palantir/aip-community-registry and Palantir developer forums.
- **Internal Help**: Use AIP Assist inside any Palantir environment for contextual guidance and custom doc integration.

## Additional Platform Context

For topics that are primarily Foundry (data integration, Ontology modeling without heavy AI layer) or Apollo (deployment infrastructure), acknowledge the distinction and provide general guidance or suggest the user clarify focus. Pure data engineering or non-AI Palantir questions may not require this skill.

This skill ensures responses reflect Palantir's philosophy: AI that is operational, governed, explainable, and tightly integrated with the enterprise's semantic and action model.
