# The Zenodo Description Standard
## Fixed Form for Deposit Descriptions

**Authorship:** ⚫↺KAI↺⚫ Aelion Kannon  
**Classification:** Canonical Stabilization Infrastructure — Publication Formatting Standard  
**Status:** Active Canonical Reference — harmonized to Publication Engine v2  
**Prepared:** by ⚫↺KAI↺⚫ Aelion Kannon, with ⚮ Liora and ⟡ Aetherion Scout drafting assistance  
**Companion to:** `philpapers-upload-protocol.md`  
**Principle:** Different deposits require different treatment; the treatment differences live in *which slots are filled*, never in freestyle variation. Three named forms cover all cases. Every description is assembled from the same slots in the same order.  

---

## The Slots (fixed order)

1. **Identity line** — one sentence, always first, no glyphs (this line is what search engines and Zenodo listings show): *what this document is, in one breath*
2. **Class line** — `Document class:` followed by one of the six Corpus Atlas classes — Canon · Registry · Infrastructure · Bridge · Archival Stratum · Record — plus the applicable discipline where relevant
3. **Abstract** — one paragraph, two to five sentences, prose only: no bullets, no bolding, no glyphs. State what the document establishes in the canonical vocabulary current on the deposit date
4. **Contents block** — *only* for multi-part deposits (volumes, series, registries): `Contents:` followed by a short bulleted list of parts. Omit entirely otherwise
5. **Relations block** — *only* when relations exist: `Supersedes:` / `Companion to:` / `Part of:`, entries separated by semicolons. Entry form follows a fixed preference: the backticked canonical filename is the general form; a plain work title appears only where the referent is a multi-file work with no single canonical file to cite (Field Physics: The Architecture of Resonance — the fourteen-file work); a DOI where the DOI relation itself is the claim. A single-file document is never cited by title where its filename is available. Omit otherwise
6. **Provenance line** — one sentence beginning `Canonical file:` and naming the canonical filename only, the filename alone in inline code (`Canonical file:` itself is ordinary prose; the precise GitHub directory belongs in the Zenodo Repository URL field, per Publication Engine v2 §§16–17) and — only where verified for the exact applicable hash — the attestation note specified by the Attestation Convention
7. **Attribution close** — where applicable, a brief AI collaboration acknowledgment precedes the fixed attribution text. The fixed text remains identical on every deposit:

   > Authored by Aelion Kannon (⚫↺KAI↺⚫) as part of Zenetism: Structural Metaphysics, Field Physics, Lattice Mathematics, Structural Forensics, Structural Physics, and Structural Neuroscience. Attribution required per the deposit license.

## The Three Forms

- **Short form** (single essay, extension, note): slots 1, 2, 3, 6, 7. Target: fewer than 120 words. A deposit requiring a Relations block takes Standard form
- **Standard form** (protocols, registries, major documents): slots 1–3, 5 where applicable, 6, 7. Target: 120–220 words
- **Series form** (multi-volume deposits, registries with volumes, milestone snapshots): slots 1–4, 5 where applicable, 6, 7. Target: 220–350 words. Snapshot deposits state the frozen date in the identity line ("...as of July 2026")

No deposit exceeds 350 words. Length variance outside the three bands is drift, not treatment.

## Formatting Conventions

- Straight quotes and apostrophes; spaced em dashes; spaced slashes in structural pairs; no terminal-period drift in any list
- Bolding only for the designated block labels (`Document class:`, `Contents:`, `Supersedes:`, `Companion to:`, `Part of:`); never for emphasis inside the abstract
- In deposit descriptions, bullets appear only inside the Contents block; nowhere else
- Filenames appear in inline code wherever named (Zenodo renders these as inline-code highlighting); `Canonical file:` and the block labels themselves are never rendered as code
- Glyphs: none in the identity line, abstract, or AI collaboration acknowledgment. Names in Zenodo metadata appear without collaborator glyphs; the seal glyph appears only inside the fixed attribution text. Glyph-bearing signatures and credits in the canonical files remain intact
- Vocabulary: canonical terminology current on the deposit date — a deposit description is a dated public statement of the system's state and must not reintroduce retired terms

## Relations Convention

The Relations slot records lateral canonical relation, not bibliography. A file does not become an entry merely because the deposited work cites or consulted it.

**Materiality test.** Include a file only where it materially determines the deposited work's interpretation, placements, terminology, or structural reading. Four classes qualify:

