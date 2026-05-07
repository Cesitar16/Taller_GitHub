# Comandos frecuentes de Git

En este documento encontrarás los comandos más usados al trabajar con un repositorio. La idea es entender para qué sirve cada uno y ver un ejemplo simple antes de pasar a flujos con ramas y trabajo colaborativo.

## `git init`

Crea un repositorio Git en la carpeta actual.

```bash
git init
```

## `git clone`

Copia un repositorio remoto a tu computadora.

```bash
git clone https://github.com/usuario/proyecto.git
```

## `git status`

Muestra el estado actual del repositorio: archivos modificados, archivos nuevos y cambios listos para commit.

```bash
git status
```

## `git add`

Agrega cambios al área de preparación para incluirlos en el próximo commit.

```bash
git add README.md
```

Para agregar todos los cambios:

```bash
git add .
```

## `git commit`

Guarda un punto de control con los cambios que están en staging.

```bash
git commit -m "Agrega contenido inicial al README"
```

## `git log`

Muestra el historial de commits del repositorio.

```bash
git log
```

## `git branch`

Lista las ramas existentes o crea una nueva rama.

Ver ramas:

```bash
git branch
```

Crear una rama:

```bash
git branch feature/mi-practica
```

## `git switch`

Sirve para cambiar de rama o crear una nueva y moverse a ella.

Cambiar de rama:

```bash
git switch main
```

Crear y cambiar a una nueva rama:

```bash
git switch -c feature/mi-practica
```

## `git push`

Sirve para subir commits locales a un repositorio remoto como GitHub.

```bash
git push origin main
```

Más abajo encontrarás una sección completa con variaciones de `git push`.

## `git pull`

Trae cambios del remoto y los integra en tu rama local.

```bash
git pull origin main
```

## `git remote -v`

Muestra los remotos configurados y sus direcciones.

```bash
git remote -v
```

## `git remote add origin`

Agrega un repositorio remoto con el nombre `origin`.

```bash
git remote add origin https://github.com/usuario/proyecto.git
```

## Idea clave

Un flujo básico muy común es:

```bash
git status
git add .
git commit -m "Describe el cambio"
git push origin nombre-rama
```

Entender bien estos comandos te dará una base sólida para avanzar a trabajo con ramas, merges y colaboración en GitHub.

## Variaciones de git push

`git push` sirve para subir commits locales a un repositorio remoto como GitHub.

Forma general:

```bash
git push <remoto> <rama>
```

Ejemplo:

```bash
git push origin main
```

Explicación:
`origin` es el nombre del remoto y `main` es la rama que se subirá.

### Variación 1: `git push`

Comando:

```bash
git push
```

Descripción:
Sube los commits de la rama actual al remoto configurado.

Caso de uso:
Cuando la rama local ya está conectada con una rama remota.

Ejemplo:

```bash
git add .
git commit -m "Actualizar documentación"
git push
```

Advertencia:
Si la rama no tiene upstream configurado, Git pedirá indicar el remoto y la rama.

### Variación 2: `git push origin main`

Comando:

```bash
git push origin main
```

Descripción:
Sube la rama local `main` al remoto `origin`.

Caso de uso:
Cuando quieres subir cambios directamente a `main`.

Advertencia:
En proyectos colaborativos no se recomienda trabajar directo en `main`.

### Variación 3: `git push origin develop`

Comando:

```bash
git push origin develop
```

Descripción:
Sube la rama local `develop` al remoto `origin`.

Caso de uso:
Cuando trabajas con GitFlow y quieres actualizar la rama de desarrollo en GitHub.

Advertencia:
En equipos, normalmente se actualiza `develop` mediante Pull Requests, no haciendo push directo.

### Variación 4: `git push origin feature/nombre-rama`

Comando:

```bash
git push origin feature/nombre-rama
```

Descripción:
Sube una rama específica al remoto.

Caso de uso:
Cuando creaste una rama de trabajo y quieres subirla para abrir un Pull Request.

Ejemplo:

```bash
git switch -c feature/login
git add .
git commit -m "Agregar login"
git push origin feature/login
```

### Variación 5: `git push -u origin feature/nombre-rama`

Comando:

```bash
git push -u origin feature/nombre-rama
```

