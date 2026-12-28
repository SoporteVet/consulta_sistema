# Sistema de Consultas — Veterinaria San Martín de Porres

Aplicación web de sala de espera, consultas clínicas y tickets de laboratorio. Corre en el navegador contra **Firebase Authentication** y **Firebase Realtime Database**. No hay servidor propio en este repositorio.

## Estado de este repositorio

Este repo **no es un checkout completo**. `index.html` y `index.js` cargan módulos, estilos y assets que **no están versionados aquí**. Sin esos archivos la app no arranca o arranca a medias.

Un `<script src>` que 404 **no bloquea** los scripts siguientes (tags clásicos, sin `async`/`defer`). El fallo aparece después, cuando un global esperado (`checkAuth`, `ticketsRef`, `SERVICIOS_LABORATORIO`, `PERMISSIONS`) no existe.

Archivos presentes:

| Archivo | Rol |
|---|---|
| `index.html` | Shell de la SPA: navegación, formularios y secciones |
| `index.css` | Estilos de consultas, horario, estadísticas y layout |
| `index.js` | Consultas, filtros, horario, estadísticas, auditoría y hojas lab legacy |
| `laboratorio.js` | Tickets de laboratorio, búsqueda de clientes y servicios |
| `laboratorio.css` | Estilos del módulo de laboratorio |

Archivos referenciados y **ausentes** (bloqueo o degradación):

| Referencia | Usado para |
|---|---|
| `home.html` | Login; `index.js` redirige aquí si no hay sesión (comentario menciona `login.html`, no se usa) |
| `firebase-config.js` | Inicialización de Firebase y, en la práctica, `window.database` / `ticketsRef` / `settingsRef` |
| `auth.js` | `checkAuth`, `hasPermission`, `PERMISSIONS`, `signOut` |
| `services-data.js` | Catálogo `SERVICIOS_LABORATORIO` |
| `consentimientos-module.js` + `consentimientos.css` | Formularios de consentimiento |
| `debug-consentimientos.js` | Debug del módulo de consentimientos |
| `admin-users.js` | Modal “Administrar usuarios” |
| `lab.js` | Inyectado al final de `index.js` (`document.body.appendChild`); hojas lab legacy |
| `empresa.jpg` | Logo / favicon |
| `fix-wait-time.js`, `fix-lab-search.js`, `debug-lab-search.js`, `test-lab-functionality.js` | Parches. `laboratorio.js` llama `setupExamenRegaliaAndFirma` / `setupEditExamenRegaliaAndFirma` y `forceReloadClientesData`, que **no están definidos** aquí. Sí existe `forceUpdateClientesData()`. El vacío de resultados también llama `diagnoseLaboratorySearch()` |

Detalles y contrato esperado de esos módulos: [docs/architecture.md](docs/architecture.md).

## Cómo servir en local (cuando el checkout esté completo)

Es una app estática. Hace falta un HTTP server (Firebase Auth y RTDB no funcionan bien con `file://`).

```bash
# Python 3
python3 -m http.server 8080

# o Node
npx --yes serve -l 8080
```

Abrir `http://localhost:8080/home.html` (login) y, tras autenticarse, `index.html`.

Requisitos de runtime (CDNs, no npm):

- Firebase JS SDK **9.22.0** compat: `firebase-app`, `firebase-auth`, `firebase-database`
- Chart.js **sin pin de versión** (`cdn.jsdelivr.net/npm/chart.js`) — un major nuevo puede romper estadísticas
- Font Awesome 6.0.0

## Documentación

| Documento | Contenido |
|---|---|
| [docs/architecture.md](docs/architecture.md) | Módulos, Firebase, modelos de datos, roles |
| [docs/workflows.md](docs/workflows.md) | Flujos de consultas y laboratorio |
| [docs/runbook.md](docs/runbook.md) | Operación, backup, limpieza y fallos frecuentes |

## Convención rápida

