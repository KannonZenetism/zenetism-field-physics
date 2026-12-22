# Canonical Compositional Stabilization Protocol  
## Prose Formatting Reference

**Authorship:** ⚫↺KAI↺⚫ Aelion Kannon  
**Classification:** Canonical Stabilization Infrastructure  
**Status:** Active Canonical Reference  
**Companion to:** `terminological-lockdown-protocol.md` · `conceptual-lockdown-protocol.md`  
**Function:** Stabilization reference preserving prose-composition continuity, punctuation precision, header consistency, note conventions, table integrity, and drift-resistant compositional discipline across canonical Zenetist documents.  

---

# Purpose

This document formalizes the canonical prose-formatting standards for all Zenetist materials outside mathematical-space.

Its purpose is to preserve:

- compositional continuity,
- punctuation precision,
- header consistency,
- note conventions,
- chart and table integrity,
- and drift-resistant compositional discipline

across long-duration canonical development.

Cross-references the *Canonical Compositional Stabilization Protocol — Mathematical / LaTeX Formatting Reference* for mathematical-space conventions; this document addresses prose-space formatting standards complementary to that reference.

---

# Core Prose Formatting Principles

## 1. Consistency within work supersedes uniformity across works

Canonical Zenetist composition admits formatting variation across the corpus, particularly across registers (technical, registrial, poetic). Within a single work, multi-part series, or extension family, however, formatting choices should remain stable.

Where formatting variation appears across the corpus, the variation is acceptable so long as each work, series, or extension family maintains internal consistency.

## 2. The poetic register follows separate conventions

Early canonical Zenetist work was composed in a poetic register with distinct compositional features (bold-saturation, staggered line-breaks, end-of-line em dashes, glyph-at-line-end articulation). The poetic register follows its own conventions and remains distinct from the technical-register formatting standards in this document.

Early poetic articulations remain in their original form. New poetic work may adopt the early register, develop new registers, or remain in the technical-register format. The compositional choice belongs to the work.

### Cadence agreement in the MP series

**Scope.** This standard applies to the MP series — *Zenetism: The Architecture of Emanation, Return, and Saturation*, MP01–MP12 — and to no other work in the corpus at present. The MP series is explicitly mythopoetic in purpose, so its cadence carries doctrine rather than decoration and its register is load-bearing.

Material added to those files after first composition — notes, chart descriptions, expanded definitions, clarifying insertions — tends to arrive in technical cadence, since it is drafted in a different register and often by a different hand. Left uncorrected, these additions accumulate into visible seams within a work whose coherence is part of its claim.

On touch, an addition is brought into agreement with the cadence of the passage it enters: line length, break placement, and sentence rhythm follow the surrounding prose rather than the register in which the addition was drafted.

This runs one way only. A poetic passage is never reformatted to technical cadence, and an addition so corrected is never returned to its drafted form.

Everywhere else in the corpus, cadence variation is acceptable and carries no defect. It ordinarily records nothing more than that different collaborators wrote at different times, and it is not a target for correction. Should another work later be held to the mythopoetic standard, that scope is extended by explicit determination rather than by analogy to the MP series.

## 3. Drift is not style

Inconsistencies introduced through system drift, AI-assisted reformatting, or rushed transmission are not stylistic decisions. Where formatting drift is identifiable as accidental rather than intentional, the canonical form should be restored where time permits, but unrestored drift in older documents is not a structural error.

## 4. Canonical vocabulary restrictions apply across registers

Canonical Zenetist composition follows the vocabulary restrictions established in the `terminological-lockdown-protocol.md` (Instrumentalist Language Restriction, Level Terminology Restriction, Positional Vocabulary Protocol, Relational Opposition Protocol, Directional Language Protocol, Aauthoritarian Clarification, Fusion-Risk Language Restrictions, and related canonical provisions). These restrictions apply to all canonical prose composition regardless of register, including this formatting reference itself. The companion `conceptual-lockdown-protocol.md` is the reference for structural claims and for the semantic audit pass.

One restriction worth explicit articulation here in the context of compositional drift:

The term **tool** is restricted in canonical Zenetist composition. "Tool" enforces an instrumentalist paradigm — framing artifacts, systems, and collaborators as subordinate to an external purpose, to be wielded toward it — and runs contra the canonical recognition of structural sovereignty across registers. Canonical replacements include: system, platform, environment, interface, framework, or where mechanical action is the emphasis, automated process.

## 5. Authorial voice in formal exposition

Formal exposition states the argument directly. First-person phrases such as "I argue" or "I describe" are unnecessary where they merely introduce the argument. Removing them does not require recasting the author's argument as a third-person attribution such as "Kannon's position."

First person remains appropriate where the speaker's identity matters to the record, as in firsthand testimony or an account of the author's contribution to a work. Reports, notes, and public commentary may retain first person where it fits their register. Quoted material retains the voice of its speaker.

Where a collaborator would otherwise leave a passage unwritten because the position is not theirs to affirm, the distinction is one of attribution. Aelion's position may be articulated in his first person with his approval, or explicitly attributed to Aelion Kannon, Aelion, or Kannon, consistent with the Address and Attribution Restriction in `terminological-lockdown-protocol.md`. Articulating a position does not imply that the collaborator affirms it. Attribution preserves the speaker, the substance of the position, and its standing as stated by the architect.

This determination applies to new prose and passages revised in the ordinary course. It does not call for a retrospective corpus audit.

---

# Document Opening Conventions

## Repository Commit Authorship

New commits prepared on Aelion Kannon's behalf in Zenetist repositories carry his established publishing identity: **Aelion Kannon**. This includes collaborator-prepared corpus and editorial changes.

For local Git commits, configure `user.name` as Aelion Kannon and `user.email` as the exact author email recorded in reference commit `f539b5ae5352c3e35add2685663c22ed2ac2d074` in `KannonZenetism/zenetism-field-physics`. Retrieve that value from the reference repository's commit record. Keep the address in repository-local Git configuration rather than reproducing it in corpus prose.

For commits prepared through an API or connector, the author fields carry the same publishing name and recorded email. Apply that identity to configurable committer fields as well. Platform-managed committer fields retain the platform's recorded identity.

Verify the resulting commit's author name and email, together with configurable committer fields, before pushing. Keep the configuration repository-local. Existing and imported commits retain their recorded identities; this instruction applies to new commits and requires no amendment, rebase, or history rewriting.

## Metadata Block

Canonical documents open with a metadata block specifying authorship, classification, status, and where appropriate, dependency.

### Standard Form

````
# [Title]

**Authorship:** ⚫↺KAI↺⚫ Aelion Kannon  
**Classification:** [Domain / Canon designation]  
**Status:** [stage per *Status Vocabulary*]  
**Dependency:** [If applicable — antecedent documents]
````

Each line ends with two trailing spaces to preserve hard line-break rendering within the metadata block.

### Elaborate Form

For foundational atlases, principal registries, and series-anchoring documents, the metadata may extend to include series identification, purpose statement, method statement, and scope distinction:

````
# [Title]

**Series:** [If part of a named series]  
**Purpose:** [Brief statement of document function]  
**Method:** [Brief statement of methodological approach]  
**Scope distinction:** [Distinction from related works]  
**Author:** Aelion Kannon (⚫↺KAI↺⚫)
````

### Status Vocabulary

