# Agenda

- Overview of dune pkg status (@Alizter)
  - Context, completing phase 2 of the roadmap: https://github.com/ocaml/dune/wiki/Dune-Pkg-Roadmap
  - In&Out issue https://github.com/ocaml/dune/issues/8652
    - Bin narrowing https://github.com/ocaml/dune/pull/15381
    - ... "Opam stanza" (composable opam builds) (after 3.25)
    - in-build source loading (after 3.25)
    - discuss new package build pipeline + benefits https://github.com/ocaml/dune/issues/9983
    - eventual goal building dune with dune pkg (prototype works!)
  - Dev tools (@shonfeder, @sudha247)
    - Elaboration of https://github.com/ocaml/dune/blob/main/doc/dev/tools-design/requirements.md
    - Motivation for tools support
    - dependency vs. integration axes:
      - dependency: to what extent the tool is a dependency for the build (full, qualified, not at all)
      - integration: to what extent does the tool require being integrated with the rest of the deps? (e.g., must share the ocaml compiler, or some other artifact)?
    - Based on the dependency axis, we get two kinds of tools: discretionary tools vs. project dependencies
      - The former are not required for any declared build targets (not: possible gray areas here, e.g., with ocamlformat)
    - discretionary tools will get a special stanza to declare where to get them (which package etc.) what dependencies they must share with a context (address the integration axis)
       - this stanza specifies groups of tools that can be installed together, and have the same constraints
       - individual tools are a special case: as a singleton group
       - the idea is that when sharing constraints on necessary (e.g., must share the same compiler), then the tools will share those packages (and their deps) but may otherwise extend or differ in the solution
    - project tools are already partially addressed, we just need to make it easier to call them
       - a managed directory of symlinks to the binaries of dependencies installed as project deps
  - Status:
    - Sudha, on discretionary tools: 
      - preliminary stanza: https://github.com/tarides/dune/pull/2
      - WIP minimal locking solution draft: https://github.com/tarides/dune/pull/4
      - now exploring minimal build
- 3.25 release (@Alizter and @shonfeder)
  - slow on getting the releases out
  - has been delayed based on our current (aspirational cadence) due to long running fixes for regressions
  - https://github.com/ocaml/dune/issues/15593
 

# Meeting notes

Attendees: @rgrinberg, 

- mefyl's work on https://github.com/ocaml/dune/pull/16597
  - Rudi is currently working on making RPC required for certain kinds of builds, e.g., for dynamic action plugin
  - This may cause a conflict that leads the actions to fail
  - Motive for 16597 is to work around problems with permissions for socket creation in agent sandboxes
  - But rudi points out that the tests create sockets, so this workaround will move the failure into the tests
  - Will followup with discussion on the issue itself