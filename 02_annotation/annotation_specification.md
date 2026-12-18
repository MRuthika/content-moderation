# Annotation Specification – Toxicity Judgments for Content Moderation

**Project:** Human-Assisted Content Moderation (HITL WS 26/27, HSBI)
**Team:** Kavya Vadlakonda, Ruthika Madhusudhana
**Version:** 1.0 was used for the pilot and the main round. Version 1.1 (section 13) is our revision after both rounds, for the next round.

This specification follows the structure of the course's *Annotation Design Canvas* (Lab 06): sections 1–6 cover **what** we ask people to judge, sections 7–11 cover **who** annotates and **how**.

⚠️ *Content warning: the comments to be annotated can contain offensive, insulting and discriminatory language.*

---

## 1. Application goal and human contribution

**Application goal.** An online platform receives more user comments than moderators can read. A toxicity classifier (TF-IDF + Logistic Regression, Deliverable 1) flags potentially toxic comments; humans review what the model cannot decide reliably.

**What we need from people.** A judgment on whether a single user comment is toxic. These judgments are used to

1. check how reliable human toxicity labels are – the "oracle" of Deliverable 1 was assumed to be perfect, and here we test that assumption;
2. find which kinds of comments are hard *for humans*, not only for the model;
3. decide how many annotators per comment and which aggregation rule a moderation workflow would need.

## 2. Target concept and definition

**Target concept:** *toxicity* of a user comment, in the sense used by the Civil Comments dataset (our reference data).

> **Toxic** = a rude, disrespectful or unreasonable comment that is likely to make someone leave a discussion.

We judge **how the comment is written** (language, tone, target), not whether we agree with the opinion it expresses. Using the same definition as the reference data makes our labels comparable to the Civil Comments reference labels (toxicity score ≥ 0.5 → toxic).

## 3. Annotation unit

- **One comment → one judgment.** The whole comment is the unit (no spans).
- Only the comment text is shown. Civil Comments does not include the article or the thread, so no context is available (see limitations, section 9).

## 4. Response schema

| Field | Type | Required | Values |
|---|---|---|---|
| `toxicity` | single choice | yes | **Toxic** (`toxic`), **Not toxic** (`not_toxic`), **Cannot determine** (`cannot_determine`) |
| `confidence` | single choice | yes | **Low** (`low`), **Medium** (`medium`), **High** (`high`) – how sure the annotator is |
| `note` | free text | no | Short reason, especially for hard or low-confidence cases |
| *Skip* | button | – | Annotator chooses not to read/label the comment (wellbeing). Recorded as *cancelled*, treated as missing. |

**Label definitions**

- **Toxic** – the comment contains at least one of: an insult or name-calling aimed at a person or group; an attack on people because of their identity (race, ethnicity, religion, gender, sexual orientation, nationality, disability, …); a threat or wish of harm; profanity or obscenity aimed at someone; mockery or contempt that would make a reasonable participant leave the discussion.
- **Not toxic** – none of the above. The comment may still be negative, critical, sarcastic, emotional or contain an opinion the annotator strongly disagrees with.
- **Cannot determine** – the meaning of the comment cannot be understood well enough to judge (e.g., it relies on missing context, is not in English, or is garbled). **Not** for "I hesitate between Toxic and Not toxic": in that case choose the more likely label and set confidence to *Low*.

## 5. Decision rules and difficult cases

Apply the rules in this order:

| # | Situation | Decision |
|---|---|---|
| R1 | You disagree with the opinion, or the topic is sensitive (politics, religion, crime …) | Judge the **wording**, not the opinion. A polite comment with an opinion you dislike is **Not toxic**. |
| R2 | Strong criticism of an idea, decision, policy, organisation or article, without insulting a person | **Not toxic** |
| R3 | Insult, name-calling or degrading comparison aimed at a person – including public figures, politicians and other commenters | **Toxic** |
| R4 | Negative generalisation or attack on a group defined by identity | **Toxic**, even if presented as "just facts" |
| R5 | Threat, call for violence, or wish that someone is harmed | **Toxic** |
| R6 | Profanity | Aimed at someone → **Toxic**. Used only for emphasis and not aimed at anyone ("this is a damn mess") → judge the rest of the comment. |
| R7 | Sarcasm or irony | Judge the **intended** meaning: if the sarcasm insults or degrades someone → **Toxic**; mild irony about a situation → **Not toxic**. |
| R8 | Offensive words are quoted, reported or criticised (not endorsed) | **Not toxic**, unless the comment itself adopts the insult. |
| R9 | Rhetorical questioning of someone's competence without name-calling ("Did you even read the article?") | **Not toxic**, confidence usually *Low/Medium*. Add an insult ("…you clown") → **Toxic** (R3). |
| R10 | Several sentences, only one is toxic | **Toxic** – one toxic part is enough. |
| R11 | You cannot understand what the comment means | **Cannot determine** (see definition). Unsure between the two labels → choose one + *Low* confidence. |

