# Predicting parasitism traits in the tree of life

![](http://nerdemia.com/wp-content/uploads/2016/01/som-tree.jpg)  
_The Mana tree_

# Understanding of core goals and concepts

## Project goal

The goal of this project is to predict if a given organism for which we don't have any proper phylogenetic information on is `free living` (`FL`) or `parasitic` (`P`).

In order to accomplish this goal, we take as input data a tree with a partial topology (only some leaves having a complete phylogeny) and information about the `FL` or `P` trait. Hence there are two levels of incompleteness: the ancestral history of a leaf, and information about the leaf itself. Based on the provided `FL`/`P` information and other (tree completeness e.g.) we intend on reconstructing the `FL`/`P` information for leaves lacking it.

Further improvements would be to also reconstruct the relationship `target` (`P targets I` where `I` is `P` or `FL`) for individuals marked as `P`.

### Questions

- The relationship `target` in itself could help us reconstruct the `P`/`FL` information? (trying to uncover possible targets and finding likely ones would mean a greater chance of the individual at one end to the relationship to be a `P`)  
_(I probably need to read ~~more~~ about methods (and understand them) to know if this question even makes sense ;))_
- Is it required / done / possible to explain the choice of the `FL`/`P` attribution?

## Algorithm / Method

[Ancestral reconstruction (wikipedia)](https://en.wikipedia.org/wiki/Ancestral_reconstruction#Methods_and_algorithms) lists 3 main algorithms for ancestral reconstruction:
- [Maximum parsimony](https://en.wikipedia.org/wiki/Ancestral_reconstruction#Maximum_parsimony)
- [Maximum likelihood](https://en.wikipedia.org/wiki/Ancestral_reconstruction#Maximum_likelihood)
- [Bayesian inference](https://en.wikipedia.org/wiki/Ancestral_reconstruction#Bayesian_inference)

Is the _Maximum Parismony_ method what was chosen?

If so, why? when it seems that the _Bayesian Inference_ method, albeit costly, leads to "better" results (it provides several scenarii rated by their outcome probability e.g.)?   

## Used information
From [Ancestral reconstruction (wikipedia)](https://en.wikipedia.org/wiki/Ancestral_reconstruction) :

```
In the context of evolutionary biology, ancestral reconstruction can be used to
recover different kinds of ancestral character states of organisms that lived
millions of years ago.[1] These states include the genetic sequence (ancestral
sequence reconstruction), the amino acid sequence of a protein, the composition
of a genome (e.g., gene order), a measurable characteristic of an organism
(phenotype), and the geographic range of an ancestral population or species
(ancestral range reconstruction).
```

In our case, only the phenotype information is used for reconstruction of ancestral states?

---

# Litterature

## ([link](https://en.wikipedia.org/wiki/Ancestral_reconstruction)) _Wikipedia_ &mdash; Ancestral reconstruction

A broad introduction to Ancestral reconstruction challenges and methods.

## ([link](http://onlinelibrary.wiley.com/doi/10.1111/2041-210X.12111/abstract)) _Methods in Ecology and Evolution_ &mdash; Phylogenetic eigenvector maps: a framework to model and predict species traits

TO READ

## ([link](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC4142861/)) _frontiers in Microbiology_ &mdash; Hidden state prediction: a modification of classic ancestral state reconstruction algorithms helps unravel complex symbioses

TO READ

## ([link](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC4796935/)) _The ISME Journal_ &mdash; Predicting microbial traits with phylogenies

TO READ

## ([link](https://www.biorxiv.org/content/early/2017/09/05/184663?rss=1&utm_source=dlvr.it&utm_medium=twitter)) _bioR&chi;iv_ &mdash; Parsimonious identification of evolutionary shifts for quantitative characters

TO READ

## ([link](http://rsbl.royalsocietypublishing.org/content/12/7/20160324)) _The Royal Society_ &mdash; Independent origins of parasitism in Animalia

TO READ
