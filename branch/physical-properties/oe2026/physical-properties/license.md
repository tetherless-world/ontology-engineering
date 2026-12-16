---
layout: default
title: license
---

## License

The Physical Affordance Ontology, version 1.0, is licensed under the [Creative Commons Attribution 4.0 International License (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/), as declared in the ontology metadata.

**Copyright © 2026 Team Affordance contributors.**

Creators: Alex Clark, Hyejin Park, Liangliang Zhang, and Xiye Fan.

### Project Resources

| Resource | License |
| --- | --- |
| `TeamAffordance.rdf` — ontology classes, properties, axioms, rules, and reusable individuals | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| `TeamAffordance_Individuals.rdf` — modeled examples, assessments, and regression test individuals | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |

CC BY 4.0 permits sharing and adaptation, including commercial use, subject to appropriate attribution, a link to the license, and an indication of changes. The license applies to material that Team Affordance has the authority to license. Third-party materials and restricted research data retain their respective terms. Other project deliverables are not assigned a license by this page unless separately specified.

Suggested attribution: Alex Clark, Hyejin Park, Liangliang Zhang, and Xiye Fan, *Physical Affordance Ontology*, version 1.0, Team Affordance, 2026. [Ontology IRI](https://tw.rpi.edu/ontology-engineering/oe2026/physical-properties/). Licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

### Knowledge Bases, Repositories, and Other Data Sources

| Resource | License / Access Policy | Use in the Project |
| --- | --- | --- |
| [EPIC-KITCHENS-100](https://epic-kitchens.github.io/) ([annotations](https://github.com/epic-kitchens/epic-kitchens-100-annotations)) | [CC BY-NC 4.0](https://github.com/epic-kitchens/epic-kitchens-100-annotations/blob/master/license.txt); non-commercial use with attribution, a license link, and indication of changes. | Source kitchen-domain action vocabulary from which CUT was selected; not queried directly during ontology reasoning. |
| Derived Feasibility Scenario Annotations | Internal research resource, Hyejin Park / LACAI Lab. No public license; redistribution outside the project is not authorized at this stage. | Curated CUT-specific instance-level evidence for ontology development and evaluation. |
| Derived Counterfactual Contrast Annotations | Internal research resource, Hyejin Park / LACAI Lab. No public license; further sharing is subject to the research project's data-use policy. | Supporting evidence for identifying and refining relationships between physical properties and CUT requirements. |

The CC BY 4.0 declaration in the Individuals RDF does not grant access to the underlying internal research datasets. The RDF editorial annotations describe locally constructed test individuals, including controlled regression examples, rather than externally documented instances. Any material derived from restricted annotations must be cleared for public redistribution by the relevant rights holder.

### External Ontologies and Vocabularies

| Resource | License / Access Policy | Use in the Project |
| --- | --- | --- |
| [Princeton WordNet](https://wordnet.princeton.edu/) | [Princeton WordNet License](https://wordnet.princeton.edu/license-and-commercial-use); retain required copyright and license notices when reusing material. | Optional terminology normalization and sense distinction; not used to determine physical feasibility. |
| [Relations Ontology (RO)](https://obofoundry.org/ontology/ro.html) | [CC0 1.0](https://github.com/oborel/obo-relations/blob/master/LICENSE.txt), as documented in the use case. | Reference for relation semantics and part-whole modeling. Cite the source and retain original identifiers when directly reusing terms. |

The main ontology declares no `owl:imports`. The Individuals ontology imports only the main Physical Affordance Ontology. WordNet and RO are therefore documented as reference resources rather than imported ontology dependencies.

### Other Referenced Materials

The RDF annotations also cite Basic Formal Ontology (BFO), Phenotype and Trait Ontology (PATO), W3C SOSA/SSN, Cambridge Dictionary, OpenStax, NIST, ISO, ISTQB, MIT OpenCourseWare, and academic publications as terminology or definition sources. Such citations do not imply that the referenced works are distributed under the project license. Consult the original sources for their applicable rights and reuse conditions; preserve bibliographic citations, definition sources, and adaptation notes when reusing ontology content.

### Disclaimer

The ontology is provided as is, without warranties, subject to the terms of CC BY 4.0. Its feasibility judgments concern the represented physical properties and modeled CUT requirements; they do not establish real-world execution safety.
