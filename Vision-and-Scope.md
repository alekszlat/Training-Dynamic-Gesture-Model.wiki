# Vision and Scope

|  |  |
| --- | --- |
| **Author** | Alexander Zlatanov |
| **Reviewer(s)** | Hristo Hristov |

> **Review markers**
>
> - **ADDED FROM REVIEW** — section or information introduced by the review.
> - **PRESERVED / REFRAMED** — information that already existed in the Wiki but was moved or reorganized.
> - **TODO — ALEXANDER** — information that still requires a decision or factual input from the author.
>
> These markers are temporary and should be removed after the review is completed.

---

# 1. Business Requirements

## 1.1 Background

> **ADDED FROM REVIEW:** The previous `Vision` and `Source Paper` sections have been combined into a Background section that explains what exists, how the project arose, and what alternatives were considered.

**Training Dynamic Gesture Model** is a machine-learning project for recognizing dynamic hand gestures from sequences of hand movements. Dynamic gestures are distinguished by movement over time rather than by the appearance of a single frame, which separates gestures that may look alike when frozen.

The project explores a lightweight approach where **MediaPipe** extracts hand landmarks from video frames and a **Transformer Encoder** learns the temporal movement patterns that distinguish one gesture from another. Rather than processing complete video images directly, the model works primarily with sequences of detected hand landmarks.

The approach is based on the following published research paper:

> **Hsin-Hua Li and Chen-Chiung Hsieh**  
> *Dynamic Hand Gesture Recognition Using MediaPipe and Transformer*  
> Engineering Proceedings, 2025, 108(1), 22  
> DOI: `10.3390/engproc2025108022`

The paper extracts 21 landmarks per hand and uses temporal landmark information as input to a Transformer-based classifier. It evaluates dynamic gesture recognition using Jester samples together with separately recorded gesture data.

This project uses the paper as **architectural guidance rather than as a specification that must be reproduced exactly**. It is an adaptation with a reduced gesture vocabulary and a focus on one-hand recognition.

> **TODO — ALEXANDER: Previous approaches / alternatives**
>
> Add a short paragraph explaining what, if anything, was considered before deciding to implement the paper's approach.
>
> Answer honestly:
>
> - Was MediaPipe's built-in gesture recognizer considered?
> - Were simple movement heuristics considered?
> - Was another sequence model considered?
> - Or was the primary purpose to implement and study the paper's approach as a learning/research project?
>
> If no alternatives were seriously evaluated, state that directly rather than inventing a comparison.

Implementation-level decisions belong in the repository's technical documentation and Architecture Decision Records. Keeping those details outside the Wiki prevents duplication and allows them to evolve together with the code.

---

## 1.2 Success Metrics

> **ADDED FROM REVIEW:** This replaces the previous qualitative `Success Criteria` with measurable acceptance criteria.

The project should be judged by measurable model performance and by whether the resulting pipeline and model can actually be used outside the training environment.

| ID | What is measured | Current value | Target | Measured on | When |
| --- | --- | --- | --- | --- | --- |
| **SM-1** | Recognition rate across all supported gestures together | **TODO — baseline result** | **TODO — target %** | Samples set aside and never used for training | Every training run |
| **SM-2** | Recognition rate of the weakest individual gesture | **TODO — baseline weakest gesture result** | **TODO — target %** | Same samples as SM-1 | Every training run |
| **SM-3** | Recognition rate on gestures recorded after the training data has been finalized | None yet | **TODO — target % and acceptable difference from SM-1** | Fresh recordings | Before model acceptance |
| **SM-4** | Improvement of the Transformer over a simple baseline model, measured in percentage points of SM-1 | 0 by definition | **TODO — required improvement** | Same evaluation samples for both models | Once both models are trained |
| **SM-5** | Dataset preparation runs from a clean repository checkout through to completed training data | Does not yet run end-to-end | Completes with 0 manual processing steps | Fresh clone / environment | Before model acceptance |
| **SM-6** | Exported model loads in a separate program and identifies at least one unseen sample from every supported gesture | Model not exported yet | Pass | Minimal inference integration test | Before model acceptance |

> **TODO — ALEXANDER: Performance targets**
>
> SM-1 through SM-4 require numerical targets.
>
> These do not necessarily need to be chosen immediately. A reasonable approach is to first train the simple baseline model and use its performance to establish realistic targets for the Transformer.

---

## 1.3 Vision Statement

> **ADDED FROM REVIEW:** The previous general Vision has been rewritten into a more specific statement about who consumes the model and why this particular approach exists.

For **TODO — name or describe the gesture-driven application that will consume this model**, which needs to distinguish five dynamic one-handed gestures from a camera stream, **Training Dynamic Gesture Model** is a training and evaluation pipeline that produces a trained and evaluated gesture-classification model using hand-landmark trajectories rather than raw video frames.

