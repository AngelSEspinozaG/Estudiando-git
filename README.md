# Guía de Git

---

## Navegación del libro

← **Índice del libro**: [README.md](./README.md)  
→ **Siguiente capítulo**: [01-conceptos-git.md](./01-conceptos-git.md)

---

## 📖 Navegación tipo libro

Esta documentación está organizada como un **libro técnico**.

Puedes navegar usando:

- **Minimap de VS Code** → ver rápidamente todas las secciones.
- **Outline (panel lateral)** → funciona como índice del libro.
- **Cmd/Ctrl + Shift + O** → saltar directamente a cualquier sección.
- **Cmd/Ctrl + Click en los enlaces** → abrir cada capítulo.

Cada archivo de esta carpeta representa **un capítulo del libro**.

> 📚 Documentación personal para aprender **Git paso a paso**.
>  
> Diseñada para estudiarse dentro de **VS Code**, usando:
> - el minimap
> - el panel *Outline*
> - navegación entre archivos

---

## Índice de la guía

1. Conceptos de Git
2. Comandos de Git (referencia organizada)
3. Problemas y recuperación
4. Flujo de trabajo
5. Ejercicios de práctica

---

## Capítulos

| Capítulo | Tema | Archivo |
|--------|------|--------|
| 1 | Conceptos de Git | `01-conceptos-git.md` |
| 2 | Comandos de Git | `02-comandos/README.md` |
| 3 | Problemas y recuperación | `03-problemas-y-rescate.md` |
| 4 | Flujo de trabajo | `04-flujo-de-trabajo.md` |
| 5 | Ejercicios prácticos | `05-ejercicios-git.md` |


Puedes abrir cada capítulo desde el **Explorer de VS Code** o usando los enlaces de esta página.

---

## Navegación rápida entre capítulos

También puedes abrir cada capítulo directamente:

- 📘 **Capítulo 1 — Conceptos** → [01-conceptos-git.md](./01-conceptos-git.md)
- 🧰 **Capítulo 2 — Comandos** → [02-comandos/README.md](./02-comandos/README.md)
- 🚑 **Capítulo 3 — Problemas** → [03-problemas-y-rescate.md](./03-problemas-y-rescate.md)
- 🔄 **Capítulo 4 — Flujo de trabajo** → [04-flujo-de-trabajo.md](./04-flujo-de-trabajo.md)
- 🧪 **Capítulo 5 — Ejercicios** → [05-ejercicios-git.md](./05-ejercicios-git.md)

Esto permite usar el README como **página principal del libro** y saltar rápidamente a cualquier capítulo.

---

Esta carpeta contiene mis apuntes organizados para aprender **Git**.

La documentación está dividida en varios archivos para que sea más fácil navegar, estudiar y encontrar información rápidamente en VS Code.

---

## Estructura de la guía

### 📘 Conceptos

Archivo: [`01-conceptos-git.md`](./01-conceptos-git.md)

Contiene la explicación de cómo funciona Git:

- qué es Git
- conceptos importantes
- working directory
- staging area
- repository
- flujo de trabajo

---

### 🧰 Comandos de Git

Archivo: [`02-comandos/README.md`](./02-comandos/README.md)

Referencia organizada de comandos de Git dividida por categorías:

- configuración
- repositorio
- cambios y commits
- historial
- ramas
- repositorios remotos
- utilidades

Cada categoría está en un archivo separado dentro de la carpeta `02-comandos/`, lo que hace que la documentación sea más fácil de leer y mantener.

---

### 🚑 Problemas y recuperación

Archivo: [`03-problemas-y-rescate.md`](./03-problemas-y-rescate.md)

Contiene situaciones comunes y cómo solucionarlas:

- `.gitignore`
- conflictos de merge
- recuperación de commits
- `git reflog`
- `git reset`
- `git revert`
- `git cherry-pick`

---

### 🔄 Flujo de trabajo

Archivo: [`04-flujo-de-trabajo.md`](./04-flujo-de-trabajo.md)

Explica cómo se usa Git en la práctica:

- flujo local
- flujo con repositorio remoto
- trabajo con ramas
- flujo real de desarrollo


### 🧪 Ejercicios

Archivo: [`05-ejercicios-git.md`](./05-ejercicios-git.md)

Incluye ejercicios prácticos para aprender Git:

- crear repositorio
- hacer commits
- trabajar con ramas
- fusionar ramas
- simular trabajo con repositorio remoto

---

## 🔄 Flujo básico de trabajo en Git

```
Modificar archivos
        ↓
      git add
        ↓
    Staging Area
        ↓
     git commit
        ↓
   Local Repository
        ↓
      git push
        ↓
 Remote Repository
```

Regla simple para recordar:

```
modificar → add → commit → push
```

---

## Cómo usar esta guía

1. Empieza por **01-conceptos-git.md** para entender cómo funciona Git.
2. Usa **02-comandos/** como referencia organizada de comandos.
3. Consulta **03-problemas-y-rescate.md** cuando algo falle.

---

## Consejos para estudiar en VS Code

Para aprovechar esta guía como si fuera un libro:

### 1. Usar el Outline como índice

Abre el panel **Outline** en VS Code.  
Verás todas las secciones (`#`, `##`, `###`) como un índice navegable.

### 2. Usar el minimap

El minimap permite encontrar rápidamente:

- conceptos
- comandos
- ejemplos
- diagramas

### 3. Saltar a secciones rápidamente

Atajo muy útil:

```
Cmd + Shift + O
```

Escribe el nombre de un tema, por ejemplo:

```
reflog
branch
merge
```

VS Code te llevará directamente a esa sección.