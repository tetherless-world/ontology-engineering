---
layout: default
title: Demo
---

## Queries -- Final Version

The following SPARQL queries address the six competency questions of the **Physical Affordance Ontology**. Each query presents an expected-result table followed by a separate **Static Demo** figure placeholder for a GIF. The tabular results and explanations are based on the supplied query source; they were not independently re-executed here.

**Execution:** Load `TeamAffordance_Individuals.rdf` and its import `TeamAffordance.rdf` in Protégé 5.6.x. **STANDARD** queries use the standard SPARQL Query tab over asserted RDF; **SNAP** queries use the Snap SPARQL Query view after starting HermiT (OWL 2 DL and SWRL reasoning). The prefix `af:` identifies schema terms; `ind:` identifies test individuals.

**Color key (only in tables where results differ):** <span style="background-color: #e6f1ff; padding: 2px 6px;">Blue = already returned by STANDARD (including cached assertions)</span>; <span style="background-color: #e8f7eb; padding: 2px 6px;">Green = additional row available with SNAP reasoning only</span>. The added STANDARD and SNAP columns indicate row availability, not query-projected variables.
<!-- this is a new subsection. If UI no look good, delete all related color-coding changes. -->

### Earlier Queries
- [Final Version queries](files/TeamAffordance_Queries.txt)
- [Assignment 12 queries](files/OE_12_TeamAffordance_Queries.txt)
- [Assignment 11 queries](files/OE_11_TeamAffordance_Queries.txt)
- [Assignment 10 queries](files/OE_10_TeamAffordance_Queries.txt)
- [Assignment 9 queries](files/OE_9_TeamAffordance_Queries.txt)

### CQ1: Can a rigid plastic card cut a carrot, and why?

The target carrot has high hardness. The modeled CUT requirements are low edge thickness and high rigidity; the card has both required feature levels.

#### Query 1.1: Retrieve the card–carrot inferred feasibility judgment

*Reasoning: OWL 2 DL / SWRL inference (SNAP with HermiT).*

```sparql
PREFIX af: <https://tw.rpi.edu/ontology-engineering/oe2026/physical-properties/>
PREFIX ind: <https://tw.rpi.edu/ontology-engineering/oe2026/physical-properties/individuals/>

SELECT ?judgment
WHERE {
    ind:cardCarrotCutAssessment af:hasJudgment ?judgment .
}
```

#### Result 1.1: Expected query output

| Judgment |
| --- |
| `ind:feasibleJudgment` |

1 expected row: `ind:feasibleJudgment`. In the standard asserted-only tab, this query returns no rows because `hasJudgment` is inferred.

Rules `InferSatisfiedRequirementFromMappedFeatures`, `ClassifyTwoCUTRequirementsSatisfied`, and `AssignFeasibleJudgment` support the inferred outcome.

#### Static Demo 1.1

<figure>
  <img src="images/cq1.1.gif" alt="Animated SPARQL query 1.1 Static demo" />
  <figcaption>Static demo of Query 1.1.</figcaption>
</figure>

#### Query 1.2: Compare the card’s physical features with applicable CUT requirements

*Reasoning: Asserted RDF (STANDARD; no reasoner).*

```sparql
PREFIX af: <https://tw.rpi.edu/ontology-engineering/oe2026/physical-properties/>
PREFIX ind: <https://tw.rpi.edu/ontology-engineering/oe2026/physical-properties/individuals/>

SELECT ?requirement ?requiredFeature ?requiredLevel ?candidateLevel
WHERE {
  ind:cardCarrotCutAssessment af:hasCandidate ?candidate ;
                              af:hasTarget ?target ;
                              af:hasAction ?action .

  ?action af:hasRequirement ?requirement .

  ?target af:hasFeatureValue ?targetFV .
  ?targetFV af:hasFeatureType ?targetFeature ;
            af:hasLevel ?targetLevel .

  ?mapping af:usesTargetFeatureType ?targetFeature ;
           af:usesTargetLevel ?targetLevel ;
           af:affectsRequirement ?requirement ;
           af:specifiesRequiredLevel ?requiredLevel .

  ?requirement af:concernsFeature ?requiredFeature .

  OPTIONAL {
    ?candidate af:hasFeatureValue ?candidateFV .
    ?candidateFV af:hasFeatureType ?requiredFeature ;
                 af:hasLevel ?candidateLevel .
  }
}
ORDER BY ?requirement
```

#### Result 1.2: Expected query output

| Requirement | Required feature | Required level | Candidate level |
| --- | --- | --- | --- |
| `af:cutEdgeThicknessRequirement` | `af:edgeThickness` | `af:low` | `af:low` |
| `af:cutRigidityRequirement` | `af:rigidity` | `af:high` | `af:high` |

2 expected rows: both modeled requirements match the card’s represented feature levels.

Edge thickness is `af:low` both required and present; rigidity is `af:high` both required and present. The target condition is `af:hardness = af:high`.

#### Static Demo 1.2

<figure>
  <img src="images/cq1.2.gif" alt="Animated SPARQL query 1.2 Static demo" />
  <figcaption>Static demo of Query 1.2.</figcaption>
</figure>

### CQ2: Which of a rigid plastic card, rolling pin, kitchen sponge, and metal spatula can satisfy the CUT requirements for the same carrot?

For the high-hardness carrot, CUT requires high rigidity and low edge thickness. The card qualifies; the rolling pin and sponge conflict with requirements; the spatula has insufficient information because its edge thickness is unspecified.

#### Query 2.1: Retrieve inferred feasibility judgments for the four candidates

*Reasoning: OWL 2 DL / SWRL inference (SNAP with HermiT).*

```sparql
PREFIX af: <https://tw.rpi.edu/ontology-engineering/oe2026/physical-properties/>
PREFIX ind: <https://tw.rpi.edu/ontology-engineering/oe2026/physical-properties/individuals/>

SELECT ?candidate ?judgment
WHERE {
  ?assessment af:hasTarget ind:carrotTarget .
  ?assessment af:hasAction af:cut .
  ?assessment af:hasCandidate ?candidate .
  ?assessment af:hasJudgment ?judgment .
  FILTER (?candidate = ind:cardCandidate || ?candidate = ind:rollingPinCandidate ||
          ?candidate = ind:spongeCandidate || ?candidate = ind:spatulaCandidate)
}
ORDER BY ?candidate
```

#### Result 2.1: Expected query output