- Identidad de sesión: `sessionStorage` (`userRole`, `userName`, `userEmail`). La autorización que se ve en este repo es **solo cliente**; no hay reglas de RTDB versionadas aquí.
- Identidad de registro: `randomId` (16 caracteres, `crypto.getRandomValues`); el `id` numérico de consulta es **visual y se reinicia por día**.
- Fechas de negocio: `YYYY-MM-DD` en zona local (`getLocalDateString`), no UTC de `toISOString()`.
- Sala de espera filtra solo por `fechaConsulta`. Tickets viejos con únicamente `fecha` (ISO) **no aparecen** en Ver Consultas; Horario sí tiene fallback.
- Búsqueda de consultas: cliente, mascota, ID paciente, factura. **No** busca cédula.
- Tras login, la pantalla por defecto es **Crear Consulta**, no la sala de espera.
- Cambiar estado de una consulta: click en la tarjeta → modal de edición (`#editEstado`). `changeStatus` existe en `index.js` pero **no tiene callers**.
- Cambiar estado lab: click en la tarjeta → `editLabTicket`. `changeLabStatus` (el único sitio que sella `fechaReportado*`) **no tiene callers**.
- El sidebar Administrativo es `admin-only`. `canViewSchedule` / `canViewStats` no abren Horario ni Estadísticas si el rol no es `admin`.
- En el modal de edición, `#editHora` (hora de cita) se pinta pero **no se envía**. `saveEditedTicket` hace `update` (merge): el valor viejo de `horaConsulta` se queda.
- `selectedServices` es un **único array global** compartido por crear y editar lab. Abrir un ticket existente pisa la selección del alta.
- `setupLabFacturaSyncForCreate()` existe y **nunca se llama**. El alta de lab no sincroniza factura hacia consultas.
- `canEditTickets` **no** abre ni cierra el modal: cualquier rol ≠ `visitas` edita la consulta. La flag solo habilita el textarea “Por cobrar”.
- El filtro “Por Facturar” no exige estado terminado: incluye espera/consultorio sin `numFactura`.
- Alta de consulta permite estado inicial `terminado` (sin `horaFinalizacion`).
- `Tec. Jimena Urtecho`: el alta guarda un espacio; el `<option>` de edición compara con **dos** espacios y no preselecciona.
- `formatDate` y `getEstadoLabel` están declaradas en **los dos** JS. Tras el load order, gana `index.js`. Las fechas lab `YYYY-MM-DD` **no** sesgan un día; un `fecha` ISO en el historial de búsqueda sale **garbled**.
- `closeModal` anima 300 ms antes de `remove()`. El **primer** `.edit-modal` del DOM es el HTML estático `#adminUsersModal`. `editTicket` (consulta) lo borra al abrir. `editLabTicket`, `deleteTicketByFirebaseKey`, `endConsultationByFirebaseKey` y `deleteLabTicket` **no** llaman `closeModal` al montar: el primer Cancelar (o el `closeModal` de éxito) cierra el de usuarios y **deja** el confirm/editor. Abrir otro modal en esa ventana deja dos overlays; Cancelar no suelta el listener de `ticket_edits`.
- `showLoadingButton` hace `querySelector` global (`.btn-save`, `.btn-delete`, `.btn-submit`), **borra el `<i>` del innerHTML** y `hideLoadingButton` **no lo restaura**. El spinner de Guardar/Terminar puede caer en “Crear usuario”; el de Eliminar, en el primer `.btn-delete` de Horario (sigue en el DOM aunque la sección esté `hidden`).
- El chip **Lista** se inyecta tarde: `filterBtns` (NodeList de parse time) no lo incluye. Tras Lista, Espera/Todos dejan **dos** chips activos. Click en una fila de Lista **no** abre el modal.
- `#editFecha` **sí** se guarda (`fechaConsulta`). `#editHora` no. Mover la fecha saca el ticket de la cola de hoy.
- `#labFechaFiltro` (búsqueda de clientes) y `#labFecha` (fecha de servicio persistida) son inputs **distintos** y no se sincronizan.
- `#adminUsersBtn` es `admin-btn`, no `admin-only`: `applyRoleBasedUI` **nunca** lo muestra. El JS de alta de usuarios no está en este repo.
- Estadísticas → periodo “Personalizado” **sin** ambas fechas pinta **todo** el histórico (el `<select>` llama `updateStatsGlobal` al cambiar; “Aplicar filtros” sí valida).
- `editTicket` interpola nombre/mascota/motivo en `innerHTML` **sin escapar**. Una comilla en el nombre rompe el modal.
- Alta de usuarios guarda rol `recepcion` (sin tilde). La hora de cita se muestra solo a `admin` / `recepción` / `quirofano`: recepción **nunca** ve `#hora`.
- El alta lab ofrece estados `reportado` / `reportado_cliente` y **no** sella `fechaReportado*`. El chip `reportado_cliente` con `<br>` activo hace que el siguiente `renderLabTickets` caiga a filtro `todos`.
- `#labEstado` está **duplicado**: el alta lab (pendiente/procesando/reportado…) y el modal legacy `openLabSheetModal` (en proceso / pendiente reportar / reportados). `getElementById('labEstado')` siempre lee el del alta.
- Tras flecha en la búsqueda lab, un re-render **no** resetea `selectedIndex`: Enter puede elegir otra fila (o ninguna) aunque el primero se vea `.keyboard-selected`.
- El checkbox “servicio realizado” solo hace `stopPropagation` en el `<input>`. Click en el **nombre** abre el editor y, si el rol es `admin`, el check se ve cambiado pero **no** se persiste.
- Las razas lab son listas hardcodeadas. Una raza fuera de esa lista no queda `selected` en edición y el save falla (“Raza es requerido”).
- Sin chip `.filter-btn.active`, la búsqueda de sala cae a `espera`; los listeners `child_*` caen a `todos`.
- En **Crear Consulta**, flechas del teclado **no** mueven el cursor: cambian de campo (grilla 2 columnas). En un textarea (motivo) flecha abajo salta a otro input. El form de lab **no** tiene este hijack.
- Abrir **Horario** (onclick + listener) **siempre** pone `#fechaHorario` = hoy. Salir y volver pierde el día que se estaba viendo; Exportar día usa esa fecha reseteada.
- Tras elegir un cliente lab, el dropdown se oculta (`display:none`) **sin** vaciar el DOM ni resetear `selectedIndex`. Enter (foco aún en `#labClienteSearch`) puede rellenar el form con **otra** fila de la lista vieja. Un `value` de `tickets` vuelve a **mostrar** el dropdown porque el input quedó en `Nombre - mascota` (≥2 chars).
- `#labSearchInput` filtra por `textContent` de la tarjeta (estado, “Cliente:”, “Realizado”, prioridad), no por campos. `formatMedicoWithLineBreak` mete `<br>` antes del apellido: buscar “Gustavo Gonzalez” (con espacio) **no** coincide.
- Las tarjetas de stats lab **no** particionan: `internos` es departamento; un ticket interno pendiente suma en Pendientes **y** en Internos.
- Ediciones “semana” = domingo **local** → **hoy**. Estadísticas “semana” = domingo–sábado con `new Date('YYYY-MM-DD')` (UTC). No son el mismo recorte.
- `canCreateTickets` **solo** oculta `#crearTicketBtn`. Tras login la app abre Crear Consulta igual y `addTicket()` no mira la flag. El alta **sí** persiste `#porCobrar`; en edición esa caja exige `canEditTickets`.
- Cada chip de sala (Espera/Todos/…) también llama un listener legacy que hace `labResultsContainer.classList.add('hidden')`. Ese nodo **no está** en `index.html` → `TypeError` en consola en cada click de filtro (el `renderTickets` real ya corrió).
- Estadísticas “Hoy” acepta `fechaConsulta` **o** la fecha UTC de `ticket.fecha`. Ver Consultas **solo** usa `fechaConsulta`: un ticket viejo puede inflar “Hoy” y no verse en sala.
- “Terminar Consulta” copia `horaFinalizacion` en `horaAtencion` si esta faltaba. El gráfico de espera para rayos/quirófano / alta ya-terminada puede salir ~0.
- `body.visitas-role #dateFilterContainer { display: none !important }` gana a `canViewSchedule`: visitas no cambia `#filterDate` aunque la flag sea true.
- Ediciones tiene periodo **Todo** (`2000-01-01` → `2100-12-31`). Estadísticas no.
- `#labTicketForm { overflow: hidden }` recorta `#labClienteResults` (absolute, max-height 300px). `data-cliente` serializa el cliente **entero** (`consultas[]` sin tope). En edición lab, peso/correo/teléfono **no** son `required` (en el alta sí).
- **Terminar Consulta** y **Eliminar** no escriben `ticket_edits`. Ediciones / el historial del modal solo cubren `saveEditedTicket`.
- `loadTickets` engancha `child_added` en el mismo tick que `once('value')`. Si `child_added` gana, la sala parpadea N veces y luego `once` hace `tickets = []` y reconstruye.
- `applyRoleBasedUI` **añade** `body.{role}-role` y **nunca quita** una clase de rol anterior. Reaplicar con otro rol deja CSS de ambos (p. ej. `visitas-role` + `admin-role`).
- `currentTicketId` / `currentLabTicketId` hacen `ticket.id + 1` **sin** `Number()`. Un `id` string concatenado (`"9"+1 → "91"`). El alta de consulta sí usa `parseInt`.
- Lista: `:contains('ALTA')` no es CSS válido; `td:last-child` es **Motivo de llegada**, no Urgencia. Horario/tarjetas tienen CSS `urgencia-alta` / `ticket-urgencia-alta` para valores que el form **no** guarda (`emergencia` / `urgencia` / `leve` / `consulta` / `prequirurgico`).
- `toggleServiceStatus` sin `firebaseKey` muta el array en memoria y **no** persiste ni revierte. Un `precio` no numérico en `SERVICIOS_LABORATORIO` tira en `precio.toLocaleString()` y deja el catálogo en blanco.
- `setActiveButton` / `showLabSection` quitan `.active` de **todos** los `nav button`, incluido `.nav-category-btn`. El submenú (`.nav-submenu.active`) **sigue abierto**; el chevron vuelve a “cerrado”. Cerrar el acordeón exige un click extra.
- Tras `loadTickets`, `updateStatsGlobal()` pinta Chart.js con `#estadisticasSection` en `.hidden` (`display:none`). `responsive: true` en un canvas oculto suele nacer 0×0. `id="waitTimeChart"` (y los otros dos canvas) colisionan con `window.waitTimeChart`: el primer `destroy()` tira (el global es el `<canvas>`).
- `getTicketDiff` guarda `antes`/`despues` con `value || ''`: `false` y `0` se ven vacíos. Desmarcar `expediente` / `listoParaFacturar` sale `true → ''`.
- `backupData` hace `link.click()` **sin** meter el `<a>` en el DOM (`exportToCSV` sí lo hace). En algunos navegadores el JSON no descarga. `exportToCSV` no llama `URL.revokeObjectURL`.
- Tras `checkAuth`, `showLoading()` pinta overlay `#loadingOverlay` (“Conectando…”) hasta `loadTickets`. La primera llamada inyecta `#loading-styles`, que también define `.button-loading` (spinners de Guardar/Eliminar).
- El mismo `DOMContentLoaded` **no espera** a `checkAuth`: Lista, búsqueda de sala y `hasPermission('canViewSchedule')` corren **en paralelo**. Si `sessionStorage.userRole` aún es `null`, Lista se inyecta (`null !== 'visitas'`). `applyRoleBasedUI` **no** quita ese chip.
- Abrir `editTicket` reescribe `#urgencia-styles`: el badge “Listo para facturar” pierde `pulseGreen` (verde) y queda naranja estático **en todas las tarjetas** hasta F5.
- `saveEditedTicket` / Terminar / Eliminar llaman `hideLoadingButton` **solo en `.catch`**. Si el spinner cayó en “Crear usuario” o un `.btn-delete` de Horario, ese control queda `disabled` tras un **éxito**. Lab (`saveLabTicket` / `saveEditedLabTicket`) sí limpia en `finally`.
- Índice lab: una fila por `cedula || idPaciente`. Varias mascotas con la misma cédula → gana la **última** del snapshot. `consultas[]` (solo memoria) guarda fecha, randomId, estado, motivoLlegada, tipoServicio, horas y `medicoAtiene` (typo → siempre `undefined`).
- `serviciosSeleccionados` persiste objetos del catálogo con `categoria` / `categoriaTitulo`, no solo id/nombre/precio/realizado.
- Estado de sala `rayosx` ≠ tipo de servicio `rayosX`. Filtros/stats usan el estado; etiquetas de servicio, el otro.
- En Lista, la columna `#` es `index + 1` del array **sin ordenar** (no el `id` visual; ese va en “N° Ticket”).
- Horario y CSV pintan `porCobrar` **crudo**. Las tarjetas de sala sí pasan por `formatPorCobrarDisplay`.
- `const edicionesBtn = getElementById('edicionesBtn')` existe al parsear y **nadie lo usa**; el HTML sigue sin ese id.
- `checkAuth` **rechazada** (no `null`) borra `.main-container` y pinta “Sesión expirada”. Eso no es el redirect a `home.html`.
- Tabla “% del Total” de stats = tickets, no asignaciones. `medicoAtiende` se parte por coma (doctor **y** técnico): los % pueden sumar **>100**. Sin médico → fila `Sin asignar`.
- Gráfico de espera: **top 10** servicios por promedio. La tabla de debajo lista todos. Personal/servicios hace `tipoServicio.toLowerCase()` y rompe labels camelCase (`rayosX` → `rayosx`).
- Ediciones “mes”/“año” cortan en **hoy**. Estadísticas “mes”/“año” cubren el calendario completo.
- CSV usa `(cell || '')`: `0` / `false` salen vacíos. Join de Ediciones es `t.id === edit.idTicket` (falla si uno es string).
- Horario y CSV “Hora” = `horaConsulta` (cita) o `horaCreacion`. **No** es `horaLlegada`. El CSV **no** trae `tipoServicio`. Horario **no** pinta `id` visual ni cédula.
- Stats “este mes”/“este año” en CR: el día **1** (`fechaConsulta`) cae en el periodo **anterior**; el día 1 del mes siguiente entra en **este**. `formatMinutesToTime` puede pintar `0h 60m` (redondeo).
- Alta de consulta acepta cualquier cédula. Lab exige `/^\d{8,12}$/` (sin letras). `toLocaleTimeString('es-ES')` no pasa `hour12: false`.
- `exportarDia` no guarda `isNaN` en el fallback de `fecha` (Horario sí): un ISO podrido tira y **no** baja el CSV.

