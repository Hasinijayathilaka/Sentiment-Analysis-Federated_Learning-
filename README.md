# Privacy-Preserving Sentiment Analysis Using Federated Learning

## Overview

This project explores sentiment analysis using **federated learning**, where multiple clients can train a shared model without directly sharing their local data.

The project focuses on the use of federated learning for sentiment analysis while considering privacy challenges that can arise when sensitive user feedback is collected across different organizations or data sources.

## Research Objective

The main objective of this project was to investigate whether a sentiment analysis model could be trained collaboratively across multiple clients while keeping the training data local.

I was particularly interested in how federated learning can be combined with privacy-preserving techniques to reduce the need to centralize potentially sensitive feedback data.

## Approach

The project uses:

- **DistilBERT** for sentiment classification
- **Federated Averaging (FedAvg)** for collaborative model training
- **Differential privacy** as an additional privacy mechanism
- Multiple clients with **non-IID data**
- Multiple federated training rounds

Each client trains the model using its own local data. The model updates are then combined through federated averaging rather than directly sharing the original training data.

## Federated Learning Setup

The experiment was designed with multiple clients whose data distributions were not identical. This was used to represent a more realistic federated learning setting, where different organizations or users may have different types of feedback.

The training process followed the general steps:

1. Initialize the global model.
2. Send the model to participating clients.
3. Train the model locally on each client's data.
4. Collect the model updates.
5. Aggregate the updates using FedAvg.
6. Update the global model.
7. Repeat for multiple rounds.

## Privacy

Differential privacy was incorporated to study how additional privacy protection could be applied during federated training.

The goal was not only to avoid directly sharing the original data, but also to consider the privacy risks associated with sharing model updates.

## Technologies

- Python
- PyTorch
- Hugging Face Transformers
- DistilBERT
- Federated Learning
- Differential Privacy
- NLP

## Repository Contents

```text
.
└── privacy_preserving_sentiment_analysis.ipynb
```

The Jupyter Notebook contains the implementation, experiments, and results.

## Research Output

This work was presented as:

**“Privacy-Preserving Sentiment Analysis Using Federated Learning for Customer Feedback Systems”**

Conference proceedings: **ASBIRES 2025**

## Author

**Hasini Jayathilaka**

BSc (Joint Major) Computing and Information Systems and Mathematics  
Wayamba University of Sri Lanka
