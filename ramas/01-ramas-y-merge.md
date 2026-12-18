# Ramas (branches) y merge

## ¿Qué es una rama?

Una **rama** es una línea independiente de desarrollo. Permite trabajar en una funcionalidad sin afectar la rama principal (`main`).

```text
main:         A---B---C-----------F
                       \         /
notas-ramas:            D---E---/
```

## Comandos esenciales

```bash
git branch                    # Lista las ramas locales
git branch nueva-rama         # Crea una rama
git switch nueva-rama         # Cambia de rama
git switch -c nueva-rama      # Crea y cambia en un solo paso
git branch -d nueva-rama      # Elimina una rama ya fusionada
```

> 💡 `git switch` reemplaza al antiguo `git checkout` para cambiar de rama.

## Fusionar ramas (merge)

1. Ubícate en la rama que **recibe** los cambios:

   ```bash
   git switch main
   ```

2. Fusiona la otra rama:

   ```bash
   git merge notas-ramas
   ```

## Tipos de merge

| Tipo | Cuándo ocurre | Resultado |
| --- | --- | --- |
| **Fast-forward** | `main` no avanzó desde que se creó la rama | El puntero de `main` simplemente avanza |
| **Merge commit** | Ambas ramas tienen commits nuevos | Se crea un commit de fusión |

## Conflictos

Ocurren cuando dos ramas modifican las **mismas líneas**. Git marca el conflicto así:

```text
<<<<<<< HEAD
texto de la rama actual
=======
texto de la otra rama
>>>>>>> otra-rama
```

Pasos para resolverlo:

- [ ] Abrir el archivo y decidir qué contenido conservar
- [ ] Eliminar los marcadores `<<<<<<<`, `=======` y `>>>>>>>`
- [ ] Ejecutar `git add archivo`
- [ ] Ejecutar `git commit`
