

---

## Navegación

← **Sección anterior**: [remotos.md](./remotos.md)  
← **Comandos**: [README.md](./README.md)  
→ **Siguiente capítulo**: [../03-problemas-y-rescate.md](../03-problemas-y-rescate.md)

---


# 🧰 Utilidades de Git

Comandos útiles para **inspección, mantenimiento y recuperación** del repositorio.

No forman parte del flujo básico de trabajo, pero son muy útiles para depurar problemas o analizar el proyecto.

---

## Índice

- Guardar cambios temporalmente
- Restaurar archivos
- Ver quién modificó una línea
- Buscar texto en el repositorio
- Limpiar archivos no rastreados
- Historial de movimientos (reflog)

---

## 📦 Guardar cambios temporalmente

Guarda cambios sin hacer commit.

```bash
git stash
```

Ejemplo de uso típico:

```
estás trabajando
↓
necesitas cambiar de rama
↓
git stash
↓
cambiar de rama
```

---

### Ver lista de stash

```bash
git stash list
```

---

### Recuperar cambios guardados

```bash
git stash pop
```

---

## ♻️ Restaurar archivos

Descarta cambios de un archivo y vuelve al último commit.

```bash
git restore archivo
```

Ejemplo:

```bash
git restore index.html
```

---

## 👤 Ver quién modificó cada línea

Permite ver qué commit modificó cada línea de un archivo.

```bash
git blame archivo
```

Ejemplo:

```bash
git blame index.html
```

---

## 🔎 Buscar texto en el repositorio

Busca una palabra dentro de todos los archivos.

```bash
git grep "texto"
```

Ejemplo:

```bash
git grep "login"
```

---

## 🧹 Eliminar archivos no rastreados

Borra archivos que Git no está siguiendo.

```bash
git clean -f
```

⚠️ Elimina archivos permanentemente.

---

## 🕰 Historial de movimientos

Muestra todos los movimientos de `HEAD`.

```bash
git reflog
```

Muy útil para recuperar commits perdidos.

Ejemplo de salida:

```
8f2c1b HEAD@{0}: commit: agrega login
4a91d2 HEAD@{1}: checkout: moving from main to login
```

---

## Regla práctica

Si algo raro ocurre en el repositorio, estos comandos suelen ayudar:

```bash
git status
git log
git reflog
```

Con ellos normalmente puedes entender qué ocurrió en el proyecto.

---

## Navegación

← **Sección anterior**: [remotos.md](./remotos.md)  
← **Comandos**: [README.md](./README.md)  
→ **Siguiente capítulo**: [../03-problemas-y-rescate.md](../03-problemas-y-rescate.md)

---
