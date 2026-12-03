# Aggio Assistant pour AutoCAD

[![Dernière version](https://img.shields.io/github/v/release/Aggio-Labs/AggioAssistant-forAutocad?label=T%C3%A9l%C3%A9charger)](https://github.com/Aggio-Labs/AggioAssistant-forAutocad/releases/latest)
[![Guide de l'utilisateur](https://img.shields.io/badge/Docs-Guide%20de%20l'utilisateur-f08927)](https://aggio-labs.github.io/AggioAssistant-forAutocad.docs/fr/index.html)
[![Licence](https://img.shields.io/badge/Licence-GPL%20v3-blue.svg)](LICENSE)

[English](README.md) | **Français**

Aggio Assistant est un plug-in gratuit pour AutoCAD qui vous permet d'interroger **Claude** sur AutoCAD, AutoLISP et votre dessin, dans une palette à côté. Il lit le dessin, et ne le modifie pour vous qu'une fois chaque changement approuvé, annulé par un seul `U`.

> [!WARNING]
> **Aggio Assistant est en plein développement.** Il peut changer d'une version à l'autre, et certaines choses peuvent ne pas marcher comme décrit. Si vous l'installez, c'est à vos risques.

**[Télécharger Aggio Assistant](https://github.com/Aggio-Labs/AggioAssistant-forAutocad/releases/latest)** &nbsp;·&nbsp; **[Lire le Guide de l'utilisateur](https://aggio-labs.github.io/AggioAssistant-forAutocad.docs/fr/index.html)**

&nbsp;

## Ce qu'il fait

- **Questions sur votre dessin** - sélectionnez des objets et demandez ce qu'ils sont, comptez-les, vérifiez leurs calques, trouvez ce qui cloche.
- **Un changement, sur votre accord** - il montre d'abord chaque changement sur une carte, les objets en surbrillance : cliquez sur *Allow* ou *Deny*. Un `U` l'annule.
- **Questions sur AutoCAD et AutoLISP** - commandes, réglages, routines.
- **Votre propre Claude** - il utilise votre propre compte Claude par Claude Code, jamais une clé d'API, et ne change rien sans votre clic. Il n'enregistre, ne trace ni n'ouvre jamais de fichier.
- **Fonctionne avec DynALisp** - avec [DynALisp](https://github.com/samagior/DynALisp), il connaît aussi ses matériaux, assemblages et préréglages.

## Ce qu'il faut

- **AutoCAD 2025 ou plus récent** sous Windows (64 bits), ou l'un de ses verticaux (AutoCAD Architecture...). AutoCAD LT ne peut pas le faire tourner.
- **[Claude Code](https://claude.com/claude-code)**, connecté avec votre propre compte Claude, et une connexion internet. La palette vous aide à l'installer.

## Installer

1. Fermez AutoCAD.
2. Téléchargez `AggioLabsAssistant-AutoCAD-Setup-<version>.exe` depuis la [dernière version](https://github.com/Aggio-Labs/AggioAssistant-forAutocad/releases/latest) et lancez-le. Il s'installe pour votre utilisateur Windows seulement, sans droits d'administrateur.
3. Démarrez AutoCAD. S'il demande s'il faut charger Aggio Assistant, choisissez **Toujours charger**.

Windows peut avertir d'un éditeur inconnu (le setup n'est pas encore signé) : cliquez sur **Informations complémentaires**, puis **Exécuter quand même**.

## Premiers pas

Ouvrez l'onglet **Aggio Assistant** du ruban et cliquez sur **Aggio Assistant**, ou tapez `AGLBASSISTANT`. La première fois, la palette propose d'installer Claude Code, puis de vous connecter.

| Commande | Ce qu'elle fait |
| --- | --- |
| `AGLBASSISTANT` | Ouvre la palette |
| `AGLBINFO` | Votre version, Claude Code, et si une nouvelle version est sortie |
| `AGLBHELP` | Ouvre l'aide |

## Mises à jour

`AGLBINFO` vous dit quand une nouvelle version est sortie, avec le lien de son setup : fermez AutoCAD et lancez-le. Vos conversations et réglages sont gardés. Chaque [version](https://github.com/Aggio-Labs/AggioAssistant-forAutocad/releases) dit ce qui a changé.

## Désinstaller

Désinstallez Aggio Assistant depuis **Paramètres > Applications** de Windows. Il retire le plug-in, sa dernière conversation et ses réglages. Claude Code et votre compte Claude restent.

## Aide et idées

- Lisez le [Guide de l'utilisateur](https://aggio-labs.github.io/AggioAssistant-forAutocad.docs/fr/index.html).
- Un problème, une idée ? Ouvrez un [ticket](https://github.com/Aggio-Labs/AggioAssistant-forAutocad/issues) : dites ce que vous avez fait et ce qui s'est passé, et collez ce que montre `AGLBINFO`.

&nbsp;

## Programmeurs et testeurs

Vous voulez lire le code, le construire, ou essayer les derniers changements par un `git pull` ? Allez sur **[AggioAssistant-forAutocad.bundle](https://github.com/Aggio-Labs/AggioAssistant-forAutocad.bundle)**, le dépôt source : il se clone directement dans le dossier des plug-ins d'AutoCAD. Ses [docs développeur](https://aggio-labs.github.io/AggioAssistant-forAutocad.docs/dev/) (en anglais) expliquent le code.

## Licence

Aggio Assistant est un logiciel libre d'Aggio Labs, publié sous la [GNU GPL v3](LICENSE). Claude et Claude Code sont des produits d'Anthropic, utilisés sous votre propre compte et vos propres conditions.
