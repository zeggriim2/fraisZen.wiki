# Déploiement

## CI

Le workflow `.github/workflows/ci.yaml` se déclenche sur :

- push vers `main` ;
- pull request ;
- déclenchement manuel.

Il couvre les tests backend, la qualité PHP/TypeScript et le lint du dépôt.

## Production

Le workflow `.github/workflows/cd-prod.yml` est déclenché par un tag `v*` ou manuellement.

Il :

1. construit l’image FrankenPHP de production ;
2. la publie dans GHCR ;
3. prépare les variables d’environnement ;
4. crée ou met à jour la stack FraisZen via l’API Portainer.

## Variables sensibles

La production doit fournir via GitHub Environment/Secrets :

- secrets applicatifs Symfony ;
- accès MySQL ;
- clés JWT ;
- secrets Mercure ;
- clés Stripe ;
- clé OpenRouteService ;
- accès Portainer.

Aucune valeur réelle ne doit être ajoutée au dépôt ou au Wiki.

## Procédure de release

```bash
git tag vX.Y.Z
git push origin vX.Y.Z
```

Le merge final et le choix de la release restent humains.