| Candidate | Judgment |
| --- | --- |
| `ind:cardCandidate` | `ind:feasibleJudgment` |
| `ind:rollingPinCandidate` | `ind:infeasibleJudgment` |
| `ind:spatulaCandidate` | `ind:insufficientInformationJudgment` |
| `ind:spongeCandidate` | `ind:infeasibleJudgment` |

4 expected rows: card feasible; rolling pin infeasible; sponge infeasible; spatula insufficient information.

Without reasoning, the standard tab returns no rows.

#### Static Demo 2.1

<figure>
  <img src="images/cq2.1.gif" alt="Animated SPARQL query 2.1 Static demo" />
  <figcaption>Static demo of Query 2.1.</figcaption>
</figure>

#### Query 2.2: Identify satisfied, conflicting, and unresolved CUT requirements

*Reasoning: OWL 2 DL / SWRL inference (SNAP with HermiT).*

```sparql
PREFIX af: <https://tw.rpi.edu/ontology-engineering/oe2026/physical-properties/>
PREFIX ind: <https://tw.rpi.edu/ontology-engineering/oe2026/physical-properties/individuals/>

SELECT ?candidate ?satisfied ?conflicting ?unresolved
WHERE {
  ?assessment af:hasTarget ind:carrotTarget .
  ?assessment af:hasCandidate ?candidate .
  { ?assessment af:satisfiesRequirement ?satisfied . }
  UNION
  { ?assessment af:conflictsWithRequirement ?conflicting . }
  UNION
  { ?assessment af:hasUnresolvedRequirement ?unresolved . }
  FILTER (?candidate = ind:cardCandidate || ?candidate = ind:rollingPinCandidate ||
          ?candidate = ind:spongeCandidate || ?candidate = ind:spatulaCandidate)
}
ORDER BY ?candidate
```

#### Result 2.2: Expected query output

| Candidate | Satisfied | Conflicting | Unresolved |
| --- | --- | --- | --- |
| `ind:cardCandidate` | `af:cutEdgeThicknessRequirement` | — | — |
| `ind:cardCandidate` | `af:cutRigidityRequirement` | — | — |
| `ind:rollingPinCandidate` | `af:cutRigidityRequirement` | — | — |
| `ind:rollingPinCandidate` | — | `af:cutEdgeThicknessRequirement` | — |
| `ind:spatulaCandidate` | `af:cutRigidityRequirement` | — | — |
| `ind:spatulaCandidate` | — | — | `af:cutEdgeThicknessRequirement` |
| `ind:spongeCandidate` | — | `af:cutEdgeThicknessRequirement` | — |
| `ind:spongeCandidate` | — | `af:cutRigidityRequirement` | — |

8 expected rows spanning the four candidates and their requirement outcomes.

The card satisfies both; the rolling pin conflicts on edge thickness; the sponge conflicts on both; the spatula satisfies rigidity but has an unresolved edge-thickness requirement. Without reasoning, the standard tab returns no rows.

#### Static Demo 2.2

<figure>
  <img src="images/cq2.2.gif" alt="Animated SPARQL query 2.2 Static demo" />
  <figcaption>Static demo of Query 2.2.</figcaption>
</figure>

#### Query 2.3: Compare each candidate’s feature levels against required levels

*Reasoning: Asserted RDF (STANDARD; no reasoner).*

```sparql
PREFIX af: <https://tw.rpi.edu/ontology-engineering/oe2026/physical-properties/>
PREFIX ind: <https://tw.rpi.edu/ontology-engineering/oe2026/physical-properties/individuals/>

SELECT ?candidate ?feature ?requiredLevel ?candidateLevel
WHERE {
  ?assessment af:hasTarget ind:carrotTarget .
  ?assessment af:hasCandidate ?candidate .
  ?assessment af:hasAction ?action .
  ?action af:hasRequirement ?requirement .
  ?requirement af:concernsFeature ?feature .
  ind:carrotTarget af:hasFeatureValue ?targetValue .
  ?targetValue af:hasFeatureType ?targetFeature .
  ?targetValue af:hasLevel ?targetLevel .
  ?mapping af:affectsRequirement ?requirement .
  ?mapping af:usesTargetFeatureType ?targetFeature .
  ?mapping af:usesTargetLevel ?targetLevel .
  ?mapping af:specifiesRequiredLevel ?requiredLevel .
  OPTIONAL {
    ?candidate af:hasFeatureValue ?candidateValue .
    ?candidateValue af:hasFeatureType ?feature .
    ?candidateValue af:hasLevel ?candidateLevel .
  }
  FILTER (?candidate = ind:cardCandidate || ?candidate = ind:rollingPinCandidate ||
          ?candidate = ind:spongeCandidate || ?candidate = ind:spatulaCandidate)
}
ORDER BY ?candidate ?feature
```

#### Result 2.3: Expected query output

| Candidate | Feature | Required level | Candidate level |
| --- | --- | --- | --- |
| `ind:cardCandidate` | `af:edgeThickness` | `af:low` | `af:low` |
| `ind:cardCandidate` | `af:rigidity` | `af:high` | `af:high` |
| `ind:rollingPinCandidate` | `af:edgeThickness` | `af:low` | `af:high` |
| `ind:rollingPinCandidate` | `af:rigidity` | `af:high` | `af:high` |
| `ind:spatulaCandidate` | `af:edgeThickness` | `af:low` | — |
| `ind:spatulaCandidate` | `af:rigidity` | `af:high` | `af:high` |
| `ind:spongeCandidate` | `af:edgeThickness` | `af:low` | `af:high` |
| `ind:spongeCandidate` | `af:rigidity` | `af:high` | `af:low` |

8 expected rows, one per candidate and required feature.

The optional feature match preserves the spatula’s edge-thickness row even though its candidate level is unbound.

#### Static Demo 2.3

<figure>
  <img src="images/cq2.3.gif" alt="Animated SPARQL query 2.3 Static demo" />
  <figcaption>Static demo of Query 2.3.</figcaption>
</figure>

#### Query 2.4: Validate judgments for all candidates assessed against the carrot

*Reasoning: OWL 2 DL / SWRL inference (SNAP with HermiT).*

```sparql
PREFIX af: <https://tw.rpi.edu/ontology-engineering/oe2026/physical-properties/>
PREFIX ind: <https://tw.rpi.edu/ontology-engineering/oe2026/physical-properties/individuals/>

SELECT ?judgment ?candidate
WHERE {
  ?assessment af:hasTarget ind:carrotTarget .
  ?assessment af:hasAction af:cut .
  ?assessment af:hasCandidate ?candidate .
  ?assessment af:hasJudgment ?judgment .
}
ORDER BY ?judgment ?candidate
```

