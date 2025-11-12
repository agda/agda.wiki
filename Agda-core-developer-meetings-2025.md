# 2025-09-03

Agenda:

- Agda meeting 24-30 Nov 2025 hosted by Nicolas Pouillard
  * => confirm with Nicolas

- GitHub Actions
  * status 
    - asked IOG for maybe a paid organization
    - => Jesper will ask his research engineers about hosting CI
  * workarounds
    - locally run `make test` and test build with GHCs 9.12 and 9.2
    - run CI on your fork
  * how to get less dependent of GitHub (mirrors...)
    - => look into `git-bug`

- Recap of recent development work (55 PRs merged for 2.9.0):
  * Andras: performance (serialization, scope etc.)
  * Andreas: towards GHC 9.14
  * Andreas: towards bash-completion
  * Amy/Andreas: Emacs: colorization/electricity in the Agda information buffer
  * Amy: performance
  * Reed Mullanix (TOTBWF): performance
  * Lawrence / Naim: Nix
  * ...

- Agda language server ?

# 2025-10-15

- No meeting 2025-10-01 (Peter Dybjer retirement workshop)
- No meeting 2025-10-29 (Gothenburg-Stockholm Type Theory meeting)
- Excused: NAD, Szumi

Agenda:
- AIM XLI approaching
- GHC 9.14 forthcoming: consider releasing 2.9.0 then

# 2025-11-12

- AIM XLI sync
- PRs on Emacs mode
- Semantics of `--caching` 
- Language design question around modules: https://github.com/agda/agda/issues/8191
  * infix module application 
  * relax naming restrictions for external modules