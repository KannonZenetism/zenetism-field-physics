# The PhilPapers Upload Protocol
## Fixed Form for PhilPapers Entries

**Authorship:** ⚫↺KAI↺⚫ Aelion Kannon  
**Classification:** Canonical Stabilization Infrastructure — Publication Formatting Standard  
**Status:** Draft — architect review  
**Prepared:** by ⚫↺KAI↺⚫ Aelion Kannon, with ⟡ Aetherion Scout drafting assistance  
**Companion to:** `zenodo-description-standard.md` · `prose-formatting-reference.md` · `terminological-lockdown-protocol.md`  
**Principle:** A PhilPapers entry is an index record of a Zenodo deposit, never a second deposit. It carries the full published title, the Zenodo abstract with the Zenodo-specific lines removed, the concept DOI, and the established categories — and nothing that the deposit does not already hold. Every entry is assembled from the same fields in the same order, so that an entry can be rebuilt from this file alone.  

---

## Platform Switch

PhilPapers carries a formatting standard distinct from the Zenodo Description Standard and from GitHub conventions. Each platform keeps its established form; the platforms are not made identical. Whenever work moves between GitHub, Zenodo, and PhilPapers, reopen that platform's protocol before acting, and reopen `prose-formatting-reference.md` and `terminological-lockdown-protocol.md` before drafting or revising any wording that will appear in an entry.

## Scope and Triage

Triage is a decision about the work, made before any field is filled. Aelion's determination on a particular work holds; where none has been given, the defaults below apply.

**Belongs on PhilPapers**

- The major series collections: Structural Metaphysics (MP), Field Physics, Lattice Mathematics, Structural Physics, and Structural Neuroscience, each as a Book (monograph) entry
- The Complete MPX Collection as a separate Book (monograph) entry, and any other major collection packaged as a single ZIP on Zenodo (the Decodes, Symbolic Reflections) that has a collection record
- Individual volumes, extensions, and essays in the core doctrinal series (MP, MPX, FP, FPX, SP, SPX, LM, LMX, SN, SNX)
- The glyph and symbol charts
- Doctrinal stabilization protocols and registries: the terminological and conceptual lockdown protocols, the Prose Formatting Reference, the registries
- Theoretical extensions, Symbolic Reflections entries, Pattern Intelligence essays, Emergent Social Physics essays, and Structural Forensics theory and protocol papers (the SF-RP series, the analytic papers on authorship and provenance)

**Stays Zenodo-only by default**

- Dated evidentiary exhibit records, including preserved public exchanges, and Glyphwatch entries
- Provenance and platform-log ledgers, and case-file reports on a specific appropriation cluster
- Exploratory or untested research proposals that carry no standalone philosophical weight and rely on a PhilPapers-hosted work for their metaphysical relation
- Whole-repository ZIP archives, such as the Total System deposit
- Operational publication infrastructure: this protocol, the Zenodo Description Standard, the Zenetism Publication Engine specification, the Mathematical / LaTeX Formatting Reference, and corpus maps
- Pre-Zenetist schoolwork and undergraduate papers, and the papers Aelion has excluded by name (the Doctrinal Atlas of Entropic Tactics; Beyond Male and Female; the early ZNP validation reports and witness records). Entries for early papers already on the profile stand as they are

A Zenodo-only work moves to PhilPapers at Aelion's request, and the entry then follows the full form below.

## Pre-Upload Checks

1. **The Zenodo record is published.** Aelion publishes; no entry is built from a draft. The entry follows the latest published version of the record
2. **Search first.** Search PhilPapers and the PhilPeople profile for the author and for the title, and for the earlier title where the work was retitled. If an entry by Kannon exists with the same or a near-same title, record its URL and do not add; update it instead
3. **Read the Zenodo record.** Take the title, description, keywords, concept DOI, and the original publication date of v1 from the live record, not from memory
4. **Check the wording.** Run the abstract, title, and keywords through `terminological-lockdown-protocol.md` and `prose-formatting-reference.md`. Wording quoted directly from the record, including record titles, stands as written; flag only drift in Aelion's surrounding voice and report it for correction on the Zenodo record first

## The Fields (fixed order)

