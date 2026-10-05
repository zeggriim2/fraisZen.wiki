# FraisZen

FraisZen aide les salariés français à préparer leur déclaration de frais professionnels au régime des frais réels.

L’application centralise les personnes du foyer fiscal, les dépenses professionnelles, les calculs kilométriques, les justificatifs et les exports nécessaires à la déclaration.

> FraisZen est un outil d’aide à la préparation. L’utilisateur reste responsable de la vérification des règles fiscales et de sa déclaration.

## Navigation

### Produit et utilisateurs

- [[Guide-utilisateur]] — parcours de l’utilisateur salarié
- [[Guide-PO]] — proposition de valeur, règles métier et critères d’acceptation
- [[Documentation-fonctionnelle]] — fonctionnalités présentes, limites et comportements
- [[Roadmap-produit]] — évolutions recommandées et priorités

### Technique

- [[Documentation-technique]] — architecture, contextes et conventions
- [[Architecture-et-flux]] — vue d’ensemble backend/frontend/infrastructure
- [[API]] — routes HTTP principales
- [[Sécurité-et-données]] — authentification, abonnement, ownership et justificatifs
- [[Audit-securite]] — risques critiques et gates avant production
- [[Développement-local]] — Docker, Makefile et tests
- [[Déploiement]] — CI/CD et production
- [[Workflow-agents-IA]] — règles de travail des agents et pull requests

## Fonctionnalités principales

- Saisie de trajets, télétravail, péages, repas et parkings
- Trajets favoris et génération en masse
- Calcul de distance via service externe
- Calcul des indemnités kilométriques
- Résumé annuel par personne
- Exports PDF et CSV
- Aide au report dans la déclaration 2042
- Gestion multi-personnes
- Abonnement Stripe
- Administration des utilisateurs et des paramètres fiscaux

## Statut de la documentation

Cette documentation cible la branche `develop`. Les éléments explicitement indiqués comme roadmap ne doivent pas être présentés comme disponibles en production.
