# Machine Learning : travaux pratiques

Travaux pratiques réalisés dans le cadre du Master 1 (Machine Learning / IA)
à l'Université des Sciences et de la Technologie d'Oran (USTO-MB).
Chaque dossier contient un notebook Jupyter commenté en français et le jeu de
données utilisé.

## Contenu

| TP | Sujet | Techniques | Notebook |
|----|-------|------------|----------|
| TP2 | Prix de logements | Régression linéaire multiple, analyse des résidus, test de normalité, prédiction | [`regression_lineaire.ipynb`](regression-lineaire/regression_lineaire.ipynb) |
| TP3 | Décision de crédit bancaire | Valeurs manquantes, imputation, outliers (IQR), arbre de décision, sur-apprentissage, GridSearchCV, Random Forest | [`arbres_decision_credit.ipynb`](arbres-decision-credit/arbres_decision_credit.ipynb) |
| TP4 | Détection de spam | Classifieur Naïve Bayes | [`naive_bayes_spam.ipynb`](naive-bayes-spam/naive_bayes_spam.ipynb) |
| TP5 | Détection d'URL de phishing | Arbre de décision, SVM linéaire à marge dure, comparaison de modèles, seuil de décision | [`classification_phishing.ipynb`](classification-phishing/classification_phishing.ipynb) |
| TP6 | Profilage d'hôtes réseau | K-means, classification ascendante hiérarchique, DBSCAN, détection d'hôtes atypiques | [`clustering_hotes_reseau.ipynb`](clustering-hotes-reseau/clustering_hotes_reseau.ipynb) |
| TP7 | Connexions réseau | Réduction de dimension (ACP), Perceptron, problème XOR | [`acp_perceptron.ipynb`](acp-perceptron/acp_perceptron.ipynb) |

## Lancer les notebooks

```bash
git clone https://github.com/AkiziWafaa/Machine_learning.git
cd Machine_learning

python -m venv .venv
source .venv/bin/activate        # Windows : .venv\Scripts\activate
pip install -r requirements.txt

jupyter notebook
```

Les notebooks chargent leur fichier CSV avec un chemin relatif : ouvrez-les
depuis leur propre dossier (ou laissez Jupyter les lancer depuis là).

## Bibliothèques

NumPy, pandas, Matplotlib, seaborn, SciPy, scikit-learn, statsmodels.

## Remarques

- Les jeux de données ont été fournis dans le cadre des TPs et ne contiennent
  que des identifiants anonymes.
- Ces notebooks sont des travaux d'apprentissage ; les énoncés officiels
  ne sont pas inclus.

## Licence

[MIT](LICENSE)
