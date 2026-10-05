# Audit sécurité et préparation production

> Audit statique réalisé sur la branche `develop`. Cette page distingue les protections visibles dans le code des points qui nécessitent une correction ou une vérification dynamique.

## Risques prioritaires

### Critique — Contrôle d’appartenance des ressources

Les accès par identifiant doivent être systématiquement limités à l’utilisateur courant. Les personnes, dépenses, favoris, exports et justificatifs sont des ressources sensibles.

À vérifier/corriger en priorité dans les repositories et handlers :

- `Person` et `FavoriteRoute` ;
- `Expense` et sous-types ;
- résumé annuel et exports PDF/CSV ;
- justificatifs de parking ;
- endpoints de modification et suppression.

Références à auditer :

- `src/Expense/Infrastructure/Persistence/DoctrineExpenseRepository.php`
- `src/Person/Infrastructure/Persistence/DoctrinePersonRepository.php`
- handlers `src/Expense/Application/Command/`
- handlers `src/Person/Application/Command/`
- `src/Expense/Infrastructure/Http/ReceiptController.php`

Une authentification JWT valide ne suffit pas : un utilisateur authentifié ne doit jamais pouvoir deviner ou réutiliser l’identifiant d’une ressource appartenant à un autre compte.

### Haute — Impersonation administrateur

L’impersonation doit avoir une durée de vie courte, une audience explicite, un identifiant de token et une traçabilité. Référence : `src/Admin/Infrastructure/Http/AdminUser/ImpersonateController.php`.

### Haute — Justificatifs

Les fichiers PDF et pièces fiscales nécessitent des contrôles de taille, MIME, nom, chemin, ownership, téléchargement et suppression. Référence : `src/Expense/Infrastructure/Http/ReceiptController.php`.

### Moyenne — Configuration de développement

L’image de développement et les ports exposés sont adaptés au local mais ne doivent jamais être réutilisés tels quels en production : sudo dans le conteneur, MySQL/Mailpit/Vite exposés et configuration permissive.

### Moyenne — Cohérence documentaire

Le README, `FEATURES.md` et le code ne décrivent pas toujours le même niveau d’avancement. Stripe et certaines comparaisons fiscales sont présentes partiellement dans le code alors que `FEATURES.md` les marque encore comme non réalisées. Le Wiki doit utiliser les statuts `Présent`, `Partiel`, `Roadmap` et `À vérifier`.

### Moyenne — Offre affichée et quota gratuit

L’interface de pricing affiche des fonctionnalités telles que les trajets illimités, tandis que `FEATURES.md` prévoit encore un plan gratuit limité. Le comportement commercial réel doit être arrêté et documenté avant de présenter l’offre aux utilisateurs.

Références : `frontend/src/views/PricingView.vue`, `FEATURES.md`, `src/Billing/Infrastructure/Http/SubscriptionMiddleware.php`.

## Protections déjà présentes

- JWT sur l’API ;
- `ROLE_ADMIN` pour les routes d’administration ;
- `SubscriptionMiddleware` et réponse HTTP 402 ;
- séparation Domain/Application/Infrastructure ;
- secrets injectés par l’environnement dans le déploiement ;
- volume séparé pour les justificatifs ;
- CI avec tests, analyse statique et lint.

## Vérifications non exécutées dans l’analyse

Le checkout ne contenait pas `vendor/bin/pest` ni `frontend/node_modules`. Les tests Pest et le typecheck frontend n’ont donc pas été exécutés sur le VPS pendant cette analyse.

À exécuter dans l’environnement officiel Docker :

```bash
make test
make test-browser
make analyse
```

## Gate avant production multi-utilisateur

Avant d’annoncer une version production :

1. ajouter des tests d’accès croisé pour chaque ressource ;
2. tester les exports et justificatifs avec deux utilisateurs ;
3. tester l’impersonation et sa révocation/expiration ;
4. vérifier les uploads et les chemins de stockage ;
5. exécuter la suite CI complète ;
6. relire la configuration production effective, pas seulement Compose local.
