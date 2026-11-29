# Détection d'exoplanètes dans des courbes de lumière Kepler

Détecter des exoplanètes par la méthode des transits, à partir de la luminosité de milliers d'étoiles mesurée par le télescope spatial Kepler. Le défi principal : **37 étoiles avec planète sur 5 087** dans le jeu d'entraînement (0,7 %).

## En bref

Un modèle qui répond toujours « pas de planète » obtient 99,1 % d'exactitude sur le test et ne trouve aucune planète. J'ai donc évalué les modèles avec des métriques adaptées au déséquilibre (rappel, précision, précision moyenne AP), en validation croisée stratifiée répétée, et en comparant toujours les écarts au bruit.

Après nettoyage des courbes (retrait de tendance, normalisation robuste, masquage d'artefacts instrumentaux communs à de nombreuses étoiles), j'ai construit 16 variables décrivant les transits : profondeur et forme des creux, recherche de périodicité par l'algorithme BLS, cohérence des transits successifs. Une forêt aléatoire sur ces variables obtient une AP de 0,45 ± 0,17 en validation croisée, contre 0,007 pour le hasard.

Sur le jeu de test (5 planètes), le modèle place **3 planètes aux 3 premiers rangs** sur 570 étoiles, sans aucune fausse alarme devant elles. Avec le seuil fixé à l'avance, il retrouve 3 planètes sur 5 (intervalle de confiance à 95 % : 15 % à 95 %) pour 39 fausses alarmes. Le modèle ne remplace pas l'astronome : il lui indique par quelles étoiles commencer.

## Données

Jeu Kaggle « Kepler labelled time series data » : 3 197 mesures de flux par étoile.

| | Étoiles | Avec planète |
|---|---|---|
| Entraînement | 5 087 | 37 |
| Test | 570 | 5 |

Les données ne sont pas incluses dans le dépôt.

## Démarche

1. **Exploration et baseline piège.** L'exactitude classe les modèles à l'envers sur ce problème. Avec 5 planètes en test, une seule erreur fait varier le rappel de 20 points : le test ne peut servir que de vérification finale.
2. **Prétraitement, étoile par étoile** (aucune fuite entre train et test) : retrait de tendance par filtre médian glissant, normalisation robuste (médiane et MAD), écrêtage des pics vers le haut uniquement, car un transit est une baisse.
3. **Artefacts instrumentaux.** Certains instants présentent des creux simultanés chez près de 10 % des non-planètes et chez aucune planète. Un modèle aurait pu apprendre ce raccourci au lieu de reconnaître des transits. J'ai masqué 193 instants, déterminés sur le train seul.
4. **Variables de transit** : profondeur, nombre et durée des creux, asymétrie de la distribution du flux. Chaque variable a été évaluée seule (AUC avec intervalle par bootstrap, comparée à une variable aléatoire témoin).
5. **Périodicité.** La FFT n'a pas fait ressortir les transits. L'algorithme BLS (*Box Least Squares*), utilisé en astronomie, cherche des creux en forme de boîte qui se répètent ; j'en ai tiré la force du pic (SDE), la profondeur et la période.
6. **Cohérence des transits** : part des transits prévus qui montrent un creux, et domination éventuelle d'un événement isolé. Ces variables visent les artefacts, principale source de fausses alarmes.
7. **Modèles et ablations.** Chaque ajout a été testé par comparaison appariée sur les mêmes 25 découpages de validation croisée.
8. **Évaluation finale** : modèle et seuil figés sur le train, test évalué une seule fois.

## Résultats en validation croisée

5 parts stratifiées, répétées 5 fois. Fausses alarmes comptées sur 5 050 non-planètes, au seuil qui retrouve 70 % des planètes.

| Modèle | AP | AUC | Fausses alarmes | Découpages gagnés vs ligne précédente |
|---|---|---|---|---|
| Logistique, 6 variables | 0,095 ± 0,079 | 0,849 ± 0,051 | 1 011 | |
| + variables BLS | 0,158 ± 0,086 | 0,884 ± 0,050 | 572 | 21 / 25 |
| + cohérence des transits | 0,182 ± 0,103 | 0,922 ± 0,029 | 414 | 17 / 25 (gain probable, non démontré) |
| Forêt aléatoire, 16 variables | **0,446 ± 0,171** | 0,931 ± 0,034 | **266** | 24 / 25 |

Hasard : AP ≈ 0,007, AUC = 0,5.

La forêt a une AUC proche de la logistique mais une AP 2,5 fois plus élevée : elle place les planètes tout en haut du classement, là où l'astronome commence ses vérifications. Contrairement à la logistique, elle peut aussi apprendre qu'un creux extrêmement profond signale plutôt un artefact ou une étoile binaire.

## Résultats sur le test

Seuil fixé sur le train (0,077) avant toute évaluation.

| | Valeur |
|---|---|
| Planètes retrouvées | 3 / 5, rappel 0,60 [0,15 ; 0,95] |
| Fausses alarmes | 39 sur 565 |
| Précision | 0,071 |
| AP | 0,622 (hasard ≈ 0,009) |
| AUC | 0,927 |

Rang des 5 planètes dans le classement du modèle : 1, 2, 3, 50 et 164 sur 570. Un astronome qui vérifie les 3 premières étoiles trouve 3 planètes ; en vérifiant les 50 premières, il en trouve 4.

Ces résultats sont compatibles avec la validation croisée. Avec 5 planètes, ils la confirment sans pouvoir l'affiner.

## Leçons

- Avec un déséquilibre extrême, il faut traduire chaque taux de fausses alarmes en nombre d'étoiles à vérifier.
- Les artefacts instrumentaux peuvent créer des raccourcis qui donnent un bon score pour de mauvaises raisons.
- Une impression tirée de 4 étoiles peut être fausse : mon intuition sur BLS a été contredite par la mesure sur toutes les étoiles.
- Une bonne AUC ne suffit pas pour ajouter une variable : seule une comparaison appariée avec et sans elle montre si elle apporte une information nouvelle.

## Limites

- **37 planètes seulement.** Toutes les mesures sont bruitées ; les écarts sont toujours comparés à leur écart-type et au nombre de découpages gagnés.
- **Provenance des étiquettes.** Une partie des planètes provient d'autres campagnes d'observation, ce qui peut introduire un biais que le masquage ne corrige qu'en partie.
- **Choix guidés par la validation croisée.** Les seuils, la grille BLS et les réglages de la forêt ont été choisis en observant ces résultats, qui sont donc légèrement optimistes. Les réglages de la forêt ne sont pas optimisés.
- **Binaires et étoiles variables.** Les variables actuelles distinguent mal une planète d'une étoile binaire à éclipses ou d'une étoile variable régulière, qui se répètent elles aussi.
- **Analyse a posteriori** (sans modification du modèle) : la planète la moins bien classée du test présente ses creux les plus profonds près d'instants masqués. Le masquage a peut-être effacé une partie d'un vrai transit.

## Pistes

- Variables de forme des transits (creux en V contre creux à fond plat) et comparaison des transits pairs et impairs, pour écarter les binaires.
- Injection de transits synthétiques dans les courbes de non-planètes pour augmenter le nombre d'exemples positifs, puis réseau de neurones convolutif 1D.
- Validation croisée imbriquée pour régler les hyperparamètres sans biais.

## Reproduire

Le notebook tourne sur Kaggle (CPU suffisant) avec le jeu de données ajouté en entrée. Le calcul BLS prend environ 10 minutes ; ses résultats sont mis en cache dans `bls_*_P1000.csv` et `coherence_*_P1000.csv`.

Bibliothèques : numpy, pandas, matplotlib, scipy, scikit-learn, astropy, joblib.

## Structure du dépôt

```
exoplanet-detection/
├── notebooks/
│   └── 01_exploration_pretraitement.ipynb
└── README.md
```
