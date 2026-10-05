# Guide PO

## Proposition de valeur

FraisZen réduit les calculs manuels et les oublis liés à la préparation des frais professionnels réels. Il regroupe les données du foyer, applique les calculs kilométriques et produit un dossier exploitable pour la déclaration.

## Personas

### Salarié déclarant

Suit ses trajets domicile-travail, son télétravail et ses dépenses professionnelles.

### Foyer fiscal

Gère plusieurs personnes dans un même compte tout en conservant un calcul par déclarant.

### Administrateur

Administre les utilisateurs, les paramètres fiscaux et les barèmes kilométriques.

## Règles métier importantes

- Une dépense appartient à une personne suivie par le compte.
- Le résumé annuel est calculé pour une personne et une année.
- Les trajets sont regroupés par type de véhicule, puissance fiscale et caractère électrique.
- Les voitures électriques bénéficient d’une majoration de 20 % dans le calcul kilométrique.
- Les voitures sont bornées entre 3 et 7 CV dans le barème actuel.
- Le télétravail est calculé par journée saisie.
- Les repas intègrent la contribution employeur et le cas sans justificatif.
- Les exports PDF et CSV reprennent le résumé annuel et ses détails.
- Une réponse HTTP 402 signale un abonnement non actif sur les routes protégées.

## Critères d’acceptation transverses

Toute fonctionnalité métier doit :

- isoler les données entre comptes et personnes ;
- conserver une validation côté backend ;
- respecter le calcul fiscal et son année d’application ;
- être couverte par un test unitaire ou navigateur adapté ;
- expliquer son résultat à l’utilisateur ;
- ne pas présenter une fonctionnalité roadmap comme disponible.

## Fonctionnalités disponibles

- Saisie des cinq catégories de dépenses actuelles
- Favoris de trajets
- Import CSV
- Génération en masse de trajets
- Calcul de distance
- Résumé annuel
- Export PDF/CSV
- Aide à la déclaration 2042
- Administration fiscale et utilisateurs
- Paiement et accès par abonnement Stripe

## Roadmap priorisée

### P0 — Sécuriser la déclaration

- Assistant de déclaration complet
- Contrôles de cohérence
- Comparateur frais réels / abattement de 10 %
- Gestion multi-véhicule

### P1 — Constituer le dossier

- Coffre-fort de justificatifs et OCR
- Nouvelles catégories de frais
- Clôture annuelle guidée
- Rapprochement bancaire amélioré

### P2 — Automatiser l’usage

- Génération intelligente du calendrier
- Rappels personnalisés
- Espace foyer partagé
- Usage mobile et hors connexion
