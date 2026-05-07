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

## Hacer `pull` antes de empezar

Antes de trabajar, actualiza tu rama para evitar sorpresas y disminuir la posibilidad de conflictos.

```bash
git pull origin develop
```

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
git fetch
git merge origin/develop
```

## Borrar ramas que ya fueron fusionadas

Cuando una rama ya cumplió su propósito, conviene eliminarla para mantener el repositorio ordenado.

```bash
git branch -d feature/agregar-ejemplos
```

## Recomendación general

Trabajar ordenadamente en Git no significa hacerlo más lento. Al contrario: estas prácticas reducen retrabajo y hacen más simple colaborar en equipo.
