# Objectif du projet

[English version (`PURPOSE.md`)](../doc/PURPOSE.md)

L'organisation **`atome-project`** existe pour moderniser de zéro les logiciels de simulation de réacteurs nucléaires.

---

## Le problème des outils historiques

La plupart des logiciels de physique des réacteurs et de traitement des données nucléaires reposent encore sur du code Fortran vieux de plusieurs décennies. Ces outils souffrent de quatre limites majeures :

1. **Difficiles à lire et faire évoluer :** des décennies d'ajouts rendent toute modification lente et risquée.
2. **Conçus uniquement pour le CPU :** beaucoup d'outils datent d'avant l'arrivée des GPU modernes et peinent à exécuter rapidement de gros calculs 3D ou des milliers de tirages d'incertitude.
3. **Contrôles de sûreté logicielle limités :** sans typage strict ni vérification automatisée, les erreurs mémoire ou d'unités passent plus facilement inaperçues.
4. **Chaînes fermées ou fragmentées :** il faut souvent assembler d'anciens exécutables avec des scripts fragiles.

---

## Nos objectifs

1. **Remplacer le Fortran historique par des langages modernes et sûrs :**
   - Écrire le moteur physique en **Rust** (sûreté mémoire) et le compilateur de données nucléaires en **OxCaml** (typage fort avec vérification des unités à la compilation).
   - Garder toute la chaîne de production sans Fortran ni Python.
2. **Exploiter la vitesse des GPU :**
   - Exécuter des simulations 3D cœur complet, de la thermohydraulique à l'échelle du crayon et des études d'incertitude sur **GPU NVIDIA (CUDA)** en quelques secondes au lieu de plusieurs heures ou jours.
3. **Prouver mathématiquement le code critique :**
   - Tout tester en continu et utiliser la vérification formelle (**Creusot** et **Kani**) pour prouver les invariants mathématiques, les bornes et l'indexation mémoire.
4. **Devenir autonome :**
   - Construire une chaîne déterministe complète des données nucléaires brutes (`atome-ndgen`) jusqu'au calcul cœur (`atome-nuclear`, construit sur `atome-core`), tout en gardant **OpenMC** comme référence externe indépendante pour recouper nos résultats.
