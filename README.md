
# Movement Recognition When a Wearable Sensor Drops Out

![Python](https://img.shields.io/badge/Python-ML-blue)
![PyTorch](https://img.shields.io/badge/Framework-PyTorch-orange)
![Dataset](https://img.shields.io/badge/Dataset-MHEALTH-green)
![Status](https://img.shields.io/badge/Experiments-Completed-brightgreen)

## Project Information

| Field | Details |
|---|---|
| Project | 29 |
| Team | Brothers |
| Authors | Anudeep Kadiyala, Gayan Siddarama |
| University | University of Europe for Applied Sciences |
| Programme | MSc Robotics |
| Module | Pattern Recognition |
| Instructor | Prof. Raja Hashim Ali |

## Abstract

This project investigates the robustness of
one-dimensional convolutional neural networks
for human activity recognition when individual
wearable sensor locations become unavailable.

Ordinary CNN training is compared with
sensor-dropout training using the MHEALTH
dataset under controlled sensor-masking
conditions.

The sensor-dropout CNN achieved a mean masked
macro F1-score of 88.58%, compared with 62.64%
for the ordinary CNN, representing an
improvement of 25.94 percentage points.

## Research Objectives

- Develop a 1D CNN for human activity recognition.
- Investigate robustness under wearable sensor failure.
- Compare ordinary and sensor-dropout training.
- Identify activity-specific sensor dependencies.
- Analyse increased confusion between activities.
- Investigate cross-subject transfer learning.

## Dataset

The MHEALTH dataset is obtained from the UCI
Machine Learning Repository.

[Official MHEALTH Dataset](https://archive.ics.uci.edu/dataset/319/mhealth+dataset)

### Experimental Configuration

| Parameter | Value |
|---|---|
| Participants | 10 |
| Activity classes | 12 |
| Sensor locations | 3 |
| Selected channels | 9 |
| Sampling frequency | 50 Hz |
| Window duration | 2 seconds |
| Window overlap | 50% |
| Training windows | 4,047 |
| Validation windows | 1,310 |
| Testing windows | 1,327 |

The selected sensor locations are:

- Chest
- Right wrist
- Left ankle

Only tri-axial acceleration measurements are
used in the primary experiment.

## Methodology

1. Dataset acquisition and verification.
2. Exploratory data analysis.
3. Subject-disjoint data splitting.
4. Fixed-length time-series segmentation.
5. Training-only channel normalization.
6. Custom 1D CNN development.
7. Ordinary CNN training.
8. Sensor-dropout CNN training.
9. Controlled sensor-location masking.
10. Activity-specific error analysis.
11. Cross-subject transfer learning.

## CNN Architecture

The neural network consists of:

- Three 1D convolutional blocks.
- Batch normalization.
- ReLU activation.
- Max pooling.
- Global average pooling.
- Feature dropout.
- Fully connected classification layer.

Both primary CNN models use identical architectures.

## Training Configuration

| Hyperparameter | Value |
|---|---|
| Optimizer | Adam |
| Learning rate | 0.001 |
| Batch size | 64 |
| Training epochs | 20 |
| Weight decay | 0.0001 |
| Feature dropout | 0.3 |
| Sensor-dropout probability | 0.5 |
| Random seed | 42 |
| Loss function | Cross-entropy |

## Experimental Results

### Test Macro F1-score (%)

| Condition | Ordinary CNN | Sensor-Dropout CNN |
|---|---:|---:|
| All sensors | 83.55 | 98.48 |
| Chest masked | 70.46 | 95.27 |
| Wrist masked | 59.08 | 79.11 |
| Ankle masked | 58.38 | 91.36 |
| Mean masked F1 | 62.64 | 88.58 |

Sensor-dropout training improved the mean
missing-sensor macro F1-score by 25.94
percentage points in the evaluated split.

### Model Comparison

![Model Comparison](results/07_test_model_comparison.png)

### Sensor Degradation

![Sensor Degradation](results/08_sensor_degradation.png)

### Activity-Specific Performance

![Per-Class F1](results/10_per_class_f1_heatmaps.png)

### Transfer Learning

![Extended Model Comparison](results/11_extended_model_comparison.png)

## Key Findings

- Sensor-dropout training improved performance
  under all four evaluated sensor conditions.
- Ankle removal produced the greatest improvement
  over ordinary training.
- Wrist removal remained the most challenging
  condition for the sensor-dropout model.
- Cross-subject transfer learning demonstrated
  mixed positive and negative transfer.
- Sensor-dropout training improved robustness
  without increasing model architecture size.

## Repository Structure

    robust-har-sensor-dropout/
    ├── docs/
    ├── models/
    ├── notebooks/
    ├── results/
    ├── requirements.txt
    ├── CITATION.cff
    └── README.md

## Reproducing the Experiment

### Recommended Environment

Kaggle Notebooks with Python and PyTorch.

1. Download the original MHEALTH dataset.
2. Create a Kaggle Notebook.
3. Attach the extracted MHEALTH dataset.
4. Open or import the provided Jupyter notebook.
5. Run all notebook cells sequentially.

The notebook automatically generates trained
model checkpoints, evaluation metrics,
classification reports and research figures.

### Local Dependencies

Install the required Python packages using:

    pip install -r requirements.txt

Local execution requires adapting the
Kaggle-specific input and output paths.

## Research Limitations

- Single subject-disjoint experimental split.
- Single random seed.
- Two independent test participants.
- Correlation between overlapping windows.
- Simulated rather than physical sensor failure.
- Accelerometer-only primary experiment.
- Within-dataset cross-subject transfer learning.

The reported results describe this experimental
configuration and do not establish universal
or statistically significant superiority.

## Future Work

- Repeated subject-disjoint evaluation.
- Multiple random seed experiments.
- Leave-one-subject-out validation.
- Cross-dataset transfer learning.
- Intermittent sensor failure simulation.
- Robust multisensor robotic perception.

## Applications in Robotics

The research investigates principles applicable to
fault-tolerant robotic perception, multisensor
fusion, human-robot interaction and wearable
intelligence.

## Authors

- Anudeep Kadiyala
- Gayan Siddarama

Team Brothers — MSc Robotics.

## Citation

Please refer to CITATION.cff for citation
information.

## Acknowledgements

The authors acknowledge the University of Europe
for Applied Sciences, Prof. Raja Hashim Ali
and the creators of the MHEALTH dataset.

