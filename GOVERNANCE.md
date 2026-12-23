# CRLN-TRG-001 — Governance

**Status:** v0.1, 9 September 2026. This document is published to make §6 of the standard
checkable rather than asserted.

§6 of CRLN-TRG-001 states that "a Methodology Review Board, conflict-of-interest policy, and
appeals process govern updates." Until today those three things existed as a sentence and not
as documents. This file is the correction: it describes what actually exists, what does not
exist yet, and who currently decides — including where that is a single person.

An adopter should be able to read this and know exactly how much independent oversight sits
behind the framework today. The answer is: less than the sentence implied.

---

## 1. Who decides today

**Custodian:** Clinical Research Learning Network (CRLN), a sole-founder organisation.
**Named decision-maker:** Joshua Webber, founder.

Every version of this framework published to date was authored and approved by one person.
There is no standing board. Saying otherwise in §6 was inaccurate and that sentence is
scheduled for correction in the next release (§7 below).

Two independent checks do exist and are load-bearing:

- **Subject-matter expert review.** Framework changes affecting competency content are
  reviewed by external clinical research SMEs. An assessment item counts as validated only
  when at least three independent reviewers have rated it, using ratings given from
  2026-09-29 onward, and a strict majority chose the same response, one the rubric scores
  Meets Standard or better. The majority does not have to choose CRLN's top-scored
  response, and where it chose another competent response that is recorded. This gate is
  real and has rejected content.
- **Change control.** Published versions are immutable, each carries its own DOI, and every
  change is recorded in `CRLN-TRG-001-CHANGELOG.md` before release.

## 2. Methodology Review Board

**Status: seating in progress. One of five seats filled.**

The Board is defined here so that constituting it is a matter of naming people rather than
inventing a process, and so an adopter can see the intended shape.

**Seated members.**

| member | affiliation | perspective | seated | disclosure |
|---|---|---|---|---|
| Jeffrey Smyth, MS, CCRP | President and Executive Director, TrueBlue Clinical Research | site | 2026-09-15 | §3, register entry 1 |

**Publication consent on file.** "Hi Josh - yes, approved." Email from Jeffrey Smyth, 2026-09-19, in reply to a written request setting out the exact wording. Withdrawable at any time.

Before accepting a seat, Jeffrey Smyth reviewed CRLN-TRG-001 assessment items under two
successive versions of their wording, across four to five distinct choices, and he took part in
the domain crosswalk review. Both were completed before he was seated on 2026-09-15, which is
the order that matters: the reviewer was not recruited to ratify work he had already been asked
to endorse.

The evidential basis for the crosswalk claim in the standard is the rationale-bearing review by
one Founding Validator, confirmed by two further reviewers. In the words the standard uses: all
ten canonical domain mappings were reviewed by a practicing site director who recorded agreement on all ten and a
written rationale specific to nine of them, and confirmed by two further reviewers.

> **Correction, 2026-09-29.** Up to and including release 1.7.3, this section said: "Jeffrey
> Smyth reviewed all ten competency domain mappings in the ICH E6(R3) crosswalk before
> accepting a seat, and re-reviewed them under revised wording when the wording changed. That
> review is the evidential basis for the crosswalk claim in the standard". The review record
> does not support that. The crosswalk claim rests on the rationale-bearing review described
> above, and the crosswalk review record holds one round per reviewer, not two; the second round
> under revised wording was a round of item review. The Founding Validators table below said each
> validator "reviewed" "all ten canonical domains, ICH E6(R3) and JTF crosswalk"; it now says
> each took part in the domain crosswalk review. The paragraph under the table said the
> reviewers "checked whether our mapping" matched their own view, "and said so"; it now says
> each was asked and recorded agreement. The 1.7.4 entry in `CRLN-TRG-001-CHANGELOG.md`
> records the change.

## Founding Validators

The first organisations to review CRLN-TRG-001 against their own practice and allow that review
to be named. A validator **reviewed** the framework; an adopter **uses** it. They are different
claims and `ADOPTERS.md` keeps them apart deliberately, because conflating them would inflate both.

| validator | organization | review | consent on file |
|---|---|---|---|
| Jeffrey Smyth, MS, CCRP | TrueBlue Clinical Research, Tampa, USA | took part in the domain crosswalk review (ICH E6(R3) and JTF) | 2026-09-08 and 2026-09-19, by email |
| Rotceh Rios | RMP SMO | took part in the domain crosswalk review (ICH E6(R3) and JTF) | 2026-09-01, by email |
| George Lott, MSPA | RegAlign | took part in the domain crosswalk review (ICH E6(R3) and JTF) | 2026-09-22, by text message |

