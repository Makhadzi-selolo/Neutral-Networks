# Neutral-Networks
# Slogan Classifier and Generator

A capstone project implementing LSTM (Long Short-Term Memory) neural networks to generate industry-specific business slogans and classify industries from existing slogans.

## Project Overview

This project consists of two main components:

1. **Slogan Generator**: An LSTM model trained to generate creative slogans for businesses based on their industry
2. **Industry Classifier**: A classifier model trained to predict the industry of a business from its slogan

## Dataset

The project uses a slogan dataset (`slogan-valid.csv`) containing:
- **Company descriptions** (`desc`): Business descriptions
- **Slogans** (`output`): Company slogans
- **Industries** (`industry`): Business industry categories
- **Company information**: URLs, aliases, and other metadata

The dataset includes 5,346 records with various industry types (e.g., computer hardware, financial services, health & wellness, internet, etc.).

## Technologies & Libraries

- **TensorFlow/Keras**: Deep learning framework for building LSTM models
- **spaCy**: Natural language processing for text tokenization and lemmatization
- **Pandas**: Data manipulation and analysis
- **NumPy**: Numerical computing
- **Scikit-learn**: Machine learning utilities (train-test split, preprocessing)

### Environment Setup

This notebook is designed to run on **Google Colab**, but can be adapted for local machines.

**For local setup**, install spaCy:
```bash
pip install spacy
python -m spacy download en_core_web_sm