#### Result 2.4: Expected query output

| Judgment | Candidate |
| --- | --- |
| `ind:feasibleJudgment` | `ind:cardCandidate` |
| `ind:feasibleJudgment` | `ind:knifeCandidate` |
| `ind:feasibleJudgment` | `ind:scissorsCandidate` |
| `ind:feasibleJudgment` | `ind:testCandidateA` |
| `ind:infeasibleJudgment` | `ind:rollingPinCandidate` |
| `ind:infeasibleJudgment` | `ind:spongeCandidate` |
| `ind:infeasibleJudgment` | `ind:testCandidateB` |
| `ind:insufficientInformationJudgment` | `ind:spatulaCandidate` |
| `ind:insufficientInformationJudgment` | `ind:testCandidateC` |

9 expected rows covering the ordinary candidates and neutral-name test candidates.

Four candidates are feasible (card, knife, scissors, test candidate A), three infeasible (rolling pin, sponge, test candidate B), and two have insufficient information (spatula, test candidate C). In the asserted-only tab, the cached knife and scissors judgments yield two rows.

#### Static Demo 2.4

<figure>
  <img src="images/cq2.4.gif" alt="Animated SPARQL query 2.4 Static demo" />
  <figcaption>Static demo of Query 2.4.</figcaption>
</figure>

### CQ3: Can a knife and a pair of scissors both meet the CUT requirements for the same carrot, and how does the ontology represent their different part structures?

Both candidates satisfy the modeled requirements. The knife has one represented blade; the scissors have two explicitly distinct, interacting blades and are classified as `af:MultiPartObject` and `af:InteractingPartObject`. The main queries link assessment-level outcomes to matching blade-level evidence. The Individuals file also contains cached assertions for knife/scissors judgments, requirement satisfaction, and scissors structural types; a result from the standard tab alone does not demonstrate fresh inference.

#### Query 3-A: Retrieve combined knife/scissors evidence using standard SPARQL

*Reasoning: Asserted RDF (STANDARD; relies on cached conclusions in Individuals RDF).*

```sparql
PREFIX af: <https://tw.rpi.edu/ontology-engineering/oe2026/physical-properties/>
PREFIX ind: <https://tw.rpi.edu/ontology-engineering/oe2026/physical-properties/individuals/>

SELECT DISTINCT ?candidate ?assessment ?judgment ?requirement
                ?part ?feature ?requiredLevel ?partLevel
                ?interactingPart ?multiPartType ?interactingType
WHERE {
  ?assessment a af:Assessment ;
              af:hasCandidate ?candidate ;
              af:hasTarget ind:carrotTarget ;
              af:hasAction af:cut ;
              af:hasJudgment ?judgment ;
              af:satisfiesRequirement ?requirement .
  FILTER (?candidate = ind:knifeCandidate || ?candidate = ind:scissorsCandidate)
  af:cut af:hasRequirement ?requirement .
  ?requirement af:concernsFeature ?feature .
  ind:carrotTarget af:hasFeatureValue ?targetValue .
  ?targetValue af:hasFeatureType ?targetFeature ; af:hasLevel ?targetLevel .
  ?mapping a af:RequirementMapping ;
           af:affectsRequirement ?requirement ;
           af:usesTargetFeatureType ?targetFeature ;
           af:usesTargetLevel ?targetLevel ;
           af:specifiesRequiredLevel ?requiredLevel .
  ?candidate af:hasPart ?part .
  ?part af:hasFeatureValue ?partValue .
  ?partValue af:hasFeatureType ?feature ; af:hasLevel ?partLevel .
  FILTER (?partLevel = ?requiredLevel)
  OPTIONAL {
    ?candidate af:hasPart ?interactingPart .
    ?part af:interactsWith ?interactingPart .
    FILTER (?part != ?interactingPart)
  }
  OPTIONAL {
    ?candidate a ?multiPartType .
    FILTER (?multiPartType = af:MultiPartObject)
  }
  OPTIONAL {
    ?candidate a ?interactingType .
    FILTER (?interactingType = af:InteractingPartObject)
  }
}
ORDER BY ?candidate ?part ?requirement
```

#### Result 3-A: Expected query output

| Candidate | Assessment | Judgment | Requirement | Part | Feature | Required level | Part level | Interacting part | Multi-part type | Interacting type |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `ind:knifeCandidate` | `ind:knifeCarrotCutAssessment` | `ind:feasibleJudgment` | `af:cutEdgeThicknessRequirement` | `ind:knifeBlade` | `af:edgeThickness` | `af:low` | `af:low` | — | — | — |
| `ind:knifeCandidate` | `ind:knifeCarrotCutAssessment` | `ind:feasibleJudgment` | `af:cutRigidityRequirement` | `ind:knifeBlade` | `af:rigidity` | `af:high` | `af:high` | — | — | — |
| `ind:scissorsCandidate` | `ind:scissorsCarrotCutAssessment` | `ind:feasibleJudgment` | `af:cutEdgeThicknessRequirement` | `ind:scissorsBlade1` | `af:edgeThickness` | `af:low` | `af:low` | `ind:scissorsBlade2` | `af:MultiPartObject` | `af:InteractingPartObject` |
| `ind:scissorsCandidate` | `ind:scissorsCarrotCutAssessment` | `ind:feasibleJudgment` | `af:cutRigidityRequirement` | `ind:scissorsBlade1` | `af:rigidity` | `af:high` | `af:high` | `ind:scissorsBlade2` | `af:MultiPartObject` | `af:InteractingPartObject` |
| `ind:scissorsCandidate` | `ind:scissorsCarrotCutAssessment` | `ind:feasibleJudgment` | `af:cutEdgeThicknessRequirement` | `ind:scissorsBlade2` | `af:edgeThickness` | `af:low` | `af:low` | `ind:scissorsBlade1` | `af:MultiPartObject` | `af:InteractingPartObject` |
| `ind:scissorsCandidate` | `ind:scissorsCarrotCutAssessment` | `ind:feasibleJudgment` | `af:cutRigidityRequirement` | `ind:scissorsBlade2` | `af:rigidity` | `af:high` | `af:high` | `ind:scissorsBlade1` | `af:MultiPartObject` | `af:InteractingPartObject` |

6 expected distinct rows: two for the knife blade, two for each scissors blade.

