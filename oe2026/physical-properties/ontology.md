---
layout: default
title: Concept Map and Ontology
---

[Conceptual model](#conceptual-model) · [Ontology versions](#ontologies)

## Conceptual Model

The current conceptual model comes from the final version.

<iframe src="files/TeamAffordance_ConceptualModel.pdf" style="width: 100%;height: 700px;border: none;"></iframe>

### Asserted Class Hierarchies
The ontology organizes its principal concepts into separate class hierarchies for physical entities, physical features, action requirements, and feasibility judgments. These hierarchies distinguish what is physically represented, what an action requires, and how an assessment outcome is expressed. Figures 1–4 document the explicitly asserted subclass relationships that establish this organization. Figure 1 illustrates two foundational hierarchies. PhysicalEntity represents the entities involved in an assessment and distinguishes WholeObject from ObjectPart, allowing complete objects and their constituent parts to be represented separately. FeasibilityJudgment organizes the three possible outcomes—Feasible, Infeasible, and InsufficientInformation—which distinguish satisfied CUT conditions, conflicting conditions, and cases in which the available information is insufficient to establish a judgment of feasibility or infeasibility. Figure 2 presents additional asserted subclass relationships supporting the assessment and requirement-mapping structures. TwoCUTRequirementsSatisfiedAssessment specializes Assessment to represent assessments meeting the modeled combination of CUT requirements. HighHardnessRigidityMapping specializes RequirementMapping to represent a particular relationship between target hardness and the rigidity level required of a candidate. These named classes provide more specific modeling structures within the broader assessment framework. Figure 3 illustrates the PhysicalFeature hierarchy, which organizes physical characteristics into categories such as geometric, mechanical, material, surface, and structural features. These categories include more specific characteristics used to describe candidate and target properties. Separating feature types from their values allows the ontology to represent physical evidence consistently across different entities without assuming properties from object names or conventional functions.

<figure>
  <a href="images/OE_10_physical_entity_judgement.png"><img src="images/OE_10_physical_entity_judgement.png" alt="PhysicalEntity subclasses WholeObject and ObjectPart, and FeasibilityJudgment outcome subclasses" style="width:100%;height:auto;background:white;"></a>
  <figcaption><strong>Figure 1. Physical Entity and Feasibility Judgment Hierarchies.</strong></figcaption>
</figure>

<figure>
  <a href="images/OE_10_asserted_class.png"><img src="images/OE_10_asserted_class.png" alt="Geometric and mechanical PhysicalFeature class hierarchy" style="width:150%;height:auto;background:white;"></a>
  <figcaption><strong>Figure 2. Additional Asserted Class Hierarchies.</strong></figcaption>
</figure>

<figure>
  <a href="images/OE_11_physical_feature_wSquare.png"><img src="images/OE_11_physical_feature_wSquare.png" alt="Material, surface, and structural PhysicalFeature class hierarchy" style="width:150%;height:auto;background:white;"></a>
  <figcaption><strong>Figure 3. Physical Feature Hierarchy.</strong></figcaption>
</figure>
<!-- <figure>
  <a href="images/OE_10_physical_feature.png"><img src="images/OE_10_physical_feature.png" alt="Material, surface, and structural PhysicalFeature class hierarchy" style="width:100%;height:auto;background:white;"></a>
  <figcaption><strong>Alternative Figure 3. Physical Feature Hierarchy.</strong></figcaption>
</figure> -->

<figure>
  <a href="images/OE_11_action_requirement_wSquare.png"><img src="images/OE_11_action_requirement_wSquare.png" alt="Geometric and mechanical ActionRequirement class hierarchy" style="width:100%;height:auto;background:white;"></a>
  <figcaption><strong>Figure 4. Action Requirement Heerarchy..</strong></figcaption>
</figure>
<!-- <figure>
  <a href="images/OE_10_action_requirement.png"><img src="images/OE_10_action_requirement.png" alt="Geometric and mechanical ActionRequirement class hierarchy" style="width:100%;height:auto;background:white;"></a>
  <figcaption><strong>Alternative Figure 4. Action Requirement Heerarchy..</strong></figcaption>
</figure> -->

### OWL-Defined Classification Pattern

In addition to asserted class hierarchies, the ontology uses OWL equivalent-class axioms to define structural classification patterns. These definitions allow class membership to be inferred from explicitly represented relationships and restrictions. For example, InteractingPart is defined as an ObjectPart that interacts with at least one other ObjectPart. An individual satisfying these conditions can therefore be classified as InteractingPart through OWL reasoning, without requiring that classification to be manually asserted. Figure 5 illustrates selected patterns for classifying complete objects according to their represented parts and structural relationships. PartBearingObject, SinglePartObject, MultiPartObject, InteractingPartObject, and PairedInteractingObject characterize different part configurations, while DescribedObject identifies whole objects with represented physical features or parts. These classifications provide a formal basis for distinguishing structural configurations, including those relevant to comparing alternative candidates for CUT.

<figure>
  <a href="images/OE_13_OWL_DL.png"><img src="images/OE_13_OWL_DL.png" alt="Material, surface, and structural ActionRequirement class hierarchy" style="width:100%;height:auto;background:white;"></a>
  <figcaption><strong>Figure 5. Selected OWL-Defined Classification Patterns.</strong></figcaption>
</figure>

### Property-Grounded CUT Assessment Model

The central assessment model connects an Assessment to a candidate, target, action, and feasibility judgment through hasCandidate, hasTarget, hasAction, and hasJudgment. Candidates and targets are represented as PhysicalEntity instances, with their roles determined by their relationships to an assessment rather than by separate object categories. Physical characteristics are described through FeatureValue, which connects a PhysicalFeature to a categorical FeatureLevel. An entity is connected to its feature values through hasFeatureValue, while hasFeatureType and hasLevel identify the represented characteristic and its level. This structure keeps physical evidence explicitly represented and independent of object identity. Action requirements are represented separately from physical feature descriptions. An Action connects to its ActionRequirement instances through hasRequirement, and concernsFeature identifies the physical characteristic relevant to each requirement. RequirementMapping connects target conditions to corresponding action requirements through affectsRequirement, usesTargetFeatureType, usesTargetLevel, and specifiesRequiredLevel. This structure allows the model to represent how target characteristics influence the feature levels required of a candidate, rather than applying a fixed feasibility judgment based only on the candidate itself. The ontology distinguishes requirement satisfaction, conflict, and unresolved information through satisfiesRequirement, conflictsWithRequirement, and hasUnresolvedRequirement. The hasUnspecifiedFeatureType property explicitly identifies a physical feature type whose value is unspecified for an entity. When the corresponding information is needed for an assessment, hasUnresolvedRequirement can connect that Assessment to the unresolved ActionRequirement. These three requirement-evaluation properties have Assessment as their domain and ActionRequirement as their range and are declared mutually disjoint. This distinction is important under the open-world assumption: the absence of a feature assertion does not automatically establish that the feature is incompatible with an action requirement. Figure 6 provides an overview of these core relationships. It shows how the candidate, target, and action are connected through an Assessment, how physical features and categorical levels are represented, and how target-dependent requirement mappings contribute to evaluation. It also includes part–whole relationships and the three requirement-evaluation properties, connecting the physical description of a configuration to its assessment structure.

<figure>
  <a href="images/OE_11_object_property_relation.png"><img src="images/OE_11_object_property_relation.png" alt="Object-property relationships linking assessments, candidates, targets, actions, feature values, and requirement mappings" style="width:100%;height:auto;background:white;"></a>
  <figcaption><strong>Figure 6. Object-Property Relationships Supporting Property-Grounded CUT Assessment.</strong></figcaption>
</figure>

Some CUT configurations depend not only on whole-object characteristics but also on the physical features and relationships of their constituent parts. The ontology represents part–whole relationships through hasPart and isPartOf, and interactions between parts through interactsWith, as illustrated in Figure 6. Because ObjectPart is a subclass of PhysicalEntity, individual parts can also possess their own FeatureValue descriptions. This allows an assessment to consider physical characteristics associated with relevant working parts rather than relying exclusively on whole-object descriptions. The OWL-defined classifications in Figure 5 further characterize structural arrangements, including objects with multiple parts and interacting components. These representations support comparisons such as knife and scissors configurations, in which the relevant cutting evidence may be associated with individual blades and their structural relationships. Object identities are retained as references for organizing candidate, target, and assessment information, but feasibility reasoning depends on the explicitly represented physical features, part structures, and requirement relationships. The resulting structural classifications support CUT assessment without assuming that an object's conventional function determines its feasibility.

### Earlier Conceptual Model
- [Final Version conceptual model](files/TeamAffordance_ConceptualModel.pdf)
- [Assignment 12 conceptual model](files/OE_12_TeamAffordance_ConceptualModel.pdf)
- [Assignment 11 conceptual model](files/OE_11_TeamAffordance_ConceptualModel.pdf)
- [Assignment 10 conceptual model](files/OE_10_TeamAffordance_ConceptualModel.pdf)
- [Assignment 9 conceptual model](files/OE_9_TeamAffordance_ConceptualModel.pdf)
- [Assignment 8 conceptual model](files/OE_8_TeamAffordance_ConceptualModel.pdf)
- [Assignment 5 conceptual model](files/OE_5_TeamAffordance_ConceptualModel.pdf)

## Ontologies

Versions are listed with the most recent team ontology first. The Assignment 9 files were retrieved from Google Drive on October 30, 2026; their original ontology contents are preserved.

| Version | Files |
| --- | --- |
| Final Version | [Ontology RDF](files/TeamAffordance.rdf) · [CQ individuals RDF](files/TeamAffordance_Individuals.rdf) |

| Assignment 12 | [Ontology RDF](files/OE_12_TeamAffordance.rdf) · [CQ individuals RDF](files/OE_12_TeamAffordance_Individuals.rdf) |

| Assignment 11 | [Ontology RDF](files/OE_11_TeamAffordance.rdf) · [CQ individuals RDF](files/OE_11_TeamAffordance_Individuals.rdf) |

| Assignment 10 | [Ontology RDF](files/OE_10_TeamAffordance.rdf) · [CQ individuals RDF](files/OE_10_TeamAffordance_Individuals.rdf) |

| Assignment 9 | [Ontology RDF](files/OE_9_TeamAffordance.rdf) · [CQ individuals RDF](files/OE_9_TeamAffordance_Individuals.rdf) |

| Assignment 8 — ready to use verison | [Ontology RDF](files/OE_8_TeamAffordance.rdf) · [CQ individuals RDF](files/OE_8_TeamAffordance_Individuals.rdf) |

| Assignment 8 — supportive individuals ontology | [Download RDF](files/OE_8_TeamAffordance_Individuals_LiangliangZhang.rdf) |

| Assignment 8 — early stage - full team merged | [Download RDF](files/OE_8_TeamAffordance_HP_XF_Alex_LZ_merged_full.rdf) |

| Assignment 6 | [Download RDF](files/OE_6_TeamAffordance.rdf) |

| Preliminary repository ontology | [Download RDF](physical-properties.rdf) |

## Imported Ontologies and Namespace Prefixes

### Ontology Imports

The project separates the ontology schema (TBox) from its individual assertions (ABox), supporting modularity, reusability, and long-term maintenance.

| Ontology | File | Purpose |
| --- | --- | --- |
| Team Affordance Ontology (TBox) | `TeamAffordance.rdf` | Defines classes, properties, axioms, and reasoning rules for physical affordances and action feasibility. |
| Team Affordance Individuals (ABox) | `TeamAffordance_Individuals.rdf` | Imports the core ontology and provides individuals and assertions for evaluating the competency questions. |

### Namespace Prefixes

| Prefix | Namespace IRI | Description |
| --- | --- | --- |
| `af:` | `https://tw.rpi.edu/ontology-engineering/oe2026/physical-properties/` | Team Affordance Ontology |
| `rdf:` | `http://www.w3.org/1999/02/22-rdf-syntax-ns#` | Resource Description Framework |
| `rdfs:` | `http://www.w3.org/2000/01/rdf-schema#` | RDF Schema |
| `owl:` | `http://www.w3.org/2002/07/owl#` | Web Ontology Language |
| `xsd:` | `http://www.w3.org/2001/XMLSchema#` | XML Schema Datatypes |
| `swrl:` | `http://www.w3.org/2003/11/swrl#` | Semantic Web Rule Language |
| `swrlb:` | `http://www.w3.org/2003/11/swrlb#` | SWRL Built-ins |