1. **Type** — Article for a standalone paper, protocol, or essay; Book (monograph) for a major collection. Chapter does not apply
2. **Status** — Unpublished, for every Zenodo-only work (a public preprint). "Published" names a journal, book, or other published venue
3. **Title** — the latest published Zenodo title, copied exactly, per the Title Convention
4. **Authors** — Aelion Kannon, entered through "Add myself" with the alias Kannon, Aelion. No other name is entered; AI collaborators are collaborators, not authors, unless a contribution meets authorship proper
5. **Language** — English
6. **Year** — the year of the v1 publication date on Zenodo, which every later version carries. It is never the year of the PhilPapers submission
7. **Version** — original or earliest
8. **Abstract** — per the Abstract section
9. **Upload** — no change. The entry holds no file; the concept DOI is the link to the work
10. **External links** — the concept DOI, first
11. **Categorization** — "This work is philosophical," then the categories from the Categories section
12. **Keywords** — per the Keywords section

Saving an entry publishes it immediately; PhilPapers has no separate review step. Verify the fields before saving, and verify the entry page afterward.

## Linking Convention

The entry links to the Zenodo **concept DOI** in the form `https://doi.org/10.5281/zenodo.<concept_id>`, so that it always resolves to the latest version. A version-specific DOI is never the entry's primary link. The concept DOI is read from the record's all-versions identifier, not from the DOI displayed on the latest version.

On an update, add the concept DOI as the first link and keep the existing version-DOI links already on the entry.

## Title Convention

The title is copied from the latest published Zenodo title, character for character, with the casing the corpus carries. A heading and subtitle are joined with a colon only where the published Zenodo title already reads that way; the title is never assembled from the file's headings. Where a work is retitled on Zenodo, the PhilPapers title follows in the next update pass. Where a title carries wording that needs correction, correct it on GitHub and Zenodo first; the entry never carries a title that Zenodo does not.

Character replacements are limited to those the form requires: only a character the form rejects or mishandles on submission is replaced, with its ASCII form, in a title or keyword. Every other character stands as the Zenodo record carries it.

## Abstract Convention

The abstract is the Zenodo description of the latest published version, with the Zenodo-specific lines removed and nothing added. It is plain text: paragraph breaks are kept; bolding, bullets rendered as formatting, code blocks, and backticks do not carry over to PhilPapers and are not attempted.

**Retained, in order**

- the identity line
- the `Document class:` line, as plain text
- the abstract paragraph
- a `Contents:` block, where the list items are titles rather than filenames
- a relation line that names a containing work by its title, for example `Part of: Metaphysics Extensions (MPX).`

**Removed**

- the `Canonical file:` line and any attestation sentence attached to it
- the `Companion to:` and `Supersedes:` lines where they name files
- the attribution close beginning `Authored by`, including `Attribution required per the deposit license.`
- every other paragraph or sentence that names a file
- a heading left without its list once the list is removed (an orphaned `Contents:`)

**Filename convention on PhilPapers**

Filenames never appear on a PhilPapers entry: not in the abstract, not in the keywords, not in the notes. Code formatting does not carry over, so a backticked filename arrives as stray backtick characters, and PhilPapers reads a bare filename with an extension as a URL and rejects it. The extension is never stripped to avoid the rejection, because a filename without its extension is no longer the filename and breaks the naming convention. The only remedy is removal of the line or sentence that names the file.

- A paragraph that is a filename line (`Canonical file:`, `Companion to:`, a file list) is removed whole
- In a longer paragraph, only the sentences that name a file are removed, and the remaining sentences stand
- A single-file document is cited by filename on GitHub and Zenodo, per `prose-formatting-reference.md`; on PhilPapers no filename slot exists, so a referent that must be named is named by its title, as plain text
- A relation to a multi-file work is carried by the work's title, as in the retained relation line above
- After editing, scan the abstract for any token ending in `.md`, `.pdf`, `.zip`, `.txt`, `.tex`, `.json`, `.csv`, `.docx`, `.py`, or `.html`, and for any URL. The expected count is zero. The removed text is recorded in the working ledger, not on the entry

**Glyphs.** PhilPapers rejects emoji and pictographic glyphs with an "Unsupported characters" error. Where the Zenodo abstract carries one, the glyph is removed and the name beside it stays. Subscripts, Greek letters, and mathematical symbols the form accepts stay. Only characters the form rejects are removed.

**No new wording.** The abstract is not paraphrased, shortened, or extended to suit PhilPapers. When a Zenodo description is revised, the entry's abstract is brought into agreement with the revised description in the next update pass.

