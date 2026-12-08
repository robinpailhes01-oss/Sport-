# Lance une app sport calme, française et honnête

*Rapport rédigé le 8 décembre 2026 pour Robin. C'est de l'information générale, pas un conseil juridique ni fiscal : les points marqués « à confirmer » sont à valider avec ton expert-comptable ou un avocat. Tous les chiffres viennent des notes de recherche, avec leur lien. Les estimations de revenus viennent de sites tiers et les chiffres « déclarés » viennent des fondateurs eux-mêmes : personne ne les a vérifiés.*

**En bref.** Robin, la niche « sport + IA » existe et elle paie, mais l'app qui t'a donné l'idée n'en est pas la preuve : Version 2.0 a trois semaines, 6 notes sur l'App Store français, aucun classement, et ses « +100 € par jour » sont des déclarations de son fondateur, qui vend par ailleurs la méthode qu'il met en scène ([App Store](https://apps.apple.com/fr/app/id6807027760), [X](https://x.com/amine_prcs/status/2129906569764896886), [useprocess.xyz](https://useprocess.xyz/)). Les vrais gagnants sont Liftoff (estimé autour de 0,5 M$ par mois), Symmetry (lancée d'abord en espagnol, 137 000 à 240 000 $ par mois déclarés), Bevel, Hevy et Fitbod. Côté clients, le message est net : dans 11 365 avis App Store, 42 % des avis négatifs parlent d'argent et de confiance (paywall surprise, essai qui se transforme en prélèvement annuel), alors que les 5 étoiles récompensent « l'app me dit quoi faire aujourd'hui » et « je vois ma progression », presque jamais le scan du corps (2,1 %). Le créneau le plus libre est une app de progression façon jeu, entièrement en français, pour les débutants et ceux qui reprennent le sport (femmes et plus de 30 ans compris), avec un look calme : les apps « rang de muscu » visent des hommes de 18-24 ans en anglais, et cinq clones français sombres et fluo se battent déjà sur ce terrain. Ma recommandation : corps d'abord (le « mental » comme une simple stat nourrie par ton comportement réel), une nouvelle app iPhone construite avec Expo en réutilisant le moteur de jeu d'ASCENT, un prix de 39,99 € par an et 9,99 € par mois sans formule hebdomadaire, une vraie partie gratuite, et un lancement en vidéos courtes où l'on voit une personne et un résultat. Le budget de départ est petit (environ 159 $ pour trois mois, hors IA et juridique). L'attente réaliste l'est aussi : l'app médiane gagne environ 72 $ par mois un an après sa sortie, et 17,3 % des nouvelles apps atteignent 1 000 $ par mois en deux ans ([RevenueCat 2026](https://www.revenuecat.com/state-of-subscription-apps/)). Trois choix te reviennent et je te les présente comme des décisions, pas comme des faits acquis : la cible, le design (quitter ou non Volt Protocol) et la place d'ASCENT.

**La direction que je te recommande, en un tableau** (chaque ligne est détaillée plus bas ; les lignes marquées D sont des décisions à toi)

| Sujet | Ma recommandation | Statut |
|---|---|---|
| Pour qui | Francophones qui débutent ou reprennent le sport, à la maison ou en salle, hommes et femmes, 25-45 ans | D |
| Promesse | « L'app te dit quoi faire aujourd'hui, et tu te vois monter de niveau, à ton rythme » | D |
| Corps ou corps + mental | Corps d'abord ; le mental = une stat « régularité » calculée sur tes séances, pas un coach mental IA | D |
| Produit v1 | Séance du jour prête, saisie rapide, niveau + 5 stats + avatar, carte à partager, coach IA qui explique ses choix et qu'on peut couper | Recommandé |
| À ne pas faire en v1 | Scan du corps, note du physique, calories par photo, Apple Watch, classement entre inconnus | Recommandé |
| Prix | 39,99 €/an et 9,99 €/mois, pas de formule à la semaine, partie gratuite utile, paywall fermable | D |
| Design | Nouvelle identité claire et chaude (« Sable & Sauge ») avec variante sombre douce ; ASCENT garde Volt Protocol | D |
| Fabrication | Expo (React Native) + un agent de code IA, en réutilisant `lib/engine` et Supabase d'ASCENT | D |
| Acquisition | 1 à 2 comptes TikTok/Instagram tenus à la main, vidéos de 7 à 25 s avec une personne et un résultat, au moins 60 posts avant de juger | Recommandé |
| Attente | Quelques dizaines à quelques centaines d'euros par mois la première année ; 1 000 €/mois est possible mais c'est un résultat du meilleur quart | Constat |

---

## 1. Le marché fin 2026 : le haut est pris, le bas se clone, le milieu français est ouvert

### Version 2.0 : trois semaines d'existence et des revenus que personne ne peut vérifier

Voici ce qu'on sait vraiment de l'app que tu as vue sur X.

| Point | Ce que disent les sources |
|---|---|
| Âge | Sortie le 15 novembre 2026, puis deux mises à jour en 17 jours (scan 360° et avatar 3D le 21 novembre ; programme sur mesure et « Coach 2.0 » le 2 décembre). Une ancienne fiche la présentait comme une app de « Récup., Strain & Coach IA » : la promesse a changé en route ([App Store](https://apps.apple.com/fr/app/id6807027760), [ancienne fiche](https://apps.apple.com/fr/app/version-2-0/id6807027760)) |
| Traction | 6 notes en France (cinq 5 étoiles, une 1 étoile), 1 note aux États-Unis, 4 avis écrits d'une phrase. Absente du top 100 Forme et santé en France et aux US ([App Store](https://apps.apple.com/fr/app/id6807027760), [classement Apple France](https://itunes.apple.com/fr/rss/topfreeapplications/limit=200/genre=6013/json)) |
| Fonctions annoncées | Programme sur mesure, scan 360° avec avatar 3D, niveau par muscle, récupération musculaire en direct, scores récup/effort/sommeil via Apple Watch, coach IA, « version » qui monte de 1.0 à 2.0, carte à partager avec QR code et classement. Tout l'essentiel est payant : « Le programme sur mesure, le coach, le scan 3D et l'historique complet sont inclus dans V2 Pro » ([App Store](https://apps.apple.com/fr/app/id6807027760)) |
| Prix France | 6,99 € la semaine, 9,99 € le mois, 29,99 € ou 34,99 € l'année, et une « offre » annuelle à 22,99 € ([App Store](https://apps.apple.com/fr/app/id6807027760)) |
| Qui est derrière | Compte développeur « Process », vendeur « Ennasri ». Le même compte publie « Process - Scale ton app », un outil vendu 29 € par mois ou 99 € par an qui fournit des designs d'app et des formats de vidéos TikTok publiés automatiquement ([fiche développeur](https://itunes.apple.com/lookup?id=1801212409&entity=software&country=fr), [useprocess.xyz](https://useprocess.xyz/)) |
| Téléchargements, revenus estimés | Non trouvés : l'app est trop récente pour les outils de mesure |
| Durée de l'essai gratuit, type de paywall | Non trouvés (non testé dans l'app) |

Le fondateur poste sous le compte X @amine_prcs. Voici ses chiffres, tous déclarés par lui, sur une semaine, sans que l'app soit nommée dans le texte et avec des captures d'écran que la recherche n'a pas pu lire.

| Date | Ce qu'il écrit | À savoir |
|---|---|---|
| 2 déc. 2026 | « MON APP QUE J'AI PRIS 2 MOIS À METTRE SUR LE STORE EST ENFIN DISPO !! Allez mettre 5 étoiles on s'entraide l'équipe » (82 likes, 34 504 vues) | Il demande des 5 étoiles à sa communauté de créateurs d'apps ([X](https://x.com/amine_prcs/status/2128242391316668567)) |
| 3 déc. | « Jour 1 : 100€ day […] et pourtant ya que 1 compte slideshow de branché » | Un lecteur lit sa capture comme « 98€ et 220€ de MRR » (revenu mensuel récurrent) et s'étonne ([X](https://x.com/amine_prcs/status/2128514936695291904), [réponse](https://x.com/i/web/status/2128535682050392412)) |
| 7 déc. | « Premier cancel […] ça fais +100€ /day a chaque fois » | Une semaine de données, aucune information sur la fidélité des abonnés ([X](https://x.com/amine_prcs/status/2129906569764896886)) |
| Août 2026, son app précédente | « 173 TikTok de posté - 1.1 M vues - 736$ de revenue - 214$ de MRR […] Passer de 180$ /day à 0 je comprend pas » | Il a revendu cette app à environ 250 $ de MRR ([X](https://x.com/amine_prcs/status/2091133078127177923), [X](https://x.com/amine_prcs/status/2106444015465885792)) |

Trois choses à retenir. D'abord, les réactions viennent presque toutes d'autres créateurs d'apps, pas de sportifs : ils adorent le design et le parcours d'accueil, mais signalent un téléphone qui surchauffe et un paywall jugé agressif (« j'ai vite désinstallé c'est beaucoup trop agressif les demandes de souscriptions ») ([X](https://x.com/i/web/status/2128256376699080979), [X](https://x.com/i/web/status/2128620678001631587)). Ensuite, ses comptes sociaux ne décollent pas : 4 diaporamas par jour à heure fixe sur TikTok, environ 1 000 vues de médiane, 4 262 au mieux ; même rythme sur Instagram, 2 628 vues au mieux ([TikTok](https://www.tiktok.com/@version2.0app), [Instagram](https://www.instagram.com/version2.0app/)). Enfin, il a un intérêt commercial à montrer que sa méthode marche, puisqu'il la vend. Version 2.0 te montre que la niche bouge, pas qu'elle est gagnée : c'est un signal, pas un modèle.

### Les concurrents qui comptent, leurs prix et ce qu'ils gagneraient

Lis la dernière colonne avec prudence : ce sont des estimations de sites tiers qui se contredisent parfois du simple au double, sauf quand il est écrit « déclaré ».

| App | Ce qu'elle vend | Note France (nombre de notes) | Prix en France | Revenu par mois |
|---|---|---|---|---|
| [Liftoff](https://apps.apple.com/fr/app/id6448081563) | Un rang par exercice, la muscu « classée » comme un jeu ; app en anglais seulement | 4,79 (8 554) | Pro de 3,99 € à 89,99 € | Estimé 545 000 $ ([Vibecode](https://www.vibecodeapp.com/discover/app-store-charts/top-grossing/health-and-fitness)), 611 000 $ ([Airbridge](https://www.airbridge.io/en/app-revenue/liftoff)), 200 000 à 500 000 $ rien qu'aux US ([Noctral](https://noctralspy.com/en/apps/liftoff)) |
| [Symmetry](https://apps.apple.com/fr/app/id6474446718) | Photo du corps → muscles forts et faibles → programme + rangs | 4,76 (172) | 17,99 €/mois, 29,99 à 59,99 €/an | Déclaré par les fondateurs : 137 320 $ en mai 2026, environ 240 000 $ en septembre 2026 ([Starter Story](https://www.starterstory.com/businesses/symmetry/revenue), [Onbo-hub](https://onbo-hub.com/newsletter/how-a-22-year-old-college-dropout-grew-a-spanish-first-gym-app-to-240k-a-month-in-one-year)) |
| [Arise](https://apps.apple.com/fr/app/id6743036247) | Jeu de rôle façon manga, abonnement obligatoire | 4,66 (636) | 5,99 € à 69,99 € | Estimé 50 000 $ ([Adapty](https://adapty.io/paywall-library/arise)) ou 90 000 $ ([Airbridge](https://www.airbridge.io/en/app-revenue/arise)) |
| [LEVELING](https://apps.apple.com/fr/app/id6624294081) (français) | Quêtes quotidiennes sans matériel, style manga | 4,65 (3 952) | 4,99 à 5,99 €/mois, 44,99 €/an | Non trouvé |
| [IRONIQ](https://apps.apple.com/fr/app/id6770323344) (français, juin 2026) | Questionnaire → programme, coach IA, note du physique sur photo | 4,66 (467), n° 26 des gratuites | 9,99 €/mois, 39,99 €/an | Non trouvé |
| [Fibi](https://apps.apple.com/fr/app/id6809485696) (français, sept. 2026) | Coach muscu IA, rang par muscle de Bronze à Diamant | 4,6 (403), n° 32 des gratuites, n° 62 en revenus | 9,99 €/mois, 39,99 €/an | Estimé 25 000 à 50 000 $ ([AppHitlist](https://apphitlist.com/new-winning-apps/health-fitness)) |
| [Gymtone](https://apps.apple.com/fr/app/id6772944583) | Programme IA, scan du corps vendu à part 19,99 € | 4,55 (266), n° 54 en revenus | 7,99 à 14,99 €/mois, 19,99 à 39,99 €/an | Estimé 100 000 à 250 000 $ ([AppHitlist](https://apphitlist.com/new-winning-apps/health-fitness)) |
| [Hevy](https://apps.apple.com/fr/app/id1458862350) | Carnet de muscu simple, vraie version gratuite | 4,9 (12 696), n° 22 en revenus | 3,49 à 4,49 €/mois, 26,49 €/an, 89,99 € à vie | Estimé environ 1 M$ ([Airbridge](https://www.airbridge.io/en/app-revenue/hevy)) |
| [Fitbod](https://apps.apple.com/fr/app/id1041517543) | Séances générées, carte des muscles récupérés | 4,71 (999) | 13,49 à 17,99 €/mois, 81,99 à 99,99 €/an | Estimé environ 1 M$ ([Airbridge](https://www.airbridge.io/en/app-revenue/fitbod)) |
| [Bevel](https://apps.apple.com/fr/app/id6456176249) | Scores récup, effort, sommeil depuis l'Apple Watch + coach IA | 4,81 (4 361), n° 38 en revenus | 17,99 €/mois, 99,99 €/an | Estimé 666 500 $ ([Vibecode](https://www.vibecodeapp.com/discover/apps/app-bevel-all-in-one-health-app-id6456176249)) à 1 M$ ([Airbridge](https://www.airbridge.io/en/app-revenue/bevel)) |
| [Ladder](https://apps.apple.com/fr/app/id1502936453) | Programmes avec de vrais coachs, n° 1 des revenus aux US | 4,94 (359) | 15,99 €/mois, 94,99 €/an | Estimé 7,2 M$ ([Vibecode](https://www.vibecodeapp.com/discover/app-store-charts/top-grossing/health-and-fitness)) |
| [Cal AI](https://apps.apple.com/fr/app/id6480417616) | Calories par photo ; a fixé la recette marketing de toute la niche | 4,71 (12 154) | 2,99 € à 44,99 € | Estimé environ 2 M$ ([Airbridge](https://www.airbridge.io/en/app-revenue/cal-ai)) ; plus de 30 M$ par an et rachat par MyFitnessPal ([TechCrunch](https://techcrunch.com/2026/09/24/techcrunch-disrupt-2026-cal-ais-zach-yadegari-on-how-to-create-viral-growth-and-capitalize-on-it)) |

Ce tableau dit trois choses. L'échelle des revenus est raide : les coachs humains et les marques (Ladder) gagnent bien plus que les programmes IA (Fitbod, Hevy), qui gagnent plus que le jeu seul (Arise). Le jeu ne suffit donc pas : il faut d'abord un programme qui marche. Ensuite, les nouvelles apps françaises (IRONIQ, Fibi, Bulkletic, Version 2.0) vendent toutes le même paquet au même prix, 9,99 € par mois et environ 39,99 € par an. Enfin, l'argent du fitness en France va surtout à des programmes portés par des créateurs connus, TSE (n° 10 des revenus) et Grity (n° 12), pas à des apps « IA » ([classement Apple France](https://itunes.apple.com/fr/rss/topgrossingapplications/limit=200/genre=6013/json)).

### Quatre trous encore ouverts

| Trou | La preuve | La limite |
|---|---|---|
| Le français | Liftoff a 8 554 notes en France alors que l'app n'est pas traduite. Symmetry a prouvé qu'on peut gagner ce type d'app dans une seule langue non anglaise d'abord, à trois, sans publicité payante. Personne ne l'a fait en français à cette taille ([Liftoff](https://apps.apple.com/fr/app/id6448081563), [Symmetry](https://symmetry.club/en/press)) | Au moins cinq apps françaises tentent le coup en même temps |
| Les débutants, les femmes, les plus de 35 ans | Le public des apps « rang de muscu » est estimé à 91,4 % d'hommes, dont la moitié a 18-24 ans. À côté, LazyFit (99,9 % de femmes, surtout 35-54 ans) est estimée à 804 000 $ par mois et ChillFit à 467 000 $, sans aucune couche de progression façon jeu. En France, Fitness Camp (« Pour toutes les femmes ! ») est n° 34 des revenus ([Airbridge Liftoff](https://www.airbridge.io/en/app-revenue/liftoff), [Airbridge LazyFit](https://www.airbridge.io/en/app-revenue/lazyfit), [Airbridge ChillFit](https://www.airbridge.io/en/app-revenue/chillfit), [Fitness Camp](https://apps.apple.com/fr/app/id6737475990)) | Personne n'a prouvé que ce public veut des niveaux et des stats : c'est un pari, pas une donnée |
| La confiance | Dans le groupe scan/rang, les avis « les plus utiles » tournent entre 1,6 et 3 étoiles alors que la note globale affiche 4,5 à 4,8 : les gens payent avant de voir quoi que ce soit ([Vscale](https://apps.apple.com/us/app/id6624315411), [GymLevels](https://apps.apple.com/us/app/id6755731464)) | Montrer avant de faire payer rapporte moins le premier jour |
| Récupération + progression dans la même app | Bevel et Athlytic vendent la récupération sans rangs ; Liftoff et Symmetry vendent des rangs sans récupération. Version 2.0 est la seule fiche qui annonce les deux ([Bevel](https://apps.apple.com/us/app/id6456176249), [Liftoff](https://apps.apple.com/us/app/id6448081563)) | Il faut l'Apple Watch, donc du code plus difficile pour un débutant ; Bevel a levé 10 M$ ([TechCrunch](https://techcrunch.com/2025/10/30/bevel-raises-10m-series-a-from-general-catalyst-for-its-ai-health-companion)) |

Sur la recherche dans l'App Store français, les grands mots (« musculation », « programme musculation », « coach ia ») sont tenus par des apps à plusieurs milliers de notes. Les expressions plus précises sont presque vides : sur « musculation débutant », le premier résultat a 3 notes ; sur « classement musculation », le maximum est 126 ; IRONIQ est premier sur « programme musculation ia » avec 467 notes ([UGain](https://apps.apple.com/fr/app/id6770575002), [IRONIQ](https://apps.apple.com/fr/app/id6770323344)). Attention : la recherche a mesuré la concurrence, pas le nombre de gens qui tapent ces mots. Et l'expression « upgrade ton corps » est désormais occupée par Version 2.0 : évite-la.

---

## 2. Ce que disent les vrais clients : ils acceptent de payer, pas d'être surpris

### App Store : 42 % des avis négatifs parlent d'argent, pas du produit

La recherche a lu 11 365 avis écrits sur 23 apps, dont 8 828 datés de 2025-2026. Garde une chose en tête : ceux qui écrivent sont bien plus en colère que ceux qui tapent juste des étoiles (pour Cal AI, 51 % des avis écrits récents sont à 1-2 étoiles, contre 2,1 % de l'ensemble des notes). Ces chiffres montrent donc ce qui casse quand ça casse ([avis Cal AI](https://apps.apple.com/us/app/id6480417616?see-all=reviews)).

| Ce qui fâche (2 674 avis à 1-3 étoiles) | Part | Ce qui enchante (4 801 avis à 5 étoiles) | Part |
|---|---|---|---|
| Argent et confiance : paywall (écran qui demande de payer) surprise, prix, prélèvement inattendu, remboursement, résiliation, « arnaque » | 42 % | Un programme fait pour moi, qui me dit quoi faire | 34,9 % |
| Fiabilité : bugs, connexion, synchronisation, données perdues | 40 % | Je vois ma progression (dernières charges, records, courbes) | 26,7 % |
| Le produit lui-même : IA générique, impossible de modifier le programme, trop de questions | 29 % | Simple, propre, agréable | 21,0 % |
| dont « paywall avant d'avoir vu quoi que ce soit » | 12,2 % | Jeu et social (rangs, niveaux, séries, amis) | 19,1 % |
| dont « IA générique, répétitive ou bête » | 9,5 % | Gratuit ou bon rapport qualité-prix | 12,1 % |
| | | Scan du corps, 3D, photo | 2,1 % |

Sources : comptages sur les avis, par exemple ([avis Liftoff](https://apps.apple.com/us/app/id6448081563?see-all=reviews), [avis Hevy](https://apps.apple.com/us/app/id1458862350?see-all=reviews)).

Le scénario qui produit le plus d'avis à 1 étoile est toujours le même : un long questionnaire, puis un paywall qu'on ne peut pas fermer, puis un essai gratuit qui devient un prélèvement annuel. Chez Liftoff, pourtant notée 4,8, le montant « $80 » revient 19 fois dans les avis négatifs. En français, ça donne : « L'application vous oblige de mettre toutes vos informations pendant les 20 premières minutes […] et a la fin vous oblige de payer » ([avis Cal AI France](https://apps.apple.com/fr/app/id6480417616?see-all=reviews)). À l'inverse, les deux apps qui ont le moins de mauvaises notes (0,4 % de 1-2 étoiles) sont à des prix opposés : Hevy, environ 24 $ par an avec une vraie version gratuite, et Ladder, 180 $ par an avec un essai sans carte bancaire. Ce n'est pas le niveau du prix qui fâche, c'est la surprise ([Hevy](https://apps.apple.com/us/app/id1458862350), [Ladder](https://apps.apple.com/us/app/id1502936453)).

La confiance sépare les apps plus que la qualité : la part d'avis très négatifs contenant un signal de méfiance (« arnaque », « soi-disant gratuit », prélevé après résiliation) est de 0 % chez Hevy et 4 % chez LEVELING, contre 37 % chez Liftoff, 45 % chez FitnessAI et 57 % chez Recomp AI ([avis Hevy](https://apps.apple.com/us/app/id1458862350?see-all=reviews), [avis FitnessAI](https://apps.apple.com/us/app/id1446224156?see-all=reviews)).

Les Français ont trois particularités. Ils réclament le français (11,1 % des avis négatifs sur la boutique française, contre 0,6 % aux US), ils se plaignent davantage du paywall (18,0 % contre 12,1 %), et ils sortent vite le vocabulaire juridique : « tacite reconduction », « pub mensongère », « vente forcée ». Hevy est félicitée justement parce qu'elle est « entièrement en français » ([avis Athlytic France](https://apps.apple.com/fr/app/id1543571755?see-all=reviews), [avis Hevy France](https://apps.apple.com/fr/app/id1458862350?see-all=reviews)).

Ce que les utilisateurs demandent et n'obtiennent pas : un coach IA qui se souvient et explique ses choix (23,1 % des demandes), la nutrition dans la même app (15,3 %), une vraie possibilité d'essayer avant de payer (8,7 %), pouvoir modifier le programme (7,7 %), l'adaptation aux blessures, à la grossesse ou à l'âge (5,0 %). Personne ne demande un scan du corps ni un avatar 3D ([avis Bevel](https://apps.apple.com/us/app/id6456176249?see-all=reviews)).

### Reddit : un carnet simple bat l'IA, et « encore une app de muscu » agace

| Ce qui ressort | Citation | Source |
|---|---|---|
| Les pratiquants expérimentés ne veulent pas d'un programme IA | « You just need to pick something simple and be consistent about it. And you're right to avoid AI generated slop. » ; en France : « Tout ce qui est proposé par ChatGPT => poubelle. » | [r/beginnerfitness](https://www.reddit.com/r/beginnerfitness/comments/1t11fxw/just_started_going_to_the_gym_no_coach_dont_fully/), [r/FitnessFrance](https://www.reddit.com/r/FitnessFrance/comments/1vgg6ql/) |
| Ceux qui acceptent l'IA : les débutants qui ne veulent rien planifier | « as someone who was not a regular gym goer, had no desire to hand plan my own workouts, it's nice to have an affordable option to hiring a personal trainer » | [r/fitbod](https://www.reddit.com/r/fitbod/comments/1qmodzk/after_seeing_all_the_criticism_i_gotta_tell_you/) |
| Les petites récompenses de jeu touchent vraiment | « I use Hevy. I absolutely love it along with the stupid gold medals it gives me for PRs. » ; sur Liftoff : « I get a dopamine hit every time the bar goes up. » | [r/naturalbodybuilding](https://www.reddit.com/r/naturalbodybuilding/comments/1ydwwr1/do_you_log_your_workouts_what_app_do_you_use/), [r/workout](https://www.reddit.com/r/workout/comments/1q6zm95/would_you_recommend_the_lift_off_app/) |
| Mais le jeu seul ne retient pas | « XP and streaks get people through the first few weeks. After that, something else has to take over or they quit. » Un créateur de RPG fitness déclare 5 000 utilisateurs dont environ 24 % font une première vraie séance | [r/gamification](https://www.reddit.com/r/gamification/comments/1xvex5o/does_gamifying_workouts_actually_work_longterm_or/), [r/gamification](https://www.reddit.com/r/gamification/comments/1v2xfkm/i_built_a_solo_levelinginspired_fitness_rpg_5000/) |
| Les coachs IA ajoutés aux apps connues sont traités de « slop » | « It's chatGPT being fed whoop data. » ; « I just wanna an option to turn it off » | [r/whoop](https://www.reddit.com/r/whoop/comments/1tf6oln/whoop_ai_is_legit_slop/), [r/whoop](https://www.reddit.com/r/whoop/comments/1y0p9ha/whoops_ai_feature_is_terrible_we_need_human/) |
| La note du physique inquiète | « This just sounds like a great way to cause more body dysmorphia. » | [r/hypertrophy](https://www.reddit.com/r/hypertrophy/comments/1vu3oat/would_this_community_use_an_app_that_scans_and/) |
| Le ras-le-bol des apps fabriquées à l'IA | « To all vibe coders, for God's sake, leave the gym app idea alone » (576 points) ; « Anybody can make an app now, but nobody knows how to distribute. » | [r/SideProject](https://www.reddit.com/r/SideProject/comments/1rhub42/), [r/appledevelopers](https://www.reddit.com/r/appledevelopers/comments/1xipnw3/) |

Une limite honnête : Reddit, ce sont surtout des pratiquants expérimentés et critiques. Les ados de TikTok, qui sont le vrai public des apps « rang », n'y sont pas. Et sur X, on trouve surtout des créateurs d'apps, très peu de vrais utilisateurs.

### X : beaucoup de chiffres de revenus, presque tous invérifiables

Sur X, les gagnants qui s'affichent attribuent presque tous leur croissance à TikTok, et beaucoup vendent en même temps leur méthode. Les comptes qui ne vendent rien racontent autre chose.

| Qui | Ce qu'il déclare | Source |
|---|---|---|
| Un créateur fitness avec 250 000 abonnés YouTube | « Six months work for 21 paying sign-ups ($77 MRR) […] this is how it actually looks for 99% of us. » | [X](https://x.com/StefMichalak/status/2128087053304742104) |
| GainFrame, app de photos de progression | 2 384 $ de MRR pour 9 365 $ dépensés ; pubs Apple « Worked, lost money », pubs Meta « Downloads yes, payers no », 1,13 M de vues achetées sur TikTok, « downloads flat » | [r/AppBusiness](https://www.reddit.com/r/AppBusiness/comments/1xtjtc0/) |
| Le cofondateur de Quittr (2 M de téléchargements, fermée) | « downloads are vanity. retention is the real business. 92% of our users were gone within 30 days. » | [X](https://x.com/connormclarenn/status/2123905160938496249) |
| Un fondateur après 30 M de vues en 2 mois | « Posting on social media will NOT make you rich […] I still failed » | [X](https://x.com/carlmonkft/status/2103429573098492004) |

### Corps + mental : les fabricants en rêvent, les utilisateurs ne le demandent pas

La recherche n'a trouvé aucune demande spontanée d'utilisateurs pour une app qui fusionne sport et mental. Les annonces « coach de vie IA + avatar + niveaux » viennent de créateurs et reçoivent des réponses sceptiques (« how can AI "Coach" know what schould I focus on? Thats sounds nonsense ») ([r/getdisciplined](https://www.reddit.com/r/getdisciplined/comments/1smu7ag/)). Les apps qui réussissent le mélange partent d'une seule boucle mesurée (sommeil → récupération → effort) et ajoutent le mental par-dessus les mêmes données : Oura, WHOOP, Bevel. Un utilisateur français de Bevel le dit ainsi : « Enfin une application qui donne du sens à mes données de santé » ([avis Bevel France](https://apps.apple.com/fr/app/id6456176249?see-all=reviews)). Quand le mental est un second produit collé dessus, ça tourne mal : « Constant popups from a worthless AI Coach » chez WHOOP ([avis WHOOP](https://apps.apple.com/us/app/id933944389?see-all=reviews)). Et les apps « change toute ta vie » (Lock In, Liven) concentrent les pires avis, surtout à cause de leurs méthodes de facturation ([avis Liven France](https://apps.apple.com/fr/app/id6450840109?see-all=reviews)).

Il y a pourtant un signal de demande en France sur le thème « discipline, ta vie comme un jeu » : l'app américaine Lock In a 27 826 notes aux US et 46 en France, pendant que deux apps françaises de quelques mois ont déjà 1 148 notes (Pixelio) et 380 notes (Winterarc) ([Lock In](https://apps.apple.com/us/app/id6746586837), [Pixelio](https://apps.apple.com/fr/app/id6761470365), [Winterarc](https://apps.apple.com/fr/app/id6808932056)). Les gens téléchargent ; la qualité et la confiance sont faibles.

**Décision à toi : corps seul, ou corps + mental ?**

| Option | Pour | Contre |
|---|---|---|
| A. Corps seul, avec une stat « mental » calculée (régularité, séances tenues, plus tard sommeil) | Colle à ce que les clients notent 5 étoiles ; plus simple à construire ; moins de données sensibles | Promesse moins large que « upgrade ton corps et ton esprit » |
| B. Corps + mental à parts égales (journal, focus, coach mental IA) | Surfe sur le thème « discipline » qui télécharge en France | Aucune demande spontanée ; pires avis de l'étude ; un coach mental IA demande un parcours de crise et manipule des données plus sensibles |
| C. Mental d'abord | Créneau « coach IA en français » ouvert en qualité | Tu repars de zéro, loin d'ASCENT ; niche décrite comme difficile par ceux qui ont échoué |

Ma recommandation : l'option A. Tu gardes l'idée « corps et esprit » dans le récit (une de tes 5 stats raconte ta discipline), sans construire un deuxième produit. Tu pourras rouvrir la question quand tu auras des abonnés qui restent.

---

## 3. TikTok et Instagram : une personne, un résultat, moins de 30 secondes

### Ce qui fait réellement des vues

Les vidéos qui atteignent six ou sept chiffres dans cette niche se ressemblent : 6 à 30 secondes, une personne à l'écran, et un chiffre qui la juge (un rang, un score, « quelle note tu as eue ? »). Les visites guidées de l'app et les listes de fonctions n'apparaissent pas dans les meilleurs résultats. Sur environ 600 résultats de recherche TikTok relevés, aucun n'était un diaporama de photos (la recherche portait sur des vidéos, donc ce n'est pas une preuve absolue).

| Compte | Format | Rythme | Vues médianes par post | Meilleure vidéo trouvée |
|---|---|---|---|---|
| [@version2.0app](https://www.tiktok.com/@version2.0app) (Version 2.0) | Diaporamas de conseils muscu, sans visage, sans démo de l'app | 28 par semaine | 1 016 | 4 262 |
| [@leo.trss](https://www.tiktok.com/@leo.trss) (compte « personnage » pour Fibi) | Clip en salle, « L'app c'est Fibi sur l'app store » | 2 par semaine | 4 557 | [85 258](https://www.tiktok.com/@leo.trss/video/7686864051099520288) |
| [@gymco_app](https://www.tiktok.com/@gymco_app) (59 abonnés) | Sketch autour d'une phrase entendue en salle | 3 par semaine | 804 | [85 000](https://www.tiktok.com/@gymco_app/video/7713502367680908577) |
| [@muscu.learn](https://www.tiktok.com/@muscu.learn) (IRONIQ) | « J'ai laissé une IA créer mon programme muscu… » | 2,5 par semaine | 687 | [77 308](https://www.tiktok.com/@muscu.learn/video/7704359150779780385) |
| [@volm.app](https://www.tiktok.com/@volm.app) (310 abonnés) | Clip de 10-12 s, même légende chaque jour | 6,1 par semaine | 1 108 | [617 562](https://www.tiktok.com/@volm.app/video/7697964526548946209) |
| [@liftoff_app](https://www.tiktok.com/@liftoff_app) | Mèmes de salle avec le rang affiché | 3,1 par semaine | 3 844 | [2 814 456](https://www.tiktok.com/@liftoff_app/video/7475731186011131141) |
| [@keeryy59](https://www.tiktok.com/@keeryy59) (coach français, 31 000 abonnés) | Corrections de gestes | 3,9 par semaine | 24 800 | [186 400](https://www.tiktok.com/@keeryy59/video/7705352133197024545) |

Quatre leçons sortent de ces relevés.

1. **Le nombre d'abonnés ne garantit rien.** Un compte à 38 700 abonnés fait 669 vues de médiane, un compte à 59 abonnés a sorti une vidéo à 85 000 ([@dgymeappfr](https://www.tiktok.com/@dgymeappfr), [@gymco_app](https://www.tiktok.com/@gymco_app)).
2. **Le carton est rare.** Pour les petits comptes, on voit environ une vidéo qui perce toutes les 20 à 40 publications. Le reste tourne entre 300 et 5 000 vues.
3. **En France, le plafond observé est modeste.** Les meilleures vidéos de comptes d'apps françaises sont entre 60 000 et 85 000 vues, loin des cartons anglophones.
4. **Le contenu débutant marche très fort en français.** « Tu reprends le sport ? Commence par ces 4 mouvements » a fait 4 891 035 vues et 202 023 enregistrements ([@gaston.vlo](https://www.tiktok.com/@gaston.vlo/video/7706959497490681121)). Le mot-clé #musculation cumule 22,1 milliards de vues sur TikTok ([TikTok](https://www.tiktok.com/tag/musculation)). C'est un argument de plus pour la cible « reprise ».

### La méthode « plein de comptes » : réelle, mais racontée par ceux qui la vendent

Symmetry déclare près de 80 000 vidéos publiées par plus de 500 comptes en un an, sans publicité payante ([StackStarts](https://stackstarts.com/symmetry-160k-month-ugc-experiment-playbook)). Une app pour couples déclare 15 à 20 comptes sur 4 ou 5 téléphones, 58 millions de vues et 250 000 téléchargements, soit environ 4 installations pour 1 000 vues ; l'article précise lui-même que ce n'est « not a guaranteed blueprint » ([Stork.ai](https://www.stork.ai/blog/the-20-account-tiktok-growth-machine.md)). Un vendeur d'outils de mesure donne un exemple bien plus bas : 500 000 vues pour 200 installations, soit 0,4 pour 1 000 ([Airbridge](https://airbridge.io/en/blog/influencer-marketing-app-installs-tracking)). Aucune mesure indépendante n'a été trouvée. Le fondateur de Version 2.0 a lui-même écrit que ça marchait mieux avec un seul compte qu'avec sept ([X](https://x.com/amine_prcs/status/2091133078127177923)).

Fourchette de travail (c'est une déduction à partir de ces deux repères fragiles, pas un chiffre de référence) : 1 million de vues donne environ 400 à 4 300 installations, puis 15 à 165 abonnés payants avec un essai gratuit classique. À 1 000-5 000 vues par post et un post par jour, un premier mois sans carton représente 30 000 à 150 000 vues, donc entre une douzaine et 600 installations. Tout le calcul repose sur les quelques vidéos qui percent.

### Ce que coûtent les créateurs, et ce que font les pubs

| Sujet | Repères trouvés | Source |
|---|---|---|
| Post sponsorisé TikTok, créateur de 1 000 à 10 000 abonnés | 25 à 200 € (fourchette indicative) | [Kolsquare](https://www.kolsquare.com/fr/blog/quels-sont-les-tarifs-dinfluenceurs-sur-tiktok) |
| Créateur de 10 000 à 100 000 abonnés | 200 à 1 500 € selon un outil ; médiane de 3 000 € au premier semestre 2026 selon une agence, sur de vrais contrats | [Kolsquare](https://www.kolsquare.com/fr/blog/quels-sont-les-tarifs-dinfluenceurs-sur-tiktok), [Blog du Modérateur](https://www.blogdumoderateur.com/influence-marketing-tarifs-micro-influenceurs-triple-un-an/) |
| Paiement aux vues | Médiane de 1,35 $ pour 1 000 vues sur une place de marché | [Content Rewards](https://contentrewards.com/articles/clipping-cpm-rates-november-2026.md) |
| Vidéo tournée par un créateur débutant, livrée à la marque | 50 à 400 $ | [Insense](https://insense.pro/blog/ugc-creator-rates) |
| Coût d'une installation en pub payante (fitness, iPhone) | 5,78 $ en moyenne | [Airbridge](https://www.airbridge.io/en/blog/what-is-paid-user-acquisition-costs-when-to-start) |

Les deux sources de prix françaises se contredisent d'un facteur 2 à 10 : aucun tarif réel d'un créateur fitness français n'a été recueilli, il faudra demander des devis. La règle de Cal AI est la bonne boussole : ce que tu paies pour 1 000 vues ne doit jamais dépasser ce que 1 000 vues te rapportent, et on choisit un créateur sur ses vues moyennes et ses commentaires, pas sur ses abonnés ([RevenueCat Sub Club](https://www.revenuecat.com/blog/growth/jake-castillo-cal-ai-sub-club-podcast-2026.md)).

Côté publicité payante : une installation à 5,78 $ en moyenne face à 0,81 $ gagné par installation en un an pour une app fitness médiane, ça perd de l'argent tant que ton app n'est pas très au-dessus de la médiane ([Adapty](https://adapty.io/assets/uploads/docs/health-and-fitness-benchmarks-report.pdf)). Tous les témoignages sobres vont dans ce sens. En France, les pubs fitness qui durent le plus longtemps (jusqu'à 301 jours) sont des questionnaires « défi 28 jours » qui renvoient vers un site web, pas des pubs d'apps de coach IA, qui sont rares et récentes ([bibliothèque de pubs Meta](https://www.facebook.com/ads/library/?id=2322185734930944)).

### Les règles à respecter en France

| Règle | Détail | Source |
|---|---|---|
| Toute promotion payée ou offerte doit porter « Publicité » ou « Collaboration commerciale », visible tout du long | Vaut aussi pour les tout petits créateurs et pour un compte « personnage » payé par l'app. Toi et le créateur êtes responsables ensemble | [Bpifrance Création](https://bpifrance-creation.fr/activites-reglementees/influenceur) |
| Contrat écrit obligatoire dès 1 000 € hors taxes par an et par créateur (argent + cadeaux) | En vigueur depuis le 1er janvier 2026 | [Service-public](https://entreprendre.service-public.gouv.fr/actualites/A18674) |
| « Images virtuelles » sur tout visage ou corps créé par IA ; « Images retouchées » sur un corps retouché | Sanction prévue : un an de prison et 4 500 € d'amende | [Bpifrance Création](https://bpifrance-creation.fr/activites-reglementees/influenceur) |
| TikTok : activer l'option « contenu commercial » sur chaque post promotionnel | Sinon la vidéo peut sortir du fil « Pour toi » | [TikTok](https://ads.tiktok.com/help/article/about-the-content-disclosure-setting-for-creators) |
| Pubs TikTok et Meta : pas de honte du corps, pas de « corps idéal », pas de résultat garanti en X semaines ; promesses de perte de poids ou de prise de muscle réservées aux majeurs | Une note du physique « 6,2/10 » est la création la plus risquée ; « ta progression contre toi-même » est plus sûre | [TikTok](https://ads.tiktok.com/help/article/tiktok-ads-policy-weight-management), [Meta](https://transparency.meta.com/policies/ad-standards/restricted-goods-services/health-wellness) |

---

## 4. Design : l'élégance « bien-être » tient en six règles, et elle t'oblige à trancher sur Volt Protocol

### Ce qui fait « premium et calme » en 2026

Les références sont Oura et Bevel pour le calme, WHOOP et Ladder pour la performance, Gentler Streak, Headspace et Finch pour la chaleur d'un personnage.

| Élément | « Bien-être élégant » | « Tactique / gamer » |
|---|---|---|
| Fond | Blanc cassé chaud, ou charbon doux légèrement bleuté ou vert (Oura autour de #19191E-#222326 ; WHOOP en dégradé officiel #283339 → #101518) | Noir pur ou bleu-noir |
| Couleur d'accent | Une seule famille, sur très peu de surface (le vert d'Apple Fitness couvre environ 1 % de ses captures) | Fluo sur beaucoup d'éléments, halos lumineux |
| Texte | Une police à empattements (avec les petites « pattes », comme dans un livre) pour la phrase humaine, une police simple pour les données ; texte gris très foncé plutôt que noir pur | Majuscules serrées et espacées, mini-étiquettes |
| Données | Anneaux fins, courbes douces, un seul grand chiffre, et une phrase en clair à côté de chaque score | Crochets de coin, graduations, chiffres condensés |
| Chaleur | Une photo de nature, ou un personnage | Rendu 3D, tableau de bord |

Sources : [Oura](https://ouraring.com/blog/new-app-design), [guide de marque WHOOP](https://developer.whoop.com/assets/files/WHOOP%20-%20Brand%20&%20Design%20Guidelines-bdea3554e94b4ea09e68695b1e8dc8e7.pdf), [guide de marque Headspace](https://live.standards.site/headspace/color), [Apple Fitness](https://apps.apple.com/us/app/id1208224953). Les couleurs d'Oura et d'Apple Fitness sont approximatives, relevées sur leurs captures d'écran.

Un média tech français résume l'effet Bevel : « L'interface de Bevel est une petite leçon de design », et là où WHOOP te casse le moral avec un score « rouge sang », Bevel est « psychologiquement plus clément » ([Frandroid](https://www.frandroid.com/marques/apple/3143661_six-mois-avec-bevel-comment-jai-enfin-utilise-les-donnees-de-mon-apple-watch-pour-ma-sante)). Apple récompense cette approche : Gentler Streak a reçu un Apple Design Award en 2024 pour une app qui considère « physical fitness and mental well-being equally », avec une mascotte ([Apple](https://developer.apple.com/news?id=3m0ht22s)).

Bonne nouvelle pour ton idée de jeu : on peut garder des niveaux et rester calme. Finch, entièrement construite comme un jeu (un petit animal qui grandit) mais en couleurs pastel, a la meilleure note de toute l'étude : 4,95 sur 783 683 notes aux US ([Finch](https://apps.apple.com/us/app/id1528595748)). Voici les six règles tirées des références (ce sont des déductions de la recherche, pas des règles officielles).

1. Un seul chiffre héros par écran, en grand, avec une phrase en clair.
2. Des mots pour nommer les états (« Solide », « En progrès », « À ménager »), pas seulement des couleurs.
3. La récompense sur un temps long (ton niveau ou ta « version » bouge à la semaine ou au mois) ; le quotidien reste doux.
4. La couleur d'accent uniquement sur une progression gagnée et sur le bouton principal, bien en dessous de 10 % de l'écran.
5. Un anneau fin ou un fond qui s'enrichit quand un palier est passé, à la place des barres d'XP et des grilles de badges.
6. Un mode sombre en charbon doux, jamais du fluo sur noir pur pour les écrans de tous les jours.

Au passage, ta règle actuelle « le volt est une récompense, jamais décoratif » est exactement la règle n° 4. Tu ne pars pas de zéro.

### Trois palettes proposées

Ces palettes sont des **propositions** issues de la recherche, pas les couleurs officielles d'une marque. Les contrastes (lisibilité du texte sur le fond) ont été calculés, pas testés sur un vrai téléphone : à revérifier.

| Proposition | Fond | Texte | Accent principal | Accent « récompense » | Polices suggérées | Proche de |
|---|---|---|---|---|---|---|
| A. « Sable & Sauge » (clair et chaud) | #F7F3EC, cartes #FFFFFF | #2D2C2B | Sauge #4F6F55 (boutons, texte) et #6F8F72 (anneaux) | Ambre doux #E0A95B, en aplat avec du texte foncé dessus | Fraunces (titres) + Figtree (interface) | Tolan, Bevel, Gentler Streak, Petit BamBou |
| B. « Brume & Charbon » (sombre doux) | Dégradé #20262B → #121518 | Blanc chaud #F2F0EB | Bleu-vert brumeux #7FC8B5 | Or pâle #E6C98A | New York (titres) + SF Pro (interface), les polices d'Apple | Oura, WHOOP |
| C. « Craie & Encre + éclat » (clair éditorial, garde une trace de volt) | #F3F2EE | #141313 | Vert profond #1F3D33 | Volt adouci #DDF24A, uniquement posé sur du vert profond ou du sombre | Instrument Serif (titres) + Inter (interface), JetBrains Mono possible pour les chiffres | Stoic, Ladder, Apple Fitness |

Fraunces, Instrument Serif, Inter et Figtree sont des polices libres et gratuites à embarquer dans une app ([Fraunces](https://github.com/undercasetype/Fraunces), [Instrument Serif](https://github.com/Instrument/instrument-serif), [Inter](https://github.com/rsms/inter), [Figtree](https://github.com/erikdkennedy/figtree)). Un point technique utile : ton volt actuel #C8FF00 est très lisible sur du quasi-noir (environ 16:1) mais illisible sur du blanc (environ 1,2:1, alors qu'Apple demande au moins 4,5:1 pour du texte). Sur un thème clair, il ne peut donc servir que d'aplat derrière du texte foncé, jamais de texte ni de trait fin ([règles d'accessibilité d'Apple](https://developer.apple.com/design/human-interface-guidelines/accessibility)).

### Les sept règles d'Apple qui pèsent le plus

| Règle | En clair | Source |
|---|---|---|
| Contraste du texte d'au moins 4,5:1, vérifié en clair et en sombre | Pas de gris clair sur fond clair, pas de fluo sur blanc | [Apple, accessibilité](https://developer.apple.com/design/human-interface-guidelines/accessibility) |
| Jamais la couleur seule pour dire un état | Toujours un mot ou une icône à côté | [Apple, couleur](https://developer.apple.com/design/human-interface-guidelines/color) |
| Le texte doit pouvoir grossir jusqu'à 200 % ; taille minimale 11 points | Les mini-étiquettes en majuscules façon tableau de bord sont les plus exposées | [Apple, typographie](https://developer.apple.com/design/human-interface-guidelines/typography) |
| Un vrai mode clair et un vrai mode sombre, qui suivent le réglage du téléphone | Une app uniquement sombre n'est acceptée que « in rare cases » | [Apple, mode sombre](https://developer.apple.com/design/human-interface-guidelines/dark-mode) |
| L'effet verre d'iOS 26 (« Liquid Glass ») seulement sur la navigation et les boutons | Pas sur le contenu | [Apple, matériaux](https://developer.apple.com/design/human-interface-guidelines/materials) |
| Chaque graphique a un titre en clair | « Tu progresses depuis 3 semaines » plutôt qu'une courbe muette | [Apple, graphiques](https://developer.apple.com/design/human-interface-guidelines/charting-data) |
| Ne jamais imiter les anneaux d'Activité d'Apple ; demander l'accès aux données de santé au bon moment, pas à l'ouverture | Des arcs ou des anneaux d'épaisseur différente, avec un mot dessous | [Apple, HealthKit](https://developer.apple.com/design/human-interface-guidelines/healthkit) |

Pour la fiche App Store : les fiches premium utilisent un seul fond calme sur toutes les captures, une légende de 2 à 6 mots, un téléphone bien droit et une interface lisible en tout petit. Dans la niche, 19 des 24 fiches regardées sont sombres, avec les mêmes lauriers et la même carte des muscles ; seules Bevel, Zing, Thelo, Vscale et Recomp AI sont claires ([Bevel](https://apps.apple.com/us/app/id6456176249), [Liftoff](https://apps.apple.com/us/app/id6448081563)). Une fiche claire et calme se remarquera.

### Décision à toi : que faire de Volt Protocol ?

Sois lucide sur un point : ta direction actuelle (graphite presque noir, accent fluo, crochets de coin, style tableau de bord tactique) est de la même famille visuelle que Version 2.0, décrite par la recherche comme un bleu-noir froid avec crochets de coin, graduations et anneaux lumineux, et que Fibi, Bulkletic ou IRONIQ. C'est devenu l'uniforme de la niche. Et Volt Protocol est écrit comme « direction validée » dans ASCENT : en changer est une vraie décision, à noter dans ton fichier de décisions.

| Option | Pour | Contre |
|---|---|---|
| 1. Garder Volt Protocol tel quel pour l'app iPhone | Déjà conçu ; parle aux 18-24 ans joueurs ; Ladder prouve qu'un jaune fluo sur noir peut être premium (n° 1 des revenus aux US) | Tu ressembles aux clones ; à l'opposé de ce que tu dis vouloir ; mal adapté aux débutants, aux femmes et aux plus de 35 ans ; exposé sur les règles d'Apple (mini-étiquettes, app uniquement sombre) |
| 2. Nouvelle identité A « Sable & Sauge », avec sa variante sombre | La plus éloignée du look gamer ; proche des apps calmes qui marchent en France (Petit BamBou, 167 868 notes) ; se voit tout de suite dans une rangée de fiches sombres | Tout est à redessiner ; il faut réinventer la « récompense » sans fluo |
| 3. Proposition B « Brume & Charbon » | Garde un côté performance et salle de sport ; proche d'Oura | Reste sombre, donc moins distinctif face aux clones |
| 4. Proposition C « Craie & Encre + éclat » | La migration la moins chère : tu gardes la police des chiffres et une trace de volt comme signature | Compromis : moins chaleureux que A |

Ma recommandation : l'option 2 pour la nouvelle app, en laissant ASCENT (ton prototype personnel) en Volt Protocol. Tu n'annules pas une décision validée, tu crées une nouvelle marque pour un nouveau public. Les raisons : c'est ce que tu veux, c'est ce qui te distingue des clones, et c'est cohérent avec la cible « reprise ». Si tu tiens à garder une filiation avec ASCENT, l'option 4 est le bon compromis. Ton avatar peut devenir la source de chaleur de l'app, comme la mascotte de Gentler Streak ou l'animal de Finch.

Deux limites honnêtes. Aucune étude trouvée ne prouve qu'un style calme vend mieux qu'un style gamer dans le fitness ; la seule étude trouvée (thème clair et illustrations préférés) porte sur les apps de bien-être mental, et les leaders de la récupération, Oura et WHOOP, sont sombres ([étude GRID](https://www.grid.uns.ac.rs/symposium/download/2026/55.pdf)). C'est donc un pari de positionnement. Pour le sécuriser à peu de frais : fais dessiner les trois mêmes écrans dans deux directions et montre-les à dix personnes de ta cible avant de trancher.

---

## 5. Ton plan pas à pas, de la décision au premier euro

### Étape 1 — Choisir à qui tu parles (décision)

| Option | Demande prouvée | Concurrence | Faisable par un débutant | Mon avis |
|---|---|---|---|---|
| A. Débutants et « je reprends le sport », en français, look calme | Indirecte : apps débutants et femmes très rentables ; contenu « reprise » à 4,9 M de vues ; mot-clé « musculation débutant » presque vide | Faible sur la progression façon jeu ; forte sur le coaching classique (FizzUp, programmes de créateurs) | Oui : pas besoin d'Apple Watch | **Recommandé** |
| B. « Liftoff en français » pour les 18-24 ans qui font de la muscu | Directe : Liftoff, Symmetry | Forte et immédiate : Fibi, IRONIQ, Bulkletic, GymLevels, Version 2.0 | Oui, mais il faut une machine à vidéos | Possible, mais tu arrives sixième |
| C. Récupération + progression pour porteurs d'Apple Watch | Directe : Bevel, demandes écrites d'utilisateurs | Moyenne, mais Bevel est financée et Version 2.0 s'y essaie | Difficile : code natif obligatoire | Plus tard |

Pourquoi A : c'est là que se croisent ce que les 5 étoiles récompensent (« je n'ai qu'à suivre »), ceux qui acceptent l'IA (les débutants), le contenu qui marche en français, et ton envie d'élégance. Le risque est clair : rien ne prouve que ce public aime les niveaux et les stats. D'où l'importance de tester avec des vidéos et des maquettes avant de tout construire.

### Étape 2 — Construire peu, mais la bonne boucle

Ta boucle ASCENT actuelle (avatar, 5 stats, un « run » de séance) est déjà très proche de ce qu'il faut. Voici le tri.

| À construire en v1 | Pourquoi |
|---|---|
| « J'ouvre l'app, ma séance du jour est prête » (court questionnaire → programme), avec mes chiffres de la dernière fois déjà remplis | Premier motif de 5 étoiles (34,9 %) |
| Tout modifiable sans se battre avec l'IA : jours, ordre, exercices, matériel, douleur ou blessure | 11 % des avis négatifs portent sur l'impossibilité de personnaliser ; l'adaptation aux blessures est demandée et jamais saluée ailleurs |
| Un niveau (ou une « version ») qui monte, tes 5 stats, ton avatar, et un récap de séance | « Je vois ma progression » (26,7 %) et le jeu (19,1 %) |
| Les jours de repos comptent dans la série ; aucun message culpabilisant | « Why am I being told […] stop being lazy » est un avis à 1 étoile chez Liftoff ; Quittr a perdu 92 % de ses utilisateurs en 30 jours avec des séries « à la honte » |
| Une carte à partager (niveau + stats) | C'est le morceau le moins cher de la boucle sociale de Liftoff et Symmetry |
| Un coach IA discret : il génère le programme, explique chaque choix en une phrase avec tes propres chiffres, se souvient de ce que tu lui dis, et peut être coupé | L'IA n'est applaudie que lorsqu'elle s'explique ; elle est insultée quand elle est générique ou qu'on ne peut pas l'éteindre |
| Tout en français, noms d'exercices compris | 11,1 % des avis négatifs français réclament le français |
| Compte, suppression du compte dans l'app, restauration de l'abonnement qui marche à tous les coups | Obligatoire chez Apple, et « j'ai payé mais c'est resté bloqué » se lit comme du vol dans les avis |

| À éviter en v1 | Pourquoi |
|---|---|
| Scan du corps, note du physique, avatar 3D | 2,1 % des éloges ; les utilisateurs testent deux fois et comparent ; objection « dysmorphie » ; création publicitaire la plus risquée ; photos du corps = données sensibles |
| Calories par photo | Un test indépendant trouve environ 29 % d'erreur sur photo seule ([r/loseit](https://www.reddit.com/r/loseit/comments/1vaub6j/i_checked_whether_ai_photo_calorie_tracking/)) |
| Coach mental IA, journal intime | Pas de demande ; risque en cas de détresse d'un utilisateur |
| Apple Watch et scores de récupération | Demandent du code natif et un vrai iPhone de test ; la synchronisation est une source majeure de plaintes (30 % des avis négatifs de Bevel). À garder pour la v2 |
| Classement entre inconnus, pénalités, pubs entre les séries | Les utilisateurs d'apps calmes préfèrent la progression personnelle à la comparaison ; 121 des 271 avis négatifs de LEVELING portent sur les pubs |
| Demander une note avant la première séance terminée | Laisse des traces visibles dans les avis |

Reddit résume le piège à éviter : « I had built an app. I hadn't built a product. » ([r/SideProject](https://www.reddit.com/r/SideProject/comments/1utxeay/)).

### Étape 3 — Prix et paywall : ennuyeux et honnêtes

Les repères du marché, d'abord.

| Repère | Chiffre | Source |
|---|---|---|
| Prix médians des apps forme et santé | 4,99 $ la semaine, 9,99 $ le mois, 39,94 $ l'année | [RevenueCat 2026](https://www.revenuecat.com/state-of-subscription-apps/) |
| Part des revenus venant des formules annuelles | 59 % | [RevenueCat 2026](https://www.revenuecat.com/state-of-subscription-apps/) |
| Téléchargement → payant en 35 jours (médiane forme et santé) | 2,9 % | [RevenueCat 2026](https://www.revenuecat.com/state-of-subscription-apps/) |
| Paywall obligatoire contre version gratuite, toutes catégories | 10,7 % contre 2,1 % de payants ; mais la même fidélité à un an (27 % contre 28 %) | [RevenueCat 2026](https://www.revenuecat.com/state-of-subscription-apps/) |
| Essai gratuit → payant selon la durée | 25,5 % pour 4 jours ou moins, 37,4 % pour 5 à 9 jours ; 55 % des annulations d'un essai de 3 jours ont lieu le jour même | [RevenueCat 2026](https://www.revenuecat.com/state-of-subscription-apps/) |
| Premier achat | 93 % ont lieu le jour de l'installation | [Adapty](https://adapty.io/state-of-paywalls) |
| Renouvellement d'un abonnement annuel | Médiane de 15,9 % : moins d'un abonné annuel sur cinq renouvelle | [Adapty](https://adapty.io/assets/uploads/docs/health-and-fitness-benchmarks-report.pdf) |
| La France | Convertit 0,73 fois la moyenne de 7 grands pays (le plus bas), mais la valeur d'un client sur un an y est 1,10 fois la moyenne | [Adapty](https://adapty.io/assets/uploads/docs/health-and-fitness-benchmarks-report.pdf) |
| Apps avec IA | Plus d'essais démarrés, mais une fidélité annuelle plus basse : 21,1 % contre 30,7 % | [RevenueCat 2026](https://www.revenuecat.com/state-of-subscription-apps/) |

Le dilemme est réel et je ne te le cache pas : le paywall obligatoire juste après le questionnaire rapporte plus par téléchargement à court terme, et c'est aussi la première source d'avis à 1 étoile, de demandes de remboursement et du mot « arnaque ». Ceux qui ont essayé les deux disent : « a hard paywall only works if people see value before the price » ([r/AppBusiness](https://www.reddit.com/r/AppBusiness/comments/1wxhrbt/)). Comme tu veux un produit qui dure et que ton canal sera gratuit (vidéos), je te recommande la voie du milieu.

1. **Annonce le prix tôt** : dès les premiers écrans, une phrase du type « L'app est gratuite pour suivre tes séances. Le Pro coûte 39,99 € par an. »
2. **Garde un parcours d'accueil court** : la médiane du secteur est de 12 écrans et seulement 65,1 % des gens vont au bout. Chaque écran doit servir à personnaliser ([Adapty](https://adapty.io/state-of-onboarding)).
3. **Montre le résultat avant de demander de l'argent** : le programme, le niveau de départ, l'avatar.
4. **Affiche le paywall à la fin du parcours, le jour même, mais avec une croix pour le fermer.**
5. **Deux formules visibles** : 39,99 € par an et 9,99 € par mois. Pas de formule à la semaine : elle se lit comme « prédatrice », et dans un témoignage 11 acheteurs hebdomadaires sur 14 ont annulé avant le premier renouvellement ([r/SaaS](https://www.reddit.com/r/SaaS/comments/1y8e4hu/)).
6. **Essai gratuit de 7 jours sur l'annuel, avec un rappel avant la fin.** Le rappel est la protection la moins chère contre les avis « on m'a prélevé 80 $ ».
7. **Une partie gratuite qui sert vraiment** : par exemple un programme de base, le suivi des séances, le niveau et la carte à partager. Le Pro ajoute le programme adapté en continu, le coach IA et l'historique complet. C'est une proposition à tester, pas une vérité.
8. **Une seule remise honnête, une seule fois**, si la personne ferme le paywall. Pas de faux compte à rebours ni de roue de la fortune : Apple tolère une offre « tasteful » unique, pas le harcèlement ([Superwall](https://superwall.com/blog/state-of-app-monetization-2026)).
9. **Paiement uniquement par l'achat intégré d'Apple.** Les abonnements vendus sur un site web créent le pire malentendu : le client ne les trouve pas dans ses réglages Apple et crie à la fraude.
10. **Affiche clairement le montant réellement prélevé.** Apple refuse des apps qui mettent en avant un « prix par semaine » plus gros que la somme facturée, ou un interrupteur d'essai gratuit trompeur ([Apple, règle 3.1.2](https://developer.apple.com/app-store/review/guidelines/), [RevenueCat](https://www.revenuecat.com/blog/growth/rip-toggle-paywall)).

À 39,99 € par an, tu es au niveau d'IRONIQ et de Fibi, au-dessus de Version 2.0 (22,99 à 34,99 €) et très en dessous de Bevel (99,99 €). Les apps qui ont grandi ont plutôt monté leur prix annuel médian, de 34,99 $ à 59,99 $ ([Superwall](https://superwall.com/blog/state-of-app-monetization-2026)) : ne te brade pas. Essai ou pas d'essai reste un test à faire plus tard, les sources ne sont pas d'accord.

### Étape 4 — Fabriquer l'app sans être développeur

| Voie | Ce que c'est | Coût | Pour | Contre |
|---|---|---|---|---|
| Expo (React Native) + agent de code IA | Un outil qui fabrique une vraie app iPhone avec le même langage que ton site ; la compilation et l'envoi à Apple se font dans le cloud | Gratuit jusqu'à 15 compilations iPhone par mois, ou 19 $ par mois | Pas besoin de Mac (« you don't need a Mac to ship iOS builds ») ; tu gardes le contrôle du code ; réutilise le plus d'ASCENT | Il faut un vrai iPhone pour tester ; les écrans sont à refaire |
| Constructeur d'apps IA (Rork, Bolt, Replit, a0) | Tu décris, l'outil génère l'app | 20 à 25 $ par mois | Le plus rapide pour une démo | Tu dépends de l'outil pour les achats, la santé, les widgets |
| Emballer ton site ASCENT dans une coquille (Capacitor) | Le site web affiché dans une app | Faible | Très rapide | La voie la plus exposée au refus d'Apple, qui exige plus qu'un « repackaged website » |
| Swift natif | Le langage d'Apple | Il faut un Mac (899 $ prix US) ou un Mac en location (environ 99 $ par mois) | Accès à tout (Apple Watch, widgets) | Le plus dur pour un débutant |

Sources : [Expo](https://expo.dev/pricing), [Expo, envoi à Apple](https://docs.expo.dev/submit/ios), [Rork](https://docs.rork.com/introduction/subscriptions), [règles Apple 4.2](https://developer.apple.com/app-store/review/guidelines/), [MacYou](https://macyou.co/blog/cloud-mac-for-ios-development). Le choix de la technique ne change pas la fidélité des utilisateurs (27 à 30,6 % dans tous les cas) ([RevenueCat 2026](https://www.revenuecat.com/state-of-subscription-apps/)).

**Décision à toi : que faire d'ASCENT ?**

| Option | Ce que tu gardes | Ce que tu refais | Risque |
|---|---|---|---|
| 1. Emballer ASCENT tel quel | Tout | Rien ou presque | Refus d'Apple probable ; et ASCENT est fait pour un seul joueur, sans compte ni paiement |
| 2. Nouvelle app Expo qui réutilise le moteur d'ASCENT | Les règles du jeu (`lib/engine`, qui est du code pur, sans écran ni base de données), Supabase, le concept avatar + 5 stats + run | Tous les écrans, les comptes, les achats, le design | Le plus raisonnable |
| 3. Repartir de zéro avec un constructeur IA | L'idée | Tout | Rapide au début, dépendance ensuite |

Ma recommandation : l'option 2. La discipline d'architecture d'ASCENT paie ici : comme le moteur de jeu est séparé du reste, il se transporte. ASCENT reste ton laboratoire personnel en Volt Protocol ; la nouvelle app est un produit à part. Ce qu'il faudra ajouter et qu'ASCENT n'a pas : des comptes utilisateurs, la suppression de compte, les abonnements, le consentement pour les données de santé et pour l'IA.

Pour les abonnements, utilise RevenueCat (un service qui gère les achats et les droits d'accès à ta place) : gratuit jusqu'à 2 500 $ de revenus suivis par mois, puis 1 % ([RevenueCat](https://www.revenuecat.com/pricing)). Pour mesurer ce que font les gens dans l'app, PostHog est gratuit jusqu'à 1 million d'événements par mois ([PostHog](https://posthog.com/pricing)). Pas besoin d'outil d'attribution publicitaire tant que tu ne fais pas de pub. Une règle à ne pas oublier : aucune donnée de santé ne doit partir vers l'outil de mesure ni servir à de la pub ([Apple, règle 5.1.3](https://developer.apple.com/app-store/review/guidelines/)).

Côté IA, le coût est faible si tu choisis un petit modèle. Selon un calcul de la recherche (60 messages, 4 programmes et 8 photos par abonné et par mois, ce sont des hypothèses), un abonné actif coûte environ 0,025 $ par mois avec un petit modèle comme Claude Haiku 5.5 et environ 0,51 $ avec un modèle moyen comme Claude Sonnet 5.5 ; un gros utilisateur à dix fois cet usage coûterait environ 5,1 $ par mois sur le modèle moyen, soit plus que ce que rapporte son abonnement ([tarifs Anthropic](https://platform.claude.com/docs/en/about-claude/pricing)). Donc : petit modèle par défaut, une limite d'usage annoncée sur le paywall (jamais cachée), et un plafond de dépense sur ton compte fournisseur. À creuser : Apple indique que les membres de son programme petites entreprises peuvent utiliser ses propres modèles d'IA « with no cloud API cost » sous conditions, que la recherche n'a pas détaillées ([Apple](https://developer.apple.com/app-store/small-business-program/)).

### Étape 5 — Apple et le légal depuis la France

**Côté Apple, dans l'ordre.**

1. **Vérifie ton numéro D-U-N-S** (un identifiant international d'entreprise, gratuit). En France il est en principe créé automatiquement quand une société a un SIREN ; compte jusqu'à 5 jours ouvrés, plus 2 avant qu'Apple puisse l'utiliser ([Apple](https://developer.apple.com/support/D-U-N-S/), [Altares](https://www.altares.com/fr/notre-expertise/duns-number)).
2. **Prépare un site web public et une adresse e-mail au nom de domaine de la société** : Apple les exige pour une inscription en tant qu'organisation ([Apple](https://developer.apple.com/help/account/membership/program-enrollment)).
3. **Inscris la société au programme développeur** : 99 $ par an (le prix en euros n'a pas été confirmé). Inscris la société plutôt que toi en personne : sinon c'est ton nom personnel qui s'affiche comme vendeur (à confirmer avec ton comptable).
4. **Inscris-toi au programme petites entreprises** pour payer 15 % de commission. Ce n'est pas automatique. Sans lui, le taux affiché pour l'Union européenne est de 26 % sur les ventes passant par l'achat intégré d'Apple ([Apple](https://developer.apple.com/app-store/small-business-program/), [Apple, apps dans l'UE](https://developer.apple.com/support/apps-in-the-eu/)).
5. **Remplis les contrats, les formulaires fiscaux et bancaires, et la déclaration de « professionnel »** exigée par le règlement européen sur les services numériques. Conséquence : une adresse, un téléphone et un e-mail s'affichent publiquement sur ta fiche dans les 27 pays de l'UE. Mets l'adresse de la société, pas ton domicile ([Apple](https://developer.apple.com/help/app-store-connect/manage-compliance-information/manage-european-union-digital-services-act-trader-requirements)).
6. **Reste sur l'achat intégré d'Apple.** Les autres options de paiement ouvertes en Europe ajoutent de la fiscalité, des déclarations mensuelles et un engagement de 12 mois pour quelques points de commission ([Apple](https://developer.apple.com/support/payment-options-on-the-app-store-in-the-eu/)).
7. **Prévois les délais** : Apple examine 90 % des envois en moins de 48 heures, mais environ 23 % des envois ont été refusés en 2025 (2 093 244 sur 9 100 620). Compte deux ou trois allers-retours. Apple paie dans les 45 jours après la fin du mois de vente : ton premier virement arrive donc environ 1,5 à 2,5 mois après le premier achat ([Apple](https://developer.apple.com/distribute/app-review), [rapport de transparence Apple](https://www.apple.com/legal/app-store/transparency/2025), [Apple, paiements](https://developer.apple.com/help/app-store-connect/getting-paid/overview-of-receiving-payments)).

**Les règles d'Apple qui te concernent le plus** ([règles Apple](https://developer.apple.com/app-store/review/guidelines/)).

| Règle | Ce que tu dois faire |
|---|---|
| 3.1.2 Abonnements | Dire clairement ce que l'abonné obtient et ce qu'il paie ; valeur continue |
| 1.4.1 Santé | Aucune promesse médicale ; rappeler de consulter un médecin |
| 5.1.1 Vie privée | Politique de confidentialité dans la fiche et dans l'app ; suppression du compte dans l'app ; pas de connexion forcée si elle ne sert à rien |
| 5.1.2 Partage de données | Un écran qui nomme le fournisseur d'IA et demande l'accord explicite avant tout envoi de données personnelles |
| 5.1.3 Données de santé | Jamais pour la pub ni l'exploitation commerciale |
| 1.2 Contenu généré par IA | Un moyen de signaler une réponse problématique, un contact publié |
| 4.2 Fonction minimale | Une vraie app, pas un site emballé |

**Côté données personnelles (RGPD et CNIL).**

| Point | Ce que dit la source | Statut |
|---|---|---|
| Tes données sont-elles des « données de santé » ? | Oui dès qu'on croise, par exemple, un poids avec des pas ou des calories | [CNIL](https://www.cnil.fr/fr/quest-ce-ce-quune-donnee-de-sante) |
| Ce qu'il faut obtenir | Un consentement explicite, séparé des conditions d'utilisation ; pas de formalité auprès de la CNIL dans ce cas, mais un registre des traitements et une analyse d'impact « si nécessaire » | [CNIL](https://www.cnil.fr/fr/quelles-formalites-pour-les-traitements-de-donnees-de-sante) |
| Contrats avec tes prestataires | Un contrat de sous-traitance des données avec chacun : fournisseur d'IA, hébergeur, outil de mesure, RevenueCat. OpenAI propose un hébergement européen ; pour Anthropic, aucune option « Europe uniquement » n'a été vue sur la page de prix | [OpenAI](https://developers.openai.com/api/docs/guides/data-residency), [Anthropic](https://platform.claude.com/docs/en/about-claude/pricing) ; à confirmer |
| Hébergement certifié « données de santé » (HDS) | Obligatoire dans un cadre de soin ou de prévention ; pour une app de bien-être grand public, c'est au cas par cas | [CNIL](https://www.cnil.fr/fr/applications-mobiles-en-sante-et-protection-des-donnees-personnelles-les-questions-se-poser) ; à confirmer par un avocat |
| Mentions légales | Obligatoires sur le site et l'app d'une entreprise ; sanction possible jusqu'à 375 000 € pour une société | [economie.gouv.fr](https://www.economie.gouv.fr/entreprises/developper-son-entreprise/innover-et-numeriser-son-entreprise/mentions-sur-votre-site-internet-les-obligations-respecter) |
| Contrôles | La CNIL a publié ses recommandations pour les apps mobiles et annoncé une campagne de contrôles à partir de 2025 | [CNIL](https://www.cnil.fr/fr/applications-mobiles-la-cnil-publie-ses-recommandations-pour-mieux-proteger-la-vie-privee) |

Le bon réflexe : garde le plus possible sur le téléphone et n'envoie au serveur que le strict nécessaire. C'est une raison de plus pour ne pas faire de photos du corps en v1.

**À poser à ton expert-comptable** : le traitement des revenus versés par Apple (Apple encaisse et reverse la TVA des clients, et ta vente serait une prestation à la plateforme irlandaise, d'après un blog de cabinet comptable non officiel), ta situation de TVA, et le fait que l'activité d'édition d'apps entre bien dans le cadre de ta société ([Hayot Expertise](https://hayot-expertise.fr/blog/createur-app-mobile-monetisation-fiscalite)). **À poser à un avocat ou un délégué à la protection des données** : la relecture de la politique de confidentialité et des conditions de vente, la question de l'hébergement HDS, l'âge minimum des utilisateurs et les obligations du règlement européen sur l'IA. Ces deux derniers points n'ont pas été étudiés.

### Étape 6 — Budget

Les prix sont en dollars car c'est ainsi que les sources les donnent.

| Poste | Coût | Source |
|---|---|---|
| Programme développeur Apple | 99 $ par an | [Apple](https://developer.apple.com/help/account/membership/program-enrollment) |
| Numéro D-U-N-S | 0 | [Apple](https://developer.apple.com/support/D-U-N-S/) |
| Outil IA pour fabriquer l'app | Environ 20 à 25 $ par mois (prix des constructeurs d'apps ; le prix d'un agent de code généraliste n'a pas été recherché) | [Rork](https://docs.rork.com/introduction/subscriptions) |
| Expo | 0 ou 19 $ par mois | [Expo](https://expo.dev/pricing) |
| Supabase (ta base de données) | 0 (le projet se met en pause après une semaine sans activité) ou 25 $ par mois | [Supabase](https://supabase.com/pricing) |
| RevenueCat, outil de mesure | 0 au départ | [RevenueCat](https://www.revenuecat.com/pricing), [PostHog](https://posthog.com/pricing) |
| Documents légaux | Générateur à environ 14 $ par mois (chiffre à revérifier) ou relecture par un avocat (prix non trouvé) | [Termly](https://termly.io/pricing/) |
| IA par abonné actif | Environ 0,025 $ à 0,51 $ par mois selon le modèle (calcul avec hypothèses) | [Anthropic](https://platform.claude.com/docs/en/about-claude/pricing) |
| Commission Apple | 15 % des ventes avec le programme petites entreprises | [Apple](https://developer.apple.com/app-store/small-business-program/) |
| Créateurs de contenu (à partir du 2e mois) | Quelques centaines d'euros ; devis réels à demander | Voir partie 3 |
| iPhone de test, nom de domaine, Mac éventuel | Prix en France non trouvés | — |

| Scénario | Calcul | Total |
|---|---|---|
| Serré : 3 mois de fabrication puis lancement | 99 $ + 3 × 20 $ | Environ 159 $, hors IA, juridique et appareil |
| Confortable sur 12 mois | 99 $ + 12 × (20 + 19 + 25) $ | Environ 867 $, hors IA, juridique, appareil et créateurs |

L'argent n'est pas le frein. Ton temps l'est : c'est le vrai coût de ce projet.

### Étape 7 — Calendrier

Il faut être franc : aucune donnée fiable n'existe sur le temps que met un non-développeur à sortir une première app avec l'IA. Seul repère, déclaré : le fondateur de Version 2.0, qui en est à plusieurs apps, dit avoir mis deux mois à mettre la sienne sur le store. Le planning ci-dessous est donc ma proposition, à ajuster ; seuls les délais d'Apple sont sourcés.

| Quand (proposition) | Quoi | Délai sourcé |
|---|---|---|
| Semaine 1 | Tes décisions (cible, design, ASCENT, corps/mental) ; lancement de l'administratif Apple ; rendez-vous comptable | D-U-N-S : jusqu'à 7 jours ouvrés ; durée de vérification de la société par Apple : non trouvée |
| Semaines 1 à 4 | Ouverture des comptes TikTok et Instagram et premières vidéos avec des maquettes ; page d'inscription sur liste d'attente ; maquettes de 3 écrans en 2 directions montrées à 10 personnes | — |
| Semaines 3 à 10 | Fabrication de la v1 avec Expo : séance du jour, saisie, récap, niveau et stats, compte, achats | — |
| Semaines 9 à 11 | Documents légaux ; écran de consentement ; test par 10 à 20 vraies personnes avec TestFlight (l'outil d'Apple pour faire tester une app avant sa sortie) | Première validation TestFlight : environ une demi-journée ([Runway](https://www.runway.team/appreviewtimes)) |
| Semaines 11 à 13 | Fiche App Store ; envoi à Apple ; corrections | 90 % des examens en moins de 48 h ; prévoir 2 à 3 allers-retours |
| Semaine 13 et après | Sortie, puis plan de contenu de 90 jours | Premier virement : 1,5 à 2,5 mois après le premier achat |

### Étape 8 — Le lancement TikTok et Instagram, sur 90 jours

Ce plan est une construction de la recherche à partir de ce qui a été observé ; les chiffres de rythme sont des choix de bon sens, pas des normes validées.

**Avant le jour 1.**

1. Ajoute une question « Comment as-tu connu l'app ? » dans le parcours d'accueil, et prévois un code promo par créateur. C'est ta seule façon de savoir d'où viennent les gens.
2. Un seul lien dans ta bio.
3. Prépare un modèle de contrat d'une page pour les créateurs, avec la mention « Collaboration commerciale » et le droit de réutiliser la vidéo en pub.
4. Ouvre un tableur : accroche, deux premières secondes, vues, enregistrements, visites du profil, installations du jour.

**Jours 1 à 30 : trouver l'accroche (coût : ton temps).**

1. Un ou deux comptes tenus à la main, pas une ferme de vingt comptes. La recherche suggère 2 à 3 comptes sur des téléphones séparés ; je te conseille de commencer par un compte « fondateur » et, si tu as l'énergie, un second.
2. Une vidéo par jour et par compte, de 7 à 25 secondes.
3. Teste 10 à 12 accroches différentes, 5 à 8 vidéos chacune. Pistes tirées de ce qui marche déjà : « Tu reprends le sport ? Commence par… », « J'ai laissé une IA créer mon programme… », la révélation du niveau ou de la « version » avec une vraie personne, la phrase entendue à la salle, « je construis une app qui note ta progression ».
4. Dans chaque vidéo : une personne et le résultat de l'app à l'écran. Les conseils génériques sans l'app, c'est précisément ce que fait Version 2.0, sans percer.
5. Signal de réussite : une vidéo à 5 ou 10 fois ta médiane.
6. Ne juge pas le canal avant environ 60 publications.

**Jours 31 à 60 : répéter et emprunter de l'audience (quelques centaines d'euros).**

1. Retourne tes deux meilleures accroches 10 à 20 fois chacune avec de petites variations.
2. Reposte sur Instagram en Reels et teste « Commente tel mot et je t'envoie le programme » (un coach français a fait 3 046 226 vues et 23 401 commentaires avec cette mécanique) ([Instagram](https://www.instagram.com/reel/DWmDdDfCMMe/)).
3. Signe 3 à 5 créateurs français de 5 000 à 50 000 abonnés, choisis sur leurs vues médianes et leurs commentaires, payés au forfait avec un minimum de vues ou aux 1 000 vues, avec contrat écrit et mention légale.

**Jours 61 à 90 : payer seulement sur preuve (petit budget quotidien).**

1. Condition : au moins une vidéo clairement au-dessus de la médiane, et des chiffres mesurés d'installation → essai → payant.
2. Pousse alors tes deux ou trois meilleures vidéos en publicité, plus une version plus directe faite pour la pub : chez Cal AI, les succès naturels ne convertissaient pas bien une fois passés en pub ([Net Influencer](https://www.netinfluencer.com/cal-ai-founder-zach-yadegari-breaks-down-the-influencer-playbook-behind-his-apps-growth/)).
3. Compare le coût d'un essai à ce que rapporte une installation avant d'augmenter.
4. Si rien n'a percé au jour 60, change l'accroche ou l'objet à partager, pas le budget.

Les avis App Store font partie du lancement : vise tes 50 premiers avis réels, détaillés, et réponds à chaque avis de 1 à 3 étoiles en français avec une action concrète. Quatre avis d'une ligne à 5 étoiles en cinq jours, comme chez Version 2.0, c'est le profil qu'un utilisateur d'une autre app a qualifié de « something fishy ».

### Étape 9 — Ce que tu peux raisonnablement espérer gagner

| Repère | Chiffre | Source |
|---|---|---|
| Revenu mensuel médian d'une app à abonnement, un an après sa sortie (toutes catégories) | Environ 72 $ ; meilleur quart au-dessus de 429 $ ; meilleurs 10 % au-dessus de 2 574 $ | [RevenueCat 2026](https://www.revenuecat.com/state-of-subscription-apps/) |
| Nouvelles apps atteignant 1 000 $ par mois en deux ans | 17,3 % ; 10 000 $ : 4,6 % | [RevenueCat 2026](https://www.revenuecat.com/state-of-subscription-apps/) |
| Nouvelles apps à abonnement gagnant moins de 1 000 $ sur toute leur première année | 58 % | [Adapty](https://adapty.io/blog/how-much-does-a-subscription-app-make/) |
| Apps qui gagnent de l'argent mais moins de 500 $ par mois | 66 % | [Superwall](https://superwall.com/blog/state-of-app-monetization-2026) |
| Gain par installation sur un an, forme et santé, après commission | Médiane 0,81 $ ; meilleur quart 1,87 $ ; meilleurs 10 % 4,40 $ | [Adapty](https://adapty.io/assets/uploads/docs/health-and-fitness-benchmarks-report.pdf) |
| Délai avant le premier client payant, selon les témoignages | De 3 heures à 1 an | [r/AppBusiness](https://www.reddit.com/r/AppBusiness/comments/1xbg9lt/), [r/AppBusiness](https://www.reddit.com/r/AppBusiness/comments/1xgmriw/) |

Pour te donner un ordre de grandeur, voici un calcul simple. Les volumes d'installations sont mes hypothèses ; seuls les gains par installation viennent des sources. Il suppose un flux régulier d'installations.

| Installations par mois (hypothèse) | Avec une app médiane (0,81 $) | Avec une app du meilleur quart (1,87 $) |
|---|---|---|
| 100 | Environ 80 $ par mois | Environ 190 $ par mois |
| 500 | Environ 400 $ par mois | Environ 940 $ par mois |
| 1 500 | Environ 1 200 $ par mois | Environ 2 800 $ par mois |

Autrement dit, 1 000 $ par mois demandent environ 1 235 installations ciblées par mois avec une app médiane, ou environ 535 avec une app du meilleur quart. Le vrai problème d'un fondateur seul n'est pas le code : c'est de trouver une source régulière de 500 à 1 500 installations par mois. Ce qui a fait monter les apps qui ont grandi : un paywall montré le jour même, un prix annuel assumé, et beaucoup de tests (elles ont fait passer leur taux d'achat sur le paywall de 2,9 % à 6,4 %) ([Superwall](https://superwall.com/blog/state-of-app-monetization-2026)). Aucun de ces leviers n'est un problème d'ingénierie.

Mon attente honnête pour ta première année : quelques dizaines à quelques centaines d'euros par mois. 1 000 € par mois est atteignable, mais c'est un résultat du meilleur quart ou mieux. Si tu vises un revenu rapide, ce projet n'est pas le plus court chemin ; si tu vises un actif qui apprend et grandit, il a du sens, à condition de fixer ton critère d'arrêt avant de commencer.

---

## Conclusion

Ce que cette recherche change par rapport à ton point de départ : l'idée n'est pas de refaire Version 2.0 en plus joli. Version 2.0 empile les quatre familles du marché (programme, scan, récupération, jeu) et hérite de leurs quatre plaintes types. L'occasion est presque l'inverse : en faire moins, pour un public que les clones ignorent, avec une façon de demander l'argent qui ne laisse aucune surprise. Dans cette niche, la confiance est devenue un avantage plus rare que les fonctions, et l'élégance calme que tu recherches est justement le signe visible de cette confiance.

L'autre enseignement est moins confortable : tout le monde peut fabriquer une app aujourd'hui, donc fabriquer ne vaut plus grand-chose. Ce qui compte, c'est la distribution (trouver des gens) et la fidélité (qu'ils restent). C'est pour cela que je te pousse à poster des vidéos avant d'avoir fini l'app, et à lier chaque niveau gagné à un vrai progrès d'entraînement : un jeu qui tourne à vide donne un pic de téléchargements, puis un exode en 30 jours.

**Limites de cette recherche, pour que tu saches où le sol est mou.** Les revenus des concurrents sont des estimations qui varient du simple au double. Aucune donnée ne mesure combien de Français tapent tel mot-clé. Aucune étude ne prouve que ton public cible aime les niveaux, ni qu'un design calme vend mieux. Les prix réels des créateurs français n'ont pas été recueillis. Android n'a pas été étudié. Et aucune app n'a été installée pour tester son paywall : tout vient des fiches, des avis et des déclarations.

## Ce que tu fais maintenant, dans l'ordre

1. **Tranche les quatre décisions de fond** (cible, corps/mental, design, ASCENT) et note-les avec la date et la raison dans ton fichier de décisions.
2. **Fixe ton cadre** : heures par semaine, budget plafond, et le résultat à 90 jours et à 6 mois en dessous duquel tu arrêtes.
3. **Appelle ton expert-comptable** : inscription de la société chez Apple, TVA, traitement des revenus Apple, activité couverte par la société.
4. **Lance l'administratif Apple** : numéro D-U-N-S, site et e-mail au nom de domaine, inscription à 99 $, programme petites entreprises, formulaires fiscaux et bancaires, déclaration de professionnel.
5. **Ouvre un compte TikTok et un compte Instagram dédiés** et poste une vidéo par jour avec des maquettes ; tiens le tableur dès le premier jour.
6. **Fais dessiner 3 écrans en 2 directions** (séance du jour, récap, profil avec niveau) et montre-les à 10 personnes de ta cible.
7. **Crée le projet Expo** en réutilisant le moteur d'ASCENT ; première cible : la boucle séance du jour → récap → niveau qui monte, sur ton iPhone.
8. **Ajoute les comptes, la suppression de compte, RevenueCat et le paywall fermable** avec les deux formules.
9. **Écris la politique de confidentialité, les conditions de vente, les mentions légales et l'écran de consentement** (santé + IA) ; fais-les relire.
10. **Fais tester par 10 à 20 personnes** via TestFlight ; corrige d'abord la connexion, les achats et la restauration.
11. **Prépare la fiche App Store** : captures claires et calmes, légendes de 2 à 6 mots, mots-clés français précis (« musculation débutant », « reprise sport »), sans « upgrade ton corps ».
12. **Envoie à Apple**, en prévoyant deux ou trois allers-retours.
13. **Déroule le plan de 90 jours**, puis fais le point avec le critère que tu t'es fixé à l'étape 2.

## Les décisions que toi seul peux prendre

| # | Décision | Options | Ma recommandation |
|---|---|---|---|
| 1 | La cible | Débutants et reprise en français / clone de Liftoff pour 18-24 ans / récupération Apple Watch | Débutants et reprise |
| 2 | Corps ou corps + mental | Corps avec une stat « mental » / moitié-moitié / mental d'abord | Corps avec une stat « mental » |
| 3 | Le design | Garder Volt Protocol / A Sable & Sauge / B Brume & Charbon / C Craie & Encre | A pour la nouvelle app, Volt Protocol reste sur ASCENT |
| 4 | La place d'ASCENT | Emballer tel quel / réutiliser le moteur dans une nouvelle app / repartir de zéro | Réutiliser le moteur |
| 5 | Le modèle d'argent | Partie gratuite + paywall fermable / paywall obligatoire ; avec ou sans essai ; avec ou sans formule hebdo | Gratuit utile, 39,99 €/an et 9,99 €/mois, essai 7 jours avec rappel, pas d'hebdo |
| 6 | Te montrer à l'écran | Compte fondateur avec ton visage / compte sans visage / créateurs uniquement | Compte fondateur : les formats sans visage observés plafonnent |
| 7 | Ton cadre | Heures par semaine, budget plafond, critère d'arrêt | À fixer avant de commencer |
| 8 | Le nom et la marque | — | Un nom neuf, distinct d'ASCENT, sans « upgrade ton corps » |
| 9 | Sous quel nom publier | Société ou nom personnel | Société (adresse publique = celle de la société) ; à confirmer avec le comptable |

## Fait / pourquoi / à toi

- **Fait** : j'ai lu les six notes de recherche (marché App Store, 11 365 avis, Reddit et X, acquisition TikTok/Instagram, design bien-être, règles et chiffres de lancement) et j'en ai tiré ce rapport, avec les sources et les limites.
- **Pourquoi** : pour que tu décides sur des preuves et pas sur un post X. La preuve principale : dans cette niche, on gagne par la confiance et la distribution, pas par l'empilement de fonctions.
- **À toi** : les décisions 1 à 4 du tableau ci-dessus. Dès que tu les as tranchées, on attaque les étapes 3 à 6 de la liste.
