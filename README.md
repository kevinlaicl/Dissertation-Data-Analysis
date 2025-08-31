# Dissertation-Data-Analysis
Overview
This project explores label-light fraud detection on ~14.9k Traditional Chinese victim narratives (Taiwan). We build a leakage-safe text pipeline (split → TF-IDF char 2–4 → SVD-200 → β-VAE) and use the VAE both for structure discovery (clustering in latent space) and anomaly detection (reconstruction error + detectors). The outcome is a practical two-stage early-warning design: (1) match narratives to known clusters; (2) flag weak-matches/high-error cases for review.