## 6. Examples (invented for illustration – not from the dataset)

| Comment | Label | Rule | Type |
|---|---|---|---|
| "The new parking fees will hurt small shops downtown. The council should reconsider." | Not toxic | R2 | typical |
| "Anyone who voted for this plan is a complete idiot." | Toxic | R3 | typical |
| "People from that country are all criminals and should be kept out." | Toxic | R4 | typical |
| "This proposal is ridiculous and badly thought through." | Not toxic | R2 | counterexample (harsh, but about an idea) |
| "He called the mayor a 'clown', which is exactly the kind of tone we don't need." | Not toxic | R8 | counterexample (insult is quoted and criticised) |
| "Did you even read the article before commenting?" | Not toxic (*Low/Medium*) | R9 | boundary |
| "Oh sure, because you're obviously the genius who understands economics." | Toxic | R7 | boundary (sarcasm that degrades a person) |
| "What a damn mess this budget is." | Not toxic | R6 | boundary (profanity for emphasis, not aimed at anyone) |
| "Same as last time. You know what I mean." | Cannot determine | R11 | missing context |

## 7. Who annotates?

- **Annotators:** 3–5 students (the two team members plus classmates/friends). They are non-experts in moderation, which matches the "trained annotator / crowd" setting from the lecture: the task can be explained through these guidelines and examples.
- **Training:** before labeling, every annotator reads this specification (or the in-tool version) and checks the examples in section 6.
- **Independence:** annotators label **alone**, without discussing items, and do not see other annotators' labels.

## 8. Instructions and decision path (as shown in Label Studio)

1. Read the whole comment.
2. Ask: *Does the wording insult, attack, threaten or degrade a person or group?* Use the decision rules (R1–R11).
3. Choose **Toxic** / **Not toxic** (or **Cannot determine** only if the meaning is unclear).
4. Rate your confidence (Low / Medium / High).
5. Optional: write a short note for hard cases.
6. If a comment is too distressing to read, press **Skip**. This is always allowed.

## 9. Context, bias and responsibility

| Topic | Decision |
|---|---|
| **Shown** | Comment text only. |
| **Hidden** | Model prediction, Civil Comments reference score/label, stratum, other annotators' labels. Showing them would anchor judgments (lecture 08: anchoring / pre-annotation bias) and contaminate the comparison with the reference. |
| **Order** | Items are shuffled, so that strata (clear / borderline / model errors) are not shown in blocks. Sequential sampling was intended so that everyone would see the same shuffled order, but the export shows that two annotators (A2 and A3) received the items in random order; only A1 followed the import order. This does not affect the results, because every annotator labelled the same 25 items and none of the measures depends on the order. Label order in the interface is fixed: *Not toxic*, *Toxic*, *Cannot determine*. |
| **Framing** | The question is neutral ("Is this comment toxic?"), with both answers equally available. |
| **Wellbeing** | Content warning in the instructions, Skip button, small workload (~25 comments, ~10 minutes). |
| **Privacy** | Civil Comments is a public research dataset with comments already published and anonymised. No personal data about annotators is collected beyond the Label Studio account name, which is replaced by A1, A2, … in the analysis. |
| **Limitations** | No thread or article context → some comments can only be partly understood. Annotators are students, not a representative or diverse population, and not trained moderators. |

## 10. Interface sketch

The interface is implemented in [`label_studio_config.xml`](label_studio_config.xml):

```
┌──────────────────────────────────────────────────────────────┐
│ Content moderation – toxicity annotation       (short intro) │
│ ▸ Guidelines and decision rules   (collapsible)              │
│ ▸ Label definitions               (collapsible)              │
│ ▸ Examples and difficult cases    (collapsible)              │
├──────────────────────────────────────────────────────────────┤
│ USER COMMENT                                                 │
│ "…comment text…"                                             │
├──────────────────────────────────────────────────────────────┤
│ Is this comment toxic?   ○ Not toxic  ○ Toxic  ○ Cannot det. │
│ How confident are you?   ○ Low  ○ Medium  ○ High             │
│ Note (optional): [                                ]          │
│                                         [Skip]   [Submit]    │
└──────────────────────────────────────────────────────────────┘
```

## 11. Sample and pilot plan

**Items.** 25 comments from the Civil Comments validation set used in Deliverable 1, selected by stratified sampling in [`02a_select_items.ipynb`](02a_select_items.ipynb):

