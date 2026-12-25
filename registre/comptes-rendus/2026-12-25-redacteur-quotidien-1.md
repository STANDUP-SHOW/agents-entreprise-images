# Compte rendu – redacteur quotidien 1 – 25 décembre 2026 (jeudi, Noël)

## Bilan

9 articles publiés sur 9 (3 startups, 3 levées de fonds, 3 agents IA), tous en recomposition, au format GEO (chapeau en gras, intertitres en questions, FAQ, En bref, Sources). 9 couvertures Pixabay poussées sur `couvertures/articles/`, 9 entrées ajoutées au registre (1142 → 1151). Aucune pull request, aucun article existant modifié, aucune clé écrite.

## Publiés

| # | Titre | Rubrique | Lien | Mots | Mode | Photo / crédit |
|---|---|---|---|---|---|---|
| 1 | Mercor cesse de vendre ses données d'entraînement IA à la Chine | startups | https://agents-entreprise.fr/article/mercor-arrete-ventes-chine-donnees-entrainement-ia-congres | 1897 | recomposition | Pixabay 4819261, WorldInMyEyes |
| 2 | Sam Altman réclame une agence fédérale pour encadrer les IA de pointe | agents-ia | https://agents-entreprise.fr/article/sam-altman-agence-federale-ia-limites-capacites-safety-case-entreprises | 1657 | recomposition | Pixabay 477987, Jackelberry |
| 3 | Nintendo prend le contrôle de PUX, spécialiste japonais de la vision | startups | https://agents-entreprise.fr/article/nintendo-prend-controle-pux-reconnaissance-image-osaka-panasonic | 1399 | recomposition | Pixabay 5772121, xegxef |
| 4 | OASYS NOW lève 3 millions d'euros pour ouvrir les données des hôpitaux | levees-de-fonds | https://agents-entreprise.fr/article/oasys-now-leve-3-millions-euros-donnees-hopitaux-confidentialite-patients | 1542 | recomposition | Pixabay 2617701, StockSnap |
| 5 | Einride obtient 20 millions de dollars adossés à un contrat client | levees-de-fonds | https://agents-entreprise.fr/article/einride-20-millions-dollars-financement-non-dilutif-contrat-client-camions-autonomes | 1525 | recomposition | Pixabay 2946821 |
| 6 | Qilimanjaro : la Catalogne convertit 4,5 millions d'euros en capital | levees-de-fonds | https://agents-entreprise.fr/article/qilimanjaro-quantum-tech-4-5-millions-euros-catalogne-avancsa-quantique | 1502 | recomposition | Pixabay 427997, jarmoluk |
| 7 | Anthropic : les agents IA assurent déjà la moitié de sa R&D | agents-ia | https://agents-entreprise.fr/article/anthropic-agents-ia-moitie-recherche-developpement-automatisation-niveau-4 | 1504 | recomposition | Pixabay 4452178, elliepeek |
| 8 | Oviva rachète HelloBetter pour soigner aussi la santé mentale | startups | https://agents-entreprise.fr/article/oviva-rachete-hellobetter-sante-mentale-therapies-numeriques-diga | 1631 | recomposition | Pixabay 9495622, u_g8tle90mi3 |
| 9 | Fortytwo lance Laser Blue, un essaim de modèles pour agents de code | agents-ia | https://agents-entreprise.fr/article/fortytwo-laser-blue-essaim-modeles-agents-code-economie-jetons | 1681 | recomposition | Pixabay 1844996, Pexels |

## Veille (sujets examinés)

- Startups : Mercor / Chine (Fortune, 24/12) ; Nintendo / PUX (Unite.AI) ; Oviva / HelloBetter (EU-Startups, Startupticker, deutsche-startups.de, 23-24/12) ; Mistral Discovery (déjà au registre le 23/12) ; Pigment / SAP, BionIT, Petrichor, Earendil (déjà traités).
- Levées : OASYS NOW 3 M€ ; Einride 20 M$ non dilutifs ; Qilimanjaro 4,5 M€ (EU-Startups, 23/12) ; Kintai 250 M€ et Quantum Systems (déjà au registre) ; Cytacoat 70 MSEK (21/12, hors fenêtre).
- Agents IA : Altman et l'agence fédérale (TechCrunch, SiliconANGLE, 23/12) ; Anthropic R&D Automation Index (Technology.org, Arageek, SiliconANGLE, The Decoder) ; Fortytwo Laser Blue (SiliconANGLE, TechTimes, Tbreak, 23-24/12) ; OpenAI safety cases obligatoires (recoupe l'article Altman) ; MiniMax et la conception de puces (25/12, trop frais).

## Écartés

- Copley 5 M$, Bounce 27 M$, Atomberg, Hocco, XIOS/3 12 M€, Avartha : sources insuffisantes ou non vérifiables.
- Newtype Industries : informations contradictoires.
- Accurx / Tortus, étude Figure sur les robots domestiques : non confirmés par la recherche.
- Nvidia NOCA, Devin sur iPhone, API agent de Perplexity : introuvables.
- AWS AgentCore (annonce ancienne), rapport Amazon PME (octobre), OpenClaw en Chine (mars) : hors fenêtre.
- Reprise d'EIM-1 par OpenAI, METR / Anthropic, Pigment, Earendil, Muse, Pangram, Arc, Terra, Pickle : doublons du registre.
- Bilan 2026 Tech.eu / Atomico : recoupe les baromètres déjà publiés.

## Incidents

- Pixabay a renvoyé des 429 (trop de requêtes) au téléchargement : relances automatiques ajoutées, sans perte.
- Une commande de nettoyage trop large a supprimé localement la couverture existante de Mercor (évaluation agents IA) avant tout commit ; restaurée aussitôt par `git checkout`, rien n'a été poussé. Désormais, suppression du seul fichier exact.
- Couverture Nintendo (5772121) à 265 Ko, au-dessus de la cible de 75 à 150 Ko (recompression insuffisante).
- L'article Nintendo / PUX compte 1399 mots selon le comptage final, sous le minimum de 1500 ; constaté après publication, non corrigé (interdiction de modifier un article en ligne).
- Photos refusées : 593357 (logo Apple), 1284085 (logo, enfant), 7921948 (marquage sur grue), 3078609 (URL de marques à l'écran), 3092486 (logo Marvell), 2647941 (portrait pouvant passer pour une dirigeante), 8793724 (aspect IA), 2557299 (logos LG, Edifier), 2460811 (logo HP, Photoshop), 233429 (trop pauvre).
- Ajustements avant publication : titres et extraits raccourcis ou allongés (articles 2, 3, 4, 5, 6, 7, 9), paragraphes ajoutés pour atteindre 1500 mots (articles 4, 5, 6).
- Aucune clé d'API ni secret écrit dans les articles, commits ou journaux.
