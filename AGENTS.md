# Graph for WP Devs guidance

Determine the target WordPress version before answering a WordPress-core question. Select `packs/wordpress/<VERSION>/graph.json` and query it through `./scripts/query.sh <VERSION> "<question>"` or Graphify's `--graph` option before broad source searches.

Use the graph to narrow investigation, then inspect the exact matching WordPress source when implementation detail matters. Static relationships do not prove runtime behavior. Dynamic hooks and hook names, callbacks, `call_user_func`, reflection, generated names, conditional includes, database state, plugins, and themes may require source or runtime verification.

This repository publishes immutable release knowledge, not a graph of its own build scripts. Do not run `graphify update .` for WordPress questions. Codex and Claude Code must consume the same selected pack.

## graphify

This project publishes versioned knowledge graphs under `packs/wordpress/` with god nodes, community structure, and cross-file relationships.

When the user types `/graphify`, use the installed graphify skill or instructions before doing anything else.

Rules:
- Select the pack first: `packs/wordpress/<VERSION>/graph.json`. Pass it to every `graphify` command with `--graph`; without it Graphify looks for `graphify-out/`, which this repository does not have.
- For a precise lookup, use the terse commands (Graphify 0.9.127 or newer). Each result is one `file:line`: `graphify def NAME`, `graphify callers NAME` (add `--depth 2` for callers of callers), `graphify callees NAME`, and `graphify chain FROM TO` for the shortest call path. Write a method as `Class.method`.
- For a broad question, run `./scripts/query.sh <VERSION> "<question>"`. Use `graphify explain "<symbol>"` for one symbol and its neighbours, and `graphify path "<A>" "<B>" --undirected` for how two symbols relate.
- Line numbers refer to the WordPress release the pack was built from. Read source only at the lines returned, from a copy of that exact release; after a local build it is at `build/sources/wordpress-<VERSION>/`.
- `EXTRACTED` relationships were read from the code. `INFERRED` relationships are leads: confirm them in source before relying on them.
- Read the selected pack's `GRAPH_REPORT.md` only for broad architecture review or when the commands above do not surface enough context.
- Published packs are immutable release artefacts. Rebuild them with `./scripts/build-pack.sh <VERSION>`; never run `graphify update .` or use the repository itself as the graph input.
