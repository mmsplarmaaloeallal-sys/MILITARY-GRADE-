# Auctor Atlas

A universal reality renderer in a single self-contained HTML file: `auctor-atlas.html`.

Open the file in any modern browser. No installation, no build step, no npm, no server, no external libraries, no CDN, no internet access.

## What it does

Paste anything into the input panel — plain text, Markdown, Mermaid, JSON, YAML, MKC records, Auctor records, or mixed documents. The format is detected automatically (JSON → YAML → Mermaid → MKC → Auctor → natural language; first match wins, natural language is the fallback) and everything normalizes into one canonical `RealityGraph` that the renderer operates on. RealityGraph is the source of truth; every import dialect is just a view.

## Features

- **8 projection views** (hotkeys `1`–`8`): Authority, Knowledge/MKC, Timeline, Relationship, Dependency, Domain, Provenance, Epistemic. Changing view only changes rendering, never the data.
- **Authority colors**: gold = sovereign, orange = warrant, blue = worker, red = custodian, purple = archivist, green = domain.
- **MKC types**: Claim, Evidence, Decision, Proposal, Implementation, Question, Risk, Dependency, Concept.
- **Epistemic status** mapping with pulsing disputed nodes and fading unknown nodes; **lifecycle rings** (verified, implemented_unverified, archived, rejected, superseded, unreviewed) visible without opening the inspector.
- **Timeline engine**: detects `timestamp` / `date` / `captured_at` / `created_at` / `modified_at`, draws a chronological axis with clickable connected events.
- **Provenance explorer**: inspector shows origin, evidence, authority chain, revision history, relationships, and timeline position for any node.
- **Interaction**: pan, zoom (wheel / pinch), drag nodes, double-click to focus a neighborhood, right-click to collapse/expand subgraphs, live search filtering.
- **Clustering strategies** (switchable): by domain, relationship density, status, authority lineage, provenance. Domain view renders containers.
- **Witness Ledger mode**: renders `actor / action / timestamp / warrant / result` records as an operational timeline.
- **Natural language parser**: `owns, delegates, depends on, supports, contradicts, implements, belongs to, contains, proposes, decides, verifies, observes, archives` and more, including warrant delegation patterns.
- **Performance**: Canvas 2D rendering with viewport culling, force simulation in a Web Worker (inline, with a same-code main-thread fallback), OffscreenCanvas used when available. Comfortably handles 10k+ nodes / 50k+ relationships — try the "Synthetic 10k stress" sample.
- **Resizable panels**, dark mode native, no page reloads.

## Samples

The input panel ships with a mixed-document demo plus dedicated Auctor, MKC, Mermaid, and 10k-node synthetic samples.
