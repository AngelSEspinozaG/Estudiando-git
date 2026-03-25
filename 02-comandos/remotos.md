---

## Navegación

← **Sección anterior**: [ramas.md](./ramas.md)  
← **Comandos**: [README.md](./README.md)  
→ **Siguiente sección**: [utilidades.md](./utilidades.md)

---

# ☁️ Repositorios remotos en Git

Los **repositorios remotos** permiten sincronizar tu proyecto local con servidores como **GitHub, GitLab o Bitbucket**.

Esto permite:

- compartir código
- trabajar en equipo
- hacer copias de seguridad del proyecto

---

## Índice

- Ver repositorios remotos
- Conectar repositorio remoto
- Subir cambios
- Descargar cambios
- Descargar sin fusionar

---

## 🔎 Ver repositorios remotos

Muestra los repositorios remotos conectados al proyecto.

```bash
git remote -v
```

Ejemplo de salida:

```
origin  https://github.com/usuario/proyecto.git (fetch)
origin  https://github.com/usuario/proyecto.git (push)
```

`origin` es el nombre por defecto del repositorio remoto.

---

## 🔗 Conectar repositorio remoto

Conecta tu proyecto local con un repositorio en GitHub.

```bash
git remote add origin URL_DEL_REPOSITORIO
```

Ejemplo:

```bash
git remote add origin https://github.com/usuario/proyecto.git
```

---

## ⬆️ Subir cambios al repositorio remoto

Envía commits al servidor.

Primer push:

```bash
git push -u origin main
```

Esto establece la rama remota por defecto.

Push normal después:

```bash
git push
```

---

## ⬇️ Descargar cambios

Descarga cambios del repositorio remoto **y los integra en tu proyecto**.

```bash
git pull
```

Esto equivale a:

```
git fetch
+
git merge
```

---

## 📥 Descargar cambios sin fusionar

Descarga cambios del repositorio remoto **pero no los aplica todavía**.

```bash
git fetch
```

Esto permite revisar los cambios antes de integrarlos.

---

## Flujo típico con repositorio remoto

```
git pull
     ↓
trabajar en el proyecto
     ↓
git add
     ↓
git commit
     ↓
git push
```

---

## Regla práctica

Cuando trabajas con repositorios remotos normalmente usas:

```
pull → trabajar → commit → push
```

Esto mantiene tu repositorio sincronizado con el servidor.

---

## Navegación

← **Sección anterior**: [ramas.md](./ramas.md)  
← **Comandos**: [README.md](./README.md)  
→ **Siguiente sección**: [utilidades.md](./utilidades.md)

---