## Novedades de esta revisión (2026-12-28)

El source en `main` sigue en `d412bc2`. Esta pasada re-verifica los docs contra `index.js` / `laboratorio.js` / `index.html` / CSS y cubre huecos que el draft del 2026-12-21 no tenía. % de personal, cap del bar de espera, `toLowerCase` vs `getNombreServicio`, toasts sobre el modal y `checkAuth` reject siguen vigentes ([runbook](docs/runbook.md)).

- Horario (primera columna) y CSV “Hora” leen `horaConsulta || horaCreacion`. Sala / Lista pintan `horaLlegada`. Una cita a las 10:00 con llegada 14:05 exporta **10:00**. Walk-in sin `#hora` exporta hora de creación. El CSV no tiene columna de `tipoServicio` / `horaLlegada` / `horaAtencion` / `horaFinalizacion` / `expediente` / `listoParaFacturar`.
- La tabla de Horario **no** incluye `id` visual ni cédula (sí ID paciente, factura, hora de atención). Para cruzar con sala usar Lista (“N° Ticket”) o el modal.
- `formatMinutesToTime`: `hrs = Math.floor(min/60)`, `mins = Math.round(min % 60)` **sin** acarreo. Un promedio 59.6 → tabla/tooltip `0h 60m`; la barra del chart sigue en 59.6. Lo mismo 119.6 → `1h 60m`.
- Stats `mes` / `ano` / `personalizado` comparan `new Date(fechaConsulta)` (UTC midnight) con cotas **locales**. En CR (UTC−6) `fechaConsulta` del día 1 es la tarde del día **anterior**: “Este mes” **omite** el 1 y **incluye** el 1 del mes siguiente. “Hoy” no tiene ese sesgo (compara strings). `exportarMes` ya tenía el mismo parse.
- `exportarDia` (fallback sin `fechaConsulta`): `new Date(ticket.fecha).toISOString()` **sin** `isNaN`. Un `fecha` inválido lanza y aborta **todo** el CSV. `mostrarHorario` sí descarta esos nodos.
- Horas persistidas: `toLocaleTimeString('es-ES', { hour: '2-digit', minute: '2-digit' })` **sin** `hour12: false`. Si el motor emite `2:05 p. m.`, `convertTimeToMinutes` da `NaN` y el ticket no entra al gráfico de espera. El sort de sala (`horaLlegada.localeCompare`) asume `HH:MM` con cero a la izquierda.
- Lab `validateLabTicketData`: cédula `/^\d{8,12}$/` tras quitar `-` y espacios. El alta de consulta **no** valida formato. Un pasaporte con letras crea la consulta y **bloquea** el alta lab (“Formato de cédula inválido”).