Descripción:
Sube una rama nueva al remoto y la deja conectada con su rama remota.

Explicación:
`-u` significa `upstream`.

Caso de uso:
Cuando subes una rama por primera vez.

Después de usarlo, puedes ejecutar:

```bash
git push
git pull
```

sin escribir nuevamente `origin feature/nombre-rama`.

Ejemplo:

```bash
git switch -c feature/navbar
git push -u origin feature/navbar
```

### Variación 6: `git push -u origin HEAD`

Comando:

```bash
git push -u origin HEAD
```

Descripción:
Sube la rama actual al remoto usando el mismo nombre y la deja conectada.

Caso de uso:
Muy útil cuando estás parado en una rama nueva y no quieres escribir su nombre completo.

Ejemplo:

```bash
git switch -c feature/agregar-documentacion
git push -u origin HEAD
```

Explicación:
Git sube la rama actual `feature/agregar-documentacion` a GitHub y la conecta con el remoto.

Recomendación:
Este es uno de los mejores comandos para enseñar en talleres, porque reduce errores al escribir nombres largos de ramas.

### Variación 7: `git push origin rama-local:rama-remota`

Comando:

```bash
git push origin rama-local:rama-remota
```

Descripción:
Sube una rama local hacia una rama remota con otro nombre.

Caso de uso:
Cuando quieres que una rama local se publique en el remoto con un nombre diferente.

Ejemplo:

```bash
git push origin feature/login:feature/auth-login
```

Explicación:
La rama local `feature/login` se sube al remoto como `feature/auth-login`.

Advertencia:
No se recomienda para principiantes, porque puede causar confusión si no se entiende bien qué rama se está actualizando.

### Variación 8: `git push --all origin`

Comando:

```bash
git push --all origin
```

Descripción:
Sube todas las ramas locales al remoto `origin`.

Caso de uso:
Puede servir en migraciones o respaldos completos.

Advertencia:
No se recomienda en talleres ni en proyectos normales, porque puede subir ramas innecesarias o desordenadas.

### Variación 9: `git push origin --tags`

Comando:

```bash
git push origin --tags
```

Descripción:
Sube todos los tags locales al remoto.

Caso de uso:
Cuando el proyecto usa tags para marcar versiones.

Ejemplo:

```bash
git tag v1.0.0
git push origin --tags
```

Debe aclararse que para subir un tag específico se puede usar:

```bash
git push origin v1.0.0
```

### Variación 10: `git push origin --delete nombre-rama`

Comando:

```bash
git push origin --delete nombre-rama
```

Descripción:
Elimina una rama remota en GitHub.

Caso de uso:
Después de que una rama ya fue fusionada mediante Pull Request.

Ejemplo:

```bash
git push origin --delete feature/login
```

Advertencia:
No elimina tu rama local. Para eliminar la rama local se usa:

```bash
git branch -d feature/login
```

### Variación 11: `git push --force`

Comando:

```bash
git push --force
```

Descripción:
Fuerza la subida de tus cambios aunque el historial remoto sea diferente.

Caso de uso:
Solo en situaciones específicas donde sabes exactamente lo que estás haciendo.

Advertencia fuerte:
Puede sobrescribir cambios de otras personas y causar pérdida de trabajo. No se recomienda para principiantes.

### Variación 12: `git push --force-with-lease`

Comando:

```bash
git push --force-with-lease
```

Descripción:
Fuerza el push, pero antes verifica si alguien más subió cambios al remoto.

Caso de uso:
Cuando necesitas forzar un push, pero quieres una opción más segura que `--force`.

Advertencia:
Aunque es más seguro que `--force`, igual debe usarse con cuidado.

## Comandos `push` recomendados para este taller

```bash
git push
```

Uso:
Subir cambios cuando la rama ya está conectada.

```bash
git push origin nombre-rama
```

Uso:
Subir una rama específica.

```bash
git push -u origin nombre-rama
```

Uso:
Subir una rama nueva y conectarla al remoto.

```bash
git push -u origin HEAD
```

Uso:
Subir la rama actual sin escribir su nombre. Recomendado para principiantes.

```bash
git push origin --delete nombre-rama
```

Uso:
Eliminar una rama remota después del merge.