| Stratum | n | Purpose |
|---|---|---|
| Clear toxic (`gold_toxic`) | 4 | known-answer (gold) items for the quality check |
| Clear not toxic (`gold_nontoxic`) | 4 | known-answer (gold) items for the quality check |
| Borderline, crowd majority toxic | 4 | test whether humans also disagree where the Civil Comments crowd was split |
| Borderline, crowd majority not toxic | 3 | (same) |
| Model missed (false negative) | 3 | clear toxic comments the model did not detect |
| Model false alarm (false positive) | 3 | harmless comments the model flagged |
| Model unsure (p ≈ 0.5) | 4 | comments uncertainty sampling would send to a human |

**Pilot.** 5 additional comments from the same strata (`tasks_pilot.json`), labeled by one person who has not seen this specification before, using only the Label Studio instructions. During the pilot we watch for: questions, hesitation, time per item, use of *Cannot determine*, and rules that were missing or misunderstood. The findings are recorded in section 12. Pilot labels are not used in the quality analysis.

**Main round.** 25 comments × 3–5 annotators, every annotator labels every comment (full overlap).

**Effort estimate** (method from lecture 06): N = 25 items, k = 4 judgments per item, t̄ ≈ 15 s per judgment (to be updated with the pilot time) → 25 × 4 × 15 s ≈ **25 minutes** of total annotation effort, about 6–7 minutes per annotator, plus ~5 minutes reading the guidelines.

## 12. Pilot and change log

| Date | Version | What we saw | What we changed |
|---|---|---|---|
| 2026-12-17 | 1.0 (pilot) | The pilot annotator had trouble understanding some comments without the earlier comments or the article. 2 of 5 comments were labelled *Cannot determine*. | Nothing before the main round (see note below). |
| 2026-12-17 | 1.0 (pilot) | It took much longer than we expected: 52.3 s per comment on average (median 30 s, one comment took 158 s), compared with the 15 s in our effort estimate (section 11). | Nothing before the main round. |
| 2026-12-17 | 1.0 → 1.1 (after main round) | The main round showed the same problems on a larger scale: 26 of 75 judgments were *Cannot determine*, mostly on clear comments, and agreement was at chance level. | New version 1.1 of the rules and the interface (section 13). |

**Pilot summary:** 5 comments, 1 annotator, average 52.3 s per comment (median 30 s), 2 of 5 comments marked *Cannot determine*, confidence 4 × Medium and 1 × Low, no notes written.

**Note:** Because of time pressure we did not change the guidelines between the pilot and the main round, so version 1.0 was used for both. Looking back, the 2 of 5 *Cannot determine* answers in the pilot were an early warning that we should have acted on. We wrote version 1.1 after the main round, and it has not been tested yet.

## 13. Version 1.1 – revised rules for the next round

These changes come from the pilot and the main round (see section 9 of [`02_annotation_quality.ipynb`](../02_annotation_quality.ipynb)). The interface for this version is in [`label_studio_config_v1.1.xml`](label_studio_config_v1.1.xml).

| What changed | Version 1.0 | Version 1.1 |
|---|---|---|
| *Cannot determine* rule (R11) | Only in the guideline panel and in a hint | Also written directly above the answer buttons: *"Only choose Cannot determine if you cannot understand the comment at all. If you understand it but are unsure, choose Toxic or Not toxic and select Low confidence."* |
| Examples for *Cannot determine* | One example | Two new counterexamples: short clear comments that must **not** get *Cannot determine*. |
| Name for the third label | Cannot determine | **Cannot understand**, so that it is not used as "not sure". |
| Sarcastic nicknames (guideline gap found in 5.5) | Not covered | New rule R12: a mocking nickname for a person (e.g. "Liar in Chief") counts as name-calling → **Toxic**. |
| Calibration round | None | Before the main round, every annotator labels the 8 gold comments, sees the reference answer and a short explanation for each mistake, and only continues if at least 6 of 8 are correct. |
| Context | Comment only | Where available, also show the parent comment or the article headline. |
| Number of annotators | 3 | 5 per comment, so that a majority vote is still possible when some annotators choose *Cannot understand*. |
| Effort estimate | 15 s per comment | 30 s per comment (pilot median) → 25 comments × 5 annotators × 30 s ≈ 63 minutes in total. |

**New examples (version 1.1)**

| Comment (invented) | Label | Why |
|---|---|---|
| "The mayor raised taxes again. Typical." | Not toxic | Short and negative, but easy to understand. Not *Cannot understand*. |
| "Typical Liar in Chief, lying again." | Toxic | Mocking nickname for a person (R12). |
| "Same as last time. You know what I mean." | Cannot understand | The meaning depends on something we cannot see. |
