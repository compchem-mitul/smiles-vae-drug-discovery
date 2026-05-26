# Generative Drug Discovery: SMILES VAE + Property-Guided Generation

A self-contained learning project that builds a molecular variational autoencoder (VAE) on SMILES strings from scratch in PyTorch, then uses the learned latent space for property-guided generation of novel drug-like molecules.

Built as a hands-on exercise to learn generative AI for drug discovery, starting from a computational chemistry background. The full pipeline runs on a free Google Colab T4 in a few hours.

## What's in here

A single Colab-ready notebook (`smiles_vae_drug_discovery.ipynb`) that walks through:

1. Downloading and cleaning the **ZINC 250k** dataset with RDKit
2. Atom-wise **SMILES tokenization**
3. Building a **GRU-based VAE** in PyTorch (~5.3M parameters)
4. Training with **KL annealing** to avoid posterior collapse
5. Evaluating generation quality via **validity / uniqueness / novelty**
6. Training a **post-hoc MLP property predictor** on the latent space (logP, QED)
7. **Gradient-based latent-space optimization** toward target properties
8. **UMAP visualization** of the latent space colored by drug-likeness

## Results from the training run

| Metric | Value |
|---|---|
| Trainable parameters | ~5.29M |
| Training epochs | 28 |
| Final reconstruction CE | ~2.6 (from 47.9 at start) |
| Generation validity | 56.7% |
| Unique novel molecules generated | 1,134 |
| Property predictor R² (logP) | 0.76 |
| Property predictor R² (QED) | 0.70 |
| Best optimized molecule (QED) | 0.94 |

The UMAP of the latent space shows clear regional enrichment by drug-likeness, confirming the property predictor's gradients carry meaningful signal for guided generation.

## How to run

The notebook is designed to run end-to-end on a free Colab T4 GPU. No local setup required.

1. Open `smiles_vae_drug_discovery.ipynb` in [Google Colab](https://colab.research.google.com/)
2. **Runtime → Change runtime type → T4 GPU**
3. Run all cells top to bottom (~2–4 hours on free tier)

All dependencies (PyTorch, RDKit, UMAP) install in the first cell.

## Stack

- **PyTorch** — model and training
- **RDKit** — molecule parsing, validity checks, property calculation (logP, QED)
- **UMAP** — latent-space visualization
- **Dataset** — ZINC 250k (downloaded inside the notebook)

## Background and learning notes

This notebook focuses on the classic Gómez-Bombarelli-style SMILES VAE — a useful baseline before moving to more recent approaches like SELFIES-based models, graph generative models, or diffusion. A few things worth knowing if you're learning from this:

- **Validity isn't everything.** Lowering the sampling temperature trades diversity for validity. Try 0.5, 0.7, and 1.0 to see the dial.
- **KL annealing matters.** Without it, the VAE collapses to a deterministic autoencoder and the latent space becomes useless for generation.
- **The property predictor is post-hoc**, trained on top of a frozen latent space. A jointly-trained predictor (e.g. with a property regression head during VAE training) would shape the latent space differently — worth exploring as a follow-up.

## Possible extensions

- Switch SMILES → **SELFIES** for guaranteed 100% validity
- **Focused fine-tuning** on a known hit or co-crystal series
- Couple the generator to a **docking** pipeline for structure-based scoring
- Condition generation on **hot-spot residues** of a target binding pocket

## License

MIT — feel free to fork, learn from, and build on this.

## Acknowledgements

Built as a personal learning exercise with [Claude](https://claude.ai) as a tutor. The architecture follows Gómez-Bombarelli et al. (2018), *Automatic Chemical Design Using a Data-Driven Continuous Representation of Molecules*.
