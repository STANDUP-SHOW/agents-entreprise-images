# Compte rendu – rédacteur quotidien 1 – 29/12/2026 (mardi)

Exécution reprise à 15 h 04 (heure de Paris) après une coupure de la première tentative du matin. Fenêtre de veille : 48 h. Résultat : **9/9 articles publiés** (3 startups, 3 levées de fonds, 3 agents IA).

## Veille (5 sujets par thème)

**Startups**
1. IndraMind rachète les actifs de Graphext (Unite.AI, 28/12) – retenu
2. Minus Zero ferme (Inc42, 29/12) – retenu
3. Anthropic retire Umber Finch de Claude Desktop (SiliconANGLE, 28/12) – retenu
4. Doutes sur le projet d'introduction en Bourse d'OpenAI (SiliconANGLE d'après le FT, 28/12) – écarté
5. Compromission d'Ansible Galaxy (SiliconANGLE, 28/12) – écarté

**Levées de fonds**
1. Robbyant (Ant Group), série A de 6 Md CNY (Pedaily / Unite.AI, 29/12) – retenu
2. FarEye dépose son DRHP en Inde (Inc42, 29/12) – retenu
3. UNMANND lève 5 M$ (Inc42, 28/12) – retenu
4. NanoTrix, tour Pre-A (annonce HKEX / Unite.AI, 28/12) – écarté
5. KleeNest, 2,4 M$ (Inc42, 28/12) – écarté

**Agents IA**
1. AWS Bedrock Managed Agents for OpenAI (blog AWS, 28/12) – retenu
2. Verbraucherzentrale Niedersachsen contre Meta Muse (28/12) – retenu
3. Rein Security et l'assistant Health AI d'Amazon (FT / SiliconANGLE, 28/12) – retenu
4. Kakao Hearts en bêta (Unite.AI, 29/12) – écarté
5. AgiBot NORA / agent B2B de Made-in-China.com (Unite.AI, 28-29/12) – écarté

## Publiés

| # | Rubrique | Slug | Mots | Mode | Photo (Pixabay) |
|---|---|---|---|---|---|
| 1 | startups | indramind-rachete-actifs-graphext-ia-agentique-analyse-donnees-madrid | 1 800 | recomposition | 1670886 manolofranco (98 Ko) |
| 2 | startups | minus-zero-ferme-startup-indienne-voiture-autonome-lecons-deeptech | 1 649 | recomposition | 7859033 wal_172619 (154 Ko) |
| 3 | startups | anthropic-retire-umber-finch-claude-desktop-collecte-donnees-appareil | 1 643 | recomposition | 704252 carlosalbertoteixeira (255 Ko) |
| 4 | levees-de-fonds | robbyant-ant-group-leve-6-milliards-yuans-serie-a-robots-ia | 1 590 | recomposition | 5501210 Ferdinand-Feng (53 Ko) |
| 5 | levees-de-fonds | fareye-introduction-bourse-inde-logiciel-livraison-microsoft-cession-actions | 1 508 | recomposition | 7001054 ibrahimpoonawala553 (180 Ko) |
| 6 | levees-de-fonds | unmannd-leve-5-millions-dollars-accel-intercepteur-anti-drones-inde | 1 537 | recomposition | 2574006 StockSnap (23 Ko) |
| 7 | agents-ia | aws-bedrock-managed-agents-openai-codex-agents-ia-entreprises-apercu | 1 671 | recomposition | 4862061 JerzyGórecki (64 Ko) |
| 8 | agents-ia | verbraucherzentrale-niedersachsen-met-en-demeure-meta-conditions-agent-ia-muse | 1 543 | recomposition | 2561217 StockSnap (30 Ko) |
| 9 | agents-ia | rein-security-prend-controle-assistant-ia-sante-amazon-injection-prompt | 1 526 | recomposition | 840125 Parentingupstream (106 Ko) |

Les 9 articles sont au registre (`registre/articles.json`), avec le champ `levee` pour les n° 4 à 6.

## Écartés

- Projet d'introduction en Bourse d'OpenAI menacé : une seule source accessible (SiliconANGLE reprenant le FT), pas de 2e ni 3e source.
- NanoTrix (Pre-A) : seulement l'annonce HKEX et Unite.AI, montant et investisseurs insuffisamment recoupés.
- Kakao Hearts (bêta), Moore Threads, Donut Robotics / Emotiv (CES), KleeNest (2,4 M$), Ansible Galaxy, projet de loi chinois sur l'IA, Myndlab : hors fenêtre, peu sourcés ou moins pertinents pour la rubrique.

## Incidents

- Première tentative du matin coupée (erreur d'API) avant toute publication ; reprise l'après-midi.
- Couvertures hors de la cible 75–150 Ko : 2574006 (23 Ko), 2561217 (30 Ko), 5501210 (53 Ko), 4862061 (64 Ko), 7859033 (154 Ko), 7001054 (180 Ko), 704252 (255 Ko après recompression).
- Nombreuses photos refusées (logos, marques ou rendus 3D) : 610101, 6488011, 3754777, 1765144, 5282561, 428294, 693251, 4709802, 593296, 620299, 876597, 1516869 (calculatrice Stylex), 1626665 (montage), 7388620 (rendu 3D), 2590646 (MacBook visible), 5224534 (logo Apple).
- Pixabay : 403 sans en-tête User-Agent, puis 429 (limite de débit) à deux reprises, réglés par une pause.
- Dépôt local positionné sur une autre branche au démarrage : repositionné sur `couvertures`. Un push rejeté (routine concurrente), réglé par `pull --rebase`.
- Typographie : espaces insécables non appliquées.
- Recherche web pauvre sur les actualités de moins de 24 h : veille faite par lecture directe des pages.
