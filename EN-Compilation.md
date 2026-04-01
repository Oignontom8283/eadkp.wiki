# Compilation

We will see how to compile your application, more specifically how to export it as a `.nwa` package (application format for NumWorks calculators).

## Prerequisites
- [Quick Start](./EN-Quick-Start)

## Compilation

> [!NOTE]
> To compile your application, you must be inside the Docker container.

To compile, the base project provides a `justfile` (equivalent to a `Makefile`) that contains commands to compile your application.

### Export your application (Compiles for the hardware target and exports the `.nwa` package into the `build/` folder)
```bash
just export
```

### Build (Compiles for the hardware target without exporting)
```bash
just build
```

### Check (Verifies that your code compiles for the hardware target without exporting)
```bash
just check
```

### clean (Removes build files)
```bash
just clean
```

### clear (Removes build files, exports, and simulator files)
```bash
just clear
```
