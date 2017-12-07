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

The twelve specific aims listed are:
- [ ] (1a) Development of phyloreferencing ontology
- [ ] (1b) Specification for ontology-based phyloreference construction
- [ ] (1c) Tool for converting phylogenies into OWL ontologies
- [ ] (2a) Ontology-based interface for RegNum
- [ ] (2b) Literature extraction of phylogenetic definitions
- [ ] (2c) Tool for transforming RegNum content to OWL
- [ ] (3) Webapp for querying of large tree with phyloreferences
- [ ] (4a) Algorithm to map between tree terminal nodes and taxonomies
- [ ] (4b) Algorithm to map between tree internal nodes and taxonomies
- [ ] Test cases, software testing, query result vetting
- [ ] Development of online instructional module
- [ ] Development of Museum exhibit