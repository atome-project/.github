# Vue d'ensemble de l'organisation

[English version (`OVERVIEW.md`)](../doc/OVERVIEW.md)

L'organisation **`atome-project`** répartit le projet en **sept dépôts plus `.github`** (8 au total) afin de garder le socle agnostique de la physique, le moteur nucléaire, la préparation des données nucléaires, les résultats de simulation, les articles, la vérification formelle avancée et la recherche Monte Carlo propres, isolés et faciles à maintenir.

---

## Les huit dépôts

| Dépôt | Ce qu'il contient | Pourquoi il est séparé |
| :--- | :--- | :--- |
| **[`.github`](https://github.com/atome-project/.github)** | Page d'accueil de l'organisation, guides communs, logos et workflows CI partagés. | Centralise la documentation générale et l'automatisation. |
| **[`atome-core`](https://github.com/atome-project/atome-core)** | Socle numérique vérifié agnostique de la physique (`atome-kernel`, `atome-mesh`, `atome-uq`, `atome-viz`, `216` preuves Creusot, `11` harnais Kani). | Réutilisable pour la CFD, la thermomécanique, le plasma et le nucléaire sans dépendance nucléaire. |
| **[`atome-nuclear`](https://github.com/atome-project/atome-nuclear)** | Moteur nucléaire en 3 couches (Rust et CUDA : `atome-nuclear-kernel`, solveurs, `atome-sfr`, `atome-sdk`, `atome-cli`, `atome-cuda`, `114` preuves Creusot, `28` harnais Kani, `ATOME-SPEC-01/02`). | Sépare les solveurs nucléaires et familles de réacteurs du socle générique et des centrales. |
| **[`atome-ndgen`](https://github.com/atome-project/atome-ndgen)** | Compilateur de données nucléaires en OxCaml et scripts de génération. | Transforme les fichiers nucléaires publics en paquets HDF5 vérifiés selon son propre cycle de versions et son switch opam (`5.4.0+ox`). |
| **[`atome-results`](https://github.com/atome-project/atome-results)** | Un dossier par réacteur (`superphenix/`, `phenix/`, `astrid/`), benchmarks matériels, guide visuel et monographies Typst. | Garde les fichiers de résultats, les géométries et les rapports hors des dépôts de code. |
| **[`atome-articles`](https://github.com/atome-project/atome-articles)** | Sources autonomes des articles arXiv/HAL (`atome_paper`, `atome_verification_paper`, `atome_mc_paper`) et figures SVG. | Isole les versions gelées pour publication des commits d'ingénierie quotidiens. |
| **[`atome-proof-layering`](https://github.com/atome-project/atome-proof-layering)** | Espace `M11` de vérification en couches : `Rocq` Layer 1 (`Flocq`/`VCFloat2`/`LAProof`), vérifications DRF GPU `Faial` et équivalence de graphes CUDA. | Utilise son propre switch `opam` pour éviter tout conflit avec `atome-ndgen`. |
| **[`atome-mc`](https://github.com/atome-project/atome-mc)** | Crate indépendant de recherche Monte Carlo à énergie continue (Article 3). | Reste strictement séparé de la chaîne déterministe de production. |

---

## Comment tout s'enchaîne

Les données circulent dans un ordre simple entre les dépôts de production :

```text
1. Données nucléaires brutes (fichiers ENDF-6 publics comme JEFF-3.3)
          │
          ▼
2. atome-ndgen (OxCaml)
   Prépare des fichiers vérifiés de sections efficaces et d'incertitudes (paquet HDF5)
          │
          ▼
3. atome-core (Rust, socle agnostique de la physique)
   atome-kernel, atome-mesh, atome-uq, atome-viz
          │
          ▼
4. atome-nuclear (Rust + CUDA)
   atome-nuclear-kernel + solveurs ─▶ Familles (atome-sfr, ...) ─▶ atome-sdk
          │
          ▼
5. atome-results (Un dossier par réacteur)
   Stocke les modèles, compare aux références externes (OpenMC)
   et génère les rapports PDF Typst (articles figés dans atome-articles)
```

---

## Pourquoi ce découpage ?

- **Pourquoi un compilateur de données nucléaires dédié (`atome-ndgen`) :** Les bibliothèques brutes (`JEFF-3.3`, `ENDF/B-VIII.1`, `JENDL-5`) passent historiquement par du code Fortran (`NJOY2016`). Isoler cette étape permet de le remplacer progressivement en OxCaml fortement typé tout en partageant un contrat HDF5 vérifié par SHA-256 avec `atome-nuclear`.
- **Pourquoi séparer `atome-core` et `atome-nuclear` :** `atome-core` reste 100 % agnostique de la physique (réutilisable en CFD, thermomécanique ou plasma). Dans `atome-nuclear`, les solveurs restent génériques, `atome-sfr` (et plus tard `atome-pwr`, `atome-htgr`, `atome-msr`) porte la physique de famille, et `atome-sdk` les expose via des features Cargo.
- **Pourquoi un dépôt séparé pour les résultats (`atome-results`) :** Un dossier par réacteur isole les géométries, les sorties CSV/SVG et les monographies Typst. Les gros binaires (`> 10 Mo`) vivent sur les GitHub Releases pour garder les clones Git rapides.
- **Pourquoi séparer `atome-articles`, `atome-proof-layering` et `atome-mc` :** Les soumissions restent reproductibles, Rocq/Faial dispose de son propre switch opam et la recherche Monte Carlo ne se mélange jamais à la chaîne déterministe.
- **Pourquoi garder OpenMC à l'extérieur en production :** `atome-results` utilise OpenMC uniquement comme référence externe indépendante (`C - E`) pour recouper nos solveurs déterministes.
