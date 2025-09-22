# improve-the-accurancy-of-telecom-passenger-flow-prediction
using autoencoder,clustering algorithms and youbike data to imporve the accurancy of telecom passenger flow prediction

This repository contains the implementation of a research project that leverages **Autoencoder-based dimensionality reduction**, **clustering algorithms**, and external **YouBike rental data** to improve the accuracy of telecom pedestrian flow prediction.  

---

## 📌 Project Overview

Telecommunication data is a valuable resource for understanding pedestrian mobility patterns. However, predicting pedestrian flow with high accuracy is challenging due to noise, high dimensionality, and external influencing factors.  

In this project, we integrate:  
- **Autoencoder** → for dimensionality reduction and feature learning  
- **Clustering algorithms (DBSCAN)** → for identifying meaningful data groups  
- **SMOTE (Synthetic Minority Over-sampling Technique)** → for balancing imbalanced clusters  
- **DNN/MLP regression models (Keras, Adam optimizer, tanh activation)** → for final pedestrian flow prediction  

Additionally, **YouBike rental/return records** were incorporated to reflect the influence of incoming and outgoing populations on telecom pedestrian flow.  

---

## 📂 Repository Contents

- `notebooks/` – Jupyter notebooks demonstrating the full pipeline (Autoencoder → Clustering → SMOTE → MLP).  
- `models/` – Pre-trained models saved for inference (due to NDA restrictions).  
- `src/` – Python scripts for modularized training, evaluation, and prediction.  
- `README.md` – Project documentation (this file).  

⚠️ **Note:** The dataset used in this project is under a **Non-Disclosure Agreement (NDA)** and **cannot be shared publicly**. Only **trained models and reproducible code** are provided. Users may **simulate or substitute datasets** to experiment with the workflow.  

---

## 🚀 How to Use

1. **Clone the repository**
   ```bash
   git clone https://github.com/yourusername/telecom-pedestrian-prediction.git
   cd telecom-pedestrian-prediction
Install dependencies

    ```bash
    pip install -r requirements.txt
Load the pre-trained model

Pre-trained models are available in the models/ folder.

You can directly run predictions without retraining.

(Optional) Train with your own dataset

Prepare a dataset with pedestrian flow records (e.g., telecom, bike-sharing, or simulated data).

Adjust preprocessing scripts in src/data_preprocessing.py.

Retrain using the pipeline in the provided notebooks.

---
## 📊 Results
Baseline regression models achieved RMSE ≈ 300+.

By incorporating Autoencoder + Clustering + YouBike data + SMOTE augmentation, prediction performance improved, and RMSE was reduced closer to the target of <200.

🔒 Confidentiality Notice
This project is based on real-world telecom data. Due to a signed Confidentiality Agreement (NDA):

The original dataset cannot be published.

Only trained models, reproducible pipelines, and methodological details are provided.

Users are encouraged to simulate datasets (e.g., generate random pedestrian counts or use open mobility datasets) to explore the workflow.

📜 License
This project is released under the MIT License for the code.
The dataset remains confidential and is not part of this repository.

🙏 Acknowledgements
Telecom provider (data source, confidential).

YouBike open data for external population flow signals.

Contributors to open-source libraries: TensorFlow/Keras, scikit-learn, imbalanced-learn, etc.
