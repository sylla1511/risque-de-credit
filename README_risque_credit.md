# 🏦 Prédiction du Risque de Crédit

Application de machine learning pour évaluer le risque de crédit des demandeurs de prêt bancaire, avec interface interactive Streamlit.

## 📊 Vue d'ensemble

Ce projet utilise un modèle **Extra Trees Classifier** pour prédire si un client présente un risque de crédit acceptable ou non, basé sur des caractéristiques socio-économiques et financières.

**Objectif :** Automatiser l'évaluation du risque de crédit pour aider les institutions financières dans leurs décisions d'octroi de prêts.

## 🎯 Fonctionnalités

- **Modèle ML performant** : Extra Trees Classifier optimisé
- **Application web interactive** : Interface Streamlit user-friendly
- **Prédiction en temps réel** : Résultats instantanés basés sur les inputs utilisateur
- **Encodage automatique** : Gestion des variables catégorielles pré-entraînée

## 🛠️ Technologies utilisées

- **Python 3.x**
- **Scikit-learn** : Modélisation machine learning (Extra Trees)
- **Streamlit** : Interface web interactive
- **Pandas** : Manipulation données
- **NumPy** : Calculs numériques
- **Joblib** : Sérialisation modèle

## 📁 Structure du projet

```
risque-de-credit/
│
├── risque_projet.ipynb          # Notebook développement & entraînement modèle
├── app.py                        # Application Streamlit
├── extra_trees_credit_model.pkl  # Modèle entraîné
├── *_encoder.pkl                 # Encodeurs variables catégorielles
├── requirements.txt              # Dépendances Python
└── README.md                     # Documentation
```

## 🚀 Installation et lancement

### Prérequis
- Python 3.7+
- pip

### Installation

```bash
# Cloner le repository
git clone https://github.com/sylla1511/risque-de-credit.git
cd risque-de-credit

# Installer les dépendances
pip install -r requirements.txt
```

### Lancement de l'application

```bash
streamlit run app.py
```

L'application sera accessible sur `http://localhost:8501`

## 📋 Variables du modèle

Le modèle prend en compte les variables suivantes :

| Variable | Type | Description |
|----------|------|-------------|
| **Age** | Numérique | Âge du demandeur (18-80 ans) |
| **Sex** | Catégorielle | Genre (male/female) |
| **Job** | Numérique | Catégorie emploi (0-3) |
| **Housing** | Catégorielle | Type logement (own/rent/free) |
| **Saving accounts** | Catégorielle | Niveau épargne (little/moderate/rich/quite rich) |
| **Checking account** | Catégorielle | Niveau compte courant (little/moderate/rich) |
| **Credit amount** | Numérique | Montant crédit demandé |
| **Duration** | Numérique | Durée prêt (mois) |
| **Purpose** | Catégorielle | Objet du prêt (car, business, education, etc.) |

## 🎯 Utilisation

1. **Lancer l'application** avec `streamlit run app.py`
2. **Renseigner les informations** du demandeur dans l'interface
3. **Cliquer sur "Prédire le risque"**
4. **Résultat** : Risque **Bon** (acceptable) ou **Élevé** (refus recommandé)

## 📊 Performance du modèle

- **Algorithme** : Extra Trees Classifier
- **Validation** : Cross-validation, matrices de confusion
- **Métriques** : Précision, rappel, F1-score, ROC-AUC

*(Détails complets dans `risque_projet.ipynb`)*



## 📄 Licence

Ce projet est à usage éducatif et de démonstration.

## 👤 Auteur

**Abdou SYLLA**
- GitHub: [@sylla1511](https://github.com/sylla1511)
- Email: abzylladou97@gmail.com

## 🙏 Remerciements

Projet développé dans le cadre de ma formation en Data Science à Aix-Marseille Université.

---

