# Crea tu primer commit con Git

Esta guía está dirigida a quienes empiezan a usar Git. Crearás un repositorio local, guardarás la primera versión de un archivo `README.md` y comprobarás que aparece en el historial. Un *commit* registra una versión de los cambios preparados junto con un mensaje que los describe.

## Índice

- [Antes de empezar](#antes-de-empezar)
- [Pasos](#pasos)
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

El primer comando muestra `?? README.md` porque Git aún no sigue el archivo. Después de prepararlo con `git add`, la salida de `git diff --cached` incluye la línea `+# Mi primera práctica con Git`.

> Si editas el archivo después de ejecutar `git add`, vuelve a prepararlo para incluir esos cambios en el commit.

### 3. Guarda el commit y verifica el resultado

```text
git commit -m "Añade el README inicial"
git log -1 --oneline
git status --short
```

`git log` muestra el identificador abreviado del commit seguido de **Añade el README inicial**. Si `git status --short` no muestra ninguna línea, la carpeta está al día con la versión que acabas de guardar.

## Problemas frecuentes

| Mensaje o síntoma | Qué hacer |
| --- | --- |
| `not a git repository` | Entra en `practica-git` y comprueba que ejecutaste `git init` allí. |
| `Author identity unknown` | Configura `user.name` y `user.email` en el repositorio y vuelve a ejecutar el comando del commit. |
| `pathspec 'README.md' did not match any files` | Comprueba que guardaste el archivo en `practica-git` con el nombre exacto `README.md`. |

Para entender qué ocurre entre `git add` y `git commit`, consulta el capítulo [Guardando cambios en el repositorio](https://git-scm.com/book/es/v2/Fundamentos-de-Git-Guardando-cambios-en-el-Repositorio) del libro *Pro Git*.
