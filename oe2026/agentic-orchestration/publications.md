---
layout: default
title: publications
---

[Final Paper](#final-paper) | [Abstract](#abstract) | [Contents](#contents) | [Read the Paper](#read-the-paper) | [How to Cite](#how-to-cite) | [Earlier Versions](#earlier-versions) | [Other Reports](#other-reports)

## Publications

### Final Paper

**The Agentic Capabilities Ontology: A Semantic Layer for Orchestrating the Tools and Skills of LLM Agents**

Gia Oriana Santos, Barbara Kotlan, Jiaying Wang, Jialin Fang, Elioenai Lincon Guedes Alves<br>
*RPI Technical Report, Ontology Engineering 2026* · Team Agentic Capabilities · Final paper, December 11, 2026

<a href="files/papers/OE_13_TeamAgenticCapabilities_FinalPaper.pdf"><strong>Open the PDF</strong></a> ·
<a href="files/papers/OE_13_TeamAgenticCapabilities_FinalPaper.pdf" download>Download the PDF</a> ·
<a href="files/papers/OE_13_TeamAgenticCapabilities_FinalPaper.docx" download>Download the Word document</a>

### Abstract

Large language model (LLM) agents now extend themselves through tools and skills. As the number of tools and skills
grows, the agent must choose which ones to use, how to order them, and which valid plan best matches the task and the
user's execution preferences. Today, LLMs make these decisions implicitly from natural-language descriptions. As a
result, they can miss needed calls, make unnecessary ones, violate dependencies, and leave a trail that is hard to
explain or reproduce. We present the Agentic Capabilities Ontology, the core of a semantic layer that runs inside the
agent harness, between the user and the agent. The ontology treats tools and skills as parallel providers of agentic
capabilities. It describes each provider's inputs, outputs, preconditions, and dependencies, and it records tool
invocations and skill invocations alike as provenance. It also describes the user constraints that drive
constraint-based orchestration. The ontology reuses AgentO, P-Plan, PROV-O, and OWL-S. It models requests and their
information requirements, user-specified constraints, candidate orchestration plans composed of workflow steps, and
plan evaluations. These evaluations score each plan on decision criteria such as tool call count, token cost, and
evidence coverage. We evaluate the ontology on a personalized supplement-recommendation use case with five core
skills, three MCP servers, and one CLI. Nine competency questions, answered with SPARQL queries, cover plan selection,
required tools and skills, parallel execution, constraint violations, prerequisite readiness, and explanations for
each choice. The ontology contributes three inference capabilities. It infers:

1. which skills and tools a request needs and which candidate orchestration plan is selected;
2. task dependencies from the information artifacts that tasks consume and produce, which determine which steps must
   run in sequence and which can run in parallel; and
3. a trace from every capability, plan, and execution order to the requirement or constraint that justifies it.

### Read the Paper

<iframe src="files/papers/OE_13_TeamAgenticCapabilities_FinalPaper.pdf" style="width: 100%;height: 800px;border: none;"></iframe>

### How to Cite

```bibtex
@techreport{santos2026agenticcapabilities,
  title       = {The Agentic Capabilities Ontology: A Semantic Layer for Orchestrating the Tools and Skills of LLM Agents},
  author      = {Santos, Gia Oriana and Kotlan, Barbara and Wang, Jiaying and Fang, Jialin and Guedes Alves, Elioenai Lincon},
  institution = {Rensselaer Polytechnic Institute},
  type        = {RPI Technical Report},
  note        = {Ontology Engineering 2026, final paper},
  year        = {2026}
}
```

### Earlier Versions

- [Draft paper](files/papers/OE_13_TeamAgenticCapabilities_DraftPaper.pdf) (Assignment 13, December 5, 2026,
  15 pages)

## Other Reports

- [Ontology Development Report](files/reports/OE_6_TeamAgenticCapabilities_Report.pdf) (Assignment 6, October 16,
  2026): how the team built the first ontology from the Assignment 5 conceptual model, with each member's
  contribution and use of generative AI.
