# Configuración global de Git

Este archivo reúne los comandos más comunes para dejar Git configurado de forma global en tu equipo. La configuración global se aplica a todos los repositorios que uses en esa computadora.

## Ver versión de Git

Sirve para comprobar que Git está instalado y saber qué versión estás usando.

```bash
git --version
```

## Configurar `user.name`

Define el nombre que aparecerá asociado a tus commits.

```bash
git config --global user.name "Tu Nombre"
```

## Configurar `user.email`

Define el correo que quedará registrado en tus commits.

```bash
git config --global user.email "tu.correo@ejemplo.com"
```

## Configurar la rama principal por defecto como `main`

En repositorios nuevos, esta configuración hace que la rama inicial se llame `main`.

```bash
git config --global init.defaultBranch main
```

## Ver la configuración actual

Permite revisar toda la configuración global guardada en tu equipo.

```bash
git config --global --list
```

Si quieres ver el valor de una clave específica, puedes usar:

```bash
git config --global user.name
git config --global user.email
```

## Configurar VS Code como editor por defecto

Esto hace que Git use Visual Studio Code cuando necesite abrir un editor, por ejemplo al escribir mensajes de commit o resolver algunos procesos interactivos.

```bash
git config --global core.editor "code --wait"
```

## Configurar saltos de línea en Windows

En Windows se suele usar esta opción para evitar problemas entre `CRLF` y `LF`.

```bash
git config --global core.autocrlf true
```

## Configurar saltos de línea en Linux o Mac

En Linux y macOS normalmente se usa esta configuración:

```bash
git config --global core.autocrlf input
```

## Alias útiles opcionales

Los alias permiten escribir comandos más cortos.

```bash
git config --global alias.st status
git config --global alias.co switch
git config --global alias.br branch
git config --global alias.last "log -1 --oneline"
git config --global alias.graph "log --oneline --graph --all"
```

Ejemplos de uso después de crear los alias:

```bash
git st
git co main
git br
git last
git graph
```

## Recomendación final

Haz esta configuración una sola vez al comenzar a trabajar con Git. Después podrás comprobarla en cualquier momento con `git config --global --list`.
