# Intrusion Detection System for VANET

## Overview
This project implements a Machine Learning-based Intrusion Detection System (IDS) specifically designed for Vehicular Ad-hoc Networks (VANET). The system employs multiple classification algorithms to detect various types of network attacks with high accuracy.

### VANET Architecture

![VANET Architecture](vanet_architecture.png)

VANET enables vehicle-to-vehicle (V2V) and vehicle-to-infrastructure (V2I) communication, creating a dynamic network that improves road safety and traffic efficiency. However, this connectivity also introduces security vulnerabilities, making intrusion detection systems critical for protecting vehicular networks.

## Features
- **Multi-class Attack Detection**: Detects 7 types of traffic including:
  - BENIGN (Normal traffic)
  - DoS (Denial of Service)
  - PortScan
  - BruteForce
  - WebAttack
  - Bot
  - Infiltration

- **Advanced Data Preprocessing**:
  - Z-score normalization
  - K-means clustering-based sampling
  - Label encoding
  - Missing value handling

- **Multiple ML Algorithms**:
  - Decision Tree Classifier
  - Random Forest Classifier
  - Extra Trees Classifier
  - XGBoost Classifier

## Workflow Diagram

![Data Workflow](workflow_diagram.png)

The above diagram illustrates the complete data flow of the IDS system, from raw dataset input to final performance evaluation.

## Dataset
The system uses the **CICIDS2017 dataset**, a comprehensive network traffic dataset containing both benign and malicious flows. The dataset includes 78 network flow features extracted from captured traffic.

### Attack Distribution
- BENIGN: 22,731 samples
- DoS: 19,035 samples
- PortScan: 7,946 samples
- BruteForce: 2,767 samples
- WebAttack: 2,180 samples
- Bot: 1,966 samples
- Infiltration: 36 samples

## Methodology

### 1. Data Preprocessing
- **Normalization**: Z-score standardization applied to all numerical features
- **Missing Values**: Filled with zeros
- **Label Encoding**: Categorical labels converted to numerical format

### 2. Data Sampling
- **K-means Clustering**: Applied MiniBatchKMeans with 1000 clusters for efficient sampling
- **Stratified Sampling**: Maintains class distribution while reducing dataset size
- Minority classes retained completely
- Majority classes sampled proportionally from each cluster

### 3. Model Training
Multiple machine learning algorithms are trained and evaluated:
- Individual model performance assessment
- Comparison across different algorithms
- Evaluation using standard metrics (Accuracy, Precision, Recall, F1-Score)

### 4. Performance Evaluation
- Confusion Matrix visualization
- Classification reports
- Individual accuracy scores for each algorithm
- ROC-AUC analysis

## File Structure
```
mtp/
├── MTechpro.ipynb          # Main implementation notebook
├── CICIDS2017_sample.csv   # Dataset file
├── README.md               # This file
└── *.pdf                   # Research papers and references
```

## Requirements
```python
numpy
pandas
seaborn
matplotlib
scikit-learn
xgboost
google-colab (for Google Drive integration)
```

## Installation

1. Clone or download this repository
2. Install required dependencies:
```bash
pip install numpy pandas seaborn matplotlib scikit-learn xgboost
```

## Usage

### Running in Google Colab
1. Upload the notebook `MTechpro.ipynb` to Google Colab
2. Upload the dataset `CICIDS2017_sample.csv` to your Google Drive
3. Update the dataset path in the first cell:
```python
df = pd.read_csv('/content/drive/MyDrive/CICIDS2017_sample.csv')
```
4. Run all cells sequentially

### Running Locally
1. Open `MTechpro.ipynb` in Jupyter Notebook
2. Update the dataset path to your local path:
```python
df = pd.read_csv('path/to/CICIDS2017_sample.csv')
```
3. Comment out the Google Drive mount cell
4. Execute all cells in order

## Implementation Steps

1. **Data Loading**: Load CICIDS2017 dataset
2. **Exploratory Analysis**: Examine label distribution and feature statistics
3. **Preprocessing**: Normalize features and handle missing values
4. **Sampling**: Apply K-means clustering for efficient data sampling
5. **Model Training**: Train Decision Tree, Random Forest, Extra Trees, and XGBoost
6. **Evaluation**: Generate performance metrics and visualizations
7. **Comparison**: Compare algorithm performance

## Key Hyperparameters

### K-means Clustering
- Number of clusters: 1000
- Algorithm: MiniBatchKMeans (for efficiency)
- Random state: 0

### Train-Test Split
- Test size: Configuration specified in notebook
- Random state: For reproducibility

## Results
The system provides:
- Confusion matrices for each classifier
- Classification reports with precision, recall, and F1-scores
- Individual accuracy metrics for each algorithm
- Comparative analysis across models

## Applications
- **VANET Security**: Protecting vehicular communication networks
- **Real-time Threat Detection**: Identifying malicious activities in vehicle networks
- **Network Traffic Monitoring**: Analyzing and classifying network flows
- **Cyber Attack Prevention**: Proactive security measures for connected vehicles

## Future Enhancements
- Deep learning models (CNN, LSTM, GRU)
- Real-time detection capabilities
- Ensemble methods and stacking
- Feature selection optimization
- Deployment on edge devices for VANET

## References
See the included PDF files for research papers and background literature on:
- Intrusion Detection Systems
- VANET security
- Machine Learning for cybersecurity
- DDoS attack detection
- IoT and smart vehicle security

## License
This project is for educational and research purposes.

## Author
M.Tech Research Project

## Acknowledgments
- CICIDS2017 dataset creators
- scikit-learn and XGBoost communities
- Research papers referenced in the project directory
