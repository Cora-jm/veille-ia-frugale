# Modules du projet

Tu rejoins le projet ? Choisis un module libre, écris ton nom dans « Pris par », commite ce fichier, puis travaille. Commite toujours avec ton propre compte.

Ordre du chemin critique : M0 → M2 → M3 → M5 → M6 → M9. Les autres modules se font en parallèle.

| Module | Pris par | Statut | Peut commencer |
|---|---|---|---|
| M0 Socle du dépôt | Coralie | Terminé | — |
| M1 Carte des sources | | À faire | maintenant |
| M2 Workflow 1 : collecte et classement IA | Coralie | En cours | après M0 |
| M3 Registre Google Sheets | Coralie | À faire | après M2 |
| M4 Alertes Telegram | | À faire | après M2 |
| M5 Workflow 2 : export du lundi | Coralie | À faire | après M3 |
| M6 Hermes : compétence et tâche planifiée | Coralie | À faire | après M5 |
| M7 Coffre Obsidian | | À faire | maintenant |
| M8 Notion et workflow 3 | | À faire | maintenant (pages), après M6 (workflow) |
| M9 Relecture et validation du brief | | À faire | après M6 |
| M10 Bilan et soutenance | | À faire | à la fin |

---

## M1 Carte des sources
- Relire `sources.md`, vérifier que chaque adresse répond (navigateur ou lecteur RSS).
- Compléter la justification si une source change.
- Terminé quand : les 10 adresses répondent, la carte fiabilité × pertinence est à jour.

## M2 Workflow 1 : collecte et classement IA
- Sources : GitHub Releases (4 flux), arXiv (API), Hugging Face (API).
- Format commun à six champs : `source`, `type`, `titre`, `lien`, `date`, `resume`.
- Filtre sur les 7 derniers jours, dédoublonnage sur `lien`, classement IA : urgent, à lire, hors sujet.
- Export JSON dans `n8n/collecte.json`.
- Terminé quand : deux exécutions de suite, la seconde n'écrit rien de nouveau.

## M3 Registre Google Sheets
- Projet Google Cloud, API Sheets activée, compte de service, clé JSON collée dans le credential n8n (jamais dans le dépôt).
- Feuille partagée avec l'adresse du compte de service.
- Colonnes : `date`, `source`, `titre`, `lien`, `categorie_ia`, `score`, `decision`, `commentaire`.
- Terminé quand : chaque exécution du workflow 1 ajoute les nouveaux éléments au registre.

## M4 Alertes Telegram
- Bot créé avec @BotFather, jeton dans le credential n8n.
- Sortie « urgent » du workflow 1 : un message avec le titre, le lien et la raison.
- Terminé quand : un élément urgent arrive sur Telegram.

## M5 Workflow 2 : export du lundi
- Chaque lundi à 8 h : lire le registre, garder `decision = retenu` des 7 derniers jours, écrire `veille/semaine-AAAA-MM-JJ.json`.
- Export JSON dans `n8n/export-hebdo.json`.
- Terminé quand : le fichier de la semaine existe dans `veille/`.

## M6 Hermes
- Installer Hermes, choisir le modèle (`hermes model`).
- Copier `hermes/skills/brief-veille/` dans `~/.hermes/skills/`.
- Tâche limitée à la lecture et l'écriture de fichiers.
- `hermes cron create "every monday 9am" ... --skill brief-veille --deliver local`, puis `hermes cron run <id>`.
- Terminé quand : un brouillon existe dans `brouillons/` et les fiches du coffre sont mises à jour.

## M7 Coffre Obsidian
- Ouvrir `coffre/` comme coffre dans Obsidian.
- Créer les fiches de départ à partir de `coffre/_modeles/fiche.md` : LiteRT, ONNX Runtime, llama.cpp, ExecuTorch, Quantification, GGUF, Application mobile.
- Relier les fiches avec `[[ ]]`, capture de la vue graphique pour la soutenance.
- Terminé quand : la vue graphique montre les fiches reliées.

## M8 Notion et workflow 3
- Base « Briefs » : titre, semaine, nombre d'urgents, lien GitHub.
- Pages « Radar » (adopter, essayer, évaluer, attendre) et « À propos » (reprendre `fiche-besoin.yaml`).
- Intégration interne Notion, connectée à la base (menu ⋯ → Connexions).
- Workflow 3 : Local File Trigger sur `valides/`, création de la page Notion, message Telegram « brief publié ». Export dans `n8n/publication.json`.
- Terminé quand : déplacer un brief dans `valides/` crée la page Notion.

## M9 Relecture et validation du brief
- Relire le brouillon avec la liste de contrôle de la séance 2 (liens, identifiants, dates, rien d'ajouté, tri conforme, ton neutre).
- Commit 1 : `docs(brief): brouillon semaine NN` (brouillon tel que Hermes l'a écrit).
- Corriger, `git mv brouillons/brief-….md valides/`, commit 2 : `docs(brief): relecture semaine NN`.
- Terminé quand : les deux commits sont poussés.

## M10 Bilan et soutenance
- Remplir `bilan.md` avec les indicateurs du registre (éléments par source, part retenue, taux d'accord IA / humain).
- Captures : historique des exécutions n8n, registre, brief Notion, vue graphique Obsidian.
- Support de soutenance (15 min).
