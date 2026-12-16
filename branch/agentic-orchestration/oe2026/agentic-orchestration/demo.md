---
layout: default
title: demonstration & queries
---

<style>
  /* Page-only table sizing: the Dinky content column is 650px, too narrow for the
     7-10 column result tables at the theme's 18px headers and 10px cell padding. */
  section table { font-size: 12px; line-height: 1.4; }
  section th { font-size: 12px; padding: 5px 6px; vertical-align: bottom; }
  section td { padding: 5px 6px; vertical-align: top; }
  /* Widest table (CQ 1 step 3, eight columns) needs one step smaller. */
  section table.dense, section table.dense th { font-size: 11px; }
  section table.dense th, section table.dense td { padding: 4px 5px; }
</style>

## Demonstration & Queries

The [Assignment 13 SPARQL file](OE_13_TeamAgenticCapabilities_Queries.txt) contains the 11 queries for the nine
competency questions in Section VII of the [use case](usecase.html). CQ 1 has three steps. Its last query lists the
steps of Ken's selected plan in execution order, with the task, skill, tool and constraint or requirement for each.

In Protégé, open the [Assignment 13 individuals](TeamAgenticCapabilities_Individuals.rdf). They import
the [main ontology, version 4.3](TeamAgenticCapabilities.rdf). Keep both files with the
[XML catalog](catalog-v001.xml) and the project's `imports/` folder as described in the
[opening instructions](ontology.html#ontology). Copy each query starting at its first `PREFIX` line.

For queries marked **OWL 2 DL**, start Pellet or HermiT and use Snap SPARQL. Queries marked **none** also run in
Protégé's SPARQL Query tab. For Assignment 13 the team obtained the expected answers to all 11 queries, including the
revised CQ 9 query, with both reasoners ([test log](files/ontology/OE_13_TeamAgenticCapabilities_TestLog.txt)). Step results are ordered by `hasStepPosition`, plan
comparisons by rank. The other queries return sets whose row order can vary.

### Competency questions

The questions are in CQ order. CQ 1, CQ 3 and CQ 5, marked **core**, are the three competency questions that scope the ontology.

Each question shows a different way the ontology's semantics help answer it. The table sums them up, and a
**Value of semantics** note under each heading explains how.

| CQ | Semantic feature it shows | What it adds over a plain database or keyword search |
|---|---|---|
| 1, step 1 | Property chains as inferred shortcuts | The query asks which skill satisfies a requirement; the reasoner works out the multi-hop path |
| 1, step 2 | Defined classes, cardinality, owl:differentFrom | The reasoner selects one plan and concludes that the other is rejected |
| 1, step 3 | Classification drives retrieval; traceability | The selected plan is found by its inferred class, and each step is tied to the need it meets |
| 2 | Dependencies inferred from data flow; PROV | Parallel steps follow from what each task consumes and produces, with no hand-drawn dependency graph |
| 3 | Typed requirements and constraints; PROV | Her diagnosis and medication become hard constraints that bring in the safety screening skill |
| 4 | Explanation of execution order | Each position is justified by an inferred dependency or by a soft constraint and its decision criterion |
| 5 | Justification of each capability | Every capability in the plan is traced to the requirement or constraint that called for it |
| 6 | Classification of selected and rejected plans | The choice of plan B, and the trade-off behind it, are read from the knowledge graph |
| 7 | Hard and soft constraints as distinct types | The answer is "no constraint was violated; plan A scored lower", not a false violation |
| 8 | New knowledge from inference | The skill dependency graph is asserted nowhere; it is derived from task data flow |
| 9 | Defined class RequiredInput; execution-trace provenance | Missing prerequisites are computed for the agent's current phase of the run |

#### CQ 1 (core), step 1: which skills, tools and MCP servers does Ken's request need?

> **Value of semantics: property chains as inferred shortcuts.** Ken's hard constraint is linked to his request only
> through his preference settings (request -> person -> preference setting -> hard constraint), and a skill satisfies a
> requirement only through its capability. The ontology defines these paths once, as property chains, so the query asks
> the question directly ("which skill satisfies this requirement?") and the reasoner fills in the path. Every other query
> can reuse these shortcuts, and they always agree with the asserted data.

**Reasoning: OWL 2 DL.** Run in Snap SPARQL with HermiT or Pellet started. oe-agtorch:hasHardConstraint (request -> person -> preference setting -> hard constraint, or request -> hard constraint) replaces the UNION over prov:wasAttributedTo / prov:wasDerivedFrom, and skillSatisfiesRequirement, skillSatisfiesHardConstraint, toolSatisfiesRequirement and toolSatisfiesHardConstraint replace the path through the capability.

```sparql
PREFIX rdfs:           <http://www.w3.org/2000/01/rdf-schema#>
PREFIX skos:           <http://www.w3.org/2004/02/skos/core#>
PREFIX prov:           <http://www.w3.org/ns/prov#>
PREFIX agento:         <http://www.w3id.org/agentic-ai/onto#>
PREFIX oe-agtorch:     <https://tw.rpi.edu/ontology-engineering/oe2026/agentic-orchestration/>
PREFIX oe-agtorch-ind: <https://tw.rpi.edu/ontology-engineering/oe2026/agentic-orchestration/agentic-orchestration-individuals/>

SELECT ?requirementLabel ?hardConstraintLabel ?skillLabel ?tool ?toolServer
WHERE {
  {
    oe-agtorch-ind:kenRequest oe-agtorch:expresses ?requirement .
    ?requirement a oe-agtorch:InformationRequirement .
    ?requirement rdfs:label ?requirementLabel .
    ?skill oe-agtorch:skillSatisfiesRequirement ?requirement .
    OPTIONAL {
      ?skill oe-agtorch:usesTool ?toolInd .
      ?toolInd oe-agtorch:toolSatisfiesRequirement ?requirement .
      ?toolInd rdfs:label ?tool .
      OPTIONAL { ?server oe-agtorch:exposes ?toolInd . ?server rdfs:label ?toolServer . }
    }
  }
  UNION
  {
    oe-agtorch-ind:kenRequest oe-agtorch:hasHardConstraint ?constraint .
    ?constraint rdfs:label ?hardConstraintLabel .
    ?skill oe-agtorch:skillSatisfiesHardConstraint ?constraint .
    OPTIONAL {
      ?skill oe-agtorch:usesTool ?toolInd .
      ?toolInd oe-agtorch:toolSatisfiesHardConstraint ?constraint .
      ?toolInd rdfs:label ?tool .
      OPTIONAL { ?server oe-agtorch:exposes ?toolInd . ?server rdfs:label ?toolServer . }
    }
  }
  ?skill rdfs:label ?skillLabel .
}
```

**Answer** (6 rows, in any order; a requirement row has no hard constraint, and a hard-constraint row no requirement, because the two UNION branches bind one or the other):

| requirement<wbr>Label | hard<wbr>Constraint<wbr>Label | skill<wbr>Label | tool | tool<wbr>Server |
|---|---|---|---|---|
| affordable products with good reviews (Ken) |  | product selection skill | iHerb product search tool |  |
| supporting scientific evidence (Ken) |  | evidence verification skill | PubMed article search tool | PubMed MCP server |
| supporting scientific evidence (Ken) |  | evidence verification skill | PubMed abstract download tool | PubMed MCP server |
|  | evidence verification (Ken) | evidence verification skill | PubMed article search tool | PubMed MCP server |
|  | evidence verification (Ken) | evidence verification skill | PubMed abstract download tool | PubMed MCP server |
| supplement recommendations for building muscle mass (Ken) |  | personalized supplement recommendation skill | Supplement Advisor recommendation tool | Supplement Advisor MCP server |

No MCP server exposes the iHerb product search tool (iHerb-CLI), so its server column is empty.

#### CQ 1 (core), step 2: filtering and ranking the candidate plans

> **Value of semantics: the reasoner makes the decision.** No plan is labeled selected or rejected in the data.
> SelectedOrchestrationPlan is a defined class (a candidate whose evaluation has rank 1). Because a request has at most
> one selected plan, every candidate is selected or rejected, and kenPlan2 is owl:differentFrom kenPlan1, the reasoner
> also concludes that kenPlan2 is rejected. The filter uses inferred facts too: a plan satisfies a requirement when one of
> its steps does. The query is also honest about OWL's open-world assumption: "satisfies every requirement" needs nested
> MINUS, because OWL never infers that something is missing.

**Reasoning: OWL 2 DL.** Run in Snap SPARQL with HermiT or Pellet started. Candidate filtering (dependency and constraint-based reasoning): the plan is kept only if it satisfies every information requirement and hard constraint of the request (planSatisfiesRequirement, planSatisfiesHardConstraint and hasHardConstraint are inferred from property chains), violates no hard constraint, and produces every information artifact it consumes (planConsumes, planProduces). The "every" checks are nested MINUS because OWL's open-world assumption cannot infer that something is missing. Multi-criteria evaluation: the tool call count and token cost measured for Ken's two soft constraints, and the score and rank of each plan evaluation. Selection: ?status is the inferred class. SelectedOrchestrationPlan is defined as a candidate whose evaluation has rank 1; a request has at most one selected plan and every candidate is selected or rejected, so because kenPlan2 is declared owl:differentFrom kenPlan1, the reasoner also concludes that kenPlan2 is a RejectedOrchestrationPlan.

```sparql
PREFIX rdfs:           <http://www.w3.org/2000/01/rdf-schema#>
PREFIX agento:         <http://www.w3id.org/agentic-ai/onto#>
PREFIX oe-agtorch:     <https://tw.rpi.edu/ontology-engineering/oe2026/agentic-orchestration/>
PREFIX oe-agtorch-ind: <https://tw.rpi.edu/ontology-engineering/oe2026/agentic-orchestration/agentic-orchestration-individuals/>

SELECT ?plan ?status ?toolCalls ?tokenCost ?score ?rank
WHERE {
  ?plan a oe-agtorch:CandidateOrchestrationPlan .
  ?plan oe-agtorch:addresses oe-agtorch-ind:kenRequest .
  MINUS {
    oe-agtorch-ind:kenRequest oe-agtorch:expresses ?r1 .
    ?r1 a oe-agtorch:InformationRequirement .
    MINUS { ?plan oe-agtorch:planSatisfiesRequirement ?r1 . }
  }
  MINUS {
    oe-agtorch-ind:kenRequest oe-agtorch:hasHardConstraint ?h2 .
    MINUS { ?plan oe-agtorch:planSatisfiesHardConstraint ?h2 . }
  }
  MINUS { ?plan oe-agtorch:violatesConstraint ?h3 . }
  MINUS {
    ?plan oe-agtorch:planConsumes ?artifact .
    MINUS { ?plan oe-agtorch:planProduces ?artifact . }
  }
  ?plan a ?status .
  FILTER (?status = oe-agtorch:SelectedOrchestrationPlan || ?status = oe-agtorch:RejectedOrchestrationPlan)
  ?eval oe-agtorch:evaluates ?plan .
  ?eval oe-agtorch:hasScore ?score .
  ?eval oe-agtorch:hasRank ?rank .
  ?eval oe-agtorch:hasMeasurement ?calls .
  ?calls a oe-agtorch:ToolCallCount .
  ?calls oe-agtorch:hasValue ?toolCalls .
  ?eval oe-agtorch:hasMeasurement ?cost .
  ?cost a oe-agtorch:TokenCost .
  ?cost oe-agtorch:hasValue ?tokenCost .
}
ORDER BY ?rank
```

**Answer:** both plans are candidates; plan 1 makes 4 external tool calls for 0.02 US dollars, ranks first and is selected (2 rows):

| plan | status | tool<wbr>Calls | token<wbr>Cost | score | rank |
|---|---|---|---|---|---|
| kenPlan1 | SelectedOrchestrationPlan | 4 | 0.02 | 2.00 | 1 |
| kenPlan2 | RejectedOrchestrationPlan | 9 | 0.05 | 0.00 | 2 |

#### CQ 1 (core), step 3: listing the steps of the selected plan

> **Value of semantics: classification drives retrieval, and every step can be traced.** The query starts from
> `?plan a oe-agtorch:SelectedOrchestrationPlan`, a class no individual is asserted to belong to, so the answer exists
> only because of the reasoning in step 2. Each step is then tied to the skill, tool and MCP server that run it and to the
> requirement or hard constraint of Ken's request it satisfies. The agent can say both what it will do and why.

**Reasoning: OWL 2 DL.** Run in Snap SPARQL with Pellet or HermiT started. Selection: no plan is asserted to be selected. SelectedOrchestrationPlan is a defined class: a candidate orchestration plan whose plan evaluation has rank 1. The reasoner classifies Ken plan 1 into it (step 2 shows why), so without a reasoner this query returns no rows. Step order: each step's position (hasStepPosition) gives its place in the plan's execution order, and the rows are sorted by it instead of by the step label. Semantic lookup: for each step, the skill that performs its task, and the tools of that skill that provide the capability the task requires, with the MCP servers that expose them. Requirements and constraints met: requirementLabel and hardConstraintLabel name the information requirement and hard constraint of the request that the step satisfies, through stepSatisfiesRequirement and stepSatisfiesHardConstraint (property chains through the capability the step's task requires) and hasHardConstraint (request -> person -> preference setting -> hard constraint). Steps that only prepare or rank data satisfy neither, so both columns are empty for them. Other empty columns: the agent does steps 1, 3, 5, 8 and 10 itself, so no skill performs their tasks and the skill, tool and server columns are empty; the task of step 9 (select supplement product) requires no capability, so its skill uses no tool there; and no MCP server exposes the iHerb product search tool of step 4.

```sparql
PREFIX rdfs:           <http://www.w3.org/2000/01/rdf-schema#>
PREFIX skos:           <http://www.w3.org/2004/02/skos/core#>
PREFIX prov:           <http://www.w3.org/ns/prov#>
PREFIX agento:         <http://www.w3id.org/agentic-ai/onto#>
PREFIX oe-agtorch:     <https://tw.rpi.edu/ontology-engineering/oe2026/agentic-orchestration/>
PREFIX oe-agtorch-ind: <https://tw.rpi.edu/ontology-engineering/oe2026/agentic-orchestration/agentic-orchestration-individuals/>

SELECT ?position ?stepLabel ?taskLabel ?skillLabel ?tool ?toolServer ?requirementLabel ?hardConstraintLabel
WHERE {
  ?plan a oe-agtorch:SelectedOrchestrationPlan .
  ?plan oe-agtorch:addresses oe-agtorch-ind:kenRequest .
  ?plan oe-agtorch:addresses ?request .
  ?plan oe-agtorch:hasStep ?step .
  ?step oe-agtorch:hasStepPosition ?position .
  ?step rdfs:label ?stepLabel .
  ?step agento:hasAssociatedTask ?task .
  ?task rdfs:label ?taskLabel .
  OPTIONAL {
    ?task oe-agtorch:performedBySkill ?skill .
    ?skill rdfs:label ?skillLabel .
    OPTIONAL {
      ?task agento:requiresCapability ?capability .
      ?skill oe-agtorch:usesTool ?toolInd .
      ?toolInd oe-agtorch:hasCapability ?capability .
      ?toolInd rdfs:label ?tool .
      OPTIONAL {
        ?server oe-agtorch:exposes ?toolInd .
        ?server rdfs:label ?toolServer .
      }
    }
  }
  OPTIONAL {
    ?request oe-agtorch:expresses ?requirement .
    ?step oe-agtorch:stepSatisfiesRequirement ?requirement .
    ?requirement rdfs:label ?requirementLabel .
  }
  OPTIONAL {
    ?request oe-agtorch:hasHardConstraint ?hardConstraint .
    ?step oe-agtorch:stepSatisfiesHardConstraint ?hardConstraint .
    ?hardConstraint rdfs:label ?hardConstraintLabel .
  }
}
ORDER BY ?position
```

**Answer:** Ken plan 1 and its ten steps in order, with the tool calls of steps 2, 4, 6 and 7 and the requirement or constraint each of those steps meets (10 rows, one per step):

| position | step<wbr>Label | task<wbr>Label | skill<wbr>Label | tool | tool<wbr>Server | requirement<wbr>Label | hard<wbr>Constraint<wbr>Label |
|---|---|---|---|---|---|---|---|
| 1 | Ken plan 1, step 1 | get user profile (Ken) |  |  |  |  |  |
| 2 | Ken plan 1, step 2 | get candidate supplements (Ken) | personalized supplement recommendation skill | Supplement Advisor recommendation tool | Supplement Advisor MCP server | supplement recommendations for building muscle mass (Ken) |  |
| 3 | Ken plan 1, step 3 | remove redundant supplements (Ken) |  |  |  |  |  |
| 4 | Ken plan 1, step 4 | get supplement products sorted by price (Ken) | product selection skill | iHerb product search tool |  | affordable products with good reviews (Ken) |  |
| 5 | Ken plan 1, step 5 | rank supplement products by cost (Ken) |  |  |  |  |  |
| 6 | Ken plan 1, step 6 | search evidence articles (Ken) | evidence verification skill | PubMed article search tool | PubMed MCP server | supporting scientific evidence (Ken) | evidence verification (Ken) |
| 7 | Ken plan 1, step 7 | download abstracts and verify evidence (Ken) | evidence verification skill | PubMed abstract download tool | PubMed MCP server | supporting scientific evidence (Ken) | evidence verification (Ken) |
| 8 | Ken plan 1, step 8 | rank supplement products by evidence (Ken) |  |  |  |  |  |
| 9 | Ken plan 1, step 9 | select supplement product (Ken) | product selection skill |  |  |  |  |
| 10 | Ken plan 1, step 10 | produce recommendation (Ken) |  |  |  |  |  |
{: .dense}

#### CQ 2. Which workflow steps of a given orchestration should be executed in parallel while satisfying both workflow dependencies and the user's execution preferences? (Jessica's plan, usage scenario 1)

> **Value of semantics: dependencies inferred from data flow.** No one writes down which task depends on which. The
> property chain dependsOn <- consumes o inverse(produces) derives the dependency from what each task consumes and
> produces, so adding or changing a task updates the dependencies automatically. Through provenance
> (prov:wasDerivedFrom), each parallel step is also traced back to the preference setting of Jessica's that requires it.

**Reasoning: OWL 2 DL.** Run in Snap SPARQL with Pellet or HermiT started. Without a reasoner the query returns no rows: no plan is asserted to be selected, and no dependsOn, hasHardConstraint or stepSatisfiesHardConstraint triple is asserted. The reasoner infers:

- that Jessica's plan is the SelectedOrchestrationPlan of her request (its plan evaluation has rank 1);
- the dependencies between the plan's tasks, from the property chain dependsOn <- consumes o inverse(produces): a task depends on every task whose output it consumes;
- her hard constraints, from the preference settings attributed to her (hasHardConstraint <- hasPreferenceSetting o inverse(prov:wasDerivedFrom) o isHardConstraint), and the step that satisfies each one (stepSatisfiesHardConstraint <- stepRequiresCapability o satisfiesConstraint o isHardConstraint).

Two steps can run in parallel when their tasks consume the same information artifact and neither task depends on the other; the two MINUS clauses at the end drop the pairs with a dependency. (They come last because Snap SPARQL evaluates the patterns after a MINUS as a separate group.) For each step that can run in parallel, the query also gives the hard constraint it satisfies with the preference setting behind it, and the later step that consumes its output and so has to wait for it. The two steps that Jessica's settings require, interaction screening and evidence verification, are among the parallel steps, and selecting a product waits for both.

```sparql
PREFIX rdfs:           <http://www.w3.org/2000/01/rdf-schema#>
PREFIX skos:           <http://www.w3.org/2004/02/skos/core#>
PREFIX prov:           <http://www.w3.org/ns/prov#>
PREFIX agento:         <http://www.w3id.org/agentic-ai/onto#>
PREFIX oe-agtorch:     <https://tw.rpi.edu/ontology-engineering/oe2026/agentic-orchestration/>
PREFIX oe-agtorch-ind: <https://tw.rpi.edu/ontology-engineering/oe2026/agentic-orchestration/agentic-orchestration-individuals/>

SELECT DISTINCT ?position ?stepLabel ?taskLabel ?sharedInputLabel ?hardConstraintLabel ?settingLabel ?waitingStepLabel
WHERE {
  ?plan a oe-agtorch:SelectedOrchestrationPlan .
  ?plan oe-agtorch:addresses oe-agtorch-ind:jessicaRequest .
  ?plan oe-agtorch:hasStep ?step .
  ?step agento:hasAssociatedTask ?task .
  ?plan oe-agtorch:hasStep ?otherStep .
  ?otherStep agento:hasAssociatedTask ?otherTask .
  # the two tasks consume the same artifact (the MINUS clauses at the end drop the pairs with a dependency)
  ?task oe-agtorch:consumes ?sharedInput .
  ?otherTask oe-agtorch:consumes ?sharedInput .
  FILTER (?task != ?otherTask)
  ?step oe-agtorch:hasStepPosition ?position .
  ?step rdfs:label ?stepLabel .
  ?task rdfs:label ?taskLabel .
  ?sharedInput rdfs:label ?sharedInputLabel .
  # the hard constraint of Jessica's request that the step satisfies, and the preference setting it comes from
  OPTIONAL {
    oe-agtorch-ind:jessicaRequest oe-agtorch:hasHardConstraint ?hardConstraint .
    ?step oe-agtorch:stepSatisfiesHardConstraint ?hardConstraint .
    ?hardConstraint prov:wasDerivedFrom ?setting .
    ?hardConstraint rdfs:label ?hardConstraintLabel .
    ?setting rdfs:label ?settingLabel .
  }
  # the step whose task consumes this step's output, so it has to wait
  OPTIONAL {
    ?plan oe-agtorch:hasStep ?waitingStep .
    ?waitingStep agento:hasAssociatedTask ?waitingTask .
    ?waitingTask oe-agtorch:dependsOn ?task .
    ?waitingStep rdfs:label ?waitingStepLabel .
  }
  # neither task depends on the other
  MINUS { ?task oe-agtorch:dependsOn ?otherTask . }
  MINUS { ?otherTask oe-agtorch:dependsOn ?task . }
}
ORDER BY ?position
```

**Answer:** steps 2, 3 and 4 run in parallel on the candidate supplements, so they share position 2; step 5 waits for all three (3 rows, in any order):

| position | step<wbr>Label | task<wbr>Label | shared<wbr>Input<wbr>Label | hard<wbr>Constraint<wbr>Label | setting<wbr>Label | waiting<wbr>Step<wbr>Label |
|---|---|---|---|---|---|---|
| 2 | Jessica's orchestration plan, step 2 | screen interactions (Jessica) | candidate supplements (Jessica) | safety screening against celecoxib (Jessica) | Jessica's safety screening setting | Jessica's orchestration plan, step 5 |
| 2 | Jessica's orchestration plan, step 3 | verify evidence (Jessica) | candidate supplements (Jessica) | evidence verification (Jessica) | Jessica's evidence setting | Jessica's orchestration plan, step 5 |
| 2 | Jessica's orchestration plan, step 4 | get supplement products (Jessica) | candidate supplements (Jessica) |  |  | Jessica's orchestration plan, step 5 |

Step 4 satisfies none of Jessica's hard constraints, so its constraint and setting columns are empty.

#### CQ 3 (core). What skills are required to satisfy Jessica's request for supplement recommendations, given she explicitly mentions her diagnosis and prescribed medication?

> **Value of semantics: a shared, typed vocabulary with provenance.** This query needs no reasoner. The value is in the
> model itself: the ontology tells apart what Jessica asks for (InformationRequirement) and what must hold regardless
> (HardConstraint), and PROV links her request to the person and preference settings the constraints come from. Her
> celecoxib prescription therefore becomes a safety-screening hard constraint that brings in the supplement safety
> screening skill, even though her request never names that skill. A keyword match on the request text has no way to
> connect her medication to it.

**Reasoning: none.** Run in the SPARQL Query tab; Snap SPARQL gives the same rows. A skill is kept when one of its capabilities satisfies an information requirement that Jessica's request expresses, or a hard constraint derived from a preference setting of the person the request is attributed to.

```sparql
PREFIX rdfs:           <http://www.w3.org/2000/01/rdf-schema#>
PREFIX skos:           <http://www.w3.org/2004/02/skos/core#>
PREFIX prov:           <http://www.w3.org/ns/prov#>
PREFIX agento:         <http://www.w3id.org/agentic-ai/onto#>
PREFIX oe-agtorch:     <https://tw.rpi.edu/ontology-engineering/oe2026/agentic-orchestration/>
PREFIX oe-agtorch-ind: <https://tw.rpi.edu/ontology-engineering/oe2026/agentic-orchestration/agentic-orchestration-individuals/>

SELECT ?skillLabel ?capabilityLabel ?requirementLabel ?hardConstraintLabel
WHERE {
  ?skill a oe-agtorch:Skill .
  ?skill rdfs:label ?skillLabel .
  ?skill oe-agtorch:hasCapability ?capability .
  ?capability rdfs:label ?capabilityLabel .
  OPTIONAL {
    oe-agtorch-ind:jessicaRequest oe-agtorch:expresses ?requirement .
    ?capability oe-agtorch:satisfiesRequirement ?requirement .
    ?requirement rdfs:label ?requirementLabel .
  }
  OPTIONAL {
    oe-agtorch-ind:jessicaRequest prov:wasAttributedTo ?person .
    ?settings a oe-agtorch:PreferenceSetting .
    ?settings prov:wasAttributedTo ?person .
    ?constraint a oe-agtorch:HardConstraint .
    ?constraint prov:wasDerivedFrom ?settings .
    ?constraint rdfs:label ?hardConstraintLabel .
    ?capability oe-agtorch:satisfiesConstraint ?constraint .
  }
  FILTER (BOUND(?requirementLabel) || BOUND(?hardConstraintLabel))
}
```

**Answer:** the four skills of the use case answer (4 rows, in any order). Each skill is kept for either an information requirement or a hard constraint, so the other of those two columns is empty in its row:

| skill<wbr>Label | capability<wbr>Label | requirement<wbr>Label | hard<wbr>Constraint<wbr>Label |
|---|---|---|---|
| personalized supplement recommendation skill | supplement recommendation capability | supplement recommendations (Jessica) |  |
| product selection skill | product search capability | purchasable supplement products (Jessica) |  |
| evidence verification skill | evidence verification capability | supporting scientific evidence (Jessica) | evidence verification (Jessica) |
| supplement safety screening skill | interaction screening capability |  | safety screening against celecoxib (Jessica) |

#### CQ 4. Why were the agent capabilities for a given orchestration invoked in this order? (Dante's plan, usage scenario 2: "Compare magnesium glycinate and magnesium citrate for supporting sleep, and summarize the scientific evidence for each.")

> **Value of semantics: explaining the execution order.** Each row is a reason the agent can give for where a step sits.
> The first kind of reason is independence: two tasks share an input, neither depends on the other, and Dante's inferred
> soft constraint "minimize execution time" favors running them together. The second kind is an inferred dependency:
> one task consumes an assessment that another produces. Both reasons come from the ontology, not from a log of what
> happened, so the explanation holds for any plan built from the same tasks.

**Reasoning: OWL 2 DL.** Run in Snap SPARQL with Pellet or HermiT started. Without a reasoner the query returns no rows: Dante's plan is not asserted to be selected, and no dependsOn or hasSoftConstraint triple is asserted. The reasoner infers that Dante's plan is the SelectedOrchestrationPlan of his request (rank 1), the dependencies between its tasks (dependsOn <- consumes o inverse(produces)), and his soft constraint from his preference setting (hasSoftConstraint <- hasPreferenceSetting o inverse(prov:wasDerivedFrom) o isSoftConstraint). Each row gives one reason for where a step sits in the order:

- (1) it runs at the same time as another step: both tasks consume the same candidate supplement, neither depends on the other, and Dante's soft constraint "minimize execution time" is measured by a decision criterion that the plan's evaluation uses;
- (2) it runs after another step: its task consumes an assessment that the other step's task produces.

Why each step is in the plan at all (the safety-screening hard constraint for the screening steps, Dante's information requirements for the others) is CQ 5, over the same plan. Nothing in the data orders the two supplements: steps 2a and 2b do not depend on steps 1a and 1b, so the inferred dependencies would also let all four run at once. Only step 3 has to wait.

Result: steps 1a and 1b run together at position 1, 2a and 2b at position 2, and step 3 runs after all four.

```sparql
PREFIX rdfs:           <http://www.w3.org/2000/01/rdf-schema#>
PREFIX skos:           <http://www.w3.org/2004/02/skos/core#>
PREFIX prov:           <http://www.w3.org/ns/prov#>
PREFIX agento:         <http://www.w3id.org/agentic-ai/onto#>
PREFIX oe-agtorch:     <https://tw.rpi.edu/ontology-engineering/oe2026/agentic-orchestration/>
PREFIX oe-agtorch-ind: <https://tw.rpi.edu/ontology-engineering/oe2026/agentic-orchestration/agentic-orchestration-individuals/>

SELECT ?position ?stepLabel ?taskLabel ?runsWithStepLabel ?sharedInputLabel ?softConstraintLabel ?runsAfterStepLabel ?inputLabel
WHERE {
  ?plan a oe-agtorch:SelectedOrchestrationPlan .
  ?plan oe-agtorch:addresses oe-agtorch-ind:danteRequest .
  ?plan oe-agtorch:hasStep ?step .
  ?step agento:hasAssociatedTask ?task .
  ?step oe-agtorch:hasStepPosition ?position .
  ?step rdfs:label ?stepLabel .
  ?task rdfs:label ?taskLabel .
  {
    # (1) runs at the same time as another step of the plan
    ?plan oe-agtorch:hasStep ?otherStep .
    ?otherStep agento:hasAssociatedTask ?otherTask .
    ?task oe-agtorch:consumes ?sharedInput .
    ?otherTask oe-agtorch:consumes ?sharedInput .
    FILTER (?task != ?otherTask)
    ?otherStep rdfs:label ?runsWithStepLabel .
    ?sharedInput rdfs:label ?sharedInputLabel .
    oe-agtorch-ind:danteRequest oe-agtorch:hasSoftConstraint ?softConstraint .
    ?softConstraint oe-agtorch:isMeasuredBy ?criterion .
    ?evaluation oe-agtorch:evaluates ?plan .
    ?evaluation oe-agtorch:usesCriterion ?criterion .
    ?softConstraint rdfs:label ?softConstraintLabel .
    MINUS { ?task oe-agtorch:dependsOn ?otherTask . }
    MINUS { ?otherTask oe-agtorch:dependsOn ?task . }
  }
  UNION
  {
    # (2) runs after another step of the plan, whose output its task consumes
    ?task oe-agtorch:dependsOn ?earlierTask .
    ?plan oe-agtorch:hasStep ?earlierStep .
    ?earlierStep agento:hasAssociatedTask ?earlierTask .
    ?task oe-agtorch:consumes ?input .
    ?earlierTask oe-agtorch:produces ?input .
    ?earlierStep oe-agtorch:hasStepPosition ?runsAfterPosition .
    ?earlierStep rdfs:label ?runsAfterStepLabel .
    ?input rdfs:label ?inputLabel .
  }
}
ORDER BY ?position ?runsAfterPosition
```

**Answer** (8 rows, sorted by position, then by the earlier step's position; equal positions in either order). Reason (1) rows leave the "runs after" columns empty, and reason (2) rows the "runs with" columns:

| position | step<wbr>Label | task<wbr>Label | runs<wbr>With<wbr>Step<wbr>Label | shared<wbr>Input<wbr>Label | soft<wbr>Constraint<wbr>Label | runs<wbr>After<wbr>Step<wbr>Label | input<wbr>Label |
|---|---|---|---|---|---|---|---|
| 1 | Dante's orchestration plan, step 1a | verify evidence (magnesium glycinate) | Dante's orchestration plan, step 1b | magnesium glycinate (Dante) | minimize execution time (Dante) |  |  |
| 1 | Dante's orchestration plan, step 1b | screen interactions (magnesium glycinate) | Dante's orchestration plan, step 1a | magnesium glycinate (Dante) | minimize execution time (Dante) |  |  |
| 2 | Dante's orchestration plan, step 2a | verify evidence (magnesium citrate) | Dante's orchestration plan, step 2b | magnesium citrate (Dante) | minimize execution time (Dante) |  |  |
| 2 | Dante's orchestration plan, step 2b | screen interactions (magnesium citrate) | Dante's orchestration plan, step 2a | magnesium citrate (Dante) | minimize execution time (Dante) |  |  |
| 3 | Dante's orchestration plan, step 3 | synthesize evidence (Dante) |  |  |  | Dante's orchestration plan, step 1a | evidence assessment of magnesium glycinate (Dante) |
| 3 | Dante's orchestration plan, step 3 | synthesize evidence (Dante) |  |  |  | Dante's orchestration plan, step 1b | safety assessment of magnesium glycinate (Dante) |
| 3 | Dante's orchestration plan, step 3 | synthesize evidence (Dante) |  |  |  | Dante's orchestration plan, step 2b | safety assessment of magnesium citrate (Dante) |
| 3 | Dante's orchestration plan, step 3 | synthesize evidence (Dante) |  |  |  | Dante's orchestration plan, step 2a | evidence assessment of magnesium citrate (Dante) |

#### CQ 5 (core). Why was each agent capability chosen to execute in a given orchestration plan? (Dante's plan from the CQ 4 example)

> **Value of semantics: every capability has a justification.** Each capability in the plan is linked to the
> information requirement or the preference-derived constraint that called for it, and to the skill and MCP server that
> provide it. A capability with no justification would not appear in the result. Together with CQ 4 this gives a full
> account of the plan: what ran, why it was needed, and why it ran when it did.

**Reasoning: OWL 2 DL.** Run in Snap SPARQL with Pellet or HermiT started. Dante's plan is selected by inference, as in CQ 1. For each step, the capability its task requires is listed with the information requirement of Dante's request or the constraint from his preference settings that it satisfies, and with the skill and MCP server that provide it.

```sparql
PREFIX rdfs:           <http://www.w3.org/2000/01/rdf-schema#>
PREFIX skos:           <http://www.w3.org/2004/02/skos/core#>
PREFIX prov:           <http://www.w3.org/ns/prov#>
PREFIX agento:         <http://www.w3id.org/agentic-ai/onto#>
PREFIX oe-agtorch:     <https://tw.rpi.edu/ontology-engineering/oe2026/agentic-orchestration/>
PREFIX oe-agtorch-ind: <https://tw.rpi.edu/ontology-engineering/oe2026/agentic-orchestration/agentic-orchestration-individuals/>

SELECT DISTINCT ?position ?stepLabel ?taskLabel ?skillLabel ?toolServer ?capabilityLabel ?requirementLabel ?constraintLabel
WHERE {
  ?plan a oe-agtorch:SelectedOrchestrationPlan .
  ?plan oe-agtorch:addresses oe-agtorch-ind:danteRequest .
  ?plan oe-agtorch:hasStep ?step .
  ?step oe-agtorch:hasStepPosition ?position .
  ?step rdfs:label ?stepLabel .
  ?step agento:hasAssociatedTask ?task .
  ?task rdfs:label ?taskLabel .
  ?task agento:requiresCapability ?capability .
  ?capability rdfs:label ?capabilityLabel .
  OPTIONAL {
    ?task oe-agtorch:performedBySkill ?skill .
    ?skill rdfs:label ?skillLabel .
  }
  OPTIONAL {
    ?task oe-agtorch:performedBySkill ?skill .
    ?skill oe-agtorch:usesTool ?toolInd .
    ?toolInd oe-agtorch:hasCapability ?capability .
    ?server oe-agtorch:exposes ?toolInd .
    ?server rdfs:label ?toolServer .
  }
  OPTIONAL {
    oe-agtorch-ind:danteRequest oe-agtorch:expresses ?requirement .
    ?capability oe-agtorch:satisfiesRequirement ?requirement .
    ?requirement rdfs:label ?requirementLabel .
  }
  OPTIONAL {
    oe-agtorch-ind:danteRequest prov:wasAttributedTo ?person .
    ?settings a oe-agtorch:PreferenceSetting .
    ?settings prov:wasAttributedTo ?person .
    ?constraint prov:wasDerivedFrom ?settings .
    ?capability oe-agtorch:satisfiesConstraint ?constraint .
    ?constraint rdfs:label ?constraintLabel .
  }
  FILTER (BOUND(?requirementLabel) || BOUND(?constraintLabel))
}
ORDER BY ?position
```

**Answer:** every capability in Dante's plan is justified by one of his requirements or constraints, listed in step order (5 rows; steps with the same position run in parallel and may come in either order):

| position | step<wbr>Label | task<wbr>Label | skill<wbr>Label | tool<wbr>Server | capability<wbr>Label | requirement<wbr>Label | constraint<wbr>Label |
|---|---|---|---|---|---|---|---|
| 1 | Dante's orchestration plan, step 1b | screen interactions (magnesium glycinate) | supplement safety screening skill | OpenFDA MCP server | interaction screening capability |  | safety screening (Dante) |
| 1 | Dante's orchestration plan, step 1a | verify evidence (magnesium glycinate) | evidence verification skill | PubMed MCP server | evidence verification capability | evidence summary (Dante) |  |
| 2 | Dante's orchestration plan, step 2b | screen interactions (magnesium citrate) | supplement safety screening skill | OpenFDA MCP server | interaction screening capability |  | safety screening (Dante) |
| 2 | Dante's orchestration plan, step 2a | verify evidence (magnesium citrate) | evidence verification skill | PubMed MCP server | evidence verification capability | evidence summary (Dante) |  |
| 3 | Dante's orchestration plan, step 3 | synthesize evidence (Dante) | evidence synthesis skill |  | evidence synthesis capability | comparison of magnesium glycinate and magnesium citrate (Dante) |  |

Each capability is justified by a requirement or by a constraint, so the other of those columns is empty; the evidence synthesis skill uses no tool, so step 3 has no MCP server.

#### CQ 6. Why was orchestration plan B selected over orchestration plan A? (Olivia's request, usage scenario 3)

> **Value of semantics: the decision and its trade-off in one graph.** The reasoner classifies plan B as selected and
> plan A as rejected from the class definitions alone. The plan evaluations record the measurements, the decision
> criteria and the scores behind those classes, so the same graph that holds the decision also explains it: plan B gives
> up some evidence coverage (0.70 against 1.00) for far fewer tool calls (3 against 8). The scores are stored, not
> inferred, because OWL cannot do arithmetic. The semantics organize the explanation; they do not compute the numbers.

**Reasoning: OWL 2 DL.** Run in Snap SPARQL with Pellet or HermiT started. Without a reasoner the query returns no rows, because neither plan is asserted to be selected or rejected. SelectedOrchestrationPlan is defined as a candidate plan whose plan evaluation has rank 1, so the reasoner classifies plan B as selected. It classifies plan A as rejected: every candidate plan is either selected or rejected, a request has at most one selected plan, and plan A is declared owl:differentFrom plan B. The other columns are what the two plan evaluations recorded. Plan B makes 3 external tool calls and plan A 8; plan A finds supporting studies for every candidate supplement (evidence coverage 1.00), plan B for 0.70 of them. Olivia's two soft constraints have the same priority (1), and the decision criteria that measure them, high evidence coverage and low tool usage, have the same weight (1.0). The score therefore adds the evidence coverage to the low-tool-usage score, normalized over the two plans (1.00 for 3 calls, 0.00 for 8): plan B scores 0.70 + 1.00 = 1.70 and plan A 1.00 + 0.00 = 1.00, so plan B ranks first. The scores are stored in the plan evaluations, because OWL cannot compute them.

```sparql
PREFIX rdfs:           <http://www.w3.org/2000/01/rdf-schema#>
PREFIX skos:           <http://www.w3.org/2004/02/skos/core#>
PREFIX prov:           <http://www.w3.org/ns/prov#>
PREFIX agento:         <http://www.w3id.org/agentic-ai/onto#>
PREFIX oe-agtorch:     <https://tw.rpi.edu/ontology-engineering/oe2026/agentic-orchestration/>
PREFIX oe-agtorch-ind: <https://tw.rpi.edu/ontology-engineering/oe2026/agentic-orchestration/agentic-orchestration-individuals/>

SELECT ?planLabel ?statusLabel ?rank ?score ?evidenceCoverage ?toolCalls
WHERE {
  ?plan oe-agtorch:addresses oe-agtorch-ind:oliviaRequest .
  ?plan a ?status .
  FILTER (?status = oe-agtorch:SelectedOrchestrationPlan || ?status = oe-agtorch:RejectedOrchestrationPlan)
  ?plan rdfs:label ?planLabel .
  ?status rdfs:label ?statusLabel .
  ?evaluation oe-agtorch:evaluates ?plan .
  ?evaluation oe-agtorch:hasRank ?rank .
  ?evaluation oe-agtorch:hasScore ?score .
  ?evaluation oe-agtorch:hasMeasurement ?coverage .
  ?coverage a oe-agtorch:EvidenceCoverage .
  ?coverage oe-agtorch:hasValue ?evidenceCoverage .
  ?evaluation oe-agtorch:hasMeasurement ?calls .
  ?calls a oe-agtorch:ToolCallCount .
  ?calls oe-agtorch:hasValue ?toolCalls .
}
ORDER BY ?rank
```

**Answer:** plan B is selected (rank 1, score 1.70) and plan A rejected (rank 2, score 1.00) (2 rows):

| plan<wbr>Label | status<wbr>Label | rank | score | evidence<wbr>Coverage | tool<wbr>Calls |
|---|---|---|---|---|---|
| plan B (Olivia) | selected orchestration plan | 1 | 1.70 | 0.70 | 3 |
| plan A (Olivia) | rejected orchestration plan | 2 | 1.00 | 1.00 | 8 |

#### CQ 7. Which constraints were violated by a candidate orchestration plan? (Olivia's plans A and B from the CQ 6 example)

> **Value of semantics: hard and soft constraints mean different things.** Because HardConstraint and SoftConstraint are
> distinct types, the query can answer accurately: a hard constraint can be violated, while a soft constraint is
> measured by a decision criterion and only affects the score and rank. For Olivia the correct answer is that plan A
> violated nothing and ranked lower on the few-tool-calls preference. A schema that treated every constraint the same way
> would wrongly report a violation.

**Reasoning: OWL 2 DL.** Run in Snap SPARQL with Pellet or HermiT started. The constraints are linked to the request only by prov:wasDerivedFrom; the reasoner infers hasHardConstraint and hasSoftConstraint from the property chains. It also classifies each plan: the plan whose PlanEvaluation has rank 1 is a SelectedOrchestrationPlan, the other is a RejectedOrchestrationPlan, and ?planStatus shows that class's label. Part 1 (first UNION branch) returns the hard constraints of the request that a plan violates (violatesConstraint). Part 2 returns the soft constraints the plans were evaluated on: each SoftConstraint isMeasuredBy a DecisionCriterion that the plan's PlanEvaluation usesCriterion, with the constraint's priority, the plan's rank and combined score, and its ToolCallCount and EvidenceCoverage measurements. A soft constraint is never "violated"; a plan that does worse on it gets a lower score and rank.

```sparql
PREFIX rdfs:           <http://www.w3.org/2000/01/rdf-schema#>
PREFIX oe-agtorch:     <https://tw.rpi.edu/ontology-engineering/oe2026/agentic-orchestration/>
PREFIX oe-agtorch-ind: <https://tw.rpi.edu/ontology-engineering/oe2026/agentic-orchestration/agentic-orchestration-individuals/>

SELECT DISTINCT ?plan ?planStatus ?hardConstraint ?softConstraint ?criterion ?criterionPriority ?rank ?score ?toolCalls ?evidenceCoverage
WHERE {
  ?plan oe-agtorch:addresses oe-agtorch-ind:oliviaRequest .
  ?plan a oe-agtorch:CandidateOrchestrationPlan .
  ?plan a ?status .
  FILTER (?status = oe-agtorch:SelectedOrchestrationPlan || ?status = oe-agtorch:RejectedOrchestrationPlan)
  ?status rdfs:label ?planStatus .
  # Part 1: hard constraints of Olivia's request that the plan violates
  {
    ?plan oe-agtorch:violatesConstraint ?hardConstraint .
    oe-agtorch-ind:oliviaRequest oe-agtorch:hasHardConstraint ?hardConstraint .
  }
  UNION
  # Part 2: soft constraints of Olivia's request used to evaluate the plan
  {
    oe-agtorch-ind:oliviaRequest oe-agtorch:hasSoftConstraint ?softConstraint .
    ?softConstraint oe-agtorch:isMeasuredBy ?criterion .
    ?softConstraint oe-agtorch:hasPriority ?criterionPriority .
    ?evaluation oe-agtorch:evaluates ?plan .
    ?evaluation oe-agtorch:usesCriterion ?criterion .
    ?evaluation oe-agtorch:hasRank ?rank .
    ?evaluation oe-agtorch:hasScore ?score .
    OPTIONAL {
      ?evaluation oe-agtorch:hasMeasurement ?toolCallMeasurement .
      ?toolCallMeasurement a oe-agtorch:ToolCallCount .
      ?toolCallMeasurement oe-agtorch:hasValue ?toolCalls .
    }
    OPTIONAL {
      ?evaluation oe-agtorch:hasMeasurement ?coverageMeasurement .
      ?coverageMeasurement a oe-agtorch:EvidenceCoverage .
      ?coverageMeasurement oe-agtorch:hasValue ?evidenceCoverage .
    }
  }
}
ORDER BY ?rank ?plan ?hardConstraint ?softConstraint
```

**Answer** (4 rows; ?hardConstraint is empty in every row because Olivia's request has no hard constraints):

| plan | plan<wbr>Status | hard<wbr>Constraint | soft<wbr>Constraint | criterion | criterion<wbr>Priority | rank | score | tool<wbr>Calls | evidence<wbr>Coverage |
|---|---|---|---|---|---|---|---|---|---|
| planB | selected orchestration plan |  | strong<wbr>Evidence<wbr>Constraint | evidence<wbr>Coverage<wbr>Criterion | 1 | 1 | 1.70 | 3 | 0.70 |
| planB | selected orchestration plan |  | few<wbr>Tool<wbr>Calls<wbr>Constraint | tool<wbr>Usage<wbr>Criterion | 1 | 1 | 1.70 | 3 | 0.70 |
| planA | rejected orchestration plan |  | strong<wbr>Evidence<wbr>Constraint | evidence<wbr>Coverage<wbr>Criterion | 1 | 2 | 1.00 | 8 | 1.00 |
| planA | rejected orchestration plan |  | few<wbr>Tool<wbr>Calls<wbr>Constraint | tool<wbr>Usage<wbr>Criterion | 1 | 2 | 1.00 | 8 | 1.00 |

Plan A violates no hard constraint. It ranks second because it falls short on the few external tool calls soft constraint (8 tool calls against plan B's 3), even though it has full evidence coverage (1.00 against 0.70).

#### CQ 8. What skills depend on other skills?

> **Value of semantics: new knowledge from inference.** The individuals file contains no dependsOn triples. The skill
> dependency graph in the answer is derived: the reasoner infers task dependencies from data flow, and the query lifts
> them to the skills that perform the tasks. When a skill or task is added, its dependencies follow from what it
> consumes and produces, without anyone maintaining a separate dependency list.

**Reasoning: OWL 2 DL.** Run in Snap SPARQL with Pellet or HermiT started. Without a reasoner the query returns no rows, because no dependsOn triple is asserted in the individuals file. The reasoner infers task dependencies from the property chain dependsOn <- consumes o inverse(produces): a task depends on another task when it consumes an information artifact that the other task produces. The query lifts these inferred task dependencies to the skills that perform the tasks (performedBySkill): skill S depends on skill P when a task performed by S depends on a task performed by P. The FILTER drops the product selection skill's dependency on itself (selecting a product consumes the product list that the same skill retrieved).

```sparql
PREFIX rdfs:           <http://www.w3.org/2000/01/rdf-schema#>
PREFIX agento:         <http://www.w3id.org/agentic-ai/onto#>
PREFIX oe-agtorch:     <https://tw.rpi.edu/ontology-engineering/oe2026/agentic-orchestration/>
PREFIX oe-agtorch-ind: <https://tw.rpi.edu/ontology-engineering/oe2026/agentic-orchestration/agentic-orchestration-individuals/>

SELECT DISTINCT ?skillLabel ?dependsOnSkillLabel
WHERE {
  ?task oe-agtorch:performedBySkill ?skill .
  ?prerequisiteTask oe-agtorch:performedBySkill ?dependsOnSkill .
  ?task oe-agtorch:dependsOn ?prerequisiteTask .
  ?skill rdfs:label ?skillLabel .
  ?dependsOnSkill rdfs:label ?dependsOnSkillLabel .
  FILTER (?skill != ?dependsOnSkill)
}
```

**Answer** (7 rows, in any order):

| skill<wbr>Label | depends<wbr>On<wbr>Skill<wbr>Label |
|---|---|
| product selection skill | personalized supplement recommendation skill |
| supplement safety screening skill | personalized supplement recommendation skill |
| evidence verification skill | personalized supplement recommendation skill |
| product selection skill | evidence verification skill |
| product selection skill | supplement safety screening skill |
| evidence synthesis skill | supplement safety screening skill |
| evidence synthesis skill | evidence verification skill |

The personalized supplement recommendation skill depends on no other skill; the dosage calculator skill does not appear, because no task it performs consumes an artifact another skill's task produces.

#### CQ 9. Which skills must run to satisfy the missing prerequisites of the Evidence Verification skill at the agent's current phase in Jessica's orchestration?

> **Value of semantics: plan and provenance together, at run time.** The defined class RequiredInput (an input that fills
> a required parameter) lets the reasoner decide which inputs are prerequisites. The execution trace records, with
> prov:wasGeneratedBy, which of them have already been produced. Combining the planned workflow with the provenance of
> the run lets the agent find what is still missing at its current phase and which skill would produce it. The ontology
> also keeps inputs (produced by skills) separate from preconditions (confirmed by checks), so the answer never names a
> skill for something no skill can produce.

**Reasoning: OWL 2 DL.** Run in Snap SPARQL with Pellet or HermiT started. The reasoner classifies Jessica's plan as the SelectedOrchestrationPlan (its PlanEvaluation has rank 1) and classifies the inputs as RequiredInput (an Input that fills a Parameter whose isRequired value is true). Without a reasoner the query returns no rows.

**What the result means:** the query returns the skills that still have to run before the evidence verification skill can run, each with the missing prerequisite it would produce. An empty result means CQ 9 found no missing required input with a producer skill in Jessica's selected plan. Skill preconditions are checked separately.

**How it works:** the agent's current phase is the ExecutionTrace jessicaTrace, which records the invocations run so far.

1. The query finds the step of the selected plan whose task (agento:hasAssociatedTask) is performed by the evidence verification skill, and takes the required inputs that task consumes.
2. MINUS removes the inputs that an invocation recorded in the trace has already generated (prov:wasGeneratedBy). What is left are the missing prerequisites.
3. For each missing input, the query finds the step of the same plan whose task produces it, and the skill that performs that task.

The skill's preconditions (hasPrecondition) are not part of this query. A precondition such as "PubMed MCP server is reachable" is confirmed by a check (confirmsPrecondition), not produced by a skill, so no skill answers for it. In Jessica's trace the precondition is already confirmed by jessicaPubmedCheckInvocation.

```sparql
PREFIX rdfs:           <http://www.w3.org/2000/01/rdf-schema#>
PREFIX prov:           <http://www.w3.org/ns/prov#>
PREFIX agento:         <http://www.w3id.org/agentic-ai/onto#>
PREFIX oe-agtorch:     <https://tw.rpi.edu/ontology-engineering/oe2026/agentic-orchestration/>
PREFIX oe-agtorch-ind: <https://tw.rpi.edu/ontology-engineering/oe2026/agentic-orchestration/agentic-orchestration-individuals/>

SELECT DISTINCT ?skillLabel ?missingInputLabel
WHERE {
  ?plan a oe-agtorch:SelectedOrchestrationPlan .
  ?plan oe-agtorch:addresses oe-agtorch-ind:jessicaRequest .
  ?plan oe-agtorch:hasStep ?step .
  ?step agento:hasAssociatedTask ?task .
  ?task oe-agtorch:performedBySkill oe-agtorch-ind:evidenceVerificationSkill .
  ?task oe-agtorch:consumes ?input .
  ?input a oe-agtorch:RequiredInput .
  ?input rdfs:label ?missingInputLabel .
  ?plan oe-agtorch:hasStep ?producerStep .
  ?producerStep agento:hasAssociatedTask ?producerTask .
  ?producerTask oe-agtorch:produces ?input .
  ?producerTask oe-agtorch:performedBySkill ?skill .
  ?skill rdfs:label ?skillLabel .
  MINUS {
    ?input prov:wasGeneratedBy ?generation .
    oe-agtorch-ind:jessicaTrace oe-agtorch:records ?generation .
  }
}
```

**Answer** (Snap SPARQL 6.0.0 with a reasoner started), one row:

| skill<wbr>Label | missing<wbr>Input<wbr>Label |
|---|---|
| personalized supplement recommendation skill | candidate supplements (Jessica) |

The personalized supplement recommendation skill must run first: it performs getCandidateSupplements (step 1), which produces the candidate supplements the evidence verification skill requires, and no invocation in the trace has generated them yet. The search query does not appear because jessicaQueryInvocation already generated it.
