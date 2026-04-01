# Quick Start

Créer un nouveau projet propulsé par Eadkp.

## Prérequis
- Docker (Sur Windows, installer Docker Desktop sur Windows et pas dans WSL)
- Git (Sur Windows, installer Git dans WSL)

## Création

Pour simplifier la création d'un projet, nous allons utiliser un script d'automatisation qui va construire un projet de base pour nous.

```bash
bash <(curl -s https://raw.githubusercontent.com/Oignontom8283/eadkp_template/main/bootstrap.sh) --name "my_app"
```
```bash
cd my_app
```

> [!IMPORTANT]
> Sur Windows, utiliser WSL et exécuter les commandes dans WSL.

## Lancement

Le projet de base utilise Docker pour faciliter l'installation de l'environnement nécessaire au fonctionnement de l'application.

```bash
chmod +x ./start.sh
```
```bash
./start.sh
```

> [!NOTE]
> Le Docker embarque de nombreuses dépendances, il va prendre du temps à se construire la première fois. Soyez patient.

## Accès à l'application

Une fois le conteneur Docker lancé, pour commencer à développer vous devez entrer dans le conteneur.

### VSCode

Sur votre OS, (pas dans WSL si vous êtes sous Windows) ouvrez VSCode.

Télécharger le pack d'extension [Remote Development](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.vscode-remote-extensionpack).

Dans le nouvel onglet sur la gauche, cliquez droit sur votre conteneur Docker et cliquez sur "Join du Visual Studio Code".

![illustration](./assets/Quick-Start_dev-container.png)

Vous pouvez maintenant travailler dans votre conteneur Docker comme si vous travailliez sur votre machine locale.

### Terminal

Dans votre terminal, utilisez le script d'accès au conteneur Docker.

```bash
chmod +x ./shell.sh
```
```bash
./shell.sh
```

## Prochaines étapes

- [Compiler/exporter votre application](./FR-Compilation)
- [Simulateur en local](./FR-Simulator)
