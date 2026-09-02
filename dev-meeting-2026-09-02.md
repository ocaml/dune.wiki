# Agenda

# Meeting

Attendees: Nat Karmlos, Ali Caglayan, Rudi Grinberg, Shon Feder, Marek Kubica, Ambre Suhamy, Puneeth Chaganti, Arthur Wendling

# Notes

- Nat's contributions
  - Interning for Ahref's
  - Working on observability and tracing builds
  - Takes more than 20mins to build on beefy server
  - Started working on improvements to dune describe
  - Now trying to get information from a build graph and a trace that can be cross referenced
  - Has approached this by extending perfetto
  - Starting with an output format to give dune perfetto protobuf output
  - added UI interface to explore rules and dependencies for and view build graph, then cross reference that with timing slices
  - Allows SQL queries
  - Have just started being able to review traces of monorepo, and it is showing bottlenecks etc.
  - Contribution experience so far?
    - Could use more written documentation about, e.g., how the memo systems works
  - Ali: do we have the information to track why something was rebuilt?
    - Seems like yes.
  - Ali: could this be useful for giving insight into https://github.com/ocaml/dune/pull/14492
  - Nat: Will be doing a write up and public demo when internship ends
- On the package dependency issue blocking the release 
  - https://github.com/ocaml/dune/issues/15511
  - Ali has patch that takes library closure, but requires a month of duplicated code and "monkey patching"
  - Now inclined to revert the depends change, to unblock release, than reintroduce with transitive closure semantics
    - This will set us back on https://github.com/ocaml/dune/issues/8652