---
name: Instruction-File Layer Schema
version: 0.4.0
status: current
last_changed: 2026-12-24
---

# Instruction-File Layer Schema

*Process document. Audience: a scholar or practitioner who keeps AI-assistant instruction files (for example `CLAUDE.md`, `AGENTS.md`) across several projects.*

This document is **not a protocol**. The constitutive rule in [`CONTRIBUTING.md`](CONTRIBUTING.md) admits a protocol only with an empirical anchor in documented practice, and it was first filed (version 0.1.0) on the day the conversion of the project files began; by the end of that day five had been converted and a sixth in part. It is a *Process* document. Until 2026-12-23 its status was `draft` (proposed, not yet adopted); on that day the maintainer set it to `current` (in force), after the headings of seven project files had been changed to those of §4 (§9). Earlier versions of this paragraph also made the change depend on a reading by someone other than the author. No such reading is recorded, so `current` says that the maintainer works by this document, not that others have tested it. See [`GOVERNANCE.md`](GOVERNANCE.md), Document Classes.

*Provenance.* The question came from the maintainer; the layer model and this text were drafted by the assistant, and the maintainer had the document filed as a draft. The optional section "Data and consumers" was developed jointly. For version 0.3.0 the maintainer decided that the headings of project files are fixed and that this document fixes them in English; the assistant proposed the list, and the maintainer confirmed which sections are required and what is checked. Nested files and rule registers (§3.1, §3.2) follow a need the maintainer raised. The assistant derived the pattern from a source file of one project, the maintainer decided how a conflict between scopes is handled, and the maintainer has not yet reviewed the wording of those two subsections. For version 0.4.0 the maintainer decided that a register is a file of tab-separated values and that a script checks headings for dates. The assistant proposed the file name, the column names, the permitted values and the way paths are written, and drafted the wording; the maintainer has not yet reviewed these.

*Tools and computing effort.* The sections of §4, their order and which of them are required were proposed on 2026-11-21 in a session of Claude Sonnet 5.5, with German titles. The first text of the changes of version 0.3.0 was written on 2026-12-22 in one session of Claude Sonnet 5.6 and revised afterwards, as described below. That session set the English headings: six repeat the wording of version 0.2.0, two shorten or change it, and *Question log* is new. It also read the two tool documentations cited in §3.1 itself. In a separate check some hours later an agent (Claude Haiku, 39,062 tokens) read the two pages again and confirmed the two statements. Before filing, the text went through three rounds of review on the same day. In the first round one agent (Claude Sonnet, 209,459 tokens) read the text against its sources, and a second agent (Claude Haiku, 57,894 tokens) searched it for words left in German. In the second round two agents (Claude Sonnet, 239,567 and 218,908 tokens) read the revised text against the same sources. In the third round one agent (Claude Sonnet, 237,886 tokens) read the text again against these sources, and one agent (Claude Haiku, 58,949 tokens) searched it again for words left in German. After each round the text was revised in one session of Claude Fable 5.2. The seven agents used 1,061,725 tokens together. After the third revision the text was reviewed twice more, on 2026-12-22 and on 2026-12-23, each time by one agent on Claude Sonnet (245,053 and 244,759 tokens) that read it against the sources and one agent on Claude Haiku (62,317 and 58,514 tokens) that searched it for words left in German. It was revised after each of these two reviews in the same Fable session. All eleven agents together used 1,672,368 tokens. The text has not been reviewed since the last of these revisions. The later changes of 2026-12-23 (the status) and those of version 0.4.0 were written in one session of Claude Opus 5.6; for the register form it worked from a draft made in a session of Claude Sonnet 5.6. The tokens of these two sessions are not recorded. The token totals of the three sessions behind version 0.3.0 (the one that made the proposal, the one that wrote the first text and the one that revised it) are not recorded. This document does not state the models used for versions 0.1.0 and 0.2.0.

---

## 1. Problem

