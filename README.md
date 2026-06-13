<div align="center">

# 🛡️ Financial Fraud Detection System

### Anomaly Detection • Financial Crime Analytics • Real-Time Monitoring

<p align="center">
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white">
  <img src="https://img.shields.io/badge/TensorFlow-FF6F00?style=for-the-badge&logo=tensorflow&logoColor=white">
  <img src="https://img.shields.io/badge/Scikit--Learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white">
  <img src="https://img.shields.io/badge/Fraud_Detection-Anomaly_Analytics-success?style=for-the-badge">
</p>

<p align="center">
  <b>Isolation Forest</b> • <b>Autoencoders</b> • <b>One-Class SVM</b> • <b>Risk Monitoring</b>
</p>

</div>

---

## Overview

Financial fraud is rare, expensive, and constantly evolving.

This platform uses unsupervised and semi-supervised machine learning techniques to identify suspicious transactions in highly imbalanced financial datasets.

The system combines statistical anomaly detection, deep learning reconstruction models, and real-time monitoring to detect fraud before losses occur.

---

## Detection Pipeline

<div align="center">

```text
       Transaction Stream
                │
                ▼

        Feature Engineering
                │
                ▼

        Data Balancing
             (SMOTE)

                │
                ▼

        Detection Models

                │

      ┌─────────┼─────────┐

      ▼         ▼         ▼

 Isolation  Autoencoder  One-Class
  Forest                  SVM

      │         │         │

      └─────────┼─────────┘

                ▼

          Risk Score

                │

                ▼

       Fraud Alert Engine
```

</div>

---

## Fraud Detection Framework

<div align="center">

```text
       Normal Transactions

                 │

                 ▼

         Behaviour Model

                 │

                 ▼

      Deviation Detection

                 │

                 ▼

        Anomaly Score

                 │

                 ▼

      Fraud Probability
```

</div>

---

## Platform Modules

<table>
<tr>
<td width="50%">

### 🚨 Detection Engine

- Isolation Forest
- Autoencoders
- One-Class SVM
- Ensemble Scoring

</td>

<td width="50%">

### 📊 Monitoring

- Risk Dashboard
- Alert System
- Transaction Analytics
- Model Evaluation

</td>
</tr>
</table>

---

## Isolation Forest

Designed to isolate rare observations quickly.

<div align="center">

```text
      Transaction

            │

            ▼

      Random Splits

            │

            ▼

  Short Path Length
            │
            ▼

      Likely Fraud
```

</div>

### Interpretation

```text
Shorter Isolation Path
          │
          ▼
 Higher Anomaly Score
          │
          ▼
 Higher Fraud Risk
```

---

## Autoencoder Network

The model learns normal transaction behaviour and flags observations that reconstruct poorly.

<div align="center">

```text
     Transaction Data

             │

             ▼

         Encoder

             │

             ▼

      Latent Space

             │

             ▼

         Decoder

             │

             ▼

 Reconstruction Error

             │

             ▼

 Fraud Probability
```

</div>

---

## One-Class SVM

<div align="center">

```text
       Normal Data

             │

             ▼

 Decision Boundary

             │

      ┌──────┴──────┐

      ▼             ▼

   Inside        Outside

   Normal        Anomaly
```

</div>

Used when fraud labels are scarce or unavailable.

---

## Class Imbalance Handling

Fraud datasets often contain less than 1% fraudulent transactions.

### SMOTE Framework

<div align="center">

```text
 Minority Class
        │
        ▼

 Synthetic Samples
        │
        ▼

 Balanced Dataset
        │
        ▼

 Better Model Training
```

</div>

---

## Risk Scoring Engine

<div align="center">

```text
 Isolation Forest
          │

 Autoencoder Score
          │

 One-Class SVM
          │

          ▼

 Combined Risk Score

          │

          ▼

 Low / Medium / High
```

</div>

---

## Precision-Recall Analytics

For fraud detection, precision and recall are often more meaningful than accuracy.

<div align="center">

```text
 Predicted Fraud
         │
         ▼

 Precision

         │

         ▼

 Recall

         │

         ▼

 F1 Score
```

</div>

---

## Model Evaluation

| Metric | Purpose |
|----------|---------|
| Precision | Alert Quality |
| Recall | Fraud Capture Rate |
| F1 Score | Balanced Performance |
| ROC-AUC | Ranking Ability |
| PR-AUC | Rare Event Performance |
| Confusion Matrix | Error Analysis |

---

## Real-Time Monitoring Dashboard

<div align="center">

```text
 Transaction Feed
         │
         ▼

 Fraud Engine
         │
         ▼

 Risk Scoring
         │
         ▼

 Live Dashboard
         │
         ▼

 Alert Generation
```

</div>

---

## System Architecture

<div align="center">

```text
┌──────────────────────────┐
│ Transaction Data Stream  │
└─────────────┬────────────┘
              │
              ▼

┌──────────────────────────┐
│ Feature Engineering      │
└─────────────┬────────────┘
              │
              ▼

┌──────────────────────────┐
│ Data Balancing (SMOTE)   │
└─────────────┬────────────┘
              │
              ▼

┌──────────────────────────┐
│ Fraud Detection Layer    │
├──────────────────────────┤
│ Isolation Forest         │
│ Autoencoder              │
│ One-Class SVM            │
└─────────────┬────────────┘
              │
              ▼

┌──────────────────────────┐
│ Risk Scoring Engine      │
└─────────────┬────────────┘
              │
              ▼

┌──────────────────────────┐
│ Plotly Monitoring Layer  │
└──────────────────────────┘
```

</div>

---

## Detection Workflow

<div align="center">

```text
 Incoming Transaction

          │

          ▼

 Feature Processing

          │

          ▼

 Anomaly Detection

          │

          ▼

 Risk Scoring

          │

          ▼

 Fraud Decision

          │

          ▼

 Alert / Investigation
```

</div>

---

## Technology Stack

```text
Python
│
├── Scikit-Learn
├── TensorFlow
├── Imbalanced-Learn
├── Pandas
├── NumPy
└── Plotly Dash
```

---

## Real-World Applications

### Retail Banks

- Card Fraud Detection
- Account Monitoring
- Transaction Screening

### Payment Processors

- Real-Time Fraud Prevention
- Merchant Risk Monitoring

### Compliance Teams

- AML Investigation Support
- Financial Crime Monitoring
- Suspicious Activity Detection

---

## Quantitative Foundation

<div align="center">

```text
       Transaction Data

               │

               ▼

      Anomaly Detection

               │

      ┌────────┼────────┐

      ▼        ▼        ▼

 Isolation  Auto-   One-Class
  Forest    Encoder    SVM

      │        │        │

      └────────┼────────┘

               ▼

         Fraud Alerts
```

</div>

---

## Skills Demonstrated

✅ Fraud Detection

✅ Anomaly Detection

✅ Autoencoders

✅ Isolation Forest

✅ One-Class SVM

✅ Imbalanced Learning

✅ SMOTE

✅ Financial Crime Analytics

✅ Machine Learning

✅ Deep Learning

---

## Repository Structure

```text
financial-fraud-detection-system/
│
├── data/
│
├── preprocessing/
│   ├── smote_pipeline.py
│
├── models/
│   ├── isolation_forest.py
│   ├── autoencoder.py
│   └── oneclass_svm.py
│
├── monitoring/
│
├── dashboard/
│
├── evaluation/
│
├── notebooks/
│
└── README.md
```

---

<div align="center">

### 🛡️ Detect Anomalies • Stop Fraud • Protect Capital

*"Every fraudulent transaction looks normal until it doesn't."*

</div>
