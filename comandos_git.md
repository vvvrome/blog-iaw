# Repaso de comandos básicos de Git y GitHub

## 1. Configuración inicial de Git

Antes de empezar a trabajar con Git, debemos configurar nuestro nombre y correo electrónico.

```bash
# Configurar nombre de usuario
git config --global user.name "TuNombre"

# Configurar correo electrónico
git config --global user.email "correo@ejemplo.com"

# Consultar la configuración
git config --list
```

- `git config`: permite modificar la configuración de Git.
- `--global`: aplica la configuración a todos los repositorios del usuario.

## 2. Crear y clonar repositorios

```bash
# Inicializar un repositorio Git
git init

# Clonar un repositorio remoto
git clone URL_DEL_REPOSITORIO

# Consultar el estado del repositorio
git status
```

- `git init`: convierte el directorio actual en un repositorio Git.
- `git clone`: descarga una copia de un repositorio remoto.
- `git status`: muestra los archivos modificados, preparados y pendientes de seguimiento.

## 3. Añadir y guardar cambios

```bash
# Añadir un archivo concreto
git add archivo.txt

# Añadir todos los archivos modificados
git add .

# Guardar los cambios en un commit
git commit -m "Descripción de los cambios"

# Modificar el último commit
git commit --amend
```

- `git add`: prepara los archivos para el siguiente commit.
- `git commit`: guarda los cambios preparados en el historial del repositorio.
- `git commit --amend`: modifica el último commit.

## 4. Consultar el historial y las diferencias

```bash
# Mostrar el historial de commits
git log

# Mostrar el historial resumido
git log --oneline

# Mostrar las diferencias entre archivos
git diff

# Mostrar los cambios preparados para commit
git diff --staged
```

- `git log`: muestra el historial de modificaciones.
- `git log --oneline`: muestra cada commit en una sola línea.
- `git diff`: permite visualizar los cambios realizados.
- `git diff --staged`: muestra las diferencias de los archivos preparados con `git add`.

## 5. Trabajar con ramas (Branches)

Las ramas permiten trabajar en diferentes funcionalidades sin modificar directamente la rama principal.

```bash
# Mostrar las ramas existentes
git branch

# Crear una nueva rama
git branch nombre-rama

# Cambiar de rama
git switch nombre-rama

# Crear una rama y cambiar a ella
git switch -c nombre-rama

# Eliminar una rama local
git branch -d nombre-rama
```

- `git branch`: muestra las ramas del repositorio.
- `git switch`: permite cambiar entre ramas.
- `git switch -c`: crea una rama nueva y cambia a ella.
- `git branch -d`: elimina una rama local que ya se ha integrado.

## 6. Fusionar ramas (Merge)

Cuando terminamos de trabajar en una rama, podemos integrar sus cambios en otra.

```bash
# Cambiar a la rama principal
git switch main

# Fusionar otra rama con la actual
git merge nombre-rama
```

- `git merge`: integra el historial y los cambios de otra rama en la rama actual.
- Es importante situarse primero en la rama que recibirá los cambios.

## 7. Conectar con GitHub (Repositorios remotos)

GitHub permite alojar repositorios Git en la nube y colaborar con otros usuarios.

```bash
# Mostrar los repositorios remotos configurados
git remote -v

# Añadir un repositorio remoto
git remote add origin URL_DEL_REPOSITORIO

# Cambiar la URL del repositorio remoto
git remote set-url origin URL_DEL_REPOSITORIO

# Eliminar un repositorio remoto
git remote remove origin
```

- `git remote`: administra las conexiones con repositorios remotos.
- `origin`: nombre habitual que se utiliza para identificar el repositorio remoto principal.

## 8. Enviar y recibir cambios

```bash
# Enviar los commits al repositorio remoto
git push

# Enviar una rama por primera vez
git push -u origin main

# Descargar e integrar los cambios remotos
git pull

# Descargar cambios sin integrarlos
git fetch
```

- `git push`: envía los commits de una rama local al repositorio remoto.
- `git pull`: descarga los cambios remotos y los integra en la rama local.
- `git fetch`: descarga información y cambios del repositorio remoto sin integrarlos en la rama actual.

**Importante:** ejecutar `git push` no crea automáticamente un Pull Request. Para ello debemos abrir una solicitud desde GitHub.

## 9. Pull Requests (PR)

Un Pull Request es una solicitud que permite proponer la incorporación de los cambios de una rama a otra.

Por ejemplo, podemos trabajar en una rama llamada `desarrollo` y solicitar que sus cambios se incorporen a `main`.

El proceso habitual es:

1. Crear una rama para trabajar.
2. Realizar modificaciones y guardarlas mediante commits.
3. Enviar la rama a GitHub utilizando `git push`.
4. Abrir GitHub y crear un Pull Request.
5. Revisar los cambios y permitir que otros colaboradores comenten.
6. Aprobar y fusionar el Pull Request mediante **Merge Pull Request**.

**Importante:** abrir un Pull Request no incorpora automáticamente los cambios a `main`. La integración se produce cuando se ejecuta la fusión (Merge).

## 10. Deshacer cambios

```bash
# Descartar modificaciones locales de un archivo
git restore archivo.txt

# Quitar un archivo de la zona de preparación
git restore --staged archivo.txt

# Crear un commit que revierta otro commit
git revert ID_DEL_COMMIT

# Mostrar los últimos commits
git log --oneline
```

- `git restore`: recupera el estado de un archivo.
- `git restore --staged`: retira un archivo de la zona de preparación sin eliminar sus modificaciones.
- `git revert`: crea un nuevo commit que revierte los cambios de otro commit.

## 11. Flujo de trabajo básico

Este sería un ejemplo de trabajo habitual utilizando Git y GitHub:

```bash
# 1. Clonar el repositorio
git clone URL_DEL_REPOSITORIO

# 2. Entrar en el directorio
cd nombre-repositorio

# 3. Crear una nueva rama
git switch -c desarrollo

# 4. Comprobar los cambios
git status

# 5. Añadir los archivos
git add .

# 6. Guardar los cambios
git commit -m "Añadir nueva funcionalidad"

# 7. Enviar la rama a GitHub
git push -u origin desarrollo
```

Después de estos pasos, debemos acceder a GitHub y crear un Pull Request para solicitar la incorporación de los cambios de `desarrollo` a `main`.

Una vez revisado y aprobado, podemos utilizar **Merge Pull Request** para integrar los cambios.

---

## Resumen de comandos

| Comando | Función |
|---|---|
| `git init` | Inicializar un repositorio |
| `git clone` | Clonar un repositorio |
| `git status` | Consultar el estado |
| `git add` | Preparar cambios |
| `git commit` | Guardar cambios |
| `git log` | Consultar historial |
| `git diff` | Comparar cambios |
| `git branch` | Gestionar ramas |
| `git switch` | Cambiar de rama |
| `git merge` | Fusionar ramas |
| `git remote -v` | Consultar repositorios remotos |
| `git push` | Enviar cambios |
| `git pull` | Descargar e integrar cambios |
| `git fetch` | Descargar cambios sin integrarlos |
| `git restore` | Descartar modificaciones |
| `git revert` | Revertir un commit |

**Nota:** Git es el sistema de control de versiones que utilizamos desde la terminal. GitHub es una plataforma que permite alojar repositorios Git, colaborar y gestionar Pull Requests desde su interfaz web.