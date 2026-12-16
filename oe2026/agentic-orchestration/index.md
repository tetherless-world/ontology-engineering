---
layout: default
title: About
---

## Agentic Capabilities Ontology

A project of Team AgenticCapabilities in
[Ontology Engineering, Fall 2026](https://tw.rpi.edu/classes/ontology-engineering-fall-2026) at Rensselaer Polytechnic
Institute.

[Introduction](#introduction) | [Team](#team) | [Abstract](#abstract) | [Overview Diagram](#overview-diagram) |
[Value of Semantics](#value-of-semantics) | [Demonstration](#demonstration) | [Resources](#list-of-resources) | [Reuse, Feedback and Contributing](#reuse-feedback-and-contributing)

## Introduction

AI agents built on large language models (LLMs) get work done by calling tools, such as an MCP server or a command-line
program, and by loading skills, packaged instructions for a specialized task. Reliable execution now depends on orchestration: determining which capabilities are relevant, which must precede others, and which of several valid plans best satisfies user-specific constraints such as cost, number of tool calls, or execution of required capabilities. Agents
make these choices today by reading tool names and descriptions. Nothing guarantees that a needed call is not missed,
that a step does not run before the information it needs exists, or that the user's constraints are respected, and the
agent can rarely explain afterwards why it did what it did.

Our goal is to build an ontology that sits between the user and the agent and makes those decisions explicit. It describes
every tool and skill by what it consumes, produces, needs first and satisfies, and it describes the user's request as
information requirements and hard and soft constraints. A reasoner can then infer which tools and skills a request
needs, which steps depend on others and which can run in parallel, and which candidate orchestration plan should be
selected. Every invocation is recorded as provenance and linked to the requirement or constraint it serves, so that
"why this tool, and why in this order?" has an answer. We test the ontology on a personalized
supplement-recommendation use case with four skills and four external servers.

We anticipate three kinds of impact. Agent developers get plans that follow from stated facts rather than from an LLM's
guess, so they can be checked, reproduced and explained to users. The rules live in the ontology and not in the
queries or application code, so the same model can serve any domain: only the individuals that describe the tools,
skills and requests change. And because the ontology reuses AgentO, P-Plan, PROV-O and OWL-S, its plans and execution
traces are written in vocabularies that other systems already understand, which is a step toward ontologies acting as
guardrails for agents.

## Team

<table>
  <tr>
    <th>Member</th>
    <th>Email</th>
    <th>GitHub</th>
    <th>Profile Page</th>
  </tr>
  <tr>
    <td>Gia Oriana Santos</td>
    <td><a href="mailto:santog@rpi.edu">santog@rpi.edu</a></td>
    <td><a href="https://github.com/haimgia">haimgia</a></td>
    <td><a href="https://tw.rpi.edu/person/gia-oriana-santos">Tetherless World Constellation</a></td>
  </tr>
  <tr>
    <td>Barbara Kotlan</td>
    <td><a href="mailto:kotlab@rpi.edu">kotlab@rpi.edu</a></td>
    <td><a href="https://github.com/barbarakotlan">barbarakotlan</a></td>
    <td><a href="https://www.linkedin.com/in/barbara-kotlan">LinkedIn</a></td>
  </tr>
  <tr>
    <td>Jiaying (Michael) Wang</td>
    <td><a href="mailto:wangj63@rpi.edu">wangj63@rpi.edu</a></td>
    <td><a href="https://github.com/QuellaMC">QuellaMC</a></td>
    <td><a href="https://www.linkedin.com/in/jiayingwang02">LinkedIn</a></td>
  </tr>
  <tr>
    <td>Jialin (Gary) Fang</td>
    <td><a href="mailto:fangj6@rpi.edu">fangj6@rpi.edu</a></td>
    <td><a href="https://github.com/1jifang">1jifang</a></td>
    <td><a href="https://www.linkedin.com/in/jialin-fang-7a070032a">LinkedIn</a></td>
  </tr>
  <tr>
    <td>Elioenai Lincon Guedes Alves</td>
    <td><a href="mailto:guedee@rpi.edu">guedee@rpi.edu</a></td>
    <td><a href="https://github.com/L-oenai">L-oenai</a></td>
    <td><a href="https://www.linkedin.com/in/elioenai-alves/">LinkedIn</a></td>
  </tr>
</table>

## Abstract

Large language model (LLM) agents now extend themselves in two ways: through tools, exposed by external servers like
Model Context Protocol (MCP) and command-line interfaces, and through skills, modular packages of instructions and
resources the agent loads to perform specialized tasks. As both multiply, agents must decide which tools and which skills
to invoke, in what order, under what dependencies, and against which user preferences, and they rarely explain those
choices. We present the Agentic Capabilities Ontology, an OWL 2 DL ontology that acts as a semantic layer between the
user and the agent harness. It treats tools and skills as parallel providers of capabilities, describing each one's
inputs, outputs, preconditions, dependencies and constraints, and recording tool invocations and skill invocations alike
as provenance. The ontology reuses AgentO, P-Plan, PROV-O, OWL-S and the OMG Commons Ontology Library, and models
requests and their information requirements, hard and soft user constraints, candidate orchestration plans composed of
workflow steps, and plan evaluations scored on decision criteria such as tool call count, token cost and evidence
coverage. Defined classes and property chains let a reasoner infer which tools and skills satisfy which requirements,
how steps depend on one another through the information artifacts they consume and produce, and which plan is selected.
We evaluate the ontology on a personalized supplement-recommendation use case with four skills and four external
servers, answering nine competency questions with SPARQL over the inferred knowledge graph, covering plan selection,
required tools and skills, parallel execution, constraint violations, prerequisite readiness, and explanations of why
each was chosen.

## Overview Diagram

### System Overview

The knowledge graph (KG) layer leverages the Agentic Capabilities Ontology. It sits inside the agent harness (for example Claude Code or
Codex CLI), placed between the user's request and the agent. It decides which skills and tools the agent should run
and in what order. The diagram shows where it fits.

![System architecture: inside the harness, the NLP tool, the user preference settings and the capabilities feed the KG layer, which sends an orchestration plan to the agent; the agent executes the plan and returns a final answer to the user](images/System_Architecture.png)

- **User request.** The user sends a request to the harness.
- **NLP Tool.** The NLP tool turns the request into information requirements and passes them to the KG layer.
  Building this parser is future work, so in the demonstration the requirements are written as individuals.
- **User Preference Settings.** The user's saved preferences, such as minimizing tool calls, high evidence coverage
  or safety screening, enter the KG layer as constraints.
- **Capabilities.** The skills and tools available to the agent are described in the KG layer. Tools come from MCP
  servers and from CLI and external tools; in our use case these are the PubMed, Supplement Advisor and OpenFDA MCP
  servers and the iHerb CLI.
- **KG Layer.** This is our ontology and its individuals. A reasoner (HermiT or Pellet) infers which skills and
  tools the requirements need, how steps depend on each other, which steps can run in parallel and which candidate
  plan best meets the constraints. SPARQL queries then read the result out as the orchestration plan.
- **Orchestration plan.** The KG layer hands the selected plan, with its steps in execution order, to the agent.
- **Agent.** The agent executes the plan with the tools and skills it names.
- **Final Answer.** The agent's result is returned to the user as the response.

For this project, we only developed the Agentic Capabilities Ontology. The [demonstration](demo.html) runs it in Protégé, with each scenario's
request, preference settings and capabilities written as individuals in place of a live harness.

### Ontology Overview

The two figures below zoom into the KG layer and show the main classes of the ontology.

![Conceptual model, Figure 1a: requests, requirements, constraints and capabilities](files/conceptual_models/v3.0/fig1a_overview_requests.png)

![Conceptual model, Figure 1b: plans, steps, tasks, evaluation and invocations](files/conceptual_models/v3.0/fig1b_overview_plans.png)

Each box represents an ontology class and each arrow a property. The
[conceptual model section](ontology.html#conceptual-model) explains both overview figures and the detailed diagrams. The [Assignment 13 model (PDF)](files/conceptual_models/OE_13_TeamAgenticCapabilities_ConceptualModel.pdf)
contains the complete version 5.0 documentation.

## Value of Semantics

An agent that reads tool descriptions has to guess. Our ontology gives it facts it can reason over, and each
competency question shows a different benefit:

- **Decisions follow from definitions.** No plan is labeled "selected" in the data. The reasoner classifies the
  rank-1 candidate as selected and concludes that the others are rejected (CQ 1, CQ 6).
- **Knowledge nobody wrote down.** Task and skill dependencies, and the steps that can run in parallel, are inferred
  from what each task consumes and produces. Adding a tool or skill updates them automatically (CQ 2, CQ 8).
- **Meaning that changes the answer.** Requirements, hard constraints and soft constraints are distinct types. A
  prescribed medication becomes a hard constraint that brings in safety screening (CQ 3), and a plan that only does
  worse on a soft constraint is ranked lower rather than reported as a violation (CQ 7).
- **Explanations backed by provenance.** Every step is traced to the requirement or constraint it serves and to the
  user's preference settings, and the execution trace shows which prerequisites are still missing (CQ 4, CQ 5, CQ 9).

The semantics have limits, which the queries handle: OWL cannot compute scores or conclude that something is missing,
so scores are stored in the plan evaluations and "every requirement is met" checks are written in SPARQL. The
[demonstration](demo.html#competency-questions) explains, for each question, which feature of the ontology it relies on.

## Demonstration

The [demonstration page](demo.html) runs the ontology on the use case. It follows four users through three scenarios:

- **Ken and Jessica** make different requests with different constraints, and the ontology builds a plan for each.
  For Ken, the reasoner finds the skills, tools and MCP servers his request needs, filters and ranks the candidate
  plans, and lists the steps of the selected plan in execution order (CQ 1).
- **Dante** asks why each capability in his plan ran, and why in that order (CQ 4 and CQ 5).
- **Olivia** sets two soft constraints that trade off against each other. The demonstration shows why plan B was
  selected over plan A and which constraints each plan violates (CQ 6 and CQ 7).

The page answers all nine competency questions of the use case. Each one comes with its SPARQL query, an explanation
of the reasoning it relies on, and the results it returns. To run the queries yourself, download the
[query file](OE_13_TeamAgenticCapabilities_Queries.txt) and follow the instructions at the top of the page.

**[Go to the demonstration →](demo.html)**

## List of Resources

<table>
  <tr>
    <th>Resources</th>
    <th>Links</th>
  </tr>
  <tr>
    <td>1. Ontology</td>
    <td>Assignment 13, version 4.3. Download the <a href="TeamAgenticCapabilities.rdf">main ontology</a> and its <a href="TeamAgenticCapabilities_Individuals.rdf">individuals</a> in RDF/XML. The <a href="ontology.html#ontology">ontology page</a> includes opening instructions and earlier releases.</td>
  </tr>
  <tr>
    <td>2. Use Case</td>
    <td><a href="usecase.html">Use case document</a>, with the competency questions in Section VII</td>
  </tr>
  <tr>
    <td>3. Terminology List</td>
    <td><a href="termlist.html">Terminology list</a></td>
  </tr>
  <tr>
    <td>4. Competency Question Queries</td>
    <td><a href="demo.html">SPARQL queries and answers</a> for all nine competency questions, and the <a href="OE_13_TeamAgenticCapabilities_Queries.txt">Assignment 13 query file</a> to run in Protégé</td>
  </tr>
  <tr>
    <td>5. Presentations</td>
    <td><a href="presentations.html">Project presentations during class</a></td>
  </tr>
  <tr>
    <td>6. Publications</td>
    <td><a href="publications.html">Draft paper</a> (Assignment 13) and the Assignment 6 ontology development report</td>
  </tr>
  <tr>
    <td>7. Maintenance</td>
    <td><a href="gettinginvolved.html#maintenance-policy">Maintenance and evolution policy</a> for version identifiers, testing and archived releases</td>
  </tr>
</table>

## Reuse, Feedback and Contributing

**Reuse it.** The ontology is released under the [MIT License](license.html). Download the
[main ontology](TeamAgenticCapabilities.rdf) and import it by its IRI,
`https://tw.rpi.edu/ontology-engineering/oe2026/agentic-orchestration/`, which stays the same across versions. To apply
it to your own agent, keep the classes and properties and describe your own tools, skills and requests as individuals,
using our [individuals file](TeamAgenticCapabilities_Individuals.rdf) as a template.

**Give feedback.** Tell us what is missing, what is wrong, or how the ontology works with your agents. You can email
any member of the team listed [above](#team).

**Contribute.** The [Getting Involved](gettinginvolved.html) page lists directions we would like help with:
personalized user constraints, an NLP parser that turns a request into requirements and constraints, and explanations
built on the Explanation Ontology. It also explains how the team maintains and versions the ontology. All of our files
are in the
[`oe2026/agentic-orchestration` folder](https://github.com/tetherless-world/ontology-engineering/tree/master/oe2026/agentic-orchestration)
of the master branch of the
[course repository on GitHub](https://github.com/tetherless-world/ontology-engineering).

## Acknowledgements

This project is part of [Ontology Engineering, Fall 2026](https://tw.rpi.edu/classes/ontology-engineering-fall-2026) at
Rensselaer Polytechnic Institute. We thank the instructors and the teaching assistant for their feedback on each
version of our artifacts.
