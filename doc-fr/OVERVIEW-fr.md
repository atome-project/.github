# Vue d'ensemble de l'organisation

[English version (`OVERVIEW.md`)](../doc/OVERVIEW.md)

L'organisation **`atome-project`** répartit le projet en quatre dépôts ciblés afin de garder le code physique, la préparation des données nucléaires, les résultats de simulation et les fichiers partagés propres et faciles à maintenir.

---

## Les quatre dépôts

| Dépôt | Ce qu'il contient | Pourquoi il est séparé |
| :--- | :--- | :--- |
| **[`.github`](https://github.com/atome-project/.github)** | Page d'accueil de l'organisation, guides communs, logos et workflows CI partagés. | Centralise la documentation générale et l'automatisation. |
| **[`atome-core`](https://github.com/atome-project/atome-core)** | Moteur de calcul physique en Rust et CUDA, preuves formelles et API publique. | Ne contient que des solveurs généraux, sans aucun réacteur codé en dur. |
| **[`atome-ndgen`](https://github.com/atome-project/atome-ndgen)** | Compilateur de données nucléaires en OxCaml et scripts de génération. | Transforme les fichiers nucléaires publics en paquets d'entrée vérifiés selon son propre cycle de versions. |
| **[`atome-results`](https://github.com/atome-project/atome-results)** | Modèles de réacteurs (un dossier par réacteur, à commencer par `superphenix/`), benchmarks et rapports PDF. | Garde les fichiers volumineux, les géométries et les rapports hors des dépôts de code. |

---

## Comment tout s'enchaîne

Les données circulent dans un ordre simple entre les trois dépôts principaux :

```text
1. Données nucléaires brutes (fichiers ENDF-6 publics comme JEFF-3.3)
          │
          ▼
2. atome-ndgen (OxCaml)
   Prépare des fichiers vérifiés de sections efficaces et d'incertitudes (paquet HDF5)
          │
          ▼
3. atome-core (Rust + CUDA)
   Exécute les simulations physiques sur CPU ou GPU pour n'importe quel réacteur
          │
          ▼
4. atome-results (Un dossier par réacteur)
   Stocke les modèles, compare aux outils de référence (OpenMC)
   et génère les rapports PDF Typst
```

---

## Pourquoi ce découpage ?

- **Pourquoi un compilateur de données nucléaires dédié (`atome-ndgen`) :** Les bibliothèques brutes (`JEFF-3.3`, `ENDF/B-VIII.1`, `JENDL-5`) ne sont pas lisibles directement par les solveurs et passent historiquement par du vieux code Fortran (`NJOY2016`). Isoler cette étape dans `atome-ndgen` permet de remplacer `NJOY2016` progressivement en OxCaml fortement typé selon son propre cycle de versions, tout en partageant un contrat HDF5 vérifié par SHA-256 avec `atome-core`.
- **Pourquoi un moteur indépendant de tout réacteur (`atome-core`) :** Garder chaque géométrie de réacteur hors du solveur garantit que le moteur Rust et CUDA reste petit, propre, prouvé formellement et réutilisable pour n'importe quel réacteur via `atome-sdk`.
- **Pourquoi un dépôt séparé pour les résultats (`atome-results`) :** Avoir un dossier par réacteur isole les géométries, les sorties volumineuses et les rapports PDF des dépôts de code, tandis que les gros binaires (`> 10 Mo` : paquets HDF5, fichiers OpenMC, PDF compilés) sont publiés sur les GitHub Releases pour garder les clones Git rapides.
- **Pourquoi garder OpenMC à l'extérieur :** Nous ne réécrivons pas le transport Monte Carlo ; `atome-results` utilise OpenMC uniquement comme référence externe indépendante (`C - E`) pour recouper nos calculs déterministes.
- **Pourquoi un dépôt `.github` :** Il centralise la page d'accueil de l'organisation, la documentation commune, les logos et les workflows CI réutilisables au même endroit.
