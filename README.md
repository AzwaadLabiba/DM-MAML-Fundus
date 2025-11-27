# Evaluating Meta-Learning on Low Labeled Fundus Images
**Course Project – CSCE566: Data Mining Fall 2025**

This repository contains a course project that investigates the performance of Meta-Learning for retinal disease diagnosis using low-labeled fundus images. Specifically, we apply **Model-Agnostic Meta-Learning (MAML)** to evaluate whether few-shot learning can handle real medical classification tasks with limited samples.

---

### Project Objective
To evaluate if few-shot meta-learning can effectively classify retinal diseases when:
- Labeled data is scarce  
- Images are low resolution  
- Disease classes are highly imbalanced  

We compare multiple MAML variants and analyze whether meta-learning benefits real clinical imaging scenarios.

---

### Models Evaluated

| Model Variant | Description |
|--------------|-------------|
| **Vanilla MAML** | Standard MAML trained directly on fundus tasks |
| **Transfer MAML** | Uses pretrained backbone with frozen layers |
| **Partial Fine-Tuning MAML (Proposed)** | Fine-tunes only the final backbone block + classifier |
| **Random Baseline** | Expected accuracy from random guessing (20%) |

---

### Dependencies

torch
torchvision
numpy
matplotlib
Pillow
scikit-learn

---

### Team Members
Azwaad Labiba Mohiuddin,
Thirumala Maheswara Reddy Yenumula




