# en_overwatch_ner

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![spaCy](https://img.shields.io/badge/spaCy-09A3D5?style=flat&logo=spacy&logoColor=white)](https://spacy.io/)
[![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat&logo=pytorch&logoColor=white)](https://pytorch.org/)
[![RoBERTa](https://img.shields.io/badge/RoBERTa-FFD21E?style=flat&logo=huggingface&logoColor=black)](https://huggingface.co/)

A custom NER model built with spaCy and RoBERTa, specifically trained to extract Overwatch entities.

## Installation

You can install this model directly from the GitHub Releases tab using `pip`:

```bash
pip install https://github.com/mateiungureanu/en_overwatch_ner/releases/download/v1.0.0/en_overwatch_ner-1.0.0.tar.gz
```

> [!NOTE]  
> This model depends on spacy. Ensure you have a compatible version of spaCy installed in your environment.

## Usage

Once installed, you can load the model into spaCy just like any standard language model:

```python
import spacy

nlp = spacy.load("en_overwatch_ner")

doc = nlp("Tracer's Pulse Bomb Damage decreased from 6 to 5.75")

for ent in doc.ents:
    print(f"Entity: {ent.text} | Label: {ent.label_}")
```

## Architecture Configuration
The neural network architecture and hyperparameters were defined using the official spaCy quickstart configuration for a NER pipeline optimized for accuracy and with access to a GPU:
```bash
python -m spacy init config config.cfg --lang en --pipeline ner --optimize accuracy --gpu
```

## Training

This model was trained using automatically annotated Overwatch patch notes changes using distant supervision. The full machine learning pipeline and dataset are open-source and available in the [NetPatch repository](https://github.com/mateiungureanu/netpatch/tree/main/ml_pipeline).

Version 1.0.0 was trained without any human intervention in the dataset.

## Performance & Accuracy
 
The model's accuracy is tested in two stages: during training (against a held-back portion of the training data), and after training (against unseen data).

<!-- Use details for previous versions -->
<!-- <details>
  <summary><strong>Version 1.0.0 Scores</strong></summary> -->

### Validation Set
*Overall F1-Score: 97.86%*

| Entity | Precision (%) | Recall (%) | F1 Score (%) |
|--------|--------------|------------|--------------|
| **HERO** | 100.00 | 99.74 | 99.87 |
| **ABILITY** | 96.67 | 97.60 | 97.13 |
| **STAT** | 95.55 | 96.33 | 95.93 |

### Evaluation Set

| Entity | Precision (%) | Recall (%) | F1 Score (%) |
|--------|--------------|------------|--------------|
| **HERO** | 90.15 | 84.72 | 87.35 |
| **ABILITY** | 84.38 | 92.57 | 88.28 |
| **STAT** | 75.25 | 75.25 | 75.25 |

<!-- </details> -->
