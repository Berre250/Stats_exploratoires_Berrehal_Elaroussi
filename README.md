# Gentils, méchants et personnages féminins chez Marvel et DC

**Équipe :** Amir Bouazza El Aroussi, Rabah Berrehal · Statistiques exploratoires · décembre 2026

**Jeu de données :** `super_heros` ([fiche](catalogue/super_heros/FICHE.md))

## Question

Nous avons voulu comparer les personnages de bandes dessinées Marvel et DC, avec deux questions de départ :

1. Les personnages gentils apparaissent-ils dans plus de numéros que les méchants ?
2. La part de personnages féminins est-elle différente chez Marvel et chez DC ?

## Jeu de données

Données de FiveThirtyEight, issues des wikis de fans Marvel Wikia et DC Wikia (collecte de 2014), sous licence CC BY 4.0. Une ligne représente un personnage. Après la préparation, nous avons gardé 17 442 lignes sur 23 272 (74,9 %).

## Reproduire l'analyse

```bash
git clone https://github.com/Berre250/Stats_exploratoires_Berrehal_Elaroussi.git
cd Stats_exploratoires_Berrehal_Elaroussi
pip install -r requirements.txt
jupyter lab notebooks/analyse.ipynb
```

Puis, dans Jupyter : _Noyau → Redémarrer et tout exécuter_.

## Résultats clés

1. **Les gentils apparaissent le plus :** leur médiane est de 7 numéros, contre 3 pour les méchants (test de Welch : p ≈ 10⁻²¹⁹, d de Cohen = 0,55, effet moyen).
2. **L'écart entre gentils et méchants dépend de l'époque :** la médiane est de 19 contre 8 pour les personnages créés dans les années 1960, et de 4 dans les deux camps pour ceux des années 2000.
3. **La part de personnages féminins diffère peu :** 28,5 % chez DC et 24,3 % chez Marvel. L'écart est significatif (khi-deux : p ≈ 3 × 10⁻⁹) mais pas important (V de Cramér = 0,045).

![Apparitions selon le camp](figures/apparitions_selon_camp.png)

_Lecture : les gentils ont la médiane la plus haute (7 numéros), devant les neutres (4) et les méchants (3). L'échelle est logarithmique._

## Limites

- **Collecte et sélection :** les wikis sont écrits par des fans et renseignent mieux les personnages populaires. Les lignes retirées concernent des personnages moins connus (médiane de 2 apparitions contre 4).
- **Variable confondante :** un personnage ancien a eu plus de temps pour accumuler des apparitions. Nos tests montrent un lien, pas une cause.

## Répartition du travail

- **Amir Bouazza El Aroussi :** parties 0 à 3 du notebook.
- **Rabah Berrehal :** création du dépôt, parties 4 à 6 du notebook, README.

## Usage de l'IA

- **Parties 4 à 6 et README (Rabah) :** Claude (Anthropic) a corrigé le code des parties 4 et 5, reformulé les hypothèses, la justification des tests et l'explication de la petite p-valeur du test 2, et mis en forme la partie 6 . Les interprétations partent des réponses de Rabah, que Claude a corrigées et complétées avec les chiffres.
- **Parties 0 à 3 (Amir) :** Claude (Anthropic) reformulation des reponses et ajustement des cellules de code

## Sources

- Données : FiveThirtyEight. _Comic Books Are Still Made By Men, For Men And About Men_, données `comic-characters`. https://github.com/fivethirtyeight/data. Licence CC BY 4.0.
