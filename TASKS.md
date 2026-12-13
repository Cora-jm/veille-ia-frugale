# Modules du projet

Tu rejoins le projet ? Choisis un module libre, écris ton nom dans « Pris par », commite ce fichier, puis travaille. Commite toujours avec ton propre compte.

## État au 13 décembre 2026

Déjà en place (Coralie) :
- dépôt, fiche besoin, carte des sources ;
- workflow 1 (`n8n/collecte.json`) : collecte horaire GitHub, arXiv, Hugging Face, classement IA, ajout au registre Google Sheets ;
- registre qualifié : 81 éléments, 38 retenus, 43 écartés ;
- workflow 2 (`n8n/export-hebdo.json`) : export du lundi, fichier `veille/semaine-2026-12-07.json` (38 éléments) déjà produit.

n8n tourne sur le PC de Coralie. Les modules qui touchent n8n (M4, workflow de M8) se construisent dans votre propre n8n, s'exportent en JSON dans `n8n/`, et Coralie les importe ensuite chez elle.

| Module | Pris par | Statut | Dépend de |
|---|---|---|---|
| M0 Socle du dépôt | Coralie | Terminé | — |
| M1 Carte des sources | | À faire | rien |
| M2 Workflow 1 : collecte et classement IA | Coralie | Terminé | — |
| M3 Registre Google Sheets et qualification | Coralie | Terminé | — |
| M4 Alertes Telegram | | À faire | rien |
| M5 Workflow 2 : export du lundi | Coralie | Terminé | — |
| **M6 Hermes : brouillon du brief** | | **À faire, prioritaire** | rien (le fichier de la semaine existe) |
| M7 Coffre Obsidian | | À faire | rien |
| M8 Notion et workflow 3 | | À faire | rien (pages), M6 (publication) |
| M9 Relecture et validation du brief | | À faire | M6 |
| M10 Bilan et soutenance | | À faire | à la fin |

---

## M1 Carte des sources
- Ouvrir chaque adresse de `sources.md` dans le navigateur, vérifier qu'elle répond.
- Ajouter une ligne aux limites : les flux GitHub d'ExecuTorch contiennent des étiquettes `ciflow/...` qui ne sont pas des versions (bruit, écartées au registre).
- Terminé quand : les 10 adresses sont vérifiées, `sources.md` commité.

## M4 Alertes Telegram
- Créer un bot avec @BotFather (`/newbot`), garder le jeton hors du dépôt.
- Envoyer un message au bot, récupérer le chat id via `https://api.telegram.org/bot<JETON>/getUpdates`.
- Dans n8n : importer `n8n/collecte.json`, brancher un nœud Telegram « Envoyer l'alerte urgente » sur la sortie « Marquer urgent ». Message : titre, lien, « Classé urgent par l'IA, à vérifier ».
- Exporter le workflow modifié dans `n8n/collecte-telegram.json` (sans le jeton : vérifier avec `grep -c "bot" n8n/collecte-telegram.json`).
- Terminé quand : un message de test arrive sur Telegram, JSON commité.

## M6 Hermes : brouillon du brief (prioritaire)
Le PC de Coralie n'a pas pu installer Hermes (connexion trop lente). Il faut une bonne connexion : le code fait environ 120 Mo plus les dépendances.

1. Cloner le dépôt dans le dossier personnel : `cd ~ && git clone https://github.com/Cora-jm/veille-ia-frugale.git`
   La compétence suppose le chemin `~/veille-ia-frugale`.
2. Installer Hermes (Linux, macOS ou WSL2) :
   `curl -fsSL https://hermes-agent.nousresearch.com/install.sh | bash`
   Sous Windows sans WSL : application Hermes Desktop, et adapter le chemin du dépôt dans le SKILL.md.
   Si la connexion coupe : `git config --global http.version HTTP/1.1`, puis préfixer la commande d'install par `UV_HTTP_TIMEOUT=300 UV_CONCURRENT_DOWNLOADS=1 UV_HTTP_RETRIES=10`.
