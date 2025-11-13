# TP 3: Du vecteur à la décision : classification binaire et entraînement de modèle

---

### Réalisé par

**Abla MARGHOUB**

### Encadré par

**Pr. Oumaima STITINI**

### Module

**Inteligencia Artificial**

### Établissement

**École Normale Supérieure - Université Cadi Ayyad**

---

## 1. Objectif
* Nettoyer et prétraiter les textes (Tokenisation, suppression des stopwords, lemmatisation, gestion des emojis…).
* Transformer le texte en vecteurs numériques (TF-IDF ou Bag of Words).
* Séparer les données en ensembles d’entraînement et de test.
* Entraîner et évaluer plusieurs modèles de classification.

---

## 2. Jeu de données

Le jeu de données utilisé contient :

* **Colonne `tweet`** : texte du tweet.
* **Colonne `sentiment`** : label binaire (`0` pour négatif, `1` pour positif).
* **Nombre d’exemples** : 7920 tweets.
<img width="682" height="462" alt="image" src="https://github.com/user-attachments/assets/6ba24857-265f-45e7-b71b-a0baffe32e9a" />

---

## 3. Prétraitement du texte (NLP)

Les étapes de prétraitement appliquées :

1. **Gestion des emojis** : remplacement des emojis positifs par `EMO_POS` et négatifs par `EMO_NEG`.
2. **Nettoyage** : conversion en minuscules, suppression de la ponctuation et des chiffres.
3. **Tokenisation** : découpage du texte en mots.
4. **Suppression des stopwords** : élimination des mots vides (the, is, for, etc.).
5. **Lemmatisation** : réduction des mots à leur forme de base (ex. running → run).

> Le résultat est stocké dans la colonne `lemmatized_tweet`.
<img width="747" height="421" alt="image" src="https://github.com/user-attachments/assets/257b60a1-bc14-4eac-a02b-3fd8a71228a7" />

---

## 4. Vectorisation du texte
**TF-IDF Vectorizer**
* Technique utilisée : **TF-IDF Vectorizer** avec un **max_features = 10 000** et **ngram_range = (1,2)** (unigrams et bigrams).
* Objectif : transformer les textes en vecteurs numériques exploitables par les modèles de classification.

---

 **Séparation des données**

* **Ensemble d’entraînement** : 80 % des données.
* **Ensemble de test** : 20 % des données.
* Méthode utilisée : `train_test_split` de `scikit-learn` avec stratification selon le label.

---

## 5. Entraînement et validation des modèles

### 5.1 Modèles choisis

* **Logistic Regression**
  
<img width="612" height="548" alt="image" src="https://github.com/user-attachments/assets/e934d76c-f840-4e3d-bf4e-ab46a3a033df" />
  
* **Naive Bayes (MultinomialNB)**

<img width="611" height="565" alt="image" src="https://github.com/user-attachments/assets/7cca50a8-ccf2-4f97-b4a0-d3ffb1348ca9" />


* **Support Vector Machine (SVM, kernel linéaire)**

<img width="623" height="542" alt="image" src="https://github.com/user-attachments/assets/87e0b6d6-7f53-4432-a6f0-366571a3f39e" />

### 5.2 Évaluation finale

* Chaque modèle a été entraîné sur tout l’ensemble d’entraînement.
* Évaluation sur l’ensemble de test avec :

  * Accuracy
  * F1-score
  * Classification report
  * Matrice de confusion (visualisée avec heatmap).

> Les trois modèles ont pu être comparés directement sur les mêmes données vectorisées TF-IDF.

---

## 6. Résultats

* **Logistic Regression** :

<img width="593" height="357" alt="image" src="https://github.com/user-attachments/assets/83e2b0ba-82e6-4e87-85d4-12a22e2474a1" />
  
* **Naive Bayes** :

<img width="637" height="370" alt="image" src="https://github.com/user-attachments/assets/c31c552b-1cdc-48db-8621-602e55345251" />
  
* **SVM** :
  
<img width="585" height="363" alt="image" src="https://github.com/user-attachments/assets/397b13fd-a3b0-42d0-8505-819a8a409b9f" />

---


## 7. Bibliothèques utilisées

* `pandas`, `numpy`
* `nltk` (tokenisation, stopwords, lemmatisation)
* `scikit-learn` (TF-IDF, train/test split, modèles, métriques)
* `seaborn`, `matplotlib` (visualisation des matrices de confusion)
* `plotly` (visualisation exploratoire optionnelle)

---


