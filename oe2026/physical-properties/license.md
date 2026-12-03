---
layout: default
title: license
---

---
layout: default
title: license
---

## License

This page describes the licenses and access conditions for resources associated with the **Team Affordance** project, *Reasoning About Action Feasibility from Physical Properties*. **Not all resources are covered by the same license.** The project license does not override the rights or restrictions of external datasets, vocabularies, ontologies, or internal research annotations.

### Project-authored materials

Unless otherwise noted, original project materials that the Team Affordance contributors are authorized to release—including the project-authored ontology, reasoning rules, SPARQL queries, and website documentation—are provided under the **Apache License, Version 2.0 (Apache-2.0)**. This statement does not grant rights to any third-party content or restricted research data incorporated into or referenced by those materials.

```text
Copyright 2026 Team Affordance contributors

Licensed under the Apache License, Version 2.0 (the "License");
you may not use this file except in compliance with the License.
You may obtain a copy of the License at

    https://www.apache.org/licenses/LICENSE-2.0

Unless required by applicable law or agreed to in writing, software
and other licensed materials distributed under the License are
provided on an "AS IS" BASIS, WITHOUT WARRANTIES OR CONDITIONS OF
ANY KIND, either express or implied. See the License for the
specific language governing permissions and limitations under the
License.
```

### External datasets and reference resources

The following resources are identified in **Section VIII (Resources)** of the project use case. They retain their own license terms, regardless of the license applied to original project materials.

| Resource | Use in this project | License and access conditions |
| --- | --- | --- |
| **[EPIC-KITCHENS-100](https://epic-kitchens.github.io/)** | Source of the kitchen-action vocabulary from which **CUT** was selected; not directly queried to infer physical feasibility. | **[Creative Commons Attribution-NonCommercial 4.0 International (CC BY-NC 4.0)](https://creativecommons.org/licenses/by-nc/4.0/)**. Reuse of licensed dataset material requires appropriate attribution, a link to the license, and an indication of changes; commercial use is not permitted under this license. See the [annotation repository](https://github.com/epic-kitchens/epic-kitchens-100-annotations) and its [license notice](https://github.com/epic-kitchens/epic-kitchens-100-annotations/blob/master/license.txt). |
| **[Princeton WordNet](https://wordnet.princeton.edu/)** | Optional resource for normalizing action and object terminology and distinguishing word senses; not used to determine physical feasibility. | **[Princeton WordNet License](https://wordnet.princeton.edu/license-and-commercial-use)**. Use, modification, and distribution are permitted without a fee, subject to preservation of the applicable copyright notice, license statements, and disclaimer when distributing WordNet material. |
| **[OBO Relations Ontology (RO)](https://obofoundry.org/ontology/ro.html)** | Optional reference when considering reuse of standardized relations, including part-whole relations; its inclusion here does not imply that RO has been imported into the ontology. | **[CC0 1.0 Universal](https://creativecommons.org/publicdomain/zero/1.0/)**. The resource is available for reuse and adaptation. When reusing RO terms, retain their original identifiers and cite the source to preserve semantic provenance. See the [RO repository](https://github.com/oborel/obo-relations) and its [license file](https://github.com/oborel/obo-relations/blob/master/LICENSE.txt). |

### Internal research resources — not publicly licensed

The following LACAI Lab resources are described in the use case but **have not been assigned a public license**. They must not be treated as Apache-licensed project materials.

| Resource | Owner / role | Access and redistribution |
| --- | --- | --- |
| **Derived Feasibility Scenario Annotations** | Hyejin Park / LACAI Lab. Curated feasible and infeasible **CUT** examples containing objects, parts, physical properties, target contexts, and feasibility outcomes. | Internal research resource. A CUT-specific subset may be shared with the course team for ontology development and evaluation. **Redistribution outside the project is not authorized at this stage.** |
| **Derived Counterfactual Contrast Annotations** | Hyejin Park / LACAI Lab. Contrastive examples showing how changes to object properties or parts affect CUT feasibility; used as supporting evidence for refining property–requirement relationships. | Internal research resource. Limited CUT-specific examples may be shared with the course team. **Further sharing requires authorization under the research project's data-use policy.** |

### Attribution, provenance, and redistribution

- **Keep licenses separate.** Apache-2.0 applies only to eligible project-authored materials; it does not relicense EPIC-KITCHENS-100, WordNet, RO, or LACAI Lab's internal annotations.
- **Preserve attribution and provenance.** When redistributing third-party material, follow its original terms, retain relevant notices and identifiers, and document modifications where required.
- **Review data-derived examples before publication.** Ontology individuals, example assertions, or other artifacts that incorporate information from the internal annotation datasets may require the data owner's approval before public release, even if the ontology schema and code are openly licensed.
- **Distinguish reference from inclusion.** Citing an external resource does not mean that its underlying data or ontology has been copied into this project or granted a new license.

For descriptions of these resources and their roles in the project, consult **Section VIII — Resources** of - [Current Use Case](files/OE_12_TeamAffordance_UseCase.pdf)


<!-- ## License

We release all resources on this website under the Apache 2 Open Software license

<code>
  Copyright 2020 Study Cohort Ontology Team

Licensed under the Apache License, Version 2.0 (the "License");
you may not use this file except in compliance with the License.
You may obtain a copy of the License at

    http://www.apache.org/licenses/LICENSE-2.0

Unless required by applicable law or agreed to in writing, software
distributed under the License is distributed on an "AS IS" BASIS,
WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
See the License for the specific language governing permissions and
limitations under the License.
  </code>

<iframe src="files/License.pdf" style="width: 100%;height: 700px;border: none;"></iframe> -->