Each blade matches low edge thickness and high rigidity. Both assessments have `ind:feasibleJudgment`. The scissors rows include the interacting peer blade and both structural types; the knife’s optional structure columns remain unbound.

#### Static Demo 3-A

<figure>
  <img src="images/cq3a.gif" alt="Animated SPARQL query 3-A Static demo" />
  <figcaption>Static demo of Query 3-A.</figcaption>
</figure>

#### Query 3-B: Retrieve combined knife/scissors evidence using Snap SPARQL

*Reasoning: OWL 2 DL / SWRL inference (SNAP with HermiT).*

```sparql
PREFIX af: <https://tw.rpi.edu/ontology-engineering/oe2026/physical-properties/>
PREFIX ind: <https://tw.rpi.edu/ontology-engineering/oe2026/physical-properties/individuals/>

SELECT DISTINCT ?candidate ?assessment ?judgment ?requirement
                ?part ?feature ?requiredLevel ?partLevel
                ?interactingPart ?multiPartType ?interactingType
WHERE {
  ?assessment a af:Assessment ;
              af:hasCandidate ?candidate ;
              af:hasTarget ind:carrotTarget ;
              af:hasAction af:cut ;
              af:hasJudgment ?judgment ;
              af:satisfiesRequirement ?requirement .
  FILTER (?candidate = ind:knifeCandidate || ?candidate = ind:scissorsCandidate)
  af:cut af:hasRequirement ?requirement .
  ?requirement af:concernsFeature ?feature .
  ind:carrotTarget af:hasFeatureValue ?targetValue .
  ?targetValue af:hasFeatureType ?targetFeature ; af:hasLevel ?targetLevel .
  ?mapping a af:RequirementMapping ;
           af:affectsRequirement ?requirement ;
           af:usesTargetFeatureType ?targetFeature ;
           af:usesTargetLevel ?targetLevel ;
           af:specifiesRequiredLevel ?requiredLevel .
  ?candidate af:hasPart ?part .
  ?part af:hasFeatureValue ?partValue .
  ?partValue af:hasFeatureType ?feature ; af:hasLevel ?partLevel .
  FILTER (?partLevel = ?requiredLevel)
  OPTIONAL {
    {
    ?candidate af:hasPart ?interactingPart .
    ?part af:interactsWith ?interactingPart .
    FILTER (?part != ?interactingPart)
    }
    UNION
    {
    ?candidate af:hasPart ?interactingPart .
    ?part af:interactsWith ?interactingPart .
    FILTER (?part != ?interactingPart)
    }
  }
  OPTIONAL {
    {
    ?candidate a ?multiPartType .
    FILTER (?multiPartType = af:MultiPartObject)
    }
    UNION
    {
    ?candidate a ?multiPartType .
    FILTER (?multiPartType = af:MultiPartObject)
    }
  }
  OPTIONAL {
    {
    ?candidate a ?interactingType .
    FILTER (?interactingType = af:InteractingPartObject)
    }
    UNION
    {
    ?candidate a ?interactingType .
    FILTER (?interactingType = af:InteractingPartObject)
    }
  }
}
ORDER BY ?candidate ?part ?requirement
```

#### Result 3-B: Expected query output

| Candidate | Assessment | Judgment | Requirement | Part | Feature | Required level | Part level | Interacting part | Multi-part type | Interacting type |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `ind:knifeCandidate` | `ind:knifeCarrotCutAssessment` | `ind:feasibleJudgment` | `af:cutEdgeThicknessRequirement` | `ind:knifeBlade` | `af:edgeThickness` | `af:low` | `af:low` | — | — | — |
| `ind:knifeCandidate` | `ind:knifeCarrotCutAssessment` | `ind:feasibleJudgment` | `af:cutRigidityRequirement` | `ind:knifeBlade` | `af:rigidity` | `af:high` | `af:high` | — | — | — |
| `ind:scissorsCandidate` | `ind:scissorsCarrotCutAssessment` | `ind:feasibleJudgment` | `af:cutEdgeThicknessRequirement` | `ind:scissorsBlade1` | `af:edgeThickness` | `af:low` | `af:low` | `ind:scissorsBlade2` | `af:MultiPartObject` | `af:InteractingPartObject` |
| `ind:scissorsCandidate` | `ind:scissorsCarrotCutAssessment` | `ind:feasibleJudgment` | `af:cutRigidityRequirement` | `ind:scissorsBlade1` | `af:rigidity` | `af:high` | `af:high` | `ind:scissorsBlade2` | `af:MultiPartObject` | `af:InteractingPartObject` |
| `ind:scissorsCandidate` | `ind:scissorsCarrotCutAssessment` | `ind:feasibleJudgment` | `af:cutEdgeThicknessRequirement` | `ind:scissorsBlade2` | `af:edgeThickness` | `af:low` | `af:low` | `ind:scissorsBlade1` | `af:MultiPartObject` | `af:InteractingPartObject` |
| `ind:scissorsCandidate` | `ind:scissorsCarrotCutAssessment` | `ind:feasibleJudgment` | `af:cutRigidityRequirement` | `ind:scissorsBlade2` | `af:rigidity` | `af:high` | `af:high` | `ind:scissorsBlade1` | `af:MultiPartObject` | `af:InteractingPartObject` |

6 expected distinct rows with the same bindings as Query 3-A.

The source repeats filtered `OPTIONAL` patterns in identical `UNION` branches as a Snap compatibility workaround. Preserve `SELECT DISTINCT` when executing this query; the repeated intermediate bindings are not additional evidence.

#### Static Demo 3-B

<figure>
  <img src="images/cq3b.gif" alt="Animated SPARQL query 3-B Static demo" />
  <figcaption>Static demo of Query 3-B.</figcaption>
</figure>

#### Query 3.1: Retrieve represented object parts

*Reasoning: Asserted RDF (STANDARD; no reasoner).*

```sparql
PREFIX af: <https://tw.rpi.edu/ontology-engineering/oe2026/physical-properties/>
PREFIX ind: <https://tw.rpi.edu/ontology-engineering/oe2026/physical-properties/individuals/>
PREFIX owl: <http://www.w3.org/2002/07/owl#>

SELECT ?candidate ?part
WHERE {
 ?candidate a af:WholeObject .
 ?candidate af:hasPart ?part .
 ?part a af:ObjectPart .
 FILTER (?candidate = ind:knifeCandidate || ?candidate = ind:scissorsCandidate || ?candidate = ind:testCandidate3 || ?candidate = ind:testCandidate4)
}
ORDER BY ?candidate ?part
```

#### Result 3.1: Expected query output

