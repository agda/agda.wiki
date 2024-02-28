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

Sharing/metas:
- Some projects check fast due to syntactic equality, but can we guarantee this?
- E.g. `TypeTopology` gets slow if syntactic equality does not unfold metas anymore. (Nisse.)

Andras is looking a performance issues: 
- Meta-sharing and inlining is a good optimization cluster.
  Currently in serialization we either unfold all or no metas.  
  Something in the middle would be smarter (inline trivial/linear metas).
  Not unfolding anything is very bad and unfolding everything is also bad (current status quo).
- Deadcode elimination takes 25 sec for the standard library, most of which is `instantiateFull`.
  The actual deadcode elimination pass is only 2.5 sec even though it traverses the whole syntax.
  (NB: `instantiateFull` has to do beta-normalization i.e. hereditary substitution.)
- Serialization is up to optimization by rewriting it.
  Is a safe place to do optimizations because it is independent from the rest of Agda, 
  does not have obscure lazyness behavior.

Usage of `Writer` is problematic.  
- Both the strict and the lazy version use space at every bind.
  Used in LHS checking.
  `Writer` for lists could become quadratic when transformed to `State` because of wrong association.
  Maybe use difference lists.
- Jesper: keep implementation separate (do not use `WriterT` directly neither its replacement).

Try to find if the prettyprinting is used for anything else than warnings/errors/interaction...

`inverseScopeLookup`
- Why is 90% of all scope checking time for the standard-library?
- Used in instance search.  Not just for printing.
- One use for overloaded literals: is `fromNat` in scope?
- `recomputeInverseScope` could be the bad guy, and benchmarking does not account properly for it?
- Maybe `ScopedExpr` and `ScopedDecl` are to be blamed.  The former is interspersed between any two nodes of the AST and triggers a recomputeInverseScope.

`inScopeSet`
- Stateful mechanism on which names are taken.

Shadowing rules #3801
- Nisse: does not dare to touch the scope, looks to complicated.

In general, scope checking should be faster.

Discussion about splitting out `Agda-utils` or `Agda-syntax`.

Question about using package that are not on Hackage or Stackage.

About next release: make big changes now, let things settle, then release.

Please voice your opinion on PR #6848.