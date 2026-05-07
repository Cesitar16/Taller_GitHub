# Referencia rápida de comandos

Esta hoja resume comandos útiles del taller para tenerlos a mano durante la práctica.

## Configuración

```bash
git --version
git config --global user.name "Tu Nombre"
git config --global user.email "tu.correo@ejemplo.com"
git config --global init.defaultBranch main
git config --global --list
```

## Ciclo básico

```bash
git status
git add .
git commit -m "Describe el cambio"
git push origin nombre-rama
```

## Ramas

```bash
git branch
git switch main
git switch -c feature/nueva-rama
git branch -d feature/nueva-rama
```

## Traer cambios

```bash
git fetch
git pull origin develop
git merge develop
git merge origin/develop
```

## Diferencias

```bash
git diff
git diff --staged
git diff main..develop
```

## Conflictos

```bash
git status
git diff
git add archivo
git commit
git merge --abort
```

## Historial

```bash
git log
git log --oneline --graph --all
git blame README.md
git revert abc1234
```

## Consejo rápido

Si tienes dudas, revisa primero:

```bash
git status
```

Ese comando suele darte la mejor pista sobre qué está ocurriendo en tu repositorio.
