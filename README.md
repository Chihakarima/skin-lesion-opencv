# 🔬 Analyse de lésions cutanées par vision par ordinateur (OpenCV)

Pipeline de **vision par ordinateur classique** (sans Deep Learning) qui détecte, segmente et analyse une lésion de la peau sur une image dermoscopique (ISIC 2017). Il extrait des **caractéristiques morphologiques et de texture**, puis calcule un **score de risque basé sur la règle ABCDE**.

📓 **Notebook :** [`skin_lesion_opencv.ipynb`](skin_lesion_opencv.ipynb)

---

## 🔧 Pipeline

```
Image dermoscopique (ISIC 2017)
   │
   ▼  Prétraitement      → redimensionnement 512×512, niveaux de gris, histogrammes
   ▼  Filtres            → comparaison Gaussien / Médian / Bilatéral / CLAHE
   ▼  Segmentation       → comparaison Otsu / Adaptatif / Triangle / Watershed (retenu : Triangle)
   ▼  Morphologie        → fermeture (noyau elliptique), conservation et remplissage de la plus grande région
   ▼  Contours           → Canny, Sobel, Laplacien, plus grand contour (findContours)
   ▼  Morphologie        → aire, périmètre, circularité, irrégularité, diamètre
   ▼  Texture            → GLCM (contraste, homogénéité, énergie, corrélation), entropie LBP, coins de Harris, blobs
   ▼  Score ABCDE        → lésion « suspecte » ou « peu suspecte »
```

## 📏 Score de risque basé sur la règle ABCDE

| Critère | Mesure | Suspect si |
|---|---|---|
| **A** – Asymétrie | Non-recouvrement du masque avec son reflet selon ses 2 axes principaux | > 0,20 |
| **B** – Bords | Circularité $4\pi A / P^2$ ou irrégularité $P / \sqrt{A}$ | < 0,5 ou > 20 |
| **C** – Couleurs | Nombre de couleurs dermoscopiques (blanc, rouge, brun clair, brun foncé, bleu-gris, noir) | ≥ 3 |
| **D** – Diamètre | Plus grand côté du rectangle englobant | > 200 px |
| **E** – Évolution | Comparaison de 2 examens de la même lésion (après normalisation de l'éclairage) | aire ou diamètre +20 %, nouvelle couleur, asymétrie +0,05 |

Score ABCD sur 4 pour une image seule, **ABCDE sur 5** avec deux examens : lésion **suspecte à partir de 2 critères**.

## 📊 Résultats (12 images ISIC 2017)

- **5 lésions jugées suspectes**, 7 peu suspectes.
- Exemple `ISIC_0000009` : 3 couleurs (brun clair, brun foncé, bleu-gris) et diamètre de 313 px → **score 2/4, suspecte**.
- Exemple `ISIC_0014821` : 2 couleurs et circularité de 0,71 → **score 1/4, peu suspecte**.

**Critère E, testé sur un suivi simulé** à partir de `ISIC_0000012` (ISIC 2017 ne contient pas de suivi réel) :

| Second examen | Changements détectés | E | Score ABCDE |
|---|---|---|---|
| Lésion qui grossit et fonce | aire +70 %, diamètre +29 %, nouvelle couleur (noir) | 1 | **3/5, suspecte** |
| Lésion stable (lumière +5 %, rotation 5°) | aucun | 0 | **0/5, peu suspecte** |

Le cas stable a révélé que la détection des couleurs était sensible à l'éclairage : une **normalisation sur la peau saine** a été ajoutée pour éviter cette fausse alerte.

## ✅ Validation sur 100 suivis réels

Pour valider la règle sur des **données réelles**, le projet utilise la collection publique [**ISIC « Sequential Dermoscopy »**](https://api.isic-archive.com/collections/571/) : le même grain de beauté y est photographié à plusieurs dates, avec son diagnostic final. Échantillon : **50 lésions devenues des mélanomes** et **50 lésions bénignes**, avec une **durée de suivi comparable** (médiane d'environ 300 jours).

Ces photos très variées (poils, règles, cadre noir, appareils différents) ont nécessité une **segmentation plus robuste** : suppression des poils, seuillage d'Otsu sur un canal assombrissement + saturation, rejet des régions posées sur le bord, choix de la région centrale, et redimensionnement sans déformation.

| Mesure | Résultat |
|---|---|
| Suivis analysés | 78 / 100 (22 échecs de segmentation) |
| **ROC-AUC du score ABCDE** (mélanome vs bénin) | **0,73** |
| ROC-AUC du critère E seul | 0,57 |
| Règle « score ≥ 2 » : sensibilité / spécificité | 58 % / 78 % |

➡️ Le **score ABCDE distingue réellement** les mélanomes des lésions bénignes. Le **critère E apporte peu** : entre deux vraies photos, le cadrage et le zoom changent, donc une variation de taille en pixels ne prouve pas que la lésion a grandi.

---

## ⚠️ Limites et pistes d'amélioration

- **Sensibilité de 58 %** : la règle manque encore beaucoup de mélanomes. Elle ne peut pas servir de dépistage seule.
- Les **seuils sont fixés à la main** : il faudrait les apprendre sur les données (régression logistique sur les critères ABCD et la texture).
- **E (Évolution)** : il faudrait **recaler** les deux photos (même échelle, même position) pour mesurer une vraie croissance.
- Le diamètre est mesuré en **pixels**, sans échelle physique (la règle clinique utilise 6 mm).
- 22 % des photos de suivi n'ont pas pu être segmentées, et la segmentation n'est pas comparée à des masques de référence (Dice, IoU).
- Échantillon limité (78 suivis analysables) : l'incertitude sur l'AUC reste importante.
- Projet d'apprentissage : il **ne remplace pas un diagnostic médical**.

---

## 🛠️ Technologies

Python · OpenCV · scikit-image (GLCM, LBP) · scikit-learn (ROC-AUC) · NumPy · pandas · Matplotlib

## ▶️ Reproduire

1. Télécharger les images du jeu de données [ISIC 2017](https://challenge.isic-archive.com/data/#2017) et les placer dans `data/ISIC-2017_Training_Data/` (et `ISIC_0014821.jpg` dans `data/`).
2. `pip install -r requirements.txt`
3. Exécuter le notebook. Les 200 photos de suivi sont **téléchargées automatiquement** depuis l'archive ISIC à partir de [`data/sequential/suivis.json`](data/sequential/suivis.json).

**Données :** images de l'[archive ISIC](https://www.isic-archive.com/), sous licences CC-BY, CC-0 et CC-BY-NC (attribution indiquée pour chaque image dans `suivis.json`). Les images ne sont pas incluses dans ce dépôt.

---

👩‍💻 **Karima Chiha** — Élève ingénieure en Génie Informatique, spécialité IA & Data Science · [LinkedIn](https://linkedin.com/in/karima-chiha-815b43412)
