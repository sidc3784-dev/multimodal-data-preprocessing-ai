# Multimodal Data Preprocessing for AI Applications

## Project Overview
This project implements reproducible, end-to-end preprocessing pipelines across four distinct data modalities—**text, surface images, vibration signals, and hourly energy time-series**—to prepare raw, noisy datasets for downstream AI and machine learning models.

## Key Pipelines & Workflows

### 1. Natural Language Processing (Customer Support Messages)
* **Quality Assessment:** Audited message records for missing values, duplicates, and structural text anomalies.
* **Reusable Text Cleaning:** Built modular preprocessing functions to standardize text while retaining original messages for side-by-side comparison.
* **Feature Representation & Privacy:** Converted cleaned text into multiple numerical vector representations and evaluated meaning-preservation trade-offs alongside PII/privacy protection strategies.

### 2. Computer Vision & Signal Processing (Surface Images & Machine Vibrations)
* **Image Standardization:** Validated file manifests, inspected dimensions and color channels, standardized image shapes/pixel arrays, and applied class-preserving transformations.
* **Vibration Signal Conditioning:** Inspected ordered sensor recordings for anomalies and spikes, applied signal filtering, and compared pre- and post-filtering statistical summaries.

### 3. Time-Series Engineering (Hourly Energy Consumption)
* **Timestamp Regularization:** Constructed regular hourly time indices, distinguishing missing sensor readings from absent timestamps.
* **Feature Engineering & Chronological Evaluation:** Created lag and time-based features, established a baseline forecast using strictly chronological splits (preventing data leakage), and evaluated forecast error metrics.

## Repository Contents
* **Jupyter Notebook:** Complete executable code, diagnostic plots, and analytical explanations across all three sections.
* **Processed Outputs:** Cleaned text CSVs, numerical text feature tables, standardized image arrays, filtered vibration signal data, and regularized time-series tables.

## Tech Stack
* **Language:** Python
* **Libraries:** Pandas, NumPy, Scikit-learn, Matplotlib
