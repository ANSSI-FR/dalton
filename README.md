# Dalton

<img src="https://www.sgdsn.gouv.fr/files/styles/ds_image_paragraphe/public/files/Notre_Organisation/logo_anssi.png" alt="Logo ANSSI" width="30%">

## Agence nationale de la sécurité des systèmes d’information

[![Catégorie : doctrinal](https://img.shields.io/badge/catégorie-doctrinal-%23e9c7e7)](https://anssi-fr.github.io/#types-de-projets)
[![Niveau d’ouverture : contributif](https://img.shields.io/badge/code.gouv.fr-contributif-blue)](https://documentation.ouvert.numerique.gouv.fr/les-parcours-de-documentation/ouvrir-un-projet-num%C3%A9rique/#niveau-ouverture)

*Ce projet est édité par l’[ANSSI](https://cyber.gouv.fr/). Pour en savoir plus, consultez la [page dédiée à la stratégie open source de l’ANSSI](https://cyber.gouv.fr/open-source-lanssi). Vous pouvez également cliquer sur les badges pour en savoir plus sur leur signification.*

## À propos

La démarche d’amélioration cyber, thématique et progressive (Dalton) est un projet de la division assistance technique (DAT) de l’ANSSI visant à recenser et à organiser les mesures techniques permettant d’améliorer la sécurité des systèmes d’information (SI).

La doctrine de l’ANSSI regroupe l’ensemble de ses recommandations et positions. Elle est diffusée au travers de guides (guides techniques, « Fondamentaux », « Essentiels »), de billets et de notes techniques sur le site du CERT-FR, de présentations réalisées dans diverses instances publiques et privées, ainsi que de publications open source.

La majorité de la doctrine est constituée de recommandations à l’état de l’art permettant de répondre à un attaquant de niveau stratégique (disposant de moyens, d’expertise et de détermination). Les mesures actuellement cartographiées par Dalton ne constituent pas, quant à elles, des recommandations à l’état de l’art de l’ANSSI. Si elles permettent d’améliorer la sécurité des SI, cette amélioration peut être marginale au regard des modes opératoires des attaquants ou des efforts nécessaires à leur mise en œuvre.

**Dalton ne se substitue pas aux guides publiés par l’ANSSI.** Son objectif est de faciliter l’orientation au sein de la doctrine technique de l’Agence.

## Philosophie Dalton

Dalton vise à organiser et à vulgariser les mesures et recommandations de sécurité des systèmes d’information (SSI), à la manière d’une carte.

Cette carte est destinée aux professionnels de la cybersécurité, notamment pour leur permettre, sur leur propre SI ou celui de leurs clients, de :

- Situer un SI sur la carte : quelles mesures sont déjà mises en œuvre ?
- Identifier des mesures accessibles permettant de sortir rapidement d’une situation de risque inacceptable, tout en laissant le temps de mener des projets de sécurisation plus ambitieux.

Une utilisation envisagée, **mais non incluse dans Dalton**, est la construction de feuilles de route par étapes :

- Identifier la cible de sécurité à atteindre, idéalement constituée d’une sélection de recommandations adossée à une analyse de risque.
- Identifier un ou plusieurs ensembles de mesures intermédiaires permettant de passer de l’état courant à la cible.

La construction et l’exécution d’une feuille de route sont comparables à la création et au suivi d’un trajet à l’aide d’un GPS :

- Les itinéraires sont propres à chacun : certains privilégieront l’autoroute, avec peu d’étapes, tandis que d’autres préféreront la nationale, avec des arrêts fréquents et de multiples transformations intermédiaires.
- Sur un même itinéraire, chacun choisit son allure (le nombre de paliers franchis entre deux jalons) et ses aires d’arrêt (les mesures sélectionnées).
- Il n’est pas nécessaire de s’arrêter dans toutes les villes ni sur toutes les aires d’autoroute : il n’est donc pas nécessaire de mettre en œuvre toutes les mesures d’une verticale Dalton.

Certaines mesures Dalton se complètent, tandis que d’autres se contredisent : la mise en œuvre d’une mesure d’un palier supérieur peut nécessiter de défaire une mesure d’un palier inférieur.

**Les paliers ne reflètent ni une organisation projet ni une trajectoire idéale de sécurisation.** Ils permettent de positionner les mesures d’une même verticale les unes par rapport aux autres.

## Dalton est actuellement en version de travail

Dalton est un projet évolutif et itératif, actuellement en version de travail (DRAFT). Les résultats intermédiaires sont mis à disposition sur ce dépôt afin de recueillir les avis et les retours d’expérience des destinataires de la démarche.

Les contenus, leur organisation et les formats de publication sont susceptibles d’évoluer. Le format CSV et la publication sur GitHub permettent de faciliter le suivi des modifications et les contributions de la communauté.

### Reste à faire déjà identifié pour Dalton

Les axes de travail identifiés pour Dalton comprennent notamment :

- Préciser la nature des mesures (M, M+ ou M−).
- Intégrer progressivement les mesures des guides de l’ANSSI.
- Rendre les mesures Dalton atomiques.

## Contributions

Les contributions, retours d’expérience et avis sont les bienvenus, en particulier sur les points suivants :

- Identifiez-vous des mesures supplémentaires pour les thématiques publiées ?
- L’organisation des mesures au sein des verticales vous semble-t-elle pertinente ? (« Est-ce que les Daltons sont dans l’ordre ? »)
- Les mesures sont-elles compréhensibles et pouvez-vous les mettre en œuvre ?
- Si vous n’utilisez pas encore Dalton, quels usages envisagez-vous ?
- Si vous utilisez déjà Dalton, quels usages en faites-vous et avec quels résultats ?

Les propositions d’amélioration, de correction ou d’enrichissement des contenus peuvent être soumises au moyen de *pull requests* sur GitHub. Elles sont examinées par l’équipe projet avant leur éventuelle intégration.

Pour en savoir plus sur les modalités et le périmètre des contributions, consultez le fichier [`CONTRIBUTING.md`](CONTRIBUTING.md).


## Contenu du dépôt

| Dossier ou fichier | Description |
| --- | --- |
| [`Matrix/`](Matrix/) | Mesures Dalton au format CSV et Excel. |
| [`Visualization/`](Visualization/) | Outil de visualisation des mesures Dalton (en cours de développement). |
| [`Scripts and tools/`](Scripts%20and%20tools/) | Scripts et outils facilitant l'exploitation des mesures Dalton (aucun outil disponible actuellement). |
| [`AUTHORS.md`](AUTHORS.md) | Auteurs et contributeurs du projet. |
| [`CONTRIBUTING.md`](CONTRIBUTING.md) | Modalités de contribution au projet. |
| [`SECURITY.md`](SECURITY.md) | Politique de signalement des vulnérabilités du projet. |
| [`LICENSE.md`](LICENSE.md) | Conditions de réutilisation des contenus. |

### Les mesures

#### Fichiers

Le dossier [`Matrix/`](Matrix/) contient un fichier CSV consolidant les mesures de toutes les thématiques ainsi que des fichiers Excel permettant une consultation par thématique.

Le CSV facilite l’exploitation des mesures et le suivi de leurs modifications. Les fichiers Excel permettent notamment de consulter leur organisation par verticale et par palier.

#### Organisation des mesures

- **Thématique** : principal champ d’action de la mesure (administration, sauvegardes, nomadisme, etc.).
- **Verticale (objectif de sécurité)** : second critère d’organisation des mesures. Les verticales structurent les mesures selon un objectif de sécurité et peuvent être motivées, selon les thématiques, par le risque, l’usage ou la structure technique des équipements.
- **Palier** : numérotation permettant de regrouper et de positionner les mesures les unes par rapport aux autres au sein d’une verticale, selon l’appréciation des experts.

#### Structure des données

Les fichiers Excel sont structurés autour des neuf colonnes suivantes :

| Colonne | Description |
| --- | --- |
| ID | Identifiant unique de la mesure au sein de la version publiée. |
| Thématique | Thématique à laquelle se rattache la mesure. |
| Intitulé | Titre décrivant de manière synthétique la mesure de sécurité, formulé à l’aide d’un verbe d’action à l’infinitif. |
| Palier | Numéro permettant d’organiser les mesures entre elles au sein d’une verticale. |
| Verticale | Objectif de sécurité auquel se rattache la mesure et second critère d’organisation. |
| Description | Explication de la mesure : sa finalité, ce en quoi elle consiste et les actions à mettre en œuvre. |
| Conseils et astuces | Conseils pratiques facilitant la mise en œuvre de la mesure. |
| Justification / Risque | Vulnérabilités ou risques couverts, même partiellement, par la mesure, ou éléments de contexte motivant sa mise en œuvre. |
| Exemple / Cas d’usage | Exemple illustrant la mise en œuvre ou l’application de la mesure. |

Les identifiants sont propres à une version du référentiel et peuvent évoluer d’une publication à l’autre.


### Visualisation des mesures

Le dossier [`Visualization/`](Visualization/) est destiné à accueillir un outil de visualisation des mesures Dalton, actuellement en cours de développement.

Les représentations graphiques statiques (Mermaid, SVG et Excalidraw) des précédentes publications ont été retirées lors de la mise à jour de décembre 2026.

### Scripts et outils

Le dossier [`Scripts and tools/`](Scripts%20and%20tools/) est destiné à accueillir des scripts et outils facilitant l'exploitation des mesures Dalton.

Aucun outil n'est actuellement mis à disposition dans cette version du dépôt.

## Auteurs et contributeurs

Les personnes et organismes ayant participé à la conception, à la rédaction et à l’évolution de Dalton sont recensés dans le fichier [`AUTHORS.md`](AUTHORS.md).

## Licence

Les contenus de ce dépôt sont publiés sous [Licence Ouverte / Open Licence 2.0](LICENSE.md).
