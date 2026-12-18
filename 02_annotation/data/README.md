# Annotation data

| File | Made by | What it contains |
|---|---|---|
| `tasks_pilot.json` | [`../02a_select_items.ipynb`](../02a_select_items.ipynb) | The 5 pilot comments, in the format Label Studio imports (`example_id`, `text`) |
| `tasks_main.json` | [`../02a_select_items.ipynb`](../02a_select_items.ipynb) | The 25 main comments, same format |
| `items_reference.csv` | [`../02a_select_items.ipynb`](../02a_select_items.ipynb) | The reference for all 30 comments: Civil Comments toxicity score, reference label (score ≥ 0.5), group, gold flag and the model's prediction. Annotators never saw this file. |
| `pilot_export.json` | Label Studio export (pilot project) | The pilot labels (1 annotator, 5 comments) |
| `annotations_main.json` | Label Studio export (main project, full JSON) | All labels from the main round (3 annotators × 25 comments) |
| `aggregated_labels.csv` | [`../../02_annotation_quality.ipynb`](../../02_annotation_quality.ipynb) | One row per comment with the majority vote, the other combined labels and the share of toxic votes |

Annotators only appear as numeric Label Studio user IDs. In the notebook they are called A1, A2 and A3.

⚠️ *Content warning: the comments contain offensive language (Civil Comments dataset).*
