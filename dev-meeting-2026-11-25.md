# Agenda

Wednesday, November 25, 15:00–16:00 CET. Join via the public calendar on [Home](Home).

- odoc3 update
- Package management changes (Ali)
  - Runtime dependencies of binaries from packages that aren't always packages (ocaml and ocamlrun)
- Dune 3.25.0 follow-up (Ali)
  - Needs decision on https://github.com/ocaml/dune/issues/17030
  - Autolocking issue https://github.com/ocaml/dune/issues/17127 - Generally future support of lock dirs
- Qualified tools (mefyl)
  - Design and implementation decision on https://github.com/ocaml/dune/pull/17123

# Notes

Attendees: Chukwuma Akunyili, @Alizter, @shonfeder, @tim-ats-d, @mefyl, @puneeth, @xvw, @art-w, @Leonidas-from-XIV, @rgrinberg

## odoc3 update (@tim-ats-d, @xvw, @art-w)

- Good progress
- Most of it is reviewable
- Don't reinvent what already exists because that leads to complicated behavior
- Some of the analysis is re-done - better factor out the analysis part and use only the relevant part
- Would be good if we could get the sidebar change in without a release in between
  * Currently working on a point release, unlikely for a major release
- Rudi and Ali don't have time to review much, but Marek will prioritize
  * However the rules are pretty much contained to odoc, so unlikely to cause a fallout
- Odoc rules shouldn't make compilation slower if you don't use odoc

## Package management (@Alizter)

- Dependencies fail if there is no (findlib) package available for it, e.g. OCaml toplevel
- Happens to user rules
- In the sandbox we don't know which binaries we depend on
- Dependencies should only be tracked on a package level
  * This works but only in the context of package management, not e.g. in an OPAM switch
- Similar problem as @mefyl ran into
- Compiler could be special-cased, but do other packages also require it

## 3.25 followup (@Alizter)

- Users have been using `dialect` in a sort of wrong way as in dialects don't work anymore when using the dedicated stanzas.
  * Should this be supported?
  * The stanzas could be implicitely dialects
  * Is this even a reasonable project setup? Projects shouldn't use both dialects and the explicit stanzas probably
    + Formatting might be a reason
- Autolocking locks for all platforms
  * There is no point in autolocking for different platforms
  * The failure Thomas is seeing is due to separate lockfiles for separate platforms could fail independently but now it is a single lock file and it can't be created if one of the platforms fails
  * Setting was picked by Steven and might need to be reevaluated, but not in a point release

## Qualified tools (@mefyl)

- Code is fine and the refactoring is fine too
- Rudi is not convinced that this is a feature that Dune should have
- Currently the users need to set solver env variables
  * This is somewhat different from other solver variables
  * `with-dev-setup` is not transitive, `with-doc` probably is, but its a user preference
- They need to be special-cased even in the new PR
- `with-doc` transitivity is a user preference
- Currently the entire lock dir is a prerequisite for building anything in the project
- Do people demand a feature like this?
- A simpler version that just configures local packages could be good enough
- No need for solver variable configuration (local, transitive etc)
- We already special-case `with-test` and the semantics are complex
- We want users to only build what they need and not over-build dependencies