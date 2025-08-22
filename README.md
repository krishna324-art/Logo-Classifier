---
title: Logo Classifier
emoji: 👁
colorFrom: purple
colorTo: blue
sdk: gradio
sdk_version: 5.43.1
app_file: app.py
pinned: false
license: apache-2.0
---
🏷️ Logo Classifier

A deep learning model that can identify sportswear brand logos such as Nike, Adidas, Puma, and Reebok.

🚀 Trained with FastAI and deployed on Hugging Face Spaces using Gradio.
Check out the configuration reference at https://huggingface.co/docs/hub/spaces-config-reference

🏷️ Logo Classifier

A deep learning model that can identify sportswear brand logos such as Nike, Adidas, Puma, and Reebok.

🚀 Trained with FastAI and deployed on Hugging Face Spaces using Gradio.

🧠 Model

Framework: FastAI (built on PyTorch)

Architecture: ResNet34 pretrained on ImageNet

Training environment: Kaggle GPU (T4)

Exported model: logo_classifier.pkl

📦 Deployment

Deployed with Gradio UI on Hugging Face Spaces

Simple upload interface to test any logo image

Predicts probabilities for each class and highlights the top brand