# Documentation des algorithmes — Repair Café des Lilas

## 1. Présentation

Le projet utilise plusieurs algorithmes JavaScript pour gérer les ateliers, les inscriptions et les bénévoles.

Les fonctions sont développées dans `src/ateliers.js`.

Elles respectent le principe des fonctions pures : elles ne modifient pas les données reçues et produisent un résultat à partir de leurs paramètres.

## 2. Filtrage des ateliers

**Fonction :** `filtrerAteliers`

Cette fonction sélectionne les ateliers selon plusieurs critères facultatifs :

- La catégorie.
- La date de début et la date de fin.
- Le nombre minimal de places restantes.

Les critères sont cumulés avec une logique ET : un atelier doit respecter toutes les conditions renseignées.

La méthode `.filter` permet de créer un nouveau tableau sans modifier le tableau d'origine.

## 3. Tri des ateliers

**Fonction :** `trierAteliers`

Les ateliers sont classés selon trois priorités :

1. Date croissante.
2. Heure de début croissante.
3. Places restantes décroissantes, si la date et l'heure sont identiques.

La méthode `.sort` est appliquée à une copie du tableau.

En cas d'égalité complète, l'ordre initial est conservé grâce au tri stable de JavaScript.

## 4. Regroupement par mois

**Fonction :** `regrouperParMois`

Cette fonction utilise `.reduce` pour regrouper les ateliers selon leur année et leur mois.

La méthode `.slice(0, 7)` extrait la partie `AAAA-MM` de chaque date.

L'accumulateur contient progressivement les groupes d'ateliers.

Les clés des mois sont ensuite triées chronologiquement avec `Object.entries`, `.sort` et `Object.fromEntries`.

## 5. Calcul des statistiques

**Fonction :** `calculerStatistiques`

Le programme calcule :

- Le nombre total d'ateliers.
- Le nombre total de places.
- Le nombre d'inscrits.
- Le taux de remplissage global.
- La moyenne d'inscrits par atelier.
- Les statistiques par catégorie.
- La catégorie la plus demandée.

Le taux de remplissage est calculé ainsi :

`(nombre d'inscrits / nombre de places) × 100`

Les divisions par zéro sont évitées lorsque le nombre de places est nul.

## 6. Affectation des bénévoles — Algorithme glouton

**Fonction :** `affecterBenevoles`

### Objectif

Affecter les bénévoles aux ateliers en tenant compte de leurs compétences, de leurs disponibilités et des conflits d'horaires.

### Contraintes

Un bénévole doit :

- Posséder la compétence correspondant à la catégorie de l'atelier.
- Être disponible pendant toute la durée de l'atelier.
- Ne pas être affecté à deux ateliers qui se chevauchent.

### Étapes de l'algorithme

1. Convertir les horaires en minutes pour faciliter les comparaisons.
2. Rechercher les bénévoles compétents et disponibles pour chaque atelier.
3. Trier les ateliers en commençant par ceux qui possèdent le moins de candidats possibles.
4. En cas d'égalité, traiter les ateliers par date et heure croissantes.
5. Écarter les bénévoles déjà occupés sur un créneau incompatible.
6. Choisir le bénévole ayant le moins d'ateliers attribués.
7. En cas d'égalité de charge, choisir le premier identifiant.
8. Enregistrer l'affectation et mettre à jour la charge et les occupations.
9. Ajouter les ateliers sans bénévole disponible dans `nonPourvus`.

### Pourquoi un algorithme glouton ?

L'algorithme prend une décision à chaque étape en choisissant le meilleur candidat disponible selon les règles définies.

Il ne revient pas sur les affectations précédentes.

Cette stratégie est relativement simple à mettre en œuvre et respecte les contraintes métier du défi.

### Limite

L'algorithme glouton ne garantit pas toujours le nombre maximal d'ateliers pourvus.

Une stratégie avec retour arrière pourrait parfois trouver une meilleure répartition, mais elle serait plus complexe.

### Pseudo-code de l'affectation

```text
DÉBUT

    SI ateliers ou benevoles ne sont pas des tableaux ALORS
        Lever une TypeError
    FIN SI

    Initialiser affectations et nonPourvus

    POUR CHAQUE bénévole
        Initialiser sa charge à 0
        Initialiser ses occupations à une liste vide
    FIN POUR

    POUR CHAQUE atelier
        Convertir son heure de début en minutes
        Calculer son heure de fin

        POUR CHAQUE bénévole
            SI le bénévole possède la compétence nécessaire
            ET est disponible pendant toute la durée de l'atelier ALORS
                Ajouter le bénévole aux candidats
            FIN SI
        FIN POUR
    FIN POUR

    Trier les ateliers par nombre croissant de candidats
    En cas d'égalité, trier par date puis par heure de début

    POUR CHAQUE atelier préparé

        Écarter les candidats ayant une occupation incompatible

        Trier les candidats libres par charge croissante
        En cas d'égalité, trier par identifiant

        SI aucun candidat n'est libre ALORS
            Ajouter l'atelier à nonPourvus
        SINON
            Choisir le premier candidat
            Enregistrer son affectation
            Augmenter sa charge de 1
            Ajouter le créneau à ses occupations
        FIN SI

    FIN POUR

    Trier les identifiants des ateliers non pourvus

    RETOURNER affectations et nonPourvus

FIN
```

