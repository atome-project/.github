<p align="center">
  <img src="assets/logo_atome_readme.svg" alt="Logo du projet Atome" width="420">
</p>

# Projet Atome

**Atome** est une suite logicielle open source de simulation de réacteurs nucléaires écrite en Rust, CUDA et OxCaml. Notre objectif est de remplacer les anciens outils Fortran, lents et difficiles à maintenir, par des logiciels modernes, vérifiés et conçus pour tourner rapidement sur GPU.

[English version (`README.md`)](README.md)

---

## Documentation

Ces guides courts expliquent comment fonctionne l'organisation :

- [**Vue d'ensemble (`doc-fr/OVERVIEW-fr.md`)**](doc-fr/OVERVIEW-fr.md) — Comment les dépôts sont organisés et comment les données circulent entre eux.
- [**Objectif (`doc-fr/PURPOSE-fr.md`)**](doc-fr/PURPOSE-fr.md) — Pourquoi nous créons Atome pour remplacer le Fortran historique et exploiter les GPU.
- [**Avertissement (`doc-fr/DISCLAIMER-fr.md`)**](doc-fr/DISCLAIMER-fr.md) — Usage de l'IA, cadre du projet et remerciements à Google DeepMind et Gemini.
- [**Contribuer (`doc-fr/CONTRIBUTE-fr.md`)**](doc-fr/CONTRIBUTE-fr.md) — Comment contribuer et liste des contributeurs.

---

## Dépôts

L'organisation est découpée en trois dépôts principaux plus ce dépôt `.github` :

| Dépôt | Rôle | README |
| :--- | :--- | :--- |
| **`atome-core`** | Moteur physique en Rust et CUDA (utilisable pour tout type de réacteur) | [`README.md` d'`atome-core`](https://github.com/atome-project/atome-core/blob/main/README.md) |
| **`atome-ndgen`** | Compilateur de données nucléaires en OxCaml (prépare les fichiers de sections efficaces pour `atome-core`) | [`README.md` d'`atome-ndgen`](https://github.com/atome-project/atome-ndgen/blob/main/README.md) |
| **`atome-results`** | Modèles de réacteurs, études de validation, benchmarks et rapports PDF | [`README.md` d'`atome-results`](https://github.com/atome-project/atome-results/blob/main/README.md) |

---

## Feuille de route

Chaque dépôt suit un calendrier commun par jalons (`M10` = `0.1.0` jusqu'à `M35` = `1.0.0`) avec des critères de validation chiffrés :

- **`atome-core` :** [Jalons terminés](https://github.com/atome-project/atome-core/blob/main/doc/DONE-MILESTONES.md) · [Feuille de route](https://github.com/atome-project/atome-core/blob/main/doc/ROADMAP.md) · [Seuils de validation](https://github.com/atome-project/atome-core/blob/main/doc/ROADMAP-VALIDATION-THRESHOLDS.md) · [Journal des versions](https://github.com/atome-project/atome-core/blob/main/CHANGELOG.md)
- **`atome-ndgen` :** [Jalons terminés](https://github.com/atome-project/atome-ndgen/blob/main/doc/DONE-MILESTONES.md) · [Feuille de route](https://github.com/atome-project/atome-ndgen/blob/main/doc/ROADMAP.md) · [Seuils de validation](https://github.com/atome-project/atome-ndgen/blob/main/doc/ROADMAP-VALIDATION-THRESHOLDS.md) · [Journal des versions](https://github.com/atome-project/atome-ndgen/blob/main/CHANGELOG.md)
- **`atome-results` :** [Jalons terminés](https://github.com/atome-project/atome-results/blob/main/doc/DONE-MILESTONES.md) · [Feuille de route](https://github.com/atome-project/atome-results/blob/main/doc/ROADMAP.md) · [Seuils de validation](https://github.com/atome-project/atome-results/blob/main/doc/ROADMAP-VALIDATION-THRESHOLDS.md) · [Journal des versions](https://github.com/atome-project/atome-results/blob/main/CHANGELOG.md)

---

## Licences

- **Code source :** Licence MIT (voir `LICENSE` dans chaque dépôt).
- **Documentation et contenus non-code :** Creative Commons Attribution 4.0 ([`LICENSE`](LICENSE)).
