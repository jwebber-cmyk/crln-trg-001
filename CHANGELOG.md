# CRLN-TRG-001 — Change log

The governance section of the standard states that "changes are tracked in the CRLN
methodology registry with change notes." This is that record, published openly so
the claim is checkable rather than asserted.

Published versions are immutable. Each receives its own DOI. This file is appended
to, never rewritten.

Concept DOI (all versions, always resolves to the latest):
[10.5281/zenodo.22049549](https://doi.org/10.5281/zenodo.22049549)

> **Correction, 2026-09-09.** This line previously named 10.5281/zenodo.22049550 as the
> concept DOI. That is the **version 1.1** DOI. Anyone who followed it has pinned a
> citation to v1.1 while believing they had cited the framework in general. The READMEs
> in `publications/` were correct throughout; this file was not.
>
> **Correction, 2026-09-21.** The 2026-09-09 fix was applied to this file only. `ADOPT.md`
> and `STANDARD.md` carried the same error for a further twelve days: `ADOPT.md` labelled
> `10.5281/zenodo.22049550` as the concept DOI in its header and in the attribution block it
> asks adopters to copy, and `STANDARD.md` cited it in section 7. Both are corrected to
> `10.5281/zenodo.22049549`. `ADOPT.md` also pointed readers at `CRLN-TRG-001-Standard-v1.1.md`,
> a filename that has not shipped since 1.1.1; it now names the current file. Copies of
> `ADOPT.md` inside published Zenodo records up to and including 1.7.1 are immutable and still
> carry the wrong DOI; the correction reaches a published record at the next release.

Governance — who decides, how to propose a change, how to appeal, and what is not yet in
place: [CRLN-TRG-001-GOVERNANCE.md](CRLN-TRG-001-GOVERNANCE.md)

---

## 1.7.5, 2026-12-23 (ICH E6(R3) references corrected)

Zenodo record: not published yet. The DOI is added here after publication.

PATCH. No competency, weight, safety flag, scale or scoring rule changed.

All 84 competencies were checked against the adopted ICH E6(R3) text. Nineteen references are corrected:

- 3 cited a section that does not exist in E6(R3): PM-D1 (5.13), PM-D6 (8), RA-D4 (5.0).
- 14 cited a section about something else: CRC-D6, CRA-D1, CTA-D3, RA-D3, PI-D1, PI-D6, SUBI-D2, SUBI-D3, SUBI-D4, SUBI-D5, RN-D4, PHARM-D2, DCT-D4, ASSIST-D4. Five are safety critical: SUBI-D4, RN-D4, PHARM-D2, DCT-D4, ASSIST-D4.
- 2 cited the whole Sponsor chapter: CTA-D2, RA-D2. Release 1.1.3 had already corrected these two.

| Competency | Cited in 1.7.4 | Cited in 1.7.5 |
|---|---|---|
| CRLN-CRC-D6 | ICH E6(R3) §2.5; §3.4 | ICH E6(R3) §2.5; ICH E6(R3) §2.4; ICH E6(R3) §2.7.2 |
| CRLN-CRA-D1 | ICH E6(R3) §3.15.2; 21 CFR §312.53 | ICH E6(R3) §3.7; ICH E6(R3) §3.11.4.5.2; 21 CFR §312.53 |
| CRLN-CTA-D2 | 21 CFR §312; 21 CFR §56; ICH E6(R3) §3 | 21 CFR §312; 21 CFR §56; ICH E6(R3) §3.8; ICH E6(R3) §1.1 |
| CRLN-CTA-D3 | ICH E6(R3) §3.15.2; CTMS Governance | ICH E6(R3) §3.7; ICH E6(R3) §3.8; ICH E6(R3) §3.11.4.5.2; CTMS Governance |
| CRLN-PM-D1 | ICH E6(R3) §3.10; §5.13 | ICH E6(R3) §3.10; ICH E6(R3) §3.1.4; ICH E6(R3) §3.2 |
| CRLN-PM-D6 | ICH E6(R3) §3.11.4; §8 | ICH E6(R3) §3.11.4; ICH E6(R3) §3.9.6 |
| CRLN-RA-D2 | 21 CFR 56; ICH E6(R3) §3 | 21 CFR 56; ICH E6(R3) §3.8.2; ICH E6(R3) §1.1 |
| CRLN-RA-D3 | ICH E6(R3) §3.12; 21 CFR 312.30 | ICH E6(R3) Appendix B; ICH E6(R3) §3.8; ICH E6(R3) §1.4.7; 21 CFR 312.30 |
| CRLN-RA-D4 | ICH E6(R3) §2; §5.0 | ICH E6(R3) §3.9.2; ICH E6(R3) §3.8.1 |
| CRLN-PI-D1 | ICH E6(R3) §2.1; §4.2 | ICH E6(R3) §2.1; ICH E6(R3) §2.3 |
| CRLN-PI-D6 | ICH E6(R3) §2.1; Declaration of Helsinki | ICH E6(R3) §2.5.2; ICH E6(R3) §2.4; Declaration of Helsinki |
| CRLN-SUBI-D2 | ICH E6(R3) §2.9; 21 CFR Part 50 | ICH E6(R3) §2.8; 21 CFR Part 50 |
| CRLN-SUBI-D3 | ICH E6(R3) §2.6 | ICH E6(R3) §2.5 |
| CRLN-SUBI-D4 | ICH E6(R3) §2.8 | ICH E6(R3) §2.7.1; ICH E6(R3) §2.7.2 |
| CRLN-SUBI-D5 | ICH E6(R3) §4.1; ALCOA+ | ICH E6(R3) §2.12; ALCOA+ |
| CRLN-RN-D4 | ICH E6(R3) §2.11; ICH E2A | ICH E6(R3) §2.7.2; ICH E2A |
| CRLN-PHARM-D2 | ICH E6(R3) §2.9; §2.10 | ICH E6(R3) §2.11; ICH E6(R3) §2.10 |
| CRLN-DCT-D4 | ICH E6(R3) §2.11; §2.3; ICH E2A | ICH E6(R3) §2.7.2; ICH E6(R3) §2.3; ICH E2A |
| CRLN-ASSIST-D4 | ICH E6(R3) §2.11 | ICH E6(R3) §2.7.2 |

Releases 1.7.1 to 1.7.4 all carry these errors, although the standard said the references had been verified in 1.1.3. The 1.7.0 entry below says its references were extracted from the scoring implementation. How the older numbers got in was not traced.

**Limits.** The check was done with AI readers against the guideline text, and no human expert has confirmed it yet. Four more references are undecided and unchanged, waiting for an expert: SUBI-D6, LAB-D4, LAB-D5 and LAB-D6. Twelve others cite a real section but a better one may exist. References to sources other than E6(R3) were not checked.

SPEC.md no longer says the domains cite E6(R3) sections 3 to 8.

## 2026-12-13 (translations brought up to release 1.7.4, machine translated)

**Not a release.** No version number moves and no Zenodo record or frozen copy changes. No
competency, weight, threshold, scale, scoring rule or crosswalk mapping changed.

**What changed, and what each said before.**
- `translations/STANDARD.es.md`, `translations/STANDARD.pt-BR.md`, `translations/STANDARD.zh-CN.md`:
  were machine translations of release 1.1.3 (eight role tracks, 48 competency statements, two
  versions, every mapping described as provisional). They are now machine translations of release
  1.7.4: fourteen role tracks, 84 competency statements, eight versions, the 1.7.4 maturity notice
  (competency crosswalk reviewed, jurisdiction and regime crosswalks provisional), the item review
  status from section 5, and the 1.7.4 citation guidance.
- Each file says at the top that it is machine translated, that English governs, and that no native
  speaker has reviewed it yet. None has.
- `translations/README.md`: records the source release for each file.

## 2026-11-22 (documentation corrections before the DPGA review concludes)

**Not a release.** No version number moves and no Zenodo record or frozen copy changes.
`CRLN-TRG-001-v1.7.4.pdf` is the frozen release PDF and is not rebuilt; it and the Zenodo 1.7.4
record keep the older sentences below. No competency, weight, threshold, scale, scoring rule or
crosswalk mapping changed. The corrected wording would reach a DOI only with a later PATCH release.

**What changed, and what each said before.**
- `SPEC.md`, `STANDARD.md` (three places), `GOVERNANCE.md`, `DPG-SCREENING.md`,
  `crosswalks/CRLN-TRG-001-x-JTF.md` and the `validation_status` string in `crln-trg-001.json`: said
  the site director "recorded a written rationale for each" mapping. They now say the reviewer
  recorded agreement on all ten and a written rationale specific to nine of them (one rationale
  duplicates another). Earlier CHANGELOG entries and dated correction notes are left as written.
- `DPG-SCREENING.md`: dropped the count of declared learner countries (a figure that moves weekly and
  is not what the registry asks; the section now says United States, declared conservatively);
  adopters now read three, matching `ADOPTERS.md`, with the independence note extended; records the
  DPG Standard version it was checked against (v1.1.6, 2026-11-22).
- `ADOPT.md`: removed a learner count and percentage from 2026-09-23. The verified-jurisdiction
  count now reads 41 of 200 (checked 2026-11-22; it said 45). `GOVERNANCE.md` said 39 and now says 41.

## 2026-11-12 (public files brought up to release 1.7.4 before the DPGA review)

**Not a release.** No version number moves with this entry and no Zenodo record or frozen DOI
copy changes. No competency, weight, threshold, scale, scoring rule or crosswalk mapping changed.
Published Zenodo records up to and including 1.7.4 keep the older wording of these files.

**What changed, and what each said before.**
- `SPEC.md`: said "Version 1.0", "18 competency identifiers (6 domains x 3 roles)" and three role
  tracks (CRC, CRA, CTA). It now says release 1.7.4, 84 competency statements across fourteen role
  tracks, and lists the safety-critical domains of all fourteen roles from `crln-trg-001.json`.
- `dpg-nominee.json`: said "Release 1.7.0" and status `published-provisional`. It now says release
  1.7.4 and `published-sme-reviewed`, the status in `crln-trg-001.json`.
- `crln-trg-001.json` `notes`: said "18 competency IDs total (3 roles x 6 domains)" and "v1.0
  specification". Corrected. No other field changed.
- `DPG-SCREENING.md`: the Locations section said "registered learners in 68 countries", a figure
  that included countries guessed from IP address and time zone. It now quotes the platform's count
  of countries learners declared they work in (32 on 2026-11-12). The release-status line said
  `published-provisional` and now says `published-sme-reviewed`.
- `ADOPT.md`: the maturity section still described the whole crosswalk as provisional pending
  review, as at release 1.0. It now separates the reviewed competency crosswalk from the
  provisional jurisdiction and regime crosswalks.

## 2026-10-10 (GOVERNANCE.md: Board seats, decision rights, staff exclusion, and two corrections)

**Not a release.** No version number moves with this entry and
no Zenodo record changes. No competency, weight, threshold, scale, scoring rule or crosswalk
mapping changed.

**What section 2 of `GOVERNANCE.md` now says.**

1. **Seats.** Five designated seats, each defined by a perspective: sponsor quality assurance
   or clinical operations; site network leadership; measurement science; clinical research
   practice in a low- or middle-income country setting; regulatory affairs or research ethics.
   Up to two at-large practitioner seats, so the Board never exceeds seven. Members seated
   before the amendment keep their seats and are assigned by the Board.
2. **What the Board decides.** The earlier text covered the competency set, rating scale,
   domain weights and crosswalk. It now also names the canonical domain mappings, the release
   of minor and major versions, and the rule that decides when an item or a mapping counts as
   validated.
3. **Independence and staff.** Nobody employed by, contracted to, holding equity in, or holding
   an officer title at CRLN may hold a seat, chair, vote or count toward quorum. CRLN staff may
   attend and are minuted. Sponsor, CRO and vendor employment is disclosed beside the name.
4. **Quorum and decision rule.** Quorum is a majority of seated members and never fewer than
   three. Until the Board adopts its own rules, the change classes in CRLN-GOV-001 section 4
   (10.5281/zenodo.22760611) apply, and where the charter and `GOVERNANCE.md` set different
   bars, the stricter one applies. The earlier text set a simple majority of three while the
   charter sets two thirds and a 30-day public comment period for normative and scoring
   changes; the two had not been reconciled.
5. **Commitment, compensation and naming** are stated: about four to six hours a year; unpaid,
   with any future honorarium flat, equal, disclosed and never contingent on a decision; named
   publicly only with written consent to the exact wording.

**Correction 1, section 1.** It said the SME gate requires "a 2-of-3 consensus requirement and
agreement against the authored key". The rule in force since 2026-09-02 does not require
agreement with CRLN's key: an item counts as validated when at least three independent
reviewers (ratings from 2026-09-29 onward) rated it and a strict majority chose the same
response, one the rubric scores Meets Standard or better. Section 1 now says that.

**Correction 2, section 3, rule 4.** It said "SME reviewers are compensated for time only, at a
flat rate". No reviewer has been paid; every reviewer and Board invitation has said the work is
unpaid. Rule 4 now says reviewers and members are unpaid today, and sets the terms any future
payment must meet.

---

## 2026-10-08 (CTA role title in STANDARD.md)

**Correction.** Section 1 of `STANDARD.md` named the CTA track "Clinical Trial Administrator".
The machine-readable framework (`crln-trg-001.json`, where `roles.CTA.title` begins "Clinical Trial Assistant"), the Practice Lab platform and every
signed CRLN credential for the role ("Clinical Trial Assistant (CTA)") use "Clinical Trial
Assistant". The JSON is the canonical source, so `STANDARD.md` now reads "Clinical Trial
Assistant". No competency, domain, code or scoring rule changes. The published 1.7.4 record
(`CRLN-TRG-001-v1.7.4.pdf`, DOI 10.5281/zenodo.23040215) is immutable and still carries the old
title on page 1; the correction reaches a published record at the next release.

---

## 2026-09-29 (SME item ratings: which ones count toward validation)

**Not a release.** No version number moves with this entry and no Zenodo record changes. No
competency, weight, threshold, scale, scoring rule or crosswalk mapping changed. This entry does
not need a Zenodo version of its own; whether the next release carries it is the founder's
decision.

**Decision, 2026-09-29.** The custodian decided that only assessment item ratings given from
2026-09-29 00:00 UTC onward count toward validating an item. The item ratings collected in
September 2026, on 1 and 8 September, were given while each item's criterion on the public
Methodology page named the keyed response. That display was removed on 2026-09-29. The rating
screen itself never showed CRLN's answer. The September ratings are retained as disclosed pilot
data. They are not described as blind to the key and never count toward validation. No item had
been validated before the decision, so no validation is withdrawn. Crosswalk reviews are
unaffected: a crosswalk mapping has no hidden answer, and the mapping is what the reviewer is
shown and asked to judge.

**What changed.** `STANDARD.md` §5 (validation status) and `validation_status` in
`crln-trg-001.json` each gain one sentence saying so.

## 1.7.4, 2026-09-29 (the crosswalk review, described as it happened)

Published: [10.5281/zenodo.23040215](https://doi.org/10.5281/zenodo.23040215)

PATCH. No competency was added, removed or reworded. No weight, threshold, scale or scoring
rule moved, and no crosswalk mapping changed. The engine's framework stamp stays `v1.7`,
because a patch release does not change what an assessment is scored against.

This release exists to carry a correction into a published record. Versions 1.7.1, 1.7.2 and
1.7.3 are immutable and keep the wording below; this is the first record that does not.

**1. How the competency crosswalk review is described.** What 1.7.3 said:

- `STANDARD.md`, maturity notice: the crosswalk "has completed SME validation (three
  reviewers, all ten domains, unanimous)".
- `STANDARD.md`, section 3: "Competency mappings SME-validated 2026-09-21: three reviewers,
  ten of ten domains, unanimous."
- `STANDARD.md`, section 5: "The domain crosswalk is independently validated. Three subject
  matter experts from three organisations each reviewed all ten domain mappings, with
  unanimous agreement."
- `SPEC.md`, section 7: "three independent reviewers rated all ten domains and agreed on all
  ten, unanimously".
- `CRLN-TRG-001-x-JTF.md`: "Three independent reviewers rated all ten canonical domains ...
  and agreed on all ten", and under the table, all ten rows "reviewed by SME consensus".
- `crln-trg-001.json`: `status` "published-sme-validated", and a `validation_status` carrying
  the same "agreed on all ten, unanimously" sentence.

All three reviewers did record agreement on all ten mappings. Only one wrote a rationale or
spent the time a review takes; the other two recorded agreement at about 12 and 7 seconds per
mapping. The sentences were accurate as counts and misleading as descriptions of the review.
What 1.7.4 says instead, in every one of those places: all ten canonical domain mappings were
reviewed by a practicing site director who recorded a written rationale for each, and
confirmed by two further reviewers. Each changed passage carries a dated note quoting what it
said before. The review record is set out in the 2026-09-28 entry below. `status` is now
`published-sme-reviewed`. The TDR and ICH E6(R3) Annex 2 crosswalks, and the spec's
`crosswalk_note` covering all three provisional crosswalks, said they carry "none of the
validation" the competency crosswalk carries. They now say "review", since "validation" is
the word being withdrawn.

**2. A language count that was stale, and undefined.** What 1.7.3 said, in
`CRLN-TRG-001-x-TDR.md` under competency 45: "CRLN renders in 60 languages". The catalog
holds 74, so the figure was understated, and the sentence named no denominator when four
different language counts exist:

| Measure | Count |
|---|---|
| Catalog entries, renderable on demand by the runtime translator | 74 |
| Languages with cached interface translations | 63 |
| Languages with cached lesson content | 45 |
| Hand-curated static bundles | 7 |

Competency 45 now states the first three with what each measures, and says plainly that
rendering a competency in a learner's language is not the same as assessing their command of
it. All four counts re-derived on 2026-09-29.

**3. Version stamps that did not track the release.** The TDR, ICH E6(R3) Annex 2 and EU CTR
536/2014 crosswalks, in both Markdown and JSON, carried the stamp 1.7.1 while shipping inside
the 1.7.2 and 1.7.3 records, and the JTF crosswalk carried 1.7.2 inside 1.7.3. Anyone diffing
a file against its stamp would have concluded those releases were identical in that file.
Each now reads 1.7.4 and says when its mappings were generated. `CRLN-TRG-001-ADOPT.md` told
adopters to read `CRLN-TRG-001-Standard-v1.7.1.md`, a file that is not in the 1.7.2 or 1.7.3
record; it now names the file this record ships.

**4. First published in a record here.** Two changes merged to the public repository on
2026-09-23, after the 1.7.3 record was built, and reach Zenodo for the first time in 1.7.4:
the jurisdiction verification figures in `CRLN-TRG-001-ADOPT.md` (dated 2026-09-23, and
stated with their denominator), and the summary table at the head of the JTF crosswalk.

**5. A governance section that contradicted the review record.** What 1.7.3 said, in
`GOVERNANCE.md` section 2: "Jeffrey Smyth reviewed all ten competency domain mappings in the
ICH E6(R3) crosswalk before accepting a seat, and re-reviewed them under revised wording when
the wording changed. That review is the evidential basis for the crosswalk claim in the
standard". Its Founding Validators table said each of the three validators reviewed "all ten
canonical domains, ICH E6(R3) and JTF crosswalk", and the paragraph under the table said the
reviewers "checked whether our mapping" matched their own view "and said so". That contradicted
item 1 above. The evidential basis for the crosswalk claim is the rationale-bearing review by one
Founding Validator, confirmed by two further reviewers, and section 2 now says so. It describes
Jeffrey Smyth's review as recorded: assessment items under two successive versions of their
wording, across four to five distinct choices, and a part in the domain crosswalk review. The
table now says each validator took part in the domain crosswalk review, and the paragraph says
each was asked and recorded agreement. A dated correction note in
`GOVERNANCE.md` quotes the earlier wording. Approved by the custodian on 2026-09-29.

Repository only, not part of the Zenodo record: `CRLN-TRG-001-v1.7.1.pdf` is replaced by
`CRLN-TRG-001-v1.7.4.pdf`, rebuilt with `build-standard-pdf.py`; the adopter form's default
version reads 1.7.4; and `DPG-SCREENING.md` now says 68 countries (was 67), says the adopter
register lists one adopter (it said the register was empty), and uses "review" in place of
"validation" for the competency crosswalk.

## 2026-09-28 (the crosswalk review, described as it happened)

> **Released in 1.7.4, 2026-09-29.** This entry was written before the release and is kept as
> written. Where it says no version number moves and no Zenodo record changes, that was true
> on 2026-09-28; the 1.7.4 entry above is the release that carries it.

**Not a release.** No version number moves with this entry and no Zenodo record changes.
Whether a new Zenodo version carries it is the founder's decision. Until then the
`version` field in `crln-trg-001.json` and the release line in `STANDARD.md` still read
1.7.3, and this repository differs from the 1.7.3 record in the sentences listed below.

No competency was added, removed or reworded. No weight, threshold, scale, scoring rule or
crosswalk mapping changed. What changed is how the competency crosswalk review is described.

Since 1.7.1 the published files said three independent reviewers rated all ten canonical
domains against ICH E6(R3) Annex 1 and the Joint Task Force framework and "agreed on all ten,
unanimously". The JTF crosswalk said its ten rows were "reviewed by SME consensus", and
`STANDARD.md` called the crosswalk "independently validated". All three reviewers did record
agreement on all ten mappings. The review record also holds how long each took and whether
each wrote a rationale:

| reviewer | time per mapping | written rationale |
|---|---|---|
| first reviewer | about 124 seconds | 10 of 10 |
| second reviewer | about 12 seconds | none |
| third reviewer | about 7 seconds | none |

Ten mappings in about a minute cannot include reading them. The earlier sentences were
accurate as counts and misleading as descriptions of the review. The description used from
now on: all ten canonical domain mappings were reviewed by a practicing site director who
recorded a written rationale for each, and confirmed by two further reviewers.

Changed: `crosswalks/CRLN-TRG-001-x-JTF.md` (status note, the line under the mapping table,
and a dated correction note) · `crosswalks/CRLN-TRG-001-and-JTF-crosswalk.docx` (replaced
with a copy carrying the same correction, the version sent to the MRCT Center on
2026-09-28) · `STANDARD.md` (maturity notice, section 3 note, section 5 validation status) ·
`SPEC.md` (status header and section 7) · `crln-trg-001.json` (`status`,
`alignment.validation_status`, and the JTF crosswalk `status` and `note`) ·
`DPG-SCREENING.md` (two lines) · a correction note under the 1.7.1 entry below.

Not changed, and recorded so nobody reads silence as a fix: copies of these files inside
the published Zenodo records 1.7.1, 1.7.2 and 1.7.3 are immutable and still carry the earlier
wording, as does the 1.7.3 PDF on Zenodo and `CRLN-TRG-001-v1.7.1.pdf` in this repository. A
published record receives the correction only at the next release.

## 1.7.3, 2026-09-23 (four sentences that said more than the record)

Published: [10.5281/zenodo.22922050](https://doi.org/10.5281/zenodo.22922050)

PATCH. No competency was added, removed or reworded. No weight, threshold, scale or scoring rule
moved, and no crosswalk mapping changed. Four sentences in `STANDARD.md` are corrected, because
each claimed more than the record behind it. All four were already present in 1.7.1, and 1.7.2
is left exactly as published, since it is the version an adopter cites.

1. **Governance (section 6).** It said "A Methodology Review Board, conflict-of-interest policy,
   and appeals process govern updates." `GOVERNANCE.md` has said since 2026-09-09 that the Board
   has one seated member, has not reached quorum, and that until it does the custodian approves
   changes on SME review. The standard now says that, in those terms. The review board field in
   `crln-trg-001.json` already read `"review_board_constituted": false`; only the prose was ahead
   of it.
2. **Validation date (section 5).** The crosswalk validation was given "as at 2026-09-18" in one
   place and "2026-09-21" in another. The third review completed on 2026-09-21, which is the date
   release 1.7.1 recorded. Both now read 2026-09-21.
3. **Privacy (section 5).** "k-anonymized aggregates (minimum cohort 5)" is replaced with
   "aggregate figures only, each covering at least 5 people, never row-level or identifying",
   the wording CRLN's Terms adopted on the same day. The rule itself is unchanged; the new
   wording states it plainly.
4. **Crosswalk table (section 3).** The last column was headed "ACRP/SOCRA relevance" and the
   text said the crosswalk noted "ACRP/SOCRA relevance". CRLN-TRG-001 has no documented mapping
   to anything ACRP or SOCRA publishes, and neither body reviews or recognizes external content.
   The column is now headed "Topic". Its entries were always topic labels and are unchanged.

## 1.7.2 — 2026-09-22 (three crosswalks, and what they found missing)

Published: [10.5281/zenodo.22922000](https://doi.org/10.5281/zenodo.22922000)

PATCH. No competency was added, removed or reworded. No weight, threshold or scoring rule
moved. What changed is that the machine-readable form now points at three new crosswalks,
and the version moved because publishing changed JSON under an unchanged version number is
exactly the fault recorded against releases 1.3 to 1.7.0.

**Three crosswalks added, all PROVISIONAL and UNREVIEWED.** They are the custodian's
judgement alone. No subject-matter expert and no Methodology Review Board member has checked
any of them, and they carry none of the validation the competency crosswalk carries. They are
published so they can be corrected.

| Crosswalk | Result |
|---|---|
| TDR Global Competency Framework for Clinical Research (2016) | 20 full, 10 partial, **20 of 50 with no CRLN counterpart** |
| ICH E6(R3) Annex 2 (adopted 2026-06-03, in force 2027-01-15) | 10 full, 3 partial, **5 of 18 sections with none** |
| Regulation (EU) No 536/2014 | 12 full, 11 partial, **9 of 32 staff-duty articles with none** |

**Each found a different gap, and none of them is fixed in this release.**

1. **TDR found community engagement.** Absent from CRLN entirely. It is the competency TDR
   added for low-resource and community-based research.
2. **Annex 2 found real-world data.** Four of its five gaps are the same gap. CRLN does not
   mention RWD anywhere, and every consent statement in the framework is trial-participant
   consent. This becomes a regulatory expectation on 2027-01-15.
3. **EU CTR found vulnerable-population consent.** Five of nine gaps are consecutive articles
   (30, 31, 32, 33, 35): cluster trials, incapacitated subjects, minors, pregnant and
   breastfeeding women, emergency situations. All four CRLN consent competencies assume a
   competent adult consenting for themselves.

**Article 49 of EU CTR 536/2014** requires that individuals be qualified by education,
training and experience without defining it measurably. That undefined requirement is why
this framework exists. Until this release the framework never cited it.

**A citation imbalance is recorded rather than hidden.** An audit of all 84 competency
statements found roughly 37 references to US federal sources and, before this release, one to
EU CTR 536/2014. A framework describing itself as global while citing one jurisdiction forty
times and another once was not yet global, and saying so is part of fixing it.

## 1.7.1 — 2026-09-21 (the competency crosswalk stops being provisional)

Published: [10.5281/zenodo.22884111](https://doi.org/10.5281/zenodo.22884111)

**Nothing in the framework changed. What changed is that we stopped understating it.**

Every published version since 1.0 has said the standards crosswalk was "undergoing SME review" and
"provisional until signed off." That review finished. Three independent reviewers rated all ten
canonical domains against ICH E6(R3) Annex 1 and the Joint Task Force framework, and agreed on all
ten, unanimously:

| reviewer | organisation |
|---|---|
| Jeffrey Smyth, MS, CCRP | TrueBlue Clinical Research, Tampa |
| Rotceh Rios | RMP SMO |
| *(third reviewer, name withheld)* | *(withheld)* |

> **Correction, 2026-09-21, same day.** This table was first published naming all three
> reviewers. Only two of the three have publication consent on file. The third was named
> without ever being asked, and the name and organisation were removed within the hour. A
> reviewer's identity is theirs to release, not ours to use because it strengthens a claim,
> and the fact that the claim is true does not make the naming consented. The name will be
> restored if and only if that reviewer says yes to wording shown to them first, which is the
> same process the other two went through.

> **Correction, 2026-09-28.** The paragraph above says three independent reviewers "agreed on
> all ten, unanimously". All three did record agreement on all ten mappings. The review record
> also shows that one reviewer spent about two minutes on each mapping and wrote a rationale
> for every one, and the other two recorded agreement at about 7 and 12 seconds per mapping
> with no rationale. The accurate description is that all ten canonical domain mappings were
> reviewed by a practicing site director who recorded a written rationale for each, and
> confirmed by two further reviewers. This entry is otherwise left as written, because this
> file is appended to and never rewritten. See the entry dated 2026-09-28.

The records were in the review table and the published documents had simply not caught up, which is
an error in the safe direction and still an error. A standard that describes itself as less validated
than it is misleads a reader exactly as much as one that describes itself as more.

**What this release does NOT claim.**

- **The jurisdiction and regulatory-regime crosswalk remains provisional.** It has had no SME review at
  all. Zero reviewers, zero ratings. Nothing about the competency validation extends to it, and this is
  stated in every place the competency status is stated.
- **Not board-ratified.** The Methodology Review Board has one seated member and has not reached
  quorum, so approval here is by the custodian on SME review, exactly as §6 of the governance document
  requires every release to say.
- **Not accredited.** CRLN-TRG-001 is not an accredited standard and must not be represented as one.

Patch rather than minor under §6 of the governance document: no competency was added, removed or
reworded, no weight or threshold moved. Only the validation statement changed.

Changed: `STANDARD.md` maturity notice and §Validation status · `SPEC.md` §7 and the status header ·
`crln-trg-001.json` (`status` is now `published-sme-validated`, `alignment.validation_status` rewritten).

---

## 1.7.0 — 2026-09-18 (the published standard catches up with what is applied)

**This release publishes five versions that had been applied and never written down.**

Between 2026-09-01 and 2026-09-18 the framework moved from eight role tracks to
fourteen. The engine, the safety table and the version stamp all moved with it;
the published standard and this changelog did not. Every competency signal CRLN
emitted in that period was stamped `CRLN-TRG-001 v1.7`, and a reader who looked
up v1.7 found a document describing v1.1 — eight roles, 48 competency statements.

A version stamp that cannot be looked up is worse than no stamp, because it is
trusted. The same reasoning corrected the stamp itself on 2026-08-31; this is
that correction applied to the document rather than to the constant.

**What actually changed, per version, all of it additive.** The 1–4 scale, the
safety rule and the composite are untouched throughout, so scores remain
comparable across every version. Assessments keep the stamp they were scored
under and are never restamped.

| version | date | adds | role tracks | competency statements |
|---|---|---|---|---|
| 1.2 | 2026-09-01 | RN, Research Nurse | 9 | 54 |
| 1.3 | 2026-09-01 | PHARM, Clinical Trial Pharmacist | 10 | 60 |
| 1.4 | 2026-09-01 | DCT, Decentralized Trial Coordinator | 11 | 66 |
| 1.5 | 2026-09-01 | ASSIST, Research Assistant / Study Coordinator I | 12 | 72 |
| 1.6 | 2026-09-01 | LAB, Specimen Processing / Laboratory Technician | 13 | 78 |
| 1.7 | 2026-09-01 | SUBI, Sub-Investigator | 14 | **84** |

Each was released as its own point version rather than folded together, even
where several landed the same day, because the stamp records what was applied
**at the time of scoring**. An assessment scored under 1.2 was scored by an
engine with nine roles; restamping it to claim ten would make the provenance
record a convenience rather than a fact.

**Why each role was added.**

- **RN (1.2).** Modelled at ~128,000 FTE across 120 countries, the largest role
  the framework did not cover. Its domains are not a re-cut of the coordinator's:
  the coordinator owns eligibility, consent logistics and the source record; the
  nurse owns assessment, administration and specimens, and is usually the first
  person to see an adverse event.
- **PHARM (1.3).** ~80,000 FTE modelled. Holds custody of the investigational
  product from arrival to destruction, which is a different competency from
  administering it: the nurse gives what the pharmacist releases.
- **DCT (1.4).** Defined by distance rather than by a subject: the same
  competencies as a site role, each made harder by the participant not being in
  the room. Its crosswalk spreads across the canonical spine rather than
  clustering.
- **ASSIST (1.5).** The first track that goes *down* rather than sideways. Every
  other role assumes the learner is already in clinical research; this one does
  not. Its weights are deliberately unlike the others, with escalation at 0.25,
  because an assistant's defining competency is knowing the edge of their own
  authority.
- **LAB (1.6).** The bench, and the first role whose harm route does not run
  through touching a participant. It runs through the *result*. A trial's primary
  endpoint is very often a number produced at a bench, and the ways that number
  goes wrong were invisible to the other twelve roles. Four of six domains map
  onto records entry (D-06), which is the honest crosswalk.
- **SUBI (1.7).** Delegated medical oversight, distinct from the Principal
  Investigator who delegates it.

**How this was reconstructed.** The role set, domain labels, weights,
safety-critical flags and regulatory references in this release were extracted
directly from the scoring implementation rather than re-authored, and the
resulting counts were checked independently: 14 roles, 84 statements, every
role's weights summing to 1.00. The published form is now generated from the
thing that scores assessments, which is what should have prevented this drift and
will now.

**Known gap, stated rather than left to be found.** The standards crosswalk
remains marked provisional. One independent reviewer has completed all ten
canonical domain mappings; the Methodology Review Board that would ratify them
holds one seat of five. "Provisional" is the accurate word until that changes.

---

## 1.2.1 — 2026-09-09 (governance stated honestly)

Published: [10.5281/zenodo.22681637](https://doi.org/10.5281/zenodo.22681637)
Verified live by resolving the public record, not by reading the draft page.

> **1.2.0 remains publicly readable** at
> [10.5281/zenodo.22554748](https://doi.org/10.5281/zenodo.22554748) with the uncorrected §6.
> A Zenodo record is immutable, so this release supersedes it rather than replacing it. That
> record had 51 views and 8 downloads before the correction went out.

> **A first publish attempt failed** with "The draft was not published. Please try again." The
> cause was an empty **Dates** row — a date entry with no value but with required Date and
> Type subfields, which InvenioRDM accepts client-side and rejects server-side. Removing the
> empty row cleared it. Worth knowing for future releases: the error message does not name
> the field.

### §6 asserted governance that did not exist

Versions 1.1 through 1.1.3 stated that "a Methodology Review Board, conflict-of-interest
policy, and appeals process govern updates." **Two of those three did not exist.** There was
no board and no appeals process — only the sentence, in an openly licensed, DOI'd document
that adopters were invited to build on.

§6 now states what is true: the custodian approves changes on external SME review requiring
2-of-3 consensus; the Board is specified but **not constituted**; the appeals process is
defined and **has never been invoked**; and the custodian's commercial interest in adoption is
disclosed. The section points to the new `CRLN-TRG-001-GOVERNANCE.md`, which also lists what
is still missing.

### §7 cited the wrong version and the wrong DOI

The citation block in the v1.2 document still read "Version 1.1" and gave
`10.5281/zenodo.22049550`. That is the **v1.1 version DOI**, not the concept DOI. Corrected to
`10.5281/zenodo.22049549` with an explicit note on the difference, because the same confusion
appeared in this change log and has been propagating.

### Also

- `CRLN-TRG-001-GOVERNANCE.md` added to the release folder.
- `crln-trg-001.json` gains a `governance` block naming the approval route and stating
  `review_board_constituted: false`.
- PDF rebuilt from the corrected Markdown with `scripts/build-standard-pdf.py`.

### Also corrected in this release

The published 1.2.0 document's own header block reads **"Version: 1.1 · Release: 1.1.3"** — the
version banner was never updated when 1.2 was cut. Corrected to 1.2.1.

### Released

Published as a new version under concept DOI 22049549, so the concept DOI now resolves here.
Seven files, including `CRLN-TRG-001-GOVERNANCE.md` for the first time.

---

## 1.1.3 — 2026-09-01 (regulatory citations corrected)

Published: [10.5281/zenodo.22217886](https://doi.org/10.5281/zenodo.22217886)

**No change to the competencies, the scale, the weights or the scoring.** This
release corrects where the framework points in the regulation, and names the
publishing entity.

### The citations pointed at the wrong sections

ICH E6(R3) Annex 1 renumbered the guideline. R2 placed the Investigator at §4, the
Sponsor at §5 and Essential Documents at §8; R3 places them at §2, §3 and Appendix
C. **Thirty-eight of the forty-eight** competency domains cited R2 section numbers
while labelling them "ICH E6(R3)":

| | cited | should point to |
|---|---|---|
| PI-D2 — Informed Consent | ICH E6(R3) §4.8 | ICH E6(R3) Annex 1 §2.8 |
| CDM-D1 — Data Management Plan | ICH E6(R3) §5.5 | ICH E6(R3) Annex 1 §2.12 |
| RA-D6 — Regulatory Documentation | ICH E6(R3) §8 | ICH E6(R3) Annex 1 Appendix C |
| CTA-D2 — IRB / IEC | ICH E6(R3) 3.0 | ICH E6(R3) Annex 1 §1 |

The mapping was right — those domains do correspond to those obligations. The
address was wrong. For a framework whose value is that a competency claim can be
traced to the regulation behind it, a citation pointing at the wrong section of the
named document is close to the worst kind of error available: it reads as
authoritative and cannot be followed.

`CTA-D2` and `RA-D2` are worth singling out. They cited §3 for IRB/IEC review,
which was correct under R2 — and under R3, §3 is the **Sponsor** chapter. Read
literally against the guideline they now name, they pointed at the wrong party.

### How the new numbers were obtained

Not by translating R2 sections into R3 by hand. The subsection numbering does not
map one-to-one, and inventing plausible numbers is how the original error would be
repeated in a new form.

Each competency domain maps to one of the ten canonical domains, and each canonical
domain carries an anchor set from the **adopted R3 guideline text**. This release
substitutes those verified anchors.

The trade is deliberate and worth stating: citations are now correct at
**canonical-domain granularity** rather than precise-but-wrong at role granularity.
A reader following `ICH E6(R3) Annex 1 §2.8` from the informed-consent domain lands
on informed consent. Every non-ICH citation is preserved unchanged — 21 CFR parts,
GCDMP, CDISC, ALCOA+, ICH E2A, TransCelerate, the Declaration of Helsinki.

### Publisher

`publisher` now reads **Clinical Research Learning Network LLC**, the registered
entity, rather than the trading name.

---

## 1.1.2 — 2026-08-31 (specification completeness)

Published: [10.5281/zenodo.22216241](https://doi.org/10.5281/zenodo.22216241)

**No normative change to the framework.** Two omissions in the machine-readable
specification are filled. Both were found the same day 1.1.1 was published, by a
type checker rather than by reading — which is the point of shipping the spec as
data.

### The safety rule was only half-specified

The five role tracks added at 1.1 — CDM, PM, RA, PV, PI — carried no
`safety_critical` flags and no regulatory `refs` in the spec, while the original
three did.

The safety rule is **normative**: a failure in a safety-critical domain cannot be
averaged away by strength elsewhere. A specification in which five of eight tracks
do not say *which* domains are safety-critical does not let an implementer apply
that rule. The framework was never ambiguous — the assessment engine and the
competency registry both carried the flags all along — but the published artifact
was incomplete.

All 48 domains now carry `safety_critical` and their regulatory `refs`, taken from
the competency registry. **Eleven domains are safety-critical, and every role track
has at least one:**

| track | safety-critical domains |
|---|---|
| CRC | D2, D5 |
| CRA | D3 |
| CTA | D5 |
| CDM | D5 |
| PM | D4 |
| RA | D5 |
| PV | D3, D4 |
| PI | D2, D4 |

The registry's domain weights were checked against the engine's in the same pass
and agree exactly, which is independent confirmation of both.

### `alignment` had drifted into two disjoint halves

The specification carried `validation_status` — what is *not* yet SME-validated —
while the copy rendered on the public framework page carried `standards_alignment`,
which names the published standards this framework maps to and states explicitly
that the mapping is authored by CRLN and is **not** a third-party audit or
validation.

Both are honest and both are load-bearing, and each file had only one of them.
The specification now carries both.

---

## 1.1.1 — 2026-08-31 (editorial + companion artifacts)

Published: [10.5281/zenodo.22215185](https://doi.org/10.5281/zenodo.22215185)

**No normative change.** The competency content of 1.1 is exactly as published on
2026-08-21. This release corrects two incorrect figures in the 1.1 document, brings
the machine-readable spec and the assessment engine into agreement with it, and adds
the companion artifacts the standard's own governance section promised.

### Two published figures corrected

The 1.1 document stated that the framework "comprises 56 competency statements
across these domains and 3 tracked framework versions." Both numbers came from
counting the methodology registry without filtering, so both included the eight
**JTF v3.1** reference statements — the framework CRLN-TRG-001 is crosswalked *to*,
not composed *of*.

The correct figures are **48 statements** (18 at 1.0, plus 30 added at 1.1) across
**2 published versions**. The document now carries the corrected paragraph and a
visible note of what it previously said, because a standard that silently restates
its own size is not one anybody should cite.

### The three artifacts now agree

At publication of 1.1 the document said 1.1, but the machine-readable spec still
said 1.0 and the assessment engine still stamped `v1.0` — in both its client and
edge-function implementations — while the hub's framework registry already carried
all eight role tracks. Every assessment against one of the five tracks added at 1.1
was therefore being labelled with a version that did not contain that track.

The 398 assessments emitted between 2026-08-11 and 2026-08-30 keep their `v1.0`
stamp. **The stamp is not retroactive and must never be:** it records which version
was applied, and a corrected stamp would destroy the only evidence of what actually
scored those rows. Assessments from 2026-08-31 stamp `v1.1`.

A regression test now asserts that the engine constant, the scale, the normalisation
formula and the eight-track role set agree, so they cannot drift apart silently
again. The same bug had reached the signed credential narrative, which stated `v1.0`
inside an Ed25519-signed Open Badges 3.0 document that anyone can verify without
contacting CRLN; it now reads the constant.

### Registry correction

The framework registry listed **14** active roles while defining **8**. The six
extra tracks (QA, BIOS, MW, DCT, RN, PHARM, registered 2026-08-24) had zero
competency domains, zero weight and no scenarios. No learner ever saw them, because
every learner-facing query joins through the domain table and dropped them — which
is precisely why it went unnoticed. They are now marked inactive rather than
deleted, and `is_active` means what it says: **assessable**. A role becomes active
by acquiring competency definitions, not by being named. An integrity check now runs
with the platform's monitors and raises if any active role has no domains, or if any
role's weights stop summing to 1.0.

**These six roles are not part of 1.1 and are not claimed to be covered.**

### Domain codes are positional within a role

Added to the machine-readable spec in this release as a normative note, because it is the single
easiest way to misuse this framework, and we misused it ourselves:

> `D1`–`D6` are positional **within a role**. `D1` for a CRA and `D1` for a CDM are
> different competencies. Compare using the fully-qualified id
> (`CRLN-<ROLE>-<Dn>`), never the bare code.

Aggregating on the bare code silently averages unrelated competencies together.
The result is well-formed, in range, and wrong.

### Added to the record

- This change log.
- `crln-trg-001.json` — the machine-readable spec at 1.1, with all eight role
  tracks, weights validated to sum to 1.0, and the positional-domain-code note.
- `CRLN-TRG-001-ADOPT.md` — how to adopt and cite the framework under CC BY 4.0,
  and what is explicitly *not* licensed.

### Current status, unchanged

- Standards crosswalk (CRLN-TRG-001 ↔ JTF ↔ ICH E6(R3)) remains **provisional**
  pending SME sign-off. **0 of 31 items independently attested.**
- Of 200 jurisdictions, **39 are verified against primary sources**; the remaining
  161 record an inference and remain provisional.
- Status: `published-provisional`.
- Licence: CC BY 4.0 for the framework and crosswalk. The measurement engine, item
  parameters, calibrations and underlying data are proprietary and not licensed.

---

## 1.1 — 2026-08-21

Published: [10.5281/zenodo.22049550](https://doi.org/10.5281/zenodo.22049550)

**Additive. Non-breaking.** The domain taxonomy, the four-level performance scale,
the safety rule and the composite/readiness scoring rules are unchanged from 1.0.
A 1.0 score and a 1.1 score of the same role are directly comparable.

### What 1.1 adds

Five further role tracks, each with a complete six-domain competency definition,
weights summing to 1.0, safety-critical flags, a regulatory basis, and assessable
scenarios in the measurement engine:

| track | role | regulatory basis |
|---|---|---|
| CDM | Clinical Data Manager | ICH E6(R3) §5.5; GCDMP; CDISC; 21 CFR Part 11 |
| PM | Clinical Trial / Project Manager | ICH E6(R3) §5.0/§5.18; ICH E8(R1); FDA RBM |
| RA | Regulatory Affairs Specialist | 21 CFR 312/56; EU CTR 536/2014; ICH E6(R3) §3 |
| PV | Pharmacovigilance / Drug Safety Associate | ICH E2A/E2C/E2D/E2E; 21 CFR 312.32; GVP |
| PI | Principal Investigator / Sub-Investigator | ICH E6(R3) §4; 21 CFR 50/312; Declaration of Helsinki |

This takes the operational role×domain matrix from 18 competency ids across three
tracks (CRC, CRA, CTA) to **48 across eight**, `CRLN-CRC-D1` … `CRLN-PI-D6`.

## 1.0 — 2026-08 (initial open publication)

- Ten canonical competency domains, D-01…D-10, aligned to the ICH E6(R3) structure.
- Standards crosswalk: CRLN-TRG-001 ↔ JTF Clinical Trial Competency Framework ↔
  ICH E6(R3). **Marked provisional pending SME review.**
- Four-level performance scale (1 Critical Gap … 4 Exceeds), with a safety rule and
  composite/readiness-index scoring rules.
- Regulatory jurisdiction coverage across 200 jurisdictions, of which **39 are
  verified against primary sources** as of 2026-08-31 (the EU-27 under Regulation
  536/2014; ICH member jurisdictions; and the US, Canada, UK, Australia and Japan
  instruments individually). The remaining 161 record an inference that the
  jurisdiction relies on ICH E6(R3) as its GCP baseline and **remain provisional**.
- Licence: CC BY 4.0 for the framework and crosswalk. The measurement engine, item
  parameters, calibrations and underlying data are proprietary and not licensed.
- Status: `published-provisional`. Independent SME validation is in progress;
  **0 of 31 items have been independently attested** as of 2026-08-31.

## Related CRLN publications

- **CRLN-HB-001 — The Human Baseline** v0.2, published 2026-09-10.
  Version DOI [10.5281/zenodo.22690693](https://doi.org/10.5281/zenodo.22690693) ·
  concept DOI [10.5281/zenodo.22690692](https://doi.org/10.5281/zenodo.22690692).
  Declares CRLN-TRG-001 as `isDerivedFrom`. First CRLN release to carry a
  published human performance distribution.
- **The Competency Coverage Atlas** v0.1, published 2026-09-10.
  Version DOI [10.5281/zenodo.22691086](https://doi.org/10.5281/zenodo.22691086) ·
  concept DOI [10.5281/zenodo.22691085](https://doi.org/10.5281/zenodo.22691085).
  Declares CRLN-TRG-001 as `isDerivedFrom`. Reports that CRLN's own instrument
  covers five of the eight JTF domains and none of the other three.
- **Site Readiness Index** v0.1, published 2026-09-10.
  Version DOI [10.5281/zenodo.22690959](https://doi.org/10.5281/zenodo.22690959) ·
  concept DOI [10.5281/zenodo.22690958](https://doi.org/10.5281/zenodo.22690958).
  Declares CRLN-TRG-001 as `isDerivedFrom`. 20 countries at k>=5, published as a
  floor rather than an estimate.
- **Assessment Integrity Tests** v0.1.0, published 2026-09-10 via the
  GitHub-Zenodo integration. Version DOI
  [10.5281/zenodo.22691684](https://doi.org/10.5281/zenodo.22691684) · concept DOI
  [10.5281/zenodo.22691683](https://doi.org/10.5281/zenodo.22691683).
  Repo: https://github.com/jwebber-cmyk/assessment-integrity-tests