Instruction files grow by accumulation. Rules, procedures, project descriptions, backlogs and dated status notes end up in the same file, although they are needed at different times and go stale at different speeds. Two consequences were observed in one working environment; a third follows from how the files are loaded:

- **Open items in two places.** In seven of ten project instruction files, an "open threads" section stood beside the project's own backlog file. In one of them, the section listed as open an item that had already been done.
- **Statements about other projects.** In one file, the section on cross-references said of two other projects that something was still to be written; the conversion plan marked this for correction.
- **Cost in every session.** Procedures that apply only at session start or end, and tool-specific footnotes, are loaded into every session at user level, whether or not the session needs them. The size of this effect was not measured.

A further need appeared later: work that has to follow rules set by others at several levels. Such a rule changes when its issuer changes it, and an assistant working from a copy cannot tell whether the copy still holds. This is a design requirement; no observed failure prompted it.

## 2. The placement rule

Every piece of information has exactly one place. The place follows two questions:

1. **Who needs it?** Every session, one project, one folder, one task, or a reader of a shared repository.
2. **How fast does it age?** A rule, a procedure, or a state.

**State never goes into an instruction file.** Status, resume points, open items, counts and anything carrying an "as of" date belong in the project's state file, which exists to be updated.

**Rules that others set are not copied into an instruction file.** They go into a rule register (§3.2), and the instruction file points to it.

## 3. The layers

| Layer | Holds | Does not hold |
|---|---|---|
| **User-level instruction file** | role, communication style, language, principles, confidentiality boundaries, routing rules, pointers | procedures, project descriptions, anything with an "as of" date |
| **Procedure** (a skill, that is, stored instructions the assistant loads when a task calls for them; a hook, that is, a script the tool runs on an event such as the start of a session; or a document read on demand) | session start and end, tool-specific notes | rules every session needs |
| **Project instruction file** | identity and purpose, deviations from the user-level boundaries, structure, project rules, vocabulary pointer, cross-references, data and consumers (optional) | open items, current state, copies of user-level text |
| **Nested instruction file** (in a subfolder of a project) | what applies only to work in that folder, pointers to that folder's registers | state, copies of the parent's text, anything that contradicts the parent |
| **Rule register** (per scope, that is, per range of work that one set of rules covers) | rules set by others that bind the work in that scope | the owner's own preferences, state, rules of another scope |
| **State file** (per project) | status line, resume point, backlog | rules |
| **Repository instruction file** | purpose, boundaries (complete in itself), structure, versioning, rules for assistants, licence | personal material, pointers to private paths |
| **Memory** (one location) | facts about the person, feedback | project state |
| **Membership list** (one location) | which projects exist | — |

### 3.1 Nested instruction files

A nested instruction file sits in a subfolder of a project and holds what applies only to work in that folder. The parent file names it under *Structure*. The skeleton in §4 applies to the project file, not to nested files.

