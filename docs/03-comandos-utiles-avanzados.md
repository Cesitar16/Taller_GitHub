# Comandos útiles y un poco más avanzados

Este documento reúne comandos que no siempre se usan al principio, pero que ayudan mucho a entender cambios, traer trabajo de otras ramas y corregir errores pequeños sin entrar todavía en temas demasiado complejos.

## `git diff`

Muestra diferencias entre tu archivo actual y la última versión confirmada.

```bash
git diff
```

## `git diff --staged`

Muestra diferencias de lo que ya agregaste con `git add` y está listo para commit.

```bash
git diff --staged
```

## `git diff rama1..rama2`

Compara dos ramas para ver qué cambia entre ellas.

```bash
git diff main..develop
```

## `git fetch`

Trae cambios del repositorio remoto, pero no los mezcla automáticamente en tu rama actual.

```bash
git fetch
```

## `git merge`

Integra cambios de otra rama dentro de la rama en la que estás parado.

```bash
git merge develop
```

## `git pull origin nombre-rama`

Trae cambios desde una rama específica del remoto y los integra.

```bash
git pull origin develop
```

## `git merge origin/develop`

Después de hacer `git fetch`, este comando mezcla en tu rama local lo que viene de `origin/develop`.

```bash
git fetch
git merge origin/develop
```

## `git stash`

Guarda temporalmente cambios no confirmados para dejar el directorio limpio.

```bash
git stash
```

## `git stash pop`

Recupera los cambios guardados más recientemente con `stash`.

```bash
git stash pop
```

## `git restore`

Revierte cambios en un archivo que aún no han sido confirmados.

```bash
git restore notas.txt
```

## `git restore --staged`

Saca un archivo del área de staging sin borrar los cambios del archivo.

```bash
git restore --staged notas.txt
```

## `git commit --amend`

Permite corregir el último commit, por ejemplo si olvidaste agregar un archivo o quieres mejorar el mensaje.

```bash
git commit --amend -m "Corrige el mensaje del último commit"
```

Usa este comando con cuidado si ya hiciste `push`.

## `git branch -d`

Borra una rama local solo si ya fue fusionada.

```bash
git branch -d feature/mi-practica
```

## `git branch -D`

Fuerza el borrado de una rama local aunque no haya sido fusionada.

```bash
git branch -D feature/experimento
```

## `git log --oneline --graph --all`

Muestra el historial resumido, con una vista visual de ramas y merges.

```bash
git log --oneline --graph --all
```

## `git blame`

Indica qué commit modificó cada línea de un archivo y quién hizo ese cambio.

```bash
git blame README.md
```

## `git revert`

Crea un nuevo commit que deshace los efectos de un commit anterior, sin borrar el historial.

```bash
git revert abc1234
```

## Traer cambios de otras ramas

Un caso muy común es estar trabajando en una rama `feature/...` y necesitar traer cambios que ya se hicieron en `develop`.

### Opción recomendada para principiantes

1. Cambia a tu rama de trabajo.
2. Trae la información más reciente del remoto.
3. Mezcla los cambios de `develop` en tu rama.

```bash
git switch feature/login-simple
git fetch
git merge origin/develop
```

### Otra opción si trabajas todo en local

Si tu rama `develop` local ya está actualizada:

```bash
git switch feature/login-simple
git merge develop
```

### ¿Para qué sirve esto?

Sirve para:

- Mantener tu rama al día.
- Detectar conflictos antes del final.
- Evitar que tu Pull Request quede muy desactualizado.

## Recomendación práctica

Antes de hacer merge, ejecuta:

```bash
git status
git diff
```

Eso te ayudará a entender mejor qué está pasando antes de combinar cambios.
