# Changelog

All notable changes to this methodology are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/). This project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html) per the rules in [`GOVERNANCE.md`](GOVERNANCE.md).

## [Unreleased]

### Added

- **Instruction-File Layer Schema 0.3.0 — nested instruction files and rule registers.** §3.1: a file in a
  subfolder holds what applies only there, the parent names it, and it must not contradict its parent. The
  reason is that tools differ on a contradiction: Claude Code, by its documentation, adds a subfolder file to the
  files already loaded without overriding them, the AGENTS.md convention gives precedence to the nearest
  file (both read 2026-12-22 by the assistant and again by an agent, verification level `agent-reported`). §3.2: rules that others set go into a register per scope, not into an
  instruction file; an entry carries identifier, rule, source and passage, rank, verification level and the
  date of the check, and a conflict between scopes is decided by the owner, one at a time. For these two additions §7 lists two
  script checks (nested files named in the parent; registers exist with all six fields) and two checks by a
  person; the maintainer's script performs neither of the two script checks. Both additions are thin: a search
  on 2026-12-22 of six of the maintainer's projects found no nested file in use
  (tool and query of that search were not recorded; a file-name search with `find` over five of the six found none either; two further projects were not searched), and one project uses the register in part (§9). The need came from the maintainer, the assistant derived the pattern from a source file of one
  project, the maintainer decided how conflicts are handled and has not yet reviewed the wording.

- **Read-Write Boundary Protocol 0.4.0 — §2.1: a prohibition in a commission is not a boundary.** 0.3.0 gave
  the rule for output from key-bearing material: name the fields, do not filter by pattern. The access side
  of a delegation has the same structure. Two delegated runs had a rule in the commission that excluded
  something; each agent reached the excluded thing with a tool it held, and both reported it themselves. A
  third agent fetched files before checking the site's robots.txt (the file in which a site states which
  paths automated clients may fetch), which a standing rule of the maintainer (kept in the private working
  context) requires; the record does not say whether its commission named the check. The recorded remedy,
  a list of allowed paths or a named place to write, has not been tested in a run; the maintainer's
  incident record names it only as the remedy. Newly forbidden: reporting an access as limited when only a
  prohibition in the commission (the written task the agent receives) limits it. First surfaced by the
  assistant in an evaluation of the maintainer's incident record, adopted by the maintainer; the case
  descriptions were checked by the assistant. Additive; minor bump.

- **Tool Protocol 0.6.0 — §2.1: the hand-over also fixes the place.** The scope paragraph added in 0.4.0
  widened the rule from character encoding to any change of content at a hand-over. Six further cases
  show a change of the place: an empty variable, a relative path resolved against the wrong working
  directory, an environment variable under another account, two redirections to the wrong root, and
  command blocks in another shell's path syntax. In five of them the record mentions no error at the moment of
  writing; in the sixth the error appeared only on the receiving side. Newly
  forbidden: writing to a path whose resolution was not printed. First surfaced by the assistant in an
  evaluation of the maintainer's incident record, adopted by the maintainer; the case descriptions were
  checked by the assistant. Additive; minor bump.

- **Read-Write Boundary Protocol 0.3.1 — documented cases in two paragraphs of §2.2, no new
  rule.** "A missing decision is not a decision": a fourth case. A test's status line and freeze record
  stated that an amendment had been adopted at a given date and hour. At that hour the maintainer had decided on the
  procedure, and the wording they named as adopted did not yet exist. A later, separate review of the
  test's results found it and rated it high on its own severity scale. "Why a premise-change must
  invalidate": a documented failure of a date check standing in for a test of the named premise. Two
  checks confirmed an outdated continuity note by modification date; a check that tested the named
  premise found that a document outside the project had overtaken it. In a second case the newer work
  stood in the body of the same file and not in the note. The rule they illustrate, name the premises
  and not the date, was already in the how-to-apply list. First surfaced by the assistant in a screening
  of the maintainer's incident record and learning notes; the maintainer decided to include them, and the
  case descriptions were checked by the assistant. Patch:
  cases under existing failure modes, no new rule, scope unchanged. 0.3.1 was not published on its own;
  it reaches the public repository together with 0.4.0.

- **Instruction-File Layer Schema 0.2.0 — optional project-file section "Data and consumers".** For
  projects that hold or produce data: where the raw data lives, what is derived from it, which
  projects consume it; raw and derived data stay separate, a consumer reads and does not write into
  the supplier (the project that holds the data). One further script check (paths exist, consumers are members).
  Developed jointly by the maintainer and the assistant. Additive; minor bump.

- **Instruction-File Layer Schema 0.1.0 (`INSTRUCTION_FILE_SCHEMA.md`) — a Process document, status
  `draft`.** A placement rule for AI-assistant instruction files across projects: every piece of
  information has one place, chosen by who needs it and how fast it ages; state never goes into an
  instruction file. Layers, a project-file skeleton, a conversion procedure and the checks a script can
  perform. Deliberately not a protocol: the constitutive rule asks for an empirical anchor, and it was
  filed on the day the conversion of the project files began. `GOVERNANCE.md` (Process row) lists the new document.
  The question came from the maintainer; the layer model and the text were drafted by the assistant, and
  the maintainer had the document filed as the draft. 0.1.0 was not published on its own; it reaches the public
  repository together with 0.2.0.

- **Read-Write Boundary Protocol 0.3.0 — the key on the reading side; a missing decision is not a
  decision; later work is a premise.** Three additions, each promoted from documented failures. §2.1:
  "never holds the key" had writing and acting in view, and a key can reach an automated step through
  what it reads. Two cases — a forwarded mailbox, an output filter that selected by pattern — and one
  how-to-apply line: from material that may contain keys, output only named fields. Newly forbidden:
  output from key-bearing material through an exclusion rule. §2.2: the pattern said who may write a
  judgement and when it lapses, and nothing about what holds while it is absent. Silence, a word that
  reads two ways, and a condition named in place of a yes are not decisions; whether a named condition
  is met is itself a HUMAN field. Three cases, two of them the EXTERNAL failures that entered §2.1 with
  0.2.0. Newly forbidden: proceeding on a reading of a decision that has not been given. §2.2 again: a
  finding about to be rendered, published or built upon has one more premise than the ones it
  depended on, namely that nothing later on the same question exists. Two failures, and a how-to-apply
  line asking for a search of a named place. Newly forbidden: rendering or publishing a recorded
  finding without that search. Additive; minor bump. It follows 0.2.0 on the same day because the
  screening round was decided in two sittings and 0.2.0 was already public when the second took place.

