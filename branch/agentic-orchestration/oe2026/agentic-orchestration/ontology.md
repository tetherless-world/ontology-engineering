---
layout: default
title: concept map & ontology
---

[Concept Map](#conceptual-model) | [Usage Scenarios](#usage-scenarios) | [Ontology File](#ontology) | [Ontologies Reused](#ontologies-reused) | [Ontology Prefixes](#ontology-prefixes)

## Conceptual Model

**Assignment 13 pairs conceptual model 5.0 with ontology 4.3.**
[Download the documented conceptual model (PDF)](files/conceptual_models/OE_13_TeamAgenticCapabilities_ConceptualModel.pdf). A
<a href="files/conceptual_models/OE_13_TeamAgenticCapabilities_RedlinedConceptualModel.docx" download>redlined copy (Word download)</a>
shows the changes since Assignment 12, which are to dates and file references only.

An agent choosing among skills and tools needs to explain what each one contributes and which steps must finish
before others can start. In our supplement-recommendation use case, a request can call for evidence, safety screening
or products within a budget. The ontology connects those requirements to capabilities and records how candidate
plans meet them. The two overview figures follow a request from the user's requirements to the execution of a plan.

Every figure of model 5.0 is shown below, grouped by the part of the model it covers. The
[PDF](files/conceptual_models/OE_13_TeamAgenticCapabilities_ConceptualModel.pdf) adds the axiom tables and the
competency-question walkthrough for each figure, and the [PlantUML sources](files/conceptual_models/v5.0/src/) are
available for every diagram.

**Figures:** [1a](#fig-1a) · [1b](#fig-1b) · [2](#fig-2) · [3a](#fig-3a) · [3b](#fig-3b) · [3c](#fig-3c) ·
[4](#fig-4) · [5a](#fig-5a) · [5b](#fig-5b) · [5c](#fig-5c) · [6a](#fig-6a) · [6b](#fig-6b) · [7a](#fig-7a) ·
[7b](#fig-7b) · [8a](#fig-8a) · [8b](#fig-8b) · [9a](#fig-9a) · [9b](#fig-9b) · [9c](#fig-9c) · [9d](#fig-9d) ·
[9e](#fig-9e)

### Usage Scenarios

The figures below use examples from the three usage scenarios of our [use case](usecase.html) (Section III). The
scenarios have four fictional users who ask a supplement recommender agent for help. The agent has five core skills
(personalized supplement recommendation, supplement safety screening, evidence verification, product selection and
evidence synthesis) and calls tools on three MCP servers (PubMed, Supplement Advisor and OpenFDA) and one command-line
tool (iHerb CLI).

<table>
  <tr>
    <th>Scenario</th>
    <th>User</th>
    <th>What they ask for</th>
    <th>What the ontology must do</th>
    <th>Figures</th>
  </tr>
  <tr>
    <td rowspan="2">1. Same skills, different plans</td>
    <td><strong>Ken</strong></td>
    <td>A college student training as a hybrid athlete on a budget. He wants affordable supplements with good reviews
    that are backed by scientific evidence, and he prefers few tool calls and low token use, accepting a less thorough
    analysis to keep the cost down.</td>
    <td>Find the skills and tools his request needs, rank his candidate plans on tool calls and token cost, and return
    the selected plan in execution order (CQ 1).</td>
    <td><a href="#fig-2">2</a>, <a href="#fig-5a">5a</a>, <a href="#fig-6b">6b</a>, <a href="#fig-9b">9b</a>,
    <a href="#fig-9d">9d</a></td>
  </tr>
  <tr>
    <td><strong>Jessica</strong></td>
    <td>Has osteoarthritis and takes a prescribed medication (celecoxib). She wants recommendations backed by
    high-quality evidence, and she requires the agent to screen for interactions with her medication before
    recommending anything.</td>
    <td>Turn her medication into a hard constraint that brings in the safety screening skill (CQ 3), and work out
    which of her plan's steps depend on each other and which can run in parallel (CQ 2).</td>
    <td><a href="#fig-2">2</a>, <a href="#fig-3c">3c</a>, <a href="#fig-5b">5b</a>, <a href="#fig-5c">5c</a>,
    <a href="#fig-7a">7a</a></td>
  </tr>
  <tr>
    <td>2. Explaining a plan</td>
    <td><strong>Dante</strong></td>
    <td>Is comparing magnesium glycinate and magnesium citrate. He can see the plan the agent chose, but not what each
    capability does, which servers provide its tools, what each step produces, or why the steps run in that
    order.</td>
    <td>Trace every step back to the requirement or constraint it serves, and explain the execution order
    (CQ 4 and CQ 5).</td>
    <td><a href="#fig-3b">3b</a>, <a href="#fig-5a">5a</a>, <a href="#fig-5b">5b</a>, <a href="#fig-6a">6a</a></td>
  </tr>
  <tr>
    <td>3. Trading off preferences</td>
    <td><strong>Olivia</strong></td>
    <td>Wants the best heart-health supplement. She asks for strong scientific evidence and for as few external tool
    calls as possible, with equal priority. More evidence needs more tool calls, so the two preferences trade off
    against each other.</td>
    <td>Compare candidate plans on evidence coverage and tool calls, select one, and show which of her soft
    constraints each plan does worse on (CQ 6 and CQ 7).</td>
    <td><a href="#fig-6a">6a</a>, <a href="#fig-6b">6b</a></td>
  </tr>
</table>

The [demonstration](demo.html) runs the competency queries for each of these users.

### Overview

<a id="fig-1a"></a>**Figure 1a** shows how skills and tools provide capabilities that satisfy information requirements. The same request
can therefore lead to different candidate plans, each subject to the user's constraints.

![Figure 1a. Requests, requirements, constraints and capabilities](files/conceptual_models/v3.0/fig1a_overview_requests.png)

<a id="fig-1b"></a>**Figure 1b** follows a candidate plan through evaluation and execution. Each workflow step has a task. The
invocation recorded when a step runs connects the plan to the information the agent used or produced.

![Figure 1b. Plans, steps, tasks, evaluation and invocations](files/conceptual_models/v3.0/fig1b_overview_plans.png)

### Requests and Constraints

<a id="fig-2"></a>**Figure 2** traces a constraint to the request or saved preference that supplied it. Jessica's safety-screening
requirement is a hard constraint. Ken's preference for fewer tool calls helps rank plans that already qualify.

![Figure 2. Requests, requirements and constraints](files/conceptual_models/v3.0/fig2_requests_constraints.png)

### Skills, Capabilities and Tools

<a id="fig-3a"></a>**Figure 3a** shows what a skill package contains. A skill has capabilities, bundles skill resources
(instructions, reference material, templates and executable resources such as scripts), uses tools and has preconditions.

![Figure 3a. Skills and skill resources](files/conceptual_models/v3.0/fig3a_skills_resources.png)

<a id="fig-3b"></a>**Figure 3b** divides capabilities into four kinds: information access, data processing, content generation and
system interaction. Skills and tools have capabilities, tasks require them, and a capability satisfies information
requirements and hard constraints. Keeping capability separate from skill lets the reasoner compare a capability that
comes from a skill with the same one offered directly by a tool.

![Figure 3b. Capabilities](files/conceptual_models/v3.0/fig3b_capabilities.png)

<a id="fig-3c"></a>**Figure 3c** shows four defined classes that the reasoner fills in from the links of Figures 2 and 3b. A capability
is justified when it satisfies a requirement or a hard constraint, and a skill with a constraint-satisfying capability
is a constraint-satisfying skill. For Jessica (CQ 3), the reasoner infers that the safety screening and
evidence verification skills are constraint-satisfying skills.

![Figure 3c. Justified capabilities and constraint-satisfying skills](files/conceptual_models/v3.0/fig3c_justified_capabilities.png)

<a id="fig-4"></a>**Figure 4** shows the servers that expose tools. PubMed, Supplement Advisor and OpenFDA are MCP servers, and
iHerb-CLI's commands are external tools reached through a command line. A tool's interface is described by its
parameters, their types and its output type, so the harness can check a plan before running it.

![Figure 4. Tools, servers and tool interfaces](files/conceptual_models/v3.0/fig4_tools_servers.png)

### Plans and Task Dependencies

<a id="fig-5a"></a>**Figure 5a** shows how a plan orders its steps and assigns a task to each step. The step position lets the
third query for Ken's request return his selected plan in execution order.

![Figure 5a. Plan structure: plans, workflow steps and tasks](files/conceptual_models/v5.0/fig5a_plan_structure.png)

<a id="fig-5b"></a>**Figure 5b** shows the dependency pattern on the left: a task consumes and produces information artifacts, and
`dependsOn` is derived from them. On the right is Jessica's plan as the knowledge graph stores it, with only the
consumes and produces links stated.

![Figure 5b. Task dependencies: the pattern and Jessica's plan as stated](files/conceptual_models/v3.0/fig5b_task_dependencies.png)

<a id="fig-5c"></a>**Figure 5c** shows the `dependsOn` links that the reasoner infers from Figure 5b for Jessica's plan. It is
the only figure that uses color: each orange dashed arrow is a `dependsOn` link that is not stated in the knowledge
graph but inferred by the reasoner, and an arrow from task A to task B means that A consumes an artifact B produces,
so A must wait for B. The legend under the figure repeats this. Screening interactions, verifying evidence and getting
supplement products depend only on the candidate supplements and not on each other, so they can run in parallel
(CQ 2).

![Figure 5c. Task dependencies the reasoner infers for Jessica's plan, with a legend for the orange dashed arrows](files/conceptual_models/v5.0/fig5c_inferred_dependencies.png)

### Plan Evaluation and Selection

<a id="fig-6a"></a>**Figure 6a** connects each candidate plan to its evaluation, criteria, score and rank. It explains how the
reasoner can identify the selected plan and how the demonstration compares it with the alternatives.

![Figure 6a. Candidate plan evaluation and selection](files/conceptual_models/v3.0/fig6a_plan_selection.png)

<a id="fig-6b"></a>**Figure 6b** lists the metrics a plan evaluation records: tool call count, evidence coverage, tool cost, token
cost and latency, each with a value and a unit. Ken's plans are compared on tool calls and token cost (CQ 1), and
Olivia's on evidence coverage and tool calls (CQ 6 and CQ 7).

![Figure 6b. Plan metrics](files/conceptual_models/v3.0/fig6b_plan_metrics.png)

### Execution and Provenance

<a id="fig-7a"></a>**Figure 7a** shows the run-time side of a plan. An invocation corresponds to one workflow step and is associated
with the agent that ran it. A tool invocation is part of the skill invocation that made the call; the three OpenFDA calls
in Jessica's plan, for example, are part of one screen-interactions invocation.

![Figure 7a. Invocations](files/conceptual_models/v4.0/fig7a_invocations.png)

<a id="fig-7b"></a>**Figure 7b** records where information artifacts come from. An invocation uses artifacts and generates new ones,
the answer is derived from the artifacts it summarizes, and an execution trace records the invocations.

![Figure 7b. Provenance of information artifacts](files/conceptual_models/v3.0/fig7b_artifact_provenance.png)

### Information Artifacts

<a id="fig-8a"></a>**Figure 8a** shows the kinds of artifacts passed between steps: search queries, article abstracts, candidate
supplements, product lists, evidence and safety assessments, and the final answer.

![Figure 8a. Kinds of information artifacts](files/conceptual_models/v3.0/fig8a_artifact_kinds.png)

<a id="fig-8b"></a>**Figure 8b** shows the roles an artifact plays in a plan: input, output, required input, optional input and
intermediate artifact. They are defined classes, so the reasoner assigns each role from the consumes, produces and fills
links. CQ 9 uses the required inputs to check whether a skill is ready to run.

![Figure 8b. Roles of information artifacts](files/conceptual_models/v3.0/fig8b_artifact_roles.png)

### Inferred Shortcuts

The shortcut properties in Figures 9a to 9e are defined by property chains over stated links, so the reasoner infers
them and they cannot disagree with the data. They let the competency-question queries skip long paths.

<a id="fig-9a"></a>**Figure 9a** links a request directly to the preference settings of the person who made it and to its hard and
soft constraints.

![Figure 9a. Shortcuts from a request to its preference settings and constraints](files/conceptual_models/v4.0/fig9a_request_shortcuts.png)

<a id="fig-9b"></a>**Figure 9b** links a skill or tool directly to the information requirements and hard constraints that its
capabilities satisfy. CQ 1 step 1 uses all four shortcuts for Ken's request.

![Figure 9b. Shortcuts from skills and tools to requirements and hard constraints](files/conceptual_models/v4.0/fig9b_skill_tool_shortcuts.png)

<a id="fig-9c"></a>**Figure 9c** links a workflow step to the capability its task requires and to the requirements and hard
constraints that capability satisfies.

![Figure 9c. Shortcuts from workflow steps](files/conceptual_models/v4.0/fig9c_step_shortcuts.png)

<a id="fig-9d"></a>**Figure 9d** says a plan satisfies a requirement or hard constraint when one of its steps does. CQ 1 step 2 uses
it to keep the candidate plans that cover Ken's whole request.

![Figure 9d. Shortcuts from plans to requirements and hard constraints](files/conceptual_models/v4.0/fig9d_plan_shortcuts.png)

<a id="fig-9e"></a>**Figure 9e** links a plan to every artifact one of its tasks consumes or produces, so CQ 1 step 2 can keep only
the plans that produce every artifact they consume.

![Figure 9e. Shortcuts from plans to the artifacts their tasks consume and produce](files/conceptual_models/v4.0/fig9e_plan_artifacts.png)

### Previous Versions

- [Version 5.0 as released for Assignment 12](files/conceptual_models/OE_12_TeamAgenticCapabilities_ConceptualModel.pdf)
- Version 4.1 (Assignment 11) includes the [clean PDF](files/conceptual_models/OE_11_TeamAgenticCapabilities_ConceptMap_Clean.pdf)
  and [redlined PDF](files/conceptual_models/OE_11_TeamAgenticCapabilities_RedlinedConceptMap.pdf).
- Version 4.0 (Assignment 10): [clean](files/conceptual_models/OE_10_TeamAgenticCapabilities_ConceptMap_Clean.pdf) and
  [new parts in blue](files/conceptual_models/OE_10_TeamAgenticCapabilities_ConceptMap.pdf), figures and PlantUML
  sources in [files/conceptual_models/v4.0](files/conceptual_models/v4.0/src/)
- [Version 3.0 (Assignment 8, unchanged in Assignment 9)](files/conceptual_models/OE_8_TeamAgenticCapabilities_ConceptualModel.pdf),
  figures and PlantUML sources in [files/conceptual_models/v3.0](files/conceptual_models/v3.0/src/)
- [Version 2.0 (Assignment 6)](files/conceptual_models/OE_6_TeamAgenticCapabilities_ConceptualModel.pdf)
  ([redlined](files/conceptual_models/OE_6_TeamAgenticCapabilities_RedlinedConceptualModel.pdf)), figures and PlantUML
  sources in [files/conceptual_models/v2.0](files/conceptual_models/v2.0/src/)
- [Version 1.1 (Assignment 5)](files/conceptual_models/OE_5_TeamAgenticCapabilities_ConceptualModel.pdf)
- Protégé OntoGraf views of the Figure 4 and Figure 7 classes:
  [Figure 4](files/conceptual_models/Figure4-Tools-Servers.png),
  [Figure 7](files/conceptual_models/Figure7-Execution-Provenance.png),
  [combined](files/conceptual_models/Figures4-and-7-Combined.png)

## Ontology

**Assignment 13, version 4.3 (December 5, 2026).** The main OWL ontology defines 64 classes, 49 object
properties and 9 datatype properties belonging to the team. The accompanying ontology contains 171 individuals.
This release changes only annotations: the title, now Agentic Capabilities Ontology, and version information in both
headers, the name of the use case in the individuals' source citations, and the notes on `confirmsPrecondition` and
`RequiredInput` that describe competency question 9. The query for that question now returns the skills that must
run to satisfy the missing prerequisites of the evidence verification skill.

| Assignment | Version | Main ontology | Individuals | SPARQL queries |
|---|---|---|---|---|
| 13 (current) | `v4.3` | [RDF/XML](TeamAgenticCapabilities.rdf) | [RDF/XML](TeamAgenticCapabilities_Individuals.rdf) | [Query file](OE_13_TeamAgenticCapabilities_Queries.txt) |

**Version IRIs.** The current main ontology identifies itself as
`https://tw.rpi.edu/ontology-engineering/oe2026/agentic-orchestration/v4.3` and the individuals as
`https://tw.rpi.edu/ontology-engineering/oe2026/agentic-orchestration/agentic-orchestration-individuals/v4.3`.
Both headers identify the corresponding `v4.2`, `v4.1` and `v4.0` IRIs as prior versions. The tables link to the files
for each version. The [maintenance and evolution policy](gettinginvolved.html#maintenance-policy) describes how the team
versions and tests a release.

**Opening the ontology in Protégé.** Keep the two Assignment 13 RDF files and the [XML catalog](catalog-v001.xml)
together with the project's `imports/` folder. Open `TeamAgenticCapabilities_Individuals.rdf`. The catalog
resolves its import of the main ontology's `v4.3` IRI and supplies local copies of AgentO and P-Plan.

**Validation.** The team ran Pellet and HermiT against the Assignment 13 ontologies (version 4.3). Both reasoners found
them consistent, all 11 queries, including the revised CQ 9 query, returned their expected answers, the course hygiene
check passed, and our 15 regression tests pass ([test log](files/ontology/OE_13_TeamAgenticCapabilities_TestLog.txt)). The
[demonstration](demo.html) gives the queries and results for all nine competency questions in the [use case](usecase.html).

### Prior Versions

| Assignment | Version | Main ontology | Individuals | SPARQL queries |
|---|---|---|---|---|
| 12 | `v4.2` | [Archived ontology](archived/OE_12_TeamAgenticCapabilities.txt) | [Archived individuals](archived/OE_12_TeamAgenticCapabilities_Individuals.txt) | [Query file](archived/OE_12_TeamAgenticCapabilities_Queries.txt) |
| 11 | `v4.1` | [Archived ontology](archived/OE_11_TeamAgenticCapabilities.txt) | [Archived individuals](archived/OE_11_TeamAgenticCapabilities_Individuals.txt) | [Query file](archived/OE_11_TeamAgenticCapabilities_Queries.txt) |
| 10 | `v4.0` | [Archived ontology](archived/OE_10_TeamAgenticCapabilities.txt) | [Archived individuals](archived/OE_10_TeamAgenticCapabilities_Individuals.txt) | [Query file](archived/OE_10_TeamAgenticCapabilities_Queries.txt) |

The test logs of earlier releases are available for
[Assignment 12](files/ontology/OE_12_TeamAgenticCapabilities_TestLog.txt),
[Assignment 11](files/ontology/OE_11_TeamAgenticCapabilities_TestLog.txt) and
[Assignment 10](files/ontology/OE_10_TeamAgenticCapabilities_TestLog.txt).

- Assignment 9 includes the [main ontology](archived/OE_9_TeamAgenticCapabilities.txt),
  [individuals](archived/OE_9_TeamAgenticCapabilities_Individuals.txt),
  [queries](archived/OE_9_TeamAgenticCapabilities_SPARQLQueries.txt) and
  [test log](files/ontology/OE_9_TeamAgenticCapabilities_TestLog.txt).
- Assignment 8 includes the [main ontology](archived/OE_8_TeamAgenticCapabilities.txt) and
  [individuals](archived/OE_8_TeamAgenticCapabilities_Individuals.txt).
- Assignment 6 includes the [main ontology](archived/agentic-orchestration.txt),
  [example individuals](archived/cq_examples.txt) and [reasoner answers](archived/cq_results.txt).

The archive stores earlier ontology files with a `.txt` extension so the hygiene check runs on the current RDF files.

### Main Classes and Definitions

| Class | Superclass | Definition |
|---|---|---|
| Request | — | user input that expresses a task, action, or information need for an agent to address |
| InformationRequirement | — | formalized description of information that a user needs to obtain |
| UserConstraint | agento:Constraint | constraint derived from a user's request, profile, or execution preferences that governs the selection or execution of an orchestration plan |
| Capability | equivalent to agento:Capability | ability of an agent to perform a type of action or task |
| Skill | — | specification of a focused agent behavior that can be applied to perform a class of tasks |
| Tool | agento:Tool, process:Process | callable computational resource that performs a defined operation when invoked |
| Server | — | software component that exposes computational resources and operations to clients through a communication protocol |
| OrchestrationPlan | pplan:Plan | plan that prescribes which capabilities to invoke, and in what order, to satisfy the information requirements of one request |
| OrchestrationWorkflowStep | agento:WorkflowStep | workflow step of an orchestration plan that is associated with the task carried out at that point in the plan |
| InformationArtifact | prov:Entity | information content entity represented as an identifiable item that can be consumed, produced, or retained during an agent workflow |
| PlanEvaluation | — | evaluation record that associates an orchestration plan with the criteria used and the plan metrics obtained |
| DecisionCriterion | — | criterion used to compare and select candidate orchestration plans based on measurable attributes and preferences |
| PlanMetric | cmns-qtu:Measure | measure used in an evaluation to characterize an orchestration plan on a specified dimension |
| Invocation | pplan:Activity | execution activity in which a particular tool or skill is called or applied |
| EvidenceAssessment | Assessment | assessment that summarizes and weighs the research findings about one candidate supplement |

The full list of classes, properties and individuals, with sources, is the [terminology list](termlist.html).

## Ontologies Reused

- [AgentO v0.2](imports/agento-v0.2.owl) supplies the vocabulary for agents, tasks, tools, capabilities and workflow steps.
- [P-Plan 1.3](imports/p-plan-1.3.ttl) describes plans, steps and the activities that carry them out.
- [OWL-S 1.2](https://www.w3.org/submissions/OWL-S/) describes tool parameters and preconditions.
- [PROV-O](https://www.w3.org/TR/prov-o/) records the provenance of invocations and information artifacts.
- The [OMG Commons Ontology Library](https://www.omg.org/spec/Commons/) supplies the imported annotation vocabulary.
  The ontology also reuses the Commons `Measure` class for plan metrics and [BEAM](https://w3id.org/beam/core)'s
  `Resource` class for skill resources.

## Ontology Prefixes

| Prefix | Namespace |
|---|---|
| oe-agtorch | `https://tw.rpi.edu/ontology-engineering/oe2026/agentic-orchestration/` |
| oe-agtorch-ind | `https://tw.rpi.edu/ontology-engineering/oe2026/agentic-orchestration/agentic-orchestration-individuals/` |
| agento | `http://www.w3id.org/agentic-ai/onto#` |
| pplan | `http://purl.org/net/p-plan#` |
| process | `http://www.daml.org/services/owl-s/1.2/Process.owl#` |
| prov | `http://www.w3.org/ns/prov#` |
| cmns-av | `https://www.omg.org/spec/Commons/AnnotationVocabulary/` |
| cmns-qtu | `https://www.omg.org/spec/Commons/QuantitiesAndUnits/` |
| beam | `http://w3id.org/beam/core#` |
| dct | `http://purl.org/dc/terms/` |
| skos | `http://www.w3.org/2004/02/skos/core#` |
| owl | `http://www.w3.org/2002/07/owl#` |
| rdfs | `http://www.w3.org/2000/01/rdf-schema#` |
| xsd | `http://www.w3.org/2001/XMLSchema#` |
