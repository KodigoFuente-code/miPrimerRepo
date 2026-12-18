# Introducción a Git

## ¿Qué es Git?

**Git** es un sistema de control de versiones **distribuido**. Permite guardar el historial de cambios de un proyecto y volver a cualquier punto anterior.

> Cada desarrollador tiene una copia completa del historial en su máquina.

## ¿Por qué usar control de versiones?

1. Recuperar versiones anteriores del código.
2. Trabajar en equipo sin pisarse los cambios.
3. Experimentar en ramas sin romper lo estable.
4. Saber **quién** cambió **qué** y **cuándo**.

## Git vs GitHub

| Git | GitHub |
| --- | --- |
| Herramienta local de control de versiones | Plataforma web para alojar repositorios Git |
| Se usa desde la terminal | Ofrece interfaz web, issues y pull requests |
| Funciona sin internet | Requiere conexión |

## Las tres áreas de Git

```text
Working Directory  --git add-->  Staging Area  --git commit-->  Repository
```

- **Working Directory**: archivos que estás editando.
- **Staging Area**: cambios preparados para el próximo commit.
- **Repository**: historial de commits guardado en `.git/`.

## Configuración inicial

```bash
git config --global user.name "Tu Nombre"
git config --global user.email "tu@correo.com"
git config --list
```
