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

I tested both prompts on the same five fictional German project notes.
Both returned valid structured responses for all five. v1 matched the
reference visit status in 4 of 5 cases, and v2 matched it in 5 of 5.

In case `eval04`, the note mentioned only a proposed date for the site
visit. v1 labeled it `scheduled`. v2 labeled it `unclear`, which matched
the reference. Both quoted the same sentence verbatim, so the quote
check passed even when the status was wrong.

I also reviewed the two notes with explicit next actions. Both prompts
preserved the requested tasks and their deadlines. This comparison
covers five fictional notes. A larger test set would show whether the
status improvement holds across more examples.

[First live comparison (CSV)](results/comparison_run1.csv) — baseline run before per-request token logging was added.
