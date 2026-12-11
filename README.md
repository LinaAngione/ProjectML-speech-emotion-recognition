# Speech Emotion Recognition

Course project for *Machine Learning for Vision and Multimedia* at Politecnico di Torino.

The project develops a speech emotion recognition system using a Convolutional Recurrent Neural Network (CRNN). The model uses CNN layers to extract features from spectrograms and GRU layers to model temporal information.

## Experiments

### Phase 1 — Speaker-dependent

The model is trained and evaluated on the RAVDESS dataset using a speaker-dependent evaluation protocol.

**Utterance-level test accuracy: 94.23%**

### Phase 2 — Speaker-independent

The model is trained using the training data from RAVDESS and CREMA-D. Validation and test data come from speakers held out from the RAVDESS training set.

**Utterance-level test accuracy: 72.50%**

The two accuracies come from different evaluation protocols and should not be compared directly.

## Repository structure

- `fase1/` — Phase 1 notebook and model weights.
- `fase2/` — Phase 2 notebook and model weights.
- `Additional Materials/` — training curves and confusion matrices.
- `experimental/` — earlier notebooks and exploratory experiments.
- `Speech Emotion Recognition-Angione_dellaCorte_Ghionda.pdf` — project report.
- `Sample ML spreadsheet.xlsx` — supplementary project file.

## Data and execution

The RAVDESS and CREMA-D datasets are not included in this repository. Before running the notebooks, obtain the datasets and update the paths to match your environment.
