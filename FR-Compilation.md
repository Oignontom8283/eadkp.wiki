# Compilation

Nous allons voir comment compiler votre application, plus précisément l'exporter en package `.nwa` (format d'application pour calculatrice NumWorks).

## Prérequis
- [Quick Start](./FR-Quick-Start)

## Compilation

> [!NOTE]
> Pour compiler votre application, vous devez être dans le conteneur Docker.

Pour compiler, le projet de base fournit un `justfile` (équivalent d'un `Makefile`) qui contient des commandes pour compiler votre application.

### Exporter votre application (Compile pour la cible matérielle et exporte le package `.nwa` dans le dossier `build/`).
```bash
just export
```

### Build (Compile pour la cible matérielle sans exporter)
```bash
just build
```

### Check (Vérifie que votre code compile pour la cible matérielle sans exporter)
```bash
just check
```

### clean (Supprime les fichiers de build)
```bash
just clean
```

### clear (Supprime les fichiers de build, les exports et le simulateur)
```bash
just clear
```
