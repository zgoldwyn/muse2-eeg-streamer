# Methods Summary
In order for a window to be labeled 'clean,' the EEG traces shouldn't deviate from more than a 100-microvolt peak-to-peak amplitude. The average microvolt value of the readings within should stay relatively consistent. Any window containing significant activity that we noticed during a period of time during which the participant was prompted to do something or an observed blink was labeled 'artifact,' with a full explanation of the shape of the EEG readings within the window with associated timestamps. If there was notable activity in a window that wasn't during a prompt duration or not easily recognizable as a blink, we labeled the window 'unsure.'

Any disagreements were resolved through second pass-through by a different reviewer and discussion behind each reviewer's thought processes while reviewing the windows.

Rushil's reviewed sessions: 43amqexz, fvja9pnq, gwkbtsjr, mm7h3szm, qtw95zss, eprirdvd, g6rwig8g, 8r6wz9zx, kmnggz36, 43iksnme, gemhx7vz, ktmye7gy
Ben's reviewed sessions: 9hxxggn8, 79am27p9, e6x645mc, j9yb3bqn, k6676j27, krctanz3, fvmwh2tn, 9z7swdt9, gzzafbkt, 743abyxu
Namit's reviewed sessions: hdektduv, 2v798e9y, frivba5s

# Replay Outline
## Five-minute replay

Use the approved development recording and the existing replay/review screen.
Open the prediction-free review bundle for annotation work. Do not show detector
output, CNN scores, or suggested labels in the annotation view until final
labeling is complete.

### Timing

**0:00-0:30 - Scope and control**
- State that this is an approved development recording, and that the replay is
  for demonstrating evidence and labeling decisions, not clinical use.
- Open the replay in a clean state. Keep the detector panel closed or out of
  view.

**0:30-1:30 - EEG trace and event evidence**
- Play the recording and show the four EEG traces with the session timeline.
- Point to at least one prompt or observed event and align it with the matching
  timestamp and event marker.
- Explain that a window is considered with reference to its EEG trace and event
  context, not from a detector result.

**1:30-2:40 - Human clean and artifact windows**
- Show one human-labeled clean window, such as
  `ses-43amqexz:window-000012` or `ses-79am27p9:window-000002`.
- Explain the clean rule: peak-to-peak amplitude remains below 100 microvolts
  and the average level is relatively consistent.
- Show one human-labeled artifact window, such as
  `ses-43amqexz:window-000005` or `ses-9hxxggn8:window-000015`.
- Describe the visible shape and cite the prompt, blink, or other timestamp
  associated with the activity.
- Keep the label rationale independent of detector output.

**2:40-3:50 - Mathematical and CNN decisions**
- Show the saved report's mathematical decision: the recorded trace, its
  100-microvolt peak-to-peak check, and the resulting clean/artifact/uncertain
  result.
- Then show the saved CNN decision for the same window, using the approved
  report rather than live inference.
- State explicitly whether the decisions agree or disagree. Do not describe the
  CNN as authoritative.

**3:50-4:40 - One failure or disagreement**
- Select one confirmed disagreement or one saved `unsure` window, for example
  `ses-eprirdvd:window-000001`, `ses-k6676j27:window-000008`, or
  `ses-mm7h3szm:window-000031`.
- Show the trace and event context, the conflicting or uncertain reviewer/CNN
  decisions, and the final resolved decision from the saved report.
- Explain the reason for the disagreement or uncertainty, such as ambiguous
  shape, borderline amplitude, or lack of a recognizable prompt/blink.

**4:40-5:00 - Study limitation and close**
- Give the shared-review result as context: 32 of 40 windows agreed, or 80%.
- State that disagreement resolution required a second reviewer and discussion,
  and that the study has limited sample coverage and human interpretation
  uncertainty.
- End with the replay timeline/session outcome; do not imply clinical validity.

### Presenter preparation

Before recording, verify the approved replay, the selected session IDs and
timestamps, the clean/artifact examples, the corresponding saved reports, and
the one failure/disagreement example. The presenter should also confirm that
the prediction-free bundle is open during human labeling and that detector
output is introduced only after final labels are complete.