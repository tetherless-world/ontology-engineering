---
layout: default
title: About
---

## Agentic Capabilities Ontology

Team AgenticCapabilities:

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

![Conceptual model, Figure 1a: requests, requirements, constraints and capabilities](files/conceptual_models/v3.0/fig1a_overview_requests.png)

![Conceptual model, Figure 1b: plans, steps, tasks, evaluation and invocations](files/conceptual_models/v3.0/fig1b_overview_plans.png)

Each box represents an ontology class and each arrow a property. The
[conceptual model section](ontology.html#conceptual-model) explains both overview figures and the detailed diagrams. The [Assignment 13 model (PDF)](files/conceptual_models/OE_13_TeamAgenticCapabilities_ConceptualModel.pdf)
contains the complete version 5.0 documentation.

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
    <td>6. Maintenance</td>
    <td><a href="gettinginvolved.html#maintenance-policy">Maintenance and evolution policy</a> for version identifiers, testing and archived releases</td>
  </tr>
</table>

## Acknowledgements

This project is part of Ontology Engineering (Fall 2026) at Rensselaer Polytechnic Institute. We thank the instructors
and the teaching assistant for their feedback on each version of our artifacts.
