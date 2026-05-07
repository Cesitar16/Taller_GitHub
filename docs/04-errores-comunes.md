# Errores comunes en Git

Cometer errores al aprender Git es completamente normal. Lo importante es reconocer el problema, entender su causa y saber cómo actuar.

## Trabajar en la rama incorrecta

**Problema:** haces cambios y luego descubres que estabas en `main` o en otra rama que no correspondía.

**Causa:** no revisaste la rama actual antes de empezar.

**Solución recomendada:** usa `git status` o `git branch` antes de trabajar. Si detectas el error a tiempo, puedes crear una nueva rama desde ese punto y mover tu trabajo allí.

## Olvidar hacer `git add`

**Problema:** haces `git commit` y algunos cambios no aparecen guardados.

**Causa:** el archivo modificado nunca entró al área de staging.

**Solución recomendada:** ejecuta `git status` antes de confirmar cambios. Si un archivo aparece como modificado pero no preparado, usa `git add nombre-archivo` y vuelve a hacer el commit.

## No hacer `pull` antes de trabajar

**Problema:** comienzas a trabajar con una versión antigua del proyecto y luego aparecen conflictos o diferencias inesperadas.

**Causa:** tu rama local no estaba actualizada con el remoto.

**Solución recomendada:** antes de empezar, ejecuta `git pull origin nombre-rama` o al menos `git fetch` para revisar si hay cambios nuevos.

## Hacer commits con mensajes poco claros

**Problema:** el historial no explica qué cambió y cuesta entenderlo después.

**Causa:** mensajes como `cambios`, `arreglos` o `prueba` no describen el trabajo realizado.

**Solución recomendada:** escribe mensajes concretos, por ejemplo: `Agrega ejemplos de git status al documento de comandos`.

## Subir archivos que deberían estar en `.gitignore`

**Problema:** terminas versionando archivos temporales, configuraciones locales o secretos.

**Causa:** el `.gitignore` no estaba preparado o no revisaste qué ibas a agregar.

**Solución recomendada:** define un `.gitignore` básico desde el inicio y revisa `git status` antes de hacer `git add .`.

## No saber hacia qué rama hacer Pull Request

**Problema:** abres un Pull Request contra la rama equivocada y eso complica la revisión.

**Causa:** no conoces el flujo de ramas del equipo.

**Solución recomendada:** revisa la estrategia del proyecto antes de abrir el PR. En este taller, las ramas de trabajo suelen apuntar a `develop`, no directamente a `main`.

## Hacer commits demasiado grandes

**Problema:** un solo commit mezcla muchos cambios distintos y luego cuesta revisarlo o revertirlo.

**Causa:** acumular trabajo durante mucho tiempo sin confirmar avances parciales.

**Solución recomendada:** haz commits pequeños y con un propósito claro. Eso mejora la revisión y el historial.

## Tener conflictos al hacer merge

**Problema:** Git no sabe qué versión conservar cuando dos ramas modificaron la misma parte de un archivo.

**Causa:** dos personas cambiaron la misma línea o una de ellas trabajó sobre una rama desactualizada.

**Solución recomendada:** revisa el conflicto con calma, entiende ambas versiones, resuélvelo manualmente y confirma el resultado con un commit.

## Idea final

La mayoría de los errores comunes se previenen con tres hábitos simples:

- Revisar `git status` con frecuencia.
- Mantener la rama actualizada.
- Hacer commits pequeños y claros.
