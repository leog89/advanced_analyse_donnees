# Classification hiérarchique des profils de joueurs de football (FIFA 2019)

Ce projet a été réalisé dans le cadre de l'UE **Analyse de Données Avancée**. Il s'appuie sur une démarche statistique complète visant à identifier et classifier les profils de joueurs de football à partir de leurs caractéristiques techniques et physiques issues du jeu vidéo FIFA 2019.

---

## 🎯 Objectif du projet
Mettre en place une **Classification Ascendante Hiérarchique (CAH)** précédée d'une **Analyse en Composantes Principales (ACP)** pour regrouper les 1 000 meilleurs joueurs du jeu selon leurs aptitudes sur le terrain, et observer si la typologie obtenue coïncide avec leurs postes réels.

---

## 📊 Méthodologie et étapes
1. **Nettoyage et préparation des données :** 
   - Utilisation du jeu de données *Football Players Data (sofifa.com)*.
   - Sélection des variables quantitatives pertinentes (physiques et techniques).
   - Restriction aux 1 000 joueurs les mieux notés pour optimiser les calculs et la lisibilité.
2. **Analyse exploratoire :** Statistiques descriptives et graphiques de distribution.
3. **Réduction de dimension (ACP) :** 
   - Choix de retenir 5 axes factoriels (appuyé par le critère de Kaiser et l'analyse parallèle).
4. **Classification Ascendante Hiérarchique (CAH) :**
   - Utilisation de la distance euclidienne et de l'indice de Ward.
   - Détermination du nombre optimal de classes ($k=3$) via l'indice de silhouette, la méthode du coude et l'inertie intra-classe.
5. **Interprétation des résultats :** Caractérisation des clusters par les variables et les individus (parangons, individus extrêmes).

---

## 🛠️ Outils et Technologies
* **Langage :** R
* **Packages principaux :** `FactoMineR`, `factoextra`, `ggplot2`, `psych`
