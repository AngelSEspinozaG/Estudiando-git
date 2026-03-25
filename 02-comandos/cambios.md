---

## Navegación

← **Sección anterior**: [repositorio.md](./repositorio.md)  
← **Comandos**: [README.md](./README.md)  
→ **Siguiente sección**: [historial.md](./historial.md)

---

# ➕ Cambios y commits en Git

Comandos para **ver, preparar y guardar cambios** en el repositorio.

Este es el flujo más usado cuando trabajas con Git.

---

## Índice

- Ver estado del repositorio
- Añadir archivos (staging)
- Quitar archivos del staging
- Crear commits

---

## 📊 Ver estado del repositorio

Muestra qué archivos han cambiado.

```bash
git status
```

Git muestra:

- archivos modificados
- archivos preparados para commit
- archivos sin seguimiento

Versión corta:

```bash
git status -s
```

---

## ➕ Añadir archivos al staging

Prepara los cambios para el próximo commit.

Añadir un archivo específico:

```bash
git add archivo
```

Ejemplo:

```bash
git add index.html
```

Añadir todos los archivos modificados:

```bash
git add .
```

Esto mueve los cambios al **staging area**.

---

## 🧹 Quitar archivos del staging

Si añadiste un archivo por error al staging.

```bash
git rm --cached archivo
```

El archivo **sigue existiendo en tu carpeta**, pero Git deja de prepararlo para el commit.

---

## 💾 Crear commits

Guarda los cambios en el historial del proyecto.

```bash
git commit -m "mensaje"
```

Ejemplo:

```bash
git commit -m "agrega estilos al header"
```

---

### Commit usando editor

Permite escribir un mensaje de commit más largo.

```bash
git commit
```

Git abrirá el editor configurado.

---

### Commit directo

Añade automáticamente los archivos que Git ya está siguiendo.

```bash
git commit -a -m "mensaje"
```

⚠️ No añade archivos nuevos sin seguimiento.

---

## Flujo normal de trabajo

El ciclo típico cuando trabajas con Git:

```
modificar archivos
       ↓
    git status
       ↓
     git add
       ↓
    git commit
```

---

## Regla simple

La mayoría del trabajo en Git sigue este patrón:

```
status → add → commit
```

Después normalmente se envían los cambios al repositorio remoto con:

```bash
git push
```

---

## Navegación

← **Sección anterior**: [repositorio.md](./repositorio.md)  
← **Comandos**: [README.md](./README.md)  
→ **Siguiente sección**: [historial.md](./historial.md)

---
