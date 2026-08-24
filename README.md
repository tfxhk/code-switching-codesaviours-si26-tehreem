# code-switching-codesaviours-si26-tehreem

# Code-Switching Language Identification

A language identification model that detects the language of code-switched text, particularly mixed **English, Urdu, and Roman Urdu** sentences.

## Problem

People often mix multiple languages in a single sentence, especially while communicating through social media and messaging platforms. Traditional language identification systems may struggle with these mixed-language sentences. This project aims to identify the language or language combination used in code-switched text.

## HuggingFace Demo

**Live Demo:** https://huggingface.co/tfxhk/code-switching-codesaviours-si26-tehreem/tree/main

The deployed application allows users to enter a sentence and predicts the language used in the input.

## How It Works

The model is trained on a custom dataset containing code-switched sentences. The input text is processed and passed to the trained language identification model, which analyzes the text and predicts its language category. The trained model is deployed on HuggingFace so it can be tested directly through a web interface.

## Results

The model was evaluated on the prepared code-switching dataset.

**Accuracy:** 0.99

The model was able to identify different language patterns in mixed-language text and was successfully deployed as a HuggingFace application.

## Installation

Clone the repository and install the required dependencies:

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
cd YOUR_PROJECT_FOLDER

pip install pandas numpy scikit-learn
pip install streamlit
```

Run the application using:

```bash
streamlit run app.py
```

## Credits

**Built by:** Hafiza Tehreem Fatima
**Program:** Code Saviours SI-26 Internship
**Year:** 2026

This project was developed as part of the **Code Saviours SI-26 Final Project**.
