# 🧪 Ejercicios de Git

---

## Navegación del libro

← **Capítulo anterior**: [04-flujo-de-trabajo.md](./04-flujo-de-trabajo.md)  
← **Índice del libro**: [README.md](./README.md)

---

Estos ejercicios están diseñados para practicar Git paso a paso.

---

## Índice

1. Inicializar un repositorio
2. Primer commit
3. Modificar archivos
4. Ver diferencias
5. Trabajar con ramas
6. Fusionar ramas
7. Simular trabajo con repositorio remoto
8. Usar git stash
9. Recuperar commits
10. Flujo completo de trabajo

---

## 1. Inicializar un repositorio

Crear una carpeta nueva y convertirla en repositorio Git.

```bash
mkdir practica-git
cd practica-git
git init
```

Objetivo: entender cómo empieza un proyecto con Git.

---

## 2. Primer commit

Crear un archivo y guardarlo en el historial.

```bash
touch archivo.txt
git add archivo.txt
git commit -m "primer commit"
```

Objetivo: entender cómo se guarda un cambio en Git.

---

## 3. Modificar archivos

Editar el archivo y ver qué detecta Git.

```bash
git status
```

Luego guardar el cambio:

```bash
git add archivo.txt
git commit -m "archivo modificado"
```

---

## 4. Ver diferencias

Antes de hacer commit, ver exactamente qué cambió.

```bash
git diff
```

Objetivo: revisar cambios antes de guardarlos.

---

## 5. Trabajar con ramas

Crear una rama nueva.

```bash
git branch nueva-rama
git checkout nueva-rama
```

O usar el comando moderno:

```bash
git switch -c nueva-rama
```

Objetivo: trabajar sin afectar la rama principal.

---

## 6. Fusionar ramas

Volver a la rama principal:

```bash
git checkout main
```

Unir los cambios:

```bash
git merge nueva-rama
```

Objetivo: integrar cambios de otra rama.

---

## 7. Simular repositorio remoto

Conectar con un repositorio remoto.

```bash
git remote add origin URL_DEL_REPOSITORIO
```

Subir cambios:

```bash
git push -u origin main
```

---

## 8. Usar git stash

Guardar cambios temporales.

```bash
git stash
```

Ver lista de cambios guardados:

```bash
git stash list
```

Recuperar cambios:

```bash
git stash pop
```

---

## 9. Recuperar commits

Ver historial completo:

```bash
git log
```

Ver historial extendido:

```bash
git reflog
```

Objetivo: recuperar estados anteriores del proyecto.

---

## 10. Flujo completo de trabajo

Simular un flujo real:

```bash
git pull
git status
git add .
git commit -m "nuevo cambio"
git push
```

Este es el flujo que se usa normalmente cuando trabajas con Git.

---

## Reto adicional

Crear un repositorio desde cero y realizar:

1. 3 commits
2. una rama nueva
3. un merge
4. un push al repositorio remoto

Objetivo: practicar el flujo completo de Git.

---

## Navegación

← **Capítulo anterior**: [04-flujo-de-trabajo.md](./04-flujo-de-trabajo.md)  
← **Índice del libro**: [README.md](./README.md)