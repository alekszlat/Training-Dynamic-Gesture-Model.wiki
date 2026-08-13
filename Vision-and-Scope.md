# Vision and Scope

## Vision

**Training Dynamic Gesture Model** is a machine-learning project for recognizing dynamic hand gestures from sequences of hand movements.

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

### Success criteria

The project will be considered successful when:

- The model can classify all supported dynamic gestures.
- The model achieves an agreed minimum performance on unseen validation/test data.
- Performance is evaluated using appropriate classification metrics such as
  accuracy, precision, recall, F1-score, and a confusion matrix.
- The trained model can perform inference on gesture samples outside the
  training dataset.
- The resulting model can be integrated into the intended gesture-based
  application.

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
## Risks and Limitations

Gesture-recognition performance depends heavily on the **quality and diversity of the training data**.

| Risk | Type | Impact | Mitigation |
|---|---|---|---|
| MediaPipe fails to detect the hand in enough frames | Technical | Samples may contain incomplete landmark sequences and reduce training quality | Calculate the detection rate for every sample and reject samples below the configured threshold |
| Training data is insufficient or imbalanced between gestures | Technical / Data | The model may overfit or perform significantly better on some gestures than others | Track class distribution, use appropriate train/validation splits, and collect or add samples where necessary |
| Differences between Jester and locally recorded data | Technical / Data | Differences in FPS, recording conditions, backgrounds, and gesture execution may reduce generalization | Normalize the input representation and evaluate the model on data that was not used during training |
| The model performs well on validation data but poorly on real recordings | Technical | Reported metrics may not represent practical performance | Test the final model using separately recorded gesture samples and compare these results with dataset evaluation |
| Temporal normalization removes useful movement information | Technical | Padding, trimming, or resampling sequences may affect gesture characteristics | Evaluate the chosen normalization strategy and revise it if evaluation shows consistent classification problems |
| Recorded videos contain identifiable people | Privacy / Project | Personal data could accidentally be published or redistributed | Keep raw recordings outside the public repository and do not redistribute recordings without appropriate permission |
| Third-party datasets have licensing or redistribution restrictions | Legal / Project | Dataset files may not legally be distributable with the project | Keep third-party datasets outside the repository and document their source and licensing requirements |
| Changes to preprocessing invalidate previously generated data | Technical / Maintenance | Tensors or landmarks generated using older preprocessing may no longer match the current pipeline | Document data contracts and regenerate derived artifacts when incompatible preprocessing changes are introduced |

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

The project is considered complete when both the implementation and the resulting model satisfy the following conditions.

### Functional Completion

- The dataset preparation pipeline is complete and reproducible.
- Supported datasets can be processed into the required training and validation tensors.
- The model training pipeline is implemented and can successfully train the gesture-recognition model.
- The evaluation pipeline is implemented and produces the required performance metrics.
- The trained model can be saved and loaded for inference.
- The project documentation reflects the final workflow and major architectural decisions.

### Model Acceptance

- The model supports all gesture classes defined within the project scope.
- The model is evaluated using data that was not used during training.
- The agreed success criteria for model performance are satisfied.
- Evaluation includes appropriate classification metrics such as accuracy, precision, recall, F1-score, and a confusion matrix.
- The model is tested on separately recorded gesture samples to verify that its performance is not limited to the training dataset.
- The trained model can successfully perform inference in a form suitable for integration into the intended gesture-based application.

If the model does not satisfy the agreed success criteria, the implementation may be considered complete, but the project itself is not considered successfully completed.

---

