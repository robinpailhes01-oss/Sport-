# Le produit, version 1 — la spec pour Robin

*Décembre 2026. Synthèse des quatre notes de conception (boucle quotidienne, IA, jeu, avocat de l'utilisateur), arbitrée par le chef de produit. Rien n'est décidé tant que Robin n'a pas tranché la partie 10.*

**Comment lire les chiffres.** Chaque chiffre vient des notes. Trois étiquettes :
- **(preuve)** : relevé dans les recherches (avis App Store, Reddit, Apple…).
- **(objectif à nous)** : une cible qu'on se fixe, sans source extérieure.
- **(valeur de départ)** : un réglage à ajuster sur tes propres données.

---

## 1. En une phrase

> **« Ta séance s'adapte à ta forme du jour. Tu notes, elle ajuste, tu progresses. »**

Pourquoi celle-là : elle nomme la seule chose que personne ne fait bien, se vérifie en une matinée, et évite « IA » et « jeu », deux mots qui font fuir les pratiquants de muscu.

**Pour qui**

| Persona | Ce qu'il veut | Pour la v1 |
|---|---|---|
| **A. Le sportif équipé (toi)** : muscu 3 à 5 fois par semaine, montre ou bracelet | « Ajuste la séance d'aujourd'hui à mon état, et garde mes chiffres au même endroit » | **La cible.** Tu es l'utilisateur zéro |
| B. Le fidèle de Hevy | Noter en un tap, voir la dernière fois et ses records | On ne le chasse pas ; on doit juste être aussi rapide |
| C. Le débutant qui reprend | « Dis-moi quoi faire et montre-moi que je progresse » | Celui qui aime le plus les plans IA. Plus tard |

---

## 2. Pourquoi on gagne (et où on ne gagne pas)

Soyons francs : chaque morceau existe déjà ailleurs, souvent gratuit. On ne peut être **nettement meilleur que sur un seul point** : *transformer « comment je me sens ce matin » en un changement concret des séries d'aujourd'hui, dans un carnet aussi rapide que Hevy, sans culpabiliser.*

| Alternative | Pourquoi les gens y restent | Ce qu'on doit faire mieux |
|---|---|---|
| **Hevy** | Gratuit, rapide, en français, 4,9★ avec 12 696 notes en France (preuve) | Être **aussi rapide** à noter (sinon rien d'autre ne compte), puis ajuster la séance à la forme du jour |
| **Strong** | Simple, licence à vie à 79,99–99,99 $ (preuve) | Pareil, plus « la cible de la prochaine fois » calculée pour toi (demandée dans 88 avis, preuve) |
| **ChatGPT + Notes** | Gratuit, marche bien pour qui sait le guider | La mémoire et l'exécution : le plan vit là où tu notes, se souvient de tes blessures et progresse tout seul |
| **L'app de ta montre** (WHOOP, Garmin…) | Déjà payée ; WHOOP ajoute la détection automatique des séries en février 2027 (preuve) | La progression sur plusieurs semaines et un jeu qui pardonne. Ne jamais dire « WHOOP est nul en muscu » |

Ce qu'on assume : au mieux jeu égal avec Hevy (vitesse), ChatGPT (IA) et Liftoff (jeu). Et au moins 9 petites apps de 2026 annoncent déjà « s'adapte à ta récup » (preuve). On gagne sur **l'exécution** de l'ajustement, pas sur le slogan.

---

## 3. La journée type dans l'app

| Moment | Ce que tu fais | Ce que l'app fait | Temps |
|---|---|---|---|
| Matin | Sur la notification (à ton heure) : ton ressenti 1 à 5 (« Épuisé » → « Au top ») ou le score de ta montre 0-100 | L'effet concret : « Forme basse 2e jour → séance gardée, 1 série de moins sur les accessoires, 1re série lourde plus légère. [Ignorer] » + courbe 7 jours | 2 taps, ~5 s |
| Avant la séance | « Commencer » | La séance, changements visibles (série barrée) | 1 tap |
| Pendant | Séries déjà remplies (la dernière fois, ou la cible). Un tap = notée. Sinon + / −, jamais le clavier | Minuteur de repos automatique, médaille sur un vrai record, « Facile / Juste / Dur » facultatif après chaque exercice | **1 tap par série** |
| Après | « Terminer » | L'XP expliqué et **les cibles de la prochaine fois** : « Prochaine fois : 82,5 × 8 » | ~10 s |
| Jour de repos | Le check-in, et si tu veux une quête de récup (10 min de mobilité, marche) | « Repos prévu. Ça compte. » La semaine reste tenue | 2-3 taps |
| Soir | Rien. Si besoin : « Demain pas dispo » | La semaine se réorganise sans reproche | 0-1 tap |
| Dimanche | Tu fais défiler « Ma semaine » | Séances tenues, tonnage, records, forme vs performance, aperçu de la semaine suivante | ~30 s |

Trois règles : **le check-in change toujours quelque chose** (même « Forme OK → vise le record au squat ») ; **rien entre deux séries** (ni jeu, ni IA, ni pop-up) ; **le plan reste stable sur un bloc de 4 semaines**, sinon « battre la dernière fois » n'a plus de sens.

---

## 4. L'IA qui fait les plans

### Ce qu'elle fait, ce qu'elle ne fait pas

| | L'IA (Claude, sur un serveur) | Le moteur (du code fixe, sur le téléphone, sans réseau) |
|---|---|---|
| Inscription | Écrit un bloc de 4 semaines à partir du questionnaire | Vérifie le plan ; s'il est faux, prend un plan modèle |
| Fin de bloc (toutes les 4 semaines) | Propose le bloc suivant, avec ses raisons tirées de **tes** chiffres | Prépare le résumé : séances faites, progression, stagnation, tendance de forme |
| À la demande (« refais mon plan », blessure, nouveau matériel) | Refait le plan en gardant ce que tu as verrouillé | Limite le nombre de demandes, affiche le quota |
| Chaque jour | **Rien** | Ajuste à la forme du jour, calcule les charges, l'XP, les explications |

**Elle ne fait jamais** : discuter avec toi (pas de coach en chat), décider la séance du jour, choisir les poids (le moteur les calcule à partir de tes séries, donc l'IA ne peut pas prescrire une charge dangereuse), toucher à l'XP ou aux niveaux, t'envoyer des messages d'elle-même, parler calories ou poids du corps.

*Arbitrage :* la note 02 prévoyait une révision IA chaque dimanche, la note 01 un plan stable sur le bloc. Je choisis la stabilité : le dimanche, c'est le code qui fait le bilan et signale une stagnation (décision 2).

### Les règles de la forme du jour (du code, pas de l'IA)

Ta saisie est rangée en trois niveaux : **bas / moyen / haut**. Ressenti 1-2 = bas, 3 = moyen, 4-5 = haut. Pour un score 0-100, on compare à **ta** médiane des 14 derniers jours : 15 points en dessous = bas (valeurs de départ).

| Situation | Ce qui change (valeurs de départ) |
|---|---|
| Un jour bas | Séance gardée. 1re série lourde −5 à −10 %, accessoires −1 série. Quête mobilité proposée en option |
| 3 jours bas d'affilée ou plus | « Séance allégée » : effort plafonné (RPE ~7, l'échelle d'effort ressenti de 1 à 10), on retire la série la plus lourde, ~−30 % de séries d'accessoires ; proposition d'avancer la semaine de décharge |
| Score bas mais tu te sens bien | On croit ton ressenti : plan gardé, score affiché pour info |
| Haut | Pas de hausse automatique au-delà de la progression normale (plafonnée à +5 % par séance) ; série bonus en option |
| Pas de saisie, ou saisie de plus de 20 h | Plan tel quel, pas de rappel |
| Stagnation sur 2 gros exercices | Signalé pour le prochain bloc (on change les répétitions, pas la charge) |

**Jamais interdire, toujours contournable.** Chaque séance ajustée a un bouton « Faire la séance prévue ». L'ignorer ne coûte ni XP ni semaine tenue. Les applis qui disent « repose-toi » tous les jours se font détester : « I'd never workout if I listened to it! » (preuve).

### La confiance

- **Une phrase d'explication avec tes chiffres**, pour chaque séance et chaque plan : « Squat −7,5 kg aujourd'hui : forme basse 3 jours de suite. » Le code refuse une explication sans chiffre. 23,1 % des demandes non satisfaites portent sur « un coach qui se souvient et explique » (preuve).
- **« Ce que le coach sait de toi »** : une liste visible et modifiable (~20 notes courtes : genou fragile, pas de barre le mardi…). Rien de caché.
- **Tout est modifiable.** Ce que tu modifies est verrouillé ; l'IA doit le garder.
- **Un interrupteur** : Réglages → Coach IA coupé → plan modèle, mêmes règles du jour, plus rien ne sort du téléphone.
- **Sécurité** : une blessure exclut les exercices qui chargent la zone ; « douleur » pendant une série → exercice retiré, remplaçant proposé, et si ça revient, « parles-en à un médecin ou un kiné ». Signaux d'alerte à l'inscription (douleur thoracique, malaise, grossesse, opération récente) ou moins de 18 ans → pas de plan IA. « Pas un avis médical » et « Signaler ce plan » visibles.

### Le coût par utilisateur (chiffres de la note 02, tels quels)

Prix par million de tokens (un token ≈ un bout de mot), entrée / sortie : Haiku 5.5 0,10 $ / 0,50 $ ; Sonnet 5.5 2 $ / 10 $ ; Opus 5.5 4 $ / 20 $ ; mode « Batch » (traitement groupé, différé) −50 %.

Hypothèses de la note : 2 plans complets par mois (8 000 tokens en entrée, 8 000 en sortie chacun) + 4 révisions hebdo (6 000 en entrée, 3 000 en sortie). Total : 40 000 en entrée, 28 000 en sortie. Pas de chat, pas de photo.

| Modèle | $/utilisateur/mois |
|---|---|
| Haiku 5.5 | 0,018 |
| Sonnet 5.5 | 0,36 |
| Sonnet 5.5, révisions en Batch | 0,28 |
| Opus 5.5 | 0,72 |
| Mixte : Sonnet pour les plans, Haiku pour les révisions | ≈ 0,20 |
| Gros utilisateur au plafond (10 refontes, Sonnet) | ≈ 1,13 |

Repère : un abonné annuel à 39,94 $ rapporte ≈ 2,83 $/mois après la part d'Apple (note 02). Garde-fous (valeurs de départ) : 3 refontes par jour, 10 par mois, plafond d'environ 1 $ par utilisateur et par mois, plus un plafond sur le compte Anthropic. Toi seul sur TestFlight : quelques centimes par mois. Sans révision IA hebdomadaire (décision 2), le coût réel sera sous ce tableau. Avant de choisir le modèle : un test de 10 profils × 3 modèles, notés par le code et par toi.

### Données et consentement

- **Ce qui part chez Anthropic** : objectif, niveau, jours, durée de séance, matériel, blessures, tranche d'âge, un résumé de tes séances, ta forme des 7 derniers jours (en niveau bas/moyen/haut), tes notes « ce que le coach sait ». **Jamais** : nom, e-mail, date de naissance, scores bruts du matin, photos.
- **La clé de l'IA ne va jamais dans l'app** : elle reste sur le serveur (une « Edge Function » Supabase, un petit programme qui tourne chez Supabase).
- **Un écran de consentement**, séparé des conditions, avant le premier appel (règle Apple 5.1.2 et CNIL) : *« Pour créer ton plan, l'app envoie à Anthropic (fournisseur de l'IA Claude, États-Unis) : ton objectif, ton matériel, tes blessures déclarées, un résumé de tes séances et de ta forme. Pas ton nom ni ton e-mail. Tu peux couper le coach IA à tout moment. »* [Accepter] [Continuer sans IA]
- À faire côté juridique avant la bêta : contrat de traitement des données avec Anthropic (DPA), probablement une étude d'impact (DPIA). Aucun hébergement de l'IA en Europe n'a été vu dans les notes : à confirmer par un pro.

---

## 5. Le jeu

**Le principe** : l'XP ne paie que ce qui s'est passé en vrai. L'XP porte « les premières semaines », ensuite c'est la progression réelle qui compte (preuve) : le jeu est l'emballage, les records sont le contenu.

| Ce qui rapporte de l'XP | Règle |
|---|---|
| Séance faite | Même XP pour la version légère que pour la complète. L'intensité ne multiplie jamais l'XP |
| Vrai record | Montant fixe (40 dans ASCENT). La première saisie d'un exercice est une **référence**, pas un record |
| Quête de récup un jour de repos ou bas | Petit montant |
| Check-in du matin | Minuscule, une fois par jour : on récompense l'habitude, jamais la valeur |
| Semaine tenue | Le bonus principal |

Jamais d'XP pour : ouvrir l'app, y passer du temps, partager, empiler des séries inutiles.

- **Le niveau** : un seul chiffre héros, le **Palier** (décision 5). Il monte lentement, s'annonce **au bilan du dimanche**, jamais en pleine série, et ne revient jamais à zéro.
- **Les 5 stats** (un écran plus loin) : **Force** (muscu, progression), **Moteur** (cardio, temps, distance), **Mobilité**, **Régularité** (semaines tenues, versions légères comprises), **Récup** (check-ins, quêtes de repos). Elles ne baissent jamais.
- **Les semaines tenues** remplacent la série de jours : séances prévues faites, peu importe la version ; le repos en fait partie. Gel gratuit (vacances, maladie, blessure), saisie après coup possible, meilleure série gardée.
- **Les saisons** : **12 semaines** = 3 blocs de 4. 2 ou 3 objectifs mesurables proposés par l'IA à partir de tes références, une semaine de re-test, puis une carte de saison : début contre fin.

**Interdit** : messages culpabilisants, rattrapage payant, perte d'XP ou de stats, pénalité pour séance incomplète, quêtes la nuit ou « urgentes », classements entre inconnus, tirages au hasard, ton enfantin, grilles de badges. Une notification par jour au plus.

**Le ton (exemples de textes)**
1. Jour bas : « Forme basse ce matin. On garde la séance, en version légère — elle compte pareil. »
2. Tu ignores l'ajustement : « Compris, séance complète. Écoute-toi pendant l'échauffement. »
3. Repos : « Jour de repos. Dix minutes de mobilité si l'envie est là, sinon à demain. »
4. Record : « Nouveau record : 82,5 kg × 5. Ton meilleur datait du 3 octobre. »
5. Semaine tenue : « Semaine tenue — la 6ᵉ d'affilée. C'est ça, la vraie progression. »
6. Gel : « Pause blessure activée. Ta série t'attend, soigne-toi d'abord. »
7. Retour : « Content de te revoir. On reprend où tu en étais, en douceur. »
8. Fin de saison : « Saison 1 bouclée. Il y a 12 semaines, tu tirais 100 kg. Aujourd'hui, 117,5. »

*(Les chiffres des lignes 4 et 8 sont des exemples : l'app mettra les tiens.)*

---

## 6. Les écrans de la v1

| # | Écran | Contenu |
|---|---|---|
| 1 | **Bienvenue** | Objectif, jours, durée, matériel, blessures, année de naissance, signaux d'alerte, tes charges actuelles sur 3 à 5 gros exercices (la 1re séance est déjà préremplie) |
| 2 | **Consentement IA** | Le texte de la partie 4 |
| 3 | **Check-in du matin** | 5 ressentis ou pavé 0-100 (l'app retient ton choix), la conséquence, la courbe 7 jours |
| 4 | **Aujourd'hui** (accueil) | Séance du jour ajustée, « Commencer », « Faire la séance prévue », « Demain pas dispo » |
| 5 | **Séance en cours** | Voir partie 3. Écran toujours allumé, gros boutons |
| 6 | **Récap** | XP expliqué, records, cibles de la prochaine fois |
| 7 | **Mon plan** | Le bloc semaine par semaine, le « pourquoi » de chaque séance, tout modifiable, verrouillage, « Refais mon plan », quota restant |
| 8 | **Ma semaine** (dimanche) | Séances tenues, tonnage (séries × répétitions × poids), records, forme vs performance, montée de Palier |
| 9 | **Mon carnet** | Compteur de séances et de séries depuis le début, mur des records datés, courbe par exercice titrée en mots (« Squat : +12,5 kg en 10 semaines », exemple), historique |
| 10 | **Mon parcours** | Palier, 5 stats, semaines tenues, saison et ses objectifs |
| 11 | **Réglages** | Coach IA oui/non, « Ce que le coach sait de toi », heure de notification, gel, masquer le jeu, export, « Signaler ce plan », contact |

---

## 7. La v1 TestFlight

TestFlight = le service d'Apple pour installer une app en test avant l'App Store.

### Les indispensables, classés

| Rang | Quoi | Pourquoi ce rang |
|---|---|---|
| 1 | **Noter une série en un tap**, chiffres préremplis, sans clavier, sans réseau, sauvegarde à chaque tap | Si c'est plus lent que Hevy, rien d'autre ne compte |
| 2 | **Minuteur de repos** avec notification de fin | Va avec la saisie ; demandé partout |
| 3 | **Créer et modifier ses séances**, noms d'exercices en français | 11 % des avis négatifs = on ne peut pas personnaliser (preuve) |
| 4 | **Check-in du matin en 2 taps** | Ta décision du 13 décembre |
| 5 | **L'ajustement du jour** avec sa phrase et le bouton « Faire la séance prévue » | C'est notre seule vraie différence |
| 6 | **Récap + cibles de la prochaine fois** | Besoin cité dans 88 avis (preuve) |
| 7 | **Records et courbe par exercice** (la 1re saisie = référence) | « Je vois ma progression » = 26,7 % des avis 5★ (preuve) |
| 8 | **Le plan IA** : à l'inscription, en fin de bloc et sur demande ; consentement, interrupteur, plan modèle de secours, « ce que le coach sait » | Ta décision du 13 décembre ; l'IA n'est appréciée que modifiable et qu'on peut la couper |
| 9 | **Le jeu léger** : XP, Palier, semaines tenues, gel gratuit, réglage « masquer le jeu » | Notre différence possible, mais la moins prouvée |
| 10 | **Ma semaine** (bilan du dimanche) | Ferme la boucle hebdo et porte la montée de Palier |
| 11 | **Export de tes données**, puis sauvegarde avant la bêta externe | Perdre ses séances = avis à 1★ (preuve) |
| — | Socle technique : Sentry (outil qui signale les plantages), au moins 99,9 % de sessions sans plantage, liste qualité du rapport TestFlight | Non négociable |

### Pas en v1

| Quoi | Pourquoi |
|---|---|
| Coach IA en chat | Le poste de coût n° 1, et « Whoop AI is legit slop » (preuve) |
| L'IA qui décide la séance du jour | Incohérent, a besoin du réseau, coûte chaque jour |
| Connexion WHOOP | Ta décision : plus tard ; règles d'usage strictes, dont l'interdiction de nourrir une IA |
| Apple Health | v1.1 : la vraie solution à la saisie manuelle |
| App Apple Watch | Besoin n° 1 (178 avis), mais code natif : premier candidat de la v2 |
| Quêtes lifestyle (sommeil, pas) | v1.1 ; en v1, seulement la quête de récup |
| Fin de saison (re-test, carte) | Le cadre « Saison 1 · semaine 3/12 » oui ; l'écran de fin se construit pendant les 12 semaines |
| Avatar, badges, classements, fil social | Infantilise ou compare |
| Scan du corps, nutrition, mental | Le scan : 2,1 % des avis 5★ (preuve) ; la nutrition est un autre produit |
| Comptes, abonnement, paywall | Inutiles pour toi seul ; comptes obligatoires avant la bêta externe |
| Effort ressenti obligatoire à chaque série | « 3 actions supplémentaires par série » chez Hevy (preuve) |

---

## 8. Ce qu'on reprend du prototype ASCENT

Le moteur d'ASCENT (`lib/engine`, environ 2 000 lignes de code pur) se copie dans la nouvelle app. Il n'a aucun test automatique : l'agent les écrit en le copiant.

| Fichier | Verdict | Ce qu'on fait |
|---|---|---|
| `xp.ts` (XP et niveaux) | **Garder** | Tel quel ; on cache juste le score /100 |
| `strength.ts`, `exercises.ts` (progression, catalogue) | **Garder** | Ajouter matériel par exercice, carte blessure → muscles, fourchettes de répétitions |
| `records.ts` | **Garder, corriger** | **Bug** : `isImprovement` dit « record » quand il n'existe aucun record précédent → une 1re semaine inondée de faux records. Correction : 1re saisie = référence. Retirer tes objectifs perso |
| `mission-advisor.ts` | **Adapter** | Aujourd'hui : humeur ≤ 2 → séance **remplacée** par du cardio facile ; humeur 5 → « monte d'un risk tier ». Correction : séance **allégée** (partie 4), remplacement en simple option, plus de montée de risque, tendance sur plusieurs jours |
| `scoring.ts` | **Adapter** | Supprimer la pénalité (jusqu'à −45 % d'XP pour une séance incomplète) |
| `program.ts`, `season.ts` | **Adapter** | Contenu venu du plan IA ; saison de 12 semaines par utilisateur, sans date fixe ni phases Hyrox |
| `habits.ts`, `analyst.ts` | **Adapter** | Garder « XP au premier coche du jour » ; retirer ta liste perso et l'épargne ; `analyst` devient le bilan du dimanche |
| `types.ts`, série de jours (`mock.ts`) | **Adapter** | Retirer scan du corps et « bateau » ; ajouter forme, quête, gel, saison ; la série devient la semaine tenue |
| `run-generator.ts` | **Abandonner** | Paliers de risque et tirages rares = casino |
| `coaches.ts`, `comms.ts` | **Abandonner** | Vraies personnes (Goggins, Robbins) : droit à l'image ; ton qui fait honte |
| `lib/ai/session-generator.ts` | **Reprendre la méthode** | Réponse IA au format imposé et vérifié, pas le prompt |
| `validatePlan()` | **À créer** | Vérifie chaque plan IA (matériel, blessures, verrous, durée, volume) avant affichage |

---

## 9. Les paris risqués et comment on les teste

| Pari | Test avec toi (utilisateur zéro) | Test avec 10 testeurs |
|---|---|---|
| **On saisit sa forme chaque matin** | **Dès maintenant, en parallèle du code** : 14 jours dans Notes (score ou ressenti + ce que tu as changé). Plus de 3 oublis sur 14 = principe faux (objectif à nous) | Check-ins faits les jours d'entraînement, J1 à J14 |
| **L'ajustement sert** | Tu notes si tu l'acceptes ou l'ignores | Plus de 70 % ignorés = règles fausses (objectif à nous). « Ça a changé ce que tu as fait ? » |
| **Aussi rapide que Hevy** | Une séance chronométrée dans chaque app | Les utilisateurs de Hevy font pareil |
| **Le plan IA bat un modèle gratuit** | Tu lis les plans du test 10 × 3 | Plus de la moitié des exercices modifiés = l'IA n'apporte rien (objectif à nous) |
| **Le jeu change le comportement** | Tu dis ce qui te manquerait | 5 avec le jeu, 5 sans ; on compare les semaines 2 à 4 |
| **Tu continues à l'utiliser** | **La vraie porte** : 4 semaines d'affilée à tout noter ici, pas dans Hevy. Sinon, on s'arrête et on cherche pourquoi | — |

**Les 3 chiffres à suivre en bêta** (en semaines d'entraînement, pas en ouvertures par jour, pour ne pas punir le repos)

| Chiffre | Définition | Repère trouvé | Notre cible |
|---|---|---|---|
| Activation | Testeurs qui notent une séance complète dans les 24 h | Aucun repère sérieux ; une app concurrente : 24 % (déclaré) | ≥ 60 % (objectif à nous) |
| Rétention semaine 4 | Testeurs qui notent au moins une séance en semaine 4 | Une app concurrente : 25,9 % (déclaré) | ≥ 40 % ; alerte sous 26 % (objectif à nous) |
| Friction | Secondes par série notée ; séances sans clavier ; sessions sans plantage | Sans plantage : ≥ 99,9 % (repère marché) | < 2 s par série, ≥ 80 % sans clavier (objectif à nous), ≥ 99,9 % sans plantage |

Si la rétention manque à 30 jours : on répare l'activation avant toute promo.

---

## 10. Décisions pour Robin

| # | Décision | Options | Ma recommandation, et pourquoi |
|---|---|---|---|
| 1 | **IA en v1 ?** Le rapport du 12 disait « pas de coach IA » ; ta décision du 13 met une IA qui fait les plans | A. Pas d'IA · **B. L'IA écrit les plans, le code ajuste au jour le jour, pas de chat** · C. Coach en chat | **B.** Les quatre notes convergent : l'IA compose le plan, le code reste fiable, gratuit et hors réseau |
| 2 | **Quand l'IA intervient** | Inscription + fin de bloc + sur demande · En plus chaque dimanche | **Sans le dimanche.** Plan stable = « battre la dernière fois » possible, et moins cher |
| 3 | **Où vivent tes données** | A. Seulement sur le téléphone · B. Téléphone + connexion anonyme Supabase (sans nom ni e-mail), juste pour compter les quotas IA · C. Comptes « Se connecter avec Apple » + sauvegarde serveur | **B pour toi seul**, avec export dès le début ; **C avant les 10 testeurs**, avec suppression du compte et politique de confidentialité. Données perdues en bêta = testeur perdu |
| 4 | **Le test Notes de 14 jours** | L'attendre avant de coder · **En parallèle** · Le sauter | **En parallèle.** La saisie rapide se construit de toute façon ; le test règle les seuils avant qu'on code l'ajustement |
| 5 | **Le mot pour le niveau** | Version · Niveau · **Palier** | **Palier.** « Version » rappelle le concurrent Version 2.0 ; « Palier » sonne adulte et va avec les saisons (« Saison 2 · Palier 4 ») |
| 6 | **Durée d'une saison** | **12 semaines** · 90 jours (ASCENT) · Pas de saison en v1 | **12 semaines** = 3 blocs de 4 semaines, tout s'emboîte |
| 7 | **La promesse** | **n°1 « Ta séance s'adapte à ta forme du jour… »** · n°2 « Le carnet qui écoute ta récup… » · n°3 avec « l'IA » | **n°1**, et n°2 en sous-titre |
| 8 | **Le jeu au démarrage** | Visible par défaut, masquable · Masqué par défaut | **Visible, masquable**, et test 5 / 5 en bêta |
| 9 | **Le modèle d'IA** | Sonnet pour tout · **Sonnet pour les plans, Haiku pour le reste** · Opus | Recommandation de la note 02, **à confirmer par le test 10 profils × 3 modèles** |
| 10 | **Plafond de dépense IA** | Un montant mensuel sur le compte Anthropic | **À toi de fixer** : c'est de l'argent, je ne mets pas de chiffre à ta place |

Restent ouverts ailleurs (déjà dans `docs/decisions.md`) : le design, le prix, le nom de l'app.

---

## 11. Prochaines étapes

| # | Qui | Quoi |
|---|---|---|
| 1 | Robin | Lire, trancher la partie 10. L'agent note chaque choix, daté, dans `docs/decisions.md` |
| 2 | Robin | **Dès demain** : le test Notes de 14 jours, en parallèle de tout le reste |
| 3 | Robin | App Store Connect (contrat, statut pro, classement par âge), compte Expo avec son jeton rangé dans les secrets de l'agent (jamais dans le chat), nom provisoire |
| 4 | Agent | Créer le projet, copier le moteur, écrire ses tests, corriger `records.ts` et `mission-advisor.ts`, retirer l'abandonné |
| 5 | Agent → Robin | Rangs 1 à 3 → premier build TestFlight interne. Robin l'installe et chronomètre contre Hevy |
| 6 | Agent | Rangs 4 à 7, ajustement réglé avec le test Notes |
| 7 | Agent + Robin | Plan IA (serveur, consentement, vérification, test 10 × 3). Robin lit les plans et fixe le plafond |
| 8 | Agent | Rangs 9 à 11 |
| 9 | Robin | La porte des 4 semaines ; en parallèle, 10 conversations avec des sportifs équipés |
| 10 | Agent + pro | Avant la bêta externe : comptes Apple, sauvegarde, suppression du compte, confidentialité, mesure d'usage en Europe, DPA, règle d'arrêt à 30 / 60 / 90 jours |
| 11 | Robin | Recruter 10 testeurs, **avec ton OK pour chaque publication**, et écrire à chacun |

---

## Sources

- `research_notes/Conception app/01_boucle_quotidienne_retention.md` — journée type, rétention, 3 chiffres de bêta, sauvegarde avant la bêta.
- `research_notes/Conception app/02_ia_plans.md` — rôle de l'IA, règles de forme, confiance, architecture, coûts, consentement.
- `research_notes/Conception app/03_couche_jeu.md` — inventaire du moteur, XP, stats, semaines tenues, saisons, ton.
- `research_notes/Conception app/04_avocat_utilisateur.md` — personas, test de bascule, promesse, indispensables, paris risqués.
- `docs/decisions.md` — décisions du 12 et du 13 décembre 2026.
- `reports/Process app iOS WHOOP et distribution.md` — partie 6 (tableau v1), liste qualité, étapes et mesures de la bêta.
