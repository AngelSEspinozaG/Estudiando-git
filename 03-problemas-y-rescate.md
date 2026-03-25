
# Git – Problemas, rescate y práctica

---

## Navegación del libro

← **Capítulo anterior**: [02-comandos/README.md](./02-comandos/README.md)  
← **Índice del libro**: [README.md](./README.md)  
→ **Siguiente capítulo**: [04-flujo-de-trabajo.md](./04-flujo-de-trabajo.md)

---

Guía organizada para estudiar Git paso a paso.

---

## Índice

- 1. Qué es Git
- 2. Flujo básico de Git
- 3. Configuración inicial
- 4. Crear o descargar un repositorio
- 5. Estado del repositorio
- 6. Añadir archivos
- 7. Crear commits
- 8. Ver historial
- 9. Restaurar cambios
- 10. Ramas
- 11. Archivo .gitignore
- 12. Conectar con GitHub
- 13. Subir cambios
- 14. Descargar cambios
- 15. Comandos útiles
- 16. Ejemplo real de uso
- 17. Errores comunes
- 18. Diagrama visual de Git
- 19. Ejercicios para practicar
- 20. Flujo real de trabajo

---

# 1️⃣ Qué es Git

Git es un sistema de **control de versiones distribuido**.

Permite:

- guardar el historial completo de un proyecto
- volver a versiones anteriores
- trabajar en equipo
- desarrollar funcionalidades sin romper el proyecto principal

Git guarda el proyecto mediante **snapshots** (fotografías del estado del proyecto en cada commit).

---

# 2️⃣ Flujo básico de Git

Ciclo normal de trabajo:

```
archivo modificado
      ↓
   git add
      ↓
  staging area
      ↓
  git commit
      ↓
historial local
      ↓
   git push
      ↓
repositorio remoto (GitHub)
```

Regla fácil de recordar:

```
modificar → add → commit → push
```

---

# ⚙️ 3. Configuración inicial

Configurar nombre:

```bash
git config --global user.name "Tu Nombre"
```

Define el nombre que aparecerá en los commits.

Configurar email:

```bash
git config --global user.email "email@g.com"
```

GitHub usa este email para identificar al autor del commit.

Configurar VS Code como editor:

```bash
git config --global core.editor "code --wait"
```

Ver configuración:

```bash
git config --list
```

---

# 📦 4. Crear o descargar un repositorio

Inicializar repositorio:

```bash
git init
```

Convierte la carpeta actual en un proyecto controlado por Git.

Esto crea la carpeta oculta:

```
.git
```

Clonar repositorio existente:

```bash
git clone URL_DEL_REPOSITORIO
```

Descarga el proyecto completo desde internet.

---

# 📊 5. Estado del repositorio

Ver estado completo:

```bash
git status
```

Muestra:

- archivos modificados
- archivos preparados para commit
- archivos sin seguimiento

Versión corta:

```bash
git status -s
```

---

# ➕ 6. Añadir archivos

Añadir archivo específico:

```bash
git add archivo
```

Añadir todos los cambios:

```bash
git add .
```

Esto mueve los cambios al **staging area**.

---

# 💾 7. Crear commits

Crear commit:

```bash
git commit -m "mensaje"
```

Guardar cambios ya rastreados automáticamente:

```bash
git commit -a -m "mensaje"
```

Abrir editor para commit largo:

```bash
git commit
```

---

# 🕓 8. Ver historial

Historial completo:

```bash
git log
```

Historial resumido:

```bash
git log --oneline
```

Ver diferencias antes de commit:

```bash
git diff
```

Ver detalles de un commit:

```bash
git show ID_COMMIT
```

---

# ♻️ 9. Restaurar cambios

Restaurar archivo al último commit:

```bash
git checkout nombre-archivo
```

Versión moderna:

```bash
git restore nombre-archivo
```

---

# 🌿 10. Ramas (branches)

Ver ramas:

```bash
git branch
```

Crear rama:

```bash
git branch nombre-rama
```

Cambiar de rama:

```bash
git checkout nombre-rama
```

Crear y cambiar:

```bash
git checkout -b nombre-rama
```

Versión moderna:

```bash
git switch nombre-rama
```

Crear y cambiar con switch:

```bash
git switch -c nombre-rama
```

Unir ramas:

```bash
git merge nombre-rama
```

---

# 🚫 11. Archivo .gitignore

Archivo que indica a Git **qué archivos no debe rastrear**.

Ejemplo:

```
node_modules/
.DS_Store
.env
```

---

# ☁️ 12. Conectar con GitHub

Añadir repositorio remoto:

```bash
git remote add origin URL
```

Ver remotos:

```bash
git remote -v
```

---

# ⬆️ 13. Subir cambios

Primer push:

```bash
git push -u origin main
```

Push normal:

```bash
git push
```

---

# ⬇️ 14. Descargar cambios

Descargar y fusionar:

```bash
git pull
```

Descargar sin fusionar:

```bash
git fetch
```

---

# 🧰 15. Comandos muy útiles que casi nadie aprende al inicio

