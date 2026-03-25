# Git – Conceptos

---

## Navegación del libro

← **Índice**: [README.md](./README.md)  
→ **Siguiente capítulo**: [02-comandos/README.md](./02-comandos/README.md)

---

## Índice

- [¿Qué es Git?](#que-es-git)
- [Conceptos importantes](#conceptos-importantes)
- [Working Directory](#working-directory)
- [Staging Area](#staging-area)
- [Repository](#repository)
- [Flujo básico de trabajo](#flujo-basico)
- [Ejemplo de flujo real](#flujo-real)
- [Notas importantes](#notas-importantes)
- [Relación con otros archivos](#relacion-archivos)

---

<a id="que-es-git"></a>
## 📘 ¿Qué es Git?

Git es un sistema de control de versiones distribuido.
Permite guardar el historial de cambios de un proyecto y volver a versiones anteriores.

Beneficios principales:

- mantener historial completo de cambios
- trabajar en equipo sin sobrescribir trabajo de otros
- recuperar versiones anteriores del proyecto

---

<a id="conceptos-importantes"></a>
## 🧠 Conceptos importantes

<a id="working-directory"></a>
### Working Directory

Es la carpeta del proyecto donde editas los archivos.
Aquí ocurren los cambios antes de que Git los registre.

---

<a id="staging-area"></a>
### Staging Area

Zona intermedia donde se preparan los cambios antes de guardarlos en el historial.

Los archivos llegan aquí usando:

```
git add
```

---

<a id="repository"></a>
### Repository

Es el historial del proyecto.
Aquí se guardan los commits con todas las versiones del proyecto.

Los cambios se guardan usando:

```
git commit
```

---

<a id="flujo-basico"></a>
## 🔄 Flujo básico de trabajo en Git

Flujo simplificado:

```
Working Directory
        ↓
     git add
        ↓
   Staging Area
        ↓
    git commit
        ↓
    Repository
```

Cuando trabajas con un repositorio remoto (GitHub):

```
Repository → git push → Remote Repository
```

---

<a id="flujo-real"></a>
## 🧪 Ejemplo de flujo real

```
git status
```

Revisa qué archivos han cambiado.

```
git add archivo
```

Prepara el archivo para el commit.

```
git commit -m "mensaje"
```

Guarda el cambio en el historial.

```
git push
```

Envía los cambios al repositorio remoto.

---

<a id="notas-importantes"></a>
## ⚠️ Notas importantes

Git guarda cambios como **snapshots** del proyecto completo.
Cada commit representa el estado del proyecto en un momento específico.

Esto permite:

- volver a versiones anteriores
- comparar cambios
- trabajar en ramas sin afectar el código principal

---

<a id="relacion-archivos"></a>
## 🔗 Relación con otros archivos de la guía

En esta carpeta encontrarás:

- `02-comandos/` → referencia organizada de comandos
- `03-problemas-y-rescate.md` → errores comunes y recuperación

Este archivo explica **los conceptos para entender cómo funciona Git**.

---

## Navegación

← **Índice del libro**: [README.md](./README.md)  
→ **Siguiente capítulo**: [02-comandos/README.md](./02-comandos/README.md)