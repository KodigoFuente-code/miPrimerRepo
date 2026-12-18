# Comandos básicos de Git

## Flujo de trabajo esencial

```bash
git init                      # Inicia un repositorio
git status                    # Estado de los archivos
git add archivo.md            # Agrega un archivo al staging
git add .                     # Agrega todos los cambios
git commit -m "mensaje"       # Guarda los cambios
git log --oneline             # Historial resumido
```

## Tabla de referencia rápida

| Comando | Qué hace |
| --- | --- |
| `git init` | Crea un repositorio nuevo |
| `git status` | Muestra archivos modificados y en staging |
| `git add` | Prepara cambios para el commit |
| `git commit` | Registra los cambios en el historial |
| `git log` | Muestra el historial de commits |
| `git diff` | Muestra diferencias entre versiones |
| `git show` | Detalle de un commit específico |

## Buenos mensajes de commit

- ✅ `Agrega notas sobre ramas`
- ✅ `Corrige tabla de comandos`
- ❌ `cambios`
- ❌ `asdf`

## Deshacer cambios

```bash
git restore archivo.md            # Descarta cambios del working directory
git restore --staged archivo.md   # Saca un archivo del staging
git reset --soft HEAD~1           # Deshace el último commit conservando cambios
```

> ⚠️ `git reset --hard` elimina cambios sin posibilidad de recuperarlos fácilmente. Úsalo con cuidado.

## Ignorar archivos

Crear un archivo `.gitignore` con los patrones a excluir:

```text
node_modules/
*.log
.env
```
