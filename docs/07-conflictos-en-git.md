# Conflictos en Git

Los conflictos son situaciones en las que Git no puede decidir automáticamente qué cambio debe conservar. Son normales en trabajo colaborativo y aprender a resolverlos es parte importante del uso de Git.

## ¿Qué es un conflicto en Git?

Es un choque entre cambios incompatibles, normalmente cuando dos ramas modifican la misma línea o una parte muy cercana de un mismo archivo.

## ¿Cómo se genera un conflicto?

Un caso típico es este:

1. Persona A modifica una línea en la rama `develop`.
2. Persona B modifica esa misma línea en la rama `feature/login`.
3. Luego intentan hacer merge entre ambas ramas.
4. Git detecta que no puede decidir cuál versión dejar.

## Ejemplo simple

Supongamos que el archivo tenía esta línea:

```text
Este texto será modificado por dos ramas diferentes.
```

Una rama la cambia así:

```text
Este texto fue modificado por la rama develop.
```

Y otra rama la cambia así:

```text
Este texto fue modificado por la rama feature.
```

Al intentar unirlas, puede aparecer un conflicto.

## Cómo se ve un conflicto

Git suele marcarlo de esta manera:

```text
<<<<<<< HEAD
Este texto fue modificado por la rama actual.
=======
Este texto fue modificado por la otra rama.
>>>>>>> nombre-rama
```

## Qué significa cada marca

- `<<<<<<< HEAD`: inicio del cambio actual, es decir, de la rama en la que estás parado.
- `=======`: separador entre ambas versiones.
- `>>>>>>> nombre-rama`: final del cambio entrante, es decir, de la otra rama que estás intentando mezclar.

## Conflictos relacionados con fetch, pull y merge

- `git fetch` no genera conflictos porque no mezcla cambios.
- `git merge` sí puede generar conflictos porque intenta integrar cambios.
- `git pull` también puede generar conflictos porque internamente hace `fetch + merge`.

Ejemplo con `merge`:

```bash
git merge feature/login
```

Puede generar conflicto si `feature/login` y la rama actual editaron las mismas líneas.

Ejemplo con `pull`:

```bash
git pull origin develop
```

Puede generar conflicto porque intenta mezclar `origin/develop` en la rama actual.

## Qué hacer si aparece un conflicto después de pull o merge

Primero ejecuta:

```bash
git status
```

Luego:
Git mostrará qué archivos están en conflicto.

Después:
Abre los archivos y busca las marcas:

```text
<<<<<<< HEAD
=======
>>>>>>> nombre-rama
```

Explicación:

- Lo que está bajo `HEAD` corresponde a la versión de la rama actual.
- Lo que está bajo la otra rama corresponde al cambio entrante.

Opciones:

- Aceptar cambio actual.
- Aceptar cambio entrante.
- Combinar ambos cambios.
- Cancelar el merge.

Comando para cancelar:

```bash
git merge --abort
```

Para finalizar la resolución:

```bash
git add archivo.txt
git commit
```

## Opciones al resolver un conflicto

Cuando aparece un conflicto, normalmente puedes elegir una de estas opciones:

- Aceptar cambio actual.
- Aceptar cambio entrante.
- Combinar ambos cambios manualmente.
- Cancelar el merge con `git merge --abort`.

## Pasos para resolver un conflicto manualmente

1. Revisa qué archivos quedaron en conflicto con `git status`.
2. Abre el archivo afectado.
3. Lee las marcas de conflicto.
4. Decide qué contenido conservar.
5. Borra las marcas `<<<<<<<`, `=======` y `>>>>>>>`.
6. Guarda el archivo.
7. Agrega el archivo resuelto con `git add archivo`.
8. Crea el commit final del merge.

Ejemplo:

```bash
git status
git add conflicto.txt
git commit
```

## Comandos útiles durante conflictos

### `git status`

Muestra qué archivos están en conflicto.

```bash
git status
```

### `git diff`

Permite revisar diferencias y entender mejor el choque entre cambios.

```bash
git diff
```

### `git add archivo`

Marca un archivo como resuelto una vez que lo editaste correctamente.

```bash
git add conflicto.txt
```

### `git commit`

Confirma la resolución del conflicto.

```bash
git commit -m "Resuelve conflicto en conflicto.txt"
```

### `git merge --abort`

Cancela el proceso de merge y vuelve al estado anterior.

```bash
git merge --abort
```

## Buenas prácticas para evitar conflictos

- Haz `pull` o `fetch` con frecuencia.
- Mantén tus ramas actualizadas.
- No acumules demasiados cambios antes de integrarlos.
- Habla con tu equipo si varias personas editarán el mismo archivo.
- Revisa tu Pull Request antes de integrarlo.

## Idea final

Resolver conflictos no es señal de fracaso. Es parte normal del trabajo colaborativo. Lo importante es revisar con calma, entender ambas versiones y dejar el archivo en un estado correcto.
