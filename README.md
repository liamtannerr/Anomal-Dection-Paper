## Project Overview

This repository contains a PyTorch implementation of EfficientAD, a lightweight and highly accurate visual anomaly detection architecture. Originally developed for the ECE 471 course, this project demonstrates how to identify structural and textural defects in images without relying on computationally expensive, large pre-trained backbone networks. The model was trained using A100 GPUs and evaluated across three distinct image datasets: screws, capsules, and pasta[cite: 1].

### Key Features & Methodology

To minimize inference latency, the architecture utilizes a Patch Description Network (PDN) comprising four convolutional layers and two average pooling layers. The framework employs a student-teacher network approach to detect local texture anomalies, alongside a convolutional autoencoder designed to identify global structural missing elements. 

During inference, the model automatically generates normalized, combined anomaly maps that highlight specific regions where the student network's output diverges from that of the teacher or the autoencoder[cite: 1]. Through our evaluation, the model achieved strong AU-ROC and F1 scores on the screws and capsules datasets, while the performance on the pasta dataset highlighted the framework's dependency on sufficient and consistent training data.
