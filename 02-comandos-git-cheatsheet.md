# Git Cheatsheet

---

## Navegación del libro

← **Capítulo anterior**: [01-conceptos-git.md](./01-conceptos-git.md)  
← **Índice del libro**: [README.md](./README.md)  
→ **Siguiente capítulo**: [03-problemas-y-rescate.md](./03-problemas-y-rescate.md)

---

## 🔎 Búsqueda rápida de comandos

Si sabes el nombre del comando, puedes encontrarlo rápido usando **Cmd/Ctrl + F** en este archivo.

Comandos más buscados:

| Acción | Comando |
|------|------|
| Ver estado del repositorio | `git status` |
| Añadir archivos | `git add` |
| Crear commit | `git commit` |
| Ver historial | `git log` |
| Crear rama | `git branch` |
| Cambiar de rama | `git checkout` / `git switch` |
| Unir ramas | `git merge` |
| Subir cambios | `git push` |
| Descargar cambios | `git pull` |
| Guardar cambios temporalmente | `git stash` |
| Recuperar commits | `git reflog` |
| Deshacer commit | `git revert` / `git reset` |

Consejo: en VS Code también puedes usar:

```
Cmd/Ctrl + Shift + O
```

y escribir por ejemplo:

```
status
branch
stash
reflog
```

para saltar directamente a la sección del comando.

## 🧭 Índice rápido de comandos

Puedes saltar directamente a los comandos más usados:

