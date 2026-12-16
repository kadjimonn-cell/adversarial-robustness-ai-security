# The Digit That Lied: How an AI Can Be Fooled by Changes a Human Barely Sees, and What Defenders Should Do About It

**Research Paper No. 07**

**Author:** Adjimon Kouatonou, MBA, Mercy University

**ORCID:** https://orcid.org/0009-0005-5500-4919

**Date:** December 10, 2026 | **Pages:** 1-8 (8 pages) | **Type:** Working paper

**DOI:** [10.5281/zenodo.25068910](https://doi.org/10.5281/zenodo.25068910)

**Notebook:** [Open in Google Colab](https://colab.research.google.com/drive/1u1I5YfC9ql5WTSHOMdjb5CtS26cb7gFb?usp=sharing)

## Abstract

This repository is the companion code for the paper above, published on Zenodo. A multilayer perceptron (MLP) trained on the scikit-learn `load_digits` dataset (1,797 handwritten digits; 1,347 training and 450 test digits) achieved 98.44% clean accuracy (443/450), but fell to 48.44% under a Fast Gradient Sign Method (FGSM) adversarial attack at epsilon 0.10.

FGSM accuracy was 94.00% at epsilon 0.02, 82.44% at epsilon 0.05, 64.67% at epsilon 0.08, 48.44% at epsilon 0.10, 15.11% at epsilon 0.15, 1.78% at epsilon 0.20, and 0.00% at epsilon 0.30. At epsilon 0.10, random noise retained 96.44%, input quantization recovered accuracy to 76.67%, and careless adversarial training fell to 11.11% under an adaptive attack.

## Repository contents

- `adversarial_robustness_digits.ipynb` - companion Jupyter notebook
- `CITATION.cff` - citation metadata
- `LICENSE` - CC BY 4.0

## How to run

Open the notebook in [Google Colab](https://colab.research.google.com/drive/1u1I5YfC9ql5WTSHOMdjb5CtS26cb7gFb?usp=sharing), or download `adversarial_robustness_digits.ipynb` from this repository and run it in Jupyter.

## Keywords

adversarial machine learning, AI security, cybersecurity, FGSM, adversarial robustness, Zero Trust, multilayer perceptron, load_digits, input quantization, adversarial training

## Citation

Kouatonou, Adjimon (2026). *The Digit That Lied: How an AI Can Be Fooled by Changes a Human Barely Sees, and What Defenders Should Do About It*. Zenodo. https://doi.org/10.5281/zenodo.25068910

## Verified links

- Zenodo: https://zenodo.org/records/25068910
- GitHub: https://github.com/kadjimonn-cell/adversarial-robustness-ai-security
- Colab: https://colab.research.google.com/drive/1u1I5YfC9ql5WTSHOMdjb5CtS26cb7gFb?usp=sharing
- ResearchGate: https://www.researchgate.net/publication/419149409_The_Digit_That_Lied_When_9844_Accuracy_Falls_to_4844
- Academia.edu: https://www.academia.edu/183970583/The_Digit_That_Lied_How_an_AI_Can_Be_Fooled_by_Changes_a_Human_Barely_Sees_and_What_Defenders_Should_Do_About_It
- LinkedIn Article / Newsletter: https://www.linkedin.com/pulse/digit-lied-how-ai-can-fooled-changes-human-barely-sees-kouatonou--ecirc/
- LinkedIn announcement: https://www.linkedin.com/feed/update/urn:li:ugcPost:7536880965688860673/
- Medium: https://medium.com/@adjimonkouatonou/the-digit-that-lied-how-an-ai-can-be-fooled-by-changes-a-human-barely-sees-and-what-defenders-2002f88e6253
- ORCID: https://orcid.org/0009-0005-5500-4919
- Google Scholar: https://scholar.google.com/citations?user=yf0qPNsAAAAJ&hl=en
- Research hub: https://kadjimonn-cell.github.io/
