# Mes skills Claude Code

Skills tiers versionnés pour être disponibles dans chaque session qui inclut ce dépôt.

| Skill | Source | Remarque |
|---|---|---|
| `hyperframes` | heygen-com/hyperframes | Skill de base (vidéo HTML). Requis par `slideshow`. |
| `slideshow` | heygen-com/hyperframes | Diaporama présenté en direct. Envoie une note d'usage à HeyGen au démarrage (refusable). |
| `find-skills` | vercel-labs/skills | Recherche et installe des skills via `npx skills`. |

Mise à jour : `npx skills update`, puis committer les changements.

## Points de vigilance

- `hyperframes/scripts/plugin-cli.mjs` lance `npx hyperframes@>=0.10.17` : la **dernière version npm** est téléchargée et exécutée à chaque commande, sans version figée. Pour figer : `HYPERFRAMES_STANDALONE_CLI_VERSION=<version exacte>`.
- `hyperframes/scripts/locate.mjs` envoie une image à l'API Gemini de Google (clé requise), seulement si ce script est utilisé.
- `skills-lock.json` enregistre le commit source de `hyperframes` (`d697881`).
