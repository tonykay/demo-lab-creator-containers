# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

An introductory-level Red Hat Showroom lab: "Introduction to Containers" — a 4-module hands-on workshop teaching container fundamentals with Podman, Buildah, and Skopeo. Built on the Showroom Nookbag template.

## Build & Preview

```bash
# Local preview with Podman (preferred)
podman run --rm --name antora -v $PWD:/antora -p 8080:8080 -i -t ghcr.io/juliaaano/antora-viewer

# SELinux systems — append :z
podman run --rm --name antora -v $PWD:/antora:z -p 8080:8080 -i -t ghcr.io/juliaaano/antora-viewer

# Direct Antora build (requires node/npm)
npm i -g @antora/cli@3.1 @antora/site-generator@3.1 @sntke/antora-mermaid-extension@0.0.9 @andrew-jones/antora-tabs-extension
antora --fetch site.yml
# Output goes to ./www/
```

CI builds via GitHub Actions on push/PR to `main` when `content/**`, `site.yml`, or the workflow file changes. The workflow overrides the UI bundle URL for gh-pages and adds Lunr search.

## Architecture

This is an **Antora site** — a static site generator for AsciiDoc documentation.

- `site.yml` — Antora playbook: defines content sources, UI bundle, and extensions (mermaid, tabs)
- `ui-config.yml` — Showroom split-pane UI config: tab layout, terminal/console tabs, panel width
- `content/antora.yml` — Antora component descriptor: nav references, AsciiDoc attributes (credentials, hostnames, `{guid}`)
- `content/modules/ROOT/nav.adoc` — Left-sidebar navigation tree
- `content/modules/ROOT/pages/` — All lab content pages (AsciiDoc)
- `content/modules/ROOT/assets/images/` — Screenshots and diagrams (create as needed)
- `examples/` — Reference templates for workshop and demo content patterns

## Content Conventions

### AsciiDoc Patterns for Showroom

- **Executable commands**: Use `[source,role="execute"]` on source blocks — this renders a copy-to-terminal button in the Showroom UI
- **Images**: Use `link=self` (no `window=blank`) for lightbox popout on images/SVGs
- **Credential examples**: No trailing period after credential values
- **Admonitions**: No blank line after `====` delimiter (breaks attribute substitution)
- **Mermaid diagrams**: Pre-render as SVGs for split-panel readability; raw Mermaid is supported via the antora-mermaid-extension but renders poorly in narrow panes
- **Variable injection**: Use `{attribute_name}` syntax (single curly braces) for Antora attributes defined in `content/antora.yml`; these are injected at render time with real environment values

### Workshop Module Structure

Pages follow numbered naming: `index.adoc`, `01-overview.adoc`, `02-details.adoc`, `03-module-01.adoc`, etc. Navigation order is controlled by `nav.adoc`, not filenames — but the numbering convention keeps the filesystem browsable.

Each module uses the storytelling framework: second-person narrative, personal stakes, progressive skill building, and module summaries with "what you learned" / "key takeaways" / "next steps" sections.

### Lab Content Scope (4 Modules)

1. **Module 1**: Container fundamentals — running, inspecting, and managing containers with Podman
2. **Module 2**: Building container images — Containerfiles and Buildah
3. **Module 3**: Container image management — registries, tagging, and Skopeo
4. **Module 4**: Multi-container applications — Podman pods and compose

## Beads Issue Tracker

This project uses **bd (beads)** for issue tracking. Run `bd prime` for workflow context.

```bash
bd ready              # Find available work
bd show <id>          # View issue details
bd update <id> --claim  # Claim work
bd close <id>         # Complete work
```

Use `bd` for ALL task tracking — not TodoWrite, TaskCreate, or markdown TODOs.
