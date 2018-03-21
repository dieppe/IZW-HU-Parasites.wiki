Two scripts are involved in building the data and metadata of the tree, and then run `Castor`.

```
code/build_data.sh
code/build_metadata-run_castor.sh
```

# Downloading data

`code/build_data.sh` is simple enough: it downloads various trees and interactions list that are needed afterwards.

# Building metadata

`code/build_metadata-run_castor.sh` is more involved. Let's break it down to its component parts.

## General considerations

All taxons of the Tree Of Life are indexed using the `OTL` scheme (in fact we discard everything that is not indexed via `OTL`). More information can be found on the [Open Tree of Life > Taxonomy version](https://tree.opentreeoflife.org/about/taxonomy-version/ott3.0) page.  
**NOTE** Some nodes of the tree are indexed using `mrca` (see the [explanation](https://github.com/OpenTreeOfLife/reference-taxonomy/wiki/Mutual-MRCA-method-for-finding-merge-compatible-pairs-without-set-operations)). They are taken into account in `code/utilities/nodelist_util.py$get_tag`.

## Extracting and filtering

`code.metadata.extract_globi_data` extract from the interaction file the parasites and free livings individual in order to be able to tag a tree (e.g. the Eukaryota tree) with either `P`, `FL`, or `NA`.  
**NOTE** Why can't we assume that the world is `P|FL(|NA)` and simply focus on filtering parasites and free livings only on the `{hasParasite,parasiteOf,hasPathogen,pathogenOf}` relationships (for that we would need the complete file of `OTT`s and filter *out* the parasites to their own file).  

Right now, a parasite is defined as such:
- it is the source of the relations `{parasiteOf,pathogenOf}`,
- it is the target of the relations `{hasParasite,hasPathogen}`,

and a freeliving as such:
- it is the source of the relations `{preysOn,eats,flowersVisitedBy,hasPathogen,pollinatedBy,hasParasite,hostOf}`,
- it is the target of the relations `{preyedUponBy,parasiteOf,visitsFlowersOf,pathogenOf,hasHost}`.

## Building the subtree (of Eukaryota)

`code.metadata.build_subtree` takes the whole tree of life and extract the subtree of Eukaryota. To each node of the tree is associated an index. That index will be used as a lookup key in the list of tagged (`P|FL|NA`) nodes.

## Building a node information list

`code.metadata.build_nodelist` builds a node list (indexed as the subtree built in the previous step) with the following information:
- `OTT` id
- Original tag (`{NA|1|2}` with `1 being P, 2 being FL`)
- Final tag (not there yet)
- Depth
- Heights
- Number of children

# General questions

- Why do we build a separate node list instead of directly tagging the tree?
- Why do we only tag leaves (afaik Ancestral State Reconstruction works with partially known Ancestral State and does not mean all Ancestral States are unknown)?
