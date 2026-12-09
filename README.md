# Graph for WP Devs

**A map of WordPress core for AI coding agents and the developers who work with them.**

Graph for WP Devs publishes a ready-made code knowledge graph for each official WordPress release. Pick the pack for your WordPress version, ask it how core fits together, and read only the source files that matter.

```text
official WordPress release → Graphify analysis → versioned graph pack → your agent, CLI or tool
```

![Terminal demo: graphify explain shows what wp_insert_post calls in the WordPress 7.2 pack, with a source location for each connection](assets/demo.gif)

## Why this exists

Ask an AI coding agent what calls `wp_insert_post` and it searches and reads WordPress core to work out the answer. The next session does the same work again. So does every other developer's agent.

WordPress core for a given release is the same for everyone. Graph for WP Devs analyses each release once with [Graphify](https://graphify.com/) and publishes the result as a versioned, checksummed pack. Claude Code, Codex, Gemini CLI, a shell script or your own tool can all read the same `graph.json`.

## Try it in a minute

You need Git, curl, jq, tar, Python 3.11.5+, [uv](https://docs.astral.sh/uv/), and either `sha256sum` or `shasum`.

```bash
uv tool install graphifyy
git clone https://github.com/deshabhishek007/graph-for-wp-devs.git
cd graph-for-wp-devs
./scripts/query.sh latest "wp_insert_post"
```

`latest` resolves to the newest stable release through WordPress.org's version-check API. The query returns the functions and files connected to `wp_insert_post`, each with its source location:

```text
NODE wp_insert_post() [src=wp-includes/post.php loc=L4839 community=Community 3]
NODE wp_after_insert_post() [src=wp-includes/post.php loc=L6217 community=Community 3]
NODE wp_insert_attachment() [src=wp-includes/post.php loc=L7015 community=Community 124]
NODE wp_update_post() [src=wp-includes/post.php loc=L5568 community=Community 3]
...
```

To target a specific release, name it:

```bash
./scripts/query.sh 7.1.5 "WP_Query"
```

## Available packs

| WordPress | Nodes | Edges | Source files verified |
| --- | ---: | ---: | ---: |
| [7.2](packs/wordpress/7.2/) | 26,701 | 67,205 | 4,127 |
| [7.1.5](packs/wordpress/7.1.5/) | 25,323 | 64,422 | 3,783 |
| [7.1.4](packs/wordpress/7.1.4/) | 25,311 | 64,370 | 3,782 |
| [7.1.3](packs/wordpress/7.1.3/) | 25,305 | 64,342 | 3,782 |
| [7.1](packs/wordpress/7.1/) | 25,300 | 64,292 | 3,782 |
| [7.0.4](packs/wordpress/7.0.4/) | 24,730 | 63,053 | 3,945 |
| [7.0.3](packs/wordpress/7.0.3/) | 24,730 | 63,050 | 3,945 |

Every pack was built with Graphify 0.9.129. The `packs/wordpress/` folder is the source of truth; each pack's `manifest.json` records these figures. Need a release that is not listed? [Open an issue](https://github.com/deshabhishek007/graph-for-wp-devs/issues) or build it yourself with the steps below.

## Who it is for

- **Plugin and theme developers** who use an AI coding agent and want its answers about core to start from structure, not from a fresh search.
- **Tool builders** who want versioned WordPress core data for an MCP server, an IDE extension or a CLI, with a manifest and schema they can validate.
- **Anyone learning core** who wants to see what a function calls, what calls it, and which file it lives in.

## What you can ask

A few Graphify commands cover most questions. Each takes the pack's `graph.json`.

```bash
# Where is it defined, and what calls it? One file:line per result.
graphify def "wp_insert_post" --graph packs/wordpress/7.2/graph.json
graphify callers "wp_insert_post" --graph packs/wordpress/7.2/graph.json

# What is this symbol and what is it connected to?
graphify explain "WP_REST_Server" --graph packs/wordpress/7.2/graph.json

# What surrounds this topic?
graphify query "wp_remote_get HTTP transport" --graph packs/wordpress/7.2/graph.json

# How are two symbols connected?
graphify path "register_rest_route" "WP_REST_Server" --undirected --graph packs/wordpress/7.2/graph.json
```

`explain` output looks like this:

```text
Node: WP_REST_Server
  Source:    wp-includes/rest-api/class-wp-rest-server.php L48
  Degree:    41

Connections (41):
  --> .serve_request() [method] [EXTRACTED] wp-includes/rest-api/class-wp-rest-server.php:L333
  --> .dispatch() [method] [EXTRACTED] wp-includes/rest-api/class-wp-rest-server.php:L1224
  ...
```

Graphify tags each relationship as `EXTRACTED` (read directly from the code) or `INFERRED`. Treat inferred links as leads to check in the source.

For a broad view of a release, read the pack's `GRAPH_REPORT.md`.

## Use it with Claude Code, Codex or Gemini CLI

The project-scoped integrations are committed, so there is nothing to configure. Codex reads `AGENTS.md` and `.codex/`, Claude Code reads `CLAUDE.md` and `.claude/`, and Gemini CLI reads `GEMINI.md` and `.gemini/`. Start your agent from the repository root:

```bash
codex   # Codex CLI
claude  # Claude Code
gemini  # Gemini CLI
```

Then ask a version-specific question:

```text
For WordPress 7.2, use the matching graph pack to explain what calls
wp_insert_post, then inspect source only where static analysis is insufficient.
```

All three agents read the same `packs/wordpress/<VERSION>/graph.json`. There is no separate graph format per agent. See the examples for [Codex](examples/codex/README.md), [Claude Code](examples/claude-code/README.md) and [Gemini CLI](examples/gemini/README.md).

The intended flow is:

```text
target WordPress version → matching pack → Graphify query → targeted source inspection
```

Maintainers can regenerate the committed integrations with Graphify's installer:

```bash
graphify install --project --platform codex
graphify install --project --platform claude
graphify install --project --platform gemini
```

After regeneration, review hook command paths before committing so they stay portable across machines.

## Use it from your own project

The committed integrations only apply when an agent starts inside this repository. An agent working in your plugin or theme repository does not know the packs exist until you tell it.

Clone this repository once, anywhere on your machine. Then add a few lines to your project's `CLAUDE.md`, `AGENTS.md` or `GEMINI.md`, replacing the path with your clone's location:

```markdown
## WordPress core questions

Pre-built WordPress core knowledge graphs are at /path/to/graph-for-wp-devs.
Before searching or reading WordPress core source:

1. Find the target WordPress version (`wp core version`, or `$wp_version`
   in `wp-includes/version.php`).
2. Run `/path/to/graph-for-wp-devs/scripts/query.sh <VERSION> "<question>"`.
3. Read core source only where the graph is not enough. Graph relationships
   are static and do not prove runtime behavior.
```

`query.sh` works from any directory. If no pack exists for that version, it stops with an error and names the build command; it does not fall back to another version.

## What is in a pack

Every `packs/wordpress/<VERSION>/` directory contains:

| File | Purpose |
| --- | --- |
| `manifest.json` | Version, provenance, tool version, licences, statistics and file hashes |
| `graph.json` | Graphify's machine-readable graph |
| `GRAPH_REPORT.md` | Human-readable architecture report |
| `checksums.sha256` | Integrity hashes for pack content |
| `TEST_RESULTS.md` | Representative query results and limitations |

The public contract is [schema/manifest.schema.json](schema/manifest.schema.json). A third-party tool should select a version, validate the manifest, verify the hashes, and then read the file named by `files.graph.path`. The graph stays in Graphify's native format; no LLM-specific copy is created.

## Why you can trust a pack

- **Official source only.** `download-wordpress.sh` fetches the release archive from `wordpress.org` and extracts it without modification.
- **Every file checked.** Each extracted core file is verified against WordPress.org's checksum API. The archive's Content-MD5 is validated when the server supplies it.
- **No LLM in the build.** Graphify runs local, code-only AST extraction, and the clustering step makes no LLM calls. No API key is needed.
- **Core only.** `wp-content/plugins` and `wp-content/themes` are excluded from analysis.
- **Checked on every change.** CI validates each manifest against the schema, re-checks the SHA-256 hashes, and runs a `graphify explain` lookup against every pack.

## Build a pack yourself

```bash
./scripts/build-pack.sh latest
./scripts/verify-pack.sh latest
```

Replace `latest` with any stable version, for example `7.1.5`. Pre-releases, nightly builds, trunk and invalid versions are rejected; the scripts never fall back to a different version. A build took about two minutes per release on an 8 GB MacBook.

Pristine source, archives, provenance records and temporary workspaces stay under ignored `build/` paths. After a local build, the matching source is at `build/sources/` for when you need exact implementation details.

### Reproducibility

The manifest's `generated_at` field changes between ordinary builds. Set `SOURCE_DATE_EPOCH` to make it deterministic:

```bash
SOURCE_DATE_EPOCH=0 ./scripts/build-pack.sh 7.2
```

Graphify's community clustering is not byte-for-byte deterministic, even with the same source, tool version and environment. In the first WordPress 7.0.3 comparison, node and edge counts were stable while the community count, assignments, report and graph SHA-256 changed. See [REPRODUCIBILITY.md](REPRODUCIBILITY.md).

## Map and hands

Graph for WP Devs is the map: architecture, relationships, call paths, code structure and version-specific context. A runtime WordPress MCP is the hands: live-site access, file and database changes, PHP execution, plugin activation and runtime testing.

```text
                   AI agent
                      │
             ┌────────┴────────┐
             ▼                 ▼
     Graph for WP Devs      Runtime MCP
        "How WP works"    "Actual WP site"
             └────────┬────────┘
                      ▼
                implement/test
```

The two complement each other. This project does not replace Novamira or another runtime WordPress MCP. A future MCP layer here should stay a thin consumer of versioned packs, exposing operations such as symbol lookup, neighbours, callers, callees and paths.

## Limitations

A graph relationship does not prove runtime behavior. Static analysis can be incomplete around:

- hooks and dynamic hook names;
- `call_user_func`, closures, reflection and runtime callbacks;
- generated class and function names, and dynamic includes;
- database-driven behavior;
- plugin and theme interactions.

Use targeted source inspection, and a live WordPress environment where correctness depends on runtime state.

## FAQ

**Do I need an API key or a paid service?**
No. Querying a pack and building one both run locally.

**Is this WordPress documentation?**
No. It is structural data extracted from core code. It is also not a live WordPress runtime, a database tool or an AI model.

**Does it cover plugins, themes or WooCommerce?**
No. Packs cover WordPress core only.

**Which WordPress versions are supported?**
Official stable releases with published checksums. Alpha, beta, RC, nightly and trunk builds are excluded.

**Can I use the packs in my own tool?**
Yes. Validate `manifest.json` against the schema, verify the hashes, and read `graph.json`. Pack data is GPL-2.0-or-later; the scripts and schema are Apache-2.0.

**Is it tied to one AI vendor?**
No. The pack is plain data. Any agent or program that can read JSON or run the `graphify` CLI can use it.

## Contributing, security and licences

Contributions to scripts, schemas, documentation and versioned packs are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md), [SECURITY.md](SECURITY.md) and [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

Repository tooling is licensed under Apache-2.0. WordPress-derived pack data records WordPress's GPL-2.0-or-later provenance in each manifest. Graphs and reports are generated with [Graphify](https://github.com/Graphify-Labs/graphify) (Apache-2.0).

If a pack saved you a search, star the repository so other WordPress developers can find it.
