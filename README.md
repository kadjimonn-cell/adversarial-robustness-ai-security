# The Digit That Lied: How an AI Can Be Fooled by Changes a Human Barely Sees, and What Defenders Should Do About It

**Author:** Adjimon Kouatonou

**DOI:** [10.5281/zenodo.25068910](https://doi.org/10.5281/zenodo.25068910)

**Notebook:** [Open in Google Colab](https://colab.research.google.com/drive/1u1I5YfC9ql5WTSHOMdjb5CtS26cb7gFb?usp=sharing)

## Abstract

This repository is the companion code for the paper above, published on Zenodo. The work shows how an AI image classifier can be fooled by adversarial changes that a human barely sees. Using the Fast Gradient Sign Method (FGSM), small, carefully chosen perturbations to digit images cause the model's accuracy to fall from 98.44% to 48.44%, even though the altered digits still look essentially the same to a person. The paper explains why this happens and what defenders should do about it, including practical directions for testing model robustness and strengthening AI systems against adversarial attacks.

## Repository contents

- `adversarial_robustness_digits.ipynb` — the companion Jupyter notebook demonstrating the FGSM adversarial attack and the resulting drop in accuracy.

## How to run

Open the notebook in [Google Colab](https://colab.research.google.com/drive/1u1I5YfC9ql5WTSHOMdjb5CtS26cb7gFb?usp=sharing), or download `adversarial_robustness_digits.ipynb` from this repository and run it in Jupyter.

## Keywords

adversarial robustness, AI security, adversarial examples, FGSM, Fast Gradient Sign Method, machine learning security, deep learning, model defenses

## Citation

Kouatonou, Adjimon (2026). *The Digit That Lied: How an AI Can Be Fooled by Changes a Human Barely Sees, and What Defenders Should Do About It*. Zenodo. https://doi.org/10.5281/zenodo.25068910

LinkedIn Article: https://www.linkedin.com/pulse/digit-lied-how-ai-can-fooled-changes-human-barely-sees-kouatonou--ecirc/


## Research Paper No. 07: verified results and links

Research Paper No. 07. Adjimon Kouatonou, MBA, Mercy University. ORCID: https://orcid.org/0009-0005-5500-4919. DOI: https://doi.org/10.5281/zenodo.25068910.

Model and data: a multilayer perceptron (MLP) trained on the scikit-learn load_digits dataset (1,797 handwritten digits; 1,347 training and 450 test digits). Clean test accuracy was 98.44%. FGSM accuracy was 94.00% at epsilon 0.02, 82.44% at epsilon 0.05, 64.67% at epsilon 0.08, 48.44% at epsilon 0.10, 15.11% at epsilon 0.15, 1.78% at epsilon 0.20, and 0.00% at epsilon 0.30. At epsilon 0.10, random noise retained 96.44%, input quantization recovered accuracy to 76.67%, and careless adversarial training fell to 11.11% under an adaptive attack.

- Zenodo (Working paper): https://doi.org/10.5281/zenodo.25068910
- GitHub: https://github.com/kadjimonn-cell/adversarial-robustness-ai-security
- Colab: https://colab.research.google.com/drive/1u1I5YfC9ql5WTSHOMdjb5CtS26cb7gFb?usp=sharing
- ResearchGate: https://www.researchgate.net/publication/419149409
- LinkedIn: https://www.linkedin.com/pulse/digit-lied-how-ai-can-fooled-changes-human-barely-sees-kouatonou--ecirc/
- Medium: https://medium.com/@adjimonkouatonou/the-digit-that-lied-how-an-ai-can-be-fooled-by-changes-a-human-barely-sees-and-what-defenders-2002f88e6253
- ORCID: https://orcid.org/0009-0005-5500-4919

Additional keywords: multilayer perceptron, load_digits, input quantization, adversarial training, model robustness, cybersecurity, Zero Trust.
