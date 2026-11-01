---
name: Instruction-File Layer Schema
version: 0.2.0
status: draft
last_changed: 2026-11-01
---

# Instruction-File Layer Schema

*Process document. Audience: a scholar or practitioner who keeps AI-assistant instruction files (for example `CLAUDE.md`, `AGENTS.md`) across several projects.*

This document is **not a protocol**. The constitutive rule in [`CONTRIBUTING.md`](CONTRIBUTING.md) admits a protocol only with an empirical anchor in documented practice, and it was first filed (version 0.1.0) on the day the conversion of the project files began; by the end of that day five had been converted and a sixth in part. It is filed as a *Process* document, status `draft` (proposed, not yet adopted), until it has been applied more widely and read by someone other than its author. See [`GOVERNANCE.md`](GOVERNANCE.md), Document Classes.

*Provenance.* The question came from the maintainer; the layer model and this text were drafted by the assistant, and the maintainer had the document filed as this draft. The optional section "Data and consumers" was developed jointly.

---

## 1. Problem

Instruction files grow by accumulation. Rules, procedures, project descriptions, backlogs and dated status notes end up in the same file, although they are needed at different times and go stale at different speeds. Two consequences were observed in one working environment; a third follows from how the files are loaded:

- **Open items in two places.** In seven of ten project instruction files, an "open threads" section stood beside the project's own backlog file. In one of them, the section listed as open an item that had already been done.
- **Statements about other projects.** In one file, the section on cross-references said of two other projects that something was still to be written; the conversion plan marked this for correction.
- **Cost in every session.** Procedures that apply only at session start or end, and tool-specific footnotes, are loaded into every session at user level, whether or not the session needs them. The size of this effect was not measured.

## 2. The placement rule

Every piece of information has exactly one place. The place follows two questions:

1. **Who needs it?** Every session, one project, one task, or a reader of a shared repository.
2. **How fast does it age?** A rule, a procedure, or a state.

**State never goes into an instruction file.** Status, resume points, open items, counts and anything carrying an "as of" date belong in the project's state file, which exists to be updated.

## 3. The layers

| Layer | Holds | Does not hold |
|---|---|---|
| **User-level instruction file** | role, communication style, language, principles, confidentiality boundaries, routing rules, pointers | procedures, project descriptions, anything with an "as of" date |
| **Procedure** (a skill, that is, stored instructions the assistant loads when a task calls for them; a hook, that is, a script the tool runs on an event such as the start of a session; or a document read on demand) | session start and end, tool-specific notes | rules every session needs |
| **Project instruction file** | identity and purpose, deviations from the user-level boundaries, structure, project rules, vocabulary pointer, cross-references, data and consumers (optional) | open items, current state, copies of user-level text |
| **State file** (per project) | status line, resume point, backlog | rules |
| **Repository instruction file** | purpose, boundaries (complete in itself), structure, versioning, rules for assistants, licence | personal material, pointers to private paths |
| **Memory** (one location) | facts about the person, feedback | project state |
| **Membership list** (one location) | which projects exist | — |

## 4. Project-file skeleton

A header line pointing to the state file's status line, then, in order:

1. Identity and purpose
2. Confidentiality boundary (only what deviates from the user level)
3. Structure
4. Project rules
5. Vocabulary or glossary pointer
6. Cross-references
7. *(optional, for projects that hold or produce data)* **Data and consumers:** where the raw data lives, what is derived from it and by what, and which other projects consume it. Raw data stays separate from derived data. A consumer reads from the supplier (the project that holds the data) and does not write into it; a change it needs becomes an item in the supplier's state file.

A project file may keep a short section pointing to where backlog, status and results live. It does not keep them.

## 5. Repository-file skeleton

For files read by assistants working in a shared or public repository, the existing pattern is kept: purpose, confidentiality boundaries, what stays outside the repository, structure, versioning, rules for assistants, licence. A repository file names no path into a private location. It may link to publicly reachable resources; what stays private is described, not linked.

## 6. Converting an existing file

One file at a time, bottom-up from the most specific files to the user level:

1. Assign every section a target layer: *stays / state file / procedure / user level / delete*.
2. Show the assignment as a table to the person who owns the file. Edit only after approval.
3. Move backlog items to the state file *before* deleting them from the instruction file. Where an item already exists there, delete only the copy.
4. Check every statement about another project against that project's own record. A statement found false is corrected or removed, not carried over.
5. Report line counts **with and without blank lines**. A count taken without saying which was used cannot be compared.
6. Content that appears in two or more project files in the same form moves once to the user level; the project files keep only the deviation.

## 7. Checks that a script can perform

- Required sections (§4) are present in each project file.
- No section titled *open threads*, *current state*, or carrying a dated "as of" in its heading.
- Where the optional section "Data and consumers" is present: every path it names exists, and every consumer it names is a project in the membership list.
- Repository files contain no paths into private locations.
- Every item removed from an instruction file is findable at its new location.

The script is not part of this document. In the maintainer's environment a script performs the first four checks; for the required sections it recognises four of the six by their headings, and in "Data and consumers" it recognises a consumer only when its name is a single word set in bold. The last check is done by whoever converts the file. A rule in an instruction file that no check or person can verify is a wish; this section names who or what performs each check.

## 8. Relation to the protocols

- [`protocols/read-write-boundary-protocol.md`](protocols/read-write-boundary-protocol.md): a hand-maintained derived field is a drift bug. A status line copied into an instruction file is such a field.
- [`protocols/provenance-protocol.md`](protocols/provenance-protocol.md): a statement about another's material carries, beside its source, the date on which it was checked. This schema adds that the source of a statement about another project lies in that project (§6, step 4).

## 9. Evidence and limits

- **Observed in:** one working environment of one maintainer (ten project files, seven repository files). The findings in §1 come from a survey of the ten project files before conversion and from the conversion plan for one of them. The assistant checked the counts in §1 and §9 against these records; the checks are the assistant's.
- **Not tested:** by anyone else, in other tool ecosystems, or over time. As of 2026-10-31 the optional section "Data and consumers" (added in 0.2.0) stands in three project files. Whether the skeleton in §4 fits projects of a different kind is open.
- **What would revise it:** a project that cannot be expressed in the six required sections without losing information; a state that must be stated in an instruction file because no state file exists; a check in §7 that produces false positives on legitimate content.
- **What it does not claim:** that shorter files produce better assistant behaviour. That was not measured.
