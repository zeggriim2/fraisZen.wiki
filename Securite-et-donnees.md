# Sécurité et données

## Authentification

- JWT pour l’API Symfony.
- Clés JWT et passphrase injectées par l’environnement.
- Routes publiques limitées à l’authentification et au webhook de facturation.
- Administration protégée par `ROLE_ADMIN`.

## Isolation des données

Les dépenses et personnes sont rattachées au compte utilisateur. Toute lecture, modification, suppression, export ou gestion de justificatif doit vérifier l’ownership côté backend.

Les contrôles frontend ne constituent jamais une protection suffisante.

## Abonnement

`SubscriptionMiddleware` protège les routes métier `/api/*` et renvoie HTTP 402 si le statut n’est pas `active`, sauf exceptions prévues pour auth, billing et administration.

Le frontend redirige alors l’utilisateur vers `/pricing`.

## Justificatifs

Les pièces peuvent contenir des données personnelles et fiscales. Elles sont stockées dans le volume configuré via `APP_SHARE_DIR` / `receipts_data`.

À contrôler avant production :

- taille maximale ;
- type MIME réel ;
- noms de fichiers ;
- accès inter-utilisateurs ;
- suppression et conservation ;
- absence d’exposition par URL directe.

## Secrets

Ne jamais versionner :

- clés JWT privées ;
- secrets Stripe ;
- secrets webhook ;
- mots de passe MySQL ;
- clé OpenRouteService ;
- tokens GitHub.

## Points de vigilance

- Les règles fiscales et barèmes doivent être versionnés par année.
- Les calculs doivent rester explicables et vérifiables.
- Les exports doivent conserver les contrôles d’ownership.
- Une fonctionnalité indiquée dans le README mais non confirmée par le code doit être marquée « à vérifier ».
