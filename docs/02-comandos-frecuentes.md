# Comandos frecuentes de Git

En este documento encontrarás los comandos más usados al trabajar con un repositorio. La idea es entender para qué sirve cada uno y ver un ejemplo simple.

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

Envía los commits locales al repositorio remoto.

```bash
git push origin main
```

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