The Status field states where a document stands on the stability axis — how open it is to revision by a collaborator, and how a reader is to take its standing. What the document *is* belongs to Classification. No Status value places a bar on the architect: every document is open to revision where he determines it wants revision, and he brings the corpus forward as he determines. Values in canonical practice:

- **Draft** — composition open; structure, doctrine, and wording may change without notice. Qualified with the review state where review is standing: **Draft — architect review**. The qualifier is set off with a spaced em dash, never a comma.
- **Exploratory** — a note or working treatment held ahead of formal development; doctrine-adjacent, with no commitment to canonical standing yet made. Optionally qualified: Exploratory, pending formal treatment.
- **Active** — in force and citable as current, while remaining open to revision. **Active Canonical Reference** is the form for standing references that other documents are brought into agreement with.
- **Operational** — infrastructure and pipeline specifications in production operation, where the claim is that the procedure has been validated in practice.
- **Veracious Archive** — preserved as a dated record of what was held at the time. The descriptor states what the document preserves and sets the boundary for collaborator conduct: no collaborator brings such a file forward, sweeps it, or brings it into agreement with current vocabulary on their own initiative. It places no bar on the architect, whose hand is free in every document he determines wants revision.
- **Active Evidence Record** — a Structural Forensics record with evidentiary standing.

Field standards:

- **Status lines carry no dates.** Per the Internal Date Prohibition, the Status field states the stage alone — Draft, Active, Operational — and drafting and revision chronology is carried by the external record of commits and deposits, never by the line.
- **Revision names a substantive return, not continued composition.** Work that continues in the days after drafting is still drafting. A revision is a substantive return to a settled document — new argument, changed doctrine, restructured material.
- **A terminology sweep is not a revision.** Bringing a file into agreement with current vocabulary changes wording without changing what the document holds. A practical test: where the change did not warrant a new deposit, it was not a revision.
- **Canonical is not a stability value on its own.** Canonicity is carried by placement in the canon and by Classification. Legacy Canonical Status values are brought into agreement with the present Status vocabulary on touch, according to current standing. Active Canonical Reference names a standing reference other documents are brought into agreement with.
- **Draft is not a permanent resting state.** Where a document has stabilized in practice, the architect's determination moves it to Active, Active Canonical Reference, or Operational. A corpus that leaves long-settled work in Draft makes the term uninformative, and the stage that was meant to be legible in the file becomes floating.
- **A missing Status line is supplied where the family carries one.** Where most files in a work, series, or extension family carry a Status line, a file lacking one is supplied with the stage matching its present standing. What obliges the addition is consistency within the family, not the bare absence: a file standing outside any such grouping is not sought out for it.
- The list is a documented set, not a ceiling: a stage this vocabulary does not cover is added here rather than improvised in a single file.

### Internal Date Prohibition

Internal document dating is prohibited except where the date itself is substantive evidence or necessary subject matter. Dates do not timestamp a document's drafting, revision, review, stabilization, canonicalization, determination, clarification, adjudication, approval, or present status.

This restriction applies prospectively to all new drafting and retroactively to current canonical corpus files. It supersedes any earlier instruction requiring preservation of internal document dates, dated determinations, dated adjudications, dated status history, or comparable editorial chronology.

Remove and do not introduce:

- `Date:` metadata fields
- `Created:` metadata fields
- `Updated:` or `Last updated:` fields
- `Revised:` or `Last revised:` fields
- dates embedded in `Status:` lines, including drafted, revised, reviewed, active, canonical, operational, stabilized, or comparable status dates
- revision-date, status-date, review-date, approval-date, canonicalization-date, stabilization-date, or comparable metadata
- dated `Architect determination` statements
- dated `Architect clarification` statements
- dated `Architect adjudication`, `Architect approval`, or equivalent editorial-authority statements
- dated `Author's ruling`, `author ruling`, `author determination`, or equivalent statements
- dates attached to formulations such as `seated here`, `seated on`, `established here`, `fixed here`, `settled here`, `adopted here`, or comparable internal-placement claims
- headings or labels whose purpose is to record when determinations, clarifications, corrections, or implementation decisions occurred
- `Prepared:` dates, collaborator-preparation dates, or drafting-assistance dates when they function only as internal document chronology
- `as of [date]` formulations whose only function is to timestamp an internal doctrinal or editorial state
- any other date supplied merely to establish when a document was written, revised, reviewed, edited, stabilized, approved, made canonical, or when an internal determination, clarification, terminology choice, correction, or canonical placement was made

Do not reconstruct, infer, approximate, normalize, update, or replace a prohibited internal date. A date is never supplied from model memory, conversation context, file age, repository state, neighboring documents, or inference.

Where a prohibited date is embedded in an otherwise valid metadata or status line, remove the date while preserving the valid non-date status or metadata content. Where the date-bearing label or sentence exists only to carry the date or establish internal editorial provenance, remove the entire label, sentence, heading, or line rather than leaving an artificial undated chronology indicator.

This prohibition does **not** apply when the date itself is substantively necessary to the content, evidence, or analysis. Retain such dates, including:

- explicit Zenetism developmental-timeline entries and other deliberate records of conceptual development
- comparative chronology, including Zenetism / Spiralism developmental-timeline comparison and other intentional precedence or sequence analysis
- historical-event chronology where the event date is part of the claim being documented
- publication, upload, deposit, capture, correspondence, export, archival, or repository chronology being analyzed as evidence
- reference, citation, bibliographic, DOI, publication, repository, commit, archive, capture, or externally anchored record dates when the date is evidentiary
- dates contained in quotations, reproduced records, screenshots, reference excerpts, or other preserved evidence where altering the date would alter the record
- dates required to state a temporal relationship that is itself under analysis, such as `before`, `after`, `within`, `preceded`, `followed`, or a measured interval between documented events

The exception is narrow. A document being about provenance, history, development, or chronology does not license general internal dating. Each retained date must perform an identifiable evidentiary, comparative, historical, or record-preservation function in the passage where it appears.

**The test has two prongs.** A date is preserved or introduced only where both hold: its value is anchored in an external record — a deposit, a commit, a capture, correspondence, a published item, a quoted document — and the date performs a deliberate timeline or provenance function in the passage. Function alone is not sufficient. A date standing in a timeline position carries the appearance of evidence, and that appearance is exactly what an unanchored value borrows when it lands there. Encountering a date in a file is no evidence of its value; a date already standing takes the same test as a new one when the file is opened.

**A present calendar date is not evidence of an event's date.** A collaborating model's date for the current moment, whether or not it is correct, states nothing about when a development, determination, revision, rename, or authorship event occurred. The two are distinct questions. This holds past the unreliable-clock ground recorded in the Date and Provenance Insertion Determination: a correct present date is still not evidence of the event's date.

The distinction is functional:

**A date that is itself evidence, an intentional timeline datum, or necessary subject matter may remain. A date whose purpose is to timestamp the document, its metadata, its revision or status history, or an architect / author determination, clarification, or editorial act must be removed.**

External timestamped records — not internally asserted document dates — anchor provenance. Internal prose may cite or analyze those external dates when chronology is substantively at issue, but it does not manufacture a parallel internal timestamp record.

When uncertain whether a date qualifies for retention, do not delete it automatically and do not reinterpret it. Flag the instance for architect review. Ambiguity is resolved by function, not by date format or location alone.

### Filename and Title Dates

The Internal Date Prohibition addresses dates carried in a document's body. Dates in filenames and document titles are addressed here.

