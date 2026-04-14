# Welcome to the Eadkp wiki!

Eadkp, pour *Epsilon Application Development Kit Plus*,
est un ensemble d’outils visant à faciliter le développement en Rust d’applications externes pour les calculatrices NumWorks.
En fournissant de lourd abstractions, fonctionnalités et outils de développement.

Tout d’abord, il faut bien différencier Eadkp / EADKP de `eadkp`.
Eadkp avec un « E » majuscule (ou EADKP) désigne l’ensemble des outils,
tandis que `eadkp` avec un « e » minuscule est le nom de la bibliothèque Rust qui constitue le cœur de cet écosystème.

À l’image de React (le framework) et `react` (la bibliothèque JavaScript), il existe Eadkp (l’ensemble d’outils / framework) et `eadkp` (la bibliothèque Rust).

Cette documentation traite de l’ensemble des outils Eadkp, et pas uniquement de la bibliothèque `eadkp`.
Cependant, la documentation de `eadkp` y est également incluse, et les deux sont étroitement liées.


## Getting Started

Commencez un projet et apprenez à utiliser Eadkp en suivant les guides suivants :

- [Quick Start](./Quick-Start)
- [Export & Compilation](./Compilation)
- [Simulator](./Simulator)
- [Install on your calculator](https://yaya-cout.github.io/Nwagyu/guide/help/how-to-install.html)

## eadkp

`eadkp` est la bibliothèque Rust qui constitue le cœur d’Eadkp. C’est ici que se trouve la majeure partie de la logique.

Elle interagit directement avec l’ABI d’[Epsilon](Glossary-Epsilon) et fournit des abstractions pour faciliter le développement, comme :

* des wrappers pour les types de l’ABI
* des fonctions pour interagir avec le système de fichiers
* des fonctions pour gérer les événements d’entrée utilisateur (déjà présentes, mais améliorées)
* un système d’images et de formats d’images (l’utilisation des images étant à l’origine complexe avec l’ABI d’Epsilon)
* l’accès aux données de la batterie
* des scripts de build (nécessaires notamment pour les images)
* et bien plus encore

Le simulateur et l’export sont des fonctionnalités relevant d’Eadkp (plus précisément de la CLI, donc du template).

Pour plus de documentation sur `eadkp`, consultez le [README du dépôt](https://github.com/Oignontom8283/eadkp).

> [!NOTE]
> Les éléments relevant de la documentation de `eadkp` (participation, technologies, etc.) sont voués à être déplacés ici.
> Je déconseille donc de rédiger tout élément contenant un lien vers cette documentation afin d’éviter les liens morts.


## Template

Le [template](https://github.com/Oignontom8283/eadkp_template) est le deuxième élément majeur d’Eadkp.

Il s’agit d’un dépôt GitHub template qui fournit une base upgradable pour créer des NEA avec Eadkp.

Il inclut :

* un projet Cargo préconfiguré pour utiliser `eadkp`
* une CLI pour simplifier les commandes d’export en [NWA](Glossary-NWA), de lancement du simulateur, etc.
* la possibilité de tester votre application directement dans le simulateur officiel de NumWorks
* un environnement de développement dockerisé incluant de nombreuses dépendances nécessaires (notamment pour le simulateur 😮‍💨)
* des scripts pour simplifier l’utilisation de Docker et du simulateur
* la compatibilité avec cargo-generate
* un script distant de création de projet (fonctionnant de manière similaire à `npx create-react-app`, et proche de cargo-generate, mais avec des fonctionnalités supplémentaires)
* un système de mise à jour des scripts, de la CLI, de la base docker-compose, etc., afin d’éviter de devoir mettre à jour les fichiers manuellement lors de l’ajout de nouvelles fonctionnalités

Il est utilisé par le [guide de démarrage rapide](./Quick-Start) pour simplifier la création de projets et l’utilisation d’Eadkp.

Il est également possible de démarrer un projet sans passer par le script distant, par exemple via cargo-generate, le bouton « Use this template » de GitHub, ou même en clonant directement le dépôt.
**Quelle que soit la méthode utilisée (à part le script distant et cargo-generate), vous devrez lancer le script `bootstrap.sh` pour initialiser le projet.**


## Glossary

- [Epsilon](Glossary-Epsilon)
- [eadk](Glossary-eadk)
- [NEA](Glossary-NEA)
- [NWA](Glossary-NWA)