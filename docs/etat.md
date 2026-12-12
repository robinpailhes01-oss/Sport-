# État du projet

*Mis à jour le 13 décembre 2026.*

## Où on en est

Deux recherches et une conception produit sont terminées. Aucun code de la nouvelle app n'existe encore. ASCENT (ce dépôt) reste le prototype web, inchangé.

| Document | Contenu |
|---|---|
| `reports/Apps sport IA marché et lancement.md` (8 déc.) | Marché, concurrents, avis clients, TikTok/Instagram, design, prix, règles Apple |
| `reports/Process app iOS WHOOP et distribution.md` (12 déc.) | Chemin vers TestFlight avec Expo, composants, WHOOP, distribution |
| `docs/produit-v1.md` (13 déc.) | **Fiche produit de la v1** : promesse, journée type, IA qui fait les plans, jeu, écrans, liste v1, reprise d'ASCENT, décisions |

Notes des 4 agents de conception : `research_notes/Conception app/` (boucle quotidienne, IA, jeu, avocat de l'utilisateur).

Décisions déjà prises : voir `docs/decisions.md` (WHOOP juste un exemple, IA qui fait les plans, récupération saisie à la main).

## Décisions en attente de Robin

Les 10 décisions de la partie 10 de `docs/produit-v1.md` (IA dans la v1, quand l'IA tourne, données, test de 14 jours, mot « Palier », saisons de 12 semaines, promesse, jeu visible, modèle d'IA, plafond de dépense IA par mois), plus : design, nom de l'app, prix, son cadre (heures, budget, règle d'arrêt).

## Prochaines actions de Robin (avant que l'agent puisse coder)

1. Lire `docs/produit-v1.md` et trancher les décisions.
2. Commencer le test : noter chaque matin sa forme dans Notes pendant 14 jours, et ce qu'il change dans sa séance.
3. App Store Connect : accepter le dernier contrat, déclarer le statut de professionnel européen, répondre au classement par âge.
4. Créer un compte expo.dev et un jeton d'accès, à ranger dans les secrets de l'environnement (jamais dans le chat).
5. Choisir un nom provisoire.
