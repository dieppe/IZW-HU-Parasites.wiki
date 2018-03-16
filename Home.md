# Predicting parasitism traits in the tree of life

![](images/mana-tree.jpg)  
_The Mana tree_ (source nerdemia.com)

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

### Ancestral reconstruction
Ancestral reconstruction allows to infer ancestral states (genes, phenotypic traits, &hellip;) from a phylogenetic tree which by definition only describe current species and their genetic relationships (the tree topology) &mdash; or genetic distance.

We can list 3 main algorithms for ancestral reconstruction: `[Lit#0]`
- [Maximum parsimony](https://en.wikipedia.org/wiki/Ancestral_reconstruction#Maximum_parsimony)
- [Maximum likelihood](https://en.wikipedia.org/wiki/Ancestral_reconstruction#Maximum_likelihood)
- [Bayesian inference](https://en.wikipedia.org/wiki/Ancestral_reconstruction#Bayesian_inference)

#### Questions

Is the _Maximum Parismony_ method what was chosen?

If so, why? when it seems that the _Bayesian Inference_ method, albeit costly, leads to "better" results (it provides several scenarii rated by their outcome probability e.g.)?   

### Hidden State Prediction

HSP (hidden state prediction) works as follow: `[Lit#2]`

1. Leaves of the tree with an unknown state are removed.
2. Ancestral states are reconstructed.
3. Contemporary traits are infered.

It uses ASR (ancestral state reconstruction) algorithms to be able to infer current unknown states.
See `[Lit#6](Fig. 1)` for an example implementation of such an algorithm (PICRUSt).

#### Questions

TODO: Read again to have a better understanding (some things are still quite _unclear_ :grin:)

What exactly is the shape of the tree we use? It seems that ancestral state reconstruction only works if at least some of the information is available and the tree has some depth, but if only ~2% of the tree has known information and topology and the rest is flat or almost flat with very few information then I cannot see how these methods would be applied.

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

0. _Wikipedia_ &mdash; [Ancestral reconstruction](https://en.wikipedia.org/wiki/Ancestral_reconstruction)
1. _Methods in Ecology and Evolution_ &mdash; [Phylogenetic eigenvector maps: a framework to model and predict species traits](http://onlinelibrary.wiley.com/doi/10.1111/2041-210X.12111/abstract)
2. _frontiers in Microbiology_ &mdash; [Hidden state prediction: a modification of classic ancestral state reconstruction algorithms helps unravel complex symbioses](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC4142861/)
3. _The ISME Journal_ &mdash; [Predicting microbial traits with phylogenies
](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC4796935/)
4. _bioR&chi;iv_ &mdash; [Parsimonious identification of evolutionary shifts for quantitative characters](https://www.biorxiv.org/content/early/2017/09/05/184663?rss=1&utm_source=dlvr.it&utm_medium=twitter)
5. _The Royal Society_ &mdash; [Independent origins of parasitism in Animalia](http://rsbl.royalsocietypublishing.org/content/12/7/20160324)
6. _Nature Biotechnology_ &mdash; [Predictive functional profiling of microbial communities using 16S rRNA marker gene sequences](https://www.nature.com/articles/nbt.2676)

---

# Meeting notes

[03/16/2018](03-16-2018-meeting-summary)
