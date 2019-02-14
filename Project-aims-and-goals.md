The [Phyloreferencing project proposal](https://doi.org/10.6084/m9.figshare.1401984.v1) lists a number of overall goals and specific aims. They are listed here along with the specific projects and issues whose completion they are dependent on. As these goals are completed, they will be checked off this list and links to the relevant releases will be added.

The four listed goals were:
- [ ] Goal 1: A specification for encoding phyloreferences and phylogenies in OWL. 
  - [ ] We will specify and test templates and a supporting ontology for constructing phyloreferences in OWL, guided by phylogenetic definitions used in the literature.
     - **In progress**: Start by [curating five papers](https://github.com/phyloref/curation-workflow/projects/1) into the curation workflow.
  - [ ] In parallel, we will develop a model and an automatic transformation tool for representing phylogenies in OWL such that phyloreferences can be resolved by OWL reasoning.
    - **In progress**: Prepare an [initial release](https://github.com/phyloref/phylo2owl/projects/1) of phylo2owl.
- [ ] Goal 2: An OWL ontology of vetted phyloreferences. 
  - [ ] To ground-proof the specification, we will create a tool to transform the published phylogenetic definitions contained in the RegNum database to an OWL ontology of phyloreferences. 
    - **Not started**, see [overall project plan](https://github.com/phyloref/organization/projects/1) for scheduling.
  - [ ] We will also supplement the RegNum content with phylogenetic definitions culled from the angiosperm (flowering plants) systematics literature.
    - **Not started**, see [overall project plan](https://github.com/phyloref/organization/projects/1) for scheduling.
- [ ] Goal 3: A proof-of-concept application for utility and correctness of phyloreferences. 
  - [ ] Using a comprehensive phylogenetic tree for angiosperms and the previously curated phyloreferences, we will create an online application that uses OWL reasoning to allow users to query the tree using phyloreferences, and to find phyloreferences based on chosen nodes of the tree.
    - **Not started**, see [overall project plan](https://github.com/phyloref/organization/projects/1) for scheduling.
- [ ] Goal 4: A proof-of-concept application for navigating large-scale data resources. 
  - [ ] We will extend the proof-of-concept application to allow users to query and navigate EOL with phyloreferences, using the full synthetic Open Tree of Life.
    - **Not started**, see [overall project plan](https://github.com/phyloref/organization/projects/1) for scheduling.

The twelve specific aims are listed below.

| Specific aim | Timeline | Repository |
| ------------ | -------- | ---------- |
| (I.a) Development of phyloreferencing ontology | In progress | [phyloref/phyloref-ontology](http://github.com/phyloref/phyloref-ontology) |
| (I.b) Specification for ontology-based phyloreference construction | In progress | [phyloref/specification](https://github.com/phyloref/specification), [phyloref/phyx.js](https://github.com/phyloref/phyx.js) |
| (I.c) Tool for converting phylogenies into OWL ontologies | 2019 Q1 | [phyloref/phylo2owl](https://github.com/phyloref/phylo2owl)
| (II.a) Ontology-based interface for RegNum | Planning | N/A |
| (II.b) Literature extraction of phylogenetic definitions | In progress | N/A |
| (II.c) Tool for transforming RegNum content to OWL | In progress | N/A |
| (III) Webapp for querying of large tree with phyloreferences | Starting soon | N/A |
| (IV.a) Algorithm to map between tree terminal nodes and taxonomies | In progress | [phyloref/curation-tool](https://github.com/phyloref/curation-tool) |
| (IV.b) Algorithm to map between tree internal nodes and taxonomies | In progress | [phyloref/curation-tool](https://github.com/phyloref/curation-tool) |
| Test cases, software testing, query result vetting | In progress | All |
| Development of online instructional module | 2019 Q2 | N/A |
| Development of Museum exhibit | 2019 Q2 | N/A |