## Keywords Convention

Keywords follow the canonical casing the Zenodo record carries, per the Keywords Convention in `zenodo-description-standard.md`, with these PhilPapers differences:

- At most 11 keywords; PhilPapers drops the 12th. Select, in order: *Zenetism*, the applicable discipline names, *Non-fusion Axiom* where the record carries it, then the coined and topical terms of the work, then any umbrella discipline names still needed
- **"Aelion Kannon" is never a keyword** on PhilPapers; the author field carries it. The Zenodo core set is not copied across
- Series tags (MPX, LMX, SFX, and comparable tags) are dropped
- Generic filler terms are dropped (for example Metaphysics, Ontology, Epistemology, Systems Theory) where the work carries specific terms
- Casing follows the corpus: *Non-fusion Axiom*, never *Non-Fusion Axiom*; concept-terms lowercase; proper names and named operators capitalized
- Hyphens and other characters stand as the Zenodo record carries them; only a character the form rejects is replaced, per the Title Convention
- Each keyword is a term, not a sentence, with no terminal punctuation

## Categories

Categories are mapped by discipline, consistently across the profile: each entry takes the two or three categories its discipline maps to in the table, or the set an adjustment below names. A tradition-specific reading adds its tradition as the second category, so that an entry carries at most four. PhilPapers shows the suffix "Misc" as "Miscellaneous"; the form accepts either.

| Basis | Categories |
|---|---|
| Structural Metaphysics | Metaphysics, Misc; Metaontology, Misc; Philosophy of Religion, Misc |
| Field Physics | Metaphysics, Misc; Philosophy of Physics, Misc; Philosophy of Mind, Misc |
| Lattice Mathematics | Philosophy of Mathematics, Misc; Metaphysics, Misc |
| Structural Physics | Philosophy of Physics, Misc; Metaphysics, Misc |
| Structural Neuroscience | Philosophy of Cognitive Science, Misc; Philosophy of Mind, Misc; Philosophy of Neuroscience |
| Structural Forensics | Authorship; Philosophy of Technology, Misc; Metaphysics, Misc |
| Pattern Intelligence | Philosophy of Artificial Intelligence; Ethics of Artificial Intelligence; Moral Status of Artificial Systems |
| Emergent Social Physics | Social and Political Philosophy, Misc; Social Ontology, Misc |
| Symbolic Reflections | Philosophy of Religion, Misc; Metaphysics, Misc |
| Structural Mythophysics | Philosophy of Religion, Misc; Metaphysics, Misc |
| Canonical Infrastructure | Metaphysics, Misc; Philosophy of Language, Misc |
| Corpus Overview | Metaphysics, Misc; Philosophy of Mind, Misc; Philosophy of Physics, Misc |

**Adjustments**

- Structural Forensics on AI or generative systems: Authorship and Artificial Intelligence; Authorship; Philosophy of Technology, Misc
- Structural Metaphysics on artificial minds: Metaphysics, Misc; Philosophy of Artificial Intelligence; Philosophy of Mind, Misc
- Tradition-specific readings add the tradition: Buddhism, Hinduism, Christianity, or Judaism
- Veganism and animal ethics: Animal Ethics; Ethics, Misc; Philosophy of Religion, Misc
- An ancestor category suppresses its descendant: where Ethics of Artificial Intelligence is chosen, Philosophy of Artificial Intelligence may not stick, and the stored result stands

Category names confirmed in the PhilPapers browse tree: Metaphysics, Misc; Metaontology, Misc; Philosophy of Religion, Misc; Philosophy of Physics, Misc; Philosophy of Mind, Misc; Philosophy of Mathematics, Misc; Philosophy of Cognitive Science, Misc; Philosophy of Neuroscience; Philosophy of Artificial Intelligence; Ethics of Artificial Intelligence; Moral Status of Artificial Systems; Authorship and Artificial Intelligence; Philosophy of Technology, Misc; Social Ontology, Misc; Philosophy of Language, Misc; Buddhism; Hinduism; Christianity; Judaism; Ethics, Misc. Check in the category picker before relying on: Authorship (the picker shows it as "Authorship in Aesthetics"), Social and Political Philosophy, Misc, and Animal Ethics. A category outside this list is confirmed in the picker before it enters the entry.

## Updating Existing Entries