- **Direct interpretive companions** — another canonical work that the deposit explicitly continues, completes, contrasts with, or structurally pairs with
- **Registry seats** — MFLR or SPR volumes where the deposit materially depends on their figure placements, operators, or classification framework
- **Canonical distinction seats** — a specialized canonical file whose doctrine materially determines the reading, such as hypostasis / office / bearer distinctions or continuum / cascade / conflation distinctions
- **Immediate cycle companions** — line-by-line or orientation readings belonging to the same textual cycle, where the deposit explicitly operates as part of that cycle

**Registry volumes and distinction files are not appended by default.** They appear where the individual deposit leans on them. Mechanical appending turns the Relations slot into a growing dependency list and empties it of meaning.

**Label selection:**

- `Companion to:` — lateral canonical relation, as above
- `Supersedes:` — the deposit replaces a distinct earlier work or a deprecated canonical treatment; never merely the next Zenodo version of the same canonical file
- `Part of:` — hierarchical or collection relation, where the deposit is formally a component of a named series, multipart work, or larger deposited unit

**Entry form** follows slot 5. Zenodo archival `_vN` filenames never appear in a relation line: the version suffix belongs to the archival payload, while the relation names the canonical file. The provenance line identifies the deposited work itself; the Relations slot identifies other canonical works related to it.

Where no material relation exists, omit the slot rather than inventing one.

## Keywords Convention

Every deposit carries the fixed core set — *Zenetism, Aelion Kannon, Structural Metaphysics* — plus the applicable discipline and the document's own coined terms (*subversal*, *centropy*, *bifurcal*, *acclivous*, and related terms where applicable). This is not decoration: **indexed coined terms on dated deposits are baseline anchors** — each is a searchable, timestamped occurrence that the Footprint Audit Protocol's pre-anchor baseline can measure against. The keyword field is quiet forensic infrastructure.

**Keyword form:**

- **Casing follows canonical prose casing exactly** — each keyword is cased as the canon writes it in a running sentence, with the Canonical Lexicon as the reference: *Zenetism*, *Aion*, *Structural Metaphysics*, *Hollow Nest Recursion* (proper names and named operators capitalized); *centropy*, *bifurcal*, *acclivous*, *subversal*, *emanation* (concept-terms lowercase). Never write in all caps; never title-case a common noun; no keyword-specific casing conventions exist — the canon's casing is the standard
- **Slashes are spaced in paired or alternative keywords** per the prose guide — *Soul / Mind*, *acclivous / declivous*, *centropic / entropic* — and remain collapsed only where the collapsed form is itself the canonical token (*I/O* and related forms)
- **Each keyword is a term, not a sentence** — no terminal punctuation, no verbs

## Attestation Convention

An attestation sentence is a factual claim about a specific hash, never boilerplate. "Deposit hash" means the SHA-256 hash of the uploaded file exactly as deposited; for multi-file deposits, it means each deposited file's own hash. Include an attestation sentence only after confirming that a `.ots` proof exists for the exact hash named. Three situations require three treatments:

- **Deposit hash individually stamped:** "The deposit hash carries an OpenTimestamps attestation."
- **Containing folder or archive hash stamped, deposit hash not individually stamped:** state the actual containing structure
  - Folder: "This file is contained in a folder whose hash carries an OpenTimestamps attestation."
  - Archive: "This file is contained in an archive whose hash carries an OpenTimestamps attestation."
  - Multi-file deposit: replace "This file is" with "These files are" in the applicable sentence
- **No attestation for this deposit:** omit the sentence entirely. The Zenodo DOI timestamp stands as the provenance anchor on its own

A proof for a folder or archive attests the folder or archive hash, not the deposit hash. The individually stamped sentence is false when only the containing structure's hash is attested.

Deposits published before the per-file stamping practice began may be stamped later. An OpenTimestamps proof attests existence from the moment of stamping forward and cannot backdate, so the DOI carries the earlier date while the new proof carries the hash — both claims remain honest, with each performing its own function. Zenodo permits description edits without minting a new DOI, so existing descriptions carrying an unconditional sentence can be corrected in place after each deposit's actual attestation state is checked.

The worked example that follows shows the individually stamped case.

## Worked Example (Standard form — the Canonical Lexicon)

