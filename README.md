# Human-Assisted Content Moderation (HITL Project)

Semester project for **Human-in-the-Loop Machine Learning (WS 26/27)**, Hochschule Bielefeld.

Online platforms receive more user comments than human moderators can review. A machine-learning model can flag potentially toxic comments, but difficult cases are often ambiguous, context-dependent, or judged differently by different people.

In this project we study how a toxicity classifier and human moderators can be combined effectively. The first deliverable focuses on **Active Learning**: *which comments should humans label so that the model learns with the least annotation effort?* In the second deliverable, real people label the comments instead of a simulated "perfect" annotator: *how reliable are human toxicity labels, where do people disagree, and how should several labels be combined?*

## Team

- Kavya Vadlakonda
- Ruthika Madhusudhana

## Deliverables

| Deliverable | Topic | Main notebook |
|---|---|---|
| 1 | Active Learning | [01_active_learning.ipynb](01_active_learning.ipynb) |
| 2 | Human Annotation and Quality Evaluation | [02_annotation_quality.ipynb](02_annotation_quality.ipynb) |

## Deliverable 1 – Active Learning

### Experimental setup

| Item | Setting |
|---|---|
| Dataset | Civil Comments (English) – 25,000 train / 5,000 validation / 5,000 test comments, sampled from the original partitions (seed 42) |
| Label | toxic = toxicity score ≥ 0.5 (~8% toxic) |
| Model | TF-IDF (1–2-grams, 20,000 features, sublinear tf) + Logistic Regression (`class_weight="balanced"`), as in the course baseline |
| Initial labeled set | 200 comments, stratified by label |
| Batch size / budget | 50 labels per round, 1,000 additional labels (20 rounds) |
| Repetitions | 5 seeds (42–46), each with a different initial labeled set |
| Evaluation | Validation macro-F1 (main metric) and toxic-class recall |
| Oracle | Reference labels, revealed only after a comment is selected (simulated annotation) |

### Acquisition strategies

- **Random sampling** – baseline for comparison
- **Uncertainty sampling** – least confidence (in binary classification, least confidence, margin and entropy give the same ranking)
- **Diversity sampling** – greedy farthest-first selection in TF-IDF space
- **Representative sampling** – relative representativeness (similar to the unlabeled pool, dissimilar to the labeled set)

### Main results (after 1,200 labels, mean ± std over 5 seeds)

| Strategy | Macro-F1 | Toxic recall | Toxic share in labeled set |
|---|---|---|---|
| **Uncertainty** | **0.641 ± 0.014** | **0.197** | **42.3%** |
| Diversity | 0.519 ± 0.008 | 0.041 | 6.3% |
| Representative | 0.518 ± 0.005 | 0.042 | 7.4% |
| Random | 0.512 ± 0.013 | 0.035 | 7.6% |

Reference: full training data (25,000 labels) = 0.707 macro-F1; majority baseline = 0.480.

**Key finding:** Uncertainty sampling clearly outperforms random sampling in all repetitions, reaching ~91% of the full-data performance with ~5% of the labels. It selects borderline comments, which are far more often toxic, and thereby re-balances the strongly imbalanced training data. Diversity and representative sampling (based on TF-IDF similarity) give no meaningful benefit over random sampling.

The full discussion and limitations are in the notebook.

## Deliverable 2 – Human Annotation and Quality Evaluation

In Deliverable 1, the Civil Comments labels were treated as always correct. In this deliverable we checked what happens when real people label the comments. We designed a labelling task in Label Studio, tested it in a small pilot, had 3 people label the same 25 comments, and then measured how good and how consistent their labels were.

### Files

| What | File |
|---|---|
| **Annotation specification** (task, labels, rules, examples, pilot log, revised version 1.1) | [02_annotation/annotation_specification.md](02_annotation/annotation_specification.md) |
| **Label Studio interface** (version 1.0, used for labelling) | [02_annotation/label_studio_config.xml](02_annotation/label_studio_config.xml) |
| Label Studio interface, revised version 1.1 (for a next round) | [02_annotation/label_studio_config_v1.1.xml](02_annotation/label_studio_config_v1.1.xml) |
| How we set up Label Studio, the pilot and the export | [02_annotation/label_studio_setup.md](02_annotation/label_studio_setup.md) |
| Notebook that selects the 25 + 5 comments | [02_annotation/02a_select_items.ipynb](02_annotation/02a_select_items.ipynb) |
| **Collected annotations** (Label Studio export) | [02_annotation/data/annotations_main.json](02_annotation/data/annotations_main.json) |
| Pilot annotations | [02_annotation/data/pilot_export.json](02_annotation/data/pilot_export.json) |
| Reference labels (not shown to annotators) | [02_annotation/data/items_reference.csv](02_annotation/data/items_reference.csv) |
| **Quality evaluation notebook** | [02_annotation_quality.ipynb](02_annotation_quality.ipynb) |
| Combined labels per comment (notebook output) | [02_annotation/data/aggregated_labels.csv](02_annotation/data/aggregated_labels.csv) |

### What we did

