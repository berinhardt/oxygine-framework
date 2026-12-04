# Coding standards — oxygine-framework fork

This is our fork of oxygine-framework, patched on branch `ConectaGames-AI`.
These are judgement calls for changes here. The superproject's
`CODING_STANDARDS.md` is the outer reference for repo-wide rules, and accepted
ADRs outrank both.

- Follow upstream style. Match the surrounding file's naming, formatting,
  error handling and C++ level before introducing a pattern of your own.
- Keep a local patch minimal and reviewable. Change the smallest set of files
  that proves the fix, and keep behaviour changes separate from refactors.
- No public API without a consumer. A new header, type or exported function
  lands with the call site that needs it, not as a generic hook for later.
- Keep the fork buildable on its own. A change must configure through this
  fork's `CMakeLists.txt` and the platform projects it ships, without relying
  on the superproject's build tree.
- Respect the engine's existing layers: scene graph, resources and tweens stay
  behind their current interfaces, so a patch reads as upstream code.
- Do not edit `libs/` or `3rdPartyTools/` as a shortcut. Fix the integration
  point here and leave vendored sources to their owners.
- Record the consumer and the platform you verified in the commit message.
