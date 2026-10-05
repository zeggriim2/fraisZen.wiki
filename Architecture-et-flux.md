# Architecture et flux

## Vue d’ensemble

```text
Navigateur Vue 3 / Vite
        │ Axios + JWT
        ▼
FrankenPHP / Symfony 8
        │
        ├── Controllers HTTP minces
        ├── CommandBus / QueryBus
        ├── Domain + Application handlers
        ├── Repositories Doctrine
        └── Services externes : Stripe, OpenRouteService, mailer
        │
        ▼
MySQL 8 + volume justificatifs + Mercure/Caddy selon l’environnement
```

## Contextes bornés

- **Auth** : inscription, JWT, profil, mot de passe et suppression de compte.
- **Person** : personnes du foyer et trajets favoris.
- **Expense** : dépenses, calculs, résumé, distance, justificatifs et exports.
- **Billing** : Stripe, webhooks et contrôle d’abonnement.
- **Admin** : utilisateurs, statistiques, fiscalité et barèmes.
- **SharedKernel** : bus, exceptions, UUID et services transverses.

## Flux d’écriture

1. Le contrôleur reçoit la requête.
2. Il construit une Command.
3. La Command est envoyée au `command.bus`.
4. Le handler applique les invariants métier.
5. Doctrine persiste la transaction.

## Flux de lecture

1. Le contrôleur construit une Query.
2. La Query est envoyée au `query.bus`.
3. Le QueryHandler interroge le repository.
4. La réponse est transformée en DTO ou JSON.

## Dépenses

La hiérarchie Doctrine utilise une Single Table Inheritance :

```text
Expense
├── TravelExpense
├── RemoteWorkExpense
├── TollExpense
├── MealExpense
└── ParkingExpense
```

## Frontend

```text
frontend/src/
├── api/          clients Axios typés
├── stores/       stores Pinia
├── views/        pages Vue Router
├── components/   composants réutilisables
├── composables/  logique réutilisable
├── types/        contrats TypeScript
└── utils/        formatage et gestion d’erreurs
```