Tools differ in how they use such a file. Claude Code loads a subfolder file only once the assistant works with a file in that folder, adds it to the files already loaded without overriding them, and warns that of two contradicting instructions the assistant may pick either ([documentation](https://code.claude.com/docs/en/memory), read 2026-12-22). The AGENTS.md convention gives precedence to the file nearest to the edited one ([agents.md](https://agents.md/), read 2026-12-22). The session that wrote this version read both pages, and an agent read them again on the same day and confirmed the two statements. Both readings were made by an AI assistant. On 2026-12-24 the maintainer stated that they had read both pages themselves and that the two statements are correct. With that reading the verification level in the sense of the [source protocol](protocols/source-protocol.md), §3, rises from `agent-reported` to `deep-read`; it rests on the maintainer's statement, and the day of the reading is not recorded. A nested file therefore must not contradict its parent, because what happens on a contradiction depends on the tool. Where a rule of the parent does not hold in a folder, the parent states the exception.

Splitting a file saves context only when the second file is loaded on demand. An include that expands a file at the start of a session moves the text and still loads it.

### 3.2 Rule registers

A rule register holds rules that others set and that bind the work: for instance the regulations of an institution, the rules of a course, or the instructions for a single piece of work. Each of these is a scope: the range of work that one set of rules covers. A register lives in the folder of the scope it covers. The instruction file of that scope holds no rule text; it points to the register and names the fields of an entry.

| Field | Holds |
|---|---|
| Identifier | stable within the register, so that a text or a check can cite the entry |
| Rule | what is required, permitted or forbidden |
| Source and passage | the document and the place in it |
| Rank | binding / binding force not established / recommendation |
| Verification level | as in the [source protocol](protocols/source-protocol.md), §3 |
| Checked on | the date on which the source was last read |

A register is a file of its own with tab-separated values, encoded in UTF-8. Its name is `rule-register.tsv` or ends in `-rule-register.tsv`, so that a script can tell it from other tables. The first line holds the six column names, in this order and spelling: `id`, `rule`, `source`, `rank`, `verification_level`, `checked_on`. Each further line is one entry, and no field is empty. `rank` takes one of three values: `binding`, `binding force not established`, `recommendation`. `verification_level` takes one of the four levels of the source protocol: `deep-read`, `abstract`, `agent-reported`, `aggregator-only`. `checked_on` is a date written YYYY-MM-DD. The instruction file names the register by its path, set as code and written relative to the project folder, also when the instruction file is a nested one.

A search that found no rule is recorded with the tool, the full query, the date and the hit count ([source protocol](protocols/source-protocol.md), §2.3). It does not show that no rule exists. The check date in a register is no state in the sense of §2: the register is read on demand and updated when the source is read again.

The layers set no precedence between scopes. Where two entries say different things, the person who owns the files decides, one conflict at a time, which entry the work follows. That decision does not change what either issuer requires. The assistant reports the conflict and does not resolve it.

## 4. Project-file skeleton

A header line points to the state file's status line. The level-2 headings are taken from this list and written as shown, including upper and lower case:

| No. | Heading | Required | Content |
|---|---|---|---|
| 1 | `## Identity and purpose` | yes | what the project is and what it is for |
| 2 | `## Confidentiality boundary` | yes | only what deviates from the user level |
| 3 | `## Structure` | yes | folders and files, including nested instruction files |
| 4 | `## Project rules` | yes | the rules of this project, including pointers to its rule registers |
| 5 | `## Vocabulary` | yes | terms, or a pointer to a glossary |
| 6 | `## Cross-references` | yes | other projects and where to look |
| 7 | `## Data and consumers` | no | where the data lives and who reads it (below) |
| 8 | `## Pointers: backlog and status` | no | where backlog, status and results live; the section keeps none of them |
| 9 | `## Question log` | no | where open questions and the decisions on them are recorded |

- **No other level-2 headings.** A section that fits none of these headings becomes a level-3 heading under the listed heading whose content it is closest to.
- **Not compatible with version 0.2.0.** A project file that met 0.2.0 with headings in other words, in another language or in another spelling (capitalisation included) does not meet this list until its headings are renamed. A *Data and consumers* section whose paths are written relative to another folder than the project folder does not meet this version either: 0.2.0 did not say what a path is relative to (§9).
- **A required section with nothing to say** holds one sentence saying so.
- **The headings are English** whatever language the text below them is in, so that a check can compare them literally. A heading carries no date and no attribution; both go into the text.
- **Not compatible with version 0.3.0 for registers.** Version 0.3.0 named the six fields and left the form open. A register kept in another form does not meet this version until it is moved into the form of §3.2.
- **The numbers give the recommended order.** The order is not checked.
- **Outside this skeleton** are projects kept for someone else and archived projects.

*Data and consumers* (for projects that hold or produce data) names where the raw data lives, what is derived from it and by what, and which other projects consume it. Paths are written relative to the project folder. Raw data stays separate from derived data. A consumer reads from the supplier (the project that holds the data) and does not write into it; a change it needs becomes an item in the supplier's state file.

## 5. Repository-file skeleton

For files read by assistants working in a shared or public repository, the existing pattern is kept: purpose, confidentiality boundaries, what stays outside the repository, structure, versioning, rules for assistants, licence. A repository file names no path into a private location. It may link to publicly reachable resources; what stays private is described, not linked. The fixed headings of §4 apply to project files. This version fixes no headings for repository files.

## 6. Converting an existing file

One file at a time, bottom-up from the most specific files to the user level:

1. Assign every section a target: *stays / state file / procedure / user level / nested file / register / delete*.
2. Show the assignment as a table to the person who owns the file. Edit only after approval.
3. Move backlog items to the state file *before* deleting them from the instruction file. Where an item already exists there, delete only the copy.
4. Check every statement about another project against that project's own record. A statement found false is corrected or removed, not carried over.
5. Give each section that stays one of the headings in §4; a section that fits none becomes a level-3 heading under the listed heading whose content it is closest to.
6. Move rules that others set into the register of their scope. A rule whose passage cannot be located is entered as not located; it is not reconstructed from memory.
7. Report line counts **with and without blank lines**. A count taken without saying which was used cannot be compared.
8. Content that appears in two or more project files in the same form moves once to the user level; the project files keep only the deviation.

## 7. Checks

A script can check:

- The header line names the state file and its status line.
- Each required heading of §4 (numbers 1 to 6) is present at level 2, compared literally.
- No level-2 heading outside the list of §4 appears in a project file.
- No heading in an instruction file is titled *open threads* or *current state*, or carries a dated "as of".
- No heading in a project file carries a date or an attribution (§4). A script recognises an attribution only by names it has been given.
- Where *Data and consumers* is present: every path it names exists, and every consumer it names is a project in the membership list.
- Repository files contain no paths into private locations.
- Every nested instruction file is named in the parent's *Structure* section.
- Every register an instruction file points to exists and has the form of §3.2: the column names, no empty field, no identifier used twice, the permitted values, a valid date.

A person checks:

- Every item removed from an instruction file is findable at its new location (whoever converts the file).
- No nested file contradicts its parent (the owner).
- Which of two conflicting register entries applies (the owner).

The script is not part of this document. On 2026-12-22 the script in the maintainer's environment performs part of the list. It checks the header line, the forbidden headings (in project and repository files, not in the user-level file, where a separate rule reports every line, heading or not, in which the German word for "as of" is followed by a date), the paths and consumers in *Data and consumers* (a path only when it is set as code, a consumer only when its name is a single word set in bold) and the private paths in repository files. For the required sections it looks for four of the six (identity, boundary, structure, cross-references) by keyword in a heading of any level, in English or German; it does not compare the literal headings of this version, does not report level-2 headings outside the list, reads only files named `CLAUDE.md`, and checks neither nested files nor registers. On 2026-12-23 the script was extended: it now compares the six required headings literally at level 2, reports level-2 headings outside the list, and reports nested instruction files that the *Structure* section does not name. On 2026-12-24 it was extended again. It now reports a date, or the maintainer's identifier, in the headings of project files at every level, and it checks each register that a project file or a nested file points to as the list above describes. It recognises no attribution other than the maintainer's, does not apply the heading check to nested files, and does not find a register that no instruction file points to. A rule in an instruction file that no check or person can verify is a wish; this section names who or what is meant to perform each check and says where the script falls short.

## 8. Relation to the protocols

- [`protocols/read-write-boundary-protocol.md`](protocols/read-write-boundary-protocol.md): a hand-maintained derived field is a drift bug. A status line copied into an instruction file is such a field.
- [`protocols/provenance-protocol.md`](protocols/provenance-protocol.md): a statement about another's material carries, beside its source, the date on which it was checked. This schema adds that the source of a statement about another project lies in that project (§6, step 4).
- [`protocols/source-protocol.md`](protocols/source-protocol.md): a register entry records the verification level of its source (§3 there), and a search that found nothing is recorded as such, with tool, full query, date and hit count (§2.3 there).

## 9. Evidence and limits

- **Observed in:** one working environment of one maintainer (ten project files, seven repository files). The findings in §1 come from a survey of the ten project files before conversion and from the conversion plan for one of them. The assistant checked the counts in §1 and in this item against these records. The count of ten project files dates from that survey and was not taken again; the items below speak of six files inspected on 2026-12-22 and of two projects left out. The figures dated 2026-12-22 in the items below come from the assistant's reading of the files on that day, from one run of the script and from file-name searches, as each item says. All of these checks are the assistant's.
- **Applied in part:** the maintainer's project files were given fixed headings on 2026-11-22, in German (the date is the maintainer's own statement, confirmed on 2026-12-24). On 2026-12-22 six of these files were inspected. None of the six carried the headings of §4, so none of the six meets this version. Each of the six had a section for each of the six required contents. In each file, the sections for five of the six contents stood under German equivalents of the headings in §4. The section for the sixth content stood, in at least five of the six files, under the English heading `## Cross-References`, which differs from the heading in §4 in capitalisation and therefore fails a literal comparison. One file also had a level-2 section with no counterpart in the list. Two further projects present on that day are not among the six. The survey had counted ten project files. On 2026-12-22 the files were not counted again, so this document does not say whether there were still ten, and the six and the two are not a full count. Of the two, one is kept for someone else and stands outside the skeleton (§4); its file was read on that day and is not counted. The file of the other was not inspected. The optional section *Data and consumers* stood in four of the six. On that day the rule register was used in part by one project: its file of institution rules carried an identifier and a source passage per rule, stated verification level and check date mostly for the file as a whole, and gave rank in prose. The rules of one course were kept as a transcript with a summary, and some rules sat in the state file.
- **Applied since:** on 2026-12-23 the level-2 headings of seven project files, the six above and one more, were changed to those of §4. A run of the extended script (§7) on that day read 15 instruction files, these seven among them, and reported no findings. The run says nothing about what the script did not check on that day, registers among them. On 2026-12-24 the same project that had used the register in part got two registers in the form of §3.2, one with 51 entries for the institution's rules and one with 8 for a course. The assistant filled them from the project's existing notes and proposed the ranks, and the maintainer confirmed the ranks. All 59 entries stand at `agent-reported`; 36 carry the check date 2026-12-24, 23 an earlier one. The older files remain beside the registers, and some rules still sit in the state file. On the same day five headings below level 2, in two projects, lost their dates. A run of the script after these changes read 15 instruction files and reported no findings.
- **Not tested:** by anyone else, in other tool ecosystems, or over time. On 2026-12-22 a search of the six projects found no nested instruction file outside archived copies; the tool and query of that search were not recorded. A file-name search with `find` for `CLAUDE.md` and `AGENTS.md` in the subfolders of each project folder (the project file at the top of the folder is not a nested file), repeated on the same day for five of the six projects (dependency and version-control folders left out), found none. The two projects named above as not among the six were not searched, so this says nothing about them. Whether the skeleton in §4 fits projects of a different kind is open.
- **Observed report on paths:** on 2026-12-22 the script reported two paths in one *Data and consumers* section as missing. Both exist, in the same folder as the raw-data path named just before them, and the section gives them relative to that folder; who wrote them so is not recorded here. The script looked for each path from the project folder and from the folder that holds all projects, and found it in neither. Version 0.2.0 did not say what a path is relative to, so the report was false against that version. §4 now says that paths are written relative to the project folder. Against this version the report is correct. On 2026-12-22 the section had not been changed.
- **What would revise it:** a project that cannot be expressed in the six required sections without losing information; a state that must be stated in an instruction file because no state file exists; a check in §7 that produces false positives on legitimate content; a tool in which nested files make rules unreliable; a rule set by others that the register fields cannot record.
- **What it does not claim:** that shorter files produce better assistant behaviour. That was not measured.
