---

## Navegación

← **Comandos**: [README.md](./README.md)  
← **Índice del libro**: [../README.md](../README.md)  
→ **Siguiente sección**: [repositorio.md](./repositorio.md)

---

# ⚙️ Configuración de Git

Configuración inicial recomendada después de instalar Git.

Estas configuraciones se guardan normalmente a nivel **global** (para todos los repositorios del usuario).

---

## Índice

- Nombre de usuario
- Email
- Editor por defecto
- Colores en terminal
- Saltos de línea (Windows / Mac / Linux)
- Ver configuración actual

---

## 👤 Configurar nombre de usuario

Define el nombre que aparecerá en los commits.

```bash
git config --global user.name "Tu Nombre"
```

Ejemplo:

```bash
git config --global user.name "Angel Espinoza"
```

---

## 📧 Configurar email

Define el correo asociado a los commits.

```bash
git config --global user.email "email@ejemplo.com"
```

GitHub utiliza este correo para identificar al autor del commit.

---

## 📝 Configurar editor (VS Code)

Hace que Git abra **VS Code** cuando necesite escribir mensajes largos de commit.

```bash
git config --global core.editor "code --wait"
```

Comprobar que funciona:

```bash
code .
```

Si VS Code se abre correctamente, la configuración es válida.

---

## 🎨 Activar colores en la terminal

Mejora la lectura de la salida de Git.

```bash
git config --global color.ui true
```

---

## 🔁 Manejo de saltos de línea

Git adapta los saltos de línea según el sistema operativo.

### Windows

```bash
git config --global core.autocrlf true
```

### Mac / Linux

```bash
git config --global core.autocrlf input
```

---

## 🔎 Ver toda la configuración

Permite revisar todas las configuraciones activas.

```bash
git config --list
```

También puedes ver una configuración específica:

```bash
git config user.name
```

---

## 📁 Dónde se guarda esta configuración

Las configuraciones globales se guardan en:

```
~/.gitconfig
```

Este archivo contiene todas las opciones configuradas para tu usuario.

---

## Regla práctica

Después de instalar Git normalmente solo necesitas ejecutar:

```bash
git config --global user.name "Tu Nombre"
git config --global user.email "tu@email.com"
```

Con eso Git ya puede registrar correctamente tus commits.

---

## Navegación

← **Comandos**: [README.md](./README.md)  
← **Índice del libro**: [../README.md](../README.md)  
→ **Siguiente sección**: [repositorio.md](./repositorio.md)

---