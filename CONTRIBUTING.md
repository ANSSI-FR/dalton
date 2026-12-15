# Contribuer au projet Dalton

Merci pour votre intérêt pour le projet Dalton. Les contributions, les avis et les retours d’expérience de la communauté participent à l’amélioration progressive des contenus publiés.

## Périmètre des contributions

Les contributions peuvent notamment porter sur :

- L’ajout de mesures au sein des thématiques publiées.
- La correction, la clarification ou l’enrichissement des mesures existantes.
- L’organisation des mesures au sein des verticales et des paliers (« Est-ce que les Daltons sont dans l’ordre ? »).
- L’amélioration des conseils de mise en œuvre, des justifications et des exemples de cas d’usage.
- La correction ou l’amélioration de la documentation du projet.
- L’amélioration de la sécurité des scripts et outils éventuellement mis à disposition dans le dépôt.

Les avis et les retours d’expérience sont également les bienvenus, notamment sur les points suivants :

- L’organisation des mesures au sein des verticales vous semble-t-elle pertinente ? (« Est-ce que les Daltons sont dans l’ordre ? »)
- Les mesures sont-elles compréhensibles et pouvez-vous les mettre en œuvre ?
- Si vous n’utilisez pas encore Dalton, quels usages envisagez-vous ?
- Si vous utilisez déjà Dalton, quels usages en faites-vous et avec quels résultats ?

## Modalités de contribution

Les propositions de modification doivent être soumises au moyen d’une *pull request* sur GitHub.

1. Créez une copie du dépôt (*fork*), puis une branche dédiée à votre contribution.
2. Apportez vos modifications en vous appuyant sur la dernière version publiée.
3. Soumettez une *pull request* en décrivant les modifications proposées et leur justification.

### Format des contributions

Afin de faciliter la relecture et le suivi des modifications, seules les contributions portant sur des fichiers au format texte sont acceptées (notamment CSV et Markdown).

Les propositions de modification des mesures Dalton doivent porter sur le fichier CSV consolidé disponible dans le dossier [`Matrix/`](Matrix/). Les contributions portant directement sur les fichiers Excel (`.xlsx`) ne sont pas prises en compte.

Pour faciliter l’analyse d’une contribution portant sur les mesures, il est recommandé de :

- Préciser la thématique et l’identifiant des mesures concernées, lorsqu’ils existent.
- Expliquer la nature des modifications proposées et leur intérêt pour la sécurité des systèmes d’information.
- Respecter la structure des données décrite dans le fichier [`README.md`](README.md).
- Justifier le positionnement proposé lorsqu’une mesure est ajoutée ou déplacée au sein d’une verticale ou d’un palier.
- Fournir, lorsque cela est pertinent, des références techniques ou des retours d’expérience à l’appui de la proposition.

## Traitement des contributions

Chaque contribution fait l’objet d’une analyse par l’équipe projet. Des précisions ou des modifications peuvent être demandées au contributeur avant son éventuelle intégration.

L’équipe projet reste responsable de la validation des contributions et de la cohérence des contenus publiés, notamment de l’organisation des mesures au sein des verticales et des paliers.

Les contributeurs externes dont les propositions ont été acceptées peuvent être mentionnés dans le fichier [`AUTHORS.md`](AUTHORS.md).

Aucun engagement n’est pris concernant les délais de traitement ou l’intégration des contributions.

## Politique de support

Le support apporté par l’équipe projet se limite aux échanges nécessaires à l’analyse et au traitement des contributions.

Aucun support utilisateur n’est proposé pour l’utilisation de Dalton, la mise en œuvre de ses mesures ou l’installation et la configuration des outils éventuellement mis à disposition dans le dépôt.

## Signalement des vulnérabilités

Les vulnérabilités affectant le projet, ainsi que les erreurs dans les mesures Dalton susceptibles d’introduire un risque de sécurité significatif, doivent être signalées conformément à la politique décrite dans le fichier [`SECURITY.md`](SECURITY.md).
