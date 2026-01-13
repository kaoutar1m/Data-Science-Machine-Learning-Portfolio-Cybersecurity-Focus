# Data Science & Machine Learning Portfolio – Cybersecurity Focus

Une collection de travaux pratiques en **Data Science**, **Machine Learning** et **Deep Learning** appliqués à la cybersécurité, incluant la classification d’intrusions réseau, la détection de malwares, la génération de données synthétiques et l’implémentation de modèles avancés (CNN, RNN, LSTM, MLP, etc.).

## 📌 Aperçu du projet

Ce dépôt contient une série de projets pratiques réalisés dans le cadre de ma formation en intelligence artificielle et cybersécurité. Chaque TP explore une thématique précise, allant du prétraitement des données à la mise en production de modèles de classification, en passant par l’analyse de données réseau et l’apprentissage profond.

## 🧠 Projets inclus

| Projet | Description | Technologies |
|--------|-------------|--------------|
| **TP2 – Manipulation de données pour l’IA** | Génération, nettoyage, feature engineering et normalisation de données de trafic réseau simulé. | Pandas, NumPy, Matplotlib, Seaborn, Scikit-learn |
| **TP3 – Réseaux de neurones (MLP, CNN, RNN, LSTM)** | Implémentation manuelle et avec TensorFlow/Keras de perceptrons multicouches, réseaux convolutionnels et récurrents. | TensorFlow, Keras, NumPy, Matplotlib |
| **TP4 – Classification d’intrusions réseau** | Prétraitement du dataset KDD 1999, classification avec KNN, Decision Tree et SVM. | Scikit-learn, Pandas, Matplotlib, Seaborn |
| **TP5 – Détection de malwares** | Extraction de caractéristiques binaires, classification avec Random Forest et CNN 1D. | TensorFlow, Scikit-learn, Pandas, Matplotlib |

## 🚀 Compétences démontrées

- **Prétraitement des données** : gestion des valeurs manquantes, encodage, normalisation, feature engineering.
- **Visualisation et analyse exploratoire** : statistiques descriptives, matrices de corrélation, distribution des classes.
- **Modèles classiques** : KNN, Decision Tree, Random Forest, SVM.
- **Deep Learning** : MLP, CNN, RNN, LSTM avec TensorFlow/Keras.
- **Évaluation de modèles** : accuracy, précision, rappel, F1-score, matrices de confusion.
- **Génération de données synthétiques** : séries temporelles, trafic réseau réaliste.
- **Cybersécurité appliquée** : détection d’intrusions, classification de malwares, analyse de trafic.

## 🛠️ TP1 – Configuration d'environnement (Installation)

### Objectifs
- Configurer un environnement Python isolé pour le développement Data Science.
- Installer les bibliothèques principales pour le Machine Learning et Deep Learning.
- Configurer Jupyter Notebook/Lab pour l'exploration interactive.
- Mettre en place les outils de versioning et gestion de projet.

### Installation de base

```bash
# Créer un environnement virtuel
python -m venv ml-env

# Activer l'environnement
# Sur Windows :
ml-env\Scripts\activate
# Sur Linux/Mac :
source ml-env/bin/activate

# Installer les packages de base
pip install --upgrade pip
pip install jupyter notebook pandas numpy matplotlib seaborn scikit-learn tensorflow scipy
```

### Vérification de l'installation

```python
import tensorflow as tf
import pandas as pd
import numpy as np

print(f"TensorFlow version: {tf.__version__}")
print(f"Pandas version: {pd.__version__}")
print(f"NumPy version: {np.__version__}")
```

## 📈 Résultats clés

- **CNN sur MNIST** : 99.48% d’accuracy
- **LSTM sur séquences temporelles** : 93.7% d’accuracy
- **Random Forest pour la détection de malwares** : performances équilibrées en précision/rappel
- **SVM pour les intrusions réseau** : meilleur F1-score parmi les modèles classiques

## 👩‍💻 Auteur

**Kaoutar Maghraoui**  
Étudiante en Master Cybersécurité, Réseaux et Systèmes d’Information  
Full-Stack Developer & Cybersecurity Specialist  

[LinkedIn](https://linkedin.com/in/kaoutar-maghraoui) | [GitHub](https://github.com/kaoutar-maghraoui)

## 📄 Licence

Ce projet est sous licence MIT. Voir le fichier [LICENSE](LICENSE) pour plus d’informations.
