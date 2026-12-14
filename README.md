# Gateway — Sesiones persistentes y agentes en segundo plano sobre llama.cpp

> **Nota de nombres:** el proyecto se publica en GitHub como
> [`interllama`](https://github.com/renzir/interllama) (nombre público del repo),
> pero internamente — código, variables y documentación — se conserva el nombre
> **Gateway**. Ambos se refieren al mismo proyecto.

Gateway ligero (Node.js + TypeScript, **cero dependencias npm**) que añade al
entorno llama.cpp existente tres capacidades:

1. **Sesiones y conversaciones persistentes** en SQLite (compartidas entre PC y móvil).
2. **Agente con herramientas** de archivos restringidas a un workspace autorizado.
3. **Tareas en segundo plano** que sobreviven al cierre del navegador o el móvil,
   con seguimiento en vivo y recuperación tras reinicios (disponibles por API;
   la consola ya no tiene panel de tareas porque el chat las sustituye).
4. **Chat en modo agente**: el chat puede usar las mismas herramientas que las
   tareas en vivo (se desactiva con `use_tools: false` o el checkbox de la UI).
   La actividad de las herramientas se muestra como un **árbol plegable**
   (estilo llama.cpp Chat): una rama por paso del agente, cada llamada con sus
   argumentos y el resultado anidado debajo; el modelo puede pedir varias
   herramientas en paralelo y todas aparecen agrupadas.
5. **Historial paginado y regeneración**: el chat carga el historial por
   páginas (botón «↑ cargar mensajes anteriores»), la última respuesta puede
   regenerarse (🔄) sin duplicar mensajes, y cuando el historial supera el
   límite de contexto se avisa cuántos mensajes antiguos no se enviaron al
   modelo.

Llama Chat y llama.cpp quedan intactos: el Gateway es un proceso aparte que se
conecta a llama-server por su API compatible con OpenAI.

## Arquitectura

```
 PC (navegador) ─┐                         ┌─ llama-server (intacto, :8080)
                 │  LAN / Tailscale        │   • Inferencia (API OpenAI-compat)
 Móvil ──────────┤ ────────────────────►   │   • Llama Chat (chat rápido, sin tocar)
                 │                         └────────────▲────────────────────┘
                 ▼                                      │
        ┌─────────────────────┐                        │
        │ GATEWAY (:8090)     │── /v1/chat/completions ┘
        │ • API REST + SSE    │
        │ • SQLite (fuente de verdad)
        │ • Cola de tareas + bucle del agente
        │ • Consola web (public/)
        └─────────────────────┘
```

El trabajo del agente vive en el proceso del Gateway, no en la conexión del
cliente: cerrar el navegador no detiene nada. Al reconectar, la consola se
rehidrata del estado persistido.

## Requisitos

- Node.js ≥ 23.6 (ejecuta TypeScript nativo e incluye `node:sqlite`).
- llama-server accesible (por defecto `http://127.0.0.1:8080`).

## Uso

```bash
# Producción (apunta al llama-server real):
npm start

# Con modelo simulado, para probar sin tocar el modelo real:
npm run mock                                  # terminal 1 (puerto 8091)
LLAMA_URL=http://127.0.0.1:8091 npm start    # terminal 2

# Verificar tool-calling del modelo real (cuando esté libre):
npm run check-model

# Para que las herramientas operen sobre una carpeta compartida concreta
# (p. ej. el workspace completo en vez del sandbox interno):
WORKSPACE_DIR=/ruta/del/compartido npm start
```

Consola web: `http://<ip-de-la-pc>:8090` (desde el móvil, la misma URL en la LAN).

La consola es a dos columnas: sesiones (con renombrar y búsqueda de mensajes)
y chat. El historial renderiza los mensajes de herramientas como bloques
plegables, igual que durante el chat en vivo.

En móvil (≤800 px) el sidebar se convierte en un **drawer deslizante**: el
botón ☰ de la cabecera lo abre y se cierra al elegir sesión, tocar el fondo
oscuro, el botón ✕ o pulsar Escape.

Cada mensaje muestra al pasar el cursor una barra de acciones: **📋 copiar,
✎ editar, 🔁 repetir y 🗑 eliminar** (en móvil van siempre visibles). Las
respuestas del modelo muestran debajo sus métricas: **⏱ duración · tokens ·
velocidad (t/s)**, calculadas con el `usage` que reporta llama-server y
persistidas en la base de datos.

Cuando el modelo encadena llamadas a herramientas, la consola dibuja un
**árbol de actividad**: un bloque plegable por respuesta con una rama «Paso N»
por ronda del agente; bajo cada rama, cada llamada (`nombre + argumentos`) y
su resultado indentado debajo (también como markdown). Durante el stream el
árbol va creciendo en vivo con pulso en la llamada en curso; al recargar, el
historial reconstruye el árbol a partir de los `tool_calls` persistidos.

El historial se carga por páginas de 50 mensajes con un botón **«↑ cargar
mensajes anteriores»** que conserva la posición de scroll. La última respuesta
del asistente incluye un botón **🔄 Regenerar** que borra la ronda anterior
(preguntar + respuestas) y vuelve a generar. Cuando el contexto enviado al
modelo se recorta, aparece un aviso ámbar: *«⚠ Contexto recortado: N
mensaje(s) antiguos no se enviaron al modelo»*. Cada llamada a una herramienta
en vivo muestra su paso numerado (*«🔧 Paso N · herramienta»*) y los
resultados de búsqueda/actividad se renderizan también como markdown.

Las respuestas del asistente se renderizan como **markdown** (títulos, listas,
negrita/cursiva, enlaces, tablas, citas y bloques de código con botón de
copia) mediante un mini-renderer propio en `public/markdown.js`, sin
dependencias. Por seguridad, todo el contenido del modelo se escapa antes de
aplicar las transformaciones (nunca se pasa a `innerHTML` sin escapar) y los
enlaces solo aceptan esquemas `http(s)`, `mailto` y `#`. El render tolera el
streaming en vivo (vallas de código sin cerrar).

## Configuración (variables de entorno)

| Variable | Defecto | Descripción |
|---|---|---|
| `GATEWAY_PORT` | `8090` | Puerto del Gateway |
| `GATEWAY_HOST` | `0.0.0.0` | Interfaz (0.0.0.0 permite el acceso móvil por LAN) |
| `LLAMA_URL` | `http://127.0.0.1:8080` | llama-server / router |
| `LLAMA_API_KEY` | — | Si llama-server usa `--api-key` |
| `DEFAULT_MODEL` | `Qwen4-92K` | Modelo por defecto |
| `DB_PATH` | `data/gateway.db` | Base de datos SQLite |
| `WORKSPACE_DIR` | `sandbox/` | Workspace autorizado para las herramientas |
| `MAX_ITERATIONS` | `12` | Límite de iteraciones del bucle del agente |
| `ENABLE_SHELL` | `false` | Habilita `exec_shell_command` (desactivada por defecto) |
| `GATEWAY_TOKEN` | *(vacío)* | Token de acceso para la API (vacío = sin autenticación) |
| `MAX_BODY_BYTES` | `1048576` | Tamaño máximo del cuerpo JSON de las peticiones (1 MB) |
| `TASK_TIMEOUT_MS` | `600000` | Timeout de cada tarea en ms (10 min; 0 = sin límite) |
| `MAX_CONTEXT_MESSAGES` | `40` | Máx. de mensajes de historial que agente/chat mandan al modelo |
| `RATE_LIMIT_MAX` | `300` | Peticiones máximas por IP por minuto (0 = desactivado) |
| `RATE_LIMIT_WINDOW_MS` | `60000` | Ventana del rate limiting en ms |

### Autenticación

Si defines `GATEWAY_TOKEN`, toda la API (`/api/*`, excepto `/api/health`) exige
la cabecera `Authorization: Bearer <token>`. La consola web lo pide la primera
vez y lo guarda en `localStorage`. Como `EventSource` no puede enviar cabeceras,
`/api/events` también acepta `?token=<token>`.

```bash
GATEWAY_TOKEN=mi-secreto npm start
```

## API (resumen)

| Método y ruta | Descripción |
|---|---|
| `GET /api/health` | Estado del Gateway |
| `GET /api/models` | Catálogo de modelos (proxy de llama-server) |
| `GET/POST /api/sessions` | Listar / crear sesiones |
| `GET/PATCH/DELETE /api/sessions/:id` | Ver sesión + mensajes / renombrar (`{title}`) / eliminar. El GET acepta `before` (id) y `limit` (defecto 50) y devuelve `has_more` |
| `POST /api/sessions/:id/chat` | Chat con streaming (SSE: `delta`, `tool_call` (con `step` y `call_id`), `tool_result` (con `step` y `call_id`), `context` (si se recortó el historial), `done`, `error`). Acepta `use_tools` (defecto true) y `regenerate: true` (borra la ronda anterior y vuelve a responder) |
| `DELETE /api/messages/:id` | Borra un mensaje suelto (botón 🗑 de la consola) |
| `GET/POST /api/tasks` | Listar / lanzar tareas del agente |
| `GET /api/tasks/:id` | Tarea + historial de eventos |
| `POST /api/tasks/:id/cancel` | Cancela una tarea en cola o en ejecución |
| `POST /api/tasks/:id/retry` | Relanza una tarea en estado final |
| `GET /api/search?q=` | Búsqueda de mensajes en todas las sesiones (incluye título de sesión) |
| `GET /api/events` | SSE global (`task`, `task_event`, `sessions_changed`, …) |

## Tests

```bash
npm test
```

Tests con `node:test` (sin dependencias): sandbox de rutas (incluidos symlinks
traicioneros), herramientas, persistencia (sesiones, renombrar, búsqueda de
mensajes), paginación del historial (`listMessagesPage`, recorte de contexto
con mensajes omitidos), regeneración de respuestas, llamadas múltiples de
tools en varias rondas (eventos con `call_id`/`step` y persistencia del
árbol), rate limiting (ventana deslizante) y API HTTP de extremo a extremo. Usan DB y workspace temporales:
no tocan los datos reales.

## Herramientas del agente

`list_dir`, `read_file`, `write_file`, `edit_file`, `grep_search`,
`file_glob_search`. Todas restringidas a `WORKSPACE_DIR`: cualquier ruta que
intente salir se rechaza, **incluidos los symlinks que escapen del workspace**
(se verifica el realpath de los ancestros existentes). `exec_shell_command`
existe pero está **deshabilitada** hasta poner `ENABLE_SHELL=true`.

## Estructura

```
src/
  config.ts   Configuración (entorno)
  db.ts       Persistencia SQLite (sesiones, mensajes, tareas, eventos)
  llama.ts    Cliente del motor de inferencia (chat completo + streaming)
  tools.ts    Herramientas del agente y ejecutor con sandbox
  agent.ts    Bucle del agente y cola de tareas en segundo plano
  events.ts   Hub SSE (notificaciones en vivo)
  server.ts   Servidor HTTP: API + consola estática
  index.ts    Arranque y recuperación tras reinicio
mock/model.ts Modelo simulado para pruebas
test/gateway.test.ts Tests automatizados (node:test)
test/toolcall-check.ts Verificación de tool-calling del modelo real
public/       Consola web (HTML/CSS/JS vanilla)
data/         gateway.db (se crea solo)
sandbox/      Workspace autorizado (se crea solo)
```

## Seguridad

- **Token de acceso opcional**: con `GATEWAY_TOKEN` definido, la API exige
  `Authorization: Bearer <token>` (o `?token=` para SSE). Sin definir, sigue
  siendo exposición solo recomendada por LAN/Tailscale.
- **Límite de tamaño de peticiones** (`MAX_BODY_BYTES`, 1 MB por defecto):
  un cuerpo mayor se rechaza con 413 antes de parsearlo.
- **Rate limiting por IP** en la API (ventana deslizante de 60 s, por defecto
  300 peticiones/min): al excederlo se responde 429 con cabecera `Retry-After`.
  Se desactiva con `RATE_LIMIT_MAX=0`. `/api/health` y los ficheros estáticos
  quedan exentos.
- Las herramientas de archivos están confinadas al workspace (con comprobación
  de symlinks); aun así, lanzar tareas permite al modelo escribir ficheros en
  el workspace autorizado. Ten presente que al ampliar `WORKSPACE_DIR` a una
  carpeta compartida grande (p. ej. todos tus proyectos), el modelo podrá leer
  y escribir **todo** lo que haya dentro de ella.
- `exec_shell_command` viene desactivada; activarla equivale a dar acceso de
  shell limitado al workspace.
- El chat corta la inferencia (`AbortController`) si el cliente se desconecta a
  mitad del stream, y las tareas tienen timeout y cancelación.

## Estado del proyecto

- [x] Fase 1: esqueleto, SQLite, API
- [x] Fase 2: sesiones persistentes compartidas + consola web
- [x] Fase 3: agente, herramientas y bucle de ejecución
- [x] Fase 4: tareas en segundo plano, progreso SSE y recuperación ante reinicios
- [x] Fase 5: seguridad (token, límite de body, sandbox anti-symlink), timeouts
      y cancelación de tareas, límite de contexto, paginación y tests
- [x] Fase 6: chat unificado con el agente — el chat usa herramientas en vivo
      (`tool_call`/`tool_result` por SSE, persistidos en la sesión)
- [x] Fase 7: renombrar sesiones, búsqueda de mensajes (API + UI), rate
      limiting por IP y tests correspondientes
- [x] Fase 8: UI unificada — eliminado el panel de tareas (el chat ya usa las
      herramientas en vivo; las tareas siguen disponibles por API) y actividad
      de herramientas en bloques plegables estilo llama.cpp Chat
- [x] Fase 9: métricas por mensaje (⏱ duración, tokens, t/s desde `usage`) y
      acciones por mensaje (copiar, editar, repetir, eliminar) con
      `DELETE /api/messages/:id`
- [x] Fase 10: renderizado enriquecido del chat — mini-renderer de markdown
      propio (`public/markdown.js`, testeable con `node:test`), bloques de
      código con copia, tablas y formato en línea; mock actualizado para
      responder en markdown
- [x] Fase 11: pulido del chat — historial paginado con «cargar anteriores»,
      botón 🔄 Regenerar (borra la ronda anterior), aviso de contexto recortado
      (evento SSE `context`), contador de pasos en llamadas a herramientas,
      barra de chat anclada abajo en escritorio y markdown también en los
      resultados de herramientas y búsquedas
- [x] Fase 12: árbol de actividad de herramientas estilo llama.cpp Chat —
      ramas por paso del agente, llamadas paralelas agrupadas, resultados
      anidados por `call_id` (en vivo y reconstruidos del historial); mock
      con guion de varias rondas
- [ ] Verificación de tool-calling con el modelo real (`npm run check-model`)
