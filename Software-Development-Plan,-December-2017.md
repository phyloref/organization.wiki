> This is an archived copy of the software development plan Gaurav wrote up in December 2017. The plan itself is now being maintained as [a Github project](https://github.com/phyloref/organization/projects/1), and the overall list of [[project aims and goals]] has been moved to this Wiki, and should be edited there.

This software development plan is intended as to list all the software components we would like to build as part of the Phyloreferencing project. It will provide us with a comprehensive overview of current and future development efforts, organize development into phases, and allow us to precisely scope each component. Given that this is a research project, these plans (and especially the time estimates) should be generally considered extremely approximate and may change dramatically based at what we learn at each stage of development.

# Software components
> These have been entirely transferred to https://github.com/phyloref/organization/projects/1.

These project goals can be broken down into a series of software components. I summarize them here, and then provide a thorough description of each software component in the following sections. I measure progress on each component through two metrics:

 - Specific aims and goals are high-level requirements taken from the project proposal or added subsequently by project personnel. They are intended to be used as a checklist to show how close we are to meeting the overall expectations of our project.
 - User stories describe individual features that are necessary to make these software components usable and valuable to users, and show how well we understand upcoming requirements. They are intended to be converted to Github issues and form the basis of unit tests.

| Component                               | Status         | Specific aims | User stories | Complete by  |
| --------------------------------------- | -------------- | ------------- | ------------ | ------------ |
| Phyloreferencing test suite             | In development | 0/5           | 0/1          | January 2018 |
| Phyloreferencing Python library         | In development | 3/6           | 2/5          | January 2018 |
| Phyloreferencing Java library           | Prototyping    | 2/4           | 0/3          | January 2018 |
| Phylogeny to OWL conversion tool        | In development | 1/4           | 1/4          | January 2018 |
| Phyloreferencing specification          | Prototyping    | 4/22          | 0/12         | March 2018   |
| Phyloreference curation tool            | → January 2018 | 0/4           | 0/1          | March 2018   |
| Phyloreference interface for Regnum     | → March 2018   | 0/0           | 0/3          | July 2018    |
| Phyloreference navigator and query tool | → March 2018   | 0/6           | 0/14         | July 2018    |

The component statuses listed above are in the following sequence:

  1. **Not started**: the estimated start date is listed.
  2. **Planning**: the component is being scoped, either in this document or as a separate document or blog post.
  3. **Prototyping**: a prototype software tool is being developed that acts as a proof-of-concept and suggests the best way to develop this tool.
  4. **In development**: the prototype is being expanded to a fully documented, well-designed software program.
  5. **Testing**: a potential release is ready and is being tested by users inside and outside the project. A comprehensive test suite might be added at this stage.
  6. **Complete**: all planned development has taken place, the software has been tested and has been used by users outside of the project.


# Goals and specific aims from the project proposal
> Entirely moved to https://github.com/phyloref/organization/wiki/Project-aims-and-goals

The following goals of the Phyloreferencing project were listed in [the project proposal](https://doi.org/10.6084/m9.figshare.1401984.v1) (pg 3):

1. **A specification for encoding phyloreferences and phylogenies in OWL**.
   1. We will specify and test templates and a supporting ontology for constructing phyloreferences in OWL, guided by phylogenetic definitions used in the literature.
      - Part of the [Phyloreferencing test suite](#phyloreferencing-test-suite).
   2. In parallel, we will develop a model and an automatic transformation tool for representing phylogenies in OWL such that phyloreferences can be resolved by OWL reasoning.
      - Part of the [Phyloreference curation tool](#phyloreference-curation-tool).

2. **An OWL ontology of vetted phyloreferences**. 
   1. To ground-proof the specification, we will create a tool to transform the published phylogenetic definitions contained in the RegNum database to an OWL ontology of phyloreferences.
      - Part of the [Phyloreference interface for Regnum](#phyloreference-interface-for-regnum).
   2. We will also supplement the RegNum content with phylogenetic definitions culled from the angiosperm (flowering plants) systematics literature.
      - Part of the [Phyloreference interface for Regnum](#phyloreference-interface-for-regnum).

3. **A proof-of-concept application for utility and correctness of phyloreferences**. 
   1. Using a comprehensive phylogenetic tree for angiosperms and the previously curated phyloreferences, we will create an online application that uses OWL reasoning to allow users to query the tree using phyloreferences, and to find phyloreferences based on chosen nodes of the tree.
      - Part of the [Phyloreference navigator and query tool](#phyloreference-navigator-and-query-tool).

4. **A proof-of-concept application for navigating large-scale data resources**. 
   1. We will extend the proof-of-concept application to allow users to query and navigate EOL with phyloreferences, using the full synthetic Open Tree of Life.
      - Part of the [Phyloreference navigator and query tool](#phyloreference-navigator-and-query-tool).

The [project proposal](https://doi.org/10.6084/m9.figshare.1401984.v1) also includes a list of 12 specific aims (pg 13). These are:

 1. (1a) Development of phyloreferencing ontology
 2. (1b) Specification for ontology-based phyloreference construction
 3. (1c) Tool for converting phylogenies into OWL ontologies
 4. (2a) Ontology-based interface for RegNum
 5. (2b) Literature extraction of phylogenetic definitions
 6. (2c) Tool for transforming RegNum content to OWL
 7. (3) Webapp for querying of large tree with phyloreferences
 8. (4a) Algorithm to map between tree terminal nodes and taxonomies
 9. (4b) Algorithm to map between tree internal nodes and taxonomies
 10. Test cases, software testing, query result vetting
 11. Development of online instructional module
 12. Development of Museum exhibit

I listed the first nine nine specific aims under the descriptions of individual user components below. The final three specific aims are unrelated to any one software tool, and so are not included in this development plan.

# Deliverables: Documents
## Phyloreferencing specification
A specification that describes how phyloreferences can be defined conceptually and how they can be implemented in OWL. It includes examples of phyloreferences and discusses the limitations of this approach.

### User stories (0/12):
 - [ ] As a software developer, I need:
   - [ ] The minimum information necessary to describe a phyloreference
   - [ ] Detailed algorithms for how matching and reasoning is intended to work at a conceptual level and in OWL
   - [ ] Concrete examples that demonstrate what phyloreferences look like
   - [ ] Clear figures showing the OWL and data model
 - [ ] As a user of phylogenetic clade definitions, I expect that this specification will provide implementation details for:
   - [ ] Specifiers
   - [ ] Matching specifiers with phylogenetic nodes
   - [ ] Node-based phyloreferences (minimum-clade definitions)
   - [ ] Branch-based phyloreferences (maximum-clade definitions)
   - [ ] Apomorphy-based phyloreferences
   - [ ] Qualifying phrases
 - [ ] As an ontologist, I would like to know the strengths and weaknesses of an OWL-based approach as compared to directly implementing phyloreferences in software.
 - [ ] As a ontologist with limited time, I would like the model created in this specification to be computational efficient, so that it can be used and manipulated easily and will work on large phylogenies.

### Specific aims (4/22):
 - [ ] (Specific Aim 1a) Development of phyloreferencing ontology
   - [ ] As a written specification
   - [ ] As an OWL ontology
 - [ ] (Specific Aim 1b) Specification for ontology-based phyloreference construction
 - [ ] As per the requirements of phyloreferences (the project proposal, pg 1):
   - [ ] Because it consists of uniquely identified ontology terms and properties, it is unambiguous.
   - [ ] Although it expresses a pattern of shared ancestry, it can be defined and communicated independent of a concrete phylogeny.
   - [x] It may be named (labeled), but a name only aids communication and carries no semantics.
   - [ ] Its semantics are interpretable by any off-the-shelf OWL reasoner implementation, and do not require custom, bespoke tools.
   - [ ] To promote reuse and consistency of frequently used phyloreferences, they can be compiled and published in the form of community-vetted OWL ontologies.
   - [ ] Tools and algorithms exist that use the ontologies from which the terms used within a phyloreference are drawn to compute quantitative metrics between phyloreferences, including distance and semantic similarity
 - [ ] As per the requirements set out in the Research and Development Plan (project proposal, pg 7):
   - [x] Any element of a phylogeny is referenceable, including nodes, branches, clades and tips.
   - [ ] Phyloreferences are unambiguous. Given a phyloreference and a phylogeny, the matching of the phyloreference should be “axiomatic” (self-evidence or unquestionable).
   - [x] Phyloreferences are fully computable, can be resolved by a machine.
   - [ ] Phyloreferences are portable. The definition of a phyloreference is neutral with respect to the phylogeny against which one chooses to apply it.
 - [ ] As per the description of deliverables (project proposal, pg 8-9):
   - [x] Determine if phyloreferences should resolve to a node, a branch or a set of nodes
   - [ ] Determine how to use specifiers, both taxa and apomorphies
   - [ ] Determine how efficiently we can carry this out in OWL2-DL and whether we can simplify it to OWL2-EL.
   - [ ] Determine how efficiently we can carry this out with Tbox axioms instead of Abox axioms.
   - [ ] Evaluate how phyloreferences would work on unrooted trees, polytomies, anastomosing phylogenies (?) and phylogenetic networks.
 - [ ] The semantics of phyloreference clade definitions should be “transparent, unambiguous, and readable by any OWL-aware tool, including machine reasoners”.
 - [ ] As per the use cases in the project proposal, pg 2-3:
   - [ ] Provide alternate definitions of differently defined clades within the Campanulaceae
   - [ ] Provide a simple, one-sentence phylogenetic clade definition in OWL
   - [ ] Provide definitions for clades within and around polyphyletic species
   - [ ] Provide definitions for unnamed phylotypes for “dark taxa”, such as bacteria and viruses