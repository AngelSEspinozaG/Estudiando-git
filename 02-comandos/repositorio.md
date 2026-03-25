


---

## Navegación

← **Sección anterior**: [configuracion.md](./configuracion.md)  
← **Comandos**: [README.md](./README.md)  
→ **Siguiente sección**: [cambios.md](./cambios.md)

---

# 📦 Repositorios en Git

Comandos para **crear o descargar un repositorio**.

Un repositorio es la carpeta del proyecto que contiene el historial de Git.

---

## Índice

- Inicializar repositorio
- Clonar repositorio
- Carpeta `.git`

---

## 🆕 Inicializar repositorio

Convierte la carpeta actual en un repositorio Git.

```bash
git init
```

Ejemplo:

```bash
mkdir proyecto
cd proyecto
git init
```

Después de ejecutar el comando se crea la carpeta oculta:

```
.git
```

Esta carpeta contiene **todo el historial del proyecto**.

---

## 📥 Clonar repositorio

Descarga un repositorio existente desde internet.

```bash
git clone URL_DEL_REPOSITORIO
```

Ejemplo:

```bash
git clone https://github.com/usuario/proyecto.git
```

Git descargará:

- todos los archivos
- todo el historial de commits
- todas las ramas

---

## 📁 Carpeta `.git`

Cuando se ejecuta `git init`, Git crea la carpeta:

```
.git
```

Esta carpeta contiene:

- historial de commits
- configuración del repositorio
- ramas
- objetos de Git

⚠️ Si borras `.git`, el proyecto **deja de ser un repositorio Git**.

---

## 🔎 Ver si una carpeta ya es un repositorio

Puedes comprobarlo ejecutando:

```bash
git status
```

Si Git responde con información del repositorio, significa que Git está inicializado.

Si no, mostrará un error indicando que no es un repositorio.

---

## Flujo típico

Crear repositorio nuevo:

```bash
mkdir proyecto
cd proyecto
git init
```

Clonar repositorio existente:

```bash
git clone URL
```

---

## Regla simple

Solo existen dos formas de empezar un proyecto en Git:

```
git init   → crear repositorio nuevo

git clone  → descargar repositorio existente
```


---

## Navegación

← **Sección anterior**: [configuracion.md](./configuracion.md)  
← **Comandos**: [README.md](./README.md)  
→ **Siguiente sección**: [cambios.md](./cambios.md)

---