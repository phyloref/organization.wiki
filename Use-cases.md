# Use cases currently being discussed

## Querying GBIF using phyloreferences on the Open Tree of Life
- Prerequisites:
    - A set of phyloreferences
    - A particular version of the Open Tree of Life synthetic phylogeny
    - GBIF APIs for extracting observational data using species names
        - VertNet or iDigBio might have better datasets for specimen information such as length, weight, preservation method and so on.
        - We could also consider EOL TraitBank for trait information, GloBI for interaction information, or Map of Life for range map information.
- Pre-conditions:
    - Clade definitions that do not resolve on the Open Tree will not be included in the results.
    - Some (many?) species will have zero records associated with them in GBIF
- Objective: Generate datasets of GBIF data for a set of clade definitions
    - This could provide interesting comparative information: 
        - given two disjoint clades, how do they differ in terms of body size?
        - given a clade nested within another clade, how does a trait value vary among the nested clade as compared to the outer clade?
- Post-conditions:
    - Clade content is defined strictly by the Open Tree of Life, which is not a comprehensive taxonomic checklist; some if not many species will likely be excluded because the Open Tree of Life doesn't have them.
    - If used on parts of the Open Tree that lack phylogenies, we will get a similar result to querying NCBI Taxonomy directly.

## Pointing at and naming nodes on the Open Tree of Life
- Prerequisites:
    - A set of phyloreferences
    - A particular version of the Open Tree of Life synthetic tree
- Pre-conditions: none
- Objective: determine the proportion of phyloreferences that we can resolve on the Open Tree of Life
    - To "resolve" a phyloreference is to find an Open Tree of Life node that meets the definition contained in a given phyloreference, or reporting that no such node exists
    - further, we can classify the reason why we could not resolve a phylogeny to one of the following reasons:
        - One or more specifiers could not be matched, and so the phyloreference could not be resolved.
        - All specifiers could be matched, but the tree topology prevented us from find a node that meets this definition.
- Post-conditions:
    - We don't assert that these phyloreferences have resolved *correctly*, only that they either resolved or didn't.

## Determining relationships between phyloreferences on the original phylogeny
- Prerequisites:
    - Phyloreferences
    - The phylogeny upon which the phyloreferences were defined
- Pre-conditions:
    - Phyloreferences that cannot be resolved will be ignored when producing results
- Objective: produce a list of relationships between a set of clades as defined by clade definitions on a phylogeny
    - The relationships could be represented as a series of inclusion statements ("clade A includes clade B", "clade B is disjoint from clade C") or as a phylogeny showing the relationships between the clades (`(clade_B,(clade_C, clade_D))clade_A`).
    - This might be particularly challenging to do in pure OWL because of the open world assumption, but it should be doable for a given phylogeny.
- Post-conditions: None

## Compare relationships between clade definition on its original phylogeny with those on the Open Tree of Life
- Prerequisites:
    - A set of phyloreferences
    - The phylogeny upon which these phyloreferences were defined
    - Open Tree of Life synthetic tree at a particular version
- Pre-conditions:
    - Phyloreferences that cannot be resolved on the phylogeny or the Open Tree of Life will be ignored when producing results
- Objective: determine relationships between a set of clades as defined by clade definitions on both a phylogeny and on the Open Tree of Life
    - Every pair of clades could be determined to have one of three possible relations:
        1. one is included in the other
        2. one is disjoint from the other
    - For every pair of clades, we would determine their relationship on their original phylogeny and on the Open Tree of Life
    - We would determine the proportion of clade definitions pairs that shared the same relationship on the original phylogeny and the Open Tree of Life
- Post-conditions: None

## Determine the relationship between a taxon as understood by a biologist and as defined by a clade definition on a particular phylogeny
- Prerequisites:
    - phylogeny
    - clade definition
    - set of statement that describe the biologist's understanding of a taxon
- Pre-conditions:
    - clade definition should be resolvable on the phylogeny
    - set of statements can be matched to the phylogeny ("taxon contains X", "taxon does not contain X")
    - if there is a statement that cannot be matched, then that implies that X was not sampled in this phylogeny
- Objective: enable a biologist to determine the relationship between a taxon in their understanding and a clade definition on a particular phylogeny
    - determine: minimally, to determine congruence or incongruence
    - congruence: 
        - taxon in their understanding can be reduced to a set of statements that can be individually tested against the phylogeny ("clade contains X", "X is in the phylogeny but not contained in clade", "phylogeny does not contain X")
- Post-conditions: 
    - for each statement, we can correctly state that the statement is true, false or cannot be determined using this phylogeny
    - we show the results for each statement to the user

# List of use cases proposed elsewhere
* Those described with Campanulaceae in the [project proposal](https://figshare.com/articles/An_Ontology_Based_System_for_Querying_Life_in_a_Post_Taxonomic_Age/1401984):
    1. Clarifying and comparing different definitions of a single taxon
    2. Identifying species within a dataset belonging to a particular clade definition
    3. Identifying where a clade definition resolves on a taxonomy
    4. Referring to clades that have yet to be formally defined (also applied to "dark taxa" in bacteria and viruses)
* Raised in the second F2F meeting:
    1. Comparing alternate concepts of a taxon (same as above)
    2. Tracking the history of alternate concepts of a taxon (same as above, but with a temporal component)
    3. Something to do with data integration
    4. Upcoming challenges in communicating poorly-understood taxa
    5. [Chrome/Firefox widget](https://developer.mozilla.org/en-US/Add-ons/WebExtensions) for phyloreference resolution
    6. Trait-oriented research projects
    7. Build a [Protege plugin](https://protegewiki.stanford.edu/wiki/Protege_Plugin_Library) for phyloreferencing in Protege
* Suggested by Guanyang in his e-mail of April 11, 2018
    1. Determine clade relationships
    2. Track clade definitions on different phylogenies
    3. Determine congruence and conflict
    4. Compare different definitions of the same taxon
    5. Find clade on the Open Tree of Life
    6. Assess monophyly of taxon
    7. Teach/learn phylogenetic nomenclature
    8. Assess stability of concept
        * Or the stability of the contents of a set of definitions?
    9. Determine novelty of clade (taxon)
    10. Determine position of taxon on phylogeny (?)
    11. Align understandings
    12. Refer to un-named clades
    13. Query data
    14. Compare clade compositions