The resulting model is intended to serve as a reusable component that can later be integrated into applications requiring gesture-based interaction.

> **TODO — ALEXANDER: Differentiation**
>
> Once the alternatives considered in section 1.1 are known, optionally add:
>
> `Unlike [alternative], this project [single important difference].`
>
> If no competing approach was evaluated because this is primarily an adaptation/learning implementation of the paper, omit the `Unlike` clause instead of inventing one.

---

## 1.4 Assumptions

> **ADDED FROM REVIEW:** Assumptions that were previously implicit are now stated explicitly.

Each assumption below is currently believed to be true but has not necessarily been fully demonstrated. If an assumption proves false, the project plan may need to change.

| ID | Assumption | If it is false |
| --- | --- | --- |
| **AS-1** | MediaPipe detects the hand in enough frames of a typical sample for the landmark sequence to be usable | Samples are rejected rather than repaired, reducing the amount of usable data |
| **AS-2** | Movement of the detected hand landmarks contains enough information to distinguish the supported gestures | The gesture set or representation must be reconsidered |
| **AS-3** | The supported gestures can be distinguished using one hand only | Two-hand recognition may need to re-enter scope, changing the model input contract |
| **AS-4** | Normalizing sequences to a fixed temporal length preserves the information that distinguishes the gestures | The sequence-normalization strategy must be revised |
| **AS-5** | **TODO — identify who performs the locally recorded samples** | Claims about generalization and the evaluation methodology must be revised |

> **TODO — ALEXANDER: AS-5**
>
> Specify:
>
> - Whether all locally recorded samples were recorded by you.
> - Whether other people contributed recordings.
> - Approximately how many different people are represented.
>
> This directly affects what the project can claim about generalizing across different users.

---

## 1.5 Dependencies

> **ADDED FROM REVIEW:** External dependencies and information outside the project's direct control are now explicitly documented.

| ID | Dependency | Needed for | Status |
| --- | --- | --- | --- |
| **DE-1** | Jester dataset and its licence / redistribution terms | Four swipe gesture classes | **TODO — confirm current access route and licence conditions** |
| **DE-2** | MediaPipe Hand Landmarker task file at a controlled version | Landmark extraction and subsequent processing | Present |
| **DE-3** | Consuming application's expected model input/output contract | Model integration and SM-6 | **TODO — define** |
| **DE-4** | Locally recorded gesture samples | `click` and supplementary gesture data | **TODO — state number of samples and participants** |

> **TODO — ALEXANDER: DE-1**
>
> Confirm:
>
> - Current Jester licence/terms.
> - Whether the raw dataset can be redistributed.
> - Whether derived landmark data may be redistributed.
>
> **TODO — ALEXANDER: DE-3**
>
> Define what the application consuming the trained model expects:
>
> - model/export format;
> - input representation and shape;
> - output representation;
> - label mapping or prediction interface.
>
> **TODO — ALEXANDER: DE-4**
>
> Record approximately how many locally recorded samples currently exist and which gesture classes they cover.

---

# 2. Scope and Limitations

## 2.1 Major Features

> **ADDED FROM REVIEW:** The previous `Project Goal`, `In Scope`, and `Model Output` sections are represented as major capabilities of the project.

The repository covers the complete model-development lifecycle:

```text
Dataset → Training → Evaluation → Export / Integration Test
```

| ID | Feature | Purpose |
| --- | --- | --- |
| **MF-1** | Dataset preparation pipeline | Convert supported gesture data into validated and normalized model-ready tensors |
| **MF-2** | Baseline model | Provide a simple performance reference for evaluating whether the Transformer adds value |
| **MF-3** | Transformer-based gesture classifier | Learn temporal movement patterns and classify the supported gestures |
| **MF-4** | Model evaluation | Measure overall and per-gesture performance on unseen data |
| **MF-5** | Model export and inference test | Verify that the resulting model can be loaded and consumed outside the training pipeline |

---

## 2.2 Gesture Scope

> **PRESERVED / REFRAMED:** This section comes from the existing Wiki.

The project currently focuses on **five target gestures**:

| Gesture | Intended Meaning |
| --- | --- |
| **Swipe Up** | Upward hand movement |
| **Swipe Down** | Downward hand movement |
| **Swipe Left** | Leftward hand movement |
| **Swipe Right** | Rightward hand movement |
| **Click** | Click-like hand gesture |

The dataset may additionally contain the `doing_other_things` class, representing movements that do not belong to the target gesture set.

The project intentionally uses a small gesture vocabulary so the complete data, training, and evaluation workflow can first be developed and validated reliably.

Adding more gestures is **not automatically part of the current scope**. A new gesture should be introduced only when there is a concrete requirement for it.

---

