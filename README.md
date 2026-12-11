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

