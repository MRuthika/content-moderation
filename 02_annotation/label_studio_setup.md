# Label Studio Setup and Annotation Procedure

How we implemented the annotation task in Label Studio (Community Edition), ran the pilot, collected the main annotations and exported them. The steps are written so that the procedure can be reproduced.

Files used:

| File | Purpose |
|---|---|
| [`label_studio_config.xml`](label_studio_config.xml) | Labeling interface (paste into *Settings → Labeling Interface → Code*) |
| `data/tasks_pilot.json` | 5 pilot comments (created by [`02a_select_items.ipynb`](02a_select_items.ipynb)) |
| `data/tasks_main.json` | 25 main comments |
| `data/items_reference.csv` | Hidden reference labels – **never import this into Label Studio** |

---

## 0. Get a Label Studio instance

**Option A – course instance.** Use the Label Studio URL from Lab 06. Accounts belong to that instance, and every annotator registers there.

**Option B – local instance** (if the course instance is not available):

```bash
pip install label-studio
label-studio start            # opens http://localhost:8080
```

With a local instance, annotators can label on the same computer one after another: log out → *Sign up* with their own account → label → log out. Every annotator **must use their own account**, otherwise the export cannot tell annotators apart.

> Community Edition: all registered users can see all projects on an instance. Our data is a public research dataset, so this is acceptable here.

## 1. Pilot project

1. **Create Project** → name: `Content moderation – toxicity (PILOT)`.
2. **Data Import** → upload `data/tasks_pilot.json`.
3. **Labeling Setup** → *Custom template* / **Code** → paste the contents of `label_studio_config.xml` → **Save**.
   The preview should show the comment, the *Toxic / Not toxic / Cannot determine* choice, the confidence choice and the note field.
4. **Settings → Annotation → Labeling Instructions** → paste the text below and tick **Show before labeling**:

   ```html
   <h3>Content moderation – toxicity annotation</h3>
   <p>You will read short user comments from a news discussion platform and decide whether each one is <b>toxic</b>:
   rude, disrespectful or unreasonable in a way that would make someone leave the discussion.</p>
   <p>Judge the <b>wording</b>, not whether you agree with the opinion. Open the <i>Guidelines</i>, <i>Label definitions</i>
   and <i>Examples</i> panels above the comment whenever you are unsure.</p>
   <p>Please work on your own and do not discuss comments with others. It takes about 10 minutes.</p>
   <p><b>Content warning:</b> some comments contain offensive or discriminatory language. You may press <b>Skip</b> at any time.</p>
   ```

5. Ask **one person who has not seen the specification** to open the project and click **Label All Tasks**. Do not explain the task beyond the instructions. Watch and note: questions, hesitation, time per item, use of *Cannot determine*, rules that seem to be missing.
6. Afterwards ask them: *Which comments were hard? Was anything in the instructions unclear?*
7. **Export → JSON** → save as `data/pilot_export.json` (optional, for the record).
8. Update the guidelines and the XML if needed, and record every change in the **change log** (section 12) of [`annotation_specification.md`](annotation_specification.md).

## 2. Main project

1. **Create Project** → `Content moderation – toxicity (MAIN)` → import `data/tasks_main.json` → paste the (possibly revised) XML and instructions as in steps 3–4 above.
2. **Settings → Annotation → Task sampling: Sequential** so everyone sees the same (already shuffled) order. *What actually happened:* sequential sampling was intended, but the export shows that only A1 labelled the comments in import order (apart from one task submitted at the end); A2 and A3 received them in random order. This does not affect the results: every annotator labelled the same 25 comments, and none of the agreement or accuracy measures depends on the order.
3. **Allow several annotations per task.** By default a task counts as finished after one annotation, and the next annotator would not get it. Set *annotations per task* = number of annotators (e.g. 4) with the course script:

   ```bash
   git clone https://github.com/mbaezpy/hsbi-hitl-2026.git
   cd hsbi-hitl-2026
   pip install requests
   export LSTUDIO_URL=<your Label Studio URL, e.g. http://localhost:8080>
   export LSTUDIO_PT=<personal access token: Account & Settings → Personal Access Token>
   python scripts/configure_lstudio.py      # choose the MAIN project, set "Annotations per task" = 4
   ```

4. **Invite annotators:** main menu → **Organization → Add Members** → copy the invitation link and send it, or use the shared-computer procedure from Option B.
5. Each annotator: open the MAIN project → **Label All Tasks** → label all 25 comments.
   - Use *Label All Tasks* only. Do not open tasks from the Data Manager table, because other annotators' labels can be visible there.
   - Do not talk about the comments until everyone has finished.
6. Check completeness: in the Data Manager, the *Annotations* column should show the number of annotators for every task.

## 3. Export

1. MAIN project → **Export** → format **JSON** (the full JSON, *not* JSON-MIN – JSON-MIN drops the annotator IDs and timing).
2. Save the file as `02_annotation/data/annotations_main.json` in the repository.
3. Run [`../02_annotation_quality.ipynb`](../02_annotation_quality.ipynb).

In the analysis, annotator accounts are replaced by anonymous IDs (A1, A2, …). Do not commit names or e-mail addresses.

## 4. What to report in the ILIAS submission

- **Label Studio project URL:** the URL of the MAIN project if the instance is reachable by the lecturer (course instance). For a local instance write: *"local Label Studio instance (not publicly accessible); interface configuration, instructions and the full export are included in the repository"*.
