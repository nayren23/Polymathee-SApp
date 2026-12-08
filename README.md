# Polymathee - application web

Interface web du projet Polymathee. Elle permet de consulter et de visualiser des données relatives à l'apprentissage en Île-de-France à partir des réponses fournies par l'API Flask.

Le projet a été réalisé en groupe pendant l'année universitaire 2024-2025. Ma contribution principale portait sur le développement de l'application web et son intégration avec le backend.

## Ce que l'application permet de consulter

Les pages de l'application présentent notamment :

- les spécialités les plus courantes selon le type de diplôme ;
- les établissements proposant le plus de diplômes différents ;
- les villes d'origine des apprentis selon le diplôme et l'année ;
- la durée moyenne des formations ;
- les organismes de gestion et les établissements associés ;
- la proportion de jeunes déclarés en situation de handicap selon la spécialité.

Les résultats sont présentés sous forme de graphiques et de tableaux. Certaines vues utilisent des filtres, notamment par année scolaire et par diplôme.

## Technologies

- Angular 18
- TypeScript
- PrimeNG et PrimeFlex
- Chart.js
- RxJS
- Docker pour la construction de l'image du frontend

## Organisation du dépôt

Le code de l'application se trouve dans le dossier `Polymathee-SApp/` :

```text
Polymathee-SApp/
├── public/
├── src/
│   └── app/
│       ├── home/
│       ├── most-common-specialties/
│       ├── top-schools/
│       ├── ville-jeunes/
│       ├── duree-formation/
│       ├── organismes-gestion/
│       └── specialites-handicap/
├── Dockerfile
├── angular.json
└── package.json
```

Les noms de certains composants peuvent évoluer avec le code ; cette arborescence présente les principales vues actuellement présentes.

## Prérequis

- Node.js compatible avec Angular 18
- npm
- L'API [Polymathee-SME](https://github.com/nayren23/Polymathee-SME) démarrée et connectée à une base de données contenant les tables attendues

## Installation et lancement

Depuis la racine de ce dépôt :

```bash
cd Polymathee-SApp
npm ci
npm start
```

Le serveur de développement Angular est alors accessible à l'adresse indiquée dans le terminal, généralement `http://localhost:4200`.

## API

Le service Angular qui centralise les appels HTTP se trouve dans `src/app/api.service.ts`. Dans la version actuelle, l'URL de l'API est définie directement dans ce fichier :

```typescript
private apiUrl = 'http://127.0.0.1:5050';
```

Si le backend tourne sur une autre machine ou un autre port, adapter cette URL avant de lancer l'application.

## Build et tests

Depuis le dossier `Polymathee-SApp/` :

```bash
npm run build
npm test
```

Le projet inclut également un workflow GitHub Actions et un Dockerfile pour le frontend.

## Dépôt associé

- [Polymathee-SME](https://github.com/nayren23/Polymathee-SME) - API Flask et accès à la base MySQL

## État du projet

Projet universitaire terminé en 2025. Le dépôt est conservé pour présenter le travail réalisé ; il n'est pas annoncé comme une application de production maintenue.
