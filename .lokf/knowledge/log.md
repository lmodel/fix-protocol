# Change Log

## 2027-01-02

* **Changed**: the catalogue's counts follow FIX Latest's move to extension pack 314 (`src/fix_protocol/data/`, `docs/index.md`), and `tests/upstream_departures.yaml` now names three departures, not two.
* **Changed**: the schema's pinned version and source follow FIX Latest's move to extension pack 314 (`src/fix_protocol/schema/fix_protocol.yaml`).
* **Changed**: lmodel/fix-orchestra released v0.1.0, so its adapt copy now joins the neighbours (31, not 30) and `tests/test_mappings.py` checks the schema's `fix_orchestra:` mappings against it.
* **Changed**: the pinned upstream commit moved to `76ea2b3` (`scripts/upstream_pins.tsv`), matching FIX Latest's move to extension pack 314.
* **Changed**: FIX Latest at extension pack 314 breaks three departures, not two; the raw-data length departure (EncodedMDEntryStatusText) is gone, replaced by two duplicate-identifier departures in TransferRejectReasonCodeSet.
* **Changed**: the workflow reads the ktl pin directly from `.lokf/pyproject.toml`, not from the librarian workflow (`.github/workflows/knowledge-sync.yaml`).
* **Rewrite**: the rule list now follows `tests/fix_rules.py`'s full set and `docs/about.md`'s current wording; FIX Latest now breaks the identifier-uniqueness and added-version rules, not the MsgType-correspondence and raw-data-length rules, since `tests/upstream_departures.yaml` replaced one departure with two new ones.
* **Changed**: FIX Latest's file now carries 21,677 documentation elements, not 29,430, per `NOTICE` and `tests/test_own_words.py`.
* **Changed**: the schema's version follows FIX Latest's move to extension pack 314 (`src/fix_protocol/schema/fix_protocol_core.yaml`).
* **Changed**: step 3 follows CONTRIBUTING.md's current checklist, `just test` then the pre-commit hooks; `just lint` is no longer in that checklist.
* **Changed**: FIX Latest's pinned edition moved to extension pack 314, created 2026-11-13 (`src/fix_protocol/data/repository.yaml`).

## 2026-11-15

* **Changed**: sources and text follow the move of `.github/release` to `.release`.
* **Changed**: The concepts that state the project's Python floor or its test matrix say 3.11, since the project no longer supports Python 3.10.
* **Changed**: The documentation site names the one old mkdocs address `website/site.toml` redirects, and says where the Hugo site keeps the schema's `elements/` addresses.
* **Changed**: The concepts that cite the knowledge website describe the Hugo site that replaced the Astro one, set by `website/site.toml`.

## 2026-11-06

* **Changed**: `lokf.yaml` and `fix-protocol.yaml` moved into `.lokf/schema/`, where KTL v0.62.0 keeps a sidecar's schema files, and the concepts that name them follow.

## 2026-11-05

* **Prose**: reworded 15 concept bodies in plain English. No fact, link, number or frontmatter changed.
* **Updated**: Rules beside the schema, which now lists the rules FIX Latest breaks.
* **Added**: The FIX Latest LinkML schema.
* **Added**: The core module.
* **Added**: The data dictionary module.
* **Added**: The message structure module.
* **Added**: The catalogue.
* **Added**: The copy of FIX Latest.
* **Added**: The adapt copy.
* **Added**: The neighbour copies.
* **Added**: The example data.
* **Added**: Where FIX Latest breaks its own rules.
* **Added**: Orchestra 1.0's names.
* **Added**: The generated artefacts.
* **Added**: PreTrade.
* **Added**: SingleGeneralOrderHandling.
* **Added**: Price.
* **Added**: SideCodeSet.
* **Added**: Buy.
* **Added**: Symbol.
* **Added**: Instrument.
* **Added**: Parties.
* **Added**: Heartbeat.
* **Added**: The converter.
* **Added**: The upstream check.
* **Added**: Documentation site.
* **Added**: Build and test (main.yaml).
* **Added**: Lint and docs (lint-and-docs.yaml).
* **Added**: Upstream watch (upstream-watch.yaml).
* **Added**: Semantic release (semantic-release.yml).
* **Added**: Knowledge librarian (knowledge-librarian.yaml).
* **Added**: Knowledge registrar (knowledge-registrar.yaml).
* **Added**: Knowledge release (knowledge-release.yaml).
* **Added**: Knowledge sync (knowledge-sync.yaml).
* **Added**: Knowledge website (knowledge-website.yaml).
* **Added**: FIX Latest.
* **Added**: The orchestrations repository.
* **Added**: FIX Orchestra 1.0.
* **Added**: Why the schema holds FIX as records.
* **Added**: What the records leave out.
* **Added**: Rules beside the schema.
* **Added**: Mappings.
* **Added**: Extension pack.
* **Added**: Record identifier.
* **Added**: Departure.
* **Added**: Regenerate and test.
* **Added**: Move to a new extension pack.
* **Added**: Validate a catalogue file.
* **Added**: Release.
* **Added**: AI covenant.
* **Added**: License and attribution.
* **Added**: Security policy.
* **Added**: Knowledge sources map.
* **Initialization**: Scaffolded the LOKF bundle for fix-protocol. Real concepts
  to follow.
