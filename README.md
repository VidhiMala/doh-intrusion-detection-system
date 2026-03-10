# DNS-over-HTTPS Intrusion Detection System

This project implements a Machine Learning based Intrusion Detection System (IDS) to detect DNS-over-HTTPS (DoH) attacks from network traffic datasets.

## Overview
DNS-over-HTTPS encrypts DNS traffic, making it difficult for traditional security systems to inspect malicious activity. This project develops a two-stage machine learning pipeline to identify DoH traffic and classify malicious activity.

## Methodology
The system follows a two-stage classification pipeline:

Stage 1: Detect DNS-over-HTTPS traffic vs normal DNS traffic.

Stage 2: Classify detected DoH traffic into benign or malicious categories.

## Features
- Network traffic feature extraction
- Machine learning classification models
- Detection of malicious DNS tunneling tools
- Model evaluation using accuracy, precision, recall, and F1-score

## Technologies Used
- Python
- Scikit-learn
- Pandas
- NumPy
- Matplotlib

## Dataset
The dataset contains DNS network traffic including:
- DoH traffic
- Non-DoH traffic
- Benign activity
- Malicious tunneling traffic

## Results
The system evaluates model performance using standard metrics including accuracy, precision, recall, and F1-score.

## Author
Vidhi Mala
B.Tech Computer Science (AI/ML)