- [`git status`](#status)
- [`git add`](#add)
- [`git commit`](#commit)
- [`git log`](#historial)
- [`git branch`](#ramas)
- [`git checkout`](#ramas)
- [`git switch`](#ramas)
- [`git merge`](#conflictos)
- [`git push`](#push)
- [`git pull`](#pull)
- [`git clone`](#clone)
- [`git stash`](#utiles)
- [`git reflog`](#rescate)
- [`git reset`](#rescate)
- [`git revert`](#rescate)

Esto permite usar el **Outline de VS Code como un índice de comandos**, además del índice por secciones.

## Índice

- [⚙️ Configuración inicial](#configuracion)
- [📂 Navegación en terminal](#navegacion)
- [📁 Crear y eliminar carpetas](#carpetas)
- [📦 Crear repositorio](#repositorio)
- [➕ Añadir archivos](#add)
- [🧹 Quitar archivos del staging](#unstage)
- [💾 Guardar cambios](#commit)
- [📊 Ver estado del repositorio](#status)
- [🕓 Ver historial](#historial)
- [🌿 Ramas](#ramas)
- [☁️ Conectar con GitHub](#github)
- [⬆️ Subir cambios](#push)
- [⬇️ Descargar cambios](#pull)
- [📥 Clonar repositorio](#clone)
- [🧰 Comandos útiles](#utiles)
- [🔄 Flujo básico de trabajo](#flujo)
- [🧪 Ejemplos reales](#ejemplos)
- [⚠️ Errores comunes](#errores)
- [🚫 .gitignore](#gitignore)
- [🔧 Conflictos de merge](#conflictos)
- [🛟 Comandos de rescate](#rescate)

---

## Navegación

← **Capítulo anterior**: [01-conceptos-git.md](./01-conceptos-git.md)  
← **Índice del libro**: [README.md](./README.md)  
→ **Siguiente capítulo**: [03-problemas-y-rescate.md](./03-problemas-y-rescate.md)
<a id="configuracion"></a>
## ⚙️ Configuración inicial

### nombre de usuario
Configura el nombre que aparecerá en todos los commits que hagas en este ordenador.
```bash
git config --global user.name "Tu Nombre"
```

### email
Configura el correo asociado a tus commits; GitHub usa este email para identificarte.
```bash
git config --global user.email "email@g.com"
```

### configurar VS Code como editor
Git abrirá VS Code cuando necesite que escribas o edites un mensaje de commit.
```bash
git config --global core.editor "code --wait"
```

### comprobar que VS Code abre desde terminal
Sirve para verificar que el comando 'code' funciona en la terminal.
```bash
code .
```

### activar colores en la terminal
Hace que la salida de Git sea más fácil de leer.
```bash
git config --global color.ui true
```

### manejo de saltos de línea
Git adapta los saltos de línea según el sistema operativo.

### Windows
```bash
git config --global core.autocrlf true
```

### Mac / Linux
```bash
git config --global core.autocrlf input
```

<a id="navegacion"></a>
## 📂 Navegación en terminal

### entrar en una carpeta
Moverse dentro de una carpeta desde la terminal.
```bash
cd nombre-carpeta
```

### cambiar de unidad (Windows)
Por ejemplo pasar del disco C al disco G.
```bash
cd g:
```

### listar archivos
Muestra todos los archivos de la carpeta actual.
```bash
ls
```

### listar archivos incluyendo ocultos
Muestra también archivos ocultos como .git.
```bash
ls -a
```

<a id="carpetas"></a>
## 📁 Crear y eliminar carpetas

### crear carpeta
Crear un directorio nuevo desde la terminal.
```bash
mkdir ejemplo
```

### eliminar carpeta
Borra un directorio vacío.
```bash
rmdir ejemplo
```

<a id="repositorio"></a>
## 📦 Crear repositorio

### inicializar repositorio Git
Convierte la carpeta actual en un proyecto controlado por Git.
```bash
git init
```

<a id="add"></a>
## ➕ Añadir archivos

### añadir archivo específico
Mueve el archivo al área de preparación para el próximo commit.
```bash
git add archivo
```

### añadir todos los archivos
Prepara todos los cambios para el próximo commit.
```bash
git add .
```

<a id="unstage"></a>
## 🧹 Quitar archivos del staging

### quitar archivo del staging
Git deja de rastrear el archivo pero el archivo sigue existiendo en tu carpeta.
```bash
git rm --cached archivo
```

<a id="commit"></a>
## 💾 Guardar cambios

### crear commit con mensaje
Guarda los cambios preparados en el historial del proyecto.
```bash
git commit -m "mensaje"
```

### abrir editor para commit
Git abre el editor para escribir un mensaje más largo.
```bash
git commit
```

### commit directo
Añade automáticamente cambios de archivos ya seguidos por Git.
```bash
git commit -a -m "mensaje"
```

<a id="status"></a>
## 📊 Ver estado del repositorio

### ver estado completo
Muestra archivos modificados, añadidos y pendientes de commit.
```bash
git status
```

### estado versión corta
Misma información que status pero en formato resumido.
```bash
git status -s
```

<a id="historial"></a>
## 🕓 Ver historial

### ver historial de commits
Muestra todos los commits del proyecto.
```bash
git log
```
### Cómo salir y navegar en `git log`

Cuando ejecutas `git log`, Git abre un visor llamado **pager (`less`)**.

Dentro de ese visor puedes usar estas teclas:

| tecla | acción |
|------|------|
| `q` | salir |
| `space` | bajar página |
| `b` | subir página |
| `/texto` | buscar |
| `n` | siguiente resultado |

### historial resumido
Versión corta del historial de commits.
```bash
git log --oneline
```

### ver historial visual de ramas
Muestra el historial de commits con un gráfico de ramas y en formato resumido.

```bash
git log --graph --oneline --all
```

### ver cambios exactos de cada commit
Muestra el historial de commits junto con las diferencias (diff) introducidas en cada uno.

```bash
git log -p
```

<a id="ramas"></a>
## 🌿 Ramas

### ver ramas
Lista todas las ramas existentes en el repositorio.
```bash
git branch
```

### crear rama
Crea una nueva línea de desarrollo separada.
```bash
git branch nombre-rama
```

### cambiar de rama
Mueve tu proyecto a otra rama.
```bash
git checkout nombre-rama
```

### crear y cambiar de rama
Crea una nueva rama y cambia a ella inmediatamente.
```bash
git checkout -b nombre-rama
```

<a id="github"></a>
## ☁️ Conectar con GitHub

### añadir repositorio remoto
Conecta tu proyecto local con un repositorio en GitHub.
```bash
git remote add origin URL_DEL_REPOSITORIO
```

### ver repositorios remotos
Muestra las URLs de los repositorios remotos conectados.
```bash
git remote -v
```

<a id="push"></a>
## ⬆️ Subir cambios a GitHub

### subir rama principal
Envía la rama principal al repositorio remoto por primera vez.
```bash
git push -u origin main
```

### subir cambios posteriores
Envía commits nuevos al repositorio remoto.
```bash
git push
```

<a id="pull"></a>
## ⬇️ Descargar cambios

### descargar cambios
Trae cambios del repositorio remoto y los integra en tu proyecto.
```bash
git pull
```

### descargar sin mezclar
Descarga cambios pero no los aplica todavía.
```bash
git fetch
```

<a id="clone"></a>
## 📥 Clonar repositorio

### clonar repositorio
Descarga una copia completa del proyecto desde internet.
```bash
git clone URL_DEL_REPOSITORIO
```

<a id="utiles"></a>
## 🧰 Comandos útiles que casi nadie aprende al inicio

### guardar cambios temporalmente
Guarda cambios sin hacer commit para poder cambiar de rama.
```bash
git stash
```

### ver stash
Muestra los cambios guardados con stash.
```bash
git stash list
```

### recuperar stash
Restaura los cambios guardados con stash.
```bash
git stash pop
```

### cambiar de rama (switch)
Versión moderna y más clara que checkout.
```bash
git switch nombre-rama
```

### crear y cambiar rama (switch)
Crea una rama nueva y te mueve a ella.
```bash
git switch -c nombre-rama
```

### restaurar archivo
Descarta cambios de un archivo.
```bash
git restore nombre-archivo
```

### ver diferencias
Muestra exactamente qué cambió en los archivos.
```bash
git diff
```
### ver diferencias en staging
Muestra los cambios que ya añadiste con `git add`, pero que todavía no has confirmado con `commit`.

```bash
git diff --staged
```
### ver diferencias en staging
Muestra todos los cambios actuales comparados con el último commit (HEAD).

```bash
git diff HEAD
```


### Cómo salir y navegar en `git show`

Cuando ejecutas `git show`, Git también abre el visor **pager (`less`)**.

Dentro de ese visor puedes usar estas teclas:

| tecla | acción |
|------|------|
| `q` | salir |
| `space` | bajar página |
| `b` | subir página |
| `/texto` | buscar dentro del diff |
| `n` | siguiente resultado |

### ver commit
Muestra los cambios exactos de ese commit.
```bash
git show ID_COMMIT
```
### ver solo archivos modificados en un commit

Muestra únicamente qué archivos cambió ese commit.

```bash
git show --name-only ID_COMMIT
```
### Cómo salir y navegar en `git show`

Cuando ejecutas `git show`, Git también abre el visor **pager (`less`)**.

Dentro de ese visor puedes usar estas teclas:

| tecla | acción |
|------|------|
| `q` | salir |
| `space` | bajar página |
| `b` | subir página |
| `/texto` | buscar dentro del diff |
| `n` | siguiente resultado |

Muy útil para **inspección rápida**.

---

# 2️⃣ Ver estadísticas del commit

### ver commit
Muestra los cambios exactos de un commit específico.

```bash
git show ID_COMMIT
```
Salida típica:

Esto es **mucho más fácil de leer que el diff completo**.

---

# 3️⃣ Ver un archivo específico dentro del commit

```md
### ver un archivo específico en un commit

Permite ver cómo estaba un archivo en un commit concreto.

```bash
git show ID_COMMIT:ruta/del/archivo
```

Ejemplo:

```bash
git show 8f2c1b:index.html
```

### git blame
Permite ver quién modificó cada línea de un archivo.
```bash
git blame archivo
```

### reflog
Permite recuperar commits o estados que parecían perdidos.
```bash
git reflog
```

### eliminar archivos no rastreados
Borra archivos que Git no está siguiendo.
```bash
git clean -f
```

### buscar texto en repositorio
Busca una palabra o texto dentro de todos los archivos del proyecto.
```bash
git grep "texto"
```

<a id="flujo"></a>
## 🔄 Flujo básico de trabajo en Git

Diagrama simple del ciclo que se usa normalmente:

```bash
archivo modificado
      ↓
   git add
      ↓
   staging
      ↓
  git commit
      ↓
historial local
      ↓
   git push
      ↓
repositorio remoto (GitHub)
```

Regla simple:

```
modificar → add → commit → push
```

<a id="ejemplos"></a>
## 🧪 Ejemplos reales de uso

### Ejemplo 1 — Guardar cambios en un proyecto

```bash
git status
git add .
git commit -m "agrega estilos al header"
git push
```

Qué ocurre:

- `status` muestra los archivos modificados
- `add` prepara los cambios
- `commit` guarda el cambio en el historial
- `push` envía el commit a GitHub

---

### Ejemplo 2 — Crear una nueva funcionalidad con ramas

```bash
git checkout -b nueva-funcion
# editar archivos

git add .
git commit -m "nueva funcionalidad"
git push origin nueva-funcion
```

Esto permite trabajar sin romper la rama principal.

---

### Ejemplo 3 — Actualizar tu proyecto

```bash
git pull
```

Descarga los cambios del repositorio remoto y actualiza tu proyecto.

<a id="errores"></a>
## ⚠️ Errores comunes en Git

### 1. Hacer commit sin revisar cambios

Problema:

```bash
git commit -m "cambios"
```

Solución:

```bash
git status
```

Revisar siempre antes de hacer commit.

---

### 2. Añadir archivos que no deberían ir al repositorio

Ejemplo:

```
.DS_Store
node_modules
.env
```

Solución: usar `.gitignore`.

---

### 3. Usar `git add .` sin saber qué archivos cambian

Siempre revisar primero:

```bash
git status
```

---

### 4. Subir cambios directamente a `main`

Buenas prácticas:

```
crear rama → trabajar → merge
```

---

### 5. Perder commits por error

Comando que suele salvar proyectos:

```
git reflog
```

Permite recuperar estados anteriores del repositorio.

<a id="gitignore"></a>
## 🚫 .gitignore (ignorar archivos)

Archivo usado para decirle a Git qué archivos NO debe rastrear.

Ejemplos comunes:

```
.DS_Store
node_modules/
.env
build/
dist/
```

Uso típico:

```
touch .gitignore
```

Después añadir las reglas dentro del archivo.

Esto evita subir archivos innecesarios o sensibles al repositorio.

<a id="conflictos"></a>
## 🔧 Conflictos de merge (merge conflicts)

Ocurren cuando dos personas modifican la misma parte de un archivo.

Git mostrará algo como esto:

```
<<<<<<< HEAD
código actual
=======
código de otra rama
>>>>>>> rama
```

Cómo resolverlo:

1. Editar el archivo y elegir qué código mantener.
2. Eliminar las marcas `<<<<<<<`, `=======`, `>>>>>>>`.
3. Guardar el archivo.
4. Confirmar el cambio:

```bash
git add archivo
git commit -m "resolver conflicto"
```

<a id="rescate"></a>
## 🛟 Comandos para recuperar errores (modo rescate)

### Ver historial completo

```bash
git log
```

Permite ver todos los commits y sus IDs.

---

### Recuperar estados anteriores

```bash
git reflog
```

Muestra todos los movimientos de HEAD. Permite volver a un estado anterior.

---

### Volver a un commit anterior

```bash
git reset --hard ID_COMMIT
```

Restablece el proyecto exactamente al estado de ese commit.

---

### Deshacer un commit sin borrar historial

```bash
git revert ID_COMMIT
```

Crea un nuevo commit que revierte los cambios.

---

### Aplicar un commit específico en otra rama

```bash
git cherry-pick ID_COMMIT
```

Copia un commit de otra rama.

---

## Regla de seguridad en Git

Antes de usar comandos peligrosos:

```bash
git status
git log
```

Estos dos comandos ayudan a entender el estado del repositorio antes de hacer cambios grandes.

---
