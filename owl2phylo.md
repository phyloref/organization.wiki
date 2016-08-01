# owl2phylo

## Synopsis

```
owl2phylo.py [input.owl] [--output output.(tre|nex|xml...)] [--format newick] [--start node]
```

## Command line options

* `input.owl`: A file containing an OWL ontology of a phylogeny. If missing, an OWL ontology will be loaded from standard input.
* `--output`: A file into which phylogeny representations should be written. If missing, the phylogeny will be written to standard output.
* `--format`: The format in which to write the phylogeny. We'll start by supporting Newick, and look into other formats later.
* `--start`: Start with the node specified.

## Requirements

* *None*

## Algorithm

1. Load `input.owl` or standard input and parse it as RDF using `rdflib`.
2. Make a list of all nodes in the file.
3. Starting with the first node:
  1. Identify all child nodes using [`CDAO:has_Child`](http://www.ontobee.org/ontology/CDAO?iri=http://purl.obolibrary.org/obo/CDAO_0000149), and add them as children 
  2. (optional) Identify all sibling nodes using `phyloref:has_Sibling`.
  3. Load the taxon name.
  4. Load any other metadata available on that node.
  5. Create a [DendroPy Node object](https://pythonhosted.org/DendroPy/library/treemodel.html#dendropy.datamodel.treemodel.Node) for this node.
4. Emit a warning for every node that has not been converted into a DendroPy Node object.
5. If no `start` node has been specified, start with the first node and recurse through `parent_node` transactions to find a node without a parent, where the tree should start. If this node has any siblings, add a new node to be the parent node for all of this nodes' siblings. DendroPy calls this the seed node.
6. Create a new DendroPy tree object with the seed node.
7. Traverse the nodes from the seed node; emit a warning if any nodes were loaded from the input file but will not be written out.
8. Use DendroPy to write out the tree as a Newick file.

## Testing

We use the [py.test](http://www.pytest.org) testing framework. You can
run the tests by running `py.tests tests` from this directory.