All three reviewers are now named. The third, George Lott, was briefly named in the published
change log on 2026-09-21 **before he had been asked**. That was wrong, it was removed within the
hour, and the removal is recorded in `CHANGELOG.md` rather than erased. He was then asked
properly, completed his review, and on 2026-09-22 confirmed both that he may be named and how he
wishes to be described. Listing him now is the correct end of that sequence, not a reversal of the
correction.

**What being listed means, and what it does not.** These reviewers were asked whether our mapping
of each competency domain to ICH E6(R3) and the Joint Task Force framework matched their own
professional judgment, and each recorded agreement. It is not an endorsement of CRLN the
company or of the CRLN platform, it creates no commercial relationship, and it is not a
regulatory approval of anything. Any validator may ask to be removed and it happens the same
day, no questions asked.

**Why this section exists late.** Jeffrey Smyth agreed on 2026-09-08 and was told the same week that
he and TrueBlue would be listed as Founding Validators in the published standard. Rotceh Rios gave
explicit permission on 2026-09-01. Neither was listed anywhere until 2026-09-21. The consent was
real, recorded in email, and simply never made it into a published file. Recording that here rather
than backdating it: a promise kept thirteen days late is still late, and the person who said yes had
no way to see that anything had happened.

**Still required to constitute.** A chair, elected by the members rather than appointed by the
custodian, and the designated seats below that are still empty. Until the Board reaches
quorum, changes continue to be approved by the custodian on SME review and every release says
so in the change log.

**Purpose.** The Board decides:

1. changes to the competency set, the rating scale, the domain weights, and the regulatory
   crosswalk, including the canonical domain mappings;
2. whether a minor or major version is released (patch releases, which correct citations or
   wording without changing what is assessed, stay with the custodian and are reported to the
   Board); and
3. the rule that decides when an assessment item or a crosswalk mapping counts as validated,
   and any change to that rule.

**Seats.** Five designated seats, each defined by the perspective it brings:

| seat | perspective |
|---|---|
| 1 | Sponsor quality assurance or clinical operations |
| 2 | Site network leadership |
| 3 | Measurement science: psychometrics or assessment methodology |
| 4 | Clinical research practice in a low- or middle-income country setting |
| 5 | Regulatory affairs or research ethics |

Up to two further at-large seats may be held by practising clinical research professionals, so
the Board never has more than seven members. Members seated before this section was amended
keep their seats; the Board assigns each to a designated or at-large seat at its first meeting.

**Independence.** A majority of seated members must be independent of CRLN, meaning not
employed by, contracted to, or financially interested in it. Nobody employed by, contracted
to, holding equity in, or holding an officer title at CRLN may hold a seat, chair the Board,
vote, or count toward quorum. CRLN staff, including any clinical or medical officer, may attend
to present a proposal or answer questions, and their attendance is minuted. A member who works
for a sponsor, CRO or vendor says so on the register before seating, and that employer is
recorded beside the member's name wherever the member is named.

