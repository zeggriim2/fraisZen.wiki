# Développement local

## Prérequis

- Docker et Docker Compose v2
- Node.js 20+ pour le frontend hors conteneur
- accès au dépôt GitHub

## Démarrage

```bash
make start
make fixtures
cd frontend && npm install && npm run dev
```

L’application est accessible sur `https://localhost` avec le certificat de développement.

## Commandes Makefile

```bash
make up
make down
make logs
make bash
make vendor
make sf c='...'
make composer c='...'
make test
make test-browser
make lint
make phpstan
make psalm
make typecheck
make analyse
```

Les commandes PHP, Composer et Symfony doivent être lancées dans Docker via `make`.

## Vérifications

- `make test` : tests unitaires Pest ;
- `make test-browser` : tests navigateur ;
- `make analyse` : PHP CS Fixer, PHPStan, Psalm, TypeScript, Hadolint et Actionlint.

## Données de démonstration

`make fixtures` réinitialise la base et charge les comptes de test documentés dans le README. Ces identifiants sont réservés au développement local et ne doivent jamais être utilisés en production.
