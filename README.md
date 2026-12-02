# Maxence Bourragué — Portfolio

Mon portfolio de développeur full stack, en ligne sur **[bourrague.pro](https://bourrague.pro)**.

Angular côté front, Java/Spring Boot côté back. Le site présente mon parcours, ma stack et une sélection de projets.

## Stack

- **Angular 19** (composants standalone)
- **Tailwind CSS** + **PrimeNG** / PrimeIcons
- **GitHub Actions** → déploiement automatique sur **GitHub Pages** à chaque push sur `main`

## Sections

- **Hero** : présentation
- **Compétences** : stack principale et technos du quotidien
- **Projets** : Boorise, ClearBoot, schema2md…
- **Contact**

## Lancer en local

```bash
npm install
npm start
```

Le site tourne sur `http://localhost:4200/`.

## Build

```bash
npm run build
```

Les fichiers sont générés dans `dist/maxence/browser`.

## Déploiement

Le workflow [`.github/workflows/deploy.yml`](.github/workflows/deploy.yml) build l'app et la publie sur la branche `gh-pages`. Le domaine `bourrague.pro` est configuré via `public/CNAME`.
