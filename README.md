# Human-Centered Explainable AI for Pneumonia Detection

**Developed by Fatemeh E. Heris**

Computer Engineering | HCI | Explainable AI | Human-AI Interaction

## Project Overview

This project is a human-centered AI research prototype designed to explore how visual explanations, confidence indicators, and interactive feedback can support human understanding and trust in AI-assisted medical image analysis.

The main motivation behind this project is to make AI predictions more understandable, transparent, and interactive for users.

## Research Motivation

Although artificial intelligence can provide predictions, users may not always understand how these decisions are made or how much they should trust them.

This prototype explores the relationship between AI explainability, uncertainty communication, and human trust.

## Research Questions

- How do visual explanations influence user trust in AI predictions?
- How does uncertainty communication affect user confidence?
- Can interactive feedback help evaluate the usefulness of AI explanations?

## Key Features

- Interactive chest X-ray analysis
- AI-generated predictions
- Grad-CAM visual explanations
- Prediction confidence visualization
- Model uncertainty communication
- Human feedback collection
- User trust evaluation
- Explanation helpfulness assessment
- Interactive research dashboard
- CSV data export

## Human-Centered Design

The interface is designed around four main stages:

1. Chest X-Ray Selection
2. AI Prediction and Visual Explanation
3. Human Feedback and Trust Evaluation
4. Research Feedback Dashboard

## Technical Implementation

- Python
- Streamlit
- TensorFlow and Keras
- EfficientNetB0
- Grad-CAM
- Pandas

## My Contributions

My work focuses on extending an existing image classification system into an interactive, human-centered research prototype.

The main contributions include interface customization, confidence and uncertainty communication, structured user feedback, trust evaluation, and research data visualization.

## Current Status

The functional prototype has been implemented and initially tested. Formal user studies and systematic evaluation are planned as future research activities.

## Future Work

- Conduct user studies.
- Evaluate perceived trust and explanation usefulness.
- Compare different explanation presentation methods.
- Investigate adaptive and personalized AI explanations.
- Improve interface usability based on user feedback.

## Limitations

This prototype is intended exclusively for educational and research purposes. It has not been clinically validated and must not be used for medical diagnosis.

## Acknowledgments

The underlying pneumonia classification model and original Grad-CAM implementation are based on the open-source project by AnkitSaxena-AI.

Original repository:
https://github.com/AnkitSaxena-AI/chest-xray-pneumonia-detection

The original project documentation and license are preserved in this repository.

## Prototype Screenshots

### 1. Homepage
![Homepage](assets/screenshot/homepage_01.png)

### 2. AI Prediction and Uncertainty
![Prediction](assets/screenshot/prediction_university_02.png)

### 3. Grad-CAM Visual Explanation
![Grad-CAM](assets/screenshot/gradcam_explanation_03.png)

### 4. Human Feedback and Trust Evaluation
![Human Feedback](assets/screenshot/feadback_04.png)

### 5. Research Feedback Dashboard
![Dashboard](assets/screenshot/research_dashboard_05.png)

*The dashboard displays demonstration data, not formal research results.*

## Dataset Attribution

Dataset: Chest X-Ray Images (Pneumonia)

Original source: Kermany et al. (2018)

https://data.mendeley.com/datasets/rscbjbr9sj/2

Kaggle dataset:

https://www.kaggle.com/datasets/paultimothymooney/chest-xray-pneumonia

License: Creative Commons Attribution 4.0 International (CC BY 4.0)

https://creativecommons.org/licenses/by/4.0/

Images are used for educational and research demonstration purposes. Images may be resized and displayed with Grad-CAM overlays.

This prototype is not intended for clinical diagnosis.