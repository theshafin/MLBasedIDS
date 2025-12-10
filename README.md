# Hybrid Intrusion Detection Models for Network Security

This project evaluates four machine learning models (two supervised and two unsupervised) to determine the strongest performer in each category. The best supervised and unsupervised models are then combined into a multi-stage hybrid IDS capable of detecting attacks (binary anomaly detection) and classifying them into specific attack categories (multi-class classification).

---

## Overview

The project explores how different ML approaches perform on intrusion detection tasks and addresses a common research gap: most studies evaluate models independently, but do not build hybrid systems that combine anomaly detection with attack classification. This project creates a practical multi-stage IDS architecture that mirrors real SOC workflows.

---

## Project Goals

- Evaluate multiple ML models for intrusion detection  
- Compare supervised vs. unsupervised performance  
- Identify the best model in each category  
- Create a hybrid IDS that performs both detection and classification  
- Improve overall detection accuracy and reduce false positives  

---

## Models Evaluated

### Supervised Models
- Random Forest (RF)  
- Recurrent Neural Network (RNN)

### Unsupervised Models
- Isolation Forest (iForest)  
- Deep Autoencoder (AE)

---

## Model Selection Summary

- **Best unsupervised model:** Autoencoder but for hybrid model we used Isolation Forest Model 
- **Best supervised model:** Random Forest  

These two models form the basis of the hybrid IDS.

---

## Hybrid Multi-Stage Architecture

### Stage 1: Anomaly Detection (Unsupervised)

A isolation forest is trained solely on normal traffic and learns to reconstruct benign patterns. Incoming traffic that produces high reconstruction error is flagged as malicious.

### Stage 2: Attack Classification (Supervised)

All traffic flagged as malicious is passed to the Random Forest classifier, which assigns the traffic to an attack category. This improves interpretability and supports downstream incident response workflows.

### Benefits of the Hybrid Approach

- Reduces false positives  
- Improves overall accuracy  
- Separates detection from classification for cleaner analysis  
- Handles both known and unknown attacks more effectively  

---

## Dataset

The dataset contains benign traffic and multiple modern attack categories, including:

- DDoS  
- Port Scans  
- Brute Force  
- Web Attacks  
- Infiltration  

All data was preprocessed using:

- Missing value handling  
- Feature normalization  
- Encoding of categorical variables  
- Train/test splitting  

---

## Methodology

1. Clean and preprocess dataset  
2. Train supervised models using full labeled dataset  
3. Train unsupervised models using only normal traffic  
4. Evaluate each of the four models  
5. Select the strongest supervised and unsupervised models  
6. Build the hybrid IDS pipeline  
7. Measure final performance on detection and classification tasks  

---

## Results Summary

- **Isolation Forest:** Fast but weaker on subtle anomalies  
- **Autoencoder:** Best anomaly detection and reconstruction-based scoring  
- **Random Forest:** Strongest multi-class classifier  
- **RNN:** Good sequential learning but slower and less consistent  

The **hybrid system** demonstrated improved detection accuracy and more reliable attack classification compared to standalone models.

---