| Candidate | Part |
| --- | --- |
| `ind:knifeCandidate` | `ind:knifeBlade` |
| `ind:scissorsCandidate` | `ind:scissorsBlade1` |
| `ind:scissorsCandidate` | `ind:scissorsBlade2` |
| `ind:testCandidate3` | `ind:testCandidate3Part1` |
| `ind:testCandidate3` | `ind:testCandidate3Part2` |
| `ind:testCandidate4` | `ind:testCandidate4Part1` |
| `ind:testCandidate4` | `ind:testCandidate4Part2` |

7 expected rows: one represented knife part and two each for scissors, test candidate 3, and test candidate 4.

These are represented part counts, not exact OWL cardinalities.

#### Static Demo 3.1

<figure>
  <img src="images/cq3.1.gif" alt="Animated SPARQL query 3.1 Static demo" />
  <figcaption>Static demo of Query 3.1.</figcaption>
</figure>

#### Query 3.2: Retrieve explicitly distinct part pairs

*Reasoning: Asserted RDF (STANDARD; no reasoner).*

```sparql
PREFIX af: <https://tw.rpi.edu/ontology-engineering/oe2026/physical-properties/>
PREFIX owl: <http://www.w3.org/2002/07/owl#>

SELECT ?candidate ?part1 ?part2
WHERE {
 ?part1 owl:differentFrom ?part2 .
 ?candidate af:hasPart ?part1 .
 ?candidate af:hasPart ?part2 .
}
ORDER BY ?candidate
```

#### Result 3.2: Expected query output

| Candidate | Part 1 | Part 2 |
| --- | --- | --- |
| `ind:scissorsCandidate` | `ind:scissorsBlade1` | `ind:scissorsBlade2` |
| `ind:testCandidate3` | `ind:testCandidate3Part1` | `ind:testCandidate3Part2` |
| `ind:testCandidate4` | `ind:testCandidate4Part1` | `ind:testCandidate4Part2` |

3 expected rows: one pair each for scissors, test candidate 3, and test candidate 4.

The query checks explicit `owl:differentFrom` assertions. It is intentionally run without HermiT, since the corresponding inferred query was reported as slow.

#### Static Demo 3.2

<figure>
  <img src="images/cq3.2.gif" alt="Animated SPARQL query 3.2 Static demo" />
  <figcaption>Static demo of Query 3.2.</figcaption>
</figure>

#### Query 3.3: Retrieve interactions between represented parts

*Reasoning: Asserted RDF or OWL entailment (STANDARD or SNAP with HermiT).*

```sparql
PREFIX af: <https://tw.rpi.edu/ontology-engineering/oe2026/physical-properties/>
PREFIX ind: <https://tw.rpi.edu/ontology-engineering/oe2026/physical-properties/individuals/>
PREFIX owl: <http://www.w3.org/2002/07/owl#>

SELECT DISTINCT ?candidate ?part1 ?part2
WHERE {
 ?candidate af:hasPart ?part1 .
 ?candidate af:hasPart ?part2 .
 ?part1 af:interactsWith ?part2 .
 FILTER (?candidate = ind:knifeCandidate || ?candidate = ind:scissorsCandidate || ?candidate = ind:testCandidate3 || ?candidate = ind:testCandidate4)
}
ORDER BY ?candidate ?part1 ?part2
```

#### Result 3.3: Expected query output

<!-- | Candidate | Part 1 | Part 2 |
| --- | --- | --- |
| `ind:scissorsCandidate` | `ind:scissorsBlade1` | `ind:scissorsBlade2` |
| `ind:scissorsCandidate` | `ind:scissorsBlade2` | `ind:scissorsBlade1` |
| `ind:testCandidate4` | `ind:testCandidate4Part1` | `ind:testCandidate4Part2` |
| `ind:testCandidate4` | `ind:testCandidate4Part2` | `ind:testCandidate4Part1` | -->

<table>
  <thead>
    <tr>
      <th scope="col">Candidate</th>
      <th scope="col">Part 1</th>
      <th scope="col">Part 2</th>
      <th scope="col">STANDARD</th>
      <th scope="col">SNAP</th>
    </tr>
  </thead>
  <tbody>
    <tr style="background-color: #e6f1ff;">
      <td><code>ind:scissorsCandidate</code></td>
      <td><code>ind:scissorsBlade1</code></td>
      <td><code>ind:scissorsBlade2</code></td>
      <td>&#10003;</td>
      <td>&#10003;</td>
    </tr>
    <tr style="background-color: #e6f1ff;">
      <td><code>ind:scissorsCandidate</code></td>
      <td><code>ind:scissorsBlade2</code></td>
      <td><code>ind:scissorsBlade1</code></td>
      <td>&#10003;</td>
      <td>&#10003;</td>
    </tr>
    <tr style="background-color: #e6f1ff;">
      <td><code>ind:testCandidate4</code></td>
      <td><code>ind:testCandidate4Part1</code></td>
      <td><code>ind:testCandidate4Part2</code></td>
      <td>&#10003;</td>
      <td>&#10003;</td>
    </tr>
    <tr style="background-color: #e8f7eb;">
      <td><code>ind:testCandidate4</code></td>
      <td><code>ind:testCandidate4Part2</code></td>
      <td><code>ind:testCandidate4Part1</code></td>
      <td>—</td>
      <td>&#10003;</td>
    </tr>
  </tbody>
</table>

3 expected asserted rows; 4 with reasoning.

The additional inferred row reverses the interaction between the parts of test candidate 4. No interaction row for test candidate 3 does not prove noninteraction.

#### Static Demo 3.3

<figure>
  <img src="images/cq3.3.gif" alt="Animated SPARQL query 3.3 Static demo" />
  <figcaption>Static demo of Query 3.3.</figcaption>
</figure>

#### Query 3.4: Retrieve structural classifications of candidate objects

*Reasoning: OWL DL entailment (SNAP with HermiT); cached assertions also visible in STANDARD.*

```sparql
PREFIX af: <https://tw.rpi.edu/ontology-engineering/oe2026/physical-properties/>
PREFIX ind: <https://tw.rpi.edu/ontology-engineering/oe2026/physical-properties/individuals/>
PREFIX owl: <http://www.w3.org/2002/07/owl#>

SELECT DISTINCT ?candidate ?structureClass
WHERE {
 ?candidate a ?structureClass .
 FILTER (?structureClass = af:MultiPartObject || ?structureClass = af:InteractingPartObject)
 FILTER (?candidate = ind:knifeCandidate || ?candidate = ind:scissorsCandidate || ?candidate = ind:testCandidate3 || ?candidate = ind:testCandidate4)
}
ORDER BY ?candidate ?structureClass
```

