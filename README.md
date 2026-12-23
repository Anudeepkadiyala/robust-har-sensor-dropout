# Movement Recognition When a Wearable Sensor Drops Out

[![DOI](https://zenodo.org/badge/github/1506998435.svg)](https://doi.org/10.5281/zenodo.25556597)
![Language](https://img.shields.io/badge/Language-Python-blue)
![Framework](https://img.shields.io/badge/Framework-PyTorch-orange)
![Dataset](https://img.shields.io/badge/Dataset-MHEALTH-green)
![Dataset](https://img.shields.io/badge/Dataset-PAMAP2-green)
![Experiments](https://img.shields.io/badge/Experiments-Completed-brightgreen)

## Project Information

| Field | Details |
|---|---|
| Project Number | 29 |
| Team | Team Brothers |
| Authors | Anudeep Kadiyala and Gayan Siddarama |
| Programme | MSc Robotics |
| Course | Pattern Recognition |
| University | University of Europe for Applied Sciences |

## Project Overview

This project investigates the robustness of wearable-sensor-based
Human Activity Recognition (HAR) when sensor measurements become
unavailable.

Two 1D Convolutional Neural Network (CNN) training strategies are
compared:

- Ordinary training using complete sensor inputs.
- Sensor-dropout training using randomly masked wearable sensor
  locations.

The trained models are evaluated under complete-sensor and
single-location sensor-failure conditions to determine which
activities become difficult to distinguish.

The initial investigation used MHEALTH. The project was subsequently
extended to PAMAP2, the suggested dataset in the project catalogue,
to investigate the same research question under a different sensing
configuration.

## Research Objectives

1. Develop a baseline 1D CNN for movement recognition.
2. Implement location-level sensor-dropout training.
3. Simulate individual wearable sensor failures.
4. Compare classification accuracy and macro F1-score.
5. Identify sensor-specific activity confusion patterns.
6. Investigate whether robustness improvements are consistent
   across two wearable activity-recognition datasets.

## Datasets

| Characteristic | MHEALTH | PAMAP2 |
|---|---:|---:|
| Participants | 10 | 9 |
| Selected activity classes | 12 | 12 |
| Wearable locations | 3 | 3 |
| Sampling frequency | 50 Hz | 100 Hz |
| Selected input channels | 9 | 27 |
| Window duration | 2 seconds | 2 seconds |
| Window overlap | 50% | 50% |
| Processed windows | 6,684 | 19,175 |
| Training windows | 4,047 | 9,135 |
| Validation windows | 1,310 | 5,156 |
| Testing windows | 1,327 | 4,884 |

### MHEALTH

The MHEALTH experiment uses tri-axial accelerometer measurements
from the chest, wrist and ankle.

Accelerometers were selected because acceleration is consistently
available at all three locations.

Official dataset:
https://archive.ics.uci.edu/dataset/319/mhealth+dataset

Dataset DOI:
https://doi.org/10.24432/C5TW22

### PAMAP2

The PAMAP2 experiment uses accelerometer, gyroscope and
magnetometer measurements from the chest, wrist and ankle.

Nine motion channels are selected per sensor location,
resulting in 27 input channels.

The experiment focuses on the 12 standard protocol activities.

Official dataset:
https://archive.ics.uci.edu/dataset/231/pamap2+physical+activity+monitoring

Dataset DOI:
https://doi.org/10.24432/C5NW2H

## Methodology

The experimental pipeline consists of:

1. Dataset acquisition and verification.
2. Exploratory data analysis.
3. Motion-sensor channel selection.
4. Subject-independent training, validation and testing splits.
5. Missing-data handling where necessary.
6. Sliding-window segmentation.
7. Training-only normalization.
8. Ordinary 1D CNN training.
9. Sensor-dropout 1D CNN training.
10. Controlled sensor-location masking.
11. Classification evaluation and error analysis.

The subject-independent splits prevent recordings from the same
participant from appearing in multiple data partitions.

Normalization statistics are calculated using training data only.

Model checkpoint selection is performed using the average
validation macro F1-score across all four sensor conditions.

## CNN Architecture

Both primary experiments use the same general 1D CNN architecture:

- Conv1D: 32 filters, kernel size 5
- Batch normalization
- ReLU activation
- Max pooling
- Conv1D: 64 filters, kernel size 5
- Batch normalization
- ReLU activation
- Max pooling
- Conv1D: 128 filters, kernel size 3
- Batch normalization
- ReLU activation
- Global average pooling
- Dropout
- Fully connected classification layer

The input dimensions are adapted to each dataset:

- MHEALTH: 9 channels x 100 time steps
- PAMAP2: 27 channels x 200 time steps

Within each dataset, both training approaches use identical
network architectures.

## Training Configuration

| Parameter | Value |
|---|---|
| Framework | PyTorch |
| Optimizer | Adam |
| Loss function | Cross-entropy |
| Learning rate | 0.001 |
| Weight decay | 0.0001 |
| Batch size | 64 |
| Epochs | 20 |
| Random seed | 42 |
| Feature dropout | 0.3 |
| Sensor-dropout probability | 0.5 |

During sensor-dropout training, approximately half of the
training windows retain all sensor measurements, while the
remaining windows have one randomly selected sensor location
masked.

Masking replaces all selected measurements from that
location with zeros in standardized feature space.

## Sensor Availability Conditions

Both trained models are evaluated under four conditions:

| Condition | Wrist | Chest | Ankle |
|---|---|---|---|
| All sensors | Available | Available | Available |
| No wrist | Masked | Available | Available |
| No chest | Available | Masked | Available |
| No ankle | Available | Available | Masked |

## Evaluation Metrics

- Accuracy
- Precision
- Recall
- Macro F1-score
- Classification reports
- Confusion matrices
- Sensor-specific performance degradation

Macro F1-score is the primary robustness metric because it
assigns equal importance to each activity class.

## Experimental Results

### Experiment 1: MHEALTH

Test macro F1-score:

| Sensor condition | Ordinary CNN | Sensor-Dropout CNN |
|---|---:|---:|
| All sensors | 83.55% | 98.48% |
| No wrist | 59.08% | 79.11% |
| No chest | 70.46% | 95.27% |
| No ankle | 58.38% | 91.36% |
| Mean masked F1 | 62.64% | 88.58% |

Sensor-dropout training improved the mean masked macro F1-score
by 25.94 percentage points.

### Experiment 2: PAMAP2

Test macro F1-score:

| Sensor condition | Ordinary CNN | Sensor-Dropout CNN |
|---|---:|---:|
| All sensors | 60.30% | 62.55% |
| No wrist | 39.85% | 52.39% |
| No chest | 38.24% | 44.29% |
| No ankle | 48.93% | 63.16% |
| Mean masked F1 | 42.34% | 53.28% |

Sensor-dropout training improved the mean masked macro F1-score
by 10.94 percentage points.

### Combined Results

| Dataset | Ordinary CNN | Sensor-Dropout CNN | Improvement |
|---|---:|---:|---:|
| MHEALTH | 62.64% | 88.58% | +25.94 pp |
| PAMAP2 | 42.34% | 53.28% | +10.94 pp |

Values represent mean test macro F1 across the three
single-location masking conditions.

Both experiments support the hypothesis that sensor-dropout
training improves average robustness to unavailable wearable
sensor measurements under the tested conditions.

Absolute scores should not be directly attributed to sensor
modalities alone because the datasets, participants and activity
definitions also differ.

## Sensor-Specific Error Analysis

For PAMAP2, chest sensor removal produced the lowest
overall macro F1-score for both models.

Examples of increased activity confusion in the ordinary CNN:

| Missing location | Actual activity | Incorrect prediction |
|---|---|---|
| Wrist | Sitting | Ascending stairs |
| Chest | Lying | Descending stairs |
| Ankle | Nordic walking | Vacuum cleaning |

Although sensor-dropout training improves average robustness,
individual activity confusions can still worsen.

Complete classification reports and confusion matrices are
included in the experimental results.

## Supplementary Transfer Learning Experiment

A within-dataset, cross-subject transfer-learning experiment
was additionally conducted using MHEALTH.

The CNN was pretrained on source participants and subsequently
fine-tuned on target training participants.

Performance was compared against a randomly initialized
target-only model using the same held-out test participants.

This experiment is supplementary to the primary comparison
between ordinary and sensor-dropout training.

## Repository Structure

```text
robust-har-sensor-dropout/
├── mhealth/
├── pamap2/
├── .gitignore
├── CITATION.cff
├── README.md
└── requirements.txt
```

### Experiments

- [MHEALTH implementation and results](mhealth/)
- [PAMAP2 implementation and results](pamap2/)

The experiment folders contain the Python notebooks,
trained model weights, numerical results and visualizations.

## Installation

Clone the repository:

```bash
git clone https://github.com/Anudeepkadiyala/robust-har-sensor-dropout.git

cd robust-har-sensor-dropout
```

Install the shared Python dependencies:

```bash
pip install -r requirements.txt
```

The notebooks can be executed using Kaggle with internet
access enabled.

Open the notebook for the desired dataset and execute the
cells sequentially.

For local execution, replace Kaggle-specific filesystem
paths with appropriate local directories.

Original participant recordings are not distributed with
this repository. The datasets are obtained from their
official sources.

## Reproducibility

The repository includes:

- Python notebooks
- Trained CNN model checkpoints
- Normalization parameters
- Training histories
- Evaluation metrics
- Confusion matrices
- Experimental figures
- Dependency information

The experiments use fixed subject partitions and a fixed
random seed.

Numerical results may vary across different hardware and
software environments.

## Limitations

- Experiments use a single fixed random seed and subject split.
- The held-out test sets contain only two participants per dataset.
- Overlapping windows are temporally correlated.
- Sensor failures are simulated through zero masking.
- Real-world hardware failures may behave differently.
- Additional sensing modalities were not independently ablated.
- Generalization to new participants remains challenging,
  particularly in PAMAP2.
- No physical robotic deployment was evaluated.

## Robotics Relevance

This research demonstrates concepts relevant to:

- Human activity recognition
- Human-robot interaction
- Multimodal sensor processing
- Robust machine learning
- Fault-tolerant perception
- Wearable computing

The experiments provide an initial investigation into
maintaining perception performance when sensor information
becomes unavailable.

## Dataset Acknowledgements

MHEALTH Dataset. UCI Machine Learning Repository.
https://doi.org/10.24432/C5TW22

Reiss, A. (2012). PAMAP2 Physical Activity Monitoring.
UCI Machine Learning Repository.
https://doi.org/10.24432/C5NW2H

Please refer to the original dataset documentation for the
associated publications and attribution requirements.

## Citation

Citation metadata for this project is available in
[CITATION.cff](CITATION.cff).

## License

The original source code developed by Team Brothers
is licensed under the MIT License.

See the [LICENSE](LICENSE) file for details.

The MHEALTH and PAMAP2 datasets remain subject to
their respective original dataset licenses.

## Authors

**Team Brothers**

- Anudeep Kadiyala
- Gayan Siddarama

MSc Robotics
University of Europe for Applied Sciences