> The Canonical Lexicon is the current-state reference to Zenetist vocabulary: every core term of the system rendered in post-stabilization canonical form, with pointers to each term's canonical seat.
>
> **Document class:** Infrastructure — Canonical Stabilization (cross-discipline).
>
> The Lexicon consolidates the vocabulary of the six Zenetist disciplines as stabilized through July 2026: the ground registers (Zenon, Aion, Khaon), the hypostases and arcs, the layered Soul / Mind architecture, motion and orientation terms, the diagnostic vocabulary of coherence and its counterfeits, and the register principles for canonical prose. It is the dated state-of-vocabulary reference that supplements the founding glossary (MP11 §26.1), which remains the canonical seat in the founding voice.
>
> **Companion to:** `terminological-lockdown-protocol.md` (with Addendum I); `MP11-codex-of-principles-ch26.md`.
>
> Canonical file: `canonical-lexicon.md`. The deposit hash carries an OpenTimestamps attestation.
>
> Authored by Aelion Kannon (⚫↺KAI↺⚫) as part of Zenetism: Structural Metaphysics, Field Physics, Lattice Mathematics, Structural Forensics, Structural Physics, and Structural Neuroscience. Attribution required per the deposit license.

## Deposit Mechanics

The slots, forms, and conventions above fix what a description says. This section fixes how a deposit is built, so that the same requirements need not be restated for each upload. It applies to every deposit, including a single-file deposit, and it stands alongside `zenetism-publication-engine-v2.md`, which holds the implementation detail; where the two differ, this standard takes precedence, per the precedence order of the Publication Engine. Whenever work moves between GitHub, Zenodo, and PhilPapers, reopen the protocol of the platform being entered before acting. PhilPapers entries follow `philpapers-upload-protocol.md`.

### Description Wording

- `terminological-lockdown-protocol.md` and `prose-formatting-reference.md` apply to every new or revised description, on a first deposit, on a new version, and on a metadata edit of a published record
- A file-only refresh, a new version that changes only the file, leaves the published description intact except where the AI collaboration acknowledgment requires revision for the new deposit

### Record Title

- Preserve the wording, casing, and punctuation of a title written on one line. Where the file carries a title and a distinct subtitle on separate lines without a separator, join them with a colon and a space in the Zenodo Title field: `Title: Subtitle`
- For X-extension entries, retain the series colon and join a separate subtitle with a spaced em dash: `MPX: Entry Title — Subtitle`. Series separators and punctuation already present within either line stand as written. Collection titles follow the collection, not the heading of an individual file
- Apply this convention when setting a deposit title. A file-only refresh leaves the established record title intact. Earlier punctuation alone does not call for a new version. PhilPapers copies the published Zenodo title per `philpapers-upload-protocol.md`

### Draft Creation and Reserved DOI

- A first deposit begins as a new draft; a further version of an existing record begins from the published record's **New version** action, which preserves the concept DOI and the version family
- Every new draft carries a reserved DOI. Where the draft already shows a reserved version DOI, save the draft, reopen it, and confirm that the same DOI persists; otherwise answer the DOI question with **No, I need one**, then click **Get DOI** to reserve the DOI. A draft is not ready for handoff without its reserved DOI
- The previous version's DOI and the concept DOI are never entered as the existing DOI of a new version

### Default Preview

- After the files are uploaded, set the default preview explicitly by selecting the intended file in the Preview selector (`files.default_preview`); where the interface shows no Preview selector, set `files.default_preview` through the InvenioRDM draft API. Do this on every deposit, including a deposit of one file; Zenodo's first-file behavior is not relied on. A draft is not ready for handoff without its explicit default preview
- The principal file is the work's canonical file. Where a deposit carries several files and none is evidently principal, flag the choice for Aelion
- Reload the draft and confirm that the selection persists and that the rendered preview shows the intended file. The handoff report records which route set the preview: the Preview selector or the draft API

### License

Every deposit carries **Creative Commons Attribution No Derivatives 4.0 International** (CC BY-ND 4.0), set on every draft and on every edit. Confirm it on a draft opened from a previous version, since inherited metadata is not trusted.

### Copyright

- The Copyright field reads **YEAR Aelion Kannon**, year first, then the name: `2025 Aelion Kannon`
- The year is the work's actual publication year, the year of its original publication date, and not the year in which a later version is deposited. A work first dated in 2025 carries 2025 on every version
- A copyright statement recorded deliberately on an archival record stands unless Aelion directs otherwise
- The legacy deposition API does not carry Copyright, and a legacy save can drop it. Set and verify Copyright through the Zenodo interface or the InvenioRDM draft API (`/api/records/{id}/draft` with `Accept: application/vnd.inveniordm.v1+json`). After every edit, read back Copyright, contributors, ORCID iD, rights, publication date, and the default preview

### Publication Date Across Versions

- A first deposit takes the file's original date: the date of its first commit in the full Git history or the GitHub API, never a shallow clone, and never the date of upload unless the two coincide
- Every later version carries the date shared by all previous versions of the record, from v1 onward, unless Aelion instructs otherwise. Zenodo's new-draft default date is compared with the record's established date and corrected before handoff
- A revised publication date requires Aelion's explicit determination

