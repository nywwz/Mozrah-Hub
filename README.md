# Mozrah Hub

Ce dépôt contient le **Hub** du launcher Mozrah : les infos du jeu (place Roblox, Discord), les devlogs et annonces,
la boutique, les liens, le bandeau et la dernière version, dans le fichier [`hub.json`](hub.json).
Le launcher le lit au démarrage.

- Ne modifie pas `hub.json` à la main : utilise **Mozrah Admin**, qui contrôle le contenu avant de publier.
- `images/` : bannière, images des devlogs et de la boutique, envoyées par Mozrah Admin.
- **Releases** : installateurs du launcher (`Mozrah-Setup-X.Y.Z.exe` et leur empreinte `.sha256`).
- Rien de secret ici : le Client ID Discord est public par nature (pas de « client secret »).

## Sécurité

Chaque mise à jour annoncée ici est vérifiée par le launcher avant installation :
empreinte SHA-256 du fichier et signature de l'équipe (clé gardée hors de GitHub).
Un installateur modifié ou non signé est refusé.

Un problème de sécurité ? Contacte l'équipe en privé (pas d'issue publique).
