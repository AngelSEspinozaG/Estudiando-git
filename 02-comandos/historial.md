


---

## Navegación

← **Sección anterior**: [cambios.md](./cambios.md)  
← **Comandos**: [README.md](./README.md)  
→ **Siguiente sección**: [ramas.md](./ramas.md)

---

# 🕓 Historial en Git

Comandos para **explorar el historial de cambios** del repositorio.

Permiten ver:

- commits anteriores
- qué archivos cambiaron
- qué líneas se modificaron

---

## Índice

- Ver historial de commits
- Historial resumido
- Historial visual de ramas
- Ver cambios de un commit
- Ver diferencias

---

## 📜 Ver historial de commits

Muestra todos los commits del proyecto.

```bash
git log
```

Cada commit muestra:

- ID del commit
- autor
- fecha
- mensaje

---

## 🔎 Navegar dentro de `git log`

Cuando ejecutas `git log`, Git abre un visor llamado **pager (`less`)**.

Teclas útiles:

| tecla | acción |
|------|------|
| `q` | salir |
| `space` | bajar página |
| `b` | subir página |
| `/texto` | buscar |
| `n` | siguiente resultado |

---

## 🧾 Historial resumido

Versión corta del historial.

```bash
git log --oneline
```

Ejemplo de salida:

```
8f2c1b agrega login
4a91d2 corrige estilos
2bc73f primer commit
```

---

## 🌿 Historial visual de ramas

Muestra el historial con un gráfico de ramas.

```bash
git log --graph --oneline --all
```

Esto permite ver:

- dónde se crean ramas
- dónde se hacen merges

---

## 🔍 Ver cambios de un commit

Muestra el contenido exacto de un commit.

```bash
git show ID_COMMIT
```

Ejemplo:

```bash
git show 8f2c1b
```

Esto muestra:

- archivos modificados
- líneas añadidas
- líneas eliminadas

---

## 📂 Ver archivos modificados en un commit

Muestra solo los archivos afectados.

```bash
git show --name-only ID_COMMIT
```

---

## 🔎 Ver diferencias actuales

Muestra qué líneas cambiaron en los archivos.

```bash
git diff
```

Compara:

```
working directory ↔ último commit
```

---

## 🔎 Ver diferencias en staging

Muestra cambios que ya fueron añadidos con `git add`.

```bash
git diff --staged
```

Compara:

```
staging area ↔ último commit
```

---

## Regla práctica

Antes de hacer commit normalmente se revisa:

```bash
git status
git diff
```

Después se puede inspeccionar el historial con:

```bash
git log --oneline
```

---

## Navegación

← **Sección anterior**: [cambios.md](./cambios.md)  
← **Comandos**: [README.md](./README.md)  
→ **Siguiente sección**: [ramas.md](./ramas.md)

---
