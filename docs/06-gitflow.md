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

`main` representa la versión más estable del proyecto. Idealmente contiene solo cambios ya revisados y listos para considerarse "correctos" o "publicables".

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

## Importante para este taller

Para mantener el aprendizaje simple, en este repositorio no usaremos todavía ramas `release/...` ni `hotfix/...`. Primero nos concentraremos en entender bien `main`, `develop` y las ramas de trabajo más comunes.

## Idea final

GitFlow no busca complicar el trabajo. Busca darle orden. En un taller inicial, la meta es aprender el flujo básico y entender por qué conviene separar ramas según el tipo de cambio.
