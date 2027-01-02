---
type: FixCodeSet
id: https://w3id.org/lmodel/fix-protocol/knowledge/fix-latest/side-code-set
genre: reference
title: SideCodeSet
description: The code set of field 54, Side, record `fix_code_set:54`, whose values are single characters, written as a concept of type `FixCodeSet` without its codes.
resource: src/fix_protocol/data/code-sets.yaml
derivedFrom:
  - https://w3id.org/lmodel/fix-protocol/knowledge/datasets/catalogue
code_set_datatype: fix_datatype:char
added_in: FIX.2.7
sources:
  - id: src-fix_protocol-data-code-sets.yaml
    resource: src/fix_protocol/data/code-sets.yaml
    title: the record fix_code_set:54
  - id: readme.md
    resource: README.md
    title: Knowledge Trust Ladder (KTL)
generated:
  by: process:ktl-librarian
  at: "2026-11-06T21:20:28Z"
status: draft
verified:
  - by: process:ktl-librarian
    at: "2027-01-02T12:33:12Z"
---

# SideCodeSet

SideCodeSet lists the values of field 54, Side, and its codes are of datatype char. The catalogue holds its 17 codes. This concept leaves them out, since each would be a concept of its own.[^src-fix_protocol-data-code-sets.yaml]

The keys beside LOKF's are the catalogue's own for `fix_code_set:54`. `lokf validate` checks them against `.lokf/schema/fix-protocol.yaml`.[^readme.md]

[^src-fix_protocol-data-code-sets.yaml]: src/fix_protocol/data/code-sets.yaml, the record fix_code_set:54
[^readme.md]: README.md, Knowledge Trust Ladder (KTL)