#### Result 3.4: Expected query output

<!-- | Candidate | Structure class |
| --- | --- |
| `ind:scissorsCandidate` | `af:MultiPartObject` |
| `ind:scissorsCandidate` | `af:InteractingPartObject` |
| `ind:testCandidate3` | `af:MultiPartObject` |
| `ind:testCandidate4` | `af:MultiPartObject` |
| `ind:testCandidate4` | `af:InteractingPartObject` | -->

<table>
  <thead>
    <tr>
      <th scope="col">Candidate</th>
      <th scope="col">Structural class</th>
      <th scope="col">STANDARD</th>
      <th scope="col">SNAP</th>
    </tr>
  </thead>
  <tbody>
    <tr style="background-color: #e6f1ff;">
      <td><code>ind:scissorsCandidate</code></td>
      <td><code>af:MultiPartObject</code></td>
      <td>&#10003;</td>
      <td>&#10003;</td>
    </tr>
    <tr style="background-color: #e6f1ff;">
      <td><code>ind:scissorsCandidate</code></td>
      <td><code>af:InteractingPartObject</code></td>
      <td>&#10003;</td>
      <td>&#10003;</td>
    </tr>
    <tr style="background-color: #e8f7eb;">
      <td><code>ind:testCandidate3</code></td>
      <td><code>af:MultiPartObject</code></td>
      <td>—</td>
      <td>&#10003;</td>
    </tr>
    <tr style="background-color: #e8f7eb;">
      <td><code>ind:testCandidate4</code></td>
      <td><code>af:MultiPartObject</code></td>
      <td>—</td>
      <td>&#10003;</td>
    </tr>
    <tr style="background-color: #e8f7eb;">
      <td><code>ind:testCandidate4</code></td>
      <td><code>af:InteractingPartObject</code></td>
      <td>—</td>
      <td>&#10003;</td>
    </tr>
  </tbody>
</table>

2 expected asserted rows; 5 with reasoning.

Scissors have two cached structural classifications. Inference adds `MultiPartObject` for test candidate 3 and both structural types for test candidate 4. The absence of a knife result does not establish nonmembership.

#### Static Demo 3.4

<figure>
  <img src="images/cq3.4.gif" alt="Animated SPARQL query 3.4 Static demo" />
  <figcaption>Static demo of Query 3.4.</figcaption>
</figure>

#### Query 3.5: Retrieve inverse part-of relationships

*Reasoning: OWL DL entailment (SNAP with HermiT).*

```sparql
PREFIX af: <https://tw.rpi.edu/ontology-engineering/oe2026/physical-properties/>
PREFIX ind: <https://tw.rpi.edu/ontology-engineering/oe2026/physical-properties/individuals/>
PREFIX owl: <http://www.w3.org/2002/07/owl#>

SELECT ?candidate ?part
WHERE {
 ?candidate af:hasPart ?part .
 ?part af:isPartOf ?candidate .
 FILTER (?candidate = ind:knifeCandidate || ?candidate = ind:scissorsCandidate || ?candidate = ind:testCandidate3 || ?candidate = ind:testCandidate4)
}
ORDER BY ?candidate ?part
```

#### Result 3.5: Expected query output

<!-- | Candidate | Part (inferred `isPartOf`) |
| --- | --- |
| `ind:knifeCandidate` | `ind:knifeBlade` |
| `ind:scissorsCandidate` | `ind:scissorsBlade1` |
| `ind:scissorsCandidate` | `ind:scissorsBlade2` |
| `ind:testCandidate3` | `ind:testCandidate3Part1` |
| `ind:testCandidate3` | `ind:testCandidate3Part2` |
| `ind:testCandidate4` | `ind:testCandidate4Part1` |
| `ind:testCandidate4` | `ind:testCandidate4Part2` | -->

<table>
  <thead>
    <tr>
      <th scope="col">Candidate</th>
      <th scope="col">Part</th>
      <th scope="col">STANDARD</th>
      <th scope="col">SNAP</th>
    </tr>
  </thead>
  <tbody>
    <tr style="background-color: #e8f7eb;">
      <td><code>ind:knifeCandidate</code></td>
      <td><code>ind:knifeBlade</code></td>
      <td>—</td>
      <td>&#10003;</td>
    </tr>
    <tr style="background-color: #e8f7eb;">
      <td><code>ind:scissorsCandidate</code></td>
      <td><code>ind:scissorsBlade1</code></td>
      <td>—</td>
      <td>&#10003;</td>
    </tr>
    <tr style="background-color: #e8f7eb;">
      <td><code>ind:scissorsCandidate</code></td>
      <td><code>ind:scissorsBlade2</code></td>
      <td>—</td>
      <td>&#10003;</td>
    </tr>
    <tr style="background-color: #e8f7eb;">
      <td><code>ind:testCandidate3</code></td>
      <td><code>ind:testCandidate3Part1</code></td>
      <td>—</td>
      <td>&#10003;</td>
    </tr>
    <tr style="background-color: #e8f7eb;">
      <td><code>ind:testCandidate3</code></td>
      <td><code>ind:testCandidate3Part2</code></td>
      <td>—</td>
      <td>&#10003;</td>
    </tr>
    <tr style="background-color: #e8f7eb;">
      <td><code>ind:testCandidate4</code></td>
      <td><code>ind:testCandidate4Part1</code></td>
      <td>—</td>
      <td>&#10003;</td>
    </tr>
    <tr style="background-color: #e8f7eb;">
      <td><code>ind:testCandidate4</code></td>
      <td><code>ind:testCandidate4Part2</code></td>
      <td>—</td>
      <td>&#10003;</td>
    </tr>
  </tbody>
</table>

7 expected inferred rows; no asserted-only rows.

Each represented `af:hasPart` link produces its corresponding `af:isPartOf` inverse.

#### Static Demo 3.5

<figure>
  <img src="images/cq3.5.gif" alt="Animated SPARQL query 3.5 Static demo" />
  <figcaption>Static demo of Query 3.5.</figcaption>
</figure>

#### Query 3.6: Retrieve knife/scissors satisfied requirements and judgments

*Reasoning: OWL DL / SWRL inference (SNAP with HermiT); cached assertions visible in STANDARD.*

