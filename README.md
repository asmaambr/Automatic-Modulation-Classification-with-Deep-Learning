# Automatic Modulation Classification with Deep Learning

This project explores automatic modulation classification (AMC) for wireless communication signals using the DeepSig RadioML RML2016.10a dataset. The main notebook performs data exploration, signal visualization, leakage-aware dataset splitting, and training/evaluation of a VT-CNN2 baseline model.

## Project Work

### Phase 1

The first phase covers:

1. **Dataset loading and description**
   - Loads I/Q radio signal frames from the RML2016.10a dictionary.
   - Examines modulation classes, SNR levels, frame counts, and data types.
   - Checks for invalid values, repeated frames, and signal-energy behavior.

2. **Signal visualization and analysis**
   - Displays I and Q components in the time domain.
   - Visualizes signals in the I/Q constellation plane and frequency domain.
   - Compares modulation families across several SNR levels.

3. **VT-CNN2 baseline**
   - Creates stratified training, validation, and test sets by modulation and SNR.
   - Normalizes frames and prepares I/Q data for classification.
   - Trains the VT-CNN2 convolutional neural network with early stopping.
   - Reports accuracy, macro-F1, confusion matrices, per-SNR performance, and computational cost.

## Dataset Requirement

The dataset file is **not included in this repository**. Download `RML2016.10a_dict.pkl` and place it directly in the project root directory:

```text
Automatic-Modulation-Classification-with-Deep-Learning/
├── AMC_Phase1_Notebook.ipynb
├── RML2016.10a_dict.pkl
├── README.md
└── outputs_phase1/
```

The notebook expects the file at this location by default:

```python
RML2016.10a_dict.pkl
```

A different path can be provided through the `RML_PATH` environment variable.

## Environment

The notebook uses:

- Python
- Jupyter Notebook
- NumPy
- pandas
- Matplotlib
- seaborn
- SciPy
- scikit-learn
- TensorFlow / Keras

## Running the Notebook

1. Create and activate a Python environment.
2. Install Jupyter and the required Python libraries:

```bash
pip install jupyter numpy pandas matplotlib seaborn scipy scikit-learn tensorflow
```

3. Download `RML2016.10a_dict.pkl` and place it in the project root.
4. Start Jupyter:

```bash
jupyter notebook
```

5. Open `AMC_Phase1_Notebook.ipynb` and run the cells from top to bottom.

## Output Files

The notebook writes results to `outputs_phase1/`, including:

- Classification reports
- Accuracy-versus-SNR results
- Confusion matrices
- Training history
- Label mappings
- Split indices
- VT-CNN2 model and weights
- Computational cost measurements
- Experiment summary

## Dataset Information

This project uses the DeepSig RadioML RML2016.10a dataset, which contains 11 modulation types across 20 SNR levels. Each I/Q frame contains 128 complex-valued baseband samples represented as two real-valued channels.
