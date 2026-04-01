# Simulateur

Nous allons voir comment lancer le simulateur de la calculatrice NumWorks en local, afin de pouvoir tester votre application sans avoir besoin de la transférer sur votre calculatrice.

## Prérequis
- [Quick Start](./FR-Quick-Start)

## Lancement du simulateur

> [!IMPORTANT]
> Vous devez utiliser le terminal de votre OS (Pas le terminal d'un IDE)

Assurez-vous d'être dans le conteneur Docker.

```bash
chmod +x ./shell.sh
```

```bash
./shell.sh
```

Puis lancez le simulateur avec la commande suivante :

```bash
just sim
```

> [!NOTE]
> À la première utilisation, le script va télécharger le simulateur officiel de NumWorks et le compiler. Cela peut prendre beaucoup de temps, soyez patient.

Une fenêtre devrait s'ouvrir avec le simulateur de la calculatrice NumWorks. Vous pouvez maintenant tester votre application dans le simulateur.

Cela devrait ressembler à ceci :
![illustration](./assets/Simulator_final.png)