```sparql
PREFIX af: <https://tw.rpi.edu/ontology-engineering/oe2026/physical-properties/>
PREFIX ind: <https://tw.rpi.edu/ontology-engineering/oe2026/physical-properties/individuals/>
PREFIX owl: <http://www.w3.org/2002/07/owl#>

SELECT ?candidate ?assessment ?requirement ?judgment
WHERE {
 ?assessment a af:Assessment .
 ?assessment af:hasCandidate ?candidate .
 ?assessment af:hasTarget ind:carrotTarget .
 ?assessment af:hasAction af:cut .
 ?assessment af:satisfiesRequirement ?requirement .
 ?assessment af:hasJudgment ?judgment .
 FILTER (?candidate = ind:knifeCandidate || ?candidate = ind:scissorsCandidate)
}
ORDER BY ?candidate ?requirement
```

#### Result 3.6: Expected query output

| Candidate | Assessment | Satisfied requirement | Judgment |
| --- | --- | --- | --- |
| `ind:knifeCandidate` | `ind:knifeCarrotCutAssessment` | `af:cutEdgeThicknessRequirement` | `ind:feasibleJudgment` |
| `ind:knifeCandidate` | `ind:knifeCarrotCutAssessment` | `af:cutRigidityRequirement` | `ind:feasibleJudgment` |
| `ind:scissorsCandidate` | `ind:scissorsCarrotCutAssessment` | `af:cutEdgeThicknessRequirement` | `ind:feasibleJudgment` |
| `ind:scissorsCandidate` | `ind:scissorsCarrotCutAssessment` | `af:cutRigidityRequirement` | `ind:feasibleJudgment` |

4 expected rows in either view of the supplied RDF.

Knife and scissors each satisfy the edge-thickness and rigidity requirements, with `ind:feasibleJudgment`. The Individuals file stores these conclusions as cached assertions.

#### Static Demo 3.6

<figure>
  <img src="images/cq3.6.gif" alt="Animated SPARQL query 3.6 Static demo" />
  <figcaption>Static demo of Query 3.6.</figcaption>
</figure>

#### Query 3.7: Compare blade feature levels against target-dependent CUT mappings

*Reasoning: Asserted RDF (STANDARD; no reasoner).*

```sparql
PREFIX af: <https://tw.rpi.edu/ontology-engineering/oe2026/physical-properties/>
PREFIX ind: <https://tw.rpi.edu/ontology-engineering/oe2026/physical-properties/individuals/>
PREFIX owl: <http://www.w3.org/2002/07/owl#>

SELECT ?candidate ?part ?requirement ?feature ?requiredLevel ?partLevel
WHERE {
 ?assessment af:hasCandidate ?candidate .
 ?assessment af:hasTarget ind:carrotTarget .
 ?assessment af:hasAction af:cut .
 af:cut af:hasRequirement ?requirement .
 ind:carrotTarget af:hasFeatureValue ?targetValue .
 ?targetValue af:hasFeatureType ?targetFeature .
 ?targetValue af:hasLevel ?targetLevel .
 ?mapping a af:RequirementMapping .
 ?mapping af:affectsRequirement ?requirement .
 ?mapping af:usesTargetFeatureType ?targetFeature .
 ?mapping af:usesTargetLevel ?targetLevel .
 ?mapping af:specifiesRequiredLevel ?requiredLevel .
 ?requirement af:concernsFeature ?feature .
 ?candidate af:hasPart ?part .
 ?part af:hasFeatureValue ?partValue .
 ?partValue af:hasFeatureType ?feature .
 ?partValue af:hasLevel ?partLevel .
 FILTER (?partLevel = ?requiredLevel)
 FILTER (?candidate = ind:knifeCandidate || ?candidate = ind:scissorsCandidate)
}
ORDER BY ?candidate ?part ?requirement
```

#### Result 3.7: Expected query output

| Candidate | Part | Requirement | Feature | Required level | Part level |
| --- | --- | --- | --- | --- | --- |
| `ind:knifeCandidate` | `ind:knifeBlade` | `af:cutEdgeThicknessRequirement` | `af:edgeThickness` | `af:low` | `af:low` |
| `ind:knifeCandidate` | `ind:knifeBlade` | `af:cutRigidityRequirement` | `af:rigidity` | `af:high` | `af:high` |
| `ind:scissorsCandidate` | `ind:scissorsBlade1` | `af:cutEdgeThicknessRequirement` | `af:edgeThickness` | `af:low` | `af:low` |
| `ind:scissorsCandidate` | `ind:scissorsBlade1` | `af:cutRigidityRequirement` | `af:rigidity` | `af:high` | `af:high` |
| `ind:scissorsCandidate` | `ind:scissorsBlade2` | `af:cutEdgeThicknessRequirement` | `af:edgeThickness` | `af:low` | `af:low` |
| `ind:scissorsCandidate` | `ind:scissorsBlade2` | `af:cutRigidityRequirement` | `af:rigidity` | `af:high` | `af:high` |

6 expected rows: two feature matches for the knife blade and two for each scissors blade.

This supplies part-level matching evidence, not a feasibility inference by itself.

#### Static Demo 3.7

<figure>
  <img src="images/cq3.7.gif" alt="Animated SPARQL query 3.7 Static demo" />
  <figcaption>Static demo of Query 3.7.</figcaption>
</figure>

### CQ4: Why is the rigid plastic card returned as a qualifying candidate for cutting the carrot while the kitchen sponge is excluded?

The card satisfies both modeled requirements (rigidity high, edge thickness low); the sponge has known but conflicting values (rigidity low, edge thickness high).

#### Query 4.1: Compare inferred judgments and feature-level evidence for card versus sponge

*Reasoning: OWL 2 DL / SWRL inference (SNAP with HermiT).*

```sparql
PREFIX af: <https://tw.rpi.edu/ontology-engineering/oe2026/physical-properties/>
PREFIX ind: <https://tw.rpi.edu/ontology-engineering/oe2026/physical-properties/individuals/>

SELECT ?candidate ?judgment ?satisfied ?conflicting ?feature ?requiredLevel ?candidateLevel
WHERE {
  ?assessment af:hasTarget ind:carrotTarget .
  ?assessment af:hasCandidate ?candidate .
  ?assessment af:hasJudgment ?judgment .
  { ?assessment af:satisfiesRequirement ?satisfied .
    ?satisfied af:concernsFeature ?feature .
    ?mapping af:affectsRequirement ?satisfied . }
  UNION
  { ?assessment af:conflictsWithRequirement ?conflicting .
    ?conflicting af:concernsFeature ?feature .
    ?mapping af:affectsRequirement ?conflicting . }
  ?mapping af:specifiesRequiredLevel ?requiredLevel .
  ?candidate af:hasFeatureValue ?candidateValue .
  ?candidateValue af:hasFeatureType ?feature .
  ?candidateValue af:hasLevel ?candidateLevel .
  FILTER (?candidate = ind:cardCandidate || ?candidate = ind:spongeCandidate)
}
ORDER BY ?candidate ?feature
```

