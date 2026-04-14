# A strategy for non-standard TT contributions to Agda

- agda-parametric (even stack dropped the GHC version; need old stack)
- agda-bridgy
- cubical-uip

- agda2hs backend (restriction of the Agda TT)
  - non-interactive errors: agda2hs backend checks that you stick to the subset
  
(Maybe a better code architecture is imaginable? Cf. Statix for Spoofax.)
  
## Plugin system for:
- type-checker plugin: extra checks
- modified elaboration / transformation of elaborated term
seems feasible but insufficient for some applications

## Alternative
- reflection on abstract syntax

# Contributions to the main branch
2 main concerns:
- maintenance
- interaction with everything else
  - can we shrug off interaction issues?
- do you need an expert whenever you come across this thing?

One possible trajectory is to keep the branch alive for a few years, until there is a community that's willing to maintain it.

# Modifying Agda in user space?
- like rewrite rules allow you to do
- macros
- typecase (but is this an optimization of certain rewrite rules?)

Idea: keep things maximally in user space, with crucial parts in the core.