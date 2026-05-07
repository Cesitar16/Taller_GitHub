# Buenas prácticas para trabajar con Git y GitHub

Estas prácticas ayudan a mantener el trabajo ordenado, reducir errores y facilitar la colaboración con otras personas.

## No trabajar directamente en `main`

Usa `main` como una rama estable. Para cambios nuevos, crea ramas de trabajo y luego integra los cambios mediante merge o Pull Request.

## Usar ramas con nombres claros

El nombre de una rama debe indicar su propósito.

Ejemplos:

```text
feature/agregar-ejemplos
fix/corregir-readme
docs/mejorar-guia-inicial
```

## Hacer commits pequeños

Un commit pequeño es más fácil de entender, revisar y revertir si algo sale mal.

## Escribir mensajes de commit descriptivos

El mensaje debe explicar qué se hizo.

Ejemplos recomendados:

```text
Agrega guía de configuración global de Git
Corrige ejemplo de git push en comandos frecuentes
```

## Buenas prácticas con fetch, pull, merge y push

### Antes de empezar a trabajar

```bash
git switch develop
git pull origin develop
```

Explicación:
Primero actualiza la rama base para crear ramas nuevas desde una versión reciente.

### Para crear una rama nueva

```bash
git switch -c feature/nombre-tarea
```

Explicación:
Cada tarea debería tener su propia rama.

### Antes de hacer commit

```bash
git status
git diff
```

Explicación:
Sirve para revisar qué archivos cambiaron y evitar subir cambios por error.

### Para actualizar una rama feature con develop

```bash
git switch feature/nombre-tarea
git fetch origin
git merge origin/develop
```

Forma corta:

```bash
git pull origin develop
```

Explicación:
Esto reduce conflictos grandes al mantener la rama actualizada.

### Para subir una rama nueva

```bash
git push -u origin HEAD
```

Explicación:
Sube la rama actual a GitHub y la conecta al remoto.

### Evitar push directo a main

Explicación:
En proyectos colaborativos, `main` debería protegerse y actualizarse mediante Pull Requests.

### Evitar `git push --force`

Explicación:
Puede sobrescribir cambios de otras personas.

### Si realmente necesitas forzar

```bash
git push --force-with-lease
```

Explicación:
Es más seguro que `--force`, pero igual debe usarse con cuidado.

### Borrar ramas remotas después del merge

```bash
git push origin --delete feature/nombre-rama
```

Explicación:
Ayuda a mantener limpio el repositorio remoto.

## Revisar cambios con `git status` y `git diff`

Antes de hacer `add` o `commit`, revisa qué cambió realmente.

```bash
git status
git diff
```

## No subir secretos como `.env`, tokens, claves API o contraseñas

Información sensible no debe quedar en el repositorio. Usa `.gitignore` y revisa siempre lo que estás subiendo.

## Usar Pull Requests

Los Pull Requests ayudan a revisar cambios antes de integrarlos, dejan evidencia del trabajo y ordenan la colaboración.

## Mantener ramas actualizadas

Si tu rama vive varios días, conviene traer cambios desde la rama base para evitar conflictos grandes al final.

```bash
git switch feature/agregar-documentacion
git fetch origin
git merge origin/develop
```

## Borrar ramas que ya fueron fusionadas

Cuando una rama ya cumplió su propósito, conviene eliminarla para mantener el repositorio ordenado.

```bash
git branch -d feature/agregar-documentacion
git push origin --delete feature/agregar-documentacion
```

## Recomendación general

Trabajar ordenadamente en Git no significa hacerlo más lento. Al contrario: estas prácticas reducen retrabajo y hacen más simple colaborar en equipo.
