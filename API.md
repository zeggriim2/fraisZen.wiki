# API

Les routes API sont préfixées par `/api` et utilisent JWT, sauf les routes explicitement publiques.

## Authentification

| Méthode | Route | Usage |
|---|---|---|
| POST | `/api/auth/register` | Inscription |
| POST | `/api/auth/login` | Connexion et obtention du JWT |
| GET | `/api/auth/me` | Utilisateur courant |
| PATCH | `/api/auth/me` | Mise à jour du profil |
| PATCH | `/api/auth/me/password` | Changement de mot de passe |
| DELETE | `/api/auth/me` | Suppression du compte |
| POST | `/api/auth/forgot-password` | Demande de réinitialisation |
| POST | `/api/auth/reset-password` | Réinitialisation |

## Personnes et favoris

| Méthode | Route | Usage |
|---|---|---|
| GET/POST | `/api/persons` | Lister/créer une personne |
| GET/PUT/DELETE | `/api/persons/{id}` | Lire/modifier/supprimer |
| GET/POST | `/api/persons/{personId}/favorite-routes` | Lister/créer un favori |
| PUT/DELETE | `/api/persons/{personId}/favorite-routes/{id}` | Modifier/supprimer un favori |

## Dépenses

| Méthode | Route | Usage |
|---|---|---|
| GET | `/api/expenses` | Filtrer les dépenses |
| POST | `/api/expenses` | Créer une dépense |
| PATCH/DELETE | `/api/expenses/{id}` | Modifier/supprimer |
| POST | `/api/expenses/bulk-travel` | Créer des trajets en masse |
| GET | `/api/expenses/summary` | Résumé annuel |
| GET | `/api/expenses/summary/pdf` | Export PDF |
| GET | `/api/expenses/summary/csv` | Export CSV |
| GET | `/api/expenses/distance` | Calcul de distance |
| GET | `/api/expenses/fiscal-config/{year}` | Configuration fiscale |
| GET | `/api/baremes/{year}` | Barème kilométrique |
| POST/GET/DELETE | `/api/expenses/{id}/receipt` | Justificatif parking |

## Billing et administration

| Méthode | Route | Usage |
|---|---|---|
| POST | `/api/billing/checkout` | Checkout Stripe |
| POST | `/api/billing/portal` | Portail client Stripe |
| POST | `/api/billing/webhook` | Webhook Stripe |
| * | `/api/admin/*` | Administration, `ROLE_ADMIN` requis |

## Conventions

- Les contrôleurs restent minces.
- Les erreurs métier sont converties en réponses HTTP explicites.
- Les contrôles d’ownership sont obligatoires pour toute ressource utilisateur.
- Les exports ne doivent jamais contourner les filtres de personne et d’année.
