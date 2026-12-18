# GitHub y repositorios remotos

## ¿Qué es un repositorio remoto?

Una copia del repositorio alojada en un servidor (por ejemplo, **GitHub**). Sirve como respaldo y como punto de colaboración.

## Conectar un repositorio local con GitHub

1. Crear un repositorio **público** vacío en GitHub.
2. Enlazarlo desde la terminal:

   ```bash
   git remote add origin https://github.com/<usuario>/notas-git-platzi.git
   git remote -v
   ```

3. Subir todas las ramas:

   ```bash
   git push -u origin main
   git push origin --all
   ```

## Comandos para trabajar con remotos

| Comando | Descripción |
| --- | --- |
| `git remote add origin <url>` | Registra el remoto con el nombre `origin` |
| `git push` | Sube commits al remoto |
| `git pull` | Descarga y fusiona cambios del remoto |
| `git fetch` | Descarga cambios sin fusionarlos |
| `git clone <url>` | Copia un repositorio remoto completo |

## `fetch` vs `pull`

- **`git fetch`**: solo trae la información; tú decides cuándo fusionar.
- **`git pull`**: equivale a `git fetch` + `git merge`.

## Autenticación

GitHub ya no acepta contraseñas en la terminal. Opciones:

1. **Token de acceso personal (PAT)**
2. **Llaves SSH**
3. **GitHub CLI** (`gh auth login`)

## Flujo de colaboración (Pull Request)

```text
Fork / rama  →  commits  →  push  →  Pull Request  →  revisión  →  merge
```

> 📌 Un **Pull Request** es una propuesta para fusionar tu rama en otra, con espacio para revisión y comentarios.
