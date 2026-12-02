# Mind the Noise

**Artifact screening for four-channel Muse 2 EEG, from Bluetooth acquisition to reproducible detector comparisons.**

Mind the Noise is a CSAI research project led by Zach Goldwyn. It combines a custom macOS Muse 2 recorder, a local browser dashboard, EEG review tools, an interpretable mathematical detector, and a PyTorch waveform CNN.

The project began as a direct Bluetooth-to-C-to-Python EEG streamer. It now supports guided recordings, saved-session replay, packet and window quality checks, reference-label review, model training, and offline comparison of math alone, CNN alone, and accepting data only when both say clean.

**Status — December 2, 2026:** the recording and analysis tools are implemented. The results below are development findings. A completed frozen evaluation on reserved repeat sessions has not been included in this release.

[Research question](#research-question) · [Results](#results) · [Quick start](#quick-start) · [Review and evaluation](#review-and-evaluation) · [Documentation](#documentation)

## Research question

> Can an agreement-based screening rule—accepting a Muse 2 EEG window only when both a mathematical detector and a machine-learning detector classify it as clean—reduce artifact contamination among accepted windows compared with either detector alone, while retaining a useful amount of genuinely clean data on held-out repeat sessions?

Rejecting more data can reduce contamination while also discarding useful EEG. We therefore measure the quality **and quantity** of accepted data. Detector agreement is a policy to evaluate, not proof that a window is clean.

This is a screening study: detectors flag windows for rejection. They do not reconstruct contaminated waveforms or infer thoughts, emotions, or medical conditions.

## Results

### Initial participant-held-out development evaluation

The November 8 collection included 13 completed recordings from four participants. Human review produced 205 clean, 213 artifact, and 46 uncertain windows; the loader separately excluded 16 technically invalid windows. All three policies were compared on the same **418 eligible windows**.

Four participant-level folds each used two people for training, one for validation, and one held out. All sessions from the same person stayed in the same role within a fold. This evaluates held-out participants during development; it is separate from the planned later-repeat-session evaluation.

| Screening policy | Artifact recall | Clean retention | Accepted contamination | Coverage |
| --- | ---: | ---: | ---: | ---: |
| Original math baseline | 52/213 (24.4%) | 205/205 (100%) | 161/366 (44.0%) | 366/418 (87.6%) |
| Waveform CNN | 189/213 (88.7%) | 152/205 (74.1%) | 24/176 (13.6%) | 176/418 (42.1%) |
| Both say clean | 189/213 (88.7%) | 152/205 (74.1%) | 24/176 (13.6%) | 176/418 (42.1%) |

At these settings, every math rejection was also a CNN rejection. Adding the original math rule did not change which windows the CNN accepted.

The original comparison is documented in [Development math evaluation](docs/development-math-evaluation.md).

### Updated P0005 development validation

Mathematical thresholds were subsequently recalibrated using clean November 8 training windows. The corrected CNN run used all **418 eligible November 8 windows** across four participants, with P0005 reserved for development validation and checkpoint selection.

P0005 contributed three recordings: 108 technically valid windows, comprising **55 clean, 45 artifact, and eight uncertain** references in the adopted proposed release. Three additional windows were technically invalid. The comparison below uses the same **100 eligible windows**, with the CNN artifact-score cutoff set to 0.5.

| Screening policy | TP / FP / TN / FN | Artifact recall | Clean retention | Accepted contamination | Coverage |
| --- | --- | ---: | ---: | ---: | ---: |
| Retuned math | 45 / 2 / 53 / 0 | 45/45 (100%) | 53/55 (96.4%) | 0/53 (0%) | 53/100 (53%) |
| Corrected waveform CNN | 30 / 3 / 52 / 15 | 30/45 (66.7%) | 52/55 (94.5%) | 15/67 (22.4%) | 67/100 (67%) |
| Both say clean | 45 / 3 / 52 / 0 | 45/45 (100%) | 52/55 (94.5%) | 0/52 (0%) | 52/100 (52%) |

**Finding:** on this validation participant, agreement removed one additional clean window without detecting additional artifacts beyond math alone. The reported development results do not demonstrate an advantage over the best individual detector. Zero observed contamination in 52 or 53 accepted windows is not a guarantee about future recordings.

**Label and evaluation limits:** the adopted P0005 release includes AI-assisted first-pass and trace review, team feedback, and partial second review. Thirteen eligible rows in the supplied release still identify human confirmation as pending. These results are provisional development evidence, not independently human-validated final-test accuracy. P0005 was used for threshold/checkpoint selection and early stopping. The training set and labels changed between runs, so the two tables are not a direct before-and-after model benchmark.

The corrected private checkpoint was independently reloaded and reproduced all 100 exported prediction records exactly. Its saved normalization exactly matched the 418 eligible training windows. The best checkpoint was epoch 22, with validation loss 0.3593.

Math and agreement counts above are from Samuel's December 1 rerun, summarized in [PR #33](https://github.com/zgoldwyn/muse2-eeg-streamer/pull/33); CNN counts were reproduced from the supplied checkpoint and adopted labels. Recordings, reference sheets, and checkpoint files remain private.

Some checked-in development reports retain the earlier 88-window P0005 release. The 100-window table above reflects the December 1 handoff; the older alternate CNN cutoff and proposed freeze file must not be mistaken for a finalized release.

## What we built

```text
Muse 2: TP9, AF7, AF8, TP10
    | Bluetooth Low Energy
Objective-C CoreBluetooth bridge + C packet decoder
    | EEG_PACKET records: 12 decoded samples per channel packet
Python recorder + local HTTP service
    | full EEG samples, packet receipts, metadata, events
    +--> React dashboard: guided recording, live traces, saved replay
    +--> Fixed two-second windows + technical validity checks
              +--> Prediction-free review bundles --> reference labels
              +--> Mathematical features/rules --> math decisions
              +--> Four-channel waveforms --> PyTorch CNN scores
                         |
              Compare math / CNN / both-clean acceptance
```

- **Direct acquisition:** connect through CoreBluetooth without requiring `muselsl` for recording. Decode all 12 samples in each EEG packet and convert them to microvolts.
- **Explicit data quality:** detect missing or duplicate samples, preserve recording gaps, validate channel alignment, and retain invalid-window reasons.
- **Operator dashboard:** enter a participant code and visit, acknowledge unmeasured contact quality, follow timed cues, add/correct markers, stop or abort, and replay saved recordings.
- **Review tools:** export raw four-channel SVG traces and blank CSV sheets, then validate completed annotations against the original windows.
- **Detectors and scoring:** calculate six features per channel, train a waveform-only CNN, and report counts, rates, exclusions, and provenance.
- **Public-data exploration:** read Muse EDF recordings using their own event annotations and compare 2-, 4-, and 8-second windows. Public task/rest targets describe recording context, not artifact ground truth; this is separate from the local artifact study.

Recording/replay and detector evaluation are separate workflows. The dashboard does not currently perform live CNN inference or display validated live artifact classifications.

## Methods

### Acquisition and timing

Channels are **TP9, AF7, AF8, and TP10**, at a nominal **256 Hz per channel**. Each 20-byte EEG notification contains a two-byte packet index and twelve packed 12-bit samples:

```text
microvolts = (raw - 2048) * 0.48828125
elapsed_s = (packets_since_first * 12 + sample_in_packet) / 256
```

For short recordings, the adapter estimates the sample grid from a shared first-packet origin, the wrapping 16-bit packet index, and sample position. Packet receipt times are saved separately as `receipt_monotonic_ns`.

The backend timestamps events when it receives them. Their EEG alignment is approximate and includes transmission delay. A prompt or observer keypress does not establish an artifact's exact onset or end.

The backend logs and skips isolated rejected packets. Missing samples stay missing: later samples are not shifted earlier, and gaps are not filled with zeros, duplicates, or interpolation. Dashboard traces are thinned for display; the saved EEG retains the full sample stream.

### Protocol, windows, and references

The pilot uses seven 10-second cues: rest, blinks, rest, eyebrow raise, rest, gentle head movement, rest. A preparation cue appears three seconds before each movement cue. The 70-second schedule ends before the operator manually stops recording. Live recording cannot be paused and resumed.

Analysis uses non-overlapping two-second intervals such as `[0, 2)` and `[2, 4)`. A complete window contains 512 samples per channel, with expected positions aligned across all four channels. Counts alone do not establish validity. Gaps, missing channels, misalignment, and trailing incomplete intervals are reported explicitly.

Reference outcomes are `clean`, `artifact`, `uncertain`, and `invalid`. Only clean/artifact windows enter the primary binary metrics. Reviewers should judge the traces without detector predictions; prompts are context rather than labels. Artifact subtype may remain unknown when contamination is clear. The P0005 labeling limitations are documented with its results above.

### Mathematical detector

The pipeline calculates six features separately for each channel: **peak-to-peak amplitude, maximum absolute adjacent-sample jump, flatline fraction, population standard deviation, Pearson kurtosis, and approximate entropy**.

Retuning compared 31 bounded policies. The selected development rule flags a window if **any channel** has:

- Peak-to-peak amplitude **>123.63281250000001 µV**, or
- Maximum adjacent jump **>52.24609375 µV**.

Equality does not trigger rejection. Required inputs must be finite and available. Threshold candidates came from labeled clean training windows and were selected on P0005 validation. Standard-deviation, kurtosis, and entropy additions did not improve the selected validation tradeoff; all six features remain calculated for analysis.

### Waveform CNN

The CNN learns from a `[batch, 4, 512]` waveform tensor in channel order `TP9, AF7, AF8, TP10`. Mathematical features, detector decisions, participant IDs, timestamps, and prompt markers are not model inputs.

```text
Conv1d(4 -> 16, kernel 7) -> ReLU -> average pooling
Conv1d(16 -> 32, kernel 7) -> ReLU -> global average pooling
Dropout(0.25) -> Linear(32 -> 1) -> sigmoid artifact score
```

Training uses binary cross-entropy with logits, Adam at learning rate 0.001, batch size 16, seed 17, and at most 40 epochs. Early stopping uses validation loss with patience six. Per-channel normalization is fitted on training samples only and saved with the best-validation checkpoint. The reported operating point classifies scores **>=0.5** as artifact.

### Acceptance and metrics

Artifact is the positive class. Both-clean acceptance rejects a window if either detector flags artifact.

| Metric | Formula | Meaning |
| --- | --- | --- |
| Artifact recall | `TP / (TP + FN)` | Fraction of reference artifacts detected |
| Precision | `TP / (TP + FP)` | Fraction of artifact flags that are correct |
| Clean retention | `TN / (TN + FP)` | Fraction of reference clean windows preserved |
| Accepted contamination | `FN / (TN + FN)` | Fraction of accepted windows containing artifacts |
| Coverage | `(TN + FN) / eligible_windows` | Fraction of eligible windows accepted |

The scorer retains counts and numerators/denominators. Zero denominators are unavailable, not zero. Uncertain and invalid references are excluded from primary metrics and counted separately. Duplicate IDs, unknown windows, and missing eligible predictions produce errors.

The final repeat-session study requires fixed data roles, reference-label versions, preprocessing, math rules, CNN checkpoint/cutoff, exclusions, and reporting policy before scoring reserved sessions. Similar-coverage operating points must be selected using development data, not by tuning on final-test results.

## Quick start

Real headset acquisition requires **macOS**, Bluetooth, a Muse 2, and Apple's command-line developer tools. Python analysis and fake-headset testing do not require the Mac Bluetooth bridge. Python 3.12 and 3.13 have been used for validation; use a compatible PyTorch installation. The frontend's locked Vite version requires Node.js `^20.19.0` or `>=22.12.0`.

From the repository root:

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install -e .
python -m pip install torch
```

PyTorch is installed explicitly because it is not currently declared in `pyproject.toml`. The editable install includes the public-data/ML dependencies. For Windows analysis, activate with `.venv\Scripts\Activate.ps1` or invoke `.venv\Scripts\python.exe` directly.

### Run without a headset

In the activated Python environment:

```bash
python -m eeg_app.dashboard_service --fake-headset
```

In another terminal, from the repository root:

```bash
cd frontend
npm ci
npm run dev -- --host 127.0.0.1
```

Open **http://127.0.0.1:8443** and select **Live local recording**. The backend listens at **http://127.0.0.1:8765**. This mode generates test packets labeled `fake_headset`; they are not participant data. The separate browser-only demo also uses simulated traces.

### Record from a Muse 2 on macOS

Build the scanner, turn on the headset, and start the real backend:

```bash
make -C muse2-c build scan
python -m eeg_app.dashboard_service
```

Run the frontend as above. Enter a coded participant ID and visit number, complete the visual-fit checks, and acknowledge that **electrode contact quality is not measured**. Packet arrival does not prove good electrical contact or artifact-free EEG. Follow the cues and use Stop or Abort as appropriate; incomplete and aborted sessions retain their saved samples and outcome.

For a direct scanner check:

```bash
./muse2-c/build/muse2_scan
```

The recording record is `EEG_PACKET,<channel>,<packet_index>,<receipt_ns>,<uv0>,...,<uv11>`. The older `EEG,...` record exposes only the first sample of each packet. The original PyQtGraph viewer remains in `muse2-python/live_eeg.py`; use the dashboard/packet recorder for the current full-sample workflow.

## Saved data

```text
data/sessions/<session_id>/
    eeg.csv                  One decoded sample per row
    metadata.json            Channels, nominal rate, units, save status
    packet_receipts.csv      Packet arrival times on the computer's clock
    events.csv               Prompts, observations, notes, correction links
    session.json             Participant code, visit, protocol, outcome
    rejected_packets.csv     Rejected packet log, when needed

recordings/<session_id>-review/
    index.html               Prediction-free review entry point
    review.csv               Annotation sheet
    technically_invalid.csv Loader exclusions and reasons
    traces/*.svg             Saved four-channel EEG windows
```

EEG CSV schema:

```text
session_id,elapsed_s,channel,packet_index,sample_in_packet,microvolts
```

Session outcome (`completed`, `incomplete`, `aborted`) is distinct from file-save status (`complete`, `interrupted`). A cleanly closed file does not establish that the protocol was completed or that every window is usable.

Real recordings, labels, checkpoints, and per-window predictions remain in private, Git-ignored storage. Participant codes are pseudonyms, not a guarantee of anonymity. The public repository contains source, synthetic fixtures, and aggregate findings; consent and access decisions must follow the applicable approved process.

## Review and evaluation

Generate a prediction-free review bundle for an existing local session:

```bash
python -m eeg_app.review generate data/sessions/SESSION_ID recordings/SESSION_ID-review
```

Open `index.html`, inspect the traces, and complete a separate copy of `review.csv`. Output directories must be new so existing work is not overwritten. Validate a completed sheet with:

```bash
python -m eeg_app.review validate data/sessions/SESSION_ID /path/to/completed-review.csv
```

A headset-free synthetic rehearsal uses the committed integration fixture:

```bash
python -m eeg_app.review_demo recordings/synthetic-review-demo
```

This uses known synthetic labels to check the workflow. It is not an empirical detector result or a replacement for human review.

The initial participant-held-out training runner is documented in [Waveform CNN](docs/waveform-cnn.md). The corrected four-person training/P0005-validation checkpoint is a separate private development handoff; the rotating-fold runner should not be described as reproducing that run unchanged.

For reserved evaluation, supply the approved private manifest, frozen method artifact, checkpoint, and reference-label release. See the [evaluation handoff](docs/final-evaluation-handoff.md):

```bash
python -m eeg_app.final_evaluation predict /path/to/reserved-sessions.json \
  --settings /path/to/frozen-method.json --checkpoint /path/to/final-cnn.pt \
  --output-dir /path/to/new-predictions

python -m eeg_app.final_evaluation score /path/to/new-predictions/predictions.json \
  --settings /path/to/frozen-method.json --labels /path/to/final-reviews.zip \
  --label-release RELEASE_ID --output-dir /path/to/new-report

python -m eeg_app.final_evaluation verify /path/to/new-predictions/predictions.json \
  --settings /path/to/frozen-method.json --labels /path/to/final-reviews.zip \
  --label-release RELEASE_ID --report /path/to/new-report/report.json
```

Replace the example paths with private files. The checked-in `docs/proposed-math-method.json` is a draft, not an approved frozen artifact. These commands separate inference from label-based scoring and verify source/checkpoint hashes, IDs, decisions, counts, denominators, and provenance. They do not tune thresholds or train a network on the reserved sessions.

## Tests

Python and native decoder checks, from the repository root:

```bash
python -m unittest discover -s tests
make -C muse2-c test
```

Frontend checks:

```bash
cd frontend
npm ci
npm test
npm run build
```

Automated tests use synthetic inputs. C packet tests require Clang; network-training checks require PyTorch. Passing these checks verifies implementation behavior, not generalization to new participants or sessions.

## Repository map

| Location | Purpose |
| --- | --- |
| `muse2-c/` | CoreBluetooth bridge, decoder, scanner and native tests |
| `eeg_app/recording.py`, `live_adapter.py` | Storage, packet expansion and timing |
| `eeg_app/dashboard_service.py` | Local recorder/replay HTTP service |
| `frontend/` | React, TypeScript, Vite and Tailwind dashboard |
| `eeg_app/dataset.py`, `preprocessing.py` | Loading, validation and fixed-time windows |
| `eeg_app/review.py`, `metrics.py` | Reviewer exports, reference validation and scoring |
| `eeg_app/features.py`, `math_pipeline.py`, `math_detector.py` | Features and mathematical decisions |
| `eeg_app/threshold_search.py`, `rule_search.py` | Development-only rule selection |
| `eeg_app/waveform_cnn.py` | CNN training, inference and checkpoints |
| `eeg_app/final_evaluation.py` | Saved-method prediction, scoring and verification |
| `scripts/`, `scratch/` | Training entry points, experiments and team examples |
| `tests/`, `docs/` | Synthetic checks, interfaces, methods and development reports |

## Documentation

- [Dashboard API and headset walkthrough](docs/dashboard-api.md)
- [Recording pipeline](docs/recording-data-draft.md) and [live packet timing](docs/live-input-adapter.md)
- [Loader and preprocessing interface](docs/preprocessing-interface-draft.md)
- [Label guide](docs/label-guide-draft.md) and [prediction-free review](docs/blinded-review.md)
- [Evaluation formulas](docs/evaluation.md)
- [Feature definitions](docs/features-draft.md) and [math pipeline](docs/math-pipeline.md)
- [Threshold search](docs/clean-training-threshold-search.md) and [additional mathematical rules](docs/additional-mathematical-rules.md)
- [Waveform CNN](docs/waveform-cnn.md)
- [Saved-method evaluation handoff](docs/final-evaluation-handoff.md)
- [Public Muse window-length study](docs/public-window-length-comparison.md)
- [Contributor bootcamp](docs/bootcamp/readme.md)

## Team and contributions

| Team member | Main contributions |
| --- | --- |
| Zach Goldwyn | Project lead; original BLE/C bridge and Python visualization; study direction and pipeline integration |
| Benjamin DeMayo | Session recorder, backend API, packet/data quality checks, reference review and evaluation handoff |
| Samuel Fakhouri | Mathematical features/detectors, review exports, evaluation, threshold search and comparison reports |
| Namit Jain | Preprocessing/windowing, live packet adapter, public-data importer and waveform CNN |
| Rushil Ghosh | Operator dashboard, protocol/event flow, saved-session replay and reference review |

## Related research

Automated wearable EEG cleaning predates this project. Our focus is the contamination/retention tradeoff of both-clean screening, rather than claiming the first Muse artifact detector.

- Delorme and Martin, [Automated Data Cleaning for the Muse EEG](https://doi.org/10.1109/BIBM52615.2021.9669415) (2021).
- Arpaia and colleagues, [A Systematic Review of Techniques for Artifact Detection and Artifact Category Identification in Electroencephalography from Wearable Devices](https://doi.org/10.3390/s25185770) (2025).

## Contributing

Start with the [bootcamp](docs/bootcamp/readme.md), branch from current `main`, keep PRs focused, and include commands and results for relevant checks. Preserve reference-label and data versions. Keep recordings, identity information, consent forms, checkpoints, environments, dependencies, and generated build files out of commits.

## Scope and license

This is a small student research and educational prototype, not a medical device or clinically validated artifact-screening system. The current sample and provisional validation labels limit the claims that can be made.

No license file is currently included. Contact the maintainers about reuse permissions.
