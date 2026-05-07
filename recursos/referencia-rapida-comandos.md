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

## Fetch, Pull, Merge y Push

### Fetch

```bash
git fetch origin
```

Trae información nueva desde GitHub sin mezclar cambios.

### Pull

```bash
git pull origin develop
```

Trae cambios desde `develop` remoto y los mezcla en la rama actual.

### Merge

```bash
git merge nombre-rama
```

Mezcla una rama dentro de la rama actual.

### Push básico

```bash
git push
```

Sube cambios si la rama ya está conectada.

### Push de rama específica

```bash
git push origin nombre-rama
```

Sube una rama específica.

### Push con upstream

```bash
git push -u origin nombre-rama
```

Sube una rama nueva y la conecta al remoto.

### Push recomendado para ramas nuevas

```bash
git push -u origin HEAD
```

Sube la rama actual sin escribir su nombre.

### Eliminar rama remota

```bash
git push origin --delete nombre-rama
```

Elimina una rama remota en GitHub.

### Actualizar feature con develop

```bash
git switch feature/mi-rama
git fetch origin
git merge origin/develop
```

Forma corta:

```bash
git pull origin develop
```

### Integrar rama local en otra

```bash
git switch rama-que-recibe
git merge rama-que-entrega
```

### Resolver conflicto

```bash
git status
git add archivo.txt
git commit
```

### Cancelar merge con conflicto

```bash
git merge --abort
```

## Diferencias

```bash
git diff
git diff --staged
git diff main..develop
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
