# SpySRT

**Agent spécial en renseignement audiovisuel.**

SpySRT est un utilitaire gratuit pour Windows conçu pour récupérer, analyser et exporter les sous-titres de vidéos YouTube et Vimeo au format SRT ou TXT.

Le projet est né d'un besoin simple : pouvoir récupérer le contenu textuel d'une vidéo sans avoir à manipuler les outils de développement d'un navigateur, à utiliser des lignes de commande ou à convertir manuellement les fichiers de sous-titres.

Destiné aussi bien aux formateurs qu'aux étudiants, chercheurs, rédacteurs, créateurs de contenu ou simples curieux, SpySRT permet de conserver une transcription, de consulter le contenu d'une vidéo sous forme de texte ou de récupérer une piste de sous-titres pour un usage ultérieur.

Et puisqu'une opération de collecte d'informations mérite bien un peu de mise en scène, SpySRT vous installe aux commandes d'une véritable petite centrale de renseignement, avec son interface inspirée des consoles d'espionnage et des HUD de science-fiction.

**[Télécharger la dernière version de SpySRT pour Windows x64](https://github.com/srdrouin/spysrt/releases/latest/download/SpySRT-Setup-x64.exe)** · [Historique des versions](https://github.com/srdrouin/spysrt/releases)

![SpySRT en situation sur Windows](./SpySRT-EnSituation.jpg)

## Principales fonctionnalités

- Récupération des sous-titres de vidéos YouTube et Vimeo.
- Détection automatique de la plateforme à partir de l'adresse de la vidéo.
- Analyse et récupération des métadonnées : titre, durée, miniature lorsqu'elle est disponible et langues accessibles.
- Sélection de la piste de sous-titres souhaitée.
- Prise en charge des sous-titres officiels et générés automatiquement, selon leur disponibilité.
- Export au format SRT, avec conservation des repères temporels.
- Export au format TXT, pour obtenir une transcription directement exploitable.
- Collecte automatique, invisible et silencieuse lorsque la plateforme le permet.
- Mode assisté lorsqu'une intervention de l'utilisateur est nécessaire.
- Conversion dans un autre format sans nouvelle collecte lorsque la piste est déjà disponible en mémoire.
- Journal des opérations et indicateurs d'activité en temps réel.
- Enregistrement automatique des fichiers sur le Bureau Windows.
- Interface graphique originale inspirée des consoles de renseignement audiovisuel.
- Application gratuite, sans publicité, abonnement ni compte utilisateur SpySRT.

## Votre mission, en quelques clics

SpySRT a été conçu pour rendre la récupération des sous-titres aussi simple que possible.

1. Copiez l'adresse d'une vidéo YouTube ou Vimeo dans le champ URL de la cible.
2. Cliquez sur « Lancer l'analyse ».
3. Sélectionnez la langue des sous-titres et le format de sortie souhaité.
4. Cliquez sur « Lancer l'opération ».

SpySRT se charge du reste : identification de la piste, collecte, traitement et export du fichier.

Lorsque l'opération est terminée, votre agent vous adresse son rapport :

**« Le rapport est sur le bureau ! »**

Les fichiers SRT sont destinés aux lecteurs multimédias et logiciels prenant en charge les sous-titres synchronisés. Les fichiers TXT permettent quant à eux de disposer d'une transcription dépourvue de minutage, facilitant la lecture, la recherche d'informations, la prise de notes ou l'analyse documentaire.

## Un agent discret, mais pas invisible à vos yeux

SpySRT dispose de son propre moteur de navigation et de collecte. Dans la plupart des situations où la récupération automatique fonctionne, aucune fenêtre de navigateur ne vient encombrer votre écran et aucun son n'est diffusé.

Son interface vous permet néanmoins de suivre les différentes étapes de l'opération, grâce à son journal, ses indicateurs réseau et ses informations d'extraction.

Lorsque les conditions d'accès à une vidéo ou le comportement du lecteur nécessitent une intervention, SpySRT propose un mode assisté permettant de reprendre la main.

La disponibilité des sous-titres dépend naturellement des vidéos et des fonctionnalités proposées par les plateformes. SpySRT ne génère pas lui-même de transcription à partir du son et ne peut pas récupérer une piste inexistante. Il ne contourne pas les restrictions d'accès aux contenus.

## Installation

SpySRT est compatible avec **Windows 10 et Windows 11 (64 bits)**.

Téléchargez l'installateur depuis la dernière Release GitHub et lancez-le. Il permet d'installer SpySRT avec ses raccourcis et son programme de désinstallation.

L'application utilise Microsoft WebView2, un composant présent sur la plupart des ordinateurs Windows récents. L'installateur peut le télécharger si nécessaire.

Une connexion Internet est requise pour analyser les vidéos et récupérer leurs sous-titres. Le traitement, la conversion et l'enregistrement des fichiers sont effectués localement sur votre ordinateur.

L'application étant distribuée sans certificat commercial de signature de code, Windows SmartScreen peut afficher un avertissement lors de son installation.

## Sous le capot

SpySRT associe les technologies web **HTML, CSS et JavaScript** à **Tauri 2, Rust et Microsoft WebView2**.

Son moteur de collecte exploite les interfaces natives de WebView2 pour récupérer les données de sous-titres effectivement transmises par les lecteurs vidéo. Ces données sont ensuite traitées et converties localement dans le format demandé.

Cette architecture permet à SpySRT de fonctionner sans nécessiter l'installation d'un navigateur supplémentaire, de Python ou d'un utilitaire externe de téléchargement vidéo.

Son interface graphique est intégralement réalisée en HTML, CSS et SVG, sans éléments d'habillage graphique pré-rendus.

## Philosophie

SpySRT ne cherche pas à devenir un gestionnaire de téléchargement, un logiciel de transcription audio ou une plateforme d'analyse documentaire universelle.

Il a été conçu pour remplir une mission précise : récupérer les sous-titres d'une vidéo et les rendre facilement exploitables.

Parce qu'un logiciel peut être fonctionnel, ergonomique, léger… et avoir un peu de caractère !

## À propos de l'auteur

SpySRT est une création de **[Sébastien Drouin](https://www.aetherium.fr/)**, designer graphique, concepteur web et formateur.

## Licence et distribution

SpySRT est distribué gratuitement (freeware), sans publicité, abonnement ni limitation de durée. Son utilisation est autorisée dans un cadre personnel comme professionnel, conformément aux conditions de sa licence **CC BY-ND 4.0**.

Son code source n'est pas distribué publiquement.

Ce dépôt est exclusivement consacré à la présentation et à la distribution de SpySRT. Les archives « Source code » générées automatiquement par GitHub contiennent uniquement les fichiers publics de présentation et de licence du dépôt, et non les sources de développement du logiciel.

Pour installer SpySRT, téléchargez `SpySRT-Setup-x64.exe` dans les fichiers joints à la dernière Release.

L'utilisateur demeure responsable du respect des droits relatifs aux contenus récupérés et des conditions d'utilisation des plateformes concernées.

SpySRT s'appuie sur plusieurs technologies open source, dont Tauri et Rust, dont les licences respectives sont conservées et respectées.

[Licence de SpySRT](./LICENSE.md) · [Licences des composants tiers](./THIRD-PARTY-LICENSES.md)
