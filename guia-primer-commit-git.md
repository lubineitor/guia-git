# Crea tu primer commit con Git

Esta guía está dirigida a quienes empiezan a usar Git. Crearás un repositorio local, guardarás la primera versión de un archivo `README.md` y comprobarás que aparece en el historial. Un *commit* registra una versión de los cambios preparados junto con un mensaje que los describe.

## Índice

- [Antes de empezar](#antes-de-empezar)
- [Pasos](#pasos)
- [Consulta el historial](#consulta-el-historial)
- [Problemas frecuentes](#problemas-frecuentes)

## Antes de empezar

- Abre PowerShell, Terminal de macOS o una terminal de Linux en una carpeta donde puedas crear archivos.
- Comprueba que Git está instalado con `git --version`. Si el comando no se reconoce, consulta las [opciones de instalación de Git](https://git-scm.com/downloads/).
- Ten a mano un editor de texto para crear el archivo del ejercicio.

## Pasos

### 1. Crea el repositorio

Desde la terminal, crea la carpeta del ejercicio e inicializa Git dentro de ella.

```text
mkdir practica-git
cd practica-git
git init
```

Configura el nombre y el correo que aparecerán como autoría del commit. Sustituye los valores de ejemplo por los que quieras usar en esta práctica. La configuración se aplica al repositorio actual.

```text
git config --local user.name "Tu nombre"
git config --local user.email "tu-correo@example.com"
```

### 2. Crea y prepara el archivo

1. Crea en el editor un archivo llamado **`README.md`** dentro de `practica-git`.
   - Escribe `# Mi primera práctica con Git` como primera línea.
   - Guarda el archivo.
2. Vuelve a la terminal y ejecuta estos comandos.

   ```text
   git status --short
   git add README.md
   git diff --cached
   ```

En la salida de `git status --short`, `?? README.md` indica que el archivo es nuevo y todavía no está bajo seguimiento. Tras ejecutar `git add README.md`, el estado cambia a `A  README.md` y `git diff --cached` muestra la línea añadida `+# Mi primera práctica con Git`.

Puedes comprobar qué pasa si vuelves a editar el archivo antes del commit.

1. Añade al final de `README.md` una línea de texto y guarda el archivo.
2. Ejecuta `git diff -- README.md` para ver la edición que todavía no has preparado. Ejecuta `git diff --cached -- README.md` para ver la versión que Git tiene preparada para el commit.
3. Ejecuta de nuevo `git add README.md` y repite `git diff --cached -- README.md`. La última línea ya aparecerá entre los cambios preparados.

> Si prefieres continuar con el ejemplo original, puedes pasar al commit en cuanto hayas revisado la primera versión preparada.

### 3. Guarda el commit y verifica el resultado

```text
git commit -m "Añade el README inicial"
git log -1 --oneline
git show HEAD:README.md
git status --short
```

- Comprueba que `git log -1 --oneline` muestra el identificador abreviado y el mensaje **Añade el README inicial**.
- Revisa que `git show HEAD:README.md` devuelve el contenido que quedó guardado en el commit, incluida la línea adicional si la preparaste.
- Si `git status --short` no muestra ninguna línea, no quedan cambios pendientes. Si aparece algún archivo, revisa su estado para saber si lo has dejado fuera del commit.

## Consulta el historial

Desde la carpeta `practica-git`, usa estos comandos para ver el historial resumido y revisar el cambio del último commit en el archivo del ejercicio.

```text
git log --oneline
git show HEAD -- README.md
```

- `git log --oneline` muestra el identificador abreviado y el mensaje de cada commit. El más reciente aparece arriba en un historial lineal como el del ejercicio.
- `git show HEAD -- README.md` muestra los cambios del último commit en ese archivo. Las líneas del cambio que empiezan por `+` se añadieron y las que empiezan por `-` se eliminaron. Si se reemplaza una línea, el diff muestra el texto anterior con `-` y el nuevo con `+`.

Para revisar un commit anterior, copia su identificador de `git log --oneline` y escríbelo en lugar de `HEAD`.

## Problemas frecuentes

| Mensaje o síntoma | Qué hacer |
| --- | --- |
| `not a git repository` | Entra en `practica-git` y comprueba que ejecutaste `git init` allí. |
| `Author identity unknown` | Configura `user.name` y `user.email` en el repositorio y vuelve a ejecutar el comando del commit. |
| `pathspec 'README.md' did not match any files` | Comprueba que guardaste el archivo en `practica-git` con el nombre exacto `README.md`. |

Para entender qué ocurre entre `git add` y `git commit`, consulta el capítulo [Guardando cambios en el repositorio](https://git-scm.com/book/es/v2/Fundamentos-de-Git-Guardando-cambios-en-el-Repositorio) del libro *Pro Git*.

## Información del proyecto

Esta documentación se ha elaborado utilizando Markdown.

El control de versiones se realiza mediante Git
y el repositorio remoto se encuentra alojado en GitHub.

## Próximas mejoras

- Añadir capturas del terminal para mostrar la salida esperada de cada comando.
- Incluir un ejemplo de `git restore --staged` para retirar un archivo del área de preparación.
- Ampliar la guía con un ejercicio de sincronización que use `git push` y `git pull`.

## Recomendaciones de seguridad

- Antes de hacer el commit, revisa `git diff --cached` para comprobar qué contenido quedará registrado y detectar datos personales o credenciales por error.
- Añade a `.gitignore` los archivos locales con secretos, como `.env` o las claves privadas. Si un archivo ya está bajo seguimiento, añadirlo a `.gitignore` no impedirá que Git siga registrando sus cambios.
- Si vas a publicar el repositorio, configura con `git config --local user.email` la dirección `noreply` de GitHub para evitar publicar tu correo personal en los nuevos commits.