- **Falsification Protocol 0.6.0 — §2.4: the control in both directions, the handed-over material, the
  reference arm.** Clause (a′): a known defect shows that a check can fail, not that it fails only
  where it should. A count or a pattern is run against a case it must hit and against one it must not,
  and a trial run counts as passed only if it could have triggered the risk it was run for. Four
  failures, one of them a miscount made while this round was being prepared. Clause (c′): the material
  a commission hands over — shortened, filtered, or given as the list of sources to consult — is a
  condition of the result beside its wording. Three failures; in the third, twelve delegates working
  from one supplied list agreed in 64 of 66 verdicts and none opened a text outside it that carries
  part of the answer. Clause (d): a reference arm is a gate in another shape. The case "the reference
  does not carry the property" is registered in advance with its consequence, and a non-inferiority
  hypothesis registers a minimum reference level. Two cases. Newly forbidden: reporting a count that
  never ran against a known non-hit; reading agreement among delegates who share supplied material as
  convergence; running a comparison against a reference arm without the registered row. Additive;
  minor bump.

- **Source Protocol 0.4.0 — §2.3: the search ran on a derivative, and "unexamined" gets a name; §3: a
  number names what it counts.** §2.3 gave two reasons why an empty local search says nothing about
  the material. A third is documented: the search ran on a text extraction or a text layer and not on
  the artefact. Two cases. The pattern already forbade reporting an unexamined candidate as a negative
  result; it now names the third state, because a report with two states forces the third into "not
  found". §3: the attribute rule added in 0.3.0 extends to numbers. A number names the set it counts
  and the reading it counts under, and where two places count against one threshold the narrower
  labels itself a partial count. Three cases from three test runs. Newly forbidden: reporting "not
  found" from a search of a derivative; reporting a number whose counted set and reading exist only in
  the program. Additive; minor bump.

- **Tool Protocol 0.5.0 — §2.4: a checking step enforces only on the paths it stands on.** The pattern
  asked for a named step at a named position. Three documented cases had both and still let work
  through, because the work could reach its result by a second path on which no check stood; in one of
  them the rule's own text read "mechanically enforced". An obligation is now called enforced on the
  paths its check covers and declared on the rest, and its text says which. Newly forbidden: calling a
  rule enforced when a path leads past the check. Additive; minor bump.

- **Read-Write Boundary Protocol 0.2.0 — EXTERNAL: "never performs the act" restated as "never on its
  own authority".** Through 0.1.1 the EXTERNAL clause ended "it never holds the key and never performs
  the act". The maintainer's practice did otherwise throughout: an assistant carried out commits —
  this repository's among them — and, on one documented day, a message to the maintainer's own address
  and a set of calendar entries, each on the maintainer's word for that act. Falsification Protocol §2.2
  asks that a commitment stay testable against its own application history, and here the history
  contradicted the letter. Three readings were laid side by side: the literal one (the practice changes
  and every such act is typed by the person), a delegation clause (the rule is relaxed and the entry
  says so), and a clarification (the sentence meant authority and called it performing). The maintainer
  chose the third.
  The maintainer's statement, 13 October 2026: he does not recall weighing the word "performs" in June.
  He reads the clause now as being about authority, and the practice since June is his evidence for
  that reading.
  What the June record offers in support: decision record 0002 lists the protocol's forbidden set as
  three items — automation authoring a human judgement, a derivable field maintained by hand, a
  judgement inherited across a premise-change. Carrying out an act the person has released is not among
  them. What the entry does not claim: read by the letter, the new wording forbids less than the old
  one, so it is not an addition in the sense of OT-3 and is not offered as one. On the maintainer's reading
  it corrects a word.
  The clause now separates identity and signature, which cannot be delegated, from the act of sending,
  publishing or committing, which the automation may carry out once the person has released that act and
  never on its own authority; the release is the signature of the class. Two documented failures stay
  on the forbidden side and are now in the text: a push made after the person had answered with a
  condition instead of a yes, which the assistant judged met by its own check; and an ambiguous
  instruction read as a release to commit. One how-to-apply line: before carrying out an EXTERNAL act,
  the automation can point to the release for it, or it prepares and asks. Entered as a minor bump on
  the maintainer's reading. A consumer that pinned §2.1 at 0.1.1 and relied on the literal sentence
  should re-read; a reader who takes the change as a reframing would expect a major bump under
  `GOVERNANCE.md`, and this entry says so rather than leaving it to be found.

- **Falsification Protocol 0.5.0 — §2.4 (a′) gains its second half, and clause (e) counts the
  re-check.** Clause (a′) asked of an ad-hoc check that the instrument be in scope for the material.
  That it can *fail* was stated in two narrower places only — the positive control for local search
  (Source Protocol §2.3) and the cheapest partial step of clause (e) — and nowhere for tests and
  checking scripts. The addition: before a "passed" is reported, show once that the check fails on a
  known defect; the showing is void if the expected values come from the thing under test, if the check
  counts something other than what its report says, or if the control runs when the fault state is
  gone. Newly forbidden: reporting a "passed" from a check whose failure was never shown. Grounded in
  ten instances across five working sessions (September–October 2026), one of them from a different
  model; one instance marks the limit of the remedy — a mutation probe measures the tests that exist,
  not the cases nobody wrote. Clause (e) gains a sentence: the declared yield includes who checks the
  delegated result, and with what; a result that returns when nothing is left to check it stays
  `agent-reported`. Three cases in which a usage limit fell on the re-check rather than on the run.
  Additive; minor bump.

- **Tool Protocol 0.4.0 — §2.1 *Encoding Fidelity* covers any change of content at a hand-over.** The
  rule spoke of character encoding and named every transport boundary as the place to check. Four
  documented cases had the same shape — silent, at the hand-over, invisible at source and destination
  each taken alone — and a different cause: escape evaluation, an invisible character, line endings,
  structural re-parsing. A scope paragraph, built like the one Source Protocol §2.3 received in August,
  names them, and one how-to-apply line asks for a count before and after of what has to survive.
  Newly forbidden: treating a hand-over as faithful because its encoding has been declared. Two further
  cases from the same weeks are encoding in the original sense. The pattern keeps its name. Expanded
  scope; minor bump.

