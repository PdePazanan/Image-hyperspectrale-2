# Pansharpening, caméra mono-pixel hyperspectrale 1D

**Course:** Image & Signal Processing Option, INSA Lyon, [2026] 

**Group:** 4

**Members:** Thi Trang Ngan Dao, Paul Serre de Pazanan

**Instructor:** Nicolas Ducros

**Rules and grading:** see the [`info`](https://github.com/tdsi-project/info) repository

## 1. Problem

Nous avons un pipeline de reconstruction d'une camera mono-pixel hyperspectral V2. Cette pipeline a une bonne résolution spectrale mais faible résolution spatiale. Nous voulons ajouter une fonction de pansharpening : fusionner le cube hyperspectral reconstruit avec une image nette de la meme scene pour améliorer la résolution spatiale sans déformer le spectre.
Nous utilisons pour le projet les images en niveau de gris venant de la bibliothèque 

[2–4 sentences: what task, why it matters, which data, which metrics.]

## 2. Methods
- **Classical baseline:** reconstruction par pseudo-inverse avec SPyRiT. Reconstruction avec différentes méthodes(Pseudoinverse, Tikhonov Regularisation & Denoising) sur des datas simulé et expérimentales.

- **Proposed method:** Nous implémentons dans la baseline précedente une reconstruction à l'aide d'une méthode de pansharpening car nous voulons améliorer la reconstruction spatiale. 
- **What we implemented ourselves vs. reused:** 

## 3. Results
[Main table or figure, with the metric(s) and the test set. Link to the report for details.]

| Method | Metric 1 | Metric 2 | Runtime |
|---|---|---|---|
| Baseline | | | |
| Proposed | | | |

## 4. How to run

```bash
# Option A: pip
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt

# Option B: conda
conda env create -f environment.yml && conda activate isp-project
```

Data: see [`data/README.md`](data/README.md).

Demo: open `notebooks/demo.ipynb` (runs in < 10 min on CPU or free Colab).

Colab: [add an "Open in Colab" badge once the repo is pushed.]

## 5. Repository structure
```
src/          reusable code (baseline, methods, metrics)
notebooks/    demo.ipynb (final demo) and exploration notebooks
data/         download instructions only (no large files in Git)
report/       report sources and PDFs (intermediate, final)
docs/         project rules, individual statements, footprint
tests/        small sanity tests (optional but encouraged)
```

## 6. Environmental footprint
See [`docs/footprint.md`](docs/footprint.md).

## 7. Use of AI tools
See the individual statements in [`docs/ai_usage.md`](docs/ai_usage.md).

## 8. References
[Papers, datasets, code you reused.]
