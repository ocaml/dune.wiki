# Agenda

- Releasing 3.25
- 

# Meeting

Attendees: Ali, Marek, Ambre, Ali, Sudha, Shon

- Releasing 3.25
  - Shon would like to get https://github.com/ocaml/dune/issues/15642 in release, but don't think we should block on it.
- Overlapping Dependencies in Lock Directory ("in and out problem"): https://github.com/ocaml/dune/issues/8652
  - Ali sketching out new proposed architecture
    - Currently, we have a bunch of special case logic around fetching and building packages
      - Currently, e.g., we have no straight-forward way of querying what libraries a single package from the lock directly provides
    - All packages have their sources loaded directly, into underscore build
    - This allows adding dune-build projects loading sources directly
      - non-dune opam packages get built with special treatment
    - Benefits:
      - Can dogfood dune
      - Can build odoc on the whole workspace
      - Builds can be incremental even on the package deps, and are much faster as a result
      - This will make achieving first class cross-compilation much easier
      - Shon: should also let us explore a promotion mechanism from deps to 
  - Ali: This work taken a lot more time than expected
    - Shon: I did expect it would take this order, since it calls for a redesign and refactor of most of the package management architecture
    - We think this is warranted and necessary to get good quality, extensible, maintainable outcomes from the package management
  - The incrementality will not apply
  - "Install packages" vs. "lock directory packages":
    - E.g., for the ocaml systems compiler
  - Shon, can we not get caching between projects using the same ocaml version
    - Ali: currently we cannot reliably, the digest is being changed for reasons we don't understand, and invalidating the cache
    - Shon: IMO we should really aim to address this at some point, but clearly it will involve a spike to investigate and discover possible solutions
    - Ali: two ways to investigate -- (1) diagnose why we the digests are being invalidated and see if we can figure out why they are being invalidated/changed; (2) we can investigate dunifying the compilers, which would let us get incremental rebuilds also on the compiler, essentially letting us reuse any work that had not changed in the compiler sources (which would be all of it if when the compiler version has not changed)
    - Ali: an alternative to caching that would let us save compiler rebuilds is to support using a compiler provided by the environment (e.g., managed by opam or installed from distro package managers)
- Odoc3 support: https://github.com/ocaml/dune/issues/14763
  - https://github.com/ocaml/dune/issues/16363
  - https://github.com/ocaml/opam/discussions/7112
- Dev tools:
  - Inital user-stories PR reviewed (more input can be added, but we will merge immanently, and can extend later) : https://github.com/ocaml/dune/pull/16411/changes
  - Draft PR of discretionary tools stanza: https://github.com/ocaml/dune/pull/16411/changes
    - Proposes high-level API for configuration, and an implied data model
    - Ready for input
  - Question about building and running utop in the dune repo, it currently doesn't work due to conflicting package names
    - Sudha: this would happen in any package that has a local version of one of utop's dependencies
    - We think getting utop support via tool management for dune may be a very good target for exploring and validation the implementation work
    - Ali: possible that the utop rules may just need to be improved
    - Shon: Digression on dune's lack of any extensible mechanism for reusable rules
      - How this means any reusable rules end up needing to be hard-coded extension to dune (e.g., for Rocq, odoc, melange)
      - This then adds to our dev and maintenance burden
      - Makes it harder for people to make dune work for their use cases
        - People end up needing dynamic rules, falling back to make, delegating stuff to bash etc.
      - It also means we don't have pressure to find a reusable abstraction for our own rules
    - Ali and Marek also discuss down-sides of having more extensible rules:
      - People will probably write "bad" rules that are hard to optimize or are not principled
      - Could create maintenance burden to support the (maybe bad?) rules people write
      - We don't have good abstractions for this available yet