3. Choisir le modèle : `hermes model` (OpenRouter, ou `hermes setup --portal` pour l'offre gratuite Nous Portal). Clé dans `~/.hermes/.env`, jamais dans le dépôt.
4. Installer la compétence : `mkdir -p ~/.hermes/skills && cp -r ~/veille-ia-frugale/hermes/skills/brief-veille ~/.hermes/skills/`
5. Limiter les droits de la tâche à la lecture et l'écriture de fichiers (voir `hermes tools` ou la doc).
6. Créer la tâche :
   `hermes cron create "every monday 9am" "Rédige le brief de veille de la semaine" --skill brief-veille --name "Brief veille lundi" --deliver local`
7. Lancer tout de suite : `hermes cron list`, puis `hermes cron run <id>`.
8. Vérifier : un fichier `brouillons/brief-2026-12-07.md` (ou date proche) existe, des fiches sont créées dans `coffre/`.
9. Commiter **le brouillon tel quel, sans le corriger** : `docs(brief): brouillon semaine 50 écrit par Hermes`.
- Terminé quand : brouillon et fiches du coffre poussés, capture de `hermes cron list` et du tableau de bord (`hermes dashboard`).

## M7 Coffre Obsidian
- Ouvrir `coffre/` comme coffre dans Obsidian.
- Créer les fiches de départ avec `coffre/_modeles/fiche.md` : LiteRT, ONNX Runtime, llama.cpp, ExecuTorch, Quantification, GGUF, Application mobile, LFM2.5 (famille de modèles très présente dans le registre).
- Relier les fiches avec `[[ ]]`. Capture de la vue graphique pour la soutenance.
- Si M6 est fait avant : compléter les fiches créées par Hermes au lieu de les dupliquer.
- Terminé quand : la vue graphique montre les fiches reliées, coffre commité.

## M8 Notion et workflow 3
- Base « Briefs » : propriétés titre, semaine, nombre d'urgents, lien GitHub.
- Page « Radar » : adopter, essayer, évaluer, attendre. Point de départ à partir du registre : LiteRT et ONNX Runtime à essayer ; modèles LFM2.5 de moins de 1,2 milliard de paramètres à évaluer ; ExecuTorch à attendre.
- Page « À propos » : reprendre `fiche-besoin.yaml`.
- Intégration interne Notion (notion.so/profile/integrations), connectée à la base (menu ⋯ → Connexions).
- Workflow 3 : Local File Trigger sur `/home/node/veille/valides/`, lecture du fichier, création d'une page dans la base Briefs, message Telegram « brief publié ». Export dans `n8n/publication.json` sans jeton.
- Terminé quand : pages créées, lien de lecture Notion partagé au groupe, JSON commité.

## M9 Relecture et validation du brief
- Après M6. Relire le brouillon avec la liste de contrôle de la séance 2 : chaque ligne a un lien présent dans `veille/semaine-*.json`, identifiants exacts, dates justes, rien d'ajouté, tri conforme à la fiche besoin, ton neutre.
- Corriger, puis `git mv brouillons/brief-….md valides/` et commit `docs(brief): relecture semaine 50`.
- Les deux commits (brouillon, puis validé) doivent être séparés.

## M10 Bilan et soutenance
- Remplir `bilan.md`. Chiffres disponibles : 81 éléments collectés, 38 retenus (47 %), répartition par source dans le registre, taux d'accord IA / humain à calculer dans Google Sheets.
- Erreurs de l'IA déjà repérées :
  - premier passage : 37 éléments classés « urgent » sur 81, aucun ne justifiait une décision immédiate ; après réécriture de la description de la catégorie, 0 urgent ;
  - un élément perdu au classement (81 classés sur 82 collectés) ;
  - étiquettes CI d'ExecuTorch classées « à lire » alors que ce ne sont pas des versions.
- Captures : historique des exécutions n8n, registre, brief Notion, vue graphique Obsidian.
- Support de soutenance, 15 minutes.