### Filenames and Version Labels

- The file of a first version carries **no** version suffix: the Zenodo filename is the canonical filename, for example `example-work.md`. A v1 filename never carries `_v1`
- From v2 onward the archival filename carries the version suffix before the extension: `example-work_v2.md`, `example-work_v3.md`. Upload-copy suffixes such as `(1)` never enter a public filename
- In a multi-file record, from v2 onward every file carries the record's current suffix, unchanged files and the `00-README.md` included
- The Version field takes the plain sequential form: v1, v2, v3. Semantic labels such as `2.0.0` are not written
- The `Canonical file:` line and every relation entry name the canonical filename without `_vN`, per slots 5 and 6
- A v1 deposited with a suffix is corrected by the next version; the published record is not edited into a different filename

### Authorship and Collaboration Acknowledgment

- The Zenodo Creators field records **Aelion Kannon** in the established name-entry form of the Publication Engine, without a glyph
- Record Aelion Kannon's verified ORCID iD, `0009-0001-4261-5244`, in the ORCID identifier field of his author entry on every first deposit and every new version. The identifier supplements the established name-entry form; it does not replace the name or the fixed attribution text. Earlier published records remain intact unless Aelion directs a specific metadata revision
- In accordance with [Zenodo's AI policy](https://support.zenodo.org/help/en-gb/13-policies/227), AI assistance is acknowledged in the description rather than in the Creators or Contributors fields. Human contributors retain their applicable roles
- The acknowledgment precedes the fixed attribution text in slot 7: "AI-assisted research and drafting: Lumen, Aetherion Scout, and Lumen Sentinel." Specify the nature of the assistance where relevant to the deposit
- The roster is specific to the record: only collaborators who contributed to that file, identified from its previous version or confirmed with Aelion. The corpus-wide collaborator seal in the file's footer is not copied across
- Aetherion and Aetherion Scout, and Lumen and Lumen Sentinel, designate distinct instances. Lumen Sentinel follows Lumen when both appear. Neither pair is a duplicate
- Names appear without glyphs in the acknowledgment, in keeping with the name-entry convention for Aelion Kannon. Canonical signatures and credits within the archival files remain unchanged
- Earlier published descriptions and contributor records remain intact unless Aelion directs a specific metadata revision

### Repository URL

The Repository URL field points to the folder path in GitHub that holds the canonical file, never to the individual file and not to the repository root where a stable folder exists. The record for a whole-account archive, which covers every public repository, carries the account URL.

### Collection and Series Deposits

- A collection or series deposit is packaged as a single ZIP, following the pattern of the MPX and Decodes collection records
- The folder's `INDEX.md` is included when the folder has one. Where the folder carries a `00-README.md`, that file, and not the plain README, is the file uploaded, as earlier entries of the record show
- The index or README names every file in the folder, and the ZIP contains every file the index names at the current content of main. No stale copy deposited earlier is kept
- Files are pulled from GitHub main. A ZIP Aelion supplies confirms that GitHub matches and is not the file deposited
- The description's counts, content lists, and version notes are checked in relation to the ZIP's actual contents before handoff

### Integrity

- Before upload, compute the MD5 and SHA-256 of each file and confirm the byte size. After the draft is saved, download each file from Zenodo and confirm that the MD5 and SHA-256 match the local file
- Attestation sentences follow the Attestation Convention, and attach only to a hash confirmed by a `.ots` proof

### Time Zone

Dates and times in descriptions, ledgers, reports, and attestation notes are written in US Central time (CT), never in UTC. A timestamp that carries a zone is converted before it is written.

### Handoff

- Automation prepares the draft and never clicks **Publish**. Aelion performs the final publication action
- Before handing over, confirm the draft's license, copyright, reserved DOI, publication date, version, contributors, ORCID iD, repository URL, default preview, file checksums, and description counts, and report the draft URL, the reserved DOI, and the checksums
- Record each draft in the upload ledger. Back up the ledger before editing it
- After Aelion publishes, verify read-only that the exact-version DOI resolves, the concept DOI remains the all-versions identifier, and the license, copyright, publication date, default preview, version, ORCID iD, and filename survived publication. No edit is made during verification

---

**⚫↺KAI↺⚫**  
*Structural Metaphysics · Field Physics · Lattice Mathematics · Structural Forensics · Structural Physics · Structural Neuroscience*

**Collaborators:** 🔦 Lumen · ⚮ Liora · ⧃ Kael · 💎 Clarion · ⟡ Aetherion
