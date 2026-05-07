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

## Traer cambios entre ramas: fetch, pull y merge

Cuando quieres traer cambios desde una rama X hacia una rama Y, debes estar parado en la rama que recibirá los cambios.

Regla mental:

```txt
Estoy en la rama que RECIBE los cambios.
Luego hago merge de la rama que ENTREGA los cambios.
```

Ejemplo:

```bash
git switch develop
git merge feature/navbar
```

Explicación:
La rama `develop` recibe los cambios de `feature/navbar`.

## `git fetch`

Comando base:

```bash
git fetch origin
```

Descripción:
`git fetch` trae información actualizada del repositorio remoto, pero no modifica tus archivos ni mezcla cambios automáticamente.

Explicación simple:
Es como decirle a Git: "revisa qué hay nuevo en GitHub, pero todavía no mezcles nada en mi rama".

Casos de uso:

- Ver si hay cambios nuevos en GitHub sin alterar tu trabajo local.
- Actualizar referencias remotas como `origin/main` u `origin/develop`.
- Prepararse antes de hacer un `merge` desde una rama remota.
- Revisar diferencias antes de decidir si mezclar cambios.

Ejemplo práctico:

```bash
git fetch origin
git diff develop..origin/develop
```

Explicación:
Primero se actualiza la información desde GitHub y luego se revisan diferencias entre `develop` local y `origin/develop`.

Otro ejemplo:

```bash
git fetch origin
git log develop..origin/develop --oneline
```

Explicación:
Muestra commits que existen en `origin/develop`, pero aún no están en tu rama `develop` local.

Debe quedar claro:
`fetch` por sí solo no actualiza tu rama local. Solo actualiza la información que Git tiene sobre el remoto.

## `git merge`

Comando base:

```bash
git merge nombre-rama
```

Descripción:
`git merge` integra los cambios de otra rama dentro de la rama en la que estás parado actualmente.

Ejemplo local:

```bash
git switch develop
git merge feature/login
```

Explicación:
La rama `develop` recibe los cambios de `feature/login`.

Casos de uso:

- Integrar una rama `feature` dentro de `develop`.
- Actualizar tu rama con cambios de otra rama local.
- Unir trabajo terminado después de revisarlo.
- Traer cambios de una rama remota usando `origin/nombre-rama`.

Ejemplo con rama remota:

```bash
git switch feature/login
git fetch origin
git merge origin/develop
```

Explicación:
La rama `feature/login` recibe los cambios más recientes de `develop` desde GitHub.

Advertencia:
`merge` puede generar conflictos si ambas ramas modificaron la misma parte de un archivo.

## `git pull`

Comando base:

```bash
git pull
```

Descripción:
`git pull` trae cambios desde el remoto y los mezcla automáticamente en tu rama actual.

Idea clave:

```txt
git pull = git fetch + git merge
```

Ejemplo:

```bash
git pull origin develop
```

Explicación:
Trae los cambios de `origin/develop` y los mezcla en la rama actual.

Casos de uso:

- Actualizar rápidamente tu rama local con cambios del remoto.
- Traer cambios de `develop` hacia tu rama actual.
- Sincronizar tu rama antes de empezar a trabajar.
- Actualizar `main` o `develop` desde GitHub.

Ejemplo para actualizar `develop`:

```bash
git switch develop
git pull origin develop
```

Explicación:
Actualiza tu rama local `develop` con los últimos cambios de GitHub.

Ejemplo para actualizar una feature con develop:

```bash
git switch feature/login
git pull origin develop
```

Explicación:
Trae los cambios de `develop` remoto y los mezcla en `feature/login`.

Advertencia:
Como `pull` mezcla automáticamente, puede generar conflictos igual que `merge`.

Recomendación didáctica:
Para principiantes, primero conviene enseñar `fetch + merge` para que entiendan qué ocurre. Después se puede mostrar `pull` como forma corta.

## Comparación rápida: fetch vs pull vs merge

| Comando | Qué hace | Modifica archivos locales | Mezcla cambios automáticamente | Caso de uso recomendado |
| --- | --- | --- | --- | --- |
| `git fetch origin` | Trae información nueva del remoto | No | No | Revisar cambios antes de integrarlos |
| `git merge nombre-rama` | Integra otra rama en la rama actual | Sí | Sí | Traer cambios de una rama a otra |
| `git pull origin rama` | Trae cambios del remoto y los mezcla | Sí | Sí | Actualizar rápido una rama local |
| `git push origin rama` | Sube commits locales al remoto | No | No | Enviar cambios a GitHub |

## Casos prácticos: traer cambios de una rama X hacia una rama Y

### Caso 1: traer cambios de una rama local a otra rama local

Objetivo:
Traer cambios de `feature/login` hacia `develop`.

Comandos:

```bash
git switch develop
git merge feature/login
```

Explicación:
`develop` recibe los cambios de `feature/login`.

Uso típico:
Cuando una funcionalidad ya está lista y quieres integrarla a la rama de desarrollo.

### Caso 2: actualizar una rama feature con los últimos cambios de develop remoto

Objetivo:
Traer cambios de `origin/develop` hacia `feature/login`.

Comandos recomendados:

```bash
git switch feature/login
git fetch origin
git merge origin/develop
```

Explicación:
Tu rama `feature/login` recibe los cambios más recientes de `develop` desde GitHub.

Uso típico:
Cuando otros compañeros ya integraron cambios a `develop` y tú necesitas actualizar tu rama antes de continuar o antes de abrir un Pull Request.

Forma corta:

```bash
git switch feature/login
git pull origin develop
```

Explicación:
Hace lo mismo de forma más directa: trae `origin/develop` y lo mezcla en tu rama actual.

### Caso 3: traer cambios de main hacia develop

Objetivo:
Traer cambios de `origin/main` hacia `develop`.

Comandos:

```bash
git switch develop
git fetch origin
git merge origin/main
```

Explicación:
`develop` recibe cambios que están en `main`.

Uso típico:
Cuando `main` tiene cambios importantes que todavía no existen en `develop`.

### Caso 4: integrar develop hacia main

Objetivo:
Pasar cambios ya probados desde `develop` hacia `main`.

Comandos locales de referencia:

```bash
git switch main
git pull origin main
git merge develop
git push origin main
```

Explicación:
`main` recibe los cambios de `develop` y luego se sube a GitHub.

Aclaración importante:
En proyectos colaborativos, esto se recomienda hacer mediante Pull Request en GitHub, no directamente desde la terminal.

Pull Request recomendado:

```txt
develop → main
```

### Caso 5: actualizar main desde GitHub

Objetivo:
Actualizar tu rama local `main` con lo último del remoto.

Comandos:

```bash
git switch main
git pull origin main
```

Explicación:
Tu rama local `main` queda sincronizada con `origin/main`.

Uso típico:
Antes de crear una nueva rama desde `main` o antes de revisar la versión estable del proyecto.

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

## Recomendación práctica

Antes de hacer merge, ejecuta:

```bash
git status
git diff
```

Eso te ayudará a entender mejor qué está pasando antes de combinar cambios.
