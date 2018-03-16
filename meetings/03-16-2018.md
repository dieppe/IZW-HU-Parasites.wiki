- broad introduction to the subject
  - tree of life is constructed using GLOBI
  - information on tips is `FL|P|N/A`
  - ancestors are flagged with a set `{FL,P}` depending on the states of the tips (on recursively to the top)
  - descending the tree using this sets is used to compute unknown states
  - Fitch / Castor
- evaluation
  - Topology: 2.8M nodes / Information: 66K nodes with known trait
  - run 100 times the following: remove 100 nodes in the 66K subset, run the algorithm, measure error rate (average 2%)
  - idea: run 100 times with M nodes removed, `M in {1, 10, 100, 1000, 10 000, 60 000}` and measure error rate
- simulation
  - beta distribution with P, FL and thresholds
  - for each node `X (X in {P, FL})` select randomly in `X` distribution and if outside threshold then set `!X` otherwise `X`
  - idea / problem? use more standard approach (Brownian motion)
- far fetched ideas
  - using the relationship `P <t(argets)> H, H in {P, FL}+` provide supplemental data (which encompasses the `FL|P` traits - on a perfectly known tree everything that is on the left part of at least one `<t>` relationship is `P` otherwise it's `FL` (this takes into account super-parasites))
  - the sets flagged on each ancestors could be all the `H_n` that are host of one of the descendant
  - it would provide two sets of data with different information on `P` on one-side and `H` on the other side 
  - maybe if `P1 <t> H1` then if `P2 <t> H2` and `P2` is "close" to `P1` then `H2` must be "close" to `H1`
  - maybe if `P1 sibling of P2` and `H1 sibling of H2` and `P1 <t> H1, P2 <t> H2` then `P0 <t> H0` where `P0` (resp. `H0`) is an ancestor of `P1, P2` (resp. `H1, H2`)
- focus for next two weeks
  - CASTOR / FITCH / PICRUST
  - Lydia's code
  - finish reading initial set of papers

![](images/meetings/03-16-2018-0.jpg)
![](images/meetings/03-16-2018-1.jpg)