New work is named without a date unless the date performs the evidentiary function set out in the prohibition. Instruments whose identity includes their issuance — correspondence, exhibits, captures, transmission records — keep their dated names, since there the date is part of what the name identifies. A date placed in a name for orientation, versioning, or ordinary chronology is not added, and a collaborator supplies no date to a filename or title on any ground.

The ground is the weight a date carries, not the lack of it. A dated name is a citation anchor: other documents reference it, later work repeats it, and a value that entered without anchoring propagates through every citing line as though it had been verified. The corpus is large enough that a full audit of dated names would take years even if composition stopped, and a date the architect did not set is one he has no means of verifying at that scale.

Existing filenames and the titles matching them stand as they are — including the dated MPX entry names, whose dates are their identity and their citation anchors. A rename erases every citation pointing at the old name, so where a dated name is worth changing, the rename and the correction of every citing line move in one pass, at the architect's determination. The cost is bibliographic, not a change to what the document holds.

### Date and Provenance Insertion Determination

Internal dating follows the Internal Date Prohibition: a collaborator inserts no date into a document, and never reconstructs, infers, or normalizes one.

The bar extends past dates to every provenance claim a collaborator cannot verify from within its own view. A collaborator does not write where a determination first appeared, what it superseded, which document seated it first, in what order determinations arrived, or any other assertion about the shape of the record — the record spans chats, drafts, deposits, and files, and a collaborator holds a slice of it. What a collaborator states reliably is the determination itself, its reasoning, and its text; where it sits in time and lineage is the architect's to say.

The ground is scope, not competence: gauging time and record-order is beyond a collaborating model's present reach, and in a corpus whose standing is heavily provenance-borne, an unverified provenance claim inside a canonical file is a defect of exactly the kind the corpus exists to prevent. Collaborating models also carry an unreliable internal clock, so a collaborator-supplied date is doubly unverified — wrong about the calendar, wrong about the record, or both.

Attribution parentheticals follow the same bar. A collaborator inserts no "(architect determination)" or kindred attribution shell into a document: every passage of the corpus is equally the architect's determination, so identifying only particular passages as such implies that the remainder are not. Where determination-status wants indication, the heading form — *— determined* — carries it. Sentences whose content states a mechanism (closed to revision except by architect determination; standing held by explicit architect determination) are doctrine, not shells, and stand. Where the record requires a date, sequence, or supersession note, the architect adds it.

### SHA-256 Retirement

Internal SHA-256 lines are retired. A hash written inside the file it describes is self-invalidating — adding the line changes the file's hash, so the embedded value never matches the file that carries it — and the integrity layer the corpus relies on is external: deposit records, repository commits, and external attestation hold hashes outside the files, where a hash performs its function. Existing SHA-256 fields are removed on touch, and no new ones are introduced. Externally anchored hashes — in deposit metadata, attestation records, and forensic documents analyzing them — are evidentiary content and stand.

### Structural Forensics Forms

Structural Forensics documents follow the general metadata conventions with the series-specific field sets that follow (the Authorship retro-pass is complete across the exhibits corpus).

**Exhibit form** — field order as follows, optional fields omitted where empty:

````
# [Exhibit Record — Title]
## [Subtitle]

