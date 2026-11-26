# Repair Café des Lilas — Planning des ateliers

## Présentation

Ce projet a été réalisé dans le cadre de ma formation Conceptrice Développeuse d'Applications (CDA) de l'AFPA.

Il s'agit d'un moteur métier développé en JavaScript pour gérer le planning des ateliers du Repair Café des Lilas.

Le programme permet de consulter les ateliers, de gérer les inscriptions et d'affecter les bénévoles selon leurs compétences et leurs disponibilités.

## Fonctionnalités

Le moteur métier comprend neuf fonctions :

1. `placesRestantes` : calcule les places disponibles.
2. `normaliserTexte` : normalise un texte pour faciliter les recherches.
3. `filtrerAteliers` : filtre les ateliers selon différents critères.
4. `trierAteliers` : trie les ateliers par date, heure et places restantes.
5. `rechercherAteliers` : recherche des ateliers par titre.
6. `calculerStatistiques` : calcule les statistiques du planning.
7. `regrouperParMois` : regroupe les ateliers par mois.
8. `validerInscription` : vérifie les demandes d'inscription.
9. `affecterBenevoles` : affecte les bénévoles aux ateliers.

Les fonctions sont conçues pour ne pas modifier les données reçues.

## Exemples d'utilisation

Les fonctions du moteur métier peuvent être importées depuis le fichier `src/ateliers.js`.

### Normaliser un texte

```js
import { normaliserTexte } from './src/ateliers.js';

const resultat = normaliserTexte('Électroménager');

console.log(resultat);
// electromenager
```

### Affecter les bénévoles aux ateliers

```js
import { affecterBenevoles } from './src/ateliers.js';

const ateliers = [
    {
        id: 'A01',
        categorie: 'velos',
        date: '2026-11-07',
        debut: '09:00',
        dureeMinutes: 60,
    },
    {
        id: 'A02',
        categorie: 'textiles',
        date: '2026-11-07',
        debut: '09:30',
        dureeMinutes: 60,
    },
];

const benevoles = [
    {
        id: 'B01',
        competences: ['velos', 'textiles'],
        disponibilites: [
            {
                date: '2026-11-07',
                debut: '09:00',
                fin: '12:00',
            },
        ],
    },
    {
        id: 'B02',
        competences: ['velos'],
        disponibilites: [
            {
                date: '2026-11-07',
                debut: '09:00',
                fin: '12:00',
            },
        ],
    },
];

const resultat = affecterBenevoles(ateliers, benevoles);

console.log(resultat);
```

Résultat attendu :

```js
{
    affectations: {
        A02: 'B01',
        A01: 'B02'
    },
    nonPourvus: []
}
```

L'algorithme traite en priorité les ateliers ayant le moins de candidats. Il respecte les compétences, les disponibilités et les contraintes de chevauchement des horaires.

Les données d'entrée ne sont pas modifiées.

## Technologies utilisées

- JavaScript (modules ES)
- Node.js
- npm
- Git et GitHub
- ESLint
- Prettier
- Node.js Test Runner

## Installation

Cloner le dépôt GitHub :

```bash
git clone URL_DU_DEPOT
cd ateliers-repair-cafe
```

Installer les dépendances :

```bash
npm install
```

## Commandes disponibles

| Commande               | Description                   |
| ---------------------- | ----------------------------- |
| `npm test`             | Exécute les tests automatisés |
| `npm run lint`         | Vérifie la qualité du code    |
| `npm run format`       | Formate le code avec Prettier |
| `npm run format:check` | Vérifie le formatage          |

## Tests automatisés

Le projet contient :

- 23 tests de spécification fournis par l'AFPA.
- 10 tests personnels couvrant notamment les cas limites.

Résultat obtenu : **33 tests réussis, 0 fail**.

Les tests personnels vérifient notamment les listes vides, les ateliers complets, les accents, les égalités de tri, les inscriptions des mineurs et les bénévoles indisponibles.

## Organisation du projet

```text
ateliers-repair-cafe/
    data/
        ateliers.json
         benevoles.json
    src/
         ateliers.js
         donnees.js
    test/
         ateliers.spec.test.js
         mes-tests.test.js
    docs/
        algorithmes.md
         README.md
        package.json
```

## Documentation des algorithmes

Les explications des principaux algorithmes, notamment l'affectation des bénévoles, sont disponibles dans `docs/algorithmes.md`.

## Contexte pédagogique

Projet réalisé dans le cadre du jalon 4 — Révision ciblée : JavaScript et algorithmique, formation CDA AFPA, octobre 2026.
