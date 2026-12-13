# Carte des sources

Sujet : IA frugale sur téléphones d'entrée de gamme, hors connexion.
Les noms de la colonne « Nom » sont repris tels quels dans le champ `source` du workflow n8n et dans la colonne `source` du registre.

## Liste des sources

| # | Nom | Type | Format | Adresse | Fiabilité | Pertinence | Collectée par n8n |
|---|---|---|---|---|---|---|---|
| 1 | GitHub llama.cpp | Primaire | Atom | https://github.com/ggml-org/llama.cpp/releases.atom | Haute | Haute | Oui |
| 2 | GitHub LiteRT | Primaire | Atom | https://github.com/google-ai-edge/LiteRT/releases.atom | Haute | Haute | Oui |
| 3 | GitHub ONNX Runtime | Primaire | Atom | https://github.com/microsoft/onnxruntime/releases.atom | Haute | Haute | Oui |
| 4 | GitHub ExecuTorch | Primaire | Atom | https://github.com/pytorch/executorch/releases.atom | Haute | Haute | Oui |
| 5 | arXiv | Primaire | API (Atom) | `http://export.arxiv.org/api/query?search_query=abs:%22on-device%22+AND+(abs:quantization+OR+abs:mobile+OR+abs:edge)&sortBy=submittedDate&sortOrder=descending&max_results=50` | Moyenne (préprints non relus) | Haute | Oui |
| 6 | Hugging Face Hub | Primaire | API JSON | `https://huggingface.co/api/models?author=litert-community&sort=lastModified&direction=-1&limit=30` (idem avec `onnx-community`) | Haute | Haute | Oui |
| 7 | Hugging Face Daily Papers | Secondaire | API JSON | https://huggingface.co/api/daily_papers | Moyenne | Moyenne | Non (lecture manuelle) |
| 8 | Blog de Pete Warden | Secondaire | RSS | https://petewarden.com/feed/ | Haute (expert reconnu de l'IA embarquée) | Haute | Non (lecteur RSS) |
| 9 | GSMA, The Mobile Economy Sub-Saharan Africa | Secondaire | Page web (rapport annuel) | https://www.gsma.com/solutions-and-impact/connectivity-for-good/mobile-economy/ | Haute | Moyenne (contexte) | Non (une fois par an) |
| 10 | Reddit r/LocalLLaMA | Tertiaire | RSS | https://www.reddit.com/r/LocalLLaMA/.rss | Basse | Moyenne | Non (signaux faibles) |

## Carte fiabilité × pertinence

| | Pertinence faible | Pertinence forte |
|---|---|---|
| **Fiabilité forte** | À surveiller de loin : GSMA (9) | **À automatiser en priorité** : llama.cpp (1), LiteRT (2), ONNX Runtime (3), ExecuTorch (4), Hugging Face Hub (6), Pete Warden (8) |
| **Fiabilité faible** | À écarter : presse tech généraliste, vidéos | Signaux à recouper : arXiv (5), Daily Papers (7), r/LocalLLaMA (10) |

## Justification

- **Sources 1 à 4** : les moteurs d'inférence cités dans la décision. Leurs notes de version disent ce qui change (nouveaux modèles pris en charge, gains de mémoire, changements cassants). C'est la source primaire par excellence.
- **Source 5** : les nouvelles méthodes (quantification, distillation) apparaissent sur arXiv des mois avant d'arriver dans les moteurs. Ce sont des préprints : on les classe « à lire », jamais « urgent » sans code publié.
- **Source 6** : les organisations `litert-community` et `onnx-community` publient des modèles déjà convertis pour LiteRT et ONNX. Un nouveau modèle à cet endroit est directement testable sur téléphone.
- **Source 7** : un filtre humain sur le flot d'arXiv, utile pour repérer ce qui fait parler.
- **Source 8** : un des spécialistes de l'IA embarquée ; ses billets expliquent les limites réelles du matériel.
- **Source 9** : donne les chiffres du contexte (parc de smartphones, coût des données). Sert à justifier le sujet, pas à la veille quotidienne.
- **Source 10** : beaucoup de bruit, mais les tests de modèles sur petits appareils y apparaissent en premier. Uniquement des signaux faibles, toujours recoupés avant diffusion.

## Choix pour la collecte automatique

Le workflow n8n collecte trois sources de formats différents : un flux Atom (GitHub Releases, sources 1 à 4 dans un même nœud), une API qui renvoie de l'Atom (arXiv) et une API JSON (Hugging Face). Toutes exposent un flux ou une API : comme le recommande le cours, aucune page web n'est aspirée.

## Limites

- Les releases de llama.cpp sont très fréquentes (plusieurs par jour) : le filtre sur les mots-clés et le classement IA sont indispensables.
- La requête arXiv ramène des articles hors périmètre (serveurs, robots) : la catégorie « hors sujet » du classement les écarte.
- Hugging Face n'expose pas de flux RSS : on interroge l'API et on dédoublonne sur l'identifiant du modèle.