## 2.3 In Scope

> **PRESERVED / REFRAMED:** Existing scope content retained.

### Dataset Preparation

The project may use:

- Public gesture datasets such as **Jester**.
- Locally recorded gesture samples.

Dataset preparation includes:

- Organizing samples.
- Assigning labels.
- Validating data.
- Extracting MediaPipe hand landmarks.
- Preparing temporal features.
- Normalizing sequence lengths.
- Producing tensors suitable for model training.

### Model Training

The project will train a **Transformer Encoder** to classify the supported dynamic gestures.

A simpler baseline model will also be used where appropriate so that the Transformer can be compared against a meaningful reference rather than evaluated only through standalone accuracy.

### Model Evaluation

The trained model will be evaluated using data that was **not used during training**.

Evaluation includes:

- Overall classification performance.
- Per-class performance.
- Identification of confusion between similar gestures.
- Evaluation on fresh recordings where appropriate.

### Model Output

The project will produce a trained model artifact that can be loaded by another application.

A minimal inference test verifying that the exported model works correctly is also within scope.

---

## 2.4 Limitations and Exclusions

> **PRESERVED / REFRAMED:** The previous `Out of Scope` and `Risks and Limitations` sections have been separated so that intentional exclusions are not confused with risks.

| ID | Limitation / Exclusion |
| --- | --- |
| **LI-01** | Mapping recognized gestures directly to keyboard or mouse actions is outside this repository's scope |
| **LI-02** | Building a desktop or graphical user interface around the model is outside scope |
| **LI-03** | Window management and application launching are outside scope |
| **LI-04** | OCR and air-writing functionality from the source paper are outside scope |
| **LI-05** | The project does not attempt to reproduce every gesture from the source paper |
| **LI-06** | The model is not intended for arbitrary or general-purpose hand-gesture recognition |
| **LI-07** | Two-handed gesture recognition is outside the current scope |
| **LI-08** | Collecting datasets from external participants is not a normal part of the current project workflow |
| **LI-09** | Recognition depends on MediaPipe successfully detecting usable hand landmarks |
| **LI-10** | Camera position may affect landmark detection and model performance |
| **LI-11** | Lighting conditions may affect hand detection |
| **LI-12** | Different gesture speeds may affect recognition |
| **LI-13** | Differences in hand size and gesture execution may affect performance |
| **LI-14** | **TODO — generalization limitation depends on AS-5: document how many people are represented by the locally recorded dataset** |
| **LI-15** | Fixed-length temporal normalization may discard or approximate some timing information |

A model that performs well on the available evaluation dataset therefore cannot automatically be assumed to perform equally well for every person, camera, or environment.

### Recorded Data

Recorded video may contain identifiable information about participants.

Any future collection of data from additional participants should be treated as a separate project decision with appropriate consent, storage, retention, and deletion rules rather than being assumed to be part of the normal training workflow.

---

# 3. Model Integration

> **PRESERVED / REFRAMED:** This formalizes the previous `Model Output` requirement. It also provides a place to resolve dependency DE-3.

## 3.1 Model Artifact

The completed project should produce a trained model artifact that can be stored and loaded independently of the training process.

The artifact should contain or be accompanied by the information required to correctly interpret its output, including the gesture label mapping.

## 3.2 Consuming Application Contract

> **TODO — ALEXANDER: This section cannot be finalized until DE-3 is defined.**

Define the minimum interface between this repository and the application that will consume the model.

At minimum, specify:

| Item | Definition |
| --- | --- |
| **Consuming application** | **TODO** |
| **Model/export format** | **TODO** |
| **Expected input** | **TODO** |
| **Input tensor shape** | **TODO** |
| **Expected output** | **TODO** |
| **Gesture label mapping** | **TODO** |

This contract is required before SM-6 can be considered fully defined.

---

# 4. Risk Register

> **ADDED / REFRAMED FROM REVIEW:** The previous `Risks and Limitations` table is now treated as a project risk register rather than as "Business Risks." Limitations are documented separately in section 2.4.