Guardar cambios temporalmente:

```bash
git stash
```

Ver stash:

```bash
git stash list
```

Recuperar cambios guardados:

```bash
git stash pop
```

Ver quién modificó cada línea:

```bash
git blame archivo
```

Historial de movimientos del repositorio:

```bash
git reflog
```

Eliminar archivos no rastreados:

```bash
git clean -f
```

Buscar texto dentro del repositorio:

```bash
git grep "texto"
```

---

# 🧪 16. Ejemplo real de uso

```
git status
git add .
git commit -m "agrega estilos"
git push
```

---

# ⚠️ 17. Errores comunes

1. Hacer commit sin revisar

Solución:

```
git status
```

2. Subir archivos que no deberían ir al repo

Usar `.gitignore`.

3. Subir directamente a main

Buenas prácticas:

```
crear rama → trabajar → merge
```

4. Perder commits

Comando clave:

```
git reflog
```

---

# Regla práctica

Si algo se rompe:

```
git status
git log
git reflog
```

Estos tres comandos ayudan a entender qué pasó.

---

# 🧠 18. Diagrama visual de cómo funciona Git

Concepto simplificado de las zonas de Git:

```
Working Directory
(cambias archivos)
        ↓
     git add
        ↓
Staging Area
(archivos preparados)
        ↓
    git commit
        ↓
Repositorio local
(historial de commits)
        ↓
      git push
        ↓
Repositorio remoto (GitHub)
```

Resumen mental útil:

```
trabajo → staging → commit → remoto
```

---

# 🧪 19. Ejercicios para practicar Git

## Ejercicio 1 — Crear repositorio

1. Crear una carpeta nueva.
2. Entrar con terminal.
3. Inicializar Git.

Objetivo:

```
git init
```

---

## Ejercicio 2 — Primer commit

1. Crear un archivo `index.html`.
2. Añadir contenido.
3. Guardarlo en Git.

Comandos:

```
git add index.html
git commit -m "primer archivo"
```

---

## Ejercicio 3 — Ver estado

Modificar el archivo y ejecutar:

```
git status
```

Entender qué archivos cambian.

---

## Ejercicio 4 — Ver cambios

Antes de hacer commit ejecutar:

```
git diff
```

Ver exactamente qué líneas cambiaron.

---

## Ejercicio 5 — Ver historial

```
git log
```

Luego:

```
git log --oneline
```

---

## Ejercicio 6 — Crear rama

```
git branch nueva-rama
```

Cambiar a la rama:

```
git checkout nueva-rama
```

---

## Ejercicio 7 — Crear rama y cambiar en un paso

```
git checkout -b feature-header
```

Modificar archivos y hacer commit.

---

## Ejercicio 8 — Unir ramas

Volver a `main`:

```
git checkout main
```

Unir rama:

```
git merge feature-header
```

---

## Ejercicio 9 — Guardar cambios temporalmente

Modificar archivos y ejecutar:

```
git stash
```

Recuperarlos:

```
git stash pop
```

---

## Ejercicio 10 — Recuperar historial perdido

Ejecutar:

```
git reflog
```

Aprender a encontrar commits antiguos.

---


Consejo para practicar:

Crea un repositorio solo para experimentar con Git y prueba todos los comandos sin miedo.

```

---

# 🏢 20. Simulación de un flujo real de trabajo (como en una empresa)

Este ejemplo simula un día normal trabajando con Git en un proyecto.

## Paso 1 — Descargar el proyecto actualizado

Antes de empezar a trabajar:

```bash
git pull
```

Esto asegura que tienes la última versión del proyecto.

---

## Paso 2 — Crear una rama para tu tarea

Nunca trabajar directamente en `main`.

```
git switch -c feature-login
```

Ahora todo tu trabajo ocurre en esta rama.

---

## Paso 3 — Trabajar en el código

Editar archivos del proyecto.

Ver qué cambió:

```
git status
```

---

## Paso 4 — Revisar cambios

Antes de guardar el trabajo:

```
git diff
```

Esto muestra exactamente qué líneas cambiaron.

---

## Paso 5 — Guardar cambios

```
git add .
```

```
git commit -m "añade formulario de login"
```

---

## Paso 6 — Subir la rama al repositorio

```
git push origin feature-login
```

Ahora el código está en el repositorio remoto.

---

## Paso 7 — Integrar el trabajo

Cuando la funcionalidad está lista:

```
git switch main
```

Actualizar main:

```
git pull
```

Unir la rama:

```
git merge feature-login
```

---

## Paso 8 — Subir cambios finales

```
git push
```

---

## Resumen del flujo real

```
pull → crear rama → trabajar → add → commit → push → merge
```

Este es el flujo básico que usan muchos equipos de desarrollo.

---

## Navegación

← **Capítulo anterior**: [02-comandos/README.md](./02-comandos/README.md)  
← **Índice del libro**: [README.md](./README.md)  
→ **Siguiente capítulo**: [04-flujo-de-trabajo.md](./04-flujo-de-trabajo.md)
