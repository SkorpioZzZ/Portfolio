# Portfolio d'Alexandre Zapolski

**Site en ligne : [skorpiozzz.github.io/Portfolio](https://skorpiozzz.github.io/Portfolio/)**

Portfolio personnel présentant mon parcours, mes compétences et mes projets en développement web.

## À propos

Je suis Alexandre Zapolski, développeur web junior en formation en Bachelor Développement Web.

Ce portfolio me permet de présenter mon évolution, mes compétences techniques et les projets que je réalise dans le cadre de ma formation et de mon apprentissage personnel.

## Technologies utilisées

- **HTML5** — structure et sémantique
- **CSS3** — mise en page, responsive design et thèmes
- **JavaScript** — interactions et fonctionnalités dynamiques
- **Git / GitHub** — gestion du code source et versionnement

Les polices (Inter, Barlow Condensed, JetBrains Mono) sont auto-hébergées dans `assets/fonts/` : aucune requête n'est envoyée à Google Fonts.

## Fonctionnalités

Le portfolio comprend notamment :

- une présentation de mon parcours ;
- une section dédiée à mes compétences ;
- une présentation de mes projets et de mon homelab ;
- un formulaire de contact fonctionnel, ainsi qu'un lien e-mail direct ;
- un changement de thème clair/sombre, qui suit le réglage du système tant qu'aucun choix n'a été fait ;
- une interface responsive adaptée aux différents écrans ;
- des améliorations liées à l'accessibilité et à l'expérience utilisateur.

## Projets présentés

### Nexa

Une application web de gestion de projets permettant d'organiser les tâches, de suivre leur avancement et de gérer les membres d'une équipe avec un système de rôles et de permissions.

**Technologies :** React, Node.js, Express, PostgreSQL, Docker

- [Voir le site](https://dashboard-nexa.onrender.com/)
- [Voir le code](https://github.com/SkorpioZzZ/dashboard-nexa)

### Math Covering

Un site vitrine de démonstration pour une activité de covering et de detailing automobile.

**Technologies :** HTML, CSS, JavaScript

- [Voir le site](https://skorpiozzz.github.io/Math_Cov/)
- [Voir le code](https://github.com/SkorpioZzZ/Math_Cov)

### À table

Une application de recettes permettant de trouver une idée de repas grâce à une roulette, de filtrer les recettes et de gérer ses recettes personnelles.

**Technologies :** HTML, CSS, JavaScript

- [Voir le site](https://skorpiozzz.github.io/A-table/)
- [Voir le code](https://github.com/SkorpioZzZ/A-table)

### Outil de transfert de données archéologiques

Un outil réalisé pour une association d'archéologie : à partir d'un relevé de terrain, il génère automatiquement la fiche d'inventaire, les étiquettes à imprimer et un rapport des anomalies à vérifier, à la place d'une saisie manuelle de plusieurs milliers de lignes par an.

**Technologies :** Python, openpyxl, pyproj, ReportLab, Tkinter

- [Voir le code](https://github.com/SkorpioZzZ/outil-transfert-donnes-archeologies)

### Server Performance Stats

Un script qui affiche l'état d'un serveur Linux : utilisation du processeur, de la mémoire et du disque, processus les plus gourmands, temps de fonctionnement et tentatives de connexion suspectes.

**Technologies :** Bash, Linux, awk

- [Voir le code](https://github.com/SkorpioZzZ/server-performance-stats)

### Homelab

Un serveur personnel basé sur un ancien Dell Latitude E5510 sous Debian GNU/Linux 13, mis en place pour expérimenter l'administration système Linux, l'auto-hébergement de services, la conteneurisation, le réseau et la sécurité.

- **Matériel :** Dell Latitude E5510, Intel Core i5 M 560, 4 Go de RAM, SSD 250 Go
- **Système et services :** Debian 13, Docker, Docker Compose, AdGuard Home, n8n, Portainer CE, Glances, Samba, Tailscale

- [Voir le projet sur GitHub](https://github.com/SkorpioZzZ/homelab-infrastructure)

D'autres projets seront ajoutés au fur et à mesure de leur réalisation.

## Déploiement

Le portfolio est un site statique hébergé avec **GitHub Pages**.

Les fichiers HTML, CSS et JavaScript sont directement servis par GitHub Pages, sans serveur backend nécessaire pour le fonctionnement du portfolio.

## Structure du projet

```text
Portfolio/
├── index.html
├── style.css
├── script.js
├── theme-init.js            # applique le thème avant le premier affichage
├── AZ.png                   # favicon
├── assets/
│   ├── fonts/               # polices WOFF2 auto-hébergées, licences OFL et README
│   ├── projets/             # captures des projets (WebP)
│   ├── CV-Alexandre-Zapolski.pdf
│   ├── homelab-dell.webp    # photo affichée sur le site
│   ├── homelab-dell.jpg     # original, non utilisé par la page
│   ├── homelab-schema.svg
│   └── portfolio-preview.png
├── .gitignore
└── README.md
```

## Évolution du projet

Ce portfolio évoluera progressivement avec l'ajout de nouveaux projets et l'amélioration de mes compétences en développement web.

L'objectif est de garder un portfolio représentatif de mon niveau et de mon évolution au cours de ma formation.

## Auteur

**Alexandre Zapolski**

Développeur web junior en formation.

---

© 2026 Alexandre Zapolski
