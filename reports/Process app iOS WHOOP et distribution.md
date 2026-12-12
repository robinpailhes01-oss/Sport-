# Ton app d'abord sur TestFlight, WHOOP ensuite

*Rapport rédigé le 12 décembre 2026 pour Robin. Il s'appuie sur cinq notes de recherche (`research_notes/Process app iOS WHOOP et distribution/`) et prolonge le rapport du 8 décembre (`reports/Apps sport IA marché et lancement.md`). C'est de l'information générale, pas un conseil juridique : les conditions de WHOOP sont à faire lire par un avocat avant d'en tirer de l'argent. Chaque chiffre vient des notes, avec son lien. Je signale ce qui vient d'un vendeur d'outils (« chiffre vendeur »), ce qu'un fondateur dit de lui-même (« déclaré ») et mes propres calculs (« estimation »).*

**En bref.** Robin, la route jusqu'à TestFlight (l'outil d'Apple pour installer une app de test sur ton iPhone avant sa sortie) est claire et ne demande pas de Mac. L'agent de code fabrique l'app avec Expo (un outil qui crée une vraie app iPhone en TypeScript, le langage de ton prototype) et la compile sur les serveurs d'Expo. Toi, tu fais cinq passages chez Apple dans ton navigateur, plus une séance d'un quart d'heure où tu tapes toi-même ton mot de passe Apple et ton code de double authentification (estimation de durée, pas un chiffre sourcé). Le moteur de jeu d'ASCENT se copie tel quel ([Expo](https://docs.expo.dev/submit/testflight/)). Côté coût, le plan gratuit d'Expo suffit (15 compilations iPhone par mois, avec parfois plus de 90 minutes d'attente), ou 19 $ par mois pour aller plus vite ([Expo](https://expo.dev/pricing.md)). Côté WHOOP, les conditions sont plus dures que prévu, et c'est le point nouveau de cette recherche. L'API (la porte d'accès aux données) est gratuite mais en lecture seule : ton app pourra lire la Recovery du matin, jamais écrire tes séries dans WHOOP. Elle démarre limitée à 10 membres WHOOP connectés. Les conditions interdisent le nom et le logo WHOOP sans accord écrit, toute annonce publique qui cite WHOOP, l'entraînement d'une IA, les copies permanentes et l'usage « pour concurrencer » WHOOP, et WHOOP peut couper l'accès à tout moment ([WHOOP](https://developer.whoop.com/api-terms-of-use/)). Surtout, WHOOP a annoncé le 1er décembre MotionTrace pour février 2027 : la détection automatique de plus de 200 exercices avec comptage des séries et des répétitions ([r/whoop, post officiel](https://www.reddit.com/r/whoop/comments/1ya7mp7/coming_next_strength_trainer_updates_january/)). L'argument « WHOOP suit mal la muscu » va donc s'user. Les utilisateurs, eux, demandent d'abord une saisie rapide, une montre qui marche et des cibles pour la séance suivante. Ils veulent une forme du jour qui *ajuste* la séance sans l'interdire, et un jeu adulte qui pardonne le repos. Presque personne ne réclame un jeu en plus de WHOOP : c'est ton pari, pas une demande prouvée. Pour la distribution, la voie documentée vers les premiers utilisateurs, ce sont les communautés d'appareils sur Reddit, dans le respect de leurs règles du samedi, bien avant TikTok. Ma recommandation : une v1 « carnet rapide + forme du jour + jeu qui pardonne », sans compte ni paiement ni WHOOP, sur ton iPhone d'ici quelques semaines ; Apple Health juste après ; WHOOP en bac à sable avec 10 testeurs ensuite.

**La direction en un tableau** (D = décision à toi)

| Sujet | Ma recommandation | Statut |
|---|---|---|
| Fabrication | Expo SDK 58 (la version stable du moment), compilation dans le cloud d'Expo, aucun Mac | Recommandé |
| Moteur de jeu | Copier `lib/engine` d'ASCENT dans la nouvelle app, sans le modifier, avec des tests ajoutés | Recommandé |
| Look | Commandes natives d'Apple pour le cadre, ton propre style sur les écrans forts | Recommandé |
| Direction de design | Garder l'ADN Volt (le volt = récompense, chiffres en mono) sur une base charbon doux, avec un vrai mode clair | D |
| Cible | Les gens comme toi : pratiquants de salle qui portent un WHOOP, une Apple Watch ou une Garmin ; app en français et en anglais | D |
| Forme du jour en v1 | Ton ressenti du matin, en deux taps ; Apple Health en v1.1 ; WHOOP en v1.2 | Recommandé |
| WHOOP | Pas en v1 ; bac à sable à 10 testeurs ensuite ; avocat avant tout usage payant | D (moment) |
| Corps / mental | Corps, plus des « quêtes de récup » les jours de repos (mobilité, sommeil, lecture en option) | D |
| Prix | Pas nécessaire pour TestFlight ; à trancher avant la bêta publique | D |
| Distribution | Reddit (communautés d'appareils) d'abord, vidéo ensuite, pas de pub payante avant preuve | Recommandé |

---

## Ce que cette recherche change par rapport au rapport du 8 décembre

Le rapport du 8 décembre reste valable sur l'administratif Apple et le RGPD (étape 5), sur les repères de prix et de paywall (étape 3) et sur les attentes de revenus (étape 9). Je ne les répète pas. Voici ce qui bouge.

| Sujet | 8 décembre | Maintenant | Pourquoi |
|---|---|---|---|
| Cible | Débutants francophones ; Apple Watch et récupération « plus tard » | Les gens comme toi, équipés d'un bracelet ou d'une montre | Ta décision du 12 décembre (« quelque chose que moi-même j'utiliserais ») et les preuves de la partie 4 |
| Cœur de la v1 | Séance du jour générée, coach IA discret | Création et saisie de tes propres séances, forme du jour qui module, pas d'IA en v1 | Les loggers sont jugés sur la vitesse de saisie ; une IA médiocre coûte cher en avis ; WHOOP interdit d'entraîner une IA avec ses données |
| WHOOP | Peu étudié | Risque principal : API en lecture seule, 10 membres au départ, règles de marque et de publicité strictes, MotionTrace en février 2027 | Partie 3 |
| Premier canal | TikTok et Instagram dès la semaine 1 | Reddit (communautés d'appareils) d'abord, TikTok ensuite | Les histoires documentées de 100 premiers utilisateurs dans cette niche viennent toutes de Reddit ; une vidéo quotidienne sans audience a donné 6 abonnés en 26 jours (partie 5) |
| Design | « Sable & Sauge » (clair et chaud) recommandé | Garder l'ADN Volt, adouci | La cible a changé : les leaders du suivi de forme sont sombres, et le ton « adulte » compte plus que le « doux » (partie 2) |
| Taille de la bêta | 10 à 20 testeurs | Toujours vrai, mais seulement 10 avec WHOOP connecté tant que WHOOP n'a pas validé le palier suivant | Partie 3 |
| Avis App Store | « Vise tes 50 premiers avis » | Vrai, sans aucune récompense ; la demande de note ne marche pas dans TestFlight | Règles Apple (partie 5) |

---

## 1. De zéro à TestFlight : cinq passages chez Apple pour toi, le reste pour l'agent

### Le parcours, étape par étape

Tout se fait sans Mac. Les compilations (« builds » : l'opération qui transforme le code en app installable) tournent sur les Mac d'Expo, lancées depuis l'ordinateur Linux de l'agent. L'agent ne peut ni taper ton mot de passe Apple ni accepter à ta place les contrats d'Apple ; les instructions officielles d'Expo pour les agents le leur interdisent d'ailleurs ([Expo](https://docs.expo.dev/submit/ios/), skill officiel `eas-app-stores`).

| # | Qui | Où | Quoi | Source |
|---|---|---|---|---|
| 1 | Toi | App Store Connect (le site d'Apple pour gérer tes apps) > Business | Le titulaire du compte signe le dernier contrat. Sans ça, impossible de créer une app | [Apple](https://developer.apple.com/help/app-store-connect/create-an-app-record/add-a-new-app/) |
| 2 | Toi | App Store Connect | Déclarer ton statut de « professionnel » au sens du règlement européen sur les services numériques, et répondre aux nouvelles questions de classement par âge | [Apple](https://developer.apple.com/news/upcoming-requirements/) |
| 3 | Toi | expo.dev | Créer un compte Expo gratuit, puis un jeton d'accès (Account > Access Tokens) que tu ranges dans les secrets de l'environnement de l'agent, **jamais collé dans le chat** | [Expo](https://expo.dev/pricing.md), [Expo](https://docs.expo.dev/submit/ios/) |
| 4 | Agent | Terminal | Crée le projet (`create-expo-app`), le range selon la structure officielle, fixe l'identifiant de l'app (« bundle ID », du type `com.tasociete.nomdelapp`) | [Expo](https://docs.expo.dev/get-started/create-a-project/) |
| 5 | Agent | Terminal | Relie le projet à Expo (`eas init`), écrit la configuration de compilation (`eas.json`) avec numéros de version automatiques | [Expo](https://docs.expo.dev/build-reference/app-versions/) |
| 6 | Toi | App Store Connect > Apps > + | Créer la fiche de l'app (plateforme, nom, langue, bundle ID, référence interne). Tu notes son numéro « Apple ID », que l'agent appelle `ascAppId` | [Apple](https://developer.apple.com/help/app-store-connect/create-an-app-record/add-a-new-app/) |
| 7 | Toi | App Store Connect > Utilisateurs et accès > Intégrations | Demander une seule fois l'accès à l'API d'App Store Connect (une clé qui permet à Expo d'envoyer les builds sans ton mot de passe). Apple valide « au cas par cas » | [Apple](https://developer.apple.com/help/app-store-connect/get-started/app-store-connect-api/) |
| 8 | Toi, au terminal de l'agent | Terminal | La seule séance à deux : `eas credentials`, tu te connectes avec ton identifiant Apple et ta double authentification (le code reçu sur ton téléphone). Expo crée et garde le certificat, le profil de signature et la clé d'équipe | [Expo](https://docs.expo.dev/tutorial/eas/ios-production-build/), [Expo](https://docs.expo.dev/app-signing/apple-developer-program-roles-and-permissions/) |
| 9 | Agent | Terminal | Compile (`eas build --platform ios --profile production`), seul, sans te redemander tes accès | [Expo](https://docs.expo.dev/tutorial/eas/ios-production-build/) |
| 10 | Agent | Terminal | Envoie le build vérifié à Apple (`eas submit ... --id <numéro du build>`) | [Expo](https://docs.expo.dev/submit/testflight/) |
| 11 | Apple | — | Traitement du build : 5 à 10 minutes selon une page d'Expo, 10 à 15 selon une autre, 5 à 30 selon le skill officiel ; Apple t'envoie un e-mail | [Expo](https://docs.expo.dev/submit/testflight/), [Expo](https://docs.expo.dev/submit/ios/) |
| 12 | Toi | App Store Connect > TestFlight | Créer un groupe de test interne et t'y ajouter (option : distribution automatique des builds suivants) | [Apple](https://developer.apple.com/help/app-store-connect/test-a-beta-version/add-internal-testers/) |
| 13 | Toi | iPhone | Installer l'app TestFlight (gratuite), ouvrir l'invitation, installer ton app. Pas d'examen d'Apple pour un test interne | [Apple](https://developer.apple.com/help/app-store-connect/test-a-beta-version/testflight-overview/) |

En pratique, tu fais les étapes 1, 2, 3, 6 et 7 dans une seule session de navigateur. Viens ensuite la séance n° 8 avec l'agent, puis les étapes 12 et 13 sur ton téléphone. Après ça, chaque nouvelle version arrive sur ton iPhone sans toi. Il existe un raccourci officiel (`npx testflight`) qui enchaîne identifiants, compilation et envoi. Le skill d'Expo demande de n'utiliser que sa version épinglée, 1.0.4, après en avoir vérifié l'origine ([Expo](https://docs.expo.dev/submit/testflight/)).

Deux zones grises, honnêtement. D'abord, aucune page officielle ne dit si la connexion Apple avec double authentification fonctionne sans accroc quand le terminal est dans le cloud et que c'est toi qui tapes le code. Ensuite, la validation de l'accès à l'API par Apple n'a pas de délai publié. Si l'étape 8 bloque, l'alternative officielle est un « mot de passe pour app » Apple stocké comme secret ([Expo](https://docs.expo.dev/submit/ios/)).

### Ce que ça coûte, et les limites à connaître

| Poste | Chiffre | Source |
|---|---|---|
| Compte développeur Apple | Déjà payé | Ton fichier de décisions |
| Expo, plan gratuit | 0 $ : 15 compilations iPhone par mois, file d'attente lente (« 90+ minutes » aux heures de pointe), compilation coupée à 45 minutes | [Expo](https://expo.dev/pricing.md) |
| Expo Starter | 19 $ par mois avec 45 $ de crédit ; une compilation iPhone coûte 2 $ (machine moyenne) ou 4 $ (grande) ; file prioritaire ; 60 minutes par mois de simulateur iPhone à distance jusqu'en 2027 | [Expo](https://expo.dev/pricing.md), skill `eas-simulator` |
| Durée d'une compilation | Non publiée par Expo ; 10 à 25 minutes selon des blogs non officiels | [applaunchclub](https://www.applaunchclub.co/blog/eas-build-guide-for-expo-apps) |
| Sentry (alertes de plantage) | Gratuit jusqu'à 5 000 événements par mois | [Expo](https://docs.expo.dev/guides/using-sentry/) |
| Mises à jour à distance (EAS Update) | Gratuites jusqu'à 1 000 utilisateurs actifs par mois | [Expo](https://expo.dev/pricing.md) |

| Limite | Valeur | Source |
|---|---|---|
| Testeurs internes (membres de ton App Store Connect) | 100, sans examen d'Apple | [Apple](https://developer.apple.com/help/app-store-connect/test-a-beta-version/testflight-overview/) |
| Testeurs externes (par e-mail ou lien public) | 10 000 ; le premier build de chaque version passe un examen | [Apple](https://developer.apple.com/help/app-store-connect/test-a-beta-version/testflight-overview/) |
| Durée de vie d'un build TestFlight | 90 jours | [Apple](https://developer.apple.com/help/app-store-connect/test-a-beta-version/testflight-overview/) |
| Certificats de distribution | 3 maximum par compte ; profils de signature valables 12 mois | [Expo](https://docs.expo.dev/app-signing/app-credentials/) |
| Outils Apple exigés | Builds faits avec Xcode 26 / SDK iOS 26 depuis le 28 avril 2026 (Expo s'en charge) | [Apple](https://developer.apple.com/news/upcoming-requirements/) |
| Examen d'Apple (App Store) | 50 % en moins de 24 h, 90 % en moins de 48 h ; plus de 40 % des problèmes non résolus relèvent de la règle 2.1 « app complète » | [Apple](https://developer.apple.com/distribute/app-review/) |

Ma lecture : commence sur le plan gratuit. Passe à 19 $ par mois le jour où l'attente te freine vraiment. C'est une dépense, donc ta décision.

### Tester sur ton iPhone pendant la fabrication

La vraie version de développement passe par plusieurs étapes. Tu enregistres ton iPhone par un lien ou un QR code (`eas device:create`), l'agent compile un « development build » (ta propre version de l'app de test d'Expo, capable d'utiliser n'importe quel module), tu actives le mode développeur d'iOS, puis le code arrive depuis l'ordinateur de l'agent par un tunnel internet ([Expo](https://docs.expo.dev/tutorial/eas/internal-distribution-builds/), [Expo](https://docs.expo.dev/guides/ios-developer-mode/)). Ce tunnel risque d'être bloqué par le réseau de l'environnement cloud ; il faut le tester tôt (déduction de la note, rien d'officiel). Le plan B le plus simple pour toi : des builds TestFlight réguliers, plus des mises à jour à distance pour les petits changements d'écran. Retiens aussi qu'Expo Go (l'app de démonstration d'Expo) ne suffira pas longtemps : dès qu'on touche à Apple Health, aux abonnements ou aux widgets, il faut une version de développement ([Expo](https://docs.expo.dev/develop/development-builds/introduction/)).

Côté versions : Expo SDK 58 est stable (`expo` 58.1.3, React Native 0.88.2), et SDK 59 n'est qu'en préversion depuis le 9 décembre ; on part sur 58 ([npm](https://registry.npmjs.org/-/package/expo/dist-tags)).

### La liste qualité dès le premier jour

| À mettre dès le début | Pourquoi | Source |
|---|---|---|
| Rangement officiel du projet (`src/app` pour les écrans seulement), TypeScript, vérificateur de code (`expo lint`) | Le même ordre que dans ASCENT, et ce que les agents d'Expo connaissent | Skill `expo-project-structure`, [Expo](https://docs.expo.dev/guides/using-eslint/) |
| Numéros de build automatiques côté Expo | Évite « The bundle version must be higher », un refus classique | [Expo](https://docs.expo.dev/build-reference/app-versions/) |
| Déclaration de chiffrement dans la configuration | Sinon chaque compilation s'arrête sur une question, et Apple bloque le build | [Apple](https://developer.apple.com/help/app-store-connect/manage-app-information/overview-of-export-compliance/) |
| Icône 1024×1024 sans transparence | « Invalid large app icon / alpha channel » est un refus courant | [Expo](https://docs.expo.dev/develop/user-interface/splash-screen-and-app-icon/) |
| Phrases d'autorisation (« pourquoi l'app veut ta santé ») écrites en français | Une autorisation mal expliquée peut faire refuser l'app | [Expo](https://docs.expo.dev/guides/permissions/) |
| Déclaration de vie privée (« privacy manifest ») | Obligatoire depuis mai 2024 ; Apple écrit en quelques minutes s'il en manque | [Expo](https://docs.expo.dev/guides/apple-privacy/) |
| Sentry branché sur les vraies versions | Tu sais qu'un plantage a eu lieu avant que quelqu'un l'écrive dans un avis | [Expo](https://docs.expo.dev/guides/using-sentry/) |
| Traductions prêtes (`expo-localization`), français d'abord, anglais ensuite | Les communautés qui t'amèneront tes premiers testeurs parlent anglais | [Expo](https://docs.expo.dev/guides/localization/) |
| Aucun secret dans l'app : seules les valeurs `EXPO_PUBLIC_…` y entrent, et elles sont lisibles par tous | Une clé secrète Supabase dans l'app contourne toute la sécurité | [Expo](https://docs.expo.dev/eas/environment-variables/), [Expo](https://docs.expo.dev/guides/using-supabase/) |

À ajouter **avant la bêta externe**, pas avant ton premier TestFlight interne :
- un compte (Supabase), avec suppression du compte dans l'app : obligatoire dès qu'on crée des comptes ([Apple](https://developer.apple.com/support/offering-account-deletion-in-your-app/)) ;
- « Se connecter avec Apple », si tu proposes une connexion Google ou autre réseau ([règle 4.8](https://developer.apple.com/app-store/review/guidelines/)) ;
- une politique de confidentialité, à mettre dans l'app et sur la fiche ;
- PostHog (mesure d'usage), réglé sur son serveur européen ([PostHog](https://posthog.com/docs/libraries/react-native)) ;
- RevenueCat pour les abonnements. Il faut d'abord que tu signes le contrat « Paid Apps » d'Apple ; RevenueCat ne se teste vraiment que dans une version de développement ([RevenueCat](https://www.revenuecat.com/docs/getting-started/installation/expo), [Apple](https://developer.apple.com/help/app-store-connect/manage-agreements/sign-and-update-agreements/)).

Un détail à trancher plus tard par l'agent : la documentation Supabase d'Expo garde la session dans `expo-sqlite`, alors que le skill d'Expo recommande `expo-secure-store`. Les deux sources officielles se contredisent.

### Réutiliser le moteur d'ASCENT : il se copie tel quel

Le skill officiel d'Expo est net : une app web ne se « convertit » pas, elle migre écran par écran, mais le code pur passe sans changement ([skill `expo-web-to-native`](https://github.com/expo/skills)). J'ai vérifié ton dépôt. `lib/engine` compte 14 fichiers (environ 2 000 lignes), qui n'importent que les uns des autres, sans React, sans navigateur, sans Supabase : la discipline d'ASCENT paie. En revanche, je n'ai trouvé aucun test automatique dans le dépôt. La note recommandait de copier le moteur « avec ses tests » ; il faudra donc que l'agent les écrive au moment de la copie.

| Se copie tel quel | Se réécrit | Remplacé par |
|---|---|---|
| `lib/engine` (XP, niveaux, records, force, génération de run…) | Tous les écrans (`components/`, `app/`) : `div`, Tailwind, Motion n'existent pas dans une app iPhone | Composants React Native + Reanimated (partie 2) |
| L'idée de l'interface `DataSource` | `MockDataSource` (stockage du navigateur) | `expo-sqlite` sur le téléphone |
| Le schéma Supabase prévu dans `PLAN.md` | Les actions serveur de Next.js | Des appels à une adresse d'API |

Le plus simple pour un non-développeur : copier le dossier dans `src/engine/` de la nouvelle app et le garder pur. Un paquet partagé entre les deux projets est plus propre, mais ajoute un risque de configuration sur les compilations d'Expo ([Expo](https://docs.expo.dev/build-reference/limitations/)). Certaines parties du moteur sont propres à ton profil ASCENT (habitudes, saison) : à trier avec l'agent, pas à recopier aveuglément.

---

## 2. Un look premium : les commandes d'Apple pour le cadre, ton style pour les moments forts

### La règle simple

En SDK 58, les briques « natives » d'Apple sont mûres. `@expo/ui` affiche de vrais composants SwiftUI (le système d'écrans d'Apple). Les onglets natifs sont déclarés stables. L'effet verre d'iOS 26 (« Liquid Glass ») et les icônes d'Apple (SF Symbols) sont disponibles ([Expo SDK 58](https://expo.dev/changelog/sdk-58), [Expo](https://docs.expo.dev/versions/latest/sdk/ui/)). D'où la règle : le **cadre** en natif (barre d'onglets, en-têtes, feuilles qui montent du bas, menus, interrupteurs, sélecteurs de poids et de date, réglages), et un **dessin sur mesure** pour les moments de marque (la ligne de saisie d'une série, le minuteur de repos, l'écran de niveau, les anneaux de progression, les courbes, la carte à partager). Le premium vient de la typographie, des espacements et du mouvement sur ces écrans-là ; le cadre natif te donne gratuitement l'impression d'une « vraie app iPhone ».

### La boîte à outils recommandée

| Besoin | Choix | Plan B | État (déc. 2026) |
|---|---|---|---|
| Onglets | Onglets natifs d'Expo Router (`expo-router/native-tabs`), verre automatique sur iOS 26 | Onglets dessinés en JavaScript | Stables depuis SDK 58 ([Expo](https://docs.expo.dev/router/advanced/native-tabs/)) |
| Feuilles du bas | Écran en `formSheet` ou `BottomSheet` de `@expo/ui` | `react-native-true-sheet` 4.2.1 | ([skill expo-ui](https://github.com/expo/skills/blob/main/plugins/expo/skills/expo-ui/SKILL.md)) |
| Interrupteurs, curseurs, menus, dates | `@expo/ui` 58.x | Composants de base | Dans Expo Go ([Expo](https://docs.expo.dev/versions/latest/sdk/ui/)) |
| Icônes | `expo-symbols` (SF Symbols) | `@expo/vector-icons` | ([Expo](https://docs.expo.dev/versions/latest/sdk/symbols/)) |
| Style | Un petit thème maison (un fichier de couleurs, espacements, tailles de texte) | Uniwind 1.14.1 + React Native Reusables (style Tailwind) | ([skill design-system](https://github.com/expo/skills/blob/main/plugins/expo/skills/expo-design-system/SKILL.md)) |
| Animations | Reanimated 4 (la bibliothèque d'animation fluide de React Native) | — | SDK 58 recommande 4.7.1 ([Expo](https://docs.expo.dev/versions/latest/sdk/reanimated/)) |
| Gestes | Gesture Handler 3 | — | ([Expo](https://docs.expo.dev/versions/latest/sdk/gesture-handler/)) |
| Anneaux, dégradés, confettis | `@shopify/react-native-skia` 2.14.0 (dessin sur mesure) + `react-native-fast-confetti` 2.0.2 | react-native-svg + Reanimated | ([Expo](https://docs.expo.dev/versions/latest/sdk/skia/)) |
| Chiffres qui défilent (XP, kilos) | `number-flow-react-native` 0.5.1 | Une roue de chiffres faite maison | Paquet jeune, un seul mainteneur ([npm](https://www.npmjs.com/package/number-flow-react-native)) |
| Moment « level up » | Animation Lottie 7.5.2 + vibration de succès (`expo-haptics`) | Rive (encore avant sa version 1.0) | ([npm](https://www.npmjs.com/package/lottie-react-native)) |
| Courbes de progression | `react-native-gifted-charts` 1.4.83 | `victory-native` 42.x | ([npm](https://www.npmjs.com/package/react-native-gifted-charts)) |
| Listes longues | FlashList 2.3 | Legend List 3.9 | ([Expo](https://docs.expo.dev/versions/latest/sdk/flash-list/)) |
| Clavier pendant la saisie | `react-native-keyboard-controller` | — | ([Expo](https://docs.expo.dev/versions/latest/sdk/keyboard-controller/)) |
| Données | `expo-sqlite` | MMKV (demande une version de développement) | ([Expo](https://docs.expo.dev/versions/latest/sdk/sqlite/)) |
| Carte à partager | `react-native-view-shot` + `expo-sharing` | Capture Skia | ([Expo](https://docs.expo.dev/versions/latest/sdk/captureRef/)) |
| Fin du minuteur de repos | Notification locale (`expo-notifications`) | — | ([Expo](https://docs.expo.dev/versions/latest/sdk/notifications/)) |
| Minuteur sur l'écran verrouillé (plus tard) | `expo-widgets` (Live Activity, l'encart en direct de l'écran verrouillé) | `@bacons/apple-targets` (Swift) | Version de développement obligatoire ([Expo](https://docs.expo.dev/versions/latest/sdk/widgets/)) |
| Paywall (plus tard) | RevenueCat 12.x | Superwall | ([RevenueCat](https://www.revenuecat.com/docs/getting-started/installation/expo)) |

Le thème maison est le choix par défaut des skills officiels d'Expo, donc le chemin le plus naturel pour un agent. Tailwind (Uniwind + Reusables) se défend si tu préfères écrire le style comme sur ton site. Choisir l'un et ne pas mélanger compte plus que le choix lui-même : le skill d'Expo dit « Never introduce a second system beside an existing one » ([skill design-system](https://github.com/expo/skills/blob/main/plugins/expo/skills/expo-design-system/SKILL.md)). À écarter : React Native Paper (look Material de Google, contraire d'un iPhone premium).

### Les pièges à connaître

- **21st.dev et shadcn ne marchent pas dans une app iPhone.** Leurs composants sont du web (HTML + Tailwind + Radix) : « will not compile » dans React Native ([allreactnative.com](https://allreactnative.com/shadcn-react-native/), [21st.dev](https://21st.dev/)). Ils servent de **référence visuelle**, pas de code à coller. La version web peut tourner dans une petite fenêtre web intégrée, mais jamais pour la saisie, le minuteur ou un écran qu'on fait défiler ([skill expo-dom](https://github.com/expo/skills/blob/main/plugins/expo/skills/expo-dom/SKILL.md)).
- **Installer avec `npx expo install`, jamais `npm install`** : la dernière version publiée est souvent en avance sur ce que SDK 58 attend (Reanimated 4.8.1 publié, 4.7.1 attendu).
- **Deux paquets Skia coexistent.** Les mélanger risque des conflits ; `victory-native` 43 et 44 exigent le nouveau ([npm](https://www.npmjs.com/package/victory-native)).
- **NativeWind v5 n'est qu'une version candidate** (5.0.0-rc.2) ([nativewind.dev](https://www.nativewind.dev/v5)).
- **`@gorhom/bottom-sheet` n'a pas bougé depuis mai 2026** et grince avec Reanimated 4.6+ ([GitHub](https://github.com/gorhom/react-native-bottom-sheet/issues/2785)).
- **Un minuteur en JavaScript s'arrête quand l'app passe en arrière-plan** : on enregistre l'heure de fin et on programme une notification ([Expo](https://docs.expo.dev/versions/latest/sdk/background-task/)).
- **Les signes d'une app « faite par une IA »**, selon le skill d'Expo : tout en cartes, des émojis en guise d'icônes, le dégradé violet, le spinner qui clignote ([skill design-system](https://github.com/expo/skills/blob/main/plugins/expo/skills/expo-design-system/SKILL.md)).

Pour apprendre par l'exemple : les démonstrations officielles `expo/examples` (environ 70, une par bibliothèque), et deux trackers de muscu open source faits avec Expo et SQLite, Ischys (licence MIT) et skulpt ([ischys.app](https://ischys.app/open-source-workout-tracker), [GitHub](https://github.com/topics/workout-planner)).

### Décision design : Volt Protocol ou identité « bien-être » ?

Le 8 décembre, je recommandais « Sable & Sauge » (clair, chaud), pensé pour des débutants. Si tu vises les gens comme toi, les preuves bougent. Les leaders du suivi de forme que ce public utilise, WHOOP et Oura, sont sombres (rapport du 8 décembre). Les avis punissent le « childish » et le « corny » (13 avis, surtout Liftoff et Arise), et la note sur la voix des clients conclut qu'un style tactique adulte convient mieux qu'un style cartoon ([Liftoff](https://apps.apple.com/app/id6448081563), [Arise](https://apps.apple.com/app/id6743036247)). Mais deux garde-fous s'ajoutent. WHOOP a attaqué Bevel en justice en 2026 pour copie de son apparence ([Inc.](https://www.inc.com/leila-sheridan/whoop-bevel-lawsuit-ceo-response/91326927)) : pas de sosie de WHOOP (fond sombre + anneau de Recovery aux couleurs WHOOP + cadran de Strain). Et le guide de WHOOP interdit de recolorer sa Recovery, donc jamais de Recovery en volt (partie 3).

| Option | Pour | Contre |
|---|---|---|
| 1. Volt Protocol tel quel | Déjà conçu ; tu l'aimes ; adulte | Uniforme des clones de la niche ; Apple n'accepte une app uniquement sombre que « in rare cases » (rapport du 8 décembre) |
| 2. **Volt adouci** : base charbon doux, volt réservé aux progrès gagnés, chiffres en mono, moins de crochets de coin, vrai mode clair | Garde ton ADN et la règle « le volt est une récompense » ; colle à la cible équipée ; reste conforme à Apple | Moins distinctif qu'un thème clair dans une rangée de fiches sombres |
| 3. « Sable & Sauge » clair | Se distingue tout de suite | Pensé pour un autre public ; tout à redessiner |

Ma recommandation : l'option 2. Fais-la passer par le thème maison (un seul fichier de couleurs), pour que changer d'avis coûte peu. Puis montre les trois mêmes écrans dans deux directions à dix porteurs de WHOOP ou d'Apple Watch avant de figer. Aucune donnée ne prouve qu'un style vend mieux que l'autre dans le fitness : c'est un pari de positionnement.

---

## 3. WHOOP : une porte en lecture seule, avec un règlement serré

### Ce que l'API donne, et ce qu'elle ne donne pas

L'API v2 de WHOOP (lancée le 1er juillet 2025 ; la v1 n'est plus maintenue) est **uniquement en lecture**. Elle fonctionne avec OAuth : l'utilisateur autorise ton app sur la page de WHOOP, sans jamais te donner son mot de passe ([WHOOP](https://developer.whoop.com/docs/api-changelog), [WHOOP](https://developer.whoop.com/docs/developing/oauth)).

| Ton app peut | Ton app ne peut pas |
|---|---|
| Lire la Recovery du jour (0 à 100), la VFC (variabilité de la fréquence cardiaque, en RMSSD), le pouls au repos, l'oxygène, la température de peau, le sommeil, le Strain de la journée, et pour chaque séance le Strain, le pouls et le temps par zone | Écrire une séance, des séries, des répétitions ou des charges dans WHOOP : aucune adresse de l'API ne crée ni ne modifie d'activité |
| Être prévenue par un webhook (un message automatique que WHOOP envoie à ton serveur) quand une séance, une nuit ou une Recovery est créée, modifiée ou supprimée | Lire le pouls en continu : WHOOP le dit, « Continuous heart rate data is not available via the WHOOP API » |
| Recevoir le pouls en direct par Bluetooth (BLE : la connexion sans fil basse consommation), comme une ceinture cardio, puisque le bracelet le diffuse | Récupérer les données « médicales » du WHOOP MG (d'après un concurrent qui cite le support WHOOP) |

Sources : [WHOOP API](https://developer.whoop.com/api), [WHOOP webhooks](https://developer.whoop.com/docs/developing/webhooks/), [WHOOP support développeurs](https://developer.whoop.com/docs/developing/support), [SensAI](https://www.sensai.fit/blog/apps-that-work-with-whoop).

Conséquence directe : la vraie plainte des utilisateurs (« mes séries ne comptent pas dans mon Strain musculaire ») **ne peut pas** être résolue par une app tierce. Tes séries vivront dans ton app ; pour qu'une séance compte dans WHOOP, il faudra aussi la lancer dans WHOOP.

### Comment on s'y branche

1. **Avoir un WHOOP et un abonnement actif** : c'est obligatoire pour être développeur, et ton compte WHOOP sert d'identifiant. L'accès est gratuit pour l'instant, et WHOOP promet de prévenir avant de le rendre payant. Jusqu'à 5 apps par compte ([WHOOP](https://developer.whoop.com/docs/developing/overview), [WHOOP](https://developer.whoop.com/api-terms-of-use/)).
2. **Créer l'app dans le tableau de bord développeur** : elle démarre au palier « Sandbox » (bac à sable), 10 membres WHOOP connectés au maximum, sans rien demander ([WHOOP](https://developer.whoop.com/docs/developing/app-approval)).
3. **Prévoir un petit serveur** (par exemple une fonction Supabase) : la clé secrète de ton app WHOOP « should never be exposed in a client, web, or mobile application ». Ce serveur échange l'autorisation contre des jetons, les renouvelle toutes les heures et reçoit les webhooks ([WHOOP](https://developer.whoop.com/docs/developing/getting-started)).
4. **Afficher clairement la connexion et un bouton pour la couper** : c'est exigé ([WHOOP](https://developer.whoop.com/docs/developing/support)).
5. **Monter les paliers un par un**, sur demande examinée à la main, avec captures d'écran à l'appui : Sandbox 10 → Build 100 → Growth 1 000 → Scale 5 000 → Production illimité. Le passage de Sandbox à Build peut se demander à tout moment ; ensuite, il faut avoir connecté au moins 50 % du palier en cours. Aucun délai d'examen n'est publié. Contacter un salarié de WHOOP en dehors du tableau de bord peut faire désactiver ton app ([WHOOP](https://developer.whoop.com/docs/developing/app-approval)).

Limites techniques : 100 requêtes par minute et 10 000 par jour par défaut ([WHOOP](https://developer.whoop.com/docs/developing/rate-limiting)). Selon l'estimation de la note, cela suffit pour 1 000 à 2 000 utilisateurs actifs par jour, ce qui est très loin de ton problème. Le vrai plafond, ce sont les paliers : atteindre 1 000 utilisateurs WHOOP demande au moins trois examens successifs.

### Ce que les conditions interdisent

Les conditions d'utilisation de l'API sont en vigueur depuis le 6 octobre 2026 ([WHOOP](https://developer.whoop.com/api-terms-of-use/)) ; le guide de marque est un PDF sans date ([WHOOP](https://developer.whoop.com/assets/files/WHOOP%20-%20Brand%20&%20Design%20Guidelines-bdea3554e94b4ea09e68695b1e8dc8e7.pdf)).

| Interdit (ou soumis à accord écrit) | Ce que ça veut dire pour toi |
|---|---|
| Utiliser le nom, le logo ou la marque WHOOP ; suggérer un partenariat | Pas de « WHOOP » dans le nom de l'app, l'icône, les captures ou les pubs. Seule phrase permise : dire que l'app « utilise les API WHOOP » |
| Toute déclaration publique, communiqué ou annonce qui cite WHOOP ou l'API | Un TikTok « l'app que WHOOP aurait dû faire » demande l'accord écrit de WHOOP si ton app utilise l'API |
| Les données WHOOP dans une publicité | Pas de capture avec ta Recovery dans une pub |
| Copies permanentes, au-delà de ce que permet l'en-tête de cache | Un historique « ta Recovery sur 12 semaines » stocké chez toi pose problème ; la prudence est de stocker tes propres données dérivées et de relire WHOOP au besoin |
| Créer, tester, entraîner ou améliorer une IA avec les données WHOOP | Formulation très large : un coach IA qui lit ta Recovery est une question pour l'avocat |
| Utiliser l'API « to compete, directly or indirectly, with WHOOP … in any manner » | Clause floue alors que WHOOP a son propre Strength Trainer : question pour l'avocat |
| Fonctions de dispositif médical, conseils médicaux | Aucun conseil santé déguisé |
| Montrer les données d'un utilisateur à d'autres sans son accord explicite | Classements et défis entre amis : accord explicite obligatoire |
| Renommer ou recolorer les scores WHOOP, contredire le coaching WHOOP | La Recovery reste « Recovery », dans les couleurs WHOOP (vert #16EC06, jaune #FFDE00, rouge #FF0026) ; pas de quête « donne tout » un jour rouge |
| — et WHOOP peut couper l'accès « for any reason and at any time » | Ton app ne doit jamais dépendre de WHOOP pour fonctionner |

Ce qui est permis et même encouragé par le guide : « Recommended Workout — 34% Recovery », « Recommendations based on your WHOOP Recovery », et la mention « Data by / Imported from / Powered by ». Tu peux faire payer **tes** fonctions, pas l'accès aux données WHOOP ([WHOOP](https://developer.whoop.com/api-terms-of-use/)).

**Un avocat doit lire ces conditions avant que tu fasses payer quoi que ce soit lié à WHOOP**, en particulier les clauses « compete », « permanent copies », IA et publicité. Je n'ai trouvé aucun cas public d'app coupée pour concurrence ; le procès contre Bevel n'est pas une affaire d'API.

### Apple Health, la voie libre (mais incomplète)

| | API WHOOP | Apple Health (HealthKit, la base santé de l'iPhone) |
|---|---|---|
| Recovery WHOOP, VFC WHOOP, Strain | Oui | **Non** : WHOOP n'exporte ni sa VFC, ni sa Recovery, ni son Strain |
| Sommeil, pouls au repos, séances, fréquence respiratoire, oxygène, pas (si activés) | Oui | Oui, écrits par WHOOP |
| Contrat WHOOP à respecter | Oui | Non (mais règles Apple et droit des marques) |
| Limite d'utilisateurs | 10, puis paliers | Aucune |
| Autres appareils (Apple Watch, Garmin, Oura) | Non | Oui, chacun selon ce qu'il écrit |
| Technique | Serveur obligatoire | Module `@kingstinct/react-native-healthkit` (v16.2.0, octobre 2026) ; version de développement obligatoire |
| Règle Apple 5.1.3 | — | Jamais pour la pub ni la revente ; pas de données de santé dans iCloud |

Sources : [SensAI citant le support WHOOP](https://www.sensai.fit/blog/apps-that-work-with-whoop) (SensAI est un concurrent : source secondaire, la page WHOOP n'a pas pu être lue directement), [kingstinct](https://github.com/kingstinct/react-native-healthkit), [Apple](https://developer.apple.com/app-store/review/guidelines/).

Avec Apple Health seul, ton app peut calculer **sa propre** forme du jour à partir du sommeil et du pouls au repos. Ce chiffre ne collera pas à la Recovery WHOOP que tu vois chaque matin, d'où le risque d'avoir deux « formes » qui se contredisent. Il doit donc porter un autre nom que « Recovery ». Les agrégateurs, des services qui branchent tous les bracelets d'un coup (Terra, Junction, ROOK, Spike), coûtent de 300 à 499 $ par mois sans offre gratuite en production : pas pour la première année ([Terra](https://tryterra.co/pricing), [Junction](https://www.junction.com/pricing)).

### MotionTrace en février 2027 : l'argument « WHOOP suit mal la muscu » s'use

Le 1er décembre 2026, WHOOP a annoncé pour février MotionTrace. Le bracelet reconnaîtra plus de 200 exercices et comptera seul séries et répétitions, avec modèles de séance, séances libres, supersets et historique ([r/whoop, post officiel](https://www.reddit.com/r/whoop/comments/1ya7mp7/coming_next_strength_trainer_updates_january/)). La technologie vient du rachat de Motra ([TechCrunch](https://techcrunch.com/2026/12/01/whoops-fitness-bands-can-now-detect-strength-exercises-automatically/)), et l'annonce du PDG a fait 504 616 vues ([X](https://x.com/willahmed/status/2127810843093926274)). En 2026, WHOOP avait déjà ajouté des séances construites par son IA, l'import d'un programme en photo, les tendances et records par exercice, et l'import des séries depuis Strava. Ce que WHOOP n'a **pas** annoncé : des programmes sur plusieurs semaines avec progression des charges, et un vrai jeu au-delà des badges et du défi de janvier. C'est là que reste ta place. Bâtir ton message sur « WHOOP est nul en muscu » serait bâtir sur du sable.

---

## 4. Ce que disent vraiment les gens équipés d'un bracelet ou d'une montre

### Le besoin n° 1, c'est de noter vite, pas de jouer

Sur r/whoop, l'échantillon de la note compte environ 38 posts de 2026 consacrés à la muscu (indicatif, pas une mesure). Leurs thèmes :
- Strength Trainer lent ou buggé : 9 posts ;
- saisie série par série, ou double saisie avec une autre app : 9 ;
- pas d'import depuis Hevy ou Fitbod : 6 ;
- Strain jugé faux en muscu : 6 ;
- pas de progression ni de programme : 5 ;
- **satisfaits : 8** ([r/whoop](https://www.reddit.com/r/whoop/comments/1xhjczg/strength_trainer_desperately_needs_improvement/)).

Les plus gros posts plafonnent entre 43 et 78 votes, face à plus de 3 millions de membres actifs ([WHOOP](https://www.whoop.com/gb/en/thelocker/whoop-year-in-review-2026)). C'est une minorité bruyante, et sa solution courante ne coûte rien : « Hevy + coller ses séries dans l'IA de WHOOP » (post à 70 votes) ([r/whoop](https://www.reddit.com/r/whoop/comments/1rn1r17/psa_for_those_who_use_hevy/)). **La note n'a trouvé presque aucune demande de jeu par-dessus WHOOP.** Ton idée de jeu est donc un pari, pas une demande mesurée.

Le classement des besoins sur 9 713 avis App Store depuis 2025 confirme l'ordre. Ce sont des comptages par mots-clés : l'ordre est plus fiable que les chiffres.

| # | Besoin | Avis (env.) | Exemple |
|---|---|---|---|
| 1 | Une saisie depuis la montre qui marche, pouls compris | 178 | « I hate carrying my phone around in the gym » ([Fitbod](https://apps.apple.com/app/id1041517543)) |
| 2 | Garmin et autres bracelets | 98 | « Need Garmin Integration NOW » ([Strong](https://apps.apple.com/app/id464254577)) |
| 3 | Cibles pour la séance suivante, progression des charges | 88 | « set targets for the next workout … while your memory is still fresh » ([Strong](https://apps.apple.com/app/id464254577)) |
| 4 | La muscu comptée dans la charge et la récup (pas seulement le pouls) | 25 | « it can't calculate weight lifting load » ([Athlytic](https://apps.apple.com/app/id1543571755)) |
| 5 | Une récup qui module au lieu d'interdire | 19 (minimum) | « It never wants you to train full intensity » ([Bevel](https://apps.apple.com/app/id6456176249)) |
| 6 | Séries qui pardonnent (repos, vacances, blessure, jamais payant) | 21 | ([Cal AI](https://apps.apple.com/app/id6480417616)) |
| 7 | Effort ressenti par série, sans clics en plus | 17 | Nouvelle saisie du RPE chez Hevy : « une usine à gaz : 3 actions supplémentaires par série » ([Hevy](https://apps.apple.com/app/id1458862350)) |
| 8 | Modes décharge, vacances, blessure | 16 | ([Fitbod](https://apps.apple.com/app/id1041517543)) |
| 9 | Récupération par groupe musculaire | 2 avis, mais parmi les demandes les plus votées sur Reddit (29, 18, 38) | ([r/Hevy](https://www.reddit.com/r/Hevy/comments/1xg9ivd/)) |
| 10 | Expliquer le score et dire quoi faire aujourd'hui | Fort sur Reddit | ([r/FitnessTrackers](https://www.reddit.com/r/FitnessTrackers/comments/1wd7myv/)) |

Dans les apps de saisie, « WHOOP » n'apparaît qu'une fois sur 11 365 avis, mais de façon explicite : « my biggest wish is that it would sink too my WHOOP » ([Fitbod](https://apps.apple.com/app/id1041517543)). Le pouls en direct par Bluetooth, qui marche avec un WHOOP, a fait 264 votes quand Hevy l'a ajouté ([r/Hevy](https://www.reddit.com/r/Hevy/comments/1y09s39/)). Les avis des apps de saisie aiment la même chose : la vitesse, les chiffres de la dernière fois à l'écran, le téléphone laissé au casier, les progrès visibles et un prix honnête.

### Ils ne changent pas leur séance sur un seul chiffre

C'est le constat le plus utile pour ta « forme du jour ». Les porteurs de montre ajustent le **volume**, pas la décision de s'entraîner, et réagissent à une tendance de plusieurs jours :
- « A single green/red morning number alone almost never cancels a session » ([r/AppleWatch](https://www.reddit.com/r/AppleWatch/comments/1w78byx/)) ;
- « Your watch is a witness. Not a judge. » ([r/AppleWatchFitness](https://www.reddit.com/r/AppleWatchFitness/comments/1x47tvi/)).

À l'inverse, les apps qui disent toujours « repos » se font descendre :
- « I'd never workout if I listened to it! » ([r/FitbitAir](https://www.reddit.com/r/FitbitAir/comments/1y50nyg/)) ;
- « mentally draining to wake up to a yellow ring every morning » ([r/bevelhealth](https://www.reddit.com/r/bevelhealth/comments/1ryqgms/)).

Ta règle de produit : un jour bas = moins de séries, une première série lourde plus légère, ou une quête de mobilité ; plusieurs jours bas = séance allégée ; et tu peux toujours passer outre.

### Le jeu : oui s'il pardonne, non s'il punit ou infantilise

| Ce qui marche | Ce qui fait fuir |
|---|---|
| XP gagnée sur de vrais progrès (records, volume, régularité, sommeil, pas) : « XP and streaks get people through the first few weeks. After that … progress they can feel outside the app » ([r/gamification](https://www.reddit.com/r/gamification/comments/1xvex5o/)) | « stop being lazy … Have you ever heard of a deload ? » (Liftoff, 1★) ([App Store](https://apps.apple.com/app/id6448081563)) |
| Les jours de repos qui rapportent : « Rest is part of the plan. See you tomorrow! » (Gentler Streak) ([App Store](https://apps.apple.com/app/id1576857102)) | Payer pour récupérer sa série : « I lost my 395-day streak. The app immediately asked for $10 » ([Cal AI](https://apps.apple.com/app/id6480417616)) |
| Un ton adulte : « gamifies weight-lifting without making it corny » ([Arise](https://apps.apple.com/app/id6743036247)) | Des quêtes « urgentes » à 3 h du matin ([Leveling](https://apps.apple.com/app/id6624294081)) |
| Des quêtes de vie les jours de repos (étirements, lecture, méditation, pas, eau), demandées dans les apps RPG ([Arise](https://apps.apple.com/app/id6743036247)) | Le « trop de jeu » chez ceux qui veulent juste noter : « some of us don't like the social/gamification stuff » ([StrengthLog](https://apps.apple.com/app/id1434229662)) |

Un repère déclaré, non audité : l'app RPG Ascend (5 000 utilisateurs) dit que 24 % des inscrits terminent une première vraie séance et que 25,9 % reviennent en semaine 4 sur iOS ([r/gamification](https://www.reddit.com/r/gamification/comments/1v2xfkm/)).

### Les francophones

Hevy est l'app par défaut sur r/FitnessFrance, souvent à côté d'un « gros fichier excel » ([r/FitnessFrance](https://www.reddit.com/r/FitnessFrance/comments/1rjm5gn/)). Les Français louent le côté « ludique » et simple plus qu'un vrai RPG. Ils punissent les apps non traduites (32 avis depuis 2025), trouvent Bevel « trop cher » à 99 € par an, citent WHOOP comme repère à « 300e l'année » et apprécient les licences à vie ([Athlytic](https://apps.apple.com/app/id1543571755), [Bevel](https://apps.apple.com/app/id6456176249), [Gentler Streak](https://apps.apple.com/app/id1576857102)). La note n'a trouvé aucune communauté francophone WHOOP ou Apple Watch de taille utile.

### Pour qui : les preuves pour « les gens comme toi »

| Pour viser les porteurs de WHOOP ou de montre | Contre, ou ce qui tempère |
|---|---|
| Une douleur répétée en 2026 sur la saisie muscu et l'intégration (partie 4) | WHOOP comble ce trou en février 2027 avec MotionTrace |
| Une grosse base : plus de 3 millions de membres WHOOP actifs ; la muscu fait 28,52 % des séances enregistrées en 2025, l'haltérophilie est l'activité qui croît le plus (+122 %) ([WHOOP](https://www.whoop.com/thelocker/whoop-year-in-review-2025)) | La France est une petite part : aucun chiffre public ; seul indice, 4 688 notes sur l'App Store français contre 102 180 aux US ([App Store](https://apps.apple.com/fr/app/id933944389)) |
| Des communautés d'appareils joignables, là où les apps comparables ont trouvé leurs premiers utilisateurs (partie 5) | Ces communautés sont anglophones et méfiantes envers les apps « vibe-codées » |
| Tu es toi-même l'utilisateur : tu sauras si c'est bon, et tu peux montrer tes propres données | Créneau encombré : au moins 9 lancements indépendants « s'adapte à ta récup » en 2026, la plupart avec peu d'écho ([exemple](https://www.reddit.com/r/SideProject/comments/1wdujej/)) |
| Aucune app trouvée ne combine Recovery WHOOP + adaptation de la séance + progression façon jeu | Le besoin de masse est « ma montre doit marcher », donc une app Apple Watch, qui demande du Swift natif : pas pour la v1 |

Ma recommandation : vise les pratiquants de salle qui portent un bracelet ou une montre, sans dépendre d'une marque. WHOOP est le premier cercle de bêta, Apple Watch et Garmin passent par Apple Health. L'app est en français et en anglais dès le départ, parce que tes premiers testeurs seront sur des forums anglophones. Les débutants du rapport du 8 décembre restent une piste valable, mais ce n'est pas l'app que tu veux utiliser.

### Prix : ce que ces notes ajoutent

Ces notes n'ont pas testé de prix. Elles ajoutent trois signaux :
- les francophones trouvent 99 € par an trop cher ;
- les porteurs de WHOOP paient déjà un abonnement et râlent contre la double facture ;
- les options « payer une fois » reviennent souvent : Hevy propose une licence à vie à 74,99 $, Strong de 79,99 à 99,99 $ ([Hevy](https://apps.apple.com/us/app/id1458862350), [Strong](https://apps.apple.com/us/app/id464254577)), et des apps indépendantes se lancent avec « Pay once » ([r/AppleWatchApps](https://www.reddit.com/r/AppleWatchApps/comments/1yh1jqg/)).

Sur Reddit, ce qui passe, c'est un cœur gratuit et un essai « sans carte » ([r/SideProject](https://www.reddit.com/r/SideProject/comments/1yh8qvn/)). La recommandation du 8 décembre (39,99 € par an, 9,99 € par mois, pas de formule à la semaine) reste un bon point de départ. J'y ajouterais l'idée d'une **option à vie**, dont le prix reste à fixer (aucune source ne le donne pour ton cas). Rien de tout ça n'est nécessaire pour TestFlight.

---

## 5. Distribution : de zéro à 1 000 utilisateurs

### Avant que l'app existe

| Méthode | Force de la preuve | Source |
|---|---|---|
| Parler aux porteurs d'appareils dans leurs communautés, et leur demander ce qu'ils font aujourd'hui (pas ce qu'ils feraient) | Le chemin documenté de Livity (app de récup Apple Watch/Garmin), dont les premiers payants venaient de Reddit ; Livity affiche aujourd'hui 110 371 $ de revenu mensuel (déclaré via un outil relié à RevenueCat, relayé par un tiers) | [X](https://x.com/lingships/status/2129946539137040871), [Untold Startups](https://untoldstartups.com/stories/livity-martynas-reddit-recovery-coach-apple-watch-garmin) |
| Un post qui montre un vrai palier d'entraînement avec la récompense de l'app à côté | Arrow : 200 vidéos sans effet, puis un classement des paliers de salle avec le succès dans l'app à 150 000 vues, et la liste d'attente passe à 5 200 en une nuit (déclaré) | [X](https://x.com/_andrewmonreal/status/2093093992770711934) |
| Liste d'attente gratuite | Faible : entre 0,5 % et 12 % de conversion selon les cas, chiffres de vendeurs sans méthode ; utile seulement comme liste d'invitations TestFlight | [RevenueCat](https://www.revenuecat.com/blog/growth/customer-validation-subscription-app), [Stormy.ai](https://stormy.ai/blog/why-app-waitlists-are-useless-app-validation-framework) |
| Prévente payante ou offre fondateur | La plus forte en théorie (RevenueCat) ; aucun exemple trouvé pour une app de bracelet | [RevenueCat](https://www.revenuecat.com/blog/growth/customer-validation-subscription-app) |
| Vidéo quotidienne « je construis mon app » sans audience | Échec documenté : 26 jours de vidéos, 6 abonnés, alors qu'un seul post dans un subreddit de niche a fait plus d'installations en un jour (déclaré) | [r/SideProject](https://www.reddit.com/r/SideProject/comments/1w4pgim/) |
| Coder sans montrer | COUNT : 7 utilisateurs après 5 mois, « I never did the uncomfortable part, which is asking strangers to try it » (déclaré) | [r/SideProject](https://www.reddit.com/r/SideProject/comments/1w7y8c1/) |

### Les règles des communautés (relevées le 12 décembre 2026)

| Communauté | Taille | Règle d'autopromotion |
|---|---|---|
| r/whoop | 169 165 membres | Posts « j'ai codé une app WHOOP » **uniquement le samedi (heure UTC)** avec l'étiquette « Vibe Code Saturday » ; codes promo et parrainage interdits ; ambiance hostile aux promos « vibe-codées » (post à 91 votes) ([r/whoop](https://www.reddit.com/r/whoop/comments/1yeic1o/new_rule_i_vibe_coded_an_app_only_allowed_on/), [r/whoop](https://www.reddit.com/r/whoop/comments/1ycsymn/i_built_an_app_posts/)) |
| r/AppleWatch | 1 087 395 | Autopromo des développeurs le samedi (heure du Pacifique), avec étiquette, et des conditions de karma et de participation |
| r/AppleWatchFitness | 105 356 | « Promotions are completely forbidden » (appliqué de façon inégale) |
| r/GYM | 296 777 actifs par semaine | Interdit |
| r/QuantifiedSelf | 29 938 | Seulement dans le fil du lundi, ou étiquette [Ad] avec une vraie analyse de données ; 10 % maximum de contributions promotionnelles |
| r/musculation | 629 | Inactif |

Ce qui passe, d'après les lancements documentés de 2026 (déclarés par leurs auteurs) :
- l'histoire personnelle avec l'appareil, le développeur qui se présente une seule fois en tête ;
- un cœur gratuit, une question posée aux lecteurs, et une réponse à chaque commentaire ;
- le cas Form : « first 100 users in two weeks … every one of them came from Reddit », avec un texte réécrit pour chaque subreddit ([r/SideProject](https://www.reddit.com/r/SideProject/comments/1yh8qvn/)) ;
- le cas Dwar sur r/whoop : un samedi, « I'm not affiliated with WHOOP », et un lien App Store marqué `ct=reddit` ([r/whoop](https://www.reddit.com/r/whoop/comments/1ye9ct6/)).

Ce qui se fait supprimer ou moquer : les listes de fonctions, les liens dans le texte, le même texte collé partout, le ton « écrit par une IA », le karma trop faible. Le karma se construit en participant pour de vrai, des semaines avant.

### La bêta TestFlight

- **Recrute dans les mêmes communautés**, avec le lien public TestFlight, qui se filtre par appareil et version d'iOS ([Apple](https://developer.apple.com/testflight/)). Le premier build externe passe un examen. Une personne a attendu 16 jours (un seul témoignage), donc envoie-le tôt ([r/appledevelopers](https://www.reddit.com/r/appledevelopers/comments/1yb587x/)). Pour le grand public, rejoindre TestFlight reste « very difficult/confusing », selon Arrow (déclaré).
- **WHOOP limite la bêta** : 10 testeurs connectés à WHOOP tant que le palier Build n'est pas accordé. Demande-le tôt.
- **Ce que tu mesures** (proposition de la note, pas une norme) :
  - plus de 99,9 % de sessions sans plantage : la médiane du marché est à 99,95 % (télémétrie d'un vendeur), et les apps sous 99,9 % finissent plus souvent sous 3 étoiles ([Luciq](https://www.luciq.ai/mobile-app-stability-outlook-2025)) ;
  - la part des testeurs qui finissent une première séance dans les 24 heures ;
  - le retour à J+1 et J+7 ;
  - le taux de connexions Apple Health ou WHOOP réussies ;
  - les trois frictions les plus citées.
- **Écris personnellement à chaque testeur**, comme Splyt, qui a fait de Reddit sa première source ([r/SideProject](https://www.reddit.com/r/SideProject/comments/1xuwvv5/)).
- **Les avis** : la demande de note native ne fait rien dans TestFlight, et Apple la limite à 3 fois par an et par personne. Tu l'appelles après une séance terminée, jamais sur un bouton. Toute récompense liée à une note peut te faire exclure du programme développeur ([Apple](https://developer.apple.com/documentation/storekit/requestreviewaction), [Apple](https://developer.apple.com/app-store/review/guidelines/)). Un piège vécu : Livity a distribué 222 codes d'un an gratuit et récolté huit avis à 1 étoile de gens qui avaient raté l'offre (relayé par un tiers).
- **Chaque mise à jour passe d'abord par TestFlight**, puis sort par étapes. Splyt a publié une mise à jour qui plantait au lancement, et Livity a cassé le score de sommeil de tout le monde (déclarés).

### La fiche App Store

| Élément | Règle d'Apple |
|---|---|
| Nom / sous-titre | 30 caractères chacun |
| Mots-clés | 100 octets, sans nom d'autre app ni d'autre société |
| Texte promotionnel | 170 caractères, modifiable sans examen |
| Captures | Jusqu'à 10 par taille ; au moins une au format iPhone à Dynamic Island moyen |
| Vidéos d'aperçu | 3 maximum |
| Pages produit personnalisées (CPP : des variantes de ta fiche pour un public précis) | Jusqu'à 70, qui peuvent avoir leurs propres mots-clés ; Apple annonce +2,5 points de conversion en moyenne, contre 1,6 % sur une fiche par défaut |
| Marques des autres | Pas de « WHOOP » ni d'« Apple Watch » dans le nom ou l'icône sans accord (règle 4.1c) |

Sources : [Apple](https://developer.apple.com/help/app-store-connect/reference/app-information/platform-version-information), [Apple](https://developer.apple.com/help/app-store-connect/reference/app-information/screenshot-specifications), [Apple CPP](https://developer.apple.com/app-store/custom-product-pages/), [Apple](https://developer.apple.com/app-store/review/guidelines/).

Publie en français (France), en anglais (Royaume-Uni, que l'App Store français accepte comme seconde langue) et en anglais (US). Les vendeurs d'outils de référencement disent que la seconde langue compte pour la recherche ; Apple ne le documente pas ([Appfigures](https://appfigures.com/resources/aso/extend-keyword-list)). Prévois deux pages personnalisées, une « Apple Watch » et une « WHOOP », reliées aux posts correspondants. Juge un changement de fiche après 3 à 4 semaines, pas avant (chiffre vendeur) ([AppTweak](https://www.apptweak.com/en/aso-blog/measuring-the-effects-of-app-updates-on-keyword-visibility)).

### Le lancement

- **Pas de « grand lancement » unique** : plutôt une série de petits relancements à chaque mise à jour importante ([RevenueCat](https://www.revenuecat.com/blog/growth/how-to-launch-your-app/)).
- **Demande à être mis en avant par Apple** (« Featuring Nomination » dans App Store Connect), au moins deux semaines avant, idéalement jusqu'à trois mois. Toutes les apps sont éligibles, même neuves ([Apple](https://developer.apple.com/app-store/getting-featured/)).
- **Un défi de 4 semaines comme « événement intégré »** (in-app event), avec un badge « Challenge » visible dans la recherche, dès que tu as des utilisateurs ([Apple](https://developer.apple.com/app-store/in-app-events/)).
- **Pas de publicité Apple pour commencer.** En Santé et Forme, un vendeur mesure une installation à 3,77 $ aux US et 1,78 $ en France (médiane 2025, toutes catégories pour la France) ([AppTweak](https://www.apptweak.com/en/aso-blog/apple-ads-benchmarks)). Avec 2,9 % de téléchargeurs qui paient, un client payant coûterait environ 130 $ aux US et 61 $ en France (estimation). C'est plus que ce que rapporte un abonnement annuel à 39,99 € la première année.
- **Product Hunt et Hacker News** : aucune preuve utile pour une app de sport grand public.
- **Le lancement lui-même** : un subreddit par jour, chacun le jour où il l'autorise.

### Mesurer et décider

App Store Connect sépare déjà tes téléchargements par source : recherche, navigation dans le Store, autre app, site web. Les « liens de campagne » (un lien App Store avec une étiquette `ct=` par canal) attribuent un premier téléchargement fait dans les 24 heures. Ils ne se créent qu'une fois que l'app a des données, et n'affichent un chiffre qu'à partir de 5 ([Apple](https://developer.apple.com/help/app-store-connect-analytics/acquisition/campaign-links/)). La question « comment as-tu connu l'app ? » donne du contexte, pas une preuve ([RevenueCat](https://www.revenuecat.com/blog/growth/how-did-you-hear-about-us-surveys)).

| Chiffre de la semaine | Repère (approximatif) |
|---|---|
| Conversion de la fiche (vues → téléchargements), par source | 1,6 % en moyenne sur une fiche par défaut (Apple) |
| Téléchargements par source et par lien de campagne | — |
| Activation : nouveaux qui finissent une séance en 24 h | Pas de repère : fixe le tien en bêta |
| Retour à J+1 et J+7 | Environ 20 à 27 % et 8 % en Santé et Forme (agrégateurs) ([Adjust](https://www.adjust.com/blog/what-makes-a-good-retention-rate/)) |
| Installation → essai, essai → payant | 10,9 % et 35 % (rapport du 8 décembre) |
| Nouveaux abonnés payants et remboursements | — |
| Sessions sans plantage | Au moins 99,9 % |
| Notes et avis à 1–3 étoiles sans réponse | Zéro sans réponse |
| Membres WHOOP connectés / limite du palier | — |

Aucune source sérieuse ne donne de seuil d'arrêt chiffré. Voici donc une proposition, à écrire **avant** le lancement :
- **à 30 jours** : au moins un canal qui amène des installations traçables, un retour à J+7 proche de 8 %, au moins 99,9 % sans plantage. Si le canal manque, change de message, pas de produit ; si la rétention manque, répare l'activation avant toute promo ;
- **à 60 jours** : des taux d'essai et de paiement proches des repères, et des courbes de rétention qui se stabilisent au lieu de tomber à zéro ;
- **à 90 jours** : une source régulière chaque semaine et des abonnés qui augmentent ; sinon, tu changes de public ou tu arrêtes.

---

## 6. La version 1 pour TestFlight

| | Fonction | Preuve |
|---|---|---|
| **Construire** | Créer et modifier tes séances (modèles, exercices, ordre) | Ta décision ; les loggers sont jugés sur la personnalisation (rapport du 8 décembre : 11 % des avis négatifs) |
| **Construire** | Saisie d'une série en un tap, chiffres de la dernière fois déjà remplis, cible de la prochaine fois proposée à la fin | Besoins n° 3 et « love drivers » ([Strong](https://apps.apple.com/app/id464254577), [Liftoff](https://apps.apple.com/app/id6448081563)) |
| **Construire** | Effort ressenti par série en option, sans clic supplémentaire | « 3 actions supplémentaires par série » chez Hevy ([Hevy](https://apps.apple.com/app/id1458862350)) |
| **Construire** | Records et courbe par exercice | La mise à jour PR de WHOOP saluée (53 votes) ([r/whoop](https://www.reddit.com/r/whoop/comments/1tjgr1u/strength_trainer_update/)) |
| **Construire** | Forme du jour = ton ressenti en deux taps, qui **module** (moins de séries, première série plus légère, quête mobilité) et que tu peux ignorer ; tendance sur plusieurs jours | Comportement réel des porteurs de montre ; rejet des coachs « toujours repos » ([r/AppleWatch](https://www.reddit.com/r/AppleWatch/comments/1w78byx/), [Bevel](https://apps.apple.com/app/id6456176249)) |
| **Construire** | Charge de muscu calculée depuis tes séries (séries × répétitions × poids) | Ce que les apps « au pouls » ratent ([Athlytic](https://apps.apple.com/app/id1543571755)) |
| **Construire** | Le jeu, à partir du moteur d'ASCENT : XP sur de vrais progrès ; quêtes de récup les jours de repos ; gel de série vacances/blessure, jamais payant ; aucun message culpabilisant, aucune quête la nuit | Partie 4 |
| **Construire** | Minuteur de repos avec notification locale de fin | Le JavaScript s'arrête en arrière-plan ([Expo](https://docs.expo.dev/versions/latest/sdk/background-task/)) |
| **Construire** | Données sur le téléphone (`expo-sqlite`), sans compte | Le plus simple pour un test interne ; aucune obligation Apple de suppression de compte sans compte |
| **Construire** | Français d'abord, textes prêts pour l'anglais ; Sentry ; liste qualité de la partie 1 | Partie 1 |
| Pas maintenant (v1.1) | Lecture d'Apple Health (sommeil, pouls au repos, VFC de l'Apple Watch) pour enrichir la forme du jour | Couvre WHOOP, Apple Watch et Garmin sans contrat ; version de développement et règle 5.1.3 |
| Pas maintenant (v1.2) | Connexion WHOOP (Recovery du matin), en bac à sable avec 10 testeurs | Petit serveur obligatoire ; conditions à faire lire ; MotionTrace arrive |
| Pas maintenant | Comptes, abonnement, paywall | Nécessaires avant la bêta publique, pas pour toi seul |
| Plus tard | Pouls en direct par Bluetooth | Demande prouvée (264 votes chez Hevy) ; bibliothèque Bluetooth non étudiée dans ces notes |
| Plus tard | Carte de récupération par muscle | Très votée sur Reddit, jugée « gimmicky » par d'autres ([r/strongapp](https://www.reddit.com/r/strongapp/comments/1v4eg7s/)) |
| Plus tard | App Apple Watch, minuteur sur l'écran verrouillé | Besoin de masse n° 1, mais code natif et version de développement |
| Pas en v1 | Coach IA | Contre-réaction à l'IA de Hevy ; clause IA de WHOOP |
| Non | Détection automatique des répétitions | WHOOP le livre en février 2027 |
| Non | Garmin en direct, agrégateurs | Programme réservé aux entreprises ; 300 à 499 $ par mois |
| Non | Classements entre inconnus | Accord explicite exigé pour les données WHOOP ; préférence pour la progression personnelle (rapport du 8 décembre) |

---

## Conclusion

Ce que cette recherche change vraiment : le risque n'est plus technique. Fabriquer et mettre l'app sur ton iPhone est balisé et coûte presque rien. Le risque est de bâtir ta valeur sur un fournisseur qui peut te couper, te limiter à 10 utilisateurs, t'interdire de le nommer, et qui comble dès février le trou exact sur lequel tu comptais t'appuyer. La parade n'est pas de renoncer à WHOOP. C'est d'inverser l'ordre : ton app doit être excellente **sans** WHOOP (une saisie plus rapide que Hevy, une forme du jour qui ajuste sans interdire, un jeu qui récompense aussi le repos), puis WHOOP devient un bonus qu'on branche, pas une fondation.

Deuxième enseignement : le jeu n'est demandé par personne dans cette niche, mais personne ne le fait bien non plus. Les apps « récup » sermonnent, les apps RPG infantilisent, et WHOOP s'arrête aux badges. Un jeu adulte, branché sur de vrais progrès et indulgent avec le repos, est ta différence possible. C'est aussi ton hypothèse la moins prouvée, donc celle à tester en premier sur toi-même, puis sur dix porteurs de bracelet.

## Ce que tu fais maintenant, dans l'ordre

1. **Valide le tableau de la v1** (ou corrige-le) et tranche la cible. Note les deux, datés avec la raison, dans `docs/decisions.md`.
2. **App Store Connect, une seule session de navigateur** : accepte le dernier contrat (Business), déclare ton statut de professionnel européen, réponds au classement par âge.
3. **Crée ton compte Expo** et un jeton d'accès. Range-le dans les secrets de l'environnement de l'agent, jamais dans le chat.
4. **Choisis un nom provisoire** et laisse l'agent proposer l'identifiant de l'app (`com.tasociete.nom`). Ni « WHOOP » ni « Watch » dans le nom.
5. **L'agent crée le projet** sur Expo SDK 58, copie `lib/engine` dans `src/engine/`, écrit les tests du moteur, pose le thème maison et la liste qualité.
6. **Crée la fiche de l'app** dans App Store Connect et donne à l'agent son numéro « Apple ID ».
7. **Demande l'accès à l'API d'App Store Connect** (Utilisateurs et accès > Intégrations).
8. **Séance à deux** : tu tapes toi-même ton identifiant Apple et ta double authentification pendant `eas credentials`.
9. **L'agent compile et envoie le premier build** ; tu crées le groupe TestFlight interne et tu installes l'app sur ton iPhone.
10. **Utilise-la toi-même pendant deux semaines** et note chaque friction.
11. **En parallèle, rejoins les communautés** (r/whoop, r/AppleWatch, r/AppleWatchApps, r/QuantifiedSelf) et participe pour de vrai : pas de promo. Fais 10 conversations avec des porteurs de WHOOP ou d'Apple Watch qui font de la muscu, sur ce qu'ils notent aujourd'hui et ce qu'ils paient.
12. **Fais dessiner 3 écrans en 2 directions** (Volt adouci et une alternative) et montre-les à ces dix personnes.
13. **v1.1 : Apple Health.** Ensuite, crée l'app développeur WHOOP en bac à sable, lis le guide de marque, et **fais relire les conditions WHOOP par un avocat** avant tout usage payant.
14. **Avant la bêta externe** : comptes avec suppression dans l'app, politique de confidentialité, PostHog en Europe, et ta règle d'arrêt à 30, 60 et 90 jours écrite noir sur blanc. Puis la bêta, recrutée un samedi dans les communautés, **avec ton OK pour chaque publication**.

## Les décisions que toi seul peux prendre

| # | Décision | Options | Ma recommandation |
|---|---|---|---|
| 1 | La cible | Gens comme toi (WHOOP, montre) / débutants francophones / les deux plus tard | Gens comme toi, multi-appareils, en français et en anglais |
| 2 | Le design | Volt tel quel / Volt adouci avec mode clair / Sable & Sauge | Volt adouci, via un thème facile à changer, puis test sur 10 personnes |
| 3 | Corps ou corps + mental | Corps seul / corps + quêtes de récup / moitié-moitié | Corps + quêtes de récup les jours de repos |
| 4 | Le prix | Abonnement / abonnement + option à vie / gratuit + pourboire | À trancher avant la bêta publique ; partir de 39,99 €/an, 9,99 €/mois, et étudier une option à vie |
| 5 | Le nom | — | Un nom neuf, 30 caractères au plus, sans marque d'un tiers |
| 6 | Le moment WHOOP | v1 / après Apple Health / jamais | Après Apple Health, en bac à sable, après lecture par un avocat |
| 7 | Les dépenses | Expo gratuit / Expo 19 $ par mois ; avocat | Gratuit d'abord ; avocat avant tout usage payant de WHOOP |
| 8 | Ton cadre | Heures par semaine, budget plafond, règle d'arrêt | À écrire avant la bêta externe (toujours ouvert depuis le 8 décembre) |

## Fait / pourquoi / à toi

- **Fait** : j'ai lu les cinq notes de cette recherche (Expo et TestFlight, composants, WHOOP, voix des clients, distribution), le rapport du 8 décembre et tes décisions du 12. J'ai aussi vérifié que le moteur d'ASCENT est bien autonome. J'en ai tiré ce rapport, enregistré dans `reports/Process app iOS WHOOP et distribution.md`.
- **Pourquoi** : pour que ton premier TestFlight soit une affaire de jours, pas de mois, et que tu ne bâtisses pas ta valeur sur WHOOP, qui peut te couper et qui va combler le trou de la muscu en février.
- **À toi** : les décisions 1 et 2, puis les étapes 2, 3 et 6 dans App Store Connect et sur expo.dev. Dès que c'est fait, l'agent peut attaquer l'étape 5.
