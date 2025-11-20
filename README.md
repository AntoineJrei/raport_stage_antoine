# Rapport de Stage - Système de Positionnement Marvelmind

Rapport de stage sur l'intégration et l'optimisation d'un système de positionnement intérieur Marvelmind avec ROS2.

## Structure du Dossier

```
rapport_final/
├── README.md                      # Ce fichier
├── rapport_stage_final_v2.tex     # Document LaTeX principal
├── rapport_stage_final_v2.pdf     # Version compilée
├── images/                        # Toutes les images du rapport (32 images)
│   ├── diagram_1.png              # Diagramme architecture système
│   ├── diagram_2.png              # Diagramme communication ROS2
│   ├── diagram_3.png              # Diagramme pipeline filtrage
│   ├── image.png                  # Interface Marvelmind
│   ├── image-1.png à image-14.png # Screenshots et visualisations
│   ├── Screenshot*.png            # Captures d'écran (5 images)
│   ├── WhatsApp*.jpeg             # Photos du matériel (5 images)
│   └── figures/                   # Graphiques d'analyse Optuna
│       ├── convergence.png        # Convergence de l'optimisation
│       ├── distribution.png       # Distribution des performances
│       ├── convergence_ranges.png # Évolution des ranges
│       ├── influence_parametres.png # Influence des paramètres
│       ├── top_influences_detailed.png # Top influences détaillées
│       └── autres fichiers d'analyse...
└── diagrams/                      # Sources des diagrammes
    ├── diagram_1.mmd              # Source Mermaid diagramme 1
    ├── diagram_2.mmd              # Source Mermaid diagramme 2
    └── diagram_3.mmd              # Source Mermaid diagramme 3
```

## Compilation du Document

### Prérequis
- **LaTeX** : Distribution complète (texlive-full recommandé)
- **Packages requis** : geometry, graphicx, hyperref, babel (french), inputenc, fontenc, amsmath, listings, xcolor

### Commandes de compilation

```bash
# Première compilation
pdflatex rapport_stage_final_v2.tex

# Seconde compilation (pour les références croisées)
pdflatex rapport_stage_final_v2.tex
```

### Si besoin de bibliographie
```bash
pdflatex rapport_stage_final_v2.tex
bibtex rapport_stage_final_v2
pdflatex rapport_stage_final_v2.tex
pdflatex rapport_stage_final_v2.tex
```

## Contenu du Rapport

### 1. Introduction
- Contexte du stage
- Objectifs et enjeux
- Présentation de l'entreprise/laboratoire

### 2. Système de Positionnement Marvelmind
- Technologie ultrason
- Composants matériels (beacons, hedgehog)
- Principe de trilatération
- Avantages et limitations

### 3. Intégration avec ROS2
- Architecture du système
- Package marvelmind_ros2
- Messages et topics
- Interface de communication

### 4. Filtrage EKF (Extended Kalman Filter)
- Problématique : bruit et imprécisions
- Modèle d'état et mesures
- Implémentation robot_localization
- Configuration des matrices de covariance

### 5. Optimisation Automatique avec Optuna
- Motivation : tuning manuel fastidieux
- Framework Optuna
- Fonction objectif et métriques
- Résultats d'optimisation

### 6. Résultats et Analyses
- Comparaisons avant/après filtrage
- Métriques de performance (RMSE, stabilité)
- Visualisations et graphiques
- Impact du tuning automatique

### 7. Conclusion et Perspectives
- Bilan des contributions
- Limites et améliorations futures
- Perspectives d'évolution

## Images Référencées (32 total)

### Diagrammes Architecturaux (3)
- `diagram_1.png` : Architecture globale du système
- `diagram_2.png` : Communication ROS2
- `diagram_3.png` : Pipeline de filtrage

### Screenshots et Visualisations (14)
- `image.png` à `image-14.png` : Interface Marvelmind, visualisations RViz, résultats

### Captures d'Écran (5)
- Screenshots datés montrant différentes étapes du développement

### Photos Matériel (5)
- Photos WhatsApp du setup physique (beacons, hedgehog, installation)

### Graphiques d'Analyse (5+)
- Résultats de l'optimisation Optuna
- Convergence, distribution, influence des paramètres

## Technologies Utilisées

- **Système** : ROS2 (Humble ou Foxy)
- **Langage** : Python, C++
- **Filtrage** : robot_localization (EKF)
- **Optimisation** : Optuna
- **Visualisation** : RViz, Matplotlib, Plotly
- **Matériel** : Système Marvelmind (beacons + hedgehog)

## Auteur

Rapport de stage réalisé dans le cadre d'une formation ingénieur.

## Licence

Ce document et son contenu sont destinés à un usage académique.

---

**Note** : Pour toute modification du document, éditer le fichier `.tex` et recompiler. Les sources des diagrammes Mermaid sont disponibles dans `diagrams/` pour faciliter les mises à jour.
