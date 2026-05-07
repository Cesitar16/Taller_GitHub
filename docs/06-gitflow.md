# GitFlow explicado de forma simple

GitFlow es una forma de organizar el trabajo con ramas para que varias personas puedan colaborar con menos desorden.

## ¿Qué es GitFlow?

Es una estrategia de trabajo con ramas donde cada tipo de cambio tiene un lugar claro. No es una regla obligatoria, pero ayuda mucho cuando un equipo recién comienza a colaborar.

## ¿Para qué sirve?

Sirve para:

- Separar trabajo en progreso de trabajo estable.
- Ordenar nuevas funcionalidades, correcciones y documentación.
- Evitar que todo el mundo trabaje directamente sobre la misma rama.

## Rol de `main`

`main` representa la versión más estable del proyecto. Idealmente contiene solo cambios ya revisados y listos para considerarse correctos o publicables.

## Rol de `develop`

`develop` es la rama donde se integran los trabajos del día a día antes de llegar a `main`.

## Rol de las ramas `feature/...`

Se usan para desarrollar nuevas funcionalidades o ejercicios.

Ejemplo:

```text
feature/practica-branch
```

## Rol de las ramas `fix/...`

Se usan para corregir errores.

Ejemplo:

```text
fix/corregir-conflicto-readme
```

## Rol de las ramas `docs/...`

Se usan para cambios de documentación.

Ejemplo:

```text
docs/mejorar-comandos-frecuentes
```

## Flujo recomendado para este taller

1. Una rama `feature/...` nace desde `develop`.
2. Se trabaja en la rama haciendo cambios concretos.
3. Se hacen commits pequeños y descriptivos.
4. Se hace `push` al remoto.
5. Se crea un Pull Request hacia `develop`.
6. Más adelante, `develop` se integra a `main`.

Ejemplo de creación de rama:

```bash
git switch develop
git pull origin develop
git switch -c feature/practica-branch
```

Ejemplo de envío al remoto:

```bash
git push -u origin feature/practica-branch
```

## GitFlow usando fetch, pull, merge y push

### 1. Actualizar develop antes de crear una rama

```bash
git switch develop
git pull origin develop
```

Así te aseguras de crear la nueva rama desde una base reciente.

### 2. Crear una rama feature desde develop

```bash
git switch -c feature/agregar-documentacion
```

La nueva rama queda separada de `develop` para trabajar sin afectar a otras personas.

### 3. Trabajar y guardar cambios

```bash
git status
git add .
git commit -m "Agregar documentación inicial"
```

La idea es guardar avances claros y fáciles de revisar.

### 4. Subir la rama a GitHub

```bash
git push -u origin HEAD
```

Este comando sube la rama actual y la deja conectada con su rama remota.

### 5. Abrir Pull Request

Explicación:
Crear un Pull Request desde:

```txt
feature/agregar-documentacion → develop
```

Así el equipo puede revisar el cambio antes de integrarlo.

### 6. Actualizar la feature si develop avanzó

```bash
git switch feature/agregar-documentacion
git fetch origin
git merge origin/develop
```

Forma corta:

```bash
git pull origin develop
```

Esto evita que la rama quede muy atrasada respecto de `develop`.

### 7. Integrar develop hacia main

Recomendado mediante Pull Request:

```txt
develop → main
```

Comando local solo como referencia:

```bash
git switch main
git pull origin main
git merge develop
git push origin main
```

Advertencia:
En equipos reales, lo más sano es integrar `develop` hacia `main` con Pull Request y revisión.

## Importante para este taller

Para mantener el aprendizaje simple, en este repositorio no usaremos todavía ramas `release/...` ni `hotfix/...`. Primero nos concentraremos en entender bien `main`, `develop` y las ramas de trabajo más comunes.

## Idea final

GitFlow no busca complicar el trabajo. Busca darle orden. En un taller inicial, la meta es aprender el flujo básico y entender por qué conviene separar ramas según el tipo de cambio.
