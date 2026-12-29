# Private session records

Resolve the learning home from `LANGUAGE_LEARNING_HOME` or use `~/.local/share/language-learning`. Read relevant earlier sessions for this learner. Keep the source recordings in place. Store the review outside every checkout, with owner-only permissions where supported.

```text
<learning-home>/english-shadowing/default/sessions/<sessionId>/
  session.json
  artifacts/
    review.html
    review.mp4
    timeline.json
```

Use a fresh session directory per recording. A local timestamp with UTC offset such as `2030-04-12T190000+0800` works well. Append a suffix on collision. Preserve older sessions and name revised exports separately. Artifact names are flexible. Only create requested outputs. Keep actual recordings, transcripts, timestamps, notes, progress tables and rendered examples out of Git, PRs and CI.

## Session format, version 1

This synthetic example shows the fields needed to compare the same line again. All offsets are seconds from the beginning of the corresponding source. Use short local source names. Store the time of recording with its offset.

```json
{
  "schemaVersion": 1,
  "sessionId": "2030-04-12T190000+0800",
  "recordedAt": "2030-04-12T19:00:00+08:00",
  "materialId": "practice-trains-v1",
  "sources": { "reference": "model.wav", "learner": "attempts.wav" },
  "method": "manual-listening-v1",
  "anchors": [
    {
      "id": "early-train",
      "speaker": "A",
      "target": "We caught the early train.",
      "reference": { "start": 2.1, "end": 3.7 },
      "takes": [
        {
          "take": 1,
          "condition": "shadowed",
          "start": 8.2,
          "end": 10.1,
          "restarts": 0,
          "note": "The fall on train matches.",
          "findings": [
            {
              "priority": "P1",
              "focus": "rhythm",
              "evidence": "The pause after ‘the’ breaks the phrase and distracts from the contrast on ‘early’."
            }
          ]
        }
      ],
      "drill": "Read the early train as a single phrase.",
      "check": "Can the listener hear early stand out without a pause after the?"
    }
  ]
}
```

Keep `materialId` and each phrase's `id` stable across retakes. Each anchor represents a selected span with ordered takes. Include the reference when available. Use `cold` for reading before hearing the model that day, `shadowed` for imitation after playback and `isolated` for sound drills. Record additional hints or edits in the note. Omit unmeasured values.

Each take can include `findings` with the P0–P4 priority, focus and audible evidence for each correction. Describe matched features in `note`. Older records without priorities remain valid. Compare the underlying behavior across takes and avoid averaging priority labels into a score.

Optional anchor fields `observation`, `referenceMetrics` and `landmarksSec` can preserve a judgment, a measurement and its boundaries. The session's optional `review` groups anchor IDs by `priorities`, `polish`, `keep` and `retest`.

## Compare a retake

1. Read the prior `review.retest` selection or choose a few comparable spans. Record a cold attempt before the model, then two practiced takes. Keep the order. Count only actual recordings.
2. Match by material, anchor, speaker, text, playback speed, prompting and word boundaries. Use the first audible onset through the final release including internal hesitations. Compare like takes across days and show same-session changes separately.
3. Report `end - start` for each span. For a pause, keep the end of the preceding word and the onset of the next. For a pitch comparison, use reliable voiced intervals and compare the direction and size of the change within each speaker. Save any extra method details with the measurements.
4. Revisit the earlier flow cues first. Did the pause move to a meaningful boundary? Is the contrast easier to hear? Check for repairs or lost words before interpreting shorter timing. Explain uncertain or unmatched passages. A single session establishes a baseline. Avoid converting speed, pitch or transcription accuracy into an accent score.