#### Result 4.1: Expected query output

| Candidate | Judgment | Satisfied | Conflicting | Feature | Required level | Candidate level |
| --- | --- | --- | --- | --- | --- | --- |
| `ind:cardCandidate` | `ind:feasibleJudgment` | `af:cutEdgeThicknessRequirement` | — | `af:edgeThickness` | `af:low` | `af:low` |
| `ind:cardCandidate` | `ind:feasibleJudgment` | `af:cutRigidityRequirement` | — | `af:rigidity` | `af:high` | `af:high` |
| `ind:spongeCandidate` | `ind:infeasibleJudgment` | — | `af:cutEdgeThicknessRequirement` | `af:edgeThickness` | `af:low` | `af:high` |
| `ind:spongeCandidate` | `ind:infeasibleJudgment` | — | `af:cutRigidityRequirement` | `af:rigidity` | `af:high` | `af:low` |

4 expected rows: two satisfied requirements for the card and two conflicting requirements for the sponge.

The card is feasible; the sponge is infeasible rather than unresolved. The asserted-only tab returns no rows.

#### Static Demo 4.1

<figure>
  <img src="images/cq4.gif" alt="Animated SPARQL query 4.1 Static demo" />
  <figcaption>Static demo of Query 4.1.</figcaption>
</figure>

### CQ5: If a candidate’s rigidity is known but its edge thickness is not represented, can the system decide whether it can cut the carrot, and what information is missing?

The rigidity requirement is satisfied, but the missing edge thickness prevents a definitive feasible/infeasible classification. The spatula and neutral-name test candidate C demonstrate this insufficient-information case.

#### Query 5.1: Identify assessments with unresolved requirements and missing features

*Reasoning: OWL 2 DL / SWRL inference (SNAP with HermiT).*

```sparql
PREFIX af: <https://tw.rpi.edu/ontology-engineering/oe2026/physical-properties/>
PREFIX ind: <https://tw.rpi.edu/ontology-engineering/oe2026/physical-properties/individuals/>

SELECT ?candidate ?judgment ?satisfied ?unresolved ?missingFeature
WHERE {
  ?assessment af:hasTarget ind:carrotTarget .
  ?assessment af:hasCandidate ?candidate .
  ?assessment af:hasJudgment ?judgment .
  ?assessment af:hasUnresolvedRequirement ?unresolved .
  ?unresolved af:concernsFeature ?missingFeature .
  ?assessment af:satisfiesRequirement ?satisfied .
}
ORDER BY ?candidate
```

#### Result 5.1: Expected query output

| Candidate | Judgment | Satisfied | Unresolved | Missing feature |
| --- | --- | --- | --- | --- |
| `ind:spatulaCandidate` | `ind:insufficientInformationJudgment` | `af:cutRigidityRequirement` | `af:cutEdgeThicknessRequirement` | `af:edgeThickness` |
| `ind:testCandidateC` | `ind:insufficientInformationJudgment` | `af:cutRigidityRequirement` | `af:cutEdgeThicknessRequirement` | `af:edgeThickness` |

2 expected rows: the spatula and test candidate C.

Both have `ind:insufficientInformationJudgment`, satisfy the rigidity requirement, and have an unresolved edge-thickness requirement. The asserted-only tab returns no rows.

#### Static Demo 5.1

<figure>
  <img src="images/cq5.gif" alt="Animated SPARQL query 5.1 Static demo" />
  <figcaption>Static demo of Query 5.1.</figcaption>
</figure>

### CQ6: What feature levels must a candidate have to cut a target with high hardness?

The asserted target-dependent requirement mappings specify low edge thickness and high rigidity, independently of any particular candidate.

#### Query 6.1: Retrieve features and levels required by CUT for a high-hardness target

*Reasoning: Asserted RDF (STANDARD; no reasoner).*

```sparql
PREFIX af: <https://tw.rpi.edu/ontology-engineering/oe2026/physical-properties/>

SELECT ?requirement ?feature ?requiredLevel ?mapping
WHERE {
  af:cut af:hasRequirement ?requirement .
  ?requirement af:concernsFeature ?feature .
  ?mapping af:affectsRequirement ?requirement .
  ?mapping af:usesTargetFeatureType af:hardness .
  ?mapping af:usesTargetLevel af:high .
  ?mapping af:specifiesRequiredLevel ?requiredLevel .
}
ORDER BY ?requirement
```

#### Result 6.1: Expected query output

| Requirement | Feature | Required level | Mapping |
| --- | --- | --- | --- |
| `af:cutEdgeThicknessRequirement` | `af:edgeThickness` | `af:low` | `af:cutEdgeThicknessMapping` |
| `af:cutRigidityRequirement` | `af:rigidity` | `af:high` | `af:cutRigidityMapping` |

2 expected rows: low edge thickness and high rigidity, with their respective requirement mappings.

SNAP with HermiT returns the same two rows.

#### Static Demo 6.1

<figure>
  <img src="images/cq6.1.gif" alt="Animated SPARQL query 6.1 Static demo" />
  <figcaption>Static demo of Query 6.1.</figcaption>
</figure>

#### Query 6.2: Retrieve the inferred high-hardness rigidity mapping classification

*Reasoning: OWL DL inference (SNAP with HermiT).*

```sparql
PREFIX af: <https://tw.rpi.edu/ontology-engineering/oe2026/physical-properties/>

SELECT ?mapping
WHERE {
  ?mapping a af:HighHardnessRigidityMapping .
}
ORDER BY ?mapping
```

#### Result 6.2: Expected query output

| Mapping |
| --- |
| `af:cutRigidityMapping` |

1 expected row: `af:cutRigidityMapping`.

The class membership in `af:HighHardnessRigidityMapping` follows from an equivalent-class axiom and is not asserted; the standard tab returns no rows.

#### Static Demo 6.2

<figure>
  <img src="images/cq6.2.gif" alt="Animated SPARQL query 6.2 Static demo" />
  <figcaption>Static demo of Query 6.2.</figcaption>
</figure>

