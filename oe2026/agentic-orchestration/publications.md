---
layout: default
title: publications
---

[Draft Paper](#draft-paper) | [Abstract](#abstract) | [Contents](#contents) | [Read the Paper](#read-the-paper) | [How to Cite](#how-to-cite) | [Other Reports](#other-reports)

## Publications

### Draft Paper

**The Agentic Capabilities Ontology: A Semantic Layer for Orchestrating the Tools and Skills of LLM Agents**

Gia Oriana Santos, Barbara Kotlan, Jialin Fang, Elioenai Lincon Guedes Alves, Jiaying Wang<br>
*RPI Technical Report, Ontology Engineering 2026* · Team Agentic Capabilities · Draft, Assignment 13, December 2026 · 15 pages

<a href="files/papers/OE_13_TeamAgenticCapabilities_DraftPaper.pdf"><strong>Open the PDF</strong></a> ·
<a href="files/papers/OE_13_TeamAgenticCapabilities_DraftPaper.pdf" download>Download</a>

<p class="message-highlight">This is a draft submitted for Assignment 13. The final paper will replace it on this page,
and this draft will then be listed under earlier versions.</p>

### Abstract

Large language model (LLM) agents now extend themselves in two ways: through tools, exposed by external servers like the
Model Context Protocol (MCP) and command-line interfaces, and through skills, modular packages of instructions and
resources the agent loads to perform specialized tasks. As they grow, the challenge is choosing which ones to use, how
to order them, and which valid plan best matches the task and the user's execution preferences. Furthermore, LLMs make
these decisions implicitly from natural-language descriptions. They can miss needed calls, make unnecessary ones,
violate dependencies, and leave a trail that is hard to explain or reproduce. We present the Agentic Capabilities
Ontology, an ontology that acts as a semantic layer between the user and the agent harness. It treats tools and skills
as parallel providers of agentic capabilities, describing each one's inputs, outputs, preconditions, and dependencies,
and recording tool invocations and skill invocations alike as provenance. Furthermore, it also describes constraints for
constraint-based agentic capability orchestration. The ontology reuses AgentO, P-Plan, PROV-O, and OWL-S, and models
requests and their information requirements, hard and soft constraints, candidate orchestration plans composed of
workflow steps, and plan evaluations scored on decision criteria such as tool call count, token cost, and evidence
coverage. We evaluate the ontology on a personalized supplement-recommendation use case with four skills and four
external servers, answering nine competency questions with SPARQL queries that cover use-case requirements such as plan
selection, required tools and skills, parallel execution, constraint violations, prerequisite readiness, and
explanations for each choice. The ontology contributes the following inference capabilities:

1. which skills and tools a request needs and which candidate orchestration plan is selected;
2. task dependencies from the information artifacts that tasks consume and produce to determine which steps are
   sequential and can run in parallel;
3. trace every capability, plan, and execution order to a requirement or constraint that justifies it.

### Contents

<table>
  <tr>
    <th>Section</th>
    <th>Topic</th>
    <th>Related page on this site</th>
  </tr>
  <tr>
    <td>1. Introduction</td>
    <td>Why capability orchestration should not be left to the LLM, and the three inference capabilities</td>
    <td></td>
  </tr>
  <tr>
    <td>2. Use Case</td>
    <td>Personalized supplement recommendation with four skills, four external servers and three scenarios</td>
    <td><a href="usecase.html">Use case</a></td>
  </tr>
  <tr>
    <td>3. Technical Approach</td>
    <td>Architecture of the semantic layer and the ontology's design</td>
    <td><a href="ontology.html">Concept map &amp; ontology</a></td>
  </tr>
  <tr>
    <td>4. Related Work</td>
    <td>Capability discovery and orchestration for LLM agents; ontologies for agents and workflows</td>
    <td><a href="related_work.html">Related work</a></td>
  </tr>
  <tr>
    <td>5. Evaluation</td>
    <td>The nine competency questions and their SPARQL answers; reasoner, OOPS! and hygiene checks</td>
    <td><a href="demo.html">Queries and answers</a></td>
  </tr>
  <tr>
    <td>6. Discussion</td>
    <td>Value of semantics and limitations</td>
    <td></td>
  </tr>
  <tr>
    <td>7. Use of Generative AI</td>
    <td>How the team used generative AI, how its output was checked, and advice for others</td>
    <td></td>
  </tr>
</table>

### Read the Paper

<iframe src="files/papers/OE_13_TeamAgenticCapabilities_DraftPaper.pdf" style="width: 100%;height: 800px;border: none;"></iframe>

### How to Cite

```bibtex
@techreport{santos2026agenticcapabilities,
  title       = {The Agentic Capabilities Ontology: A Semantic Layer for Orchestrating the Tools and Skills of LLM Agents},
  author      = {Santos, Gia Oriana and Kotlan, Barbara and Fang, Jialin and Guedes Alves, Elioenai Lincon and Wang, Jiaying},
  institution = {Rensselaer Polytechnic Institute},
  type        = {RPI Technical Report},
  note        = {Ontology Engineering 2026, draft paper},
  year        = {2026}
}
```

## Other Reports

- [Ontology Development Report](files/reports/OE_6_TeamAgenticCapabilities_Report.pdf) (Assignment 6, October 16,
  2026): how the team built the first ontology from the Assignment 5 conceptual model, with each member's
  contribution and use of generative AI.
