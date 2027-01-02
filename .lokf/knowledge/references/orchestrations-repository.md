---
type: Reference
id: https://w3id.org/lmodel/fix-protocol/knowledge/references/orchestrations-repository
genre: reference
title: The orchestrations repository
description: FIXTradingCommunity/orchestrations on GitHub, licensed under the Apache License 2.0, which publishes FIX Latest as `FIX Standard/OrchestraFIXLatest.xml` and which the upstream watch compares each week.
resource: upstream/LICENSE
source:
  - https://github.com/FIXTradingCommunity/orchestrations
sources:
  - id: scripts-upstream_pins.tsv
    resource: scripts/upstream_pins.tsv
    title: the header
generated:
  by: process:ktl-librarian
  at: "2026-11-05T19:39:39Z"
status: draft
verified:
  - by: process:ktl-librarian
    at: "2027-01-02T12:33:12Z"
---

# The orchestrations repository

`upstream/` copies the FIX Latest file and the repository's licence from it at the commit the pins name.[^scripts-upstream_pins.tsv]

[^scripts-upstream_pins.tsv]: scripts/upstream_pins.tsv, the header
