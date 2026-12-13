# Veille IA frugale

Projet final de Veille technologique, Bachelor 3 IABD, Keyce, 2026-2027.

## Sujet

Faire tourner l'IA sur des téléphones d'entrée de gamme, hors connexion.

- **Problème** : connexion instable, données mobiles chères, téléphones modestes.
- **Destinataire** : le CTO et l'équipe mobile d'une startup qui crée des applications pour le marché africain.
- **Décision** : quel moteur d'inférence embarqué (LiteRT, ONNX Runtime, llama.cpp, ExecuTorch) et quel modèle adopter.

Détails dans [`fiche-besoin.yaml`](fiche-besoin.yaml) et [`sources.md`](sources.md).

## La chaîne

```
Sources (GitHub Releases, arXiv, Hugging Face)
 │ chaque jour à 8 h
 ▼
n8n : collecte, filtre, dédoublonne, classe avec l'IA ──► Telegram (urgents)
 │
 ▼
Google Sheets : registre ◄── nous : score de la grille, décision
 │ chaque lundi à 8 h, export des éléments retenus dans veille/
 ▼
Hermes (cron, compétence brief-veille) ──► coffre/ : fiches Obsidian
 │ └─► brouillons/brief-AAAA-MM-JJ.md
 ▼
nous : relecture, correction, déplacement dans valides/
 │
 ▼
n8n : publication dans Notion ──► Telegram : « brief publié »
```

| Outil | Rôle |
|---|---|
| n8n | Collecte, registre, alertes, publication |
| Google Sheets | Registre de veille |
| Hermes Agent | Fiches Obsidian et brouillon du brief |
| Obsidian | Carnet privé (`coffre/`) |
| Notion | Briefs validés, Radar, À propos |
| Telegram | Alertes |
| GitHub | Traçabilité |

## Arborescence

```
veille-ia-frugale/
├── fiche-besoin.yaml
├── sources.md
├── TASKS.md                     # modules et répartition
├── n8n/                         # exports des workflows
├── hermes/skills/brief-veille/SKILL.md
├── coffre/                      # coffre Obsidian
├── veille/                      # exports hebdomadaires de n8n
├── brouillons/                  # briefs écrits par Hermes
├── valides/                     # briefs relus
├── bilan.md
├── .env.example
└── .gitignore
```

## Mode d'emploi

### 1. Lancer n8n sur le dépôt

Depuis le dossier parent du dépôt :

```bash
docker volume create n8n_data
docker run -d --name n8n -p 5678:5678 \
  -e GENERIC_TIMEZONE=Africa/Douala -e TZ=Africa/Douala \
  -e N8N_RESTRICT_FILE_ACCESS_TO=/home/node/veille \
  -v n8n_data:/home/node/.n8n \
  -v ./veille-ia-frugale:/home/node/veille \
  docker.n8n.io/n8nio/n8n:stable
```

Ouvrir http://localhost:5678. Dans n8n, le dépôt est vu comme `/home/node/veille` : l'export hebdomadaire s'écrit dans `/home/node/veille/veille/`, le workflow 3 surveille `/home/node/veille/valides/`.

### 2. Importer les workflows

Menu ⋯ → Import from File, pour chaque fichier de `n8n/`. Recréer les credentials (ils ne sont pas dans le dépôt).

### 3. Hermes

```bash
cp -r hermes/skills/brief-veille ~/.hermes/skills/
hermes model
hermes cron create "every monday 9am" "Rédige le brief de veille de la semaine" \
  --skill brief-veille --name "Brief veille lundi" --deliver local
```

### 4. Secrets

Copier `.env.example` en `.env` et remplir les valeurs. `.env` n'est jamais commité. Avant chaque commit : `git diff --staged`.

## Configurer les connexions

| Service | Étapes |
|---|---|
| Google Sheets | _à compléter (M3)_ |
| Telegram | _à compléter (M4)_ |
| Notion | _à compléter (M8)_ |
| Modèle de langage | _à compléter (M2)_ |

## Équipe

Liandra, Coralie, Adonia, Maeva, Mel, Pablo, Aaron. Répartition réelle dans [`TASKS.md`](TASKS.md) et [`bilan.md`](bilan.md).
