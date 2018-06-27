This plan documents the methodologies we have used to quantify the rate at which we can curate phyloreferences in order to estimate how long it would take to curate a certain number of phyloreferences.

# Current methodology
## Prerequisites
* Choose a set of papers from the list of papers to curate at the bottom of this page.
  * Initially, it is fine for the curator to curate papers that have already been curated, since these are the only ones we know *can* be curated. However, they must **not** curate a paper they are familiar with themselves or that they have curated before, as that would provide an underestimate for the time taken to understand and curate a paper.

## Procedure before curation
* Before starting to time themselves, the curator should confirm that:
  * The paper contains at least one clade definition.
  * The paper contains at least one phylogeny containing all the specifiers for at least one clade definition.

## Procedure during curation
1. Enter the metadata for the study, including title, citation and DOI.
    * The curator **should not** be documenting bugs while timing themselves. Another person could watch the curator and write down suggested user interface improvements.
2. Curate the phyloreferences in any order using the Curation Tool.
    * The verbatim clade definition and every verbatim specifier should be entered for all phyloreferences. If possible, scientific names or specimen identifiers should also be added.
    * The verbatim specifier should include *all* the information included in the original description, including authority information, higher taxonomy, whether the definition points to a taxon or the type specimen of the taxon, and any other included information.
      * For example, when curating "Gnetum gnemon Linnaeus 1767 (Gnetophyta) and Pinus strobus Linnaeus 1753 (Coniferae)", two specifiers should be extracted: "Gnetum gnemon Linnaeus 1767 (Gnetophyta)" and "Pinus strobus Linnaeus 1753 (Coniferae)".
3. Curate the phylogenies in any order using the Curation Tool.
    * If the reference phylogeny is available in digital format (e.g., a Newick or Nexus file), proceed to upload the phylogeny. If the phylogeny is not available digitally, first write to author of the paper that publishes the phylogeny. If no response is given, then proceed to manually transcribe the phylogeny to a digital format.
    * All phylogenies should be titled using a descriptive title (e.g. "Fig 3 from the paper", "Downloaded from TreeBase Study S2914", etc) and should contain a Newick string that as closely matches the phylogeny in the paper as possible.
    * Only the phylogeny that shows where clade definitions are expected to resolve needs to be curated. Other phylogenies may be included if the curator believes that they will help test phyloreference resolution.
    * The curator should identify the expected nodes for each phyloreference to resolve to based on where the authors expected their clade definition to resolve on their phylogeny. Any differences should be noted in the curation notes field.
4. Once all phylogenies and phyloreferences have been added, the curator should go through all phyloreferences to ensure that all specifiers that were expected to match are matching correctly. Additional taxonomic units may need to be added to the phylogeny to ensure that they match.
    * The curator should also ensure that the expected node for each phyloreference is set.
    * When a specifier does not match, the curator *must* click on the asterisk beside the specifier and set a reason for why this specifier does not match. Usually this will be because it is not present in any phylogeny, but any other reason can be provided here.