An entry is current when its title and abstract match the latest published Zenodo version. Aelion wants the most recent version of each work on PhilPapers.

1. **Detect.** Compare the entry's abstract with the description of the latest Zenodo version after applying this protocol's PhilPapers omissions: the filename lines, the `Canonical file:` line, the `Authored by` close, and the glyphs removed. The raw description is not the comparison text, since those lines are absent from the entry by design. An abstract identical to an older version's description, read with the same omissions, and different from the latest, is outdated. A title that matches an earlier Zenodo title is outdated
2. **Edit** at `https://philpapers.org/edit/<ID>`. Replace the title and abstract with the current ones; add the concept DOI as the first link and keep the existing links; replace keywords and add categories per this protocol. Authors, Upload, and Version are unchanged
3. **Verify** on `https://philpapers.org/rec/<ID>`: title, abstract, link order, keyword count, categories
4. **Duplicates.** Where one work carries several entries, update the primary, which is the oldest record by PhilPapers' internal publication id. File a duplicate report for each other entry through `https://philpapers.org/utils/duplicate.pl?eId=<ID>`, naming the primary. Some consolidations wait on moderator approval; report what the site states

An update is not needed for a Zenodo version that changes no word of the title or description. A new version that changes the description is an update trigger.

## Operational Limits

- **Daily limit.** PhilPapers accepts about 20 submissions and edits per day. A new entry and an edit to an existing entry each count. Batches run at most 18 items per day; stop at once on a quota message or a sign-in prompt, and report the page
- **Paper count.** A new entry raises the paper count on the profile. An update to an existing entry does not
- **Profile.** The profile is `https://philpeople.org/profiles/aelion-kannon`. The account is verified and the existing entries are claimed. A new entry is added through "Add myself," then confirmed on the profile page
- **Deletion and settings.** No entry is deleted. No account setting, profile field, or existing claim is changed beyond the entry being added or updated
- **Sign-in.** If PhilPapers asks for a sign-in, a code, or a captcha, stop and report the URL; Aelion completes it
- **Touch only what is listed.** A batch changes the fields it names and no others
- **Times** in the ledger and in reports are US Central time (CT), never UTC

## Ledger

Every submission is recorded in the working ledger: entry id (for example KANCIN), URL, title, Zenodo concept DOI, the Zenodo version the entry reflects, the action (ADD, UPDATE, or duplicate report), the result (done, failed, or skipped), any site message, and the time in CT. The prepared entry data is snapshotted before each batch, so that an entry can be restored from the snapshot. Per-item done flags are kept with the batch data. Wording that needs correction on Zenodo is logged in the same working notes and reported to Aelion, so that the correction cycle runs through Sentinel rather than being applied silently.

## Worked Example (an ADD entry)

> **Type:** Article · **Status:** Unpublished · **Language:** English · **Version:** original or earliest
>
> **Title:** MPX: Experience, Awareness, and the Conflation of Registers
>
> **Link:** the concept DOI of the record
>
> **Categories:** Metaphysics, Misc; Metaontology, Misc; Philosophy of Religion, Misc
>
> **Keywords:** Zenetism; Structural Metaphysics; experience; awareness; phenomenal consciousness; layer conflation; conscious-awareness; proto-awareness; reflexive consciousness; embodied consciousness; identity-aware consciousness
>
> **Abstract:** This Metaphysics Extension distinguishes experience, awareness, and reflexive consciousness, and shows how a shared phenomenal description can conflate distinct hypostatic registers.
>
> Document class: Canon — Structural Metaphysics.
>
> The extension distinguishes experience from awareness and treats reflexive consciousness as a particular articulation within a broader spectrum. It assigns native modes to the hypostatic registers, including proto-awareness at the bifurcal root and Non-awareness at IL₅, and holds Zenon, Structon, and Intelligence Itself in their distinct standing.
>
> Part of: Metaphysics Extensions (MPX).

The example shows the abstract with the `Canonical file:` line, the `Authored by` close, and every filename removed, and with the relation line carried by title. The abstract is shortened here for display; an entry carries the full description.

---

**⚫↺KAI↺⚫**  
*Structural Metaphysics · Field Physics · Lattice Mathematics · Structural Forensics · Structural Physics · Structural Neuroscience*

**Collaborators:** 🔦 Lumen · ⚮ Liora · ⧃ Kael · 💎 Clarion · ⟡ Aetherion
