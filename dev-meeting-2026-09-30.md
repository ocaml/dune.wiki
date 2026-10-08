# Agenda

- job resources (Alizter)
  - https://github.com/ocaml/dune/pull/16475
- cutting 3.25 alpha today (Alizter)

# Meeting notes

Attendees: Chukwuma Akunyili, @Alizter, @Leonidas-from-XIV

## Job resources (@Alizter)

- Generalize locks to make them into finite resource trackers
- Possibly multiple job slots
- Not the same as the jobserver protocol
- Its more so Dune could take multiple job slots per rule
- Then we can make sure that the scheduler does not launch more rules in parallel than then configured concurrency
- Safer than jobserver which breaks if the job tokens are not returned
- There is a 400 line PR by a new contributor: https://github.com/ocaml/dune/pull/16475
- Not 100% related to Dune pkg ("opam stanza") but could be useful
- We can't just switch the `-j` values because that invalidates the cache

## 3.25 (@Alizter)

- Last blocker has been fixed
  * Dependencies need their transitive fixture
  * No goo way to do that automatically
  * Fix goes through library dependencies
  * This fixes the issue that Frama-C reported
  * Revdep run hasn't revealed any other breakages due to this
- Alpha release to be cut and pushed to opam-repository today or tomorrow
- It's been ~1500 PRs since the last release
  * 3.23 was already big and only ~400 PRs
  * Can we do smaller releases?
  * It's not a technical problem, we just didn't want to revert the bin narrowing work and fixing the remaining issues took longer than expected