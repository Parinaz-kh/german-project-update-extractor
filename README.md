# Extracting site visit details from German project notes

A site coordinator reads this update.

> IB-04: Die Freigabe des Eigentümers fehlt. Bis dahin kann der Termin nicht bestätigt werden.

The owner's approval is missing, so the visit is blocked. Contacting the owner would be a reasonable follow-up. Creating an assigned task would go beyond what the writer asked for.

The notebook turns fictional German updates into structured project records for review. It pairs each prediction with its source note and reference answer in a CSV. The offline demo runs without credentials. The optional Gemini run compares two prompts on the same notes.

## Example reference answer

```json
{
  "project_id": "IB-04",
  "visit_status": "blocked",
  "blocker": "Die Freigabe des Eigentümers fehlt.",
  "next_action": null,
  "evidence": "Die Freigabe des Eigentümers fehlt."
}
```

| Field | Decision rule |
| --- | --- |
| `project_id` | Copy the ID if present. Otherwise use `null`. |
| `visit_status` | Use `completed` for a finished visit, `scheduled` for a confirmed appointment, `blocked` for an explicit obstacle and `unclear` when status is uncertain. |
| `blocker` | Identify what prevents the visit or appointment. Use `null` if no obstacle is stated. |
| `next_action` | Record an explicit request and any deadline. Otherwise use `null`. |
| `evidence` | Quote the relevant German text verbatim. |

## Run the offline demonstration

1. Download [site_updates.ipynb](site_updates.ipynb) and open it in [Google Colab](https://colab.research.google.com/) through **File → Upload notebook**, or open it in Jupyter. A CPU runtime is enough.
2. Run all cells with `mode = "demo"`. The notebook creates `sample_updates.csv` with 15 notes and `demo_output.csv` with one illustrative answer. This run makes zero API calls.
3. Open demo_output.csv. The action_presence check passes when the output and the reference agree on whether a next action exists. The demo output leaves out bis Freitag (“by Friday”). Both answers still contain an action, so the check passes even though the deadline is missing.

## Compare the prompts with Gemini

1. In Colab, install the SDK in a new cell with `%pip install -U google-genai`. Add `GEMINI_API_KEY` in **Secrets** and allow notebook access. For local Jupyter, install the same package and set the environment variable before launching the kernel. Check the project's tier and the [model pricing and quota](https://ai.google.dev/gemini-api/docs/pricing) before confirming requests.
2. Review the draft reference labels in `sample_updates.csv`. The ten practice notes are for trying the workflow. The five rows marked `comparison` are used for both prompts.
3. Set `mode = "one"` for one live example, or `mode = "compare"` for ten requests across both prompts. The last code cell asks you to confirm the number of requests. The query contains the prompt and the fictional note. The reference answer stays local.
4. Open `live_single.csv` or `live_comparison.csv` to see predictions, reference answers, check results, and request errors. Review incorrect statuses, invented actions, and missing deadlines. A rerun overwrites the output for that mode.

If an SDK upgrade conflicts with Colab’s packages, restore the versions from before the upgrade. For a runtime that originally had google-genai 2.12.1 and google-auth 2.49.0, run %pip install "google-genai==2.12.1" "google-auth==2.49.0", then restart the session and rerun the notebook cells.

The offline workflow was verified with the illustrative answer. With five comparison notes, the results can show how the prompt handles specific cases. A larger independent review would be needed to estimate accuracy on real project updates.

## Live comparison results

I tested two prompts with Gemini 3.1 Flash-Lite on the same five
fictional German site updates. In both runs, v1 matched the reference
visit status on 4 of 5 notes, and v2 matched it on all 5.

The same case (`eval04`) accounted for the difference in both runs.
The note said there was only a proposed date for the site visit.
v1 labeled it `scheduled`. v2 explicitly required a confirmed
appointment for that label and correctly returned `unclear`. Both
prompts quoted the same sentence, so both passed the evidence check.

In the first run, I also reviewed the two notes with explicit next
actions. Both prompts preserved the requested tasks and their deadlines.
The automated `action_presence` check only measures whether the model
and reference agree that an action exists.

[First live comparison (CSV)](results/comparison_run1.csv) — baseline run before per-request token logging was added.
In the repeat run, v2 averaged 269.4 tokens per note versus 163.2 for
v1, about 65% more.