| Step | Details |
|---|---|
| Comments | 25 comments from the same validation set as Deliverable 1, chosen on purpose from different groups: 8 clear cases, 7 borderline cases, 6 comments the model got wrong and 4 comments the model was unsure about. 5 more comments for the pilot. |
| Question | "Is this comment toxic?" → *Toxic / Not toxic / Cannot determine*, plus confidence (Low / Medium / High) and an optional note |
| Annotators | 3 people (one of them is a team member). Everyone labelled all 25 comments on their own. |
| Tool | Label Studio (Community Edition), running locally |
| Reference | Civil Comments toxicity score ≥ 0.5, the same as in Deliverable 1 |
| Agreement | Raw pairwise agreement, Cohen's κ for each pair, Krippendorff's α |
| Quality checks | 8 clear "gold" comments with a known answer (pass = at least 75% correct), and a check for answers faster than 3 seconds |
| Combining labels | Majority vote, majority vote of annotators who passed the gold check, weighted vote, and the share of toxic votes (soft label) |

### Results

| Measure | Value |
|---|---|
| Annotators / labels | 3 / 75 (49 Toxic or Not toxic, 26 *Cannot determine*, 0 skipped) |
| Accuracy compared with the reference | 0.612 |
| Krippendorff's α | −0.091 |
| Average Cohen's κ between pairs | −0.167 |
| Comments with disagreement | 12 of 18 (only comments with at least 2 Toxic/Not toxic labels can be compared) |
| Majority vote accuracy | 0.684 (19 decided comments, 6 ties) |
| Annotators who passed the gold check | 1 of 3 |
| Match with the Civil Comments scores (Spearman ρ) | 0.157 |

**Main finding:** Our result is negative. The three annotators agreed with each other no more than chance would (α = −0.091), so these labels are not reliable enough to use. The annotators had very different ideas of what is toxic: one called 21% of comments toxic, one 44% and one 74%. *Cannot determine* was chosen for 26 of 75 labels, although most of those comments were easy to understand. Only 1 of 3 annotators passed the gold check, and "high confidence" did not mean the label was right.

**What we learned:** The pilot already showed the problem with *Cannot determine* (2 of 5 comments), but we did not change the guidelines before the main round. For a next round we wrote version 1.1 of the guidelines (section 13 of the specification): a clearer *Cannot determine* rule shown right next to the answer buttons, new examples, a practice round with feedback on the gold comments, 5 annotators instead of 3, and more context for each comment. All details are in section 9 of the notebook.

## How to run

### Deliverable 2

1. **Select the comments**: run [02_annotation/02a_select_items.ipynb](02_annotation/02a_select_items.ipynb) on Kaggle (Internet on, *Run All*) or in local Jupyter. It needs internet to download the dataset and takes a few minutes. It writes `tasks_main.json`, `tasks_pilot.json` and `items_reference.csv`; put them in `02_annotation/data/`.
2. **Label**: follow [02_annotation/label_studio_setup.md](02_annotation/label_studio_setup.md) (pilot project, main project, export as JSON to `02_annotation/data/annotations_main.json`).
3. **Analyse**: the quality notebook needs no internet and no GPU:

   ```bash
   pip install -r requirements.txt jupyter
   jupyter notebook 02_annotation_quality.ipynb      # run from the repository root
   ```

### Deliverable 1 – Option A – Kaggle (used for our experiments)

1. Create a new notebook on [Kaggle](https://www.kaggle.com) and import `01_active_learning.ipynb` (**File → Import Notebook**).
2. In the session settings, switch **Internet** to **On** (required to download the dataset; Kaggle may ask for phone verification).
3. Click **Run All**. The full notebook runs in about 5–10 minutes on CPU; no GPU is needed.

### Deliverable 1 – Option B – Local Jupyter

Requires Python 3.9 or newer.

```bash
git clone https://github.com/vadlakondakavya/content-moderation.git
cd content-moderation
pip install -r requirements.txt
jupyter notebook 01_active_learning.ipynb
```

### Deliverable 1 – Option C – Course cluster without internet access

Download the dataset first with the course script from the [course repository](https://github.com/mbaezpy/hsbi-hitl-2026):

```bash
python scripts/download_dataset.py "google/civil_comments" "data/google_civil_comments"
```

Then, in the first code cell of the notebook, replace `load_dataset("google/civil_comments")` with `load_from_disk("<path>/data/google_civil_comments")` (import `load_from_disk` from `datasets`).

## Dataset

The notebooks download the dataset automatically from Hugging Face: [`google/civil_comments`](https://huggingface.co/datasets/google/civil_comments). For Deliverable 2, the 30 selected comments, their reference scores and our annotations are stored in `02_annotation/data/`.

⚠️ *Content warning: the dataset contains offensive and discriminatory language.*

## References

- Course materials: [mbaezpy/hsbi-hitl-2026](https://github.com/mbaezpy/hsbi-hitl-2026) – project baseline, Labs 03–05 (Active Learning) and Labs 06–07 (Annotation)
- Borkan et al. (2019). *Nuanced Metrics for Measuring Unintended Bias with Real Data for Text Classification.* (Civil Comments dataset)
- Mathew et al. (2021). *HateXplain: A Benchmark Dataset for Explainable Hate Speech Detection.*
- Bai et al. (2018). *RuG at GermEval: Detecting Offensive Speech in German Social Media.*
- Krippendorff, K. (2011). *Computing Krippendorff's Alpha-Reliability.* University of Pennsylvania.
- Snow, R., O'Connor, B., Jurafsky, D., & Ng, A. (2008). *Cheap and Fast – But is it Good? Evaluating Non-Expert Annotations for Natural Language Tasks.* EMNLP.
- Keller et al. *HOCON34k: A Corpus of Hate Speech in Online Comments from German Newspapers.*
