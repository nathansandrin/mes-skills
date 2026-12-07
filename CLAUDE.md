# Consignes du dépôt mes-skills

## Version figée de la CLI HyperFrames

La personne a choisi de figer la CLI HyperFrames sur **0.10.20**.

- Toute commande `npx hyperframes <commande>` des skills `hyperframes` et `slideshow` se lance ainsi :
  `node <chemin-de-mes-skills>/.claude/skills/hyperframes/scripts/plugin-cli.mjs --cli-version 0.10.20 <commande>`
- Ne pas utiliser `--cli-version latest` ni une autre version sans l'accord explicite de la personne.
- Pour mettre à jour : lire la dernière version avec `--cli-version latest --version`, la proposer à la personne, et après accord remplacer 0.10.20 ici et dans la variable d'environnement `HYPERFRAMES_STANDALONE_CLI_VERSION`.
