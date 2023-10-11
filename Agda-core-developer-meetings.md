**Agda core developer meetings**

2023
====

2023-10-11
----------

Participants:

- Amy Liao
- Andras Kovacs
- Andreas Abel
- Guillaume Allais
- Jesper Cockx
- Konstantin Nisht
- Liang-Ting Chen
- Nils Anders Danielsson
- Oskar Eriksson
- Ulf Norell

### Standard library for Agda 2.6.4

- Std-lib 1.7.2 does not fully work with 2.6.4 (`--large-indices`).
- Discussion about possible forward compatibility of std-lib 1.7.3 towards 2.0.
- Std-lib meeting happens Thu 12 Oct 12pm UK time.

### Library files

Development stuck on this issue:
- Move `.agda-lib` files to `aeson` (JSON, YAML).

### Bigger projects for 2.6.5

Jesper:
- Sharing
- Module system: allow new sharing
- Instance search: saner semantics
- New Auto "Mimer"
  Ulf: Works so far.  Should it steal the emacs binding `C-c C-a`?
  Consensus seems "yes": replace Agsy completely.

Nisse:
- Some projects check fast due to syntactic equality, but can we guarantee this?
- E.g. `TypeTopology` gets slow if syntactic equality does not unfold metas anymore.

Discussion about unfolding of metas.