- **Source Protocol 0.3.0 — a verdict names the attribute it verified; a self-built extract is a
  snippet.** Two additions. §3: the verification levels say how a source was read, not what about the
  claim the reading covered, and a verdict that is right for one attribute (existence, wording, date,
  status, count) is readily taken for the whole. Five cases, four of them found on one day when a
  chronicle was checked against the projects it described. §5 gains the matching step for the workflow
  and for delegated checks. Newly forbidden: passing
  on a verification verdict without the attribute it verified. §2.1: "any equivalent" now explicitly
  includes the reduced views a workflow builds of its own material — the head of each record, an output
  cut at a display limit, a return shortened by the worker that produced it. Three cases. On the
  version: an added how-to-apply line has been numbered as a patch before (0.2.3, recorded
  retroactively below); this entry applies the rule as `GOVERNANCE.md` states it — additive, minor.

- **Read-Write Boundary Protocol 0.1.1 — a fourth failure mode: the laundered register entry.** The
  gallery covered three ways a durable judgement outlives its premises, all of them inside the artefact
  that carries the judgement. The fourth covers the case where a register carries an entry *about* an
  artefact it does not own, and the entry inherits the register's standing without anyone with authority
  over the referent ever confirming it. The second sub-form — a cross-reference that never had a source,
  as opposed to one that drifted — is what earned the entry its place: re-reading the referent does not
  surface it, because the defect sits in the citation rather than in the thing cited. Promoted after two
  independent anchors roughly a month apart; the write-authority reading (the referent owns the claim,
  the register only hosts it) is what places it in this protocol rather than in provenance.

- **`CITATION.cff` — the citability claim finally has a mechanism.** The README has said
  "methodologically citable from day one" since May; GOVERNANCE has required "cite a tag, not the moving
  `main` branch" since July — and no file told a reader how to do either. The citation file names the
  work, the author, the licence, and `version 0.2.0` with its release date, and its message restates the
  tag rule. Author attribution follows the form already public on the distribution channel's release
  notes (© Denis Pokropski / mentalpinG-Ops); an ORCID can be added later without changing anything else.
  GitHub renders the file as a "Cite this repository" box once the repository is visible to the reader —
  which, per ADR-0013, remains a separate decision.

- **Source Protocol 0.2.3 — §2.3 gains the stated-unattributability line (entry recorded
  retroactively).** *Search-Absence ≠ Proof-of-Absence* said what a failed search may not be taken to
  show; it said nothing about the case where the search was for an origin. The added how-to-apply line
  covers it: where an idea, result, or formulation cannot be attributed to the prior work it rests on,
  the output says so explicitly instead of leaving the attribution silent — to a reader, an
  unattributed claim and an independently originated one look the same. External anchor: the Leiden
  Declaration on Artificial Intelligence and Mathematics (2 June 2026, DOI 10.5281/zenodo.20302944).
  The line was written on 2026-09-10 as 0.2.3 and reached the repository five days later inside the
  commit that carried 0.2.4, whose entry below describes only the gallery correction and reads "scope
  unchanged". 0.2.3 therefore never existed as a committed state and had no entry. The gap was found
  when a consumer that pins this protocol re-read the diff instead of this file. This entry exists
  because the change shipped without one, against `CONTRIBUTING.md`'s own rule.

### Changed

- **Instruction-File Layer Schema 0.4.0 — a rule register has a fixed form.** §3.2: a register is a file of
  tab-separated values named `rule-register.tsv` or ending in `-rule-register.tsv`, with six fixed column names,
  no empty field and listed values for rank and verification level; the instruction file names it by its path
  from the project folder. Version 0.3.0 named the fields and left the form open, so no script could check a
  register. **Not backwards-compatible for registers:** one kept in another form no longer meets the schema. It
  is bumped as minor because the version is still below 1.0.0 and the only partial register recorded in §9 has
  been moved. §7 adds the check of headings for dates and attributions, which §4 already forbade, and says what
  the maintainer's script checks since 2026-12-24. §3.1: the maintainer has read the two documentation pages, and
  the level of the two statements rises from `agent-reported` to `deep-read`. §9 records the first two registers
  in this form and marks the date 2026-11-22 as the maintainer's own statement. The maintainer decided on the file
  type and on the heading check; the assistant proposed the names, columns and values. Claude (Anthropic) drafted
  the wording, which the maintainer has not yet reviewed.

- **Instruction-File Layer Schema 0.3.0 — status `draft` becomes `current`.** The maintainer set the status on
  2026-12-23, after the headings of seven project files had been changed to those of §4. The introduction no
  longer makes the status depend on a reading by someone other than the author, and says that no such reading
  is recorded. §7 names what the maintainer's script checks since that day, and §9 records the conversion and
  the run of the script. No rule changes, no version bump. Claude (Anthropic) drafted the wording.

- **Instruction-File Layer Schema 0.3.0 — the headings of project files are fixed.** §4 now gives nine
  literal level-2 headings in English, six required and three optional (0.2.0 named the sections in free
  words). A section that fits none becomes a level-3 heading; order is not checked; projects kept for someone
  else and archived projects are outside the skeleton. §6 and §7 follow, and §7 now says where the
  maintainer's script falls short of the list. **Not backwards-compatible:** a project file that met 0.2.0
  with headings in other words fails a literal check until its headings are renamed. §4 also says now that
  paths in *Data and consumers* are written relative to the project folder, which 0.2.0 left open; a section
  with paths relative to another folder no longer meets the schema. It was bumped as minor
  because the document was still a draft. §9 records that the six files inspected carry German equivalents for
  five of the six required headings and, in at least five of the six files, `## Cross-References` for the
  sixth, and that the script reported two existing paths as missing, a report that is correct against this
  version because of that path rule.
  The maintainer decided to fix the headings and, for this document, their language (English); the assistant
  proposed the list.

- **Paste-card and onboarding page — "every rule" becomes "most rules".** Four
  sentences said that every rule was distilled from a real, documented mistake. §4 of the README now states
  that this holds for most rules and not for all: the actant self-check calls its discrediting-frame
  inoculation prophylactic, and other patterns have other origins. The sentences now say "most", and the card
  names rule 10 (the inoculation) as an example. The gate run on the §4 change found the contradiction between
  §4 and these sentences. Claude (Anthropic) drafted the wording; the maintainer's attestation is
  recorded in the private working repository. No protocol changes, no version bumps.