5. Finally, the curator should note that they curated this PHYX file. Until we have a proper way to do this (see [phyloref/curation-tool#26](https://github.com/phyloref/curation-tool/issues/26)), they can leave a note in the curator notes fields for each phyloreference.

## Procedure after curation
* The curator should document:
  * the paper curated, 
  * time taken (both including and excluding time taken to obtain digital copies of the phylogenies), 
  * number of phyloreferences completely curated, 
  * number of phyloreferences incompletely curated, such as where a specifier is not shown on any phylogeny in the paper, and
  * any issues which might have slowed down curation.
* The time taken **must** be accurate to within 10 minutes, and ideally should be accurate to the minute.

# List of papers to curate
## Papers already curated
* Fisher *et al* (2007) [*Phylogeny of the Calymperaceae with a rank-free systematic treatment*](https://doi.org/10.1639/0007-2745%282007%29110%5B46%3APOTCWA%5D2.0.CO%3B2), curated [as an example in the Curation Tool](https://github.com/phyloref/curation-tool/blob/master/examples/fisher_et_al_2007.json)
* Hillis and Wilcox (2005) [*Phylogeny of the New World true frogs (Rana)*](https://doi.org/10.1016/j.ympev.2004.10.007), curated [as an example in the Curation Tool](https://github.com/phyloref/curation-tool/blob/master/examples/hillis_and_wilcox_2005.json).
## Papers that could not be curated

## Papers that can be curated but cannot validated
* *Because we don't yet support matching of monomial names* (issue [phyloref/curation-tool#44](https://github.com/phyloref/curation-tool/issues/44))
  * Langer *et al* (2010) [*The origin and early evolution of dinosaurs*](https://doi.org/10.1111/j.1469-185X.2009.00094.x)
  * Bryant (1996) [*Explicitness, Stability, and Universality in the Phylogenetic Definition and Usage of Taxon Names: A Case Study of the Phylogenetic Taxonomy of the Carnivora (Mammalia)*](http://doi.org/10.1093/sysbio/45.2.174)
* *Because we don't yet support multiple external specifiers* (issue [phyloref/curation-workflow#27](https://github.com/phyloref/curation-workflow/issues/27):
  * Carvalho-Sobrinho *et al* (2016) [*Revisiting the phylogeny of Bombacoideae (Malvaceae): Novel relationships, morphologically cohesive clades, and a new tribal classification based on multilocus phylogenetic analyses*](https://www.sciencedirect.com/science/article/pii/S1055790316300872)
  * Crowl and Cellinese (2017) [*Naming diversity in an evolutionary context: Phylogenetic definitions of the Roucela clade (Campanulaceae/Campanuloideae) and the cryptic taxa within*](https://doi.org/10.1002/ece3.3442)
  * Tello *et al* (2009) [*Phylogeny and phylogenetic classification of the tyrant flycatchers, cotingas, manakins, and their allies (Aves: Tyrannides)*](https://doi.org/10.1111/j.1096-0031.2009.00254.x)

## Papers to be curated
* Tank and Donoghue (2010) [*Phylogeny and Phylogenetic Nomenclature of the Campanulidae Based on an Expanded Sample of Genes and Taxa*](http://www.bioone.org/doi/full/10.1600/036364410791638306)
* Brochu (2003) [*Phylogenetic approaches toward Crocodylian history*](https://doi.org/10.1146/annurev.earth.31.100901.141308)
* Wojciechowski (2013) [*Towards a new classification of Leguminosae: Naming clades using non-Linnaean phylogenetic nomenclature*](https://doi.org/10.1016/j.sajb.2013.06.017)
  * Tree available on TreeBASE at [Study 1509](https://treebase.org/treebase-web/search/study/summary.html?id=1509)
  * Contains an apomorphy-based definition along with node-based and branch-modified definitions.
* Wojciechowski *et al* (2004) [*A phylogeny of legumes (Leguminosae) based on analysis of the plastid matK gene resolves many well‐supported subclades within the family*](https://doi.org/10.3732/ajb.91.11.1846)
  * Doesn't have formal definitions, but describes the clades using MRCA-based definitions before discusses them
* Poe *et al* (2017) [*A Phylogenetic, Biogeographic, and Taxonomic study of all Extant Species of Anolis (Squamata; Iguanidae)*](https://doi.org/10.1093/sysbio/syx029)
* Olmstead *et al* (2001) [*Disintegration of the Scrophulariaceae*](https://doi.org/10.2307/2657024)
* Kuntner (2006) [*Phylogenetic systematics of the Gondwanan nephilid spider lineage Clitaetrinae (Araneae, Nephilidae)*](https://doi.org/10.1111/j.1463-6409.2006.00220.x)
* Baron *et al* (2017) [*A new hypothesis of dinosaur relationships and early dinosaur evolution*](https://doi.org/10.1038/nature21700)
* Cantino *et al* (1997) [*A Comparison of Phylogenetic Nomenclature with the Current System: A Botanical Case Study*](https://academic.oup.com/sysbio/article/46/2/313/1712852)
* Cantino *et al* (2007) [*Towards a phylogenetic nomenclature of Tracheophyta*](http://www.ingentaconnect.com/content/iapt/tax/2007/00000056/00000003/art00020)
* Joyce *et al* (2004) [*Developing a Protocol for the Conversion of Rank-Based Taxon Names to Phylogenetically Defined Clade Names, As Exemplified by Turtles*](https://doi.org/10.1666/0022-3360(2004)078<0989:DAPFTC>2.0.CO;2)
* Carter *et al* (2015) [*The Paracladistic Approach to Phylogenetic Taxonomy*](https://doi.org/10.17161/PC.1808.17551)