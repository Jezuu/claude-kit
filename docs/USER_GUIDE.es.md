# Guía de uso de Claude Kit

Claude Kit sirve para **preparar el `CLAUDE.md` y la carpeta `.claude/` de cualquier proyecto** sin escribirlos a mano: reglas, comandos,
skills, subagentes, hooks, servidores MCP… Montas el proyecto en el navegador, se guarda solo y lo **descargas** (ZIP o TAR) para
copiarlo a la raíz de tu código.

> Todo lo que la aplicación genera para Claude va **en inglés**, aunque uses la interfaz en español. La interfaz en sí está en español
> e inglés (selector arriba a la derecha). Esta guía también está dentro de la aplicación: botón **?** de la barra superior.

Índice: [Empezar](#empezar) · [Mis proyectos](#mis-proyectos) · [Crear un proyecto](#crear-un-proyecto) · [El editor](#el-editor) ·
[Añadir cosas](#añadir-cosas-el-menú-nuevo) · [Plantillas](#plantillas) · [Descargar y usar](#descargar-y-usar-el-resultado) ·
[Cuentas](#cuentas-e-inicio-de-sesión) · [Datos y copias](#datos-y-copias-de-seguridad) · [Problemas frecuentes](#problemas-frecuentes)

---

## Empezar

1. Abre Claude Kit en tu navegador.
2. **Crea tu cuenta** con correo y contraseña (o con Google / GitHub, si están activados). Mira [Cuentas](#cuentas-e-inicio-de-sesión).
3. Pulsa **Nuevo proyecto**, ponle nombre y descripción, elige un punto de partida y ya estás dentro del editor.

![Pantalla de entrada](img/es/login.png)

---

## Mis proyectos

Es la pantalla principal: la lista de **tus** proyectos (cada persona ve solo los suyos).

![Mis proyectos](img/es/projects.png)

- **Nuevo proyecto**: abre el diálogo de creación (también la casilla punteada del final).
- **Tres vistas** (botones de arriba a la derecha): *Tarjetas*, *Lista* y *Compacta*. La que elijas se recuerda.
- **Abrir**: pulsa el nombre, el botón *Abrir* o cualquier parte de la tarjeta.
- En cada proyecto, tres iconos:
  - **Descargar** → menú con ZIP, TAR o TAR comprimido (`.tar.gz`).
  - **Duplicar** → crea una copia con «(copia)» en el nombre.
  - **Borrar** → pide confirmación. Desde la aplicación no se puede deshacer.
- Si la descripción es larga y se recorta, al pasar el ratón sale completa.
- Arriba a la derecha, bajo la barra: **Plantillas** ([gestionarlas](#plantillas)), **Importar** y **Copia de seguridad** ([ver datos](#datos-y-copias-de-seguridad)).

---

## Crear un proyecto

El diálogo pide:

- **Nombre** y **Descripción corta** (los dos son obligatorios). Van a la cabecera de `CLAUDE.md`. Lo que escribas aquí lo lee Claude, así que
  conviene una frase clara, mejor en inglés.
- **Punto de partida**. Elige uno:

| Opción | Qué incluye |
|---|---|
| **Vacío** | Solo `CLAUDE.md` con el nombre y la descripción. Nada más. |
| **Mínima** | Base (honestidad, nombres en inglés) y sesiones (`/start-session`, `/close-session`, notas por día). |
| **Proyecto personal** | Mínima + esqueleto de `CLAUDE.md` (arquitectura, comandos, convenciones), tareas en `TODO.md`, git seguro y verificación. |
| **Equipo con GitLab** | Issues de GitLab con `glab`, sin atribución de Claude en commits, comandos propuestos antes de ejecutarse, git seguro y verificación. |
| **Datos sensibles** | Base de datos solo lectura, seguridad por defecto, archivos protegidos con un hook y nada sin tu OK. |
| *Tus plantillas* | Las que hayas creado ([ver Plantillas](#plantillas)). |

Después de crearlo, todo se puede cambiar: el punto de partida solo ahorra trabajo.

> Algunas funciones incluyen huecos `<<…>>` (por ejemplo `<<verification command>>`) para datos que la aplicación no puede conocer: el comando de
> tests, el repositorio… Edítalos en el editor.

---

## El editor

![Editor](img/es/editor.png)

**Cabecera.** `‹ Proyectos / Nombre ✎` (vuelve a la lista; el lápiz cambia nombre y descripción), a la derecha el **estado del guardado** y **Deshacer**.

**Lista de archivos** (izquierda): `CLAUDE.md` arriba y después los apartados del proyecto.
- Cada apartado se **despliega y contrae** (flecha o nombre). Los vacíos salen contraídos; la elección se recuerda.
- El icono **ⓘ** explica para qué sirve la carpeta (al pasar el ratón; al pulsar se abre el recuadro, y en tus carpetas permite editar o quitar su descripción).
- El **+** de cada apartado crea algo directamente ahí.
- **ARCHIVOS +** (arriba) abre el menú [Nuevo](#añadir-cosas-el-menú-nuevo).
- Abajo, **Descargar**.

**Editor de texto** (centro): números de línea, colores según el tipo (Markdown, JSON, Python, shell) y, en JSON, **errores subrayados** al instante.
Arriba a la derecha del archivo: **Copiar**, **Renombrar** y **Borrar**. `CLAUDE.md` se edita libremente, pero no se puede renombrar ni borrar (el proyecto lo necesita).

**Guardado automático.** No hay botón de guardar:
- Se guarda solo medio segundo después de dejar de escribir, y también al cerrar o esconder la pestaña.
- El indicador junto a Deshacer: *girando* = guardando; **✓ Guardado** unos segundos y después solo el ✓ (pasa el ratón: «Todos los cambios guardados»); **en rojo** = algo falló o hay conflicto.
- **Conflicto**: si abres el mismo proyecto en dos pestañas y guardas en una, la otra lo detecta y **no pisa** lo guardado. Recarga esa pestaña.

**Deshacer** revierte lo último que hiciste: primero lo que escribiste en el archivo abierto (de paso en paso, como en cualquier editor) y, cuando no queda
texto que revertir, los cambios de estructura (añadir una función, borrar un archivo…). Lo deshecho también se guarda. `Ctrl+Z` dentro del editor hace lo mismo con el texto.

---

## Añadir cosas: el menú «Nuevo»

El botón **+** de ARCHIVOS abre el menú. Al pasar el ratón por cada opción verás una breve descripción.

| Opción | Qué crea | Qué te pide |
|---|---|---|
| **Función ya hecha** | Reglas en `CLAUDE.md` y archivos de una lista de piezas listas (sesiones, tareas, seguridad…). No pisa archivos que ya tengas. | Elegir la función. |
| **Comando** | `.claude/commands/<nombre>.md`: un atajo que se lanza con `/nombre`. | Nombre, para qué sirve, y *opcionalmente* un script que ejecuta (el texto se rellena solo). |
| **Skill** | `.claude/skills/<nombre>/SKILL.md`: instrucciones que Claude aplica cuando son relevantes. | Nombre, cuándo usarla, si solo se lanza con `/nombre` y qué herramientas usa sin preguntar. |
| **Subagente** | `.claude/agents/<nombre>.md`: un asistente especializado. | Nombre, cuándo delegarle, herramientas permitidas, modelo e instrucciones. |
| **Servidor MCP** | `.mcp.json` en la raíz: herramientas externas para Claude. | Nombre y, o una **URL** (remoto), o un **comando** con argumentos (local). |
| **Hook** | Una entrada en `.claude/settings.json`: ejecuta algo automáticamente cuando ocurre un evento. | Evento, herramientas (en `PreToolUse`/`PostToolUse`) y el script o comando. |
| **Script** | `.claude/scripts/<nombre>`: un programa (`.sh`, `.py`…) con permiso de ejecución. | El nombre del archivo. |
| **Archivo** | Un archivo vacío donde quieras. | La ruta (o solo el nombre, si lo creas desde el **+** de una carpeta). |
| **Carpeta** | Una carpeta propia explicada con ⓘ. | Ruta, qué va a contener y si quieres un `README.md`. |

![Menú Nuevo](img/es/add-menu.png)

### Eventos de los hooks
`PreToolUse` (antes de que Claude use una herramienta; si el script termina con código 2, la acción se bloquea), `PostToolUse` (después),
`UserPromptSubmit` (cada mensaje tuyo), `SessionStart`, `Stop` (cuando Claude termina de responder) y `Notification`.
Los scripts se referencian con `$CLAUDE_PROJECT_DIR`, así funcionan desde cualquier carpeta.

### El apartado `.claude/settings.json`
Al final de la lista, con su propio **+**. Muestra lo que ya hay (hooks, plugins, permisos, variables) y permite añadir:
- **Hook** y **Plugin** (activa un plugin de un marketplace para el proyecto; cada persona lo instala la primera vez).
- **Permiso de herramienta**: `allow` (sin preguntar), `ask` (preguntar) o `deny` (prohibir), con un patrón como `Bash(npm test)` o `Read(./.env)`.
- **Variable de entorno** (no guardes contraseñas ahí).

### El apartado `.mcp.json`
Lista los servidores MCP del proyecto y permite añadir más con su **+**. Claude Code pide aprobar un servidor de `.mcp.json` la primera vez que lo usa.

---

## Plantillas

Desde **Mis proyectos → Plantillas**:

- **Incluidas**: puedes **Borrar** las que no quieras ver al crear un proyecto (pide confirmación, como cualquier borrado). Vienen con la aplicación, así que
  **Restaurar incluidas** las recupera todas. *Vacío* siempre está disponible. **Copiar para editar** la pasa a tus plantillas con otro nombre.
- **Mis plantillas**: **+ Nueva plantilla** (nombre, descripción y las funciones que incluye), **Editar** (nombre y descripción) y **Borrar**.
- Tus cambios se guardan en tu cuenta y salen al **Crear un proyecto**.

![Gestionar plantillas](img/es/templates.png)

---

## Descargar y usar el resultado

El botón **Descargar** (abajo a la izquierda en el editor, o el icono de la tarjeta) ofrece:

- **ZIP**: se abre en cualquier sistema.
- **TAR**: sin comprimir; conserva los permisos de ejecución.
- **TAR comprimido (`.tar.gz`)**: lo habitual en Linux y macOS.

Los scripts conservan su permiso de ejecución. Si algún `.json` del proyecto no es válido, **no descarga** y te lleva a ese archivo.

Descomprime el archivo **en la raíz de tu proyecto** (donde está tu código). Verás `CLAUDE.md` y `.claude/`; abre Claude Code en esa carpeta.

---

## Cuentas e inicio de sesión

- **Correo y contraseña** (mínimo 10 caracteres). Si ves los botones de **Google** o **GitHub**, también puedes entrar con ellos.
- **Cada persona tiene su espacio**: proyectos, plantillas y preferencias propios. Nadie ve los de otra persona.
- Tu cuenta está en el menú de la esquina superior derecha (con **Cerrar sesión**).
- Tras varios intentos fallidos, el acceso se bloquea unos minutos.

---

## Datos y copias de seguridad

Tus proyectos se guardan **en el servidor, no en el navegador**: puedes abrirlos desde cualquier dispositivo iniciando sesión con tu cuenta. Cerrar la pestaña
o el navegador no pierde nada.

- **Copia de seguridad** (Mis proyectos): descarga un JSON con todos tus proyectos, plantillas y preferencias.
- **Importar**: restaura una copia de seguridad (o un proyecto exportado). No pisa lo que ya tengas: añade.

---

## Problemas frecuentes

| Problema | Qué hacer |
|---|---|
| «Ya existe una cuenta con ese correo» | Inicia sesión con esa cuenta. Las cuentas de Google/GitHub son independientes de las de contraseña. |
| He olvidado la contraseña | La aplicación no envía correos, así que no hay recuperación de contraseña. |
| No puedo borrar o renombrar `CLAUDE.md` | Es obligatorio; edítalo libremente. |
| Aviso rojo «conflicto» | Hay otra pestaña con el mismo proyecto que guardó antes. Recarga esta. |
| No me deja descargar | Algún `.json` del proyecto no es válido (por ejemplo `settings.json`): te lleva a él. |
