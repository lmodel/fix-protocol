---
type: Explanation
id: https://w3id.org/lmodel/fix-protocol/knowledge/explanations/rules-and-departures
genre: explanation
title: Rules beside the schema
description: What `tests/fix_rules.py` checks that no JSON Schema can state, such as that each reference resolves and each message opens with the standard header, and where FIX Latest breaks a rule.
resource: tests/fix_rules.py
references:
  - https://w3id.org/lmodel/fix-protocol/knowledge/datasets/upstream-departures
sources:
  - id: tests-fix_rules.py
    resource: tests/fix_rules.py
    title: the module's description
  - id: docs-about.md
    resource: docs/about.md
    title: Rules beside the schema
generated:
  by: process:ktl-librarian
  at: "2027-01-02T12:33:12Z"
status: draft
---

# Rules beside the schema

The rules check what FIX's data keeps and no JSON Schema can state.[^tests-fix_rules.py] Among them:

- each identifier names one record, and each reference names a record that exists;
- no two records of a kind share a name, no two messages share a MsgType, and no two codes of a set share a value or a name;
- each message's MsgType is a code of the MsgType code set, and each code of that set names a message;
- an extension pack comes with its version, and each code set, code, field, component, group and message states the version that added it;
- each message starts with the standard header and ends with the standard trailer;
- a raw-data field names the Length field that gives its length, and no other field names one;
- the field that counts a group's repeats is a NumInGroup, or takes a code set of NumInGroup values;
- a code set's number is the tag of a field that takes it, and some field takes every code set;
- a code of a char, int or Boolean code set has a value of that datatype;
- a category in a section groups messages, a message's category is in a section, and a category of fields holds no message, component or group;
- a field gives a short name in a base category only when it names that category.

FIX Latest breaks two of these rules, and the departures file names each place it does: the MsgType code BQ states no `added`, and two codes of TransferRejectReasonCodeSet reuse the identifiers of two older codes in the set.[^docs-about.md]

[^tests-fix_rules.py]: tests/fix_rules.py, the module's description
[^docs-about.md]: docs/about.md, Rules beside the schema
