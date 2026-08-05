# Agenda

* Release 3.25 (@alizter, @shonfeder)
  * https://github.com/ocaml/dune/issues/15593
  * Ali addressing blockers
    * RPC bug duplicating diagnostics in watch mod
    * Package dependencies breaking closure of library dependencies
    * Should https://github.com/ocaml/dune/issues/15642 be a blocker?
      * Already released in 3.24, so not necessarily blocking, as it's is already out of the gate
      * But it is a small fix, so if we can land it with the release, it would be nice
        * Fix is to declare stdlib as a dep for menhir rule
        * Would be nice to include if we can get fixed, but isn't really a blocker
  * Shon aiming to wrap up release automation: wrap the bash scripts into github actions
* Dune tools (@shonfeder, @Sudha247)
  * PR for requirements articulation out of draft and we will merge tomorrow, unless we get any more feedback https://github.com/ocaml/dune/pull/13457

# Meeting

Attendees: @Alizter, @Sudha257, ...