| ID | Risk | Type | Impact | Mitigation |
| --- | --- | --- | --- | --- |
| **RISK-01** | MediaPipe fails to detect the hand in enough frames | Technical | Samples may contain incomplete landmark sequences and reduce training quality | Calculate the detection rate for each sample and reject samples below the configured threshold |
| **RISK-02** | Training data is insufficient or imbalanced between gestures | Technical / Data | The model may overfit or perform substantially better on some gestures than others | Track class distribution and collect or add samples where necessary |
| **RISK-03** | Jester and locally recorded data differ substantially | Technical / Data | Differences in FPS, recording conditions, and gesture execution may reduce generalization | Normalize the representation and evaluate using data outside the training set |
| **RISK-04** | Validation performance does not transfer to real recordings | Technical | Reported metrics may overstate practical model performance | Evaluate the final model on fresh recordings that were not part of training |
| **RISK-05** | Temporal normalization removes useful movement information | Technical | Padding, trimming, or resampling may alter gesture characteristics | Evaluate the normalization strategy and revise it if systematic errors appear |
| **RISK-06** | Recorded videos contain identifiable people | Privacy / Project | Personal data could accidentally be published or redistributed | Keep raw recordings outside the public repository and do not redistribute them without appropriate permission |
| **RISK-07** | Third-party dataset licensing restricts use or redistribution | Legal / Project | Dataset or derived data may not be legally distributable with the project | Keep third-party datasets outside the repository and document their licensing requirements |
| **RISK-08** | Preprocessing changes invalidate previously generated artifacts | Technical / Maintenance | Older landmark or tensor data may no longer correspond to the current pipeline | Version/document data contracts and regenerate incompatible derived artifacts |

> **TODO — ALEXANDER**
>
> RISK-07 cannot be considered fully mitigated until DE-1, the Jester licensing question, is confirmed.

---

# 5. Differences From the Source Paper

> **PRESERVED / REDUCED:** Most of the previous section has been absorbed into the Background. Only high-level scope differences remain here to avoid duplicating technical ADR content.

The project uses the source paper as architectural guidance rather than as a specification that must be reproduced exactly.

Current high-level differences include:

- A reduced gesture set.
- A focus on **one-hand gesture recognition**.
- OCR / air-writing is excluded.

Detailed implementation differences should be documented in the repository's technical documentation and Architecture Decision Records instead of the Wiki.

Examples include:

- Feature representation.
- Sequence length.
- Temporal normalization.
- Model parameters.
- Architectural changes from the original paper.

---

# 6. Definition of Done

> **PRESERVED / REFRAMED:** The existing Definition of Done is retained, but model acceptance is now explicitly linked to the measurable Success Metrics from section 1.2.

The project is considered complete only when both the software implementation and the resulting model satisfy their respective completion conditions.

## 6.1 Functional Completion

- The dataset preparation pipeline is complete and reproducible.
- Supported datasets can be processed into the required training and validation tensors.
- Dataset preparation satisfies **SM-5**.
- The model training pipeline is implemented and can successfully train the gesture-recognition model.
- The baseline model required for comparison is implemented where required by **SM-4**.
- The evaluation pipeline is implemented and produces the metrics required by the Success Metrics.
- The trained model can be saved and loaded for inference.
- The model integration contract in section 3.2 is defined.
- Project documentation reflects the final workflow and major architectural decisions.

## 6.2 Model Acceptance

The model is accepted when:

- All gesture classes defined within the project scope are supported.
- Evaluation uses samples that were not used during training.
- **SM-1** meets its defined target.
- **SM-2** meets its defined target.
- **SM-3** meets its defined target.
- **SM-4** meets its defined target.
- The pipeline satisfies **SM-5**.
- The exported model satisfies **SM-6**.
- Evaluation includes appropriate classification metrics and per-class analysis.
- The model has been tested on fresh recordings where required by the evaluation methodology.

If the implementation is complete but the model does not satisfy the agreed Success Metrics, the **software implementation may be considered complete, but the project itself is not considered successfully completed**.

---

# Author TODO Summary

> **ADDED FOR REVIEW PROCESS — remove this section when all items are resolved.**

Before this document can be considered final, Alexander needs to resolve the following:

- [ ] **TODO-01 — Background:** State whether alternative approaches were investigated before choosing the paper's architecture.
- [ ] **TODO-02 — SM-1:** Define overall recognition target after establishing the baseline.
- [ ] **TODO-03 — SM-2:** Define minimum acceptable performance for the weakest gesture.
- [ ] **TODO-04 — SM-3:** Define acceptable performance on fresh recordings.
- [ ] **TODO-05 — SM-4:** Define how much the Transformer should outperform the baseline.
- [ ] **TODO-06 — Vision Statement:** Name or describe the application intended to consume the model.
- [ ] **TODO-07 — Vision Statement:** Add the differentiating `Unlike...` clause only if an actual alternative was considered.
- [ ] **TODO-08 — AS-5:** State who recorded the local samples and how many people are represented.
- [ ] **TODO-09 — DE-1:** Confirm Jester access and licensing/redistribution conditions.
- [ ] **TODO-10 — DE-3:** Define the consuming application's expected model input/output contract.
- [ ] **TODO-11 — DE-4:** Record the number and distribution of locally recorded samples.
- [ ] **TODO-12 — LI-14:** Finalize the generalization limitation after AS-5 is answered.
- [ ] **TODO-13 — Section 3.2:** Complete the model integration contract.
- [ ] Remove all temporary review markers after the document is accepted.