- **README §4 — the normative grounding of "responsible" is stated, not left pending.** §4 listed five
  candidates and said the decision was pending (marker S2, an item of the maintainer's private planning, open
  since the first commit). It now says what the repository practises: a fallibilist position, in which work
  counts as responsible when it finds its own errors, records them and changes its rules because of them. The
  section gives the support (most protocols carry a gallery of the failures their patterns were lifted from;
  §3 makes such an anchor a condition of entry; the falsification protocol applies the same demand to the
  methodology itself, with Popper's image of piles driven into a swamp quoted from §30), then the exceptions:
  patterns 2.1 to 2.3 of the falsification protocol take their criterion from Popper, the discrediting-frame
  inoculation was added before any such attack, the provenance protocol answers a requirement of the
  maintainer, and one pattern of the tool protocol comes from a decision that averted a failure. It states what
  would refute the reading. Pragmatism is named as an unchecked affinity with one known friction (Popper, §84,
  on truth as usefulness); critical theory and care ethics are named as axes that have not yet produced a rule;
  discourse ethics is the standard by which reader feedback is received. The sentence coupling the question to
  the choice of a methodology for the meta-project is dropped, and deliberate eclecticism is not adopted. The
  header line and the closing versioning line no longer list §4 among the open questions. Claude (Anthropic)
  drafted the section. Four agents (Claude, Sonnet class) classified the origin of the protocols' patterns:
  of 47 patterns and sub-clauses they found a failure case for 36 and another origin for 9, and could not
  classify 2; the text says "most". The count depends on how finely the patterns are divided, and
  the agents' entries were not each re-read. The assistant checked the exceptions named in the text against the protocol
  text. Popper §84 was read in a scanned text layer and not on the page image; the §30 quotation is the
  falsification protocol's rendering, checked against the Polish edition in earlier runs of the pre-publication
  check. The label "pragmatist" and the sentence on discourse ethics were introduced by the assistant; no text of
  Habermas or of a pragmatist author was checked against them. The maintainer attested the wording on
  2026-11-16 and afterwards instructed two changes in chat, to leave the subject matter of the cases unnamed.
  No protocol changes, no version bumps.

- **README §1 — the audience is declared, not left pending.** The statement ended with "Audience specification
  (early-career vs. established vs. mixed) pending S1" (S1 was an open item of the maintainer's private planning), a placeholder since the first commit (2026-05-21). It now
  says what the material is built for: a plain-language entry point under `docs/`, first of all for people early in
  their careers, and protocols for researchers of any stage. The paragraph says that this describes the design and
  that no reader feedback has tested it. The header line no longer lists §1 among the sections with open questions.
  Claude (Anthropic) drafted the paragraph in a session with the maintainer. No protocol changes, no version bumps.

### Fixed

- **README §4 and the onboarding page — three light findings of the third gate run (2026-11-16) closed.** (1)
  `docs/index.html` still promised "the original mistakes" behind every bracketed rule name; it now says "for
  most rules", as the card and README §4 do (rule 10 was added before any such mistake). (2) The sentences
  that state an absence in README §4 named only the kind of search and its date; they now name the search
  terms ("Rorty", "pragmati"; "critical theory", "Frankfurt"; "care ethic", "ethics of care", "Fürsorge"),
  and the searches over the protocol files were repeated on 2026-11-21 with the same result. (3) The word
  "fallibilist" occurs in no protocol; §4 now says so ("fallibil", 2026-11-21, no match) and states, in the
  section itself and not only here, that the label "pragmatist" and the sentence on discourse ethics were
  introduced by the assistant. The gate report also found the word absent from the text layer of the Polish
  edition of Popper; that search was not repeated. Claude (Anthropic) drafted the wording; the maintainer
  approved it on 2026-11-22. No protocol changes, no version bumps.

- **Falsification Protocol 0.6.3 — one rule stated more widely than Popper states it.** The second run of the
  maintainer's pre-publication check (2026-11-16) read the 0.6.2 wording against the Polish edition. Popper's
  ban on a covert change of use (Karl R. Popper, *Logika odkrycia naukowego*, transl. Urszula Niklas, Warszawa:
  PWN, 1977, p. 72) concerns the undefined universal names whose meaning is fixed by their use, not undefined
  concepts in general. The Current-Practice row and the cross-reference now say "fixed by their use" and
  "usage-fixed". Read in the text layer of the scanned edition, not on the page image. The shorthand A3 in the
  cross-reference is still not defined in this repository; it is left as in 0.6.1 and 0.6.2 and named in the
  maintainer's practice repository as an open point. Claude (Anthropic) drafted the patch in a session with the
  maintainer. Patch bump; scope unchanged.
- **Falsification Protocol 0.6.2 — two attributions that the Polish edition does not carry.** The publication
  gate (tier T3, 2026-11-16) read 0.6.1 against the Polish edition and found the same kind of slip that 0.6.1
  removed for *Anker 9*. "Rule 1" and "rule 3" of § 20 were a numbering from the maintainer's private notes;
  § 20 of the edition does not number its rules. The three places now name the rule by its content: the rule
  on auxiliary hypotheses (OT-3) and the rule against covertly changing how undefined concepts are used (the
  Current-Practice table and the cross-references). "1959 footnote" in §2.3 and the fit-gap table now reads
  "footnote *1", the mark the edition prints; the year is not given on that page. What was checked: § 27
  (it begins on p. 83; the footnote *1 with the quoted question stands on p. 84) and § 20 (pp. 71–72), in the
  text layer of the scanned edition, not on the page image. Not checked: the year of the starred footnotes.
  A starred footnote on p. 72 cites a journal volume of 1959, which suggests that the starred notes belong to a
  later edition than the 1934 text; the edition's own explanation of the stars was not found in the text layer
  of its preface. Claude (Anthropic) drafted both patches in sessions with the maintainer. The maintainer's
  pre-publication check for scholarly texts (eleven dimensions, run on 2026-11-16) was carried out by one
  Haiku agent for the lexicon and one Sonnet agent for the judged dimensions; the token counts of those two
  agents are kept in the maintainer's practice repository, in `promotion-entwuerfe/2026-11-16-falsification-0.6.2-attributions.md`.
  Patch bump; scope unchanged.
- **Falsification Protocol 0.6.1 — four German words, a reference that pointed at nothing, and a wrong
  section number.** The file is declared English and still carried source-language tokens: *Regel* for the
  rules of Popper § 20 in three places (the OT-3 row, the Current-Practice table, the cross-references),
  now *rule*, and *Anker 9* in §2.3. *Anker 9* was an anchor number from the maintainer's private Popper
  notes; this repository defines no list of anchors (git grep for "Anker" and for a table of A-numbers,
  2026-11-16, no match), so a reader had nothing to open. The reference now
  names the source itself. Checked against the Polish edition (Karl R. Popper, *Logika odkrycia naukowego*,
  transl. Urszula Niklas, Warszawa: PWN, 1977, p. 84): the footnote stands
  in § 27, not in § 30 as §2.3 and the Current-Practice table had it; both places now read § 27. The same
  table row also called § 20 rule 3 "verbatim"; the three anchor quotations at the top of the file come from
  §§ 6 and 30, and § 20 is not quoted, so the word is removed. The three shorthand references of the same kind in §7 (A2, A3, A13) are left unchanged in this
  patch. The failure mode is the one the Interpretive-Frame Protocol records for this file in May 2026
  (language-stage form). Patch bump; scope unchanged.
- **Falsification Protocol §2.4 — the rule sentence counted four requirements over five.** Clause (e)
  arrived with 0.4.0 and the count in the sentence above the list was not adjusted. The same slip as
  the Tool Protocol heading corrected in 0.2.1: a count written by hand next to a list is a
  hand-maintained derived field in the sense of Read-Write Boundary §2.3. Corrected within 0.5.0.
- **README §3 — the repository is public, and the text said otherwise.** The statement "private
  initially; the public-flip is a separate decision" described the founding intent; the maintainer
  flipped visibility manually on GitHub without a decision record, and the date was not written down
  (GitHub's event feed shows a public event only at creation time, which does not match the
  maintainer's account; the discrepancy is recorded, not resolved). The README now states the fact.
  Consequence for the entry below on internal names: the "natural moment before any public flip" for
  the history question had already passed when that entry was written.
- **History question decided: the git history stays as it is.** Verified against the public repository
  (not against this file's own account): commits up to 14072c2 (2026-09-06) carry four internal project
  labels in `README.md`, `protocols/source-protocol.md` and the retired `disciplines/*.md` (93
  commit/file pairs); the exhibition brand with its host city in README §2 and the source-protocol
  gallery; and two channel city names in the maturity-signal SVGs for a few hours on 2026-09-06. No
  employer, client, institution, or person appears anywhere in the history. The maintainer's reading,
  recorded here as a decision rather than left as an omission: project labels are working names, the
  host city is the object of analysis, and the channel cities identify no stakeholder — none of it is
  the material the boundary rule protects, and a history rewrite would move the `version-0.2` tag that
  `CITATION.cff` cites. The working tree from 07fcbc3 onward is clean; the history is left intact.
- **Source Protocol 0.2.4 — a codification claim with nothing behind it.** The snippet-cascade entry in
  the failure-mode gallery stated that its methodology lift, an explicit cascade-risk audit step, was
  "separately codified". No pattern in this repository codifies it; the step is declared in that gallery
  entry and nowhere else. The wording now says so. The distinction is the one Tool Protocol §2.4 draws
  between declaring and enforcing, applied to the methodology's own text: a step named as codified,
  without a place where it is, buys the appearance of a mechanism. Patch bump; scope unchanged.
- **Internal project names removed repository-wide.** The README (§2 reframing, §6 case-study list),
  `source-protocol.md`'s failure-mode gallery and one CHANGELOG entry named the maintainer's private
  working projects and a sibling repository by their internal names. Those names are working labels,
  not public identities, and a reader of the methodology gains nothing from them. Each is replaced by
  what the project *is* (an ideology-critique pipeline, a master's-studies workflow, a translation
  project, a retrieval lab, a schema-development track), which is the information the case-study
  list was carrying anyway. In the same pass the two edge cases the previous entry had flagged and kept —
  the exhibition brand and the institution it quoted, both named as objects of analysis — are generalised
  too ("a travelling anatomical exhibition", "the institution it quoted"): the failure cases lose nothing
  by it, and the rule is simpler with no exceptions than with two. Interpretive-Frame Protocol takes a
  patch bump (0.2.1) and Source Protocol another (0.2.2) for the gallery wording. Cited published authors
  are untouched — a citation is attribution, and removing one would trade a boundary rule for an
  attribution failure.
- **City names removed repository-wide (boundary rule enforced).** This repository's own hard rule — no
  employer, institution, city, or person named in any public file — was violated in three places, two of
  them long-standing: the README (§2 motivation and §6 case-study list) and `source-protocol.md`'s
  failure-mode gallery had carried a city name after the exhibition brand since May/June, and the maturity-signal
  SVGs added the same day as this fix carried two channel city names in signal 2. All city names are gone: the
  exhibition kept its brand at the time (generalised further in the entry above), the channels read "channel 1 ready" / "channel 2
  ready". Source Protocol takes a patch bump (0.2.1) for the gallery wording. Kept deliberately: the
  maintainer's own name in `CITATION.cff` and the licence files (authorship, decided 2026-08-20), and
  cited scholars (Popper, the translation credit, the skin-in-the-game attribution) — citations are
  references, not stakeholders. Two flagged edge cases, not silently resolved: the exhibition brand and
  the institution it quoted are named as **objects of analysis** in documented failure cases; the boundary
  rule's letter covers institutions too, so their retention is recorded here as a deliberate reading
  (analysis subject ≠ stakeholder), open to reversal. The names remain in the git history of earlier
  commits; the working tree is clean, and a history question is a separate decision — the natural moment
  for it is before any public flip.

### Added

- **README §7 gains a maturity-signal dashboard (`docs/maturity-signals.svg` + dark variant).** The
  candidate signals for peer-review escalation existed only as prose bullets with "Operationalisation of
  N / M / X pending"; the new graphic shows where each signal actually stands — one intervention-candidate
  with its counting rule open, zero human read-tests against two ready channels (the bottleneck, marked as
  such), the stability clock at 1.5 of a proposed 3–6 months, and the cross-material confirmation already
  on file as an unratified fourth candidate. Three honesty properties are built in: every threshold is
  labelled **proposed, not adopted** (the graphic must not ratify S5 as a side effect), the as-of date is
  load-bearing and printed in the image (it is a hand-maintained snapshot — the drift risk the read-write
  boundary protocol names, accepted here and declared in the SVG's own comment header), and the embedded
  alt text carries the full content for non-visual readers. Light/dark via the GitHub-supported
  `<picture>` pattern; both variants carry Delivery-class comment frontmatter.

### Changed

- **`docs/paste-card.md` (and its embedded copy in `docs/index.html`) — six tightenings from the first
  reviewed live test, provenance / reading-state / evidential-quality made explicit.** An AI review of the
  card, brought in by the maintainer from the same live test that caught the prompt defect, held up under
  triage on all six points. The card now says: the most authoritative identifiable version wins — not
  simply "the full text" — and version disagreements are recorded, not silently resolved; a source is
  classified by its **relationship to the claim in hand** (the same newspaper piece is a report *about* an
  event but the thing itself for *how people wrote at the time*); "two different tools" became **two
  genuinely different retrieval routes**, since two search engines often query the same indexes; the
  two-hour reminder is separated from the rule it decorated (the invariant is the final pre-publication
  quote pass, the interval check is a convenience); and item 10 is methodologically neutral on the card —
  **Intellectual Lineage Check**: name the tradition your argument depends on because readers cannot check
  what they cannot see — while the protective rationale for hostile debates stays where it belongs, in the
  full protocol (Discrediting-Frame Inoculation), which the bracket trail still names. The deepest fix is
  a two-sentence addition at the trust labels: **a label records how I know what a source says, never
  whether the source is any good or whether it supports my claim** (a propaganda leaflet can be honestly
  *read-it-myself*) — and **no amount of AI checking upgrades a label; only my own reading does**, stated
  now as a rule rather than left implicit in the ten-summaries line. Card text and embedded HTML copy
  verified string-identical after the edit.

### Fixed

- **`docs/index.html` — the diagnostic paste-prompt answers instead of interviewing.** First live user
  test of the onboarding page (2026-08-20, in a chat app) surfaced two defects within minutes. The prompt
  said *"Ask me up to three short questions … Then recommend"* — and nothing required waiting for the
  answers: in the observed run the model asked its three questions, received none, and recommended anyway,
  which makes the questions decorative (the same failure class the tool protocol names for unenforced
  obligations). And for the card's actual audience the interaction was backwards — a first-time user wants
  a recommendation and got an interrogation, although the model demonstrably knew which app it was in and
  recommended sensibly without any answers. The prompt now instructs: answer right away, base the
  recommendation only on what the model actually knows about the app it is running in, and where an
  account-level feature matters but cannot be verified, hand the user a one-line *"where to look on your
  screen"* instead of a question or a guess. Both honest-warning properties survive; the blocking
  interview does not. Worth recording: the previous version had passed a weak-reader proxy test and a
  persona read — the first real user falsified the interaction design in one paste, which is the
  external-readers lesson doing exactly what it predicted.

- **The reader-facing front door is now findable, and its links survive a Pages deployment.** Two defects,
  both flagged in the 0.2.0 hygiene pass: the README never mentioned `docs/` — a visitor landed on the
  project statement and could not learn that a reader-facing entry point exists — and `docs/index.html`
  carried three relative links (`../protocols/`, `paste-card.md`, `addressee-map.md`) that resolve in the
  GitHub repository view but break under a docs/-rooted Pages deployment, a trap the page itself recorded
  in its flip-time NOTE. The README opens with a reader-vs-maintainer pointer (honest about the interim
  state: the HTML renders only once Pages is enabled — until then the readable entries are the paste-card
  and the addressee map); the three links are absolute repository URLs now, which work identically in both
  contexts, and the NOTE records the fix instead of the trap. The page's status line also caught up with
  yesterday: it named `version-0.1` as the current reference point while `version-0.2` has been the citable
  tag since 2026-08-19.

### Added

- **Falsification Protocol 0.4.0 — §2.4 clause (e) *Yield declared before the run*.** Before an empirical
  check starts, state what will exist after it — in **both** outcomes: an investigation whose null outcome
  yields nothing was designed badly, not run unluckily. Three parts: the anchored goal the check can move;
  the yield of best *and* worst outcome, with **asymmetry declared** (an existence negation can be refuted
  by one find but never confirmed by any number of misses — its null yield is a search record, not a
  finding); and the **cheapest partial step that could spare the expensive ones** — positive control first,
  sharpest single refuter first. The point is not to run less; it is to run in an order in which each step
  can change whether the next is needed. The ad-hoc case gets the cheap version, exactly as (a′) provides
  for instrument scope. Promoted from the maintainer's practice corpus (August 2026): a six-axis literature
  sweep, correctly pre-registered in every other respect, launched all axes at once — the two decisive axes
  would have been a third of the cost, the computed token floor was exceeded by a third, and the run broke
  off mid-verification at a session limit (stated as observation, not proof). The clause closes the gap the
  case exposed: pre-registration discipline alone never asked the price. It matters more under delegation,
  not less — an archive trip disciplines the investigator through its own effort, a delegated agent run
  does not; the economics of checking do not disappear, they become invisible.

- **Falsification Protocol 0.3.0 — §2.5 *The Referent Is the Privileged Falsifier*** (new pattern), plus clauses **(a′)** and **(c′)** on §2.4. **§2.5:** for any claim of the form *"A says X about B"*, B is the sharpest and cheapest available test — not because B is neutral, but because B holds the primary material and has no stake in A's version. Descriptions drift asymmetrically: a text about *itself* gets corrected by whoever maintains it, a text about something *else* has no owner. Selecting the falsifier is mechanisable (whoever is described, checks); the judgement is not. The pattern names its own blind spot — shared infrastructure that describes no one in particular has no referent, and that is where drift proved densest — and carries a standing limitation stating that it rests on a single operating period, adopted on structural grounds, together with the case that would falsify it. **(a′):** clause (a) binds pre-registered tests, but most checking is ad-hoc — a linter run, a quick query — and therefore unprotected, since nobody writes a pre-registration for those and nobody asks whether the instrument is in scope. **(c′):** material difficulty is the best-known design variable, not the only one; operating mode, addressee, observation window and the wording of the commission are equally conditions of the result, and a test arrangement can supply the answer it then reports. Five documented cases, the sharpest being a specified output step that never executed in three of three runs because test runs have no addressee — the arrangement produced the very condition under which the examined process does not occur. Promoted from the maintainer's practice corpus (July–August 2026).

### Changed

- **Provenance Protocol 0.2.0 — §2.1 covers transcription, not only first introduction.** Marking at Introduction-Time secured the moment an idea *enters* the working materials; the second moment — when a claim moves *within* them, from reading note to outline to draft to shared register — is at least as lossy and far more frequent. A target format earns its usefulness by making entries uniform, and that is precisely what strips the metadata: who claimed this, checked against what, was it ever in doubt. Afterwards a note that read *"the assistant summarised this, I have not read it"* is a sentence that says only what it says. Two properties make it worse than ordinary forgetting: the loss is **asymmetric** (material describing *itself* has a maintainer, material describing *something else* has no owner and so does not decay noticeably — it simply stops being true), and an unsupported reference is **indistinguishable from an outdated one** after the fact, so checking for currency never finds the pointer that was empty from the start. Three how-to-apply lines follow, including the one that matters most in practice: a target format with no slot for provenance is a format that launders it — add the slot, or do not move load-bearing claims into it. Promoted from the maintainer's practice corpus (July–August 2026), five documented cases across two working contexts and two genres, covering both directions of the same movement.
- **Source Protocol 0.2.0 — §2.3 scope extended past bibliographic search.** *Search-Absence ≠ Proof-of-Absence* was written for source discovery, but the inference it forbids is not specific to catalogues — and the places where it was **not** being applied are exactly the ones nobody mistakes for research: a local file search whose pattern matches the wrong unit, a query that never reached part of the material. Documented case: a channel reported absent held twenty-eight files, and a second worker reproduced the same misreading independently — which identifies the failure as tool-shaped rather than careless. The pattern gains the two failure modes that dominate in local search, a **positive control** as the cheap local equivalent of the two-tool rule (a pattern that finds nothing where something *is* has been falsified as an instrument, not as a finding), and a variant one level out: where a procedure distributes limited verification attention across candidates, an unexamined candidate is not a negative result and may not be reported as one.
- **Tool Protocol 0.3.0 — §2.4 gains the enforcement half.** *Declare vs. Enforce* governed **when** a tool may enforce and said nothing about what enforcing consists of — the gap where enforcement quietly fails. A rule can be declared binding in every document that mentions it and still never act, because no step between the work and its aggregation tests compliance. Documented failure across two consecutive runs: a pre-registered obligation to quote verbatim was **never once applied**, and nothing caught it. Such a rule is not weakly enforced but unenforced, and worse than an absent rule, because it buys the appearance of control at the cost of trust in every rule beside it. Any obligation intended as enforcement must now name its mechanical checking step and that step's position in the sequence — before aggregation — or be downgraded to a declaration. Includes the reverse audit: for each obligation already declared binding, ask when it last actually fired.
- `README.md` §7 and `METHODOLOGY_SPEC.md` §1 follow the falsification pattern count (four → five), in the same pass as the promotion rather than a later cleanup.

## [0.2.0] — 2026-08-19

**Second version freeze — tag `version-0.2`.** A fixed reference point over the state reached in July 2026 and consolidated here: three practice-grounded pattern promotions (falsification 2.4, tool 2.4, interpretive-frame 2.3), the first reader-facing delivery layer under `docs/`, and the consistency pass that repaired what those two independent edit-lines left behind — broken links, stale pattern counts, an undeclared document class, and a delivery that had shipped without a changelog entry of its own. Per [`GOVERNANCE.md`](GOVERNANCE.md) §Versioning, a version tag is a fixed reference point: it publishes nothing and changes no protocol's status. All eight protocols remain `draft`, and the certification question the `version-0.1` note raised for the read-write-boundary module is untouched here.

### Added

- **Falsification Protocol 0.2.0 — Pattern 2.4 *Instrument Validation and Test-Material Design*** (+ OT-8/9/10, two failure-mode gallery entries): pre-registered instrument validation with a hypothesis-independent reference key ("the prediction table is not the reference key"), minimal-pair gates for property toggles, material difficulty as a declared and varied design variable, pre-registered consequence matrices. Promoted from a documented test family in the maintainer's practice corpus (July 2026) in which a clean null finding was overturned by varying only the material difficulty.
- **Tool Protocol 0.2.0 — Pattern 2.4 *Declare vs. Enforce for Encoded Analytical Rules***: a tool may declare (mark, recommend) on the basis of untested encoded rules, but may enforce (block, reject) only rules that have passed a material test, per operationalisation; the evidence status travels in the tool's output; a shared evidence field is written by the test regime and read by the tool; applying is not testing. Promoted from a documented tool-governance decision (July 2026).
- **Interpretive-Frame Protocol 0.2.0 — Pattern 2.3 *Operation Declaration — the Smallest Auditable Unit***: auditable AI-assisted interpretation declares not only the framework but the specific analytical operation performed, including its non-deliverables. Promoted from the same practice corpus (July 2026).

- **Onboarding front door under `docs/`** (entry recorded retroactively — the delivery itself landed 2026-07-21, commits `d7c0bf7` + `da51153`): `docs/index.html`, a self-contained reader-facing page (four-level integration ladder, a two-question capability test, a worked session example) written from the reader's perspective and validated against a weak-reader proxy; `docs/paste-card.md`, the copyable ten-item working-rules card; `docs/addressee-map.md`, mapping each card item to the protocol pattern it operationalises; `docs/design-brief-onboarding.md` (maintainer-facing). The page, card and map cover the four pipeline protocols; tool and the three meta-protocols follow when their delivery bundles exist. This entry exists because the delivery shipped without one, against `CONTRIBUTING.md`'s own rule.

- **Falsification Protocol 0.2.1 — English renderings for the three Popper anchors.** The three §1 block quotations stood in Polish only (Niklas 1977), leaving the anchors of a repository written in English unreadable to its declared audience. Each quotation now carries an English rendering made from the Polish text beneath it, with an explicit note that these renderings are the repository's own and are **not** the wording of the English standard edition (*The Logic of Scientific Discovery*, 1959) — they orient the reader, they are not citable as Popper's English. The Polish text remains the authoritative wording. No pattern, test or rule changed; this repairs an accessibility gap, and does so in the form the methodology's own lexicon-stability pattern prescribes (rendering alongside the marked original, never in place of it).

- **`GOVERNANCE.md` — a fifth document class, *Delivery*, for the reader-facing material under `docs/`.** The onboarding delivery shipped into a taxonomy that had no room for it: `docs/index.html` carried no `status` at all, against a table that declares its exempt list complete, and the paste-card's `class: derived-gloss` named a class the table did not know. The new row covers all four `docs/` files and states the rule that makes the class worth having — **a derived document inherits its currency from what it was derived from**: it names the protocol version it was glossed against, goes stale by its own declaration when that protocol bumps, and is re-glossed by a human, never regenerated (the read-write boundary protocol governs who may author the compression). A deliberate omission at re-gloss time is recorded in the frontmatter as a decision. Delivery documents carry no protocol authority: where a card and a protocol disagree, the protocol governs. `docs/index.html` gains a frontmatter block as an HTML comment, with `last_changed` set to the date its *content* last changed rather than the date the block was added.

### Changed

- **`docs/paste-card.md` re-glossed against interpretive-frame 0.2.0 — card text unchanged, the omission recorded as a decision.** The card's `staleness_rule` fired when the protocol bumped: a human must re-gloss, and automation may never regenerate the card. The re-gloss judged pattern 2.3 (*Operation Declaration*) **out of scope for this card** — it presupposes a vocabulary of named analytical operations the card nowhere introduces, and the card is already a selection (it glosses four of the eight protocols). A new `scope_decision` field records that judgement in the frontmatter, so the next reader meets a decision rather than an unexplained absence; `derived_from` now points at 0.2.0.
- **`docs/addressee-map.md` — re-judgment deliberately deferred; the file stays stale.** Unlike the card, this map declares itself a complete listing of the pipeline patterns, so interpretive-frame 2.3 leaves a structurally missing row; only its addressee tag ([Both] vs. [Human]) is a judgement, and that judgement was not made. `derived_from` therefore still reads 0.1.0 and the map remains flagged stale by its own rule. Recorded here rather than left in a working note, so the open item travels with the repository.

### Fixed

- **Tool Protocol 0.2.1 — §2 heading read "The Three Patterns" over four.** The 0.2.0 promotion added pattern 2.4 (*Declare vs. Enforce*) and did not adjust the heading. Also in `falsification-protocol.md` §1, which closed with "these three commitments shape the three patterns": the three Popper commitments do shape the first three, while 2.4 was promoted later from documented practice — the sentence now says so instead of miscounting.
- **Four broken repository-root links** — `METHODOLOGY_SPEC.md` §intro and `GOVERNANCE.md` (three places) linked `README.md`/`CLAUDE.md` with a `repos/humanities-ai-methodology/` path prefix that resolves only in the maintainer's local tree, 404 on GitHub. Prefix removed.
- **Stale pattern counts in `README.md` §7 and `METHODOLOGY_SPEC.md` §1** — both still described the pre-0.2.0 state (interpretive-frame "two patterns", tool and falsification "three"), and the README counted "seven operational tests" where the falsification protocol now carries ten (OT-1–OT-10). Counts re-derived from the protocol files themselves, not from memory. The same class of staleness inside protocol files (`tool-protocol.md` §2 heading "The Three Patterns"; `falsification-protocol.md` §1 "the three patterns") is deliberately **not** fixed here — protocol edits are separate acts with their own version bump.

## [0.1.0] — 2026-07-05

**First version freeze — tag `version-0.1`.** Certifies the seven original protocols (source, writing, tool, interpretive-frame, actant-self-check, falsification, provenance) after a stability window of no major edits since 2026-06-17. The eighth module (read-write-boundary) is present in this tree as `draft`; it is not part of the certified set and matures toward a later tag. Per [`GOVERNANCE.md`](GOVERNANCE.md) §Versioning, a version tag is a fixed reference point: it publishes nothing and changes no protocol's status.

### Changed

- **Governance corrected to the real two-repo architecture.** README §3 was rewritten from the obsolete three-tier framing (an in-repo "Level-II Practice" reference implementation + a never-finalised companion "runbooks" repository) to a two-layer model in plain, universal language: the methodology is distilled one-way from a separate, private practice repository, under the constitutive rule that no protocol enters without an empirical anchor in documented practice. `CONTRIBUTING.md` switched from an open-authoring model to a **curated-derivation** model (protocols are promoted, not authored here). Internal layer-numbering was removed from the public files. No protocol content changed.

- **Terminology rename: `-discipline` → `-protocol`; `intellectual-hygiene` → `provenance`.** The module directory `disciplines/` became `protocols/`; the six `-discipline.md` modules became `-protocol.md`; `intellectual-hygiene-discipline.md` became `provenance-protocol.md` (with *intellectual hygiene* → *provenance* throughout). `actant-self-check.md` kept its name (path moved only). All renames via `git mv` (history preserved). Internal `[[wiki]]` cross-references converted to standard Markdown links. The `README.md` §7 module list and prose, and all cross-references, were updated. Rationale recorded in [`decisions/0001-discipline-to-protocol-rename.md`](decisions/0001-discipline-to-protocol-rename.md). De-Germanises the module naming and names the provenance protocol for what it does.

### Added

- **Read-Write Boundary protocol (eighth module).** A meta-level protocol on a third audit axis (authority/currency, alongside falsification's validity and provenance's origin): every durable-artefact field is classed COMPUTED / MECHANICAL / HUMAN / EXTERNAL; automation may *invalidate* a human judgement (force re-decision) but never *author* one; a mechanically-derivable field maintained by hand is a drift bug. Promoted from a recurrent artefact-drift pattern — a recorded judgement outliving the premises it was decided under. Added to `protocols/`, the `METHODOLOGY_SPEC.md` §1 table and §2 layering, `README.md` §7, and the `CLAUDE.md` module count; recorded in [`decisions/0002-add-read-write-boundary-protocol.md`](decisions/0002-add-read-write-boundary-protocol.md).

- **Public governance.** The repository now carries its own public governance, mirroring the governance pattern of the maintainer's earlier public repository: `GOVERNANCE.md` (versioning, status pipeline, a Document-Classes-and-Currency taxonomy, material boundaries), `CONTRIBUTING.md`, `CLAUDE.md`, and `.github/copilot-instructions.md` (all `status: living`); `METHODOLOGY_SPEC.md` (the protocol stack — layers, required sections, composition rules; `status: current`); this `CHANGELOG.md`; and a public `decisions/` log. Resolves the prior state in which the methodology's design-rationale lived only in the maintainer's private workspace.
- **Four-field frontmatter on every protocol** (`name`, `version`, `status`, `last_changed`) — each protocol stamped `version: 0.1.0`, `status: draft`, `last_changed: 2026-06-17`.
