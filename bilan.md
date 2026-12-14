# Bilan de la veille IA frugale

Chiffres calculés automatiquement chaque jour par le workflow n8n `n8n/indicateurs.json`, à partir du registre Google Sheets (onglet `indicateurs`). Relevé du 14 décembre 2026, 10 h 20.

## Chiffres

| Indicateur | Valeur |
|---|---|
| Période couverte | du 7 décembre au 14 décembre 2026 |
| Éléments collectés | 106 |
| Éléments qualifiés (score + décision remplis) | 81 |
| Éléments retenus (part en %) | 38 (46,9 %) |
| Taux d'accord IA / décision humaine | 72,8 % |

### Éléments par source

| Source | Collectés | Retenus |
|---|---|---|
| GitHub llama.cpp | 5 | 1 |
| GitHub LiteRT | 1 | 1 |
| GitHub ONNX Runtime | 0 (pas de nouvelle version depuis le 16/11) | 0 |
| GitHub ExecuTorch | 14 | 0 |
| arXiv | 45 | 2 |
| Hugging Face Hub | 41 | 34 |

## Sources utiles et inutiles

Vérification des 10 adresses de `sources.md` le 14 décembre 2026 :

| # | Source | Répond ? | Remarque |
|---|---|---|---|
| 1 | GitHub llama.cpp | Oui | Très actif, plusieurs releases par jour |
| 2 | GitHub LiteRT | Oui | Dernière version 2.4.2 (11/12) |
| 3 | GitHub ONNX Runtime | Oui | Moins fréquent, dernière release le 16/11 |
| 4 | GitHub ExecuTorch | Oui | Mais ne publie que des étiquettes `ciflow/...`, pas de vraies versions (voir « Erreurs de l'IA ») |
| 5 | arXiv | Oui | Ramène aussi des articles hors périmètre (physique, simulation...) : la requête est trop large |
| 6 | Hugging Face Hub | Oui | Source la plus utile : 41 collectés, 34 retenus |
| 7 | Hugging Face Daily Papers | Oui | Lecture manuelle uniquement, pas branchée au workflow |
| 8 | Blog de Pete Warden | Oui | Lecteur RSS, pas branché au workflow |
| 9 | GSMA Mobile Economy | Non (erreur 403, bloque les robots) | À consulter à la main une fois par an, comme prévu |
| 10 | Reddit r/LocalLLaMA | Non vérifiable automatiquement (Reddit bloque les robots externes) | À vérifier manuellement ; traité comme signal faible de toute façon |

Les deux moteurs les plus utiles pour la décision (GitHub LiteRT et Hugging Face Hub) sont aussi les deux avec la meilleure part de retenus. GitHub ExecuTorch est la source la moins utile en l'état (14 collectés, 0 retenu).

## Erreurs de l'IA repérées

- Premier passage de classement : 37 éléments sur 81 classés « urgent », alors qu'aucun ne justifiait une action immédiate. Après réécriture de la description de la catégorie « urgent » (plus précise : version majeure ou changement cassant d'un moteur suivi), 0 urgent au passage suivant.
- Un élément perdu au classement (81 classés sur 82 collectés à ce moment-là) : corrigé par Mel avec la sortie « Other » et le nœud « Marquer à vérifier ».
- Les étiquettes CI (`ciflow/...`) du flux GitHub d'ExecuTorch étaient classées « à lire » par l'IA alors que ce ne sont pas des versions : corrigé en passant par le flux PyPI d'ExecuTorch (plus de bruit).
- _À compléter par Liandra : nombre d'erreurs avant / après la compétence `brief-veille` v2._

## Ce qui a marché, ce qui n'a pas marché

**Ce qui a marché**
- Le calcul automatique des indicateurs (ce module) : plus besoin de recompter à la main chaque jour.
- La collecte multi-sources (GitHub, arXiv, Hugging Face) tourne en continu sans intervention.
- Le dédoublonnage sur le lien évite les doublons entre deux exécutions.

**Ce qui n'a pas marché**
- Installation de Hermes impossible sur une connexion lente (PC de Coralie) : repris sur une autre machine avec une meilleure connexion.
- Le flux GitHub d'ExecuTorch ne contenait que du bruit (étiquettes CI), pas de vraies versions.
- La requête arXiv est assez large et ramène des articles clairement hors périmètre (physique, simulation...).
- GSMA et Reddit ne sont pas automatisables simplement (blocage des robots) : restent des sources à consulter manuellement.

## Ce qu'on changerait

- Resserrer la requête arXiv avec des mots-clés plus spécifiques pour réduire le bruit hors périmètre.
- Ajouter un filtre de date sur GitHub ONNX Runtime pour éviter d'attendre une collecte vide pendant les périodes sans nouvelle version.
- Revoir la fréquence de vérification de GSMA (déjà annuelle, donc faible priorité).

## Répartition du travail

| Module | Réalisé par |
|---|---|
| Dépôt, fiche besoin, carte des sources | Coralie |
| Workflow n8n 1 : collecte et classement IA | Coralie |
| Registre Google Sheets et qualification | Coralie |
| Workflow n8n 2 : export hebdomadaire | Coralie |
| Collecte v2 (source ExecuTorch, catégorie « à vérifier ») + coffre Obsidian | Mel |
| Hermes : brouillon du brief | Maeva |
| Discord : alertes n8n, bot Hermes, audit sécurité | Aaron |
| Notion + workflow de publication | Pablo |
| Qualité du brief : relecture, compétence v2, démo | Liandra |
| Workflow d'indicateurs automatiques, bilan, présentation | Adonia |

### Sécurité (synthèse d'Aaron)

_À compléter dès réception des 3 lignes d'Aaron._
