---

## Navegación

← **Sección anterior**: [historial.md](./historial.md)  
← **Comandos**: [README.md](./README.md)  
→ **Siguiente sección**: [remotos.md](./remotos.md)

---

# 🌿 Ramas en Git

Las **ramas (branches)** permiten trabajar en nuevas funcionalidades sin afectar la rama principal del proyecto.

Cada rama es una línea de desarrollo independiente.

---

## Índice

- Ver ramas
- Crear rama
- Cambiar de rama
- Crear y cambiar en un paso
- Fusionar ramas

---

## 🌱 Ver ramas

Muestra todas las ramas del repositorio.

```bash
git branch
```

La rama actual aparece marcada con `*`.

Ejemplo:

```
* main
  login
  nueva-funcion
```

---

## 🌿 Crear una rama

Crea una nueva rama.

```bash
git branch nombre-rama
```

Ejemplo:

```bash
git branch login
```

Esto crea la rama pero **no cambia a ella**.

---

## 🔀 Cambiar de rama

Moverse a otra rama.

Comando clásico:

```bash
git checkout nombre-rama
```

Comando moderno recomendado:

```bash
git switch nombre-rama
```

Ejemplo:

```bash
git switch login
```

---

## ⚡ Crear y cambiar de rama en un paso

Forma rápida de crear una rama y cambiar a ella.

Comando moderno:

```bash
git switch -c nombre-rama
```

Ejemplo:

```bash
git switch -c feature-login
```

Comando clásico equivalente:

```bash
git checkout -b nombre-rama
```

---

## 🔗 Fusionar ramas (merge)

Permite integrar los cambios de una rama en otra.

Primero cambiar a la rama que recibirá los cambios:

```bash
git switch main
```

Luego hacer el merge:

```bash
git merge nombre-rama
```

Ejemplo:

```bash
git merge feature-login
```

---

## Flujo típico con ramas

Ejemplo de flujo común:

```
crear rama
     ↓
trabajar en la rama
     ↓
hacer commits
     ↓
volver a main
     ↓
merge de la rama
```

---

## Regla común en equipos

En muchos proyectos se sigue esta regla:

```
main → código estable
feature-* → nuevas funcionalidades
```

Ejemplo:

```
feature-login
feature-dashboard
feature-api
```

Esto mantiene el proyecto organizado.

---

## Navegación

← **Sección anterior**: [historial.md](./historial.md)  
← **Comandos**: [README.md](./README.md)  
→ **Siguiente sección**: [remotos.md](./remotos.md)

---
```
