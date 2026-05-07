# Taller Introductorio de Git y GitHub

Este repositorio fue preparado como material de apoyo para un taller práctico de Git y GitHub orientado a personas que comienzan desde cero.

## Objetivo del repositorio

El objetivo es aprender los conceptos y comandos básicos de Git, conocer flujos de trabajo colaborativos simples en GitHub y practicar en un entorno seguro donde equivocarse también sea parte del aprendizaje.

## Qué aprenderán los participantes

- Configuración inicial de Git.
- Comandos frecuentes del día a día.
- Comandos útiles para revisar cambios y trabajar mejor en equipo.
- Buenas prácticas para mantener un historial claro.
- Uso básico de ramas y un flujo tipo GitFlow simplificado.
- Manejo de errores comunes.
- Resolución básica de conflictos.

## Estructura del repositorio

```text
taller-git-github/
├── README.md
├── .gitignore
├── docs/
├── environment-test/
└── recursos/
```

- `docs/`: material principal del taller en formato Markdown.
- `environment-test/`: carpeta de práctica para editar archivos, crear ramas, hacer commits, probar merges y simular conflictos.
- `recursos/`: material de apoyo rápido para consulta durante el taller.

## Orden recomendado de lectura

1. `docs/01-configuracion-global-git.md`
2. `docs/02-comandos-frecuentes.md`
3. `docs/03-comandos-utiles-avanzados.md`
4. `docs/05-buenas-practicas.md`
5. `docs/06-gitflow.md`
6. `docs/04-errores-comunes.md`
7. `docs/07-conflictos-en-git.md`
8. `recursos/referencia-rapida-comandos.md`

## Cómo usar `environment-test/`

Dentro de `environment-test/` encontrarás archivos simples de texto pensados para practicar sin distraerse con código complejo. La idea es que puedas:

- Modificar contenido.
- Ejecutar `git status`.
- Agregar cambios con `git add`.
- Crear commits.
- Crear y cambiar de ramas.
- Hacer merges.
- Provocar y resolver conflictos.
- Simular trabajo colaborativo y Pull Requests.

## Nota importante

Este repositorio está pensado para practicar sin miedo. Si algo sale mal, no significa que lo hiciste mal: significa que apareció una oportunidad para aprender cómo funciona Git en situaciones reales.
