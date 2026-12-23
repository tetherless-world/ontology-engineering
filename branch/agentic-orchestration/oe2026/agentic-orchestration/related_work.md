---
layout: default
title: related work
---

[Agentic AI ontologies](#ontologies-and-knowledge-graphs-for-agentic-ai) |
[Semantic layers](#semantic-layers-and-ontology-driven-agents) |
[Tools, skills and planning](#agent-tools-skills-and-planning) |
[Reused ontologies](#reused-ontologies-and-modeling-references) |
[Methods and tools](#ontology-engineering-methods-and-tools)

## Related Work and References

These are the references of our [paper](publications.html) and of our [use case](usecase.html) (Section IX),
grouped by topic. The number in brackets before each reference is its number in the paper; references marked
*(use case)* are cited only in the use case. When a definition in the ontology comes from one of them, the ontology
cites it with `dct:source`, and the [terminology list](termlist.html) gives the sources of every term.

### Ontologies and knowledge graphs for agentic AI

- **[1]** I. O. Mulang', J. Thaller, T. Trivedi, L. Heling, and F. Sasaki, "Representing agentic tools in knowledge
  graphs for structure-aware tool discovery under tool overload," in Proc. 2nd Workshop on Knowledge Graphs and Agentic
  Systems Interplay (NORA 2026), co-located with IJCAI-ECAI 2026, Bremen, Germany, 2026. [Online]. Available:
  <https://openreview.net/forum?id=7MVoH9Y3mi>
- **[2]** A. Ekelhart, K. Kurniawan, F. J. Ekaputra, and E. Kiesling, "AgentO: An ontology for modeling agentic AI
  systems," in The Semantic Web: 23rd European Semantic Web Conference, ESWC 2026, Proceedings, Part II, Lecture Notes in
  Computer Science, vol. 16550, M. Acosta et al., Eds. Cham, Switzerland: Springer, 2026, pp. 298–320, doi:
  [10.1007/978-3-032-25159-6_16](https://doi.org/10.1007/978-3-032-25159-6_16).
- *(use case)* K. Kurniawan and F. J. Ekaputra, "AgentO: An ontology for modeling agentic AI systems," ontology release
  v0.2, Zenodo, Jan. 22, 2026. [Zenodo release (DOI 10.5281/zenodo.18342625)](https://doi.org/10.5281/zenodo.18342625).
  [Download the AgentO v0.2 RDF/XML used by this project](imports/agento-v0.2.owl).
- **[8]** S. Chari, O. Seneviratne, D. M. Gruen, M. A. Foreman, A. K. Das, and D. L. McGuinness, "Explanation Ontology:
  A model of explanations for user-centered AI," in The Semantic Web – ISWC 2020, Lecture Notes in Computer Science,
  vol. 12507, Springer, 2020, pp. 228–243. [Project site](https://tetherless-world.github.io/explanation-ontology/).
- *(use case)* IBM Research, "AI Atlas Nexus: AI risk ontology." [Online]. Available:
  <https://ibm.github.io/ai-atlas-nexus/ontology/>

### Semantic layers and ontology-driven agents

- **[14]** S. Hubbard and E. Loukoianova, "Semantic layer-enabled AI," Computer, vol. 59, no. 9, pp. 141–146, 2026.
- **[15]** O. Lassila, J. Hendler, and T. Berners-Lee, "The semantic web," Scientific American, vol. 284, no. 5,
  pp. 34–43, 2001.
- **[18]** I. Paik, D. Kim, J. Lim, Y. Roh, and S. Na, "An ontology-driven MCP agent framework for ensuring integrity in
  architectural structural design," IEEE Access, vol. 14, pp. 55267–55282, 2026.
- **[20]** X. Zhou, P. Bulter, C. Yang, S. D. Rihm, T. Angkanaporn, J. Akroyd, S. Mosbach, and M. Kraft,
  "Ontology-to-tools compilation for executable semantic constraint enforcement in LLM agents," arXiv:2602.03439, 2026.
  [Online]. Available: <https://arxiv.org/abs/2602.03439>

### Agent tools, skills and planning

- **[3]** Model Context Protocol Project, "Model Context Protocol specification," revision 2026-07-28, LF Projects, LLC,
  Jul. 28, 2026. [Online]. Available: <https://modelcontextprotocol.io/specification/2026-07-28>
- **[9]** C. Bandi, R.-G. Dumitru, B. Hertzberg, D. Agarwal, G. Boo, T. Polakam, S. Hassaan, J. Da, H. Kim, V. Gupta, et
  al., "MCP-Atlas: A large-scale benchmark for tool-use competency with real MCP servers," arXiv:2602.00933, 2026.
  [Online]. Available: <https://arxiv.org/abs/2602.00933>
- **[4]** X. Li, Y. Liu, W. Chen, B. You, Z. Di, Y. He, et al., "SkillsBench: Benchmarking how well agent skills work
  across diverse tasks," arXiv:2602.12670, Feb. 2026. [Online]. Available: <https://arxiv.org/abs/2602.12670>
- **[16]** H. Li, C. Mu, J. Chen, S. Ren, Z. Cui, Y. Zhang, L. Bai, and S. Hu, "Organizing, orchestrating, and
  benchmarking agent skills at ecosystem scale," arXiv:2603.02176, 2026. [Online]. Available:
  <https://arxiv.org/abs/2603.02176>
- **[17]** X. Li, "When single-agent with skills replace multi-agent systems and when they fail," arXiv:2601.04748, 2026.
  [Online]. Available: <https://arxiv.org/abs/2601.04748>
- **[19]** Z. Zhai, X. Tan, G. Zou, X. Wang, and W. Zhang, "HyperAgent: Planning and acting over tool-schema hypergraphs
  for tool-use LLM agents," arXiv:2608.02650, 2026. [Online]. Available: <https://arxiv.org/abs/2608.02650>
- **[10]** S. Yao, J. Zhao, D. Yu, N. Du, I. Shafran, K. Narasimhan, and Y. Cao, "ReAct: Synergizing reasoning and acting
  in language models," arXiv:2210.03629, 2022. [Online]. Available: <https://arxiv.org/abs/2210.03629>
- **[11]** R. F. Del Rosario, K. Krawiecka, and C. Schroeder de Witt, "Architecting resilient LLM agents: A guide to secure
  plan-then-execute implementations," arXiv:2509.08646, 2025. [Online]. Available: <https://arxiv.org/abs/2509.08646>
- **[5]** H. Xu, C. Li, X. Ma, X. Ou, Z. Zhang, T. He, et al., "The evolution of tool use in LLM agents: From single-tool
  call to multi-tool orchestration," arXiv:2603.22862, Mar. 2026. [Online]. Available: <https://arxiv.org/abs/2603.22862>
- **[6]** X. Huang, W. Liu, X. Chen, X. Wang, H. Wang, D. Lian, Y. Wang, R. Tang, and E. Chen, "Understanding the planning
  of LLM agents: A survey," arXiv:2402.02716, Feb. 2024. [Online]. Available: <https://arxiv.org/abs/2402.02716>
- *(use case)* National Institute of Standards and Technology, "Lessons learned from the consortium: Tool use in agent
  systems," Aug. 5, 2025. [Online]. Available:
  <https://www.nist.gov/news-events/news/2025/08/lessons-learned-consortium-tool-use-agent-systems>

### Reused ontologies and modeling references

- **[22]** D. Martin et al., "OWL-S: Semantic markup for web services," W3C Member Submission, Nov. 22, 2004. [Online].
  Available: <https://www.w3.org/submissions/OWL-S/>
- **[7]** T. Lebo, S. Sahoo, and D. McGuinness, Eds., "PROV-O: The PROV ontology," W3C Recommendation, Apr. 30, 2013.
  [Online]. Available: <https://www.w3.org/TR/prov-o/>
- **[21]** D. Garijo and Y. Gil, "The P-Plan ontology," version 1.3, Mar. 12, 2014. [Online]. Available:
  <http://purl.org/net/p-plan>
- **[23]** Object Management Group, "Commons Ontology Library (Commons), Version 1.2." [Online]. Available:
  <https://www.omg.org/spec/Commons/>
- **[27]** Pistoia Alliance, "IDMP Ontology GitHub repository," Pistoia Alliance Resource Library. [Online]. Available:
  <https://pistoiaalliance.org/resource-library/idmp-ontology-github-repository/>
- *(use case)* N. Noy and A. Rector, Eds., "Defining N-ary relations on the Semantic Web," W3C Working Group Note,
  Apr. 12, 2006. [Online]. Available: <https://www.w3.org/TR/swbp-n-aryRelations/>
- *(use case)* J. Bao, E. F. Kendall, D. L. McGuinness, and P. F. Patel-Schneider, Eds., "OWL 2 Web Ontology Language
  quick reference guide (second edition)," W3C Recommendation, Dec. 11, 2012. [Online]. Available:
  <https://www.w3.org/TR/owl2-quick-reference/>

### Ontology engineering methods and tools

- **[13]** M. Grüninger and M. S. Fox, "The role of competency questions in enterprise engineering," in Benchmarking —
  Theory and Practice, Springer, 1995, pp. 22–31.
- **[24]** M. A. Musen, "The Protégé project: A look back and a look forward," AI Matters, vol. 1, no. 4, pp. 4–12, 2015,
  doi: [10.1145/2757001.2757003](https://doi.org/10.1145/2757001.2757003).
- **[12]** B. Glimm, I. Horrocks, B. Motik, G. Stoilos, and Z. Wang, "HermiT: An OWL 2 reasoner," Journal of Automated
  Reasoning, vol. 53, no. 3, pp. 245–269, 2014.
- **[25]** E. Sirin, B. Parsia, B. Cuenca Grau, A. Kalyanpur, and Y. Katz, "Pellet: A practical OWL-DL reasoner,"
  Journal of Web Semantics, vol. 5, no. 2, pp. 51–53, 2007, doi:
  [10.1016/j.websem.2007.03.004](https://doi.org/10.1016/j.websem.2007.03.004).
- **[26]** M. Poveda-Villalón, A. Gómez-Pérez, and M. C. Suárez-Figueroa, "OOPS! (OntOlogy Pitfall Scanner!): An on-line
  tool for ontology evaluation," International Journal on Semantic Web and Information Systems, vol. 10, no. 2,
  pp. 7–34, 2014, doi: [10.4018/ijswis.2014040102](https://doi.org/10.4018/ijswis.2014040102).
