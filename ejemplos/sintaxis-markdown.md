# Ejemplos de sintaxis Markdown

Guía práctica con los elementos de Markdown usados en este proyecto.

## Encabezados

```markdown
# Nivel 1
## Nivel 2
### Nivel 3
```

## Énfasis

| Sintaxis | Resultado |
| --- | --- |
| `*cursiva*` | *cursiva* |
| `**negrita**` | **negrita** |
| `***ambas***` | ***ambas*** |
| `~~tachado~~` | ~~tachado~~ |
| `` `código` `` | `código` |

## Listas

### No ordenada

- Elemento A
- Elemento B
  - Sub-elemento B1
  - Sub-elemento B2

### Ordenada

1. Primer paso
2. Segundo paso
3. Tercer paso

### Lista de tareas

- [x] Aprender `git init`
- [x] Aprender `git commit`
- [ ] Aprender `git rebase`

## Enlaces e imágenes

```markdown
[Texto del enlace](https://platzi.com/cursos/gitgithub)
![Texto alternativo](ruta/imagen.png)
```

Ejemplo: [Curso de Git y GitHub](https://platzi.com/cursos/gitgithub)

## Citas

> Git es un sistema de control de versiones distribuido.
>
> — Apuntes del curso

## Bloques de código

Con resaltado de sintaxis indicando el lenguaje:

```bash
git switch -c mi-rama
```

```json
{
  "proyecto": "notas-git-platzi",
  "ramas": 4
}
```

## Tablas

| Comando | Función |
| :--- | :---: |
| `git add` | Prepara cambios |
| `git commit` | Guarda cambios |

> Los `:` en la fila separadora controlan la alineación (izquierda, centro, derecha).

## Línea horizontal

---

## Texto con salto de línea y notas

Primera línea  
Segunda línea (dos espacios al final de la anterior).

<details>
<summary>Sección desplegable (HTML dentro de Markdown)</summary>

Contenido oculto que se muestra al hacer clic.

</details>