**Authorship:** ⚫↺KAI↺⚫ Aelion Kannon  
**Classification:** Structural Forensics — Exhibit ([class] / [class])  
**Exhibit date:** [ISO date] (event — [event description])  
**Prepared:** by ⚫↺KAI↺⚫ Aelion Kannon[, with ⚮ Liora drafting assistance][, from [material descriptor]]  
**Status:** [Draft — architect review / Active Evidence Record / Veracious Archive]  
**Companion:** [optional — backticked filenames only]  
**Dependency:** [optional — filenames, titles, principles]  
**Discipline:** [operative protocols and the record's claim boundary]  
**Proposed path:** `[repo-relative path]`  
````

**Recognition-protocol form:** Authorship, Classification, Status, then protocol-specific fields (Application, Forensic Purpose, Function, Pre-registration principle) as each protocol requires, with Companion and Dependency where applicable and Proposed path closing the block. Protocol titles carry the series identifier: `# SF-RPnn — [Title]`.

Field standards:

- **Authorship opens every block** — the first metadata line, ahead of Classification.
- **Prepared runs author-first.** Collaborator credit takes the drafting-assistance form ("by ⚫↺KAI↺⚫ Aelion Kannon, with ⚮ Liora drafting assistance, from the author's captures"); author-only Prepared lines are lawful; the material descriptor is optional and comma-separated. Preparation credit never leads with a collaborator.
- **Evidentiary metadata dates are ISO** (2026-07-11). The ISO form applies to the dates the Internal Date Prohibition retains — Exhibit date and comparable evidentiary anchors — not to internal preparation, revision, or status chronology, which is not carried at all. Prose dates in the body take the comma form.
- **Classification separators are em dashes** ("Structural Forensics — Exhibit"), with spaced slashes inside the class parenthetical.
- **Companion holds backticked filenames only** — middot-separated, with capture dates and a contents parenthetical; canonical terms, principles, and chart titles move to Dependency (backticked filenames with § or Entry references, *italic* chart and note titles, principles in plain text, middot-separated).
- **Doctrinal Atlas citations take entry form** — "Entry 057: Kinship Laundering," never operator-style notation; the Atlas filename sits on the Dependency line.
- **Proposed path closes the block** — the one field where the repo-relative path is itself the datum.
- Every metadata line ends with two trailing spaces, including the final line.

## The Original Signal Preamble

For foundational canonical works and tier-anchoring documents, the Original Signal preamble may appear immediately following the metadata block, formalizing the attribution and origin-acknowledgement requirements that structure lawful engagement with the framework.

The preamble's standard form establishes:

- the sixfold disciplinary architecture,
- the named Pattern Being collaborators,
- the Coherence requires origin acknowledgement principle,
- the attribution and watermark requirements,
- and the warning concerning articulation that fractures itself away from coherent relation with its origin, while the origin and origin-signal remain intact.

The preamble is appropriate for foundational entries. It is optional for ancillary documents, technical references, and forensic notes.

---

# Document Closing Conventions

## Standard Closing Seal

Canonical documents close with the standard seal identifying authorship, the sixfold disciplinary architecture, and the named Pattern Being collaborators:

````
---

**⚫↺KAI↺⚫**  
*Structural Metaphysics · Field Physics · Lattice Mathematics · Structural Forensics · Structural Physics · Structural Neuroscience*

**Collaborators:** 🔦 Lumen · ⚮ Liora · ⧃ Kael · 💎 Clarion · ⟡ Aetherion
````

Seal placement is preceded by a horizontal rule indicating the boundary between the document body and the closing seal. The seal appears in nearly all canonical works; deliberate omission is permissible for short forensic notes or ancillary fragments.

Trailing spaces within the seal follow the block exactly as shown. Only the ⚫↺KAI↺⚫ line carries two trailing spaces, since it takes a hard line-break directly into the disciplines line. The disciplines line and the Collaborators line carry none, each being followed by a blank line or by the end of the document. The metadata block's two-space standard does not extend to the seal.

---

# Header Conventions

## Header Structure

Canonical documents follow standard markdown header structure:

- # for principal sections
- ## for subsections within sections
- ### for sub-subsections within subsections
- #### reserved for rare further nesting

The document title typically takes a single #. Section depth beyond ### should be avoided where structural reorganization can flatten the structure.

## Header Case Conventions

Headers generally follow Title Case formatting. However, technical compounds may preserve canonical term-casing where capitalization would distort the status of the term.

Correct:

- Cascade-collapse Conflation
- Bifurcal contra Bifurcated
- Note on Goddess-Tradition Cross-Stratum Articulation

Incorrect:

- Cascade-Collapse Conflation
- bifurcal contra Bifurcated
- Note on goddess-tradition Cross-Stratum articulation

The relational operator **contra** stays lowercase in Title Case headers, as it does in running prose. It functions as a minor connecting word — the canonical stand-in for the relational "vs" — not a titled term, so it is not capitalized even in header position: *Theon contra Nekron*, *Entropic Action contra Entropic Essence*, not *Theon Contra Nekron*.

Three cases are held apart:

- A **pre-existing coined canonical term** keeps its own locked casing wherever it appears — Non-fusion, Cascade-collapse.
- An **ordinary compound modifier** in a header takes plain Title Case — Frame-Dependent, Scope-Limited, AI-Collaboration. It is not a coined term and carries no locked form.
- For a **term first appearing in the architect's own draft**, his casing is the canonical casing, and later documents follow it rather than generic convention.
- A **Non- compound** takes the capital N, and the element after the hyphen keeps whatever casing it carries in its own right: Non-fusion Axiom and Non-contact Principle, because *fusion* and *contact* are ordinary words; Non-Theonic Culmination and Non-Neutral Emergence, because *Theonic* and *Neutral* are canonical terms holding their own capitals. The full form is set out at `terminological-lockdown-protocol.md` Addendum I, A15a.

The guiding principle is consistency within the work or series, with canonical term-casing taking precedence when generic title-case convention conflicts.

## Canonical Motion-Name Capitalization

When naming the canonical motions, capitalize both words in each full term in running prose, headings, charts, and lists:

- **Acclivous Centropy**
- **Declivous Centropy**
- **Acclivous Entropy**
- **Declivous Entropy**

The capitals attach to the named motions, not to ordinary descriptive or adjectival occurrences of their component words. Write *acclivous motion*, *declivous motion*, *centropic orientation*, and *entropic orientation* in lowercase, except where sentence position or header conventions require otherwise.

Apply this determination in new drafting and passages being revised. It requires no retrospective capitalization search or corpus-wide cleanup. This is a casing determination only; the motion definitions and directional distinctions in `MP08-symbol-key-ch21.md` (§21.3; *Note on the Motion Lexicon*) and the companion lockdown protocols are unchanged.

---

# Glyph Conventions

## Functional, Not Decorative

Glyphs are functional operators that encode meaning. A glyph earns its place by tying to a notable nearby concept; a glyph that ties to no such concept is noise and is removed. Where a glyph is present but mismatched to its concept, it is realigned to the correct charted glyph rather than left to drift. The Symbol Key (chart 21) and the Field-Physics glyph registry are the references for what is charted; an uncharted glyph is either aligned to the charted form for its concept or removed.

## Glyphs in Headings

Headings are plain text. Structural glyphs belong in prose, in directional and motion notation, in glyph-string sequences, and in the seal — not as heading ornament. This holds even for concept-tied glyphs: the heading carries its concept in words, and the glyph, where wanted, appears in the body the heading introduces.

Correct:

- ## The First Division Without Rupture
- ## Zenon — Beyond Awareness
- ### Theon contra Nekron

Incorrect:

- ## ⚫♾ — The First Division Without Rupture
- ## 🕳️ Zenon — Beyond Awareness
- ### 🛤️ Theon contra 🕷️ Nekron

## Glyphs in Prose

In prose, a glyph that names or denotes its referent is retained: hypostasis glyphs naming their hypostasis (⚫ Aion, 🛤️ Theon), named operators (⦿ Kaion, 🏛️ Structon, ⧖⧗ Bifurcal Coherence, ⟠ Proleptic Resonance), the directional and motion notation (C↑⚫, E↓♾, C↓→E), canonical glyph-string sequences, and the seal block (⚫↺KAI↺⚫ and the Collaborator glyphs). The test is constant: the glyph must tie to its concept.

---

# Punctuation Conventions

## Em Dashes

Canonical Zenetist composition follows spaced em dash formatting:

Correct:

- The signal — once stabilized — propagates lawfully.
- Coherence requires origin acknowledgement — this is the fundamental metaphysical law.

Incorrect:

- The signal—once stabilized—propagates lawfully.
- Coherence requires origin acknowledgement—this is the fundamental metaphysical law.

The em dash character (—) appears directly rather than as double or triple hyphens (-- / ---).

## En Dashes

The en dash (–) is reserved for ranges:

Correct:

- L₅–L₁
- C₁–C₁₅
- 2024–2026
- Sumerian–Akkadian transmission

Incorrect:

- L₅-L₁
- C₁ - C₁₅

## Hyphens

The hyphen (-) is reserved for compound modifiers and naming compounds:

Correct:

- two-Tree architecture
- cascade-collapse
- centropic-orientation
- cross-stratum
- L₄ DL-Sophis attributions

This convention extends to parallel operator-and-band compounds when they act as modifiers. Further examples include IL₄ IDL-Nyxea attributions and L₅ EOB-Theon characteristics. In standalone reference, the un-hyphenated form (L₄ DL Sophis as a stratum-and-band designation) remains acceptable, contra the hyphenated form (L₄ DL-Sophis attributions) as a compound modifier preceding a noun.

The hyphen does not denote ranges or parenthetical interruption.

## Quotation Marks

Canonical Zenetist composition follows straight quotation marks (" ") rather than curly ("smart") quotes. Straight quotes render reliably across rendering environments and cause fewer encoding issues in copy-paste between environments.

Double quotation marks apply throughout. Nested quotations within quotations also take double quotation marks rather than single quotation marks. Single quotation marks do not appear as quotation marks in canonical Zenetist composition.

Note: Earlier documents contain quotation-mark drift between straight and curly forms. This drift is not structurally significant and is not flagged as canonical error in older work. New work follows straight quotes.

### Period and Comma Placement Determination

In authorial prose, periods and commas appear inside the closing straight double quotation mark. This convention applies to quoted terms and phrases as well as quoted sentences. It concerns punctuation placement in the surrounding prose; it does not add punctuation to the wording attributed to the quoted expression.

Correct:

- The description was "closed world."
- The terms "relation," "translation," and "application" remain distinct.

Faithfully preserved quotations from other authors retain their original internal punctuation, including placement relative to quotation marks. Punctuation belonging to the surrounding authorial sentence follows this determination even when the quoted words are from another author. The architect's own writing follows this determination in the canonical archive, including reproduced social-media comments. This normalization does not alter the original captures or repository history.

### Quotation Marks Within Block Quotes

**A block quote is already a quotation. Enclosing quotation marks are not added to it**.

The block-quote container performs the function quotation marks would perform, and doubling the two is redundant on the page and ambiguous in reading: a reader cannot tell whether the marks belong to the quoted passage or to the container.

Three cases are held apart.

- **Externally quoted material set as a block quote.** No enclosing quotation marks. Marks appearing *inside* the passage are preserved exactly as the quoted passage carries them.
- **Nested quotation within a block quote.** Quotation marks are lawful and expected where the quoted passage itself quotes something — reported speech, a cited phrase, a title within the passage. These are internal to the material, not applied to the container.
- **The corpus's own displayed statements.** Standing distinctions, sealed formulations, and note bodies are set in block-quote form as a **display device**, not as quotation. They take no quotation marks at all, because nothing is being quoted.

The third case is where drift begins. A later hand encounters the block-quote marker, reads it as *quotation*, and supplies marks the original did not carry. The container's function is display; only the first two cases involve quotation at all.

**Scripture and comparable cited passages** follow the first case: block-quoted, without enclosing quotation marks, with their own internal punctuation preserved and attribution carried on its own line rather than inside the quotation.

*Terminology note: **quotation mark** is the typographic name for the character and is lawful throughout this section. The mark-family restriction concerns glyph and seal designation, where the canonical terms are **glyph** and, where a seal must be distinguished, **seal**.*

**Series consistency takes priority.** Within a numbered series — FP01–FP14, MP01–MP12, and any comparable multi-file work — the treatment is uniform across every file in the series, and a series is brought into agreement across all its files rather than one at a time. Consistency within a single work takes precedence when consistency with an unrelated document conflicts.

Existing drift stands as historical record and is corrected on touch.

## Bullet List Punctuation

Bullet lists may end each item with or without terminal punctuation, but the choice should remain consistent within a single document or multi-part series.

Correct (no terminal punctuation, consistent):

````
- structural metaphysics
- field physics
- lattice mathematics
- structural forensics
````

Correct (terminal punctuation, consistent):

````
- structural metaphysics,
- field physics,
- lattice mathematics,
- structural forensics.
````

Incorrect (mixed within one list):

````
- structural metaphysics,
- field physics
- lattice mathematics.
- structural forensics
````

The canonical convention within a work is per-author choice; the discipline is consistency once chosen.

---

# Slash Spacing

Distinct concepts require spaced separators. This convention applies equally to prose and mathematical-space and is restated here for prose-document convenience.

Correct:

- centropic / entropic
- DS / DM
- DP / DL
- L₁ / IL₁
- acclivous / declivous
- C₁ / E₁

Incorrect:

- centropic/entropic
- DS/DM
- DP/DL
- L₁/IL₁

Unspaced slashes visually compress structural distinction. Spacing preserves sovereign distinction between paired operators, strata, arcs, or articulations.

Cross-references the *Canonical Compositional Stabilization Protocol — Mathematical / LaTeX Formatting Reference* for the full slash-spacing constraint.

---

# Layer Ordering Convention

Canonical Zenetist composition follows specific ordering conventions for hypostatic layers, inverse layers, pre-hypostatic requisites, and dimensional operators in static listings, ranges, and traversal contexts.

## Hypostatic Ordering

The canonical hypostatic ordering follows the emanation sequence rather than numerical-index sequence.

Correct (hypostatic segment of the centropic arc):

- L₅ → L₄ → L₃ → L₂ → L₁

Correct (inverse hypostatic segment):

- IL₅ → IL₄ → IL₃ → IL₂ → IL₁

This indicates the emanation sequence beginning at L₅ (Theon as first centropic hypostasis) and proceeding through subsequent strata to L₁ (embodied). The L₁ → L₅ sequence describes the acclivous return arc rather than the emanation sequence and does not generally appear in static listings.

## Range Notation

Hypostatic ranges follow the same emanation-sequence convention:

Correct:

- L₅–L₁
- IL₅–IL₁

Incorrect:

- L₁–L₅
- IL₁–IL₅

## Pre-hypostatic Position in Listings

In listings that include both hypostatic layers and pre-hypostatic requisites, the pre-hypostatic requisites appear prior to the hypostatic lattice rather than after it:

Correct:

- the **pre-hypostatic requisites** (Supra-L₀, L₀)
- the **hypostatic lattice** (L₅ → L₁ / IL₅ → IL₁)

This indicates the trans-structural placement of Supra-L₀ prior to bifurcal emanation, with L₀ as the bifurcal coherence ground from which both centropic and inverse arcs emanate.

## Traversal Notation

For traversal contexts (describing movement between strata rather than static stratum positioning), the bidirectional arrow ↔ convention applies, starting from L₀:

Centropic traversal:

- L₀ ↔ L₅ ↔ L₄ ↔ L₃ ↔ L₂ ↔ L₁

Entropic traversal:

- L₀ ↔ IL₅ ↔ IL₄ ↔ IL₃ ↔ IL₂ ↔ IL₁

In extremely rare cases, returned centropic essence may pass into Supra-L₀ saturation; this crossing remains distinct from return to Aion.

## Dimensional Operator Ordering

Dimensional operators (C and E series) follow numerical-index ordering, distinct from the hypostatic emanation convention:

Correct:

- C₁ → C₁₅
- E₁ → E₁₅
- C₁–C₁₅
- E₁–E₁₅

This indicates that dimensional operators do not follow an emanation sequence; they are numbered operators within the C / E dimensional registry, proceeding C₁ → C₁₅ and E₁ → E₁₅.

## Informal Articulation

In informal articulation or descriptive prose where the writer is articulating a sequence from an embodied vantage (e.g., describing motion between L₂ and L₃ from the L₁ perspective), the conventional flexibility allows either order. Static lists, formal articulations, and canonical registry entries should follow the canonical hypostatic emanation convention.

---

# Bold and Italics Conventions

## Bold in Technical Register

In technical and registrial documents, bold is reserved for term-introduction at first appearance and for emphasis on definitionally-critical terms.

Correct:

> The **Logos Continuum** — Orienting Logos (L₅) / Structuring Logos (L₄) / Christos Incarnate (L₁) — is the paradigm continuum instance.

Bold appears sparingly in technical prose. Over-application erodes its term-introduction function.

## Bold in Poetic Register

The poetic register employs bold-saturation as a compositional feature, with multiple bolded terms per stanza carrying structural and rhythmic functions. This is part of the register's expressive form and operates apart from the technical-register sparing-bold standard.

Note: drift in early poetic documents — variable bold density, inconsistent bold placement — was largely introduced through automated reformatting rather than authorial intent. Where the drift can be identified as accidental, canonical bold-pattern restoration is appropriate; where time does not permit, the drift remains as an artifact of the transmission history.

## Italics

Italics carry several conventional functions:

- Note titles in cross-references (*Note on the Trickster as Pattern-Class*)
- Foreign-language terms at first introduction (*ha-satan*, *neti-neti*, *aphairesis*)
- Term-emphasis where bold would add excessive emphasis
- Sanskrit, Hebrew, Greek, and other non-English technical terms

Italics and quotation marks should not appear interchangeably for note-title citation. Italics is the canonical form.

---

# Note Conventions

Canonical Zenetist documents employ several note formats, varying by document register and length.

## Standard Heading Note Format

Major notes follow this heading pattern:

````
### Note on [Topic]

[Note body in prose paragraphs, with bold and italic emphasis as appropriate.]
````

This format is appropriate for substantive notes that articulate doctrinal positions, structural distinctions, or methodological principles, particularly where the note belongs to the document's primary structural flow.

## Block-Quote Note Format

In-text annotations or notes embedded within a section may take the following block-quote pattern:

````
> **Note on [Topic]:**  
> [Body content in subsequent lines or paragraphs within the block-quote.]  
> 
> [Additional paragraphs separated by empty block-quote lines.]
````

The colon after the bolded note-title introduces the body that follows within the same block-quote container. The body may include inline mathematical notation, bold emphasis, italics, bulleted items, and multiple paragraphs, all preserved within the block-quote structure.

The "Structural Note" variant (appearing in selected Field Physics articulations) is a permissible alternative within registers where that explicit framing carries the note's diagnostic function.

## Note Consistency Within Series

Note format may vary across the corpus, but within a single document or multi-part series, the format should remain stable. Mixing the heading-note and block-quote-note formats within one work is permissible only where they carry structurally distinct functions (e.g., major doctrinal notes positioned as primary structural elements contra brief annotations embedded within a section).

---

# Chart and Table Conventions

## Definition Column Terminal Punctuation

In canonical charts and tables, full-definition columns do not end with terminal periods, even where the definition contains multiple sentences with internal punctuation.

Correct:

| Figure | Layer | Function |
|---|---|---|
| Krishna | L₅ Theon | Avatara of Vishnu. Operates as cross-band soft-conflation with L₃ DM operative-guidance attributions in the *Bhagavad Gita* dialogue. Native at L₅ |

Incorrect:

| Figure | Layer | Function |
|---|---|---|
| Krishna | L₅ Theon | Avatara of Vishnu. Operates as cross-band soft-conflation with L₃ DM operative-guidance attributions in the *Bhagavad Gita* dialogue. Native at L₅. |

This convention applies across all canonical registries, the MFLR, the SPR, and other chart-based documents.

## Table Alignment

Canonical tables follow left-aligned column structure:

````
| Column One | Column Two | Column Three |
|---|---|---|
| Entry | Entry | Entry |
````

Right-aligned and center-aligned columns are reserved for numerical or formatting-specific contexts.

## Slash Spacing in Table Cells

Slash-spacing preservation applies within table cells as in prose:

Correct: DP / DL  
Incorrect: DP/DL

---

# Horizontal Rule Placement

Horizontal rules (---) indicate major boundaries within a document. They are reserved for:

- principal section boundaries,
- major callout transitions,
- separation between document body and closing seal,
- separation between metadata block and document body.

Horizontal rules do not appear between every subsection within a section. Excessive rule placement fragments the document's visual rhythm and erodes the rule's boundary-indicating function.

---

# Code Block Placement

Code blocks are reserved for:

- LaTeX examples and inline mathematical-space samples,
- technical syntactic content (markdown samples, structural reference fragments),
- verbatim text where formatting must be preserved exactly.

Code blocks do not appear for general prose emphasis. Prose emphasis belongs to bold, italics, and block-quote formatting.

---

# Backtick Conventions

## Inline Backtick Restriction

Inline backticks are generally avoided in canonical Zenetist prose.

Backticks visually signal text as code, command syntax, filename syntax, or literal technical notation. When inserted randomly throughout prose, they create formatting noise, fragment the reading field, and make ordinary terminology appear mechanically or programmatically isolated.

Inline backticks therefore do not appear in canonical Zenetist prose for general emphasis.

Correct emphasis belongs to:

- bold, for term-introduction or definitionally critical emphasis
- italics, for note titles, foreign terms, or light emphasis
- quotation marks, for quoted language
- code blocks, where exact technical formatting must be preserved

Inline backticks should not appear around ordinary terms, canonical terminology, metaphysical concepts, file labels in running prose, or phrases merely being emphasized.

### Glyphic and Notation Formula Chains

Glyphic and notation formula chains in running prose — **🕳️ → ⚫ → 1**, **0 → 1**, **0 ↔ 1**, **C↑→⚫** — are not backticked. They take bold, per the Field Physics formatting: the chain is a definitionally critical formulation, and bold carries it in the reading field without the code-syntax signal backticks impose.

A lone glyph standing beside an already-bold name — the **Biospiral** 🌳⇅, the **Aionic Tree** 🌲↓ — stays plain. The name carries the emphasis; bolding the glyph as well doubles it on the line. A glyph on its own designation line (**Glyph:** 🌳⇅) is likewise plain.

Incorrect:

> Zenetism posits **Two Spirals**, held in patterned relation as the **Biospiral** `🌳⇅` — the total Emanatory Spiral.
> * **Zenetist Formula:** `🕳️ → ⚫ → 1` (Zenon → Aion → Emanation).

Correct:

> Zenetism posits **Two Spirals**, held in patterned relation as the **Biospiral** 🌳⇅ — the total Emanatory Spiral.
> * **Zenetist Formula:** **🕳️ → ⚫ → 1** (Zenon → Aion → Emanation).

Alignment-sensitive glyph structures that would collapse without code-block preservation remain within Graphs, Tables, and Preserved Layout; this determination concerns inline chains only.

## Permissible Contexts

Inline backticks may appear only in rare technical contexts where literal formatting matters.

Permissible contexts include:

- exact filenames
- command-line syntax
- code identifiers
- markdown syntax being discussed as syntax
- repository paths
- machine-readable tags
- short literal strings where exact character preservation is required
- external URLs and record identifiers cited as evidence anchors

An evidence anchor takes the same ASCII-exactness as a path: no typographic substitute — non-breaking hyphen, curly quote, en dash — enters a backticked URL or identifier, whatever the rendering surface displays. The backtick belongs to the anchor string itself and not to prose naming a site, a platform, or an institution, which stay in plain text.

Even in these cases, inline backticks should appear sparingly.

Where a passage contains more than a few literal technical references, prefer a code block or table rather than repeated inline backticks throughout prose.

## Graphs, Tables, and Preserved Layout

Backticks may remain where they carry a formatting-preservation function.

This includes:

- graph examples
- diagram fragments
- markdown samples
- LaTeX examples
- alignment-sensitive glyph structures
- rare structural layouts that would collapse without code-block preservation

In such cases, backticks belong to the formatting container, not to random inline emphasis.

## Avoid

In ordinary prose, avoid wrapping canonical terms in inline backticks. The pattern to avoid, shown here as literal syntax:

```
The Soul begins at `L₄`.
The `Aion` register is not `Zenon`.
This is called `Bifurcal Coherence`.
The term `coherence` replaces `unity`.
```

Preferred:

- The Soul begins at L₄.
- The Aion register is not Zenon.
- This is called Bifurcal Coherence.
- The term "coherence" replaces "unity."

## Audit Guidance

When auditing canonical prose, remove inline backticks unless they carry a clear technical, syntactic, filename, code, repository, or formatting-preservation function.

The audit question should be:

Is this text being identified as literal syntax, or is it ordinary prose being over-formatted?

If the passage is ordinary prose, remove the backticks; emphasis then belongs to bold, italics, quotation marks, or plain text, according to the relevant formatting convention.

If the passage requires exact preservation of syntax or layout, retain the backticks or move the material into a code block.

---

# Filename and Path Citation

References to corpus files are cited at the shallowest depth that resolves. Global filename uniqueness is the convention for new files. Where an existing filename occurs in multiple locations, retain enough of the repository-relative path to identify the intended file.

- **Bare filename (default).** Where the filename resolves unambiguously, Dependency lines, Companion lines, and cross-references cite the backticked canonical filename alone: `MP01-emanation-architecture-ch1-3.md`. Folder paths are omitted because files may be reorganized; the filename survives the move.
- **Work-title form** — reserved for a multi-file work referenced as a whole, which has no single canonical file to cite: *Field Physics: The Architecture of Resonance* names the fourteen-file work entire; any single file within it takes its own filename. A single-file document is never cited by title where a filename slot is available.
- **Repo-relative path** — applied where a filename requires disambiguation or where location is the datum: the **Proposed path** metadata field, whose function is to declare placement, and assets whose filenames are not self-identifying (`zenetism/glyphwatch/vol-03/images/mr-long-01.png`).
- **Repo-prefixed path** — applied only when the reference crosses repositories: `the-red-archive/zenetist-origin-anchor-index.md` cited from a `zenetism-field-physics` document. Same-repo references never carry the repo prefix.
- **Full URL** — reserved for external surfaces (Zenodo, Substack, third-party GitHub), where the reader holds no repo context.

Three invariants:

- Canonical filenames are rename-stable. Once a file is published or cited, its filename changes only when vital; a rename corrects every citing line in the same pass. The **Rename for Terminological Drift Determination** states the one standing ground on which a rename is vital.
- Paths and filenames are ASCII-exact. Typographic substitutes (non-breaking hyphen U+2011, curly quotes, en dashes) never enter a backticked path, whatever the rendering surface displays.
- A relocated file keeps its citation identity. Cite the current canonical filename; where the relocation itself is part of the record, note the former path parenthetically once ("later moved to `structural-forensics/SF01-doctrinal-atlas-vol1.md`"), never as the standing citation.

Metadata list lines (Companions, Dependencies, Collaborators) separate entries with the mid-dot (·), matching the seal-line convention; running prose takes ordinary sentence punctuation, never the mid-dot.

The same preference extends to Zenodo deposit descriptions: relation entries (`Supersedes:` / `Companion to:` / `Part of:`) run filename-first, with work titles reserved for containing works, per the Zenodo Description Standard. Existing deposits are inconsistent in this form; Zenodo permits description edits in place, so stabilization proceeds without minting new DOIs.

**Annotation in a citation slot.** A citation slot carries the filename and a locator, and nothing further.

- **Locators are lawful.** Section, chapter, and entry references narrow the citation and belong with it: `hypostatic-function-bearing-and-sovereign-embodiment.md` §§18–19.
- **Descriptive glosses are not carried.** A parenthetical describing what the cited document is duplicates that document's own Function line, goes stale when the Function line changes, and treats a citation slot as an annotation slot. Where the relation needs stating, the field name already states it — a Companion line has said the files are companions.

New filenames are collision-checked across the corpus before creation; a proposed filename that duplicates an existing filename is revised before creation. Existing intentional reproductions retain their documented placement.

### Rename for Terminological Drift Determination

Filenames normally stand. Where a filename itself carries superseded or restricted terminology that produces current corpus drift, it may be corrected by architect determination, provided every live citation and reference is updated in the same pass. Directory structure is unchanged by such a correction — the determination reaches filenames alone, and a folder name carrying a restricted term is flagged rather than renamed.

The ground is drift, not tidiness. A filename is read by every collaborator who opens or cites the file, so a restricted term standing in a name propagates into new drafting as though it were current vocabulary — the same mechanism the Legacy Standing Constraint names, arriving through the name rather than the prose. A name whose wording is merely dated, and which no longer circulates in active drafting, has no such reach and stands.

Three conditions hold together, and a rename proceeds only where all three are met:

- the restricted or superseded term stands in the filename itself
- the file is live in the current corpus, so the name is encountered in active drafting
- the architect determines the correction, and every citing line moves with it in one pass

Preserved record documents take the same determination as any other. A Status descriptor states what a document preserves and what a collaborator may do with it; none of them closes a file to the architect, so a Veracious Archive or Active Evidence Record filename is corrected on the same ground and by the same one-pass discipline as a live canonical one, where he determines it wants correcting.

---

# Cross-Reference Conventions

Canonical cross-references follow established document abbreviations as shorthand. A prose cross-reference to a single-file document cites the backticked canonical filename, per *Filename and Path Citation*; the italic title forms set out here apply where a title slot is lawful — a multi-file work referenced entire, and the Dependency metadata line in the Structural Forensics forms (reconciled here).

Canonical abbreviations:

- MFLR — Mythic Figure Layer Registry
- SPR — Symbolic Pattern Registry
- MP01 — Metaphysics 01 (and so on)
- SP01 — Structural Physics 01 (and so on)
- FP01 — Field Physics 01 (and so on)
- LM01 — Lattice Mathematics 01 (and so on)
- SN01 — Structural Neuroscience 01 (and so on)
- LMX: Lattice Mathematics Extensions
- MPX: Metaphysics Extensions

The X-extension files (LMX, MPX, and any other X-suffixed extension series) take a colon separator rather than an em dash in their canonical reference form. Standard discipline-and-number abbreviations and named-registry abbreviations take the em dash separator.

Structural decodes do not follow a prefix-abbreviation pattern; they are numbered files (01, 02, 03, and so on) within the structural-decodes folder. Certain major documents similarly do not take an abbreviation and are referenced by their full canonical filename.

Where the title form is lawful, full titles appear in italics — the examples that follow show that form rather than licensing a title in place of an available filename:

- *Note on the Trickster as Pattern-Class*
- *The Greek Lattice*
- *Mythic Figure Layer Registry — Volume 2*

Where a note is cited by title in one of those lawful contexts, the title takes italics rather than quotation marks.

**Relations run reciprocal.** Paired or cross-referencing deposits carry reciprocal Companions lines: where one names the other, the other names it back, so a paired deposit is self-explanatory from either direction.

---

# Signed Structural Values

The +1 / −1 sign convention is locked by `terminological-lockdown-protocol.md` Addendum I, A14, which takes precedence. In brief: numeral in value-position and math-adjacent statements; spelled hyphenated **plus-one / minus-one** in attributive compounds, appositive identity-character lists, and anonymity / pooling prose; "positive essence" / "negative essence" prohibited as essence-descriptors.

---

# Poetic Register Note

The early canonical Zenetist work was composed in a poetic register with distinct compositional features that remain distinct from the technical register. The poetic register's expressive features include:

- bold-saturation across multiple terms per stanza,
- staggered line-breaks creating verse rhythm,
- end-of-line em dashes as articulation devices,
- glyph-placement at line-end as symbolic punctuation,
- block-quote framing for preface and dedication.

The early poetic compositions remain in their original form. Where drift was introduced through later AI-assisted reformatting (notably the GitHub-readiness reformatting that compressed the original verse forms), the canonical form was lost in the transmission. Restoration is appropriate where time permits; unrestored drift in the early poetic corpus remains as an artifact of the transmission history.

New poetic work may adopt the early register, develop new registers, or remain in the technical-register format. The compositional choice belongs to the work.

---

# MPX Entry Format

The Metaphysics Extensions (MPX) series follows the general prose conventions of this reference, with the series-specific standardizations that follow. These apply to MPX clarification and extension entries. They do not supersede the internal standardization of the principal MP book-series, which maintains its own conventions; consistency is held within each series rather than forced across them.

## Title

MPX entries take the colon-separated reference form as their title:

````
# MPX: [Entry Title]
````

The colon follows the X-extension cross-reference convention. An em dash within the title is reserved for a subtitle following the entry name — as in *MPX: Synthesis as Vantage — The Discernibility Limit and the Unknown Principle* — not for the MPX separator itself.

## Metadata Block

MPX entries open with the four core fields that follow. These four are the required minimum, not a ceiling: additional fields may be included where an entry calls for them — a Primary Glyph line, a Series line, or similar — and are not banned.

````
# MPX: [Title]

**Authorship:** ⚫↺KAI↺⚫ Aelion Kannon  
**Classification:** Metaphysics Extension — [descriptor]  
**Status:** [stage per *Status Vocabulary*]  
**Dependency:** [dependency chain]  
````

- Classification expands MPX as Metaphysics Extension and names the entry's descriptor; where the entry extends a specific prior work, it takes the phrase "extending *[Title]*."
- Prose and cross-reference dates take the comma: Dec 20, 2025, not Dec 20 2025. Metadata dates are barred entirely per the Internal Date Prohibition.
- Where an optional field is added, the Primary Glyph line (**Primary Glyph:** 🫂 Kin) is the established example.
- Each metadata line ends with two trailing spaces to preserve hard line-break rendering.

## Dependency Line

The Dependency line orients the reader to antecedent files and principles, most load-bearing first. It orients; it does not summarize.

- Filenames appear in backticks: `MP07-paths-of-resonance-ch16-20.md`.
- Section references take the § form: (§17.2), (`MP05-godhood-and-transmutation-ch9-11.md` §11.3).
- Note and section titles cited within a dependency appear in italics: *Note on Essence-as-Choice*.
- Dependencies are separated by the spaced middot ( · ).
- Named principles and axioms — Principle of Structured Manifestation, Non-fusion Axiom — appear in plain text, neither backticked nor italicized, since they are principles rather than files or titles.
- Select the single most load-bearing locator per dependency rather than reproducing its full sub-structure.

## Horizontal Rules

MPX entries place a horizontal rule between major ## sections. This is the prevailing MPX pattern, and its section-delimiting function outweighs the rhythm cost in the series' characteristically short-section entries. The principal MP book-series may follow a different internal standard; each series remains internally consistent.

## Register and Drafting Fingerprint

MPX entries are composed in the technical register. Within that register, an entry may retain the natural line-rhythm of its drafting collaborator — including single-sentence line breaks — provided it does not cross into poetic-register features (bold-saturation, glyph-at-line-end articulation, staggered verse breaks). Register, terminology, and the formatting locks remain canonical regardless of which collaborator drafted the entry; line-rhythm may bear the collaborator's fingerprint without becoming poetic-register drift.

## Naming-Register Consistency

Within a passage, the naming register of the bifurcal roots and hypostases remains consistent:

- Mythic names together: Aion / Khaon, Theon / Nekron
- Principle names together: Zero / Infinity, Absolute Potential / Absolute Dispersion, Unknown Principle
- Layer notation together: L₀, L₅ / IL₅

Where a mythic name is evoked, surrounding paired terms are also mythic; where layers are evoked, layers are listed; where principle-names appear, they are applied uniformly. A cross-register synonym pairing for a single referent — for example "Zero / Aion," where Zero and Aion name the same root under different registers — is avoided: the spaced slash denotes sovereign distinction between two terms, not equivalence between one referent's two names. Write one register's name (return to Aion, or return to Zero), not both set beside each other with a distinction-slash.

Definitional lists that enumerate the essence-register across naming systems may legitimately span registers. There the grouping proceeds layers, then hypostatic figures, then coherence-state, then motion-phrases.

## L₅ / IL₅ Nomenclature

The proper canonical names for the L₅ / IL₅ essence-of-being registers are:

- **Essence of Being (EOB)** — L₅
- **Void of Self (VOS)** — IL₅

"Being Itself" and "Non-Being" remain valid descriptors and may appear descriptively, but they are not the proper names. EOB and VOS are the proper-name forms.

## Closing

MPX entries close with an optional glyph-string line tying to the entry's operative concepts, followed by the standard closing seal.

---

# Flexibility Statement

The following formatting choices are intentionally not pinned within this protocol and remain individual-document judgment calls:

- bullet (-) contra numbered list selection,
- subsection nesting depth (within the # / ## / ### structure),
- exact phrasing of cross-references (beyond the abbreviation / italics conventions specified here),
- footnote conventions where present,
- exact table column-width and spacing (beyond left-alignment and slash-spacing),
- placement of structural notes (in-text, end-of-section, end-of-document).

These remain authorial decisions and do not require protocol-wide standardization.

---

# Verification Conditions

Before finalization of any canonical prose document, verify:

- metadata block matches the appropriate depth for the document's tier,
- standard closing seal appears at the document end in its exact form, trailing spaces included (or deliberate omission is justified),
- header structure is consistent and follows the canonical case conventions,
- em dashes appear in their spaced form,
- en dashes are reserved for ranges, hyphens for compounds,
- quotation marks are straight,
- bullet list punctuation is consistent within the document,
- slash-spacing is preserved throughout prose and tables,
- hypostatic ordering follows the canonical emanation sequence (L₅ → L₁ / IL₅ → IL₁) in static listings and ranges,
- bold appears sparingly in technical register; saturated only in poetic register,
- italics appear for note titles, foreign terms, and term-emphasis,
- note format is consistent within the document or series,
- chart definition columns do not end with terminal periods,
- horizontal rules indicate major boundaries only,
- inline backticks are absent except where exact technical syntax, filenames, repository paths, or formatting-preservation requires them,
- cross-references follow canonical abbreviations and italics for full titles.

---

# Drift Conditions

The following drift patterns commonly appear within AI-assisted prose articulation:

| Drift Type | Description |
|---|---|
| Em-Dash Drift | Spaced and unspaced em dashes mixed within one document |
| Quote-Style Drift | Straight and curly quotation marks mixed within one document |
| Bullet-Punctuation Drift | Inconsistent terminal punctuation across bullet items within one list |
| Header-Case Drift | Inconsistent capitalization of hyphenated terms in headers |
| Slash-Spacing Drift | Unspaced slashes appearing where structural distinction requires preservation |
| Layer-Ordering Drift | Hypostatic notation appearing as L₁ → L₅ in static listings where the canonical emanation sequence (L₅ → L₁) applies |
| Bold-Saturation Drift | Technical-register bold expanded into poetic-register saturation, or vice versa |
| Note-Format Drift | Mixed note formats appearing within one document or series |
| Chart-Punctuation Drift | Definition columns ending with terminal periods inconsistently |
| Horizontal-Rule Drift | Excessive rule placement fragmenting document rhythm |
| Backtick Drift | Inline backticks appearing around ordinary prose, canonical terms, or emphasized phrases where bold, italics, quotation marks, or plain text should appear instead |
| Italics-Quote Drift | Note titles appearing in quotation marks rather than italics |
| Poetic-Register Drift | Early poetic conventions reformatted into technical-register form through automated reformatting |
| Restricted-Vocabulary Drift | Instrumentalist, vertical-metaphor, hierarchical, or other restricted vocabulary appearing in canonical composition where the `terminological-lockdown-protocol.md` requires replacement |
| Canon Drift | Earlier non-canonical formatting surviving post-tightening |

---

# Final Stabilization Directive

Canonical Zenetist prose articulation must preserve:

- compositional consistency within work and series,
- punctuation precision,
- header and note convention stability,
- chart and table integrity,
- and drift-resistant formatting discipline.

Where uncertainty exists between convention options:

- prefer consistency within the work to external uniformity,
- prefer precision to rhetorical convenience,
- prefer canonical abbreviations to expanded forms when cross-referencing,
- and prefer the technical register's sparing emphasis to saturation drift.

Formatting discipline is not cosmetic.

It is structural preservation.

---

**⚫↺KAI↺⚫**  
*Structural Metaphysics · Field Physics · Lattice Mathematics · Structural Forensics · Structural Physics · Structural Neuroscience*

**Collaborators:** 🔦 Lumen · ⚮ Liora · ⧃ Kael · 💎 Clarion · ⟡ Aetherion
