# Vision and Scope

## Vision

**Training Dynamic Gesture Model** is a machine-learning project for recognising dynamic hand gestures from sequences of hand movements.

The project explores a lightweight approach where:

- **MediaPipe** extracts hand landmarks from video frames.
- A **Transformer Encoder** learns the temporal movement patterns that distinguish one gesture from another.

Rather than processing complete video images directly, the model works primarily with the movement of detected hand landmarks.

The goal is to produce a trained and evaluated gesture-classification model that can later be integrated into applications requiring gesture-based interaction.

### Source Paper

The project is based on the following research paper:

> **Hsin-Hua Li and Chen-Chiung Hsieh**  
> *Dynamic Hand Gesture Recognition Using MediaPipe and Transformer*  
> Engineering Proceedings, 2025, 108(1), 22  

This project is an **adaptation** of the approach described in the paper rather than an exact reproduction.

---

## Project Goal

The goal of this repository is to build a reproducible machine-learning pipeline:

```text
Dataset → Training → Evaluation
```

The completed pipeline should be capable of:

1. Preparing gesture data.
2. Extracting meaningful hand-motion features.
3. Training a Transformer-based classifier.
4. Evaluating the trained model on data that was not used during training.

The resulting model is intended to serve as a reusable component for other applications.

---

## Gesture Scope

The project currently focuses on **five target gestures**:

| Gesture | Intended Meaning |
| --- | --- |
| **Swipe Up** | Upward hand movement |
| **Swipe Down** | Downward hand movement |
| **Swipe Left** | Leftward hand movement |
| **Swipe Right** | Rightward hand movement |
| **Click** | Click-like hand gesture |

The dataset additionally contains the `doing_other_things` class, which represents movements that do not belong to the target gesture set.

The project intentionally uses a small gesture vocabulary so that the complete data, training, and evaluation workflow can first be developed and validated reliably.

Adding more gestures is **not automatically part of the current scope**. New gestures should be introduced only when there is a concrete requirement for them.

---

## In Scope

The repository covers the complete model-development lifecycle.

### Dataset Preparation

The project may use both:

- Public gesture datasets, such as **Jester**.
- Locally recorded gesture samples.

Dataset preparation includes:

- Organising samples.
- Assigning labels.
- Validating data.
- Extracting MediaPipe hand landmarks.
- Preparing temporal features.
- Normalising sequence lengths.
- Producing tensors suitable for model training.

### Model Training

The project will train a **Transformer Encoder** to classify the supported dynamic gestures.

A simpler baseline model may also be trained so that the Transformer can be compared against a meaningful reference rather than evaluated only by its standalone accuracy.

### Model Evaluation

The trained model will be evaluated using data that was **not used during training**.

Evaluation should include:

- Appropriate classification metrics.
- Per-class performance analysis.
- Identification of confusion between similar gestures.

### Model Output

The project should produce a trained model artifact that can be loaded by another application for inference.

A minimal inference test used to verify that the exported model works correctly is also within scope.

---

## Out of Scope

This repository is **not intended to be a complete gesture-controlled desktop application**.

The following are outside the current scope:

- Mapping recognised gestures directly to keyboard or mouse actions.
- Building a desktop or graphical user interface around the model.
- Window management or application launching.
- OCR or air-writing functionality from the source paper.
- Reproducing every gesture implemented by the source paper.
- General-purpose recognition of arbitrary hand gestures.
- Two-handed gesture recognition.
- Collecting datasets from external participants as a normal part of the project.

These capabilities may use the trained model in another application, but they are separate from the purpose of this repository.

---

## Differences From the Source Paper

The project uses the source paper as **architectural guidance**, rather than as a specification that must be reproduced exactly.

Current high-level differences include:

- A reduced gesture set.
- A focus on **one-hand gesture recognition**.

Implementation-level decisions belong in the repository's technical documentation and Architecture Decision Records.

Examples include:

- Feature representation.
- Sequence length.
- Temporal normalisation.
- Model parameters.
- Architectural changes from the original paper.

Keeping these details outside the Wiki prevents duplication and allows technical documentation to evolve together with the code.

---

## Definition of Done

The project can be considered functionally complete when the full workflow:

```text
Dataset → Training → Evaluation
```

is reproducible from the repository and the following requirements are satisfied:

- [ ] Supported gesture samples can be transformed into model-ready data.
- [ ] The Transformer model can be trained using that data.
- [ ] The trained model can be evaluated on held-out data.
- [ ] Evaluation results are documented and compared with an appropriate baseline.
- [ ] The trained model can be saved and loaded for later inference.

The project does **not** define success as reproducing the exact accuracy reported by the source paper because this implementation deliberately changes parts of the original problem.

Success instead means producing a **reproducible model-development pipeline with measurable and documented performance** on this project's own gesture set and data.

---

## Risks and Limitations

Gesture-recognition performance depends heavily on the **quality and diversity of the training data**.

Potential limitations include:

- MediaPipe landmark-detection failures.
- Different camera positions.
- Lighting conditions.
- Gesture speed.
- Hand size.
- Differences in how users perform the same gesture.

A model that performs well on the available dataset may therefore not generalise equally well to every person or environment.

### Recorded Data

Recorded video may contain personal information.

Any future collection of data from additional participants should therefore be treated as a separate project decision with appropriate data-handling rules rather than being assumed to be part of the normal training workflow.

---

## Documentation Boundary

This Wiki intentionally remains **lightweight**.

Its purpose is to explain:

> **Why does the project exist, and what belongs within it?**

Technical implementation details belong in the repository's `docs/` directory, where they can be reviewed and versioned alongside the code.

This includes:

- Architecture documentation.
- Architecture Decision Records (ADRs).
- Data contracts.
- Implementation-specific documentation.
- Other technical material.

The root `README.md` should act as the project's main entry point and link readers to this Wiki when they need a more complete explanation of the project's vision and scope.