**Quorum and decision rule.** Quorum is a majority of seated members, and never fewer than
three. Until the Board adopts its own rules at its first meeting, decisions follow the change
classes in CRLN-GOV-001 section 4 ([10.5281/zenodo.22760611](https://doi.org/10.5281/zenodo.22760611)),
and where that charter and this document set different bars, the stricter one applies.
Recusals are recorded as votes, and dissents are recorded in the change log. The custodian
holds no casting vote on competency content.

**Term.** Two years, renewable once, staggered so that the Board is never replaced at one time.

**Commitment.** About two video meetings a year of roughly an hour each, written votes on
proposals as they arrive (most take under thirty minutes), and an annual conflict declaration.
In total, about four to six hours a year.

**Compensation.** Seats are unpaid. If CRLN later funds an honorarium, it is a flat amount per
meeting, the same for every member, never contingent on any decision, disclosed on the
register, and any member may decline it.

**Public naming.** A member is named publicly only with written consent to the exact wording,
recorded here with its date. Consent can be withdrawn at any time, and the name is removed the
same day.

**Until it exists.** Changes are approved by the custodian on SME review. Every release states
plainly, in the change log, that it was approved this way.

## 3. Conflict of interest

**Status: policy in force for the custodian; register open, one member entry recorded.**

**Register.**

1. **Jeffrey Smyth** (seated 2026-09-15), declared on the day of acceptance:
   *President and Executive Director of TrueBlue Clinical Research, an independent
   clinical research site.* TrueBlue is an adopter of CRLN's measurement platform.
   Under rule 2 below, he does not vote on any change whose effect falls
   differently on independent sites than on networks or sponsors. The disclosure
   was volunteered without being asked for, which is recorded here because the
   register is only worth anything if it shows what members declare unprompted.

**Standing disclosures.**

- CRLN publishes the framework openly under CC BY 4.0 and also operates a commercial
  measurement platform that implements it. **The custodian therefore has a direct commercial
  interest in the framework's adoption.** This is the central conflict and it cannot be
  removed while both activities sit in one organisation; it can only be disclosed and
  constrained.
- The framework and crosswalk are openly licensed. The measurement engine, item parameters
  and learner data are proprietary. A change to the framework that advantaged CRLN's
  implementation over another adopter's would be a governance failure, and is the specific
  risk the Board exists to check.
- CRLN has received no industry sponsorship, and no sponsor, CRO or vendor has funded,
  reviewed or influenced any published version to date.

**Rules.**

1. Members and reviewers disclose financial or professional interests in any organisation
   that would be materially affected by a proposed change, before deliberating on it.
2. A member with a disclosed interest in a specific change does not vote on that change.
3. Disclosures are published alongside the release they applied to.
4. SME reviewers and Board members are unpaid today. Any payment introduced later is for time
   only, at a flat rate, never contingent on the outcome of a review or vote, and is disclosed
   on the register.
5. Members disclose employment by, or contracts with, any sponsor, CRO or vendor before their
   first vote, and the disclosure is published with their name.

## 4. Proposing a change

Anyone may propose one. No account, affiliation or fee is required.

1. **Raise it** — open an issue at the framework's public repository, or email
   `standard@crln-learn.com`. State the competency or section affected, what is wrong, and
   the regulatory or evidential basis for the change.
2. **Acknowledgement** — within 10 working days, with a decision on whether it proceeds to
   review.
3. **Review** — SME review where the change affects competency content; custodian review for
   editorial, citation or structural changes.
4. **Decision** — accepted, accepted with modification, deferred, or declined, with reasons
   published in the change log.
5. **Release** — accepted changes appear in the next version, with the proposer credited
   unless they ask otherwise.

Corrections of fact — a mis-cited regulation, a renumbered section — are treated as urgent and
do not wait for a scheduled release. Version 1.1.3 was exactly this: 38 of 48 domains cited
ICH E6(R2) section numbers while labelled R3. The correction did not carry into releases 1.7.1 to
1.7.4 and was made again in 1.7.5.

## 5. Appeals

**Status: process defined, never yet invoked.**

If a proposal is declined and the proposer believes the decision was wrong:

1. Request review within 60 days, stating the grounds.
2. Once the Board exists, the appeal is heard by members who took no part in the original
   decision. Until then, the custodian obtains a fresh SME opinion from a reviewer not
   involved in the original decision and publishes both that opinion and the outcome.
3. The outcome is recorded in the change log whether or not the appeal succeeds.

An appeal has never been filed. When one is, this section will say so.

## 6. Versioning

Semantic, and applied to meaning rather than to word count:

| change | example | version |
|---|---|---|
| **Major** — competencies added or removed, scale changed, weights changed | a new domain | 2.0 |
| **Minor** — a competency's wording materially changes what is assessed | narrowing a behaviour | 1.2 |
| **Patch** — citations corrected, editorial fixes, companion artifacts | the R2 → R3 renumbering | 1.1.3 |

Published versions are immutable. A published version is never edited; a correction is a new
version. Each receives its own DOI.

**Citation.** Cite the **concept DOI** — [10.5281/zenodo.22049549](https://doi.org/10.5281/zenodo.22049549)
— to refer to the framework in general; it always resolves to the latest version. Cite a
version DOI to pin to a specific release. Note that
[10.5281/zenodo.22049550](https://doi.org/10.5281/zenodo.22049550) is **version 1.1**, not the
concept DOI; the change log labelled it as the concept DOI until 9 September 2026, and anyone
who followed that instruction has pinned a citation to v1.1 believing they cited the framework
generally.

## 7. Known gaps

Listed because a governance document that only describes strengths is marketing.

- **No independent board.** One person approves changes. §2 defines the Board; it is not
  constituted.
- **§6 of the standard overstates this.** The published text asserts a Board, a COI policy and
  an appeals process as though all three were operating. Two of the three were aspirational.
  The next release corrects that sentence to point here.
- **The custodian's commercial interest is structural**, not incidental, and is disclosed
  rather than resolved.
- **The regulatory crosswalk is partly provisional.** Of 200 jurisdictions mapped, 41 are
  confirmed against a named authority (checked 2026-11-22) and 159 fall back to the ICH baseline. Provisional
  entries are flagged as such wherever they are surfaced.
- **No adoption registry.** There is currently no published list of who has adopted the
  framework, so adoption cannot be independently verified.

## 8. Contact

`standard@crln-learn.com` — change proposals, appeals, conflict disclosures, and offers to
serve on the Board. Board expressions of interest are genuinely welcome; the composition in §2
is the specification being recruited against.

---

*© 2026 Clinical Research Learning Network. This governance document is licensed CC BY 4.0,
the same as the framework it governs.*
