# 🔄 Flujo de trabajo en Git

---

## Navegación del libro

← **Capítulo anterior**: [03-problemas-y-rescate.md](./03-problemas-y-rescate.md)  
← **Índice del libro**: [README.md](./README.md)  
→ **Siguiente capítulo**: [05-ejercicios-git.md](./05-ejercicios-git.md)

---

Este archivo explica **cómo se usa Git en la práctica**, paso a paso.

---

## Índice

1. Flujo básico local
2. Flujo con repositorio remoto
3. Flujo usando ramas
4. Flujo real de trabajo

---

## 1. Flujo básico local

Cuando trabajas solo en tu ordenador.

```bash
Editar archivos
     ↓
git status
     ↓
git add archivo
     ↓
git commit -m "mensaje"
```

### Explicación

- `git status` → ver qué cambió
- `git add` → preparar cambios
- `git commit` → guardar cambios en el historial

---

## 2. Flujo con repositorio remoto

Cuando trabajas con GitHub o un servidor remoto.

```bash
Editar archivos
     ↓
git add .
     ↓
git commit -m "mensaje"
     ↓
git push
```

Esto envía los cambios al repositorio remoto.

---

## 3. Flujo usando ramas

Las ramas permiten trabajar en nuevas funcionalidades sin romper la rama principal.

```bash
git checkout -b nueva-rama
      ↓
Editar archivos
      ↓
git add .
      ↓
git commit -m "nueva funcionalidad"
      ↓
git push origin nueva-rama
```

Después se puede integrar con la rama principal.

---

## 4. Flujo real de trabajo

Este es el flujo más común usado por desarrolladores.

```bash
git pull
     ↓
Editar archivos
     ↓
git status
     ↓
git add .
     ↓
git commit -m "mensaje"
     ↓
git push
```

### Explicación

- `git pull` → actualizar el proyecto
- `git status` → revisar cambios
- `git add` → preparar cambios
- `git commit` → guardar cambios
- `git push` → subir cambios

---

## Regla simple para recordar

```
modificar → add → commit → push
```

---

## Diagrama visual de Git

```
Working Directory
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

---

## Navegación

← **Capítulo anterior**: [03-problemas-y-rescate.md](./03-problemas-y-rescate.md)  
← **Índice del libro**: [README.md](./README.md)  
→ **Siguiente capítulo**: [05-ejercicios-git.md](./05-ejercicios-git.md)