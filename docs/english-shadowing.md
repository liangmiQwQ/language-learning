# English shadowing reviews

## Listen first

Use the supplied reference and identify the speaker for each line. When the learner only wants audio reviewed, select the audio stream locally and leave screen recordings out of the review. Use the start of each supplied file as its own time zero. Check for repeated intros, overlapping playback, recording gaps and changes of speed before aligning lines.

Listen to the reference and each take at normal speed, then replay short passages to check a suspected difference. A transcript can locate a word. Verify it by ear before labeling a sound or an omission. Mark uncertainty where playback, noise or microphone processing gets in the way.

Deliver the analysis before editing, archiving or opening a PR. Lead with two or three recurring differences, give one small refinement for each of a few strong lines, and pick a few successes the learner can hear for themselves. Quote just the relevant words, give both timestamps, describe a concrete movement or timing change, and say what to listen for on the retake.

| Listen for | Evidence to keep with the private session |
| --- | --- |
| Word identity and articulation | Repeated substitutions, missing syllables, vowels, consonants and endings. Check the same sound in a second context. |
| Accent and phrasing | Prominent syllables, contrastive stress, pitch direction, weak forms, linking and the placement of breaths. Match each speaker's relative changes within a line. |
| Fluency | Same-span duration, phrase-internal hesitation, restarts and repairs. Exclude waiting for playback, keyboard gaps and clipped or overlapping examples. |
| Strengths and retention | A specific matched feature, the change between takes, and whether it survives on another day. Separate timing measurements from listening judgments. |

## Keep records local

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

### Session format, version 1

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
          "note": "The fall on train matches. The article takes a full beat."
        }
      ],
      "drill": "Read the early train as a single phrase.",
      "check": "Can the listener hear early stand out without a pause after the?"
    }
  ]
}
```

Keep `materialId` and each phrase's `id` stable across retakes. Each anchor represents a selected span with one reference and ordered takes. Use `cold` for reading before hearing the model that day and `shadowed` for imitation after playback. Record additional hints or edits in the note. Omit unmeasured values. Optional `observation`, `referenceMetrics` and `landmarksSec` can preserve a judgment, a measurement and its boundaries. The session's optional `review` groups anchor IDs by `priorities`, `polish`, `keep` and `retest`.

### Compare a retake

1. Read the prior `review.retest` selection or choose a few comparable spans. Record a cold attempt before the model, then two practiced takes. Keep the order. Count only actual recordings.
2. Match by material, anchor, speaker, text, playback speed, prompting and word boundaries. Use the first audible onset through the final release including internal hesitations. Compare like takes across days and show same-session changes separately.
3. Report `end - start` for each span. For a pause, keep the end of the preceding word and the onset of the next. For a pitch comparison, use reliable voiced intervals and compare the direction and size of the change within each speaker. Save any extra method details with the measurements.
4. Recheck word identity, endings, stress and repairs before interpreting shorter timing. Explain uncertain or unmatched passages. A single session establishes a baseline. Avoid converting speed, pitch or transcription accuracy into an accent score.

## Cut a review that is easy to follow

- Start with a useful contrast. Use the reference first, then the learner's corresponding takes in order. Keep each phrase intact at real speed, balance levels with clip gain and leave about 0.45 seconds between examples. Keep speech clear of music, screen content and notifications.
- Use a 16:9, 1920 × 1080, 30 fps H.264 export with 48 kHz AAC. Aim for about 60–100 seconds. Give each comparison one audible point, a short cue in the learner's language and one or two lines of target text. Use chapter markers for replay.
- Set dark ink `#162647` on ice `#F3F6FC`. Use Georgia or a similar serif for English, and a legible local sans such as PingFang SC for coaching. Leave roughly 6% side margins. Use a yellow `#FFE291` underline on the target syllable or word. Keep the coaching cue at the bottom.
- Put the blue reference `#214FCC` above the green learner `#087668`. Label each row with speaker or take, original file time and duration. Share a time scale and left edge across actual waveforms for that phrase. Show a moving playhead. Use text as well as color to identify the active voice.
- Close with an audible success and a short guided replay. Leave a visible countdown long enough to say each line. For later reviews, label the dates and choose comparable takes. A private edit list can keep source offsets, output frames, focus intervals and cues for the next cut.
- Decode the final file, check timing against the source audio and inspect the rendered graphics at small size. Verify any offline player can play each example without network access.
