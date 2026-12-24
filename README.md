# Projet AASR - Thème 1

**Système de détection d'intrusions (IDS) multi-classes sur CIC-IDS2017**

Master 1 ASR - Apprentissage Automatique pour les Réseaux  
Université Abderrahmane Mira - Béjaïa  
Année 2026-2027

**Présenté par :** HAMAIDI Yasmine & BOUNECER Meriem

---

## C'est quoi ce projet ?

Le but c'est de construire un modèle de Machine Learning qui détecte les intrusions dans un réseau et qui dit quel type d'attaque c'est (normal, DoS, PortScan, DDoS, Bot, Web Attack...).

On a utilisé le dataset **CIC-IDS2017** (2 830 743 flux, 15 classes).

On a comparé 3 algorithmes : LightGBM, Random Forest et Régression logistique.

---

## Résultats

- Meilleur modèle : **LightGBM** avec F1 macro = **0,9895** en validation croisée
- Sur le test (autres jours, jamais vus) : Accuracy 0,785 mais F1 macro = **0,0637**
- C'est normal : le split par jour fait que le modèle ne connaît pas les attaques du test
- On a comparé 3 configurations (A/B/C) pour montrer que le split aléatoire donne un faux bon score

---

## Contenu du dépôt

- `Notebook/` → le notebook Jupyter complet
- `Rapport/` → rapport PDF + source LaTeX + figures + bib
- `Presentation/` → support de soutenance (PDF et PPTX)

---

## Comment lancer le notebook

1. Télécharger le dataset CIC-IDS2017 ici :  
   https://www.unb.ca/cic/datasets/ids-2017.html
2. Mettre les fichiers CSV dans un dossier `archive/` à côté du notebook
3. Créer un dossier figures à côté du notebook 
4. Installer les bibliothèques :
   ```bash
   pip install pandas numpy scikit-learn imbalanced-learn lightgbm matplotlib seaborn