### Complexité algorithmique

On note :

- a : le nombre d'ateliers.
- b : le nombre de bénévoles.
- c : le nombre maximal de compétences par bénévole.
- d : le nombre maximal de créneaux de disponibilité par bénévole.

| Opération                            | Complexité temporelle       |
| ------------------------------------ | --------------------------- |
| Initialisation des bénévoles         | O(b)                        |
| Recherche des candidats              | O(a × b × (c + d))          |
| Tri des ateliers                     | O(a log a)                  |
| Vérification des conflits d'horaires | O(a² × b), borne supérieure |
| Tri des candidats libres             | O(a × b log b)              |
| Tri des ateliers non pourvus         | O(a log a)                  |

La recherche des candidats nécessite de parcourir les bénévoles pour chaque atelier. Les méthodes `includes` et `some` parcourent respectivement les compétences et les disponibilités.

La vérification des conflits parcourt les occupations déjà enregistrées pour chaque candidat. Dans le pire cas, un bénévole peut avoir jusqu'à a occupations.

La complexité temporelle totale est donc majorée par :

`O(a × b × (c + d) + a log a + a² × b + a × b log b)`

Cette estimation suppose un coût de tri en O(n log n) et des comparaisons de chaînes de longueur bornée.

Si le nombre de compétences et de disponibilités est considéré comme constant, la complexité se simplifie en :

`O(a log a + a² × b + a × b log b)`

La complexité spatiale est de `O(a × b + a + b)`, principalement à cause des listes de candidats, des occupations et des affectations.

### Exemple déroulé à la main

Les données suivantes constituent un exemple fictif destiné à illustrer le fonctionnement de l'algorithme.

Les trois ateliers ont lieu le même jour.

#### Ateliers

| Identifiant | Catégorie | Début | Fin   |
| ----------- | --------- | ----- | ----- |
| A01         | Vélos     | 09:00 | 10:00 |
| A02         | Textiles  | 09:30 | 10:30 |
| A03         | Vélos     | 10:00 | 11:00 |

#### Bénévoles

| Identifiant | Compétences     | Disponibilité |
| ----------- | --------------- | ------------- |
| B01         | Vélos, Textiles | 09:00–12:00   |
| B02         | Vélos           | 09:00–12:00   |

#### Étape 1 : recherche des candidats

| Atelier | Candidats | Nombre |
| ------- | --------- | ------ |
| A01     | B01, B02  | 2      |
| A02     | B01       | 1      |
| A03     | B01, B02  | 2      |

#### Étape 2 : tri des ateliers

L'atelier A02 est prioritaire, car il ne possède qu'un seul candidat.

Les ateliers A01 et A03 possèdent deux candidats chacun. Ils sont donc départagés par leur heure de début.

Ordre de traitement : A02 → A01 → A03.

#### Étape 3 : affectation de A02

B01 est le seul candidat compétent et disponible.

- Affectation : A02 → B01.
- Charge de B01 : 1.
- Charge de B02 : 0.

#### Étape 4 : affectation de A01

B01 est déjà occupé de 09:30 à 10:30.

Son occupation chevauche le créneau de A01, prévu de 09:00 à 10:00.

B01 est donc écarté.

- Affectation : A01 → B02.
- Charge de B01 : 1.
- Charge de B02 : 1.

#### Étape 5 : affectation de A03

B01 est encore occupé jusqu'à 10:30.

B02 termine son premier atelier à 10:00, exactement à l'heure de début de A03. Il n'y a donc pas de chevauchement.

- Affectation : A03 → B02.
- Charge de B01 : 1.
- Charge de B02 : 2.

#### Résultat final

```js
{
    affectations: {
        A02: 'B01',
        A01: 'B02',
        A03: 'B02'
    },
    nonPourvus: []
}
```

Les trois ateliers sont pourvus. Les compétences, les disponibilités et les contraintes de chevauchement sont respectées.

## 7. Tests automatisés

Le projet utilise le module de test intégré à Node.js.

Les tests vérifient notamment :

- Les tableaux vides.
- Les ateliers complets.
- La normalisation des textes.
- Les égalités de tri.
- Les inscriptions invalides.
- Les bénévoles indisponibles.
- Les contraintes d'affectation.

Lors de la dernière vérification, 33 tests ont réussi sans échec.

## 8. Qualité du code

Les commandes utilisées sont :

- `npm test` : exécution des tests.
- `npm run lint` : analyse statique avec ESLint.
- `npm run format` : formatage avec Prettier.
- `npm run format:check` : vérification du formatage.

Ces contrôles contribuent à maintenir un code lisible et cohérent.
