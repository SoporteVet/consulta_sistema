# Arquitectura

SPA de una sola página (`index.html`). El JS es global (sin bundler, sin módulos ES). Firebase Realtime Database es la fuente de verdad; la UI se actualiza con listeners `child_added` / `child_changed` / `child_removed`.

La autorización observada en este checkout es **solo cliente** (`sessionStorage.userRole` + `hasPermission`). No hay reglas de RTDB ni mapa `PERMISSIONS` en el repo; no inventarlos.

## Arranque

Orden de scripts en `index.html`:

1. Firebase compat 9.22.0 (`app`, `auth`, `database`) + Chart.js (sin pin)
2. `firebase-config.js` — debe dejar `firebase` inicializado y, para laboratorio, `window.database`
3. `services-data.js` — debe definir `SERVICIOS_LABORATORIO`
4. `auth.js` — debe definir `checkAuth`, `hasPermission`, `PERMISSIONS`, `signOut`
5. `laboratorio.js`
6. `consentimientos-module.js` + `debug-consentimientos.js`
7. `index.js`
8. Parches: `fix-wait-time.js`, `admin-users.js`, `debug-lab-search.js`, `fix-lab-search.js`, `test-lab-functionality.js`
9. `lab.js` — **no** está en el HTML; `index.js` lo inyecta con `document.createElement('script')`

`index.js` en `DOMContentLoaded`:

1. `window.noRedirectOnAuth = true`
2. `checkAuth()`:
   - Resuelve con `userData` → sigue el flujo
   - Resuelve **falsy** (`null` / `undefined`) → `window.location.href = 'home.html'` (el comentario menciona `login.html`; **no se usa**)
   - **Rechaza** (`.catch`, ~L156): **no** redirige. Sustituye `innerHTML` de `.main-container` por “Sesión expirada” + botón a `home.html`. Llama `hideLoading()` aunque el overlay aún no exista (se crea dentro del `then`). Toda la SPA (sidebar, forms, scripts de UI ya parseados) queda irrecuperable hasta F5 o el botón. Distinto de un 404 de `index.html`
3. `applyRoleBasedUI(role)` — **loguea `JSON.stringify(PERMISSIONS.admin)`**. Si `PERMISSIONS` no existe, lanza `ReferenceError` **antes** de aplicar visibilidad de laboratorio / consentimientos / logout. Ese throw es **dentro del `then`**, no del `catch` de `checkAuth`: no pinta “Sesión expirada”; deja la UI a medias
4. `initAuth()` — `firebase.auth().onAuthStateChanged`; si hay user, resuelve. Si no hay user, redirige a `home.html` y **la Promise no se resuelve ni se rechaza**
5. `loadTickets()` y, si existe, `initLaboratorioSystem()`
6. Muestra `crearTicketSection` (no la sala de espera)

Hay **varios** `DOMContentLoaded` (inicio de `index.js`, ~L3919, `index.html` inline, y un listener al final). El primero **registra** `checkAuth().then(…)` y, **en el mismo tick, fuera del then**, corre ~L182–263: `hasPermission('canViewSchedule')`, `sessionStorage.userRole`, search/`#filterDate`, chip **Lista**, chip Laboratorio. Eso **no espera** a `applyRoleBasedUI` ni a que `checkAuth` escriba el rol.

- Si `userRole` aún es `null` (primera visita, storage vacío), `null !== 'visitas'` → se inyecta Lista. `applyRoleBasedUI` **no** la quita después.
- Si `hasPermission` lanza (`auth.js` / `PERMISSIONS` ausentes), ese throw **corta** el resto del handler: búsqueda y Lista no se enganchan. El `then` de `checkAuth` igual corre y `applyRoleBasedUI` vuelve a tirar en `JSON.stringify(PERMISSIONS.admin)`.
- El handler de `canViewSchedule` llama `renderTickets('fecha', today)` con `tickets` aún `[]`; el segundo argumento `date` **se ignora** (siempre lee `#filterDate`). El filtro `fecha` no existe y cae al `else` (solo recorta por día). Luego el flujo autenticado pinta `todos`/`espera`.

Tras `checkAuth` + `applyRoleBasedUI`, `showLoading()` inserta `#loadingOverlay` (“Conectando…”, z-index 9999) y, la primera vez, el tag `#loading-styles` (overlay + `.button-loading` + `@keyframes button-spinner`). `hideLoading()` hace `getElementById('loadingOverlay').remove()`. No hay guarda anti-duplicado: una segunda `showLoading()` deja dos nodos con el mismo id; `hideLoading` solo quita uno. Los spinners de botón **reutilizan** esas reglas; no están en `index.css`.

El script inline de `index.html` y el `DOMContentLoaded` ~L3919 de `index.js` **repiten** la misma lógica: ocultar hora de cita, crear otro `#urgenciaDesc`, y navegación por flechas del formulario. Quedan ids duplicados y listeners dobles.

### Navegación duplicada (sidebar)

Los botones del menú tienen `onclick` en el HTML **y** `safeAddEventListener` en `index.js`. Un click dispara ambos.

| Botón | `onclick` (HTML) | Listener extra (`index.js`) | Efecto |
|---|---|---|---|
| `#crearTicketBtn` | `navigateToSection('crearTicketSection', …)` | `showSection` + `setActiveButton` | Dos transiciones; suele ser inocuo |
| `#verTicketsBtn` | `navigateToConsultas()` | Mismo reset de filtro + `showSection` | `renderTickets` dos veces |
| `#horarioBtn` | `navigateToSection('horarioSection', …)` → `mostrarHorario()` | Otra vez `mostrarHorario()` | Horario se pinta dos veces |
| `#estadisticasBtn` | `navigateToEstadisticas()` → `updateStatsGlobal()` (periodo) | `updateStatsGlobal()` y, a los 200 ms, `renderizarGraficos*(tickets)` **sin filtrar** | Los canvas de espera / personal / servicios muestran **todo el histórico**, no el periodo |

`setActiveButton` (listener extra de Crear/Ver/Horario/Stats) y `showLabSection` (lab) hacen `document.querySelectorAll('nav button').forEach(… remove('active'))`. Eso incluye `.nav-category-btn`, no solo `.submenu-btn`. El panel `.nav-submenu.active` **no se cierra** (`max-height: 200px` sigue). El chevron (`.nav-category-btn.active .category-arrow`) deja de estar rotado: el acordeón se ve “cerrado” y el hijo sí `.active`. `toggleSubmenuHTML` decide abrir/cerrar mirando el **botón** de categoría: tras visitar un hijo, el primer click re-marca el botón (el panel ya estaba abierto); el segundo sí quita `.nav-submenu.active`. `setActiveSubmenuButtonHTML` (el `onclick`) solo toca `.submenu-btn`; el desajuste lo introduce el listener extra / `showLabSection`.

El click de `#horarioBtn` corre **dos** veces (HTML `onclick="navigateToSection('horarioSection', …)"` + `safeAddEventListener`). **Ambos** escriben `#fechaHorario.value = getLocalDateString()` y llaman `mostrarHorario()`. No hay memoria del día que el usuario había elegido: salir a Estadísticas y volver pinta **hoy**. `exportarDia` / `exportarMes` leen `#fechaHorario` en ese momento.

`#administrativoCategory` tiene clase `admin-only`. Aunque `hasPermission('canViewSchedule')` o `canViewStats` sea true, el padre se oculta si el rol no es `admin`. Esas flags solo servirían si el HTML se reestructura.

Los listeners en vivo de `loadTickets` (`child_added` / `child_changed` / `child_removed`) hacen lo mismo si `#estadisticasSection` tiene clase `active`: llaman `updateStatsGlobal()` (números del periodo) y acto seguido `renderizarGraficosPersonalServicios(tickets)` con **el array completo**. Cualquier alta, edición o borrado de consulta mientras Estadísticas está abierta vuelve a pisar los canvas. `showSection` pone `active` con 50 ms de delay; durante esa ventana el refresh en vivo no corre.

El éxito de `loadTickets` (arranque, `#estadisticasSection` aún `.hidden` → `display: none`) **ya** llama `updateStatsGlobal()`. `hideLoading()` corre **antes** (el overlay “Conectando…” ya no está); Chart.js igual mide un canvas `display:none`. Se crea con `responsive: true`: el tamaño interno suele ser 0×0. Abrir Estadísticas más tarde no siempre recalcula ese size; el overwrite de ~200 ms sí vuelve a `new Chart()`, y un resize de ventana también. Hasta entonces los gráficos pueden verse vacíos o aplastados aunque las tarjetas de números estén bien.

Los tres canvas tienen id igual al global de la instancia: `#waitTimeChart` → `window.waitTimeChart`, `#chartServiciosPersonal` → `window.chartServiciosPersonal`, `#chartDistribucionServicios` → `window.chartDistribucionServicios`. Antes del primer `new Chart()`, ese global **es el elemento** (named access). El `if (window.waitTimeChart) { window.waitTimeChart.destroy() }` tira `destroy is not a function` (está en `try/catch`; el de personal/servicios además asigna `null`). Después de la primera creación el global es la instancia y el destroy posterior sí corre. En consola, un “Error al destruir gráfico anterior” al **primer** pintado es este choque, no Chart.js roto.

Globals que **este repo usa y no define** (deben venir de `firebase-config.js` / `auth.js` / parches):

- `ticketsRef` → `firebase.database().ref('tickets')`
- `settingsRef` → contador `currentTicketId`
- `window.database` → usado por `laboratorio.js` (`lab_tickets`, lectura de `tickets`)
- `PERMISSIONS`, `hasPermission(flag)`
- `checkAuth()`, `signOut()`
- `setupExamenRegaliaAndFirma()`, `setupEditExamenRegaliaAndFirma()`, `forceReloadClientesData()`, `diagnoseLaboratorySearch()` — invocados desde `laboratorio.js` y **no definidos** aquí. `forceUpdateClientesData()` sí está en este archivo (otro nombre). Si `setupExamenRegaliaAndFirma` lanza, `initLaboratorioSystem` aborta **después** de enganchar el form y **antes** de `setDefaultLabDate` / `setupClientesDataListener`. Si `setupEditExamenRegaliaAndFirma` lanza al abrir un ticket, no corre `initEditServiceSelection`.

`laboratorio.js` se carga **antes** que `index.js`. No llama a `generateRandomId` / `getLocalDateString` / `showNotification` en parse time; las usa después, cuando `index.js` ya definió esas funciones (hoisting de `function` + init en `DOMContentLoaded`).

### Colisión de nombres globales (`formatDate`, `getEstadoLabel`)

Los dos archivos declaran las mismas funciones en el scope global. El último script en ejecutarse gana.

| Orden | Archivo | `formatDate('2026-10-19')` | `formatDate('2026-10-19T15:00:00.000Z')` | `getEstadoLabel('espera')` |
|---|---|---|---|---|
| 1 | `laboratorio.js` | `new Date('YYYY-MM-DD')` → UTC midnight → en CR **18/10/2026** | `toLocaleDateString` correcto | `En Espera` |
| 2 | `index.js` | split `-` → **19/10/2026** (sin `Date`) | `19T15:00:00.000Z/10/2026` (**garbled**) | `En sala de espera` |
| 3 | `lab.js` (inyectado al parsear `index.js`, L4232; **404** en este checkout) | desconocido | desconocido | desconocido |

En la SPA combinada de este checkout (`lab.js` ausente) **gana `index.js`**. Las tarjetas lab (`formatDate(ticket.fecha)`, `YYYY-MM-DD` del `<input type="date">`) **no** sesgan un día. El historial de búsqueda lab pinta `consultas[].fecha`; si el ticket no tenía `fechaConsulta` y se copió `ticket.fecha` ISO, la etiqueta sale rota.

Llamadas que ven la versión ganadora (runtime, no parse time):

- Lab: `createLabTicketElement`, `getLabStatusDisplay`, `displaySearchResults`, empty state de `filterLabTicketsByDate`
- Consultas: tarjetas (`fechaConsulta`), CSV (`getEstadoLabel`)

`index.js formatDate('')` devuelve `''`. El de `laboratorio.js` sobre vacío daría `Invalid Date`.

Si se recupera un `lab.js` que vuelva a declarar `formatDate`, esa será la vigente: no asumir el splitter de `index.js` hasta ver el archivo.

`laboratorio.js` no usa `ticketsRef` global: crea `window.database.ref('tickets')` y `window.database.ref('lab_tickets')`.

`window.tickets` se reasigna tras cada carga/cambio para que consentimientos y lab lean el mismo array.

`window.ticketsRef` **nunca se asigna**. El listener legacy de `renderLabResults` (`if (typeof window.ticketsRef !== 'undefined')`) no se engancha aunque existiera el HTML.

Al parsear `index.js` hay un `renderTickets('espera')` suelto (~L1247) antes de autenticar: vacía `#ticketContainer` con la lista aún vacía.

## Mapa de módulos (código presente)

```
index.html          UI: consultas, lab, consentimientos, horario, stats, ediciones
index.js            Consultas + stats + horario + auditoría + hojas lab legacy
laboratorio.js      Tickets lab independientes (nodo lab_tickets)
```

Hay **tres caminos de laboratorio**. No están unificados.

| Camino | Dónde | Nodo Firebase | Estado en este checkout |
|---|---|---|---|
| Tickets lab (vigente) | `laboratorio.js` | `lab_tickets` | UI y listeners en HTML/JS presentes |
| Hojas / resultados (legacy) | `index.js` `openLabSheetModal` | `lab_sheets/{ticket.id}` | Función en `window`; **cero callers** en este checkout. Clave = `id` **visual del día** (colisiona entre días). Estados propios: `en proceso`, `pendiente reportar`, `reportados`. El modal crea **otro** `#labEstado` (el alta lab ya tiene ese id). `getElementById('labEstado')` al guardar lee el del alta, no el del modal. Prefill lee `window.labSheets[ticket.id]`; **nadie** carga ese objeto desde Firebase |
| Filtro “Laboratorio” / lista de hojas | `renderLabResults`, `renderLabSheets` | Filtra `tickets` por substring de `tipoServicio` (`panel`, `perfil`, `hemograma`, `quimica`, `test`, `analito`, `laboratorio`) | JS busca `#labFilterBtn`, `#labResultsContainer`, `#labContainer`, `#labSheetBtn` — **no existen** en `index.html` |

Un ticket `lab_tickets` **no** cambia el estado de la consulta, salvo el intento de copiar número de factura (ver workflows). Ese intento en el **alta** no está enganchado: `setupLabFacturaSyncForCreate()` no tiene callers.

## Firebase Realtime Database

Rutas observadas en el código presente:

| Path | Escritor | Contenido |
|---|---|---|
| `tickets` | `index.js` (`ticketsRef.push/update/remove`) | Consultas de sala de espera |
| `tickets` (lectura) | `laboratorio.js` | Autocompletar cliente / historial de consultas |
| `lab_tickets` | `laboratorio.js` | Tickets de laboratorio |
| `ticket_edits` | `index.js` al guardar edición | Auditoría de cambios de consulta |
| `settings` (vía `settingsRef`) | `loadTickets` | `{ currentTicketId }` — máximo **global**, no diario |
| `lab_sheets/{consulta.id}` | `openLabSheetModal` | Hoja legacy (estado + texto de exámenes) |

`cargarHistorialEdiciones` usa `ticket_edits.orderByChild('fecha')`. En RTDB eso exige índice `.indexOn: "fecha"` (o descarga el árbol completo y avisa en consola). Ese índice **no** está versionado aquí.

El historial en vivo del modal de edición (solo `admin`) usa `ticket_edits.on('value', …)` **sin** `orderByChild` y filtra en cliente por `randomId`. Baja el árbol entero en cada cambio. La columna **Factura** de esa tabla pinta `ticket.numFactura` del objeto en memoria (**hoy**), no un campo del `edit` ni `edit.cambios.numFactura`. Varias filas de auditoría muestran el mismo número actual.

El checkbox “Listo para facturar” escribe con `firebase.database().ref('tickets')` (no el alias `ticketsRef`). Funciona si el SDK está inicializado aunque el alias no exista.

### Poda automática en `loadTickets`

Al cargar, **borra de Firebase** cualquier hijo de `tickets` que no tenga `id != null` **y** `mascota`. El mismo criterio aplica en `child_added`. No escribir registros de prueba incompletos en `tickets`.

`lab_tickets` **no** se poda.

`child_changed` solo actualiza si la `firebaseKey` **ya está** en el array local. Un nodo que se creó incompleto, se podó, y luego se completó en Firebase no reaparece hasta recargar.

`loadTickets` registra listeners cada vez que se llama. Una segunda llamada duplica `child_added` / `child_changed` / `child_removed`.

Tras el `once`, el arranque (fuera de `loadTickets`) pisa `currentTicketId` con el max **del día**: `Math.max(...todaysTickets.map(t => t.id)) + 1` **sin** `parseInt`. `addTicket` **no** lee esa variable: recalcula `nextVisualId` con `parseInt(t.id, 10)`. El reset diario solo afecta a quien lea `currentTicketId` / `settings` a mano.

El `on('child_added')` se registra **en el mismo tick** que `once('value')`, **fuera** del `.then`. El SDK dispara `child_added` por cada hijo ya existente al enganchar. Dos órdenes:

1. `child_added` gana: `tickets[]` aún vacío → cada hijo hace `push` + `renderTickets` (N pintadas de sala incompleta) → el `once` hace `tickets = []` y reconstruye. Estado final correcto; parpadeo al cargar.
2. `once` gana: el array ya tiene keys → el `if (!tickets.some(t => t.firebaseKey === …))` evita el doble push **y** no re-pinta.

`currentTicketId` en ese `once` se actualiza con `entry.id + 1` (concatenación si `id` es string). El alta (`addTicket`) calcula el `id` visual del día con `parseInt(t.id, 10)`. Un import que deje `id` como `"9"` puede escribir `settings.currentTicketId = "91"` y no altera el número que ve el usuario (ese sale del max del día).

### Listeners duplicados sobre `tickets`

`index.js` (`loadTickets`) y `laboratorio.js` (`setupClientesDataListener`) escuchan el mismo nodo. En lab el orden de registro es:

1. `once('value')` → `updateClientesDataFromSnapshot` (incluye `consultas[]`)
2. `on('value')` → rebuild completo
3. `on('child_added')` / `on('child_changed')` → `addClienteFromTicket` (`updateClienteFromTicket` es un alias)

`updateClientesDataFromSnapshot` (rebuild `value`) mete cada ticket en un `Map` con clave `ticket.cedula || ticket.idPaciente`. Un dueño con **dos mascotas** (misma cédula) queda en **una** fila: `Nombre`, `'nombre mascota'` y `Especie` se pisan con el **último** ticket del `Object.values` (orden de keys RTDB, no de fecha). `consultas[]` **sí** acumula; el display del dropdown muestra una sola mascota.

Cada entrada de `consultas[]` (solo memoria, no se escribe en `lab_tickets`):

| Campo | Origen |
|---|---|
| `fecha` | `fechaConsulta \|\| fecha` (ISO si falta el primero) |
| `randomId` | ticket |
| `estado` | ticket |
| `medicoAtiene` | `ticket.medicoAtiene` — el campo real es `medicoAtiende` → **siempre `undefined`** |
| `motivoLlegada`, `tipoServicio`, `horaLlegada`, `horaAtencion` | ticket |

`addClienteFromTicket` **reescribe** el cliente **sin** `consultas`. Tras cualquier alta o edición, ese cliente deja de pasar el filtro de fecha hasta el próximo rebuild por `value`.

`loadClientesData()` solo vuelve a llamar `setupClientesDataListener()`. Si se invoca a mano, **duplica** esos listeners.

Tras rebuild, `notifyClientesDataUpdated()`:

1. Dispara `document` event `clientesDataUpdated` (`detail.count`, `detail.timestamp`). `setupClienteSearch` lo escucha y, si `#labClienteSearch` tiene ≥2 caracteres, llama `searchClientes` **al momento**.
2. Llama `updateActiveClienteSearch()`, que vuelve a buscar a los **300 ms**.

Una sola mutación de `tickets` puede relanzar la búsqueda lab **dos veces**.

## Modelo: consulta (`tickets`)

Creado en `addTicket()`:

| Campo | Notas |
|---|---|
| `id` | Entero visual: `max(id del día) + 1` según `fechaConsulta` |
| `randomId` | 16 chars alfanuméricos; clave de UI/edición |
| `nombre`, `cedula`, `mascota`, `tipoMascota` | Cliente / paciente |
| `idPaciente` | ID clínico |
| `motivo`, `motivoLlegada` | Textos |
| `estado` | Ver [estados de consulta](#estados-de-consulta) |
| `urgencia` | `consulta` \| `prequirurgico` \| `emergencia` \| `urgencia` \| `leve` (se guarda en minúsculas) |
| `tipoServicio` | Valor del `<select>` (p. ej. `consulta`, `hemograma`, `panel_plus`) |
| `medicoAtiende` | `"Dr. …, Tec. …"` concatenado |
| `numFactura`, `porCobrar`, `expediente` | Facturación / Argus |
| `fecha` | ISO timestamp de creación |
| `fechaConsulta` | `YYYY-MM-DD` del formulario. **Obligatoria para Ver Consultas**: todos los filtros de sala comparan solo este campo (sin fallback a `fecha`) |
| `horaCreacion`, `horaLlegada` | `HH:MM` local al crear (`toLocaleTimeString('es-ES')`) |
| `horaConsulta` | Hora de cita del formulario (`#hora`), si el rol ve el campo y se envió. En **edición** el input `#editHora` **no se lee** |
| `horaAtencion` | En el camino vivo (`saveEditedTicket`) solo se escribe si el estado pasa de `espera` a `consultorio*` y el campo está vacío. `rayosx` / `quirofano` no la setean. El input de hora de atención del modal **no tiene `id`**; el código busca `#editHoraAtencion` (inexistente), así que no hay preview |

Campos que aparecen en edición / listados, no siempre en el alta:

- `listoParaFacturar` (boolean; el checkbox escribe en Firebase al cambiar, sin esperar submit)
- `sinCosto` (boolean; el filtro “Por Facturar” excluye `sinCosto === true`). **Este repo no lo escribe** — solo lo lee
- `editCount` (incrementa en cada save si el rol es `consulta_externa`, incluso si el formulario no cambió)
- `firebaseKey` — **solo en memoria**; se elimina antes de `update`

`saveEditedTicket` arma un objeto **parcial** (sin `randomId`, `fecha`, `horaLlegada`, `horaCreacion`, `horaConsulta`) y hace `update` (merge). Esos campos no se borran. **`fechaConsulta` sí va en el payload** (`#editFecha`): cambiar el día mueve el ticket de la cola de sala (todos los filtros de Ver Consultas recortan por ese campo). `#editHora` sigue sin leerse, así que `horaConsulta` no cambia. Antes del `update`, cualquier propiedad `undefined` se coerciona a `''` (un omitido accidental puede vaciar un string). `getTicketDiff` compara keys del objeto nuevo con `!==`, pero persiste `value || ''` (`false`/`0` → celda vacía en Ediciones). Tras el `update`, si la sección `active` no es `#verTicketsSection` ni `#horarioSection`, llama `renderTickets()` sin argumentos (filtro default `todos`).

`saveEditedTicket` / `confirmEndConsultationByFirebaseKey` llaman `showLoadingButton(document.querySelector('.btn-save'))`. `confirmDeleteByFirebaseKey` usa `querySelector('.btn-delete')`. Ver [closeModal](#superficie-pública-funciones-globales-útiles): el primer match no es el botón del overlay que el usuario está viendo.

`editTicket` **no** comprueba `hasPermission('canEditTickets')`. Cualquier rol ≠ `visitas` abre el modal desde la tarjeta o desde el lápiz de Horario (ese lápiz se pinta siempre). `canEditTickets` solo habilita el textarea “Por cobrar” (además de excluir `recepcion` y el tope de `consulta_externa`). El resto de campos (estado, factura, médico, motivo, …) es editable.

El checkbox “Listo para facturar” escribe `{ listoParaFacturar }` al cambiar y **no** incrementa `editCount`. Con el botón Guardar deshabilitado (≥7 saves de `consulta_externa`), el toggle sigue vivo.

`endConsultationByFirebaseKey` abre un `.edit-modal` de confirm **sin** `closeModal()` previo (igual que Eliminar). El `update` manda `{ ...ticket, estado, horaFinalizacion }` (objeto local completo, sin `firebaseKey`). Si otro cliente cambió campos mientras tanto, el write local los pisa. `confirmEndConsultationByFirebaseKey` toma el primer `.btn-save` del documento para el spinner.

El `<select id="estado">` de **alta** no incluye `cliente_se_fue`. Ese valor solo se asigna al cambiar estado.

El HTML ya trae `#urgenciaDesc`; el script inline de `index.html` **y** `index.js` crean **otros** `div#urgenciaDesc` (tres nodos, ids duplicados). `getElementById` actualiza el primero del árbol. Las descripciones inline no cubren `prequirurgico`. Si falta `urgencia` en un ticket viejo, `editTicket` defaulta a `'normal'`, valor que **no** está en el `<select>`.

El icono del badge de estado solo distingue `espera` (hourglass) y `consultorio*` (user-md). `rayosx`, `quirofano`, `cliente_se_fue` y `terminado` pintan el mismo `check-circle`.

El `<select id="estado">` de **alta** incluye `terminado`. `addTicket` lo persiste tal cual y **no** escribe `horaFinalizacion` (solo setea `horaAtencion` si el estado inicial es `consultorio1`–`5`). Esos tickets nacen “terminados” sin marca de fin y sin pasar por el flujo de sala.

`#editModal`, `#statusModal` y `#adminModal` del HTML no se usan: edición, cambio de estado, Terminar y Eliminar crean un `.edit-modal` en el DOM. `#adminModal` es un cascarón “Panel de Administración”; el alta de usuarios vivo es `#adminUsersModal`.

Búsqueda de sala (`#ticketSearchInput`): `nombre`, `mascota`, `idPaciente`, `numFactura`. **No** incluye `cedula`. El `input` y el `change` de `#filterDate` leen el chip activo con fallback `'espera'`. Los listeners `child_*` de `loadTickets` y `saveEditedTicket` usan fallback `'todos'`. Si no hay `.filter-btn.active` (o el `active` está en Lista y el querySelector toma otro), búsqueda y live refresh pueden pintar colas distintas.

El chip **Lista** no está en el HTML: el `DOMContentLoaded` **pre-auth** (~L227) lo `appendChild` al `.filter-container` si `sessionStorage.userRole !== 'visitas'` (un `null` cuenta como “no visitas”). `applyRoleBasedUI` no lo oculta después. `const filterBtns = document.querySelectorAll('.filter-btn')` corre **al parsear** `index.js`, antes de ese append, y es un NodeList estático. Los clicks de Todos/Espera/Consultorio/Terminados/Por Facturar solo hacen `filterBtns.forEach(... remove('active'))`: **no** quitan `active` de Lista. El handler de Lista sí usa `querySelectorAll` (vivo) y limpia todos. Resultado: Lista → Espera deja **dos** chips marcados. `querySelector('.filter-btn.active')` (listeners `child_*`, `saveEditedTicket`, Terminar/Eliminar) devuelve el **primero** en orden de DOM (casi siempre el chip estático, no Lista). Si no hay `.active`, el fallback de esos listeners es `'todos'`. La tabla Lista hace `return` **antes** del sort por `horaLlegada` y **antes** de registrar click en filas: no abre `editTicket`. La primera columna `#` pinta `index + 1` del array **en el orden que vino de Firebase**, no el `id` visual (ese va en “N° Ticket”) ni la posición de cola. La columna Estado pinta el valor crudo; el `innerHTML` de cliente/mascota/motivo no se escapa.

CSS de Lista: `.excel-tickets-table td:last-child { font-weight: bold }` y `.excel-tickets-table td:last-child:contains('ALTA')`. `:contains()` no existe en CSS (es API de jQuery): la regla **no aplica**. `last-child` es **Motivo de llegada** (12 columnas), no Urgencia. La negrita cae en el motivo de todas las filas. Las clases `excel-estado-*` sí se asignan al `<tr>` (espera / consultorio* / terminado / rayosx / quirofano / cliente_se_fue).

El `else` de `renderTickets` (filtro que no es `todos`/`espera`/`consultorio`/`terminado`/`urgentes`/`lista`/`porFacturar`) recorta solo por `fechaConsulta` e **incluye** `terminado` y `cliente_se_fue`. `todos` los excluye. `canViewSchedule` llama `renderTickets('fecha', today)` en el `DOMContentLoaded` (antes de que `loadTickets` termine: contenedor vacío). Un `data-filter` nulo (chip Lista a medias, o el `<br>` de lab en otro flujo) cae en ese mismo `else`.

`porFacturar` hace `ticket.numFactura.trim()`. La búsqueda de sala hace `idPaciente.toLowerCase()` / `numFactura.toLowerCase()`. El HTML guarda strings; un nodo de Firebase con número (consola, sync) lanza `TypeError` y **deja la cola en blanco**. Ediciones (`cargarHistorialEdiciones`) tiene el mismo `.toLowerCase()` sobre esos campos: un solo ticket numérico tumba el historial.

Tras armar el HTML de cada tarjeta, si `hasPermission('canDeleteTickets')` se concatena un `</button>` **sin** tag de apertura (comentario: “Botón de eliminar solo para admin (hover)”). El botón real de Eliminar va después, en `.ticket-actions`. El parser del navegador puede reparentar nodos de la tarjeta.

El modal de edición incluye casi el mismo catálogo de `tipoServicio` que el alta, más un valor extra `prequirurgico` (en alta eso es urgencia, no servicio) y `test_sida_leucemia` duplicado.

Tarjetas: clase `ticket-urgencia-{urgencia}`; `prequirurgico` añade `ticket-prequirurgico-bg`; si `tipoServicio` contiene `inyectable`, añade `ticket-inyectable`. El check visual aparece en cualquier estado distinto de `espera`. El badge `.listo-para-facturar-badge` nace en el tag inyectado `#urgencia-styles` con fondo verde y `animation: pulseGreen 2s infinite`. El **primer** `editTicket` hace un `replace` sobre ese tag y deja el badge naranja **sin** animación. El cambio es global (todas las tarjetas) hasta F5; no hay restore al cerrar el modal.

### Médicos hardcodeados (listas que no coinciden)

| Superficie | `Dr. Gustavo …` |
|---|---|
| Alta (`#doctorAtiende`), lab (`#labMedicoSolicita`), filtro lab (`#labMedicoFilter`) | `Dr. Gustavo Gonzalez` (sin tilde) |
| Modal de edición (`#editDoctorAtiende`) | `Dr. Gustavo González` (con tilde) |

`editTicket` parte `medicoAtiende` por coma y asigna al `<select>` solo si el string **es idéntico**. Un ticket creado con `Gonzalez` no preselecciona doctor. Guardar sin reelegirlo deja `editDoctorAtiende === ''` y el update escribe solo el técnico (o vacío).

El asistente `Tec. Jimena Urtecho` tiene el mismo tipo de mismatch **dentro del modal**: el `value` (y el alta) usan un espacio (`"Tec. Jimena Urtecho"`); la comparación `selected` y el texto visible usan dos (`"Tec.  Jimena Urtecho"`). Tras `split` + `trim` el valor guardado nunca coincide. Guardar sin reelegirla deja `#editAsistenteAtiende === ''`.

`getNombreServicio` no traduce `test_distemper`, `test_parvovirus` ni `rx_control` (sí están en el alta). En estadísticas esos labels salen crudos.

`renderizarGraficosPersonalServicios` y el pie (`renderizarGraficoDistribucionServicios`) hacen `(tipoServicio || 'consulta').trim().toLowerCase()` **antes** de `getNombreServicio`. El mapa usa camelCase en `rayosX`, `retiroHilos`, `corteUnas`, `quitarPuntos`, `tomaMuestras`: tras lowercasing el lookup falla y la tabla / el pie / el stacked bar pintan `rayosx`, `retirohilos`, etc. `renderizarGraficosTiempoEspera` **no** lowercased: ahí esos mismos keys sí salen como “Rayos X” / “Retiro de hilos”. No es un fallo de datos.

### Estados de consulta

| Valor | UI |
|---|---|
| `espera` | En Sala de Espera |
| `consultorio1` … `consultorio5` | Consultorio N |
| `rayosx` | En Rayos X. El `<select id="tipoServicio">` usa **`rayosX`** (X mayúscula) para el servicio. No son el mismo string: filtros/stats/sala leen `estado`; `getNombreServicio` / CSV de tipo leen `tipoServicio` |
| `quirofano` | En Quirófano |
| `cliente_se_fue` | Cliente se fue |
| `terminado` | Consulta Terminada |

Camino vivo (click en la tarjeta → `#editEstado` → `saveEditedTicket`):

- `horaAtencion`: solo `espera` → `consultorio1`–`5` si el campo está vacío. No aplica a `rayosx` / `quirofano`, ni a un consultorio que no venía de `espera`.
- `horaFinalizacion`: se escribe si el estado pasa a `terminado` / `cliente_se_fue` y aún no existía.
- El filtro de sala activo se conserva.

`changeStatus` (solo consola) **no tiene callers**. Si se invoca a mano: `consultorio*` (cualquier origen) setea `horaAtencion`; `terminado` / `cliente_se_fue` hace `update` y `return` **sin** `closeModal()`; cualquier otro estado fuerza el filtro `terminado`.

`endConsultationByFirebaseKey` sí cierra el confirm, escribe `horaFinalizacion` y, si faltaba, `horaAtencion`. Esa `horaAtencion` **no** es llegada→mesa: `confirmEndConsultationByFirebaseKey` copia `horaFinalizacion` (el mismo `HH:MM` local). Tickets que nunca pasaron `espera` → `consultorio*` (rayos, quirófano, alta ya `terminado`) quedan con espera ≈ 0 en el gráfico (`horaLlegada` vs `horaFinalizacion` || `horaAtencion`).

Ni Terminar (`confirmEndConsultationByFirebaseKey`) ni Eliminar (`confirmDeleteByFirebaseKey`) hacen `ticket_edits.push`. El log de auditoría **solo** lo escribe `saveEditedTicket` cuando `getTicketDiff` no está vacío. Un cierre o borrado desde la tarjeta no aparece en Ediciones ni en el historial del modal.

## Modelo: ticket de laboratorio (`lab_tickets`)

Creado en `handleLabTicketSubmit()`:

| Campo | Notas |
|---|---|
| `id`, `randomId` | `id` = máximo global en `lab_tickets` + 1 (no se reinicia por día); `randomId` de 16 chars (`generateRandomId` de `index.js`, ya cargado al submit) |
| Cliente / paciente | `nombre`, `cedula`, `mascota`, `tipoMascota`, `edad`, `raza`, `peso`, `sexo`, `idPaciente` |
| `fecha` | Fecha de servicio (`#labFecha`). **No** es `#labFechaFiltro` (ese input solo recorta el autocompletar de clientes) |
| `fechaCreacion`, `horaCreacion` | Alta |
| `serviciosSeleccionados` | Array de objetos del catálogo (incl. `realizado` al marcar). El alta hace spread de `getAllServices()`: cada ítem lleva también `categoria` (key del catálogo) y `categoriaTitulo`. Esos dos campos **se persisten** en RTDB |
| `serviciosIds`, `serviciosNombres`, `totalServicios` | Denormalizado **solo en el alta** (`getSelectedServicesData`). El modal de edición escribe `serviciosSeleccionados: [...selectedServices]` y **no** recalcula esos tres campos |
| `prioridad` | `rutina` \| `urgente` \| `emergencia` |
| `medicoSolicita`, `departamento` | `consulta_externa` \| `internos` |
| `examenRegalia` | `si` \| `no` — el campo solo se muestra si el médico es `Dr. Luis Coto` o `Dr. Randall Azofeifa` |
| `firmaDigital` | **No se escribe en el alta.** Solo el modal de edición lee `#editFirmaBase64`. La UI de firma espera `setupExamenRegaliaAndFirma` (ausente aquí). En edición, el contenedor de firma solo se pinta si `examenRegalia === 'si'` **y** el rol es `admin` |
| `observaciones`, `notasLaboratorio` | |
| `paquete` | `no_aplica` \| `castracion` \| `limpieza` |
| `correo`, `telefono`, `factura` | Contacto / factura |
| `estado` | Ver abajo |

`selectedServices` es un **único array global**. `initEditServiceSelection` lo reemplaza con los servicios del ticket. `initServiceSelection` (al abrir Crear Ticket Lab) **no** lo vacía: `createServiceItem` / `updateSelectedServicesList` reutilizan lo último que quedó en memoria (típicamente el ticket que se acaba de editar). `resetLabForm` sí lo limpia, pero solo tras un alta exitosa. `resetLabForm` / `form.reset()` **tampoco** ponen a `''` los globals `currentSearchTerm` / `currentFilterCategory`. `initServiceSelection` llama `loadAllServices()` (catálogo completo, ignora esos globals) y **vuelve** a registrar `setupServiceEventListeners`. Un `change` posterior de `#categoryFilter` sí corre `filterAndDisplayServices()` con el término viejo (el input de búsqueda ya está vacío). Cada visita a Crear Lab duplica esos listeners.

`setDefaultLabDate` escribe **hoy** en `#labFecha`, `#labFechaFiltro` y `#labFilterDate`. Los tres inputs son independientes: cambiar el filtro de búsqueda no toca la fecha de servicio que se persiste, y al revés.

Validación al crear:

- Servicios: al menos uno (`selectedServices.length > 0`)
- JS (`validateLabTicketData`): `nombre`, `cedula`, `mascota`, `raza`, `sexo`, `idPaciente`, `medicoSolicita`, `departamento`
- HTML `required` **además** (solo el alta, `#labTicketForm`): `peso`, `telefono`, `correo`, `fecha`, `prioridad`, `paquete`, `estado`, `#labFechaFiltro`
- El modal de edición (`#editLabPeso`, `#editLabCorreo`, `#editLabTelefono`) **no** pone `required`. `validateLabTicketData` tampoco incluye esos campos: Guardar puede vaciar peso/contacto que el alta habría bloqueado
- Cédula: `/^\d{8,12}$/` sobre el valor sin `-` ni espacios. El alta de **consulta** no tiene este check (cualquier texto). Un pasaporte con letras o una cédula de 7 dígitos crea la consulta y **bloquea** el submit lab (“Formato de cédula inválido”). La búsqueda lab por `Identificacion` igual puede listar ese cliente.
- El correo **no** se valida en JS (el HTML del alta lo marca `required` pero acepta cualquier texto)

`currentLabTicketId` se recalcula en el listener `value` de `lab_tickets` (`max(id)+1`, otra vez `ticket.id + 1` **sin** `Number()`). Un `id` guardado como string concatena (`"9"+1 → "91"`). Tras un `push` exitoso, `saveLabTicket` también hace `currentLabTicketId++` **y** el `value` lo vuelve a calcular: en una sola sesión no suma de más, pero dos altas concurrentes pueden chocar el `id` visual; `randomId` y la key de Firebase siguen siendo únicos.

El listener de `lab_tickets` solo vuelve a pintar la lista si `#verLabSection` **no** está `hidden`. Al abrir Ver Tickets Lab, `showLabSection` renderiza el filtro por defecto (`admin` → `todos`, resto → `pendiente`) **sin** sincronizar la clase `active` de `.lab-filter-btn`. Si el usuario había dejado otro filtro marcado, el botón y la lista pueden discrepar.

El click de `.lab-filter-btn` lee `e.target` (no `currentTarget`) y también hace `e.target.classList.add('active')`. El botón `reportado_cliente` trae un `<br>` interno (`index.html`); click en el texto o el `<br>` deja `filter === null` **y** puede marcar `active` en el `<br>` (el chip visible pierde el estado). Ese mismo click **vacía** `#labMedicoFilter`. `filterLabTickets(..., null)` cae al `default: return true` (equivalente a `todos`). Después, `saveEditedLabTicket`, `confirmDeleteLabTicket` y el listener `value` de `lab_tickets` hacen `activeFilterBtn.getAttribute('data-filter')`: un `<br>.active` devuelve `null` y el fallback de esos callers es `'todos'` (se pinta el histórico completo).

Búsqueda de clientes (`searchClientes`):

- Texto: `Nombre`, `Identificacion` (cédula), `nombre mascota`, `Id`, o cualquier palabra del query en nombre/mascota
- Fecha obligatoria: `cliente.consultas[].fecha === #labFechaFiltro`
- Orden: coincidencia exacta (nombre/mascota empieza por el query), luego `ultimaActualizacion` desc
- Tope: **8** resultados
- `ultimaActualizacion` en el rebuild `value` es `new Date().getTime()` al **crear** cada entrada del `Map` (no la fecha del ticket). Tras cualquier `value`, todos los clientes quedan “recién actualizados”: el punto verde de 30 s y el desempate por recencia no discriminan.

Los resultados se pintan con `innerHTML`. `highlightText` escapa el query para regex, **no** el nombre/cédula/mascota. Un valor con HTML se interpreta. `data-cliente` es `JSON.stringify(cliente)` con `"` → `&quot;`: serializa el objeto **entero**, incluido `consultas[]` (todas las visitas, sin tope). El display recorta a **8** filas; el atributo no. Un cliente frecuente genera atributos enormes; `JSON.parse` en `selectCliente` puede fallar o ir lento.

`#labTicketForm` tiene `overflow: hidden` (`laboratorio.css`). `#labClienteResults` es `position: absolute; top: 100%; max-height: 300px` dentro de un `.form-group` `position: relative`. El panel se recorta al box del form (no overlay sobre el resto de la página). Hay **dos** bloques `.cliente-search-*`: el primero pinta `.selected` azul fuerte / texto blanco; el segundo (más abajo) pinta `.selected` **igual que** `:hover` (`#e3f2fd`). Gana el segundo.

Hover sobre un resultado pone clase `.selected` y **no** actualiza `selectedIndex` (sigue en `-1` hasta ArrowDown/Up). El `mouseenter` además **quita** `.selected` de todas las filas (incluida la del teclado) y la pone en la del mouse: la fila que se ve elegida **no** es la de Enter. Enter usa solo el índice. El primer item recibe `.keyboard-selected` (otra clase) al pintar: se ve elegido; Enter no lo toma. Hover y teclado no comparten estado. `displaySearchResults` **tampoco** asigna `selectedIndex = 0` ni lo resetea a `-1`. El índice vive en el closure de `setupClienteSearch`. Tras ArrowDown (p. ej. índice 2) un nuevo `searchClientes` (otro carácter, `clientesDataUpdated`, cambio de `#labFechaFiltro`) pinta otra lista con el primero `.keyboard-selected` y deja el índice viejo: Enter elige la fila 2 de la lista nueva, o no elige nada si esa lista es más corta. `hideSearchResults` (Escape / click fuera) sí pone `selectedIndex = -1`.

`selectCliente` **no** llama `hideSearchResults()`. Solo hace `resultsContainer.style.display = 'none'` y pone `#labClienteSearch.value = Nombre + ' - ' + mascota`. Los `.cliente-search-item` siguen en el DOM; `selectedIndex` no se toca; el foco no se mueve. Enter (el `keydown` hace `preventDefault`, así que **tampoco** envía `#labTicketForm`) toma `items[selectedIndex]` de esa lista oculta y pisa nombre/cédula/mascota. Como el input queda con ≥2 caracteres, `notifyClientesDataUpdated` (inmediato) y `updateActiveClienteSearch` (300 ms) relanzan `searchClientes` en el próximo `value` de `tickets` y **vuelven a mostrar** el dropdown.

`#labSearchInput` no busca por campos: `filterLabTicketsBySearch` hace `ticket.textContent.toLowerCase().includes(searchTerm)` (el caller ya pasa el término en minúsculas). Coincide estado (“pendiente”), labels (“cliente”, “realizado”, “urgente”), teléfono, observaciones. `formatMedicoWithLineBreak` pinta `nombres<br>apellido`: el `textContent` no conserva el espacio original, así que “gustavo gonzalez” no matchea y “gonzalez” sí. Un `renderLabTickets` posterior recrea las tarjetas y **tira** el recorte (el input puede seguir con texto).

`updateLabStats` escribe 8 números sobre **todo** `labTickets`: 7 cubos de `estado` + `internos` (`departamento === 'internos'`). Un interno pendiente incrementa Pendientes **y** Internos. La suma de las tarjetas es `total + count(internos)`, no `total`. Los cubos no se recortan por el chip activo.

Si el recorte de `#labSearchInput` deja cero visibles, **no** se muestra el bloque “No hay tickets de laboratorio” (ese HTML solo sale cuando `renderLabTickets` recibe un array vacío).

`renderLabTickets` ordena con `new Date(fechaCreacion + ' ' + horaCreacion)`. Un ticket sin esas marcas (o con hora mal formada) produce `Invalid Date`; el sort queda inestable (`NaN - NaN`).

`fechaReportado` / `fechaReportadoCliente` solo se escriben en `changeLabStatus`, que **no tiene callers**. El camino vivo (`editLabTicket` → `#editLabEstado` → `saveEditedLabTicket`) cambia `estado` **sin** sellar esas fechas. El **alta** (`handleLabTicketSubmit`) también lee `#labEstado` (opciones: `pendiente`, `procesando`, `reportado`, `reportado_cliente`, `laboratorio_externo`, `cliente_no_contesta`) y persiste el valor **sin** timestamps. Un ticket puede nacer ya “reportado” y no entrar en el recorte por fecha. Los filtros de fecha de `reportado_cliente` / `cliente_no_contesta` aceptan `fechaCreacion` **o** `fecha` **o** `fechaReportado*`: aparecen el día de alta/servicio, no solo el día reportado.

Las tarjetas de stats (`#totalLabTickets`, etc.) no siguen el chip activo (ver `updateLabStats` arriba).

Estados lab:

| Valor | Filtro UI |
|---|---|
| `pendiente` | Pendiente |
| `procesando` | En proceso |
| `reportado` | Reportados Lab (las fechas `fechaReportado` / `horaReportado` **no** se sellan en el camino vivo) |
| `reportado_cliente` | Por reportar al cliente (`fechaReportadoCliente` / `horaReportadoCliente` igual: solo `changeLabStatus`) |
| `laboratorio_externo` | Laboratorio externo |
| `cliente_no_contesta` | Cliente no contesta |

El botón de filtro **Internos** no es un estado: `ticket.departamento === 'internos'`.

Tickets viejos pueden traer `tipoExamen` en lugar de `serviciosSeleccionados`; la UI aún lo muestra.

El índice de clientes (`clientesData`) guarda cada consulta con `medicoAtiene: ticket.medicoAtiene`. El campo real del ticket es `medicoAtiende`. La lectura usa la key mal escrita: el valor es **siempre `undefined`**. El historial de la búsqueda nunca pinta médico.

`updateClientesDataFromSnapshot` usa `ticket.fechaConsulta || ticket.fecha` como `consultas[].fecha`. `ticket.fecha` es ISO (`2026-10-05T…`); `#labFechaFiltro` es `YYYY-MM-DD`. Un ticket sin `fechaConsulta` **nunca** coincide con el filtro de fecha.

`addClienteFromTicket` busca un cliente existente con `c.Identificacion === ticket.cedula || c.Id === ticket.idPaciente` (OR, no AND). Un ticket con `cedula` vacía puede matchear a otro cliente solo por `idPaciente` (o al revés) y **reemplaza** esa fila (sin `consultas`).

`formatDate` de **`laboratorio.js`** hace `new Date(dateString)` + `toLocaleDateString('es-ES')`. Un `YYYY-MM-DD` se parsea como UTC midnight: en Costa Rica (UTC−6) mostraría el día anterior. **En la SPA combinada esa función no está viva** (ver [colisión de nombres](#colisión-de-nombres-globales-formatdate-getestadolabel)): gana el splitter de `index.js`, así que `ticket.fecha` `YYYY-MM-DD` se pinta el día correcto. Lo que **sí** se rompe es un `consultas[].fecha` ISO (`ticket.fecha` de consulta sin `fechaConsulta`): el splitter produce `05T…Z/10/2026`.

`selectCliente` rellena nombre, cédula, mascota, ID y tipo. **No** llama `updateRazasSelect()` y **no** rellena edad, peso, sexo, correo ni teléfono. Asignar `labTipoMascota.value` no dispara `change`: el `<select>` de razas puede seguir mostrando la lista canina por defecto.

Las razas no salen de Firebase: arrays `razasCaninas` / `razasFelinas` / `razasOtras` en `laboratorio.js` (perro → caninas, gato → felinas, conejo/otro → `SRD`/`Mestizo`/`Común`/`Otra`). `updateRazasSelect` (alta) y `setupEditRazasSelector` (modal) reconstruyen el `<select>` desde esas listas. En edición, `selected` solo si `ticket.raza === raza` (string exacto). Una raza libre, un alias (`Labrador` vs `Labrador Retriever`) o un gato con raza canina deja el combo en “Seleccionar raza” (`value === ''`). `validateLabTicketData` exige `raza` no vacío: Guardar falla hasta elegir una opción de la lista.

Sincronización de factura:

| Superficie | Función | ¿Se llama? |
|---|---|---|
| Alta `#labFactura` | `setupLabFacturaSyncForCreate` → `syncLabFacturaToConsultaByClienteData` → `window.updateConsultaTicketFactura` | **No.** `setupLabFacturaSyncForCreate` no tiene callers |
| Edición `#editLabFactura` | `setupLabFacturaSyncForEdit` → `window.syncFacturaBetweenSystems` | Sí se engancha el listener; el target **no está** en este repo |

Aunque existiera `updateConsultaTicketFactura`, el alta no lo invocaría con el código presente.

Si alguien engancha `setupLabFacturaSyncForCreate`, `syncLabFacturaToConsultaByClienteData` recorre `window.tickets` y actualiza **todos** los que coincidan por `cedula` **o** `idPaciente` y tengan `numFactura` vacío. No recorta por día ni por `fechaConsulta`. Un cliente con varias consultas abiertas recibiría el mismo número en todas. El match usa `.trim()` sobre `numFactura` (mismo TypeError si el campo es número).

`setupLabFacturaSyncForEdit` pasa `ticket.randomId` (no `firebaseKey` ni el `id` visual) como segundo argumento de `syncFacturaBetweenSystems(factura, ticketId, 'laboratorio')`. Si el helper ausente espera una key de Firebase o un id de consulta, el sync de edición apunta al registro equivocado.

El alta usa `<select id="labMedicoSolicita">` (lista fija). El modal usa `<input id="editLabMedico">` (texto libre). `#labMedicoFilter` hace `medicoSolicita.toLowerCase().includes(filtro.toLowerCase())` y **solo** se aplica si el chip activo es `reportado`, `reportado_cliente` o `cliente_no_contesta`. En pendiente/procesando/internos/lab externo el valor del `<select>` se ignora (el contenedor además se oculta). Un typo o un nombre que no está en las opciones del filtro no aparece en esas colas.

`querySelector('[data-service-id="' + id + '"]')` no distingue el catálogo de **alta** (sigue en el DOM, `hidden`) del del **modal**. `updateEditServiceSelectionUI` / `updateServiceSelectionUI` pueden marcar el checkbox oculto del alta. `toggleEditServiceSelection` al re-añadir un servicio hace `push(getServiceById(...))` (objeto del catálogo, **sin** `realizado`): desmarcar y volver a marcar borra el progreso.

`setupServiceEventListeners` / `setupEditServiceEventListeners` no tienen guardia “once”. Cada visita a Crear Lab o cada apertura del modal acumula `change`/`input` en los filtros del catálogo.

`deleteLabTicket` / `confirmDeleteLabTicket` no revalidan `userRole`. El botón solo se oculta si el rol no es `admin`; desde consola cualquier sesión con reglas RTDB permisivas puede `remove()` el nodo. No limpia consultas ni `lab_sheets`.

`getServicesDisplayForTicket` pinta un `<input class="service-status-checkbox">` con `onclick="event.stopPropagation()"` y un `<label>` alrededor del nombre. Solo el input corta el bubble: click en el **texto** llega al `click` de `.lab-ticket` y abre `editLabTicket`. El `onchange` igual dispara `toggleServiceStatus`. Rol `laboratorio`: se persiste **y** se abre el modal. Rol `admin`: notificación de error, el check ya cambió en el DOM, `serviciosSeleccionados` no se toca; el siguiente `renderLabTickets` lo devuelve. El update (si corre) manda **todo** el objeto del ticket, no solo `realizado`.

`toggleServiceStatus` invierte `realizado` en el objeto **en memoria** y solo entra al `labTicketsRef.update` si hay `firebaseKey`. No hay `else` ni revert. Un ticket sin key (stub, import a medias) deja el check visual cambiado hasta el próximo `value`.

Las tarjetas usan `class="lab-ticket-status ${ticket.estado}"`. `laboratorio.css` pinta los estados vivos **y** dos valores que el form **no** ofrece: `.tomada`, `.completado`. Un nodo legacy con esos estados **sí** lleva el color (la clase coincide); `getLabStatusDisplay` muestra el string crudo (`tomada` / `completado`, no están en el mapa de labels); los chips de filtro no los incluyen (solo salen en `todos` / el `default: return true`). Tampoco hay botones `.lab-btn-edit` / `.lab-btn-status` / `.lab-btn-print` en el HTML vivo (el CSS sí los define); editar es click en la tarjeta, no hay print.

No hay print/PDF/export de tickets lab en este archivo (el comentario `// Imprimir ticket de laboratorio` está vacío; sigue el flujo de delete).

`clearClientesSearchCache()` está definida y **no tiene callers**. `showClientesUpdateIndicator` solo corre desde `forceUpdateClientesData`, no desde los listeners en vivo.

## Auditoría (`ticket_edits`)

En cada `saveEditedTicket` con diff no vacío:

```
{ idTicket, usuario, email, fecha, hora, cambios: { campo: { antes, despues } }, randomId? }
```

`firebaseKey` no entra en el diff. `fecha` del log usa `toISOString().split('T')[0]` (**UTC**, no `getLocalDateString`). El filtro “semana” de la sección compara ese string UTC contra `getLocalDateString(domingo)` → `getLocalDateString(hoy)` (no hasta el sábado). Un edit del domingo CR después de las 18:00 tiene `fecha` = lunes UTC y **no** entra en “hoy” ni en “semana” de ese domingo.

`getTicketDiff` solo recorre keys del objeto **nuevo** (`!==`, sin coerción). Campos que desaparecieron del payload no se loguean. El valor que se **guarda** es `oldTicket[key] || ''` / `newTicket[key] || ''`: `false` y `0` se serializan como `''`. Desmarcar `expediente` o `listoParaFacturar` deja en Ediciones `true →` (celda vacía), no `true → false`. Un ticket que nunca tuvo el flag (`undefined !== false`) puede loguear vacío → vacío aunque el `if` haya visto diferencia. `consulta_externa` incrementa `editCount` **antes** de armar el diff: un Guardar sin cambios igual deja `editCount` en el log y consume el cupo.

Terminar Consulta y Eliminar **no** pasan por esta función: no hay fila de auditoría para esos eventos.

`cargarHistorialEdiciones` une cada fila con `tickets.find(t => t.id === edit.idTicket)`: el `id` es **visual del día**, así que un edit del ticket #3 de ayer puede mostrar cliente/mascota del #3 de hoy. El `===` **no** coacciona tipo: un `id` importado como `"3"` (string) no matchea `idTicket: 3` → Cliente/Mascota `N/A` aunque el ticket exista. `saveEditedTicket` copia `ticket.id` tal cual al log.

Ediciones `mes` = `${year}-${month}-01` → `getLocalDateString(hoy)` (**month-to-date**). `ano` = `YYYY-01-01` → hoy (**year-to-date**). Estadísticas `mes` / `ano` van al **último día del mes** / **31 dic**. Un edit con `fecha` UTC de mañana (domingo CR 18:00) no entra en Ediciones “mes” de este mes si “hoy” local aún es el domingo; stats “mes” sí puede incluirlo vía `Date` UTC. No igualar los dos recortes (el desfase de “semana” es el mismo patrón).

La tabla HTML tiene **9** columnas (incluye Factura); las filas pintan **8** (Fecha, Hora, Usuario, Email, ID, Cliente, Mascota, Cambios). La búsqueda sí filtra por `numFactura`; la columna no se renderiza. Empty/loading usan `colspan="8"`. Las celdas de cambios interpolan `val.antes` / `val.despues` (y usuario/email/cliente/mascota) en `innerHTML` **sin escape**: un valor con `<` o `"` se interpreta. `edit.idTicket.toString()` en el filtro de búsqueda tira si `idTicket` falta.

La sección `#edicionesSection` existe (paginada, 25 filas), pero **no hay botón** `#edicionesBtn` en el sidebar: la vista no es alcanzable por navegación. Al parsear, `const edicionesBtn = document.getElementById('edicionesBtn')` queda `null` y **ningún** `safeAddEventListener` / `onclick` lo usa (a diferencia de `crearTicketBtn` / `verTicketsBtn`). `navigateToSection('edicionesSection', …)` **tampoco** llama `cargarHistorialEdiciones()`: la tabla queda en el HTML vacío hasta pulsar paginación, búsqueda o “Aplicar filtros” (esos handlers sí cargan). Atajo: `navigateToSection('edicionesSection', 'verTicketsBtn'); cargarHistorialEdiciones();`. El historial en vivo del modal de edición (solo `admin`, `window._ticketEdicionesListener`) sí une por `randomId` — y **descarta** logs sin ese campo (`edit.randomId === ticket.randomId`). `saveEditedTicket` solo pone `randomId` en el log si lo resolvió (`ticket.randomId` o búsqueda por `id`); un edit viejo / parcial sale en Ediciones (join por `idTicket`) y el modal dice “No hay ediciones para este ticket”.

Estado de paginación (globales, editables en consola): `paginaActualEdiciones` (default 1), `elementosPorPagina` (25), `edicionesGlobales` (último recorte). Cambiar periodo / buscar / “Aplicar filtros” resetea a página 1; `cargarHistorialEdiciones()` a mano **no**, salvo que la página actual quede fuera de rango.

## Roles (observados en este código)

El mapa `PERMISSIONS` vive en `auth.js` (ausente). Lo que **sí** está hardcodeado aquí:

| Rol | Laboratorio (nav) | Consentimientos | Vista consultas | Notas en este repo |
|---|---|---|---|---|
| `admin` | Sí | Sí | Filtro “Todos”; borra lab y consultas según `hasPermission` | Único rol que ve el bloque Administrativo (`admin-only`) |
| `consulta_externa` | Sí | Sí | Default “En espera” | Tras 7 `saveEditedTicket` se deshabilita Guardar; botón “Terminar Consulta” aunque no tenga `canDeleteTickets` |
| `internos` | Sí | Sí | Default espera | |
| `quirofano` | Sí | Sí | Default espera | Ve hora de cita en edición (`admin`, `recepción`, `quirofano`) |
| `laboratorio` | Sí | Sí | Default espera | Único rol que **persiste** el checkbox “servicio realizado” (`toggleServiceStatus`). `admin` ve el control; el handler sale con error y **no** revierte el check visual |
| `visitas` | No | No | Tarjeta sin cédula/factura/motivo consulta/por cobrar; **sí** nombre, médico, ID, motivo llegada, horas. Click no edita. Sin búsqueda ni chip Lista | Sidebar colapsable (`#menuToggleBtn`). `#adminUsersBtn` no aplica |
| `recepcion` / `recepción` | Nav lab: no (no está en `allowedLabRoles`) | Sí | | `recepcion` no edita “Por cobrar”. Hora de cita (`#hora` / `#editHora`) se muestra si el rol está en `["admin", "recepción", "quirofano"]`. El alta de usuarios guarda `recepcion` **sin** tilde: ese rol **nunca** ve el campo |

El formulario de alta de usuarios en el HTML **no** ofrece `admin` ni `laboratorio`. El modal `#adminUsersModal` (`class="edit-modal"`, oculto) y el botón `#adminUsersBtn` (`admin-btn`, `display:none`) **no** los enciende `applyRoleBasedUI`. La lógica esperada está en `admin-users.js` (ausente). Además, el primer `closeModal()` **elimina** `#adminUsersModal` del DOM: ver [closeModal](#superficie-pública-funciones-globales-útiles).

Flags usados (definidos fuera de este repo): `canCreateTickets`, `canViewStats`, `canViewSchedule`, `canExportData`, `canViewFullTicket`, `canDeleteTickets`, `canEditTickets`.

`canCreateTickets` **no** es un gate de submit. `applyRoleBasedUI` solo hace `#crearTicketBtn.style.display = 'none'` si la flag es false (y solo en el branch no-admin). Tras `initAuth` + `loadTickets` el arranque **siempre** llama `showSection(crearTicketSection)` y marca `#crearTicketBtn.active` (aunque el botón esté `display:none`). `addTicket()` lee el form y hace `ticketsRef.push` sin `hasPermission`. Ocultar el nav no impide el alta (URL, refresh, o el form que sigue montado).

El alta **sí** persiste `#porCobrar` (`addTicket` L1115). En edición, el textarea “Por cobrar” exige `canEditTickets` y excluye `recepcion` / `consulta_externa` con `editCount >= 7`. Un rol que no puede *añadir* notas de cobro en el modal **sí** puede dejarlas al crear.

El contenedor `#dateFilterContainer` (fecha en sala de espera) se muestra en JS si `hasPermission('canViewSchedule')` (`classList.remove('hidden')`). `applyRoleBasedUI` pone `body.{role}-role`. Para `visitas`, `index.css` tiene `body.visitas-role #dateFilterContainer { display: none !important; }`: la flag no gana. Visitas con `canViewSchedule` sigue viendo el día de `#filterDate` al cargar (hoy) y no puede cambiarlo. Horario y Estadísticas del sidebar, no: el padre es `admin-only`.

`exportarDia` exige `canExportData`. **`exportarMes` y `backupData` no comprueban permiso** (los botones viven en bloques `admin-only` del HTML).

La columna **Hora** del CSV es `ticket.horaConsulta || ticket.horaCreacion` (cita, o marca de alta). **No** es `horaLlegada`. Un ticket con cita 10:00 y llegada 14:05 exporta 10:00; un walk-in sin `#hora` exporta `horaCreacion`. Horario usa el mismo criterio en la primera columna (`horaConsulta || horaCreacion || '-'`). Sala y Lista sí pintan `horaLlegada`. El CSV **omite** `tipoServicio`, `horaLlegada`, `horaAtencion`, `horaFinalizacion`, `expediente`, `listoParaFacturar` y `randomId`. La tabla de Horario **omite** el `id` visual y la cédula (tiene ID paciente, factura, hora de atención).

`exportarDia`, en el fallback sin `fechaConsulta`, hace `new Date(ticket.fecha).toISOString().split('T')[0]` **sin** `isNaN`. Un `fecha` no parseable lanza y **no** genera el archivo (el `filter` aborta). `mostrarHorario` sí descarta `isNaN(parsedDate)`.

`backupData` arma un `<a download>` con un blob JSON y llama `link.click()` **sin** `document.body.appendChild`. `exportToCSV` sí inserta el nodo, dispara el click y lo quita, pero **no** hace `URL.revokeObjectURL`. En navegadores que exigen el `<a>` en el árbol, “Generar respaldo” no descarga nada (el blob se crea igual). El filename sigue saliendo de `toISOString()` UTC. Cada celda del CSV es `"${(cell || '').toString().replace(/"/g, '""')}"`: `0` y `false` son falsy → columna vacía (mismo patrón que `getTicketDiff`). Un `numFactura` numérico `0` o un `id` 0 se exportan en blanco; el `;` y el BOM no cambian eso.

`formatPorCobrarDisplay` (tarjetas + modal) solo reconoce cabeceras `/^--- \d{2}\/\d{2}\/\d{4}.*---$/`. El alta de una nota usa `toLocaleString('es-ES', { day/month/year 2-digit, hour/minute 2-digit })` → `21/12/2026, 06:01`, que **sí** matchea. Un locale que pinte `21-12-2026` o `Dec 21, 2026` deja el historial como un bloque también en sala (Horario/CSV ya lo hacen siempre). El cuerpo de cada sección se inyecta en `innerHTML` **sin escape**.

En estadísticas, “En Consulta” (`#pacientesConsulta`) cuenta solo `consultorio1`–`5`. `rayosx` y `quirofano` no entran. “Atendidos” es solo `terminado`; `cliente_se_fue` tiene contador aparte si existe `#clientesSeFueron`.

El gráfico “tiempo de espera” (`renderizarGraficosTiempoEspera`) resta `horaLlegada` de (`horaFinalizacion` || `horaAtencion`). Si el ticket ya está terminado, el número es espera **más** duración de consulta, no solo cola. Tickets **sin** esas marcas (rayos/quirófano aún abiertos, o consultorio que no venía de `espera`) no entran. Tras **Terminar Consulta**, `horaAtencion` se rellena con `horaFinalizacion`: esos mismos tickets **sí** entran, con espera ≈ 0. `convertTimeToMinutes` parte por `:` y hace `Number` de las dos primeras piezas. Las horas se persisten con `toLocaleTimeString('es-ES', { hour: '2-digit', minute: '2-digit' })` **sin** `hour12: false`: el 24h de `es-ES` encaja; un motor que emita `9:05 a. m.` o `2:05 p. m.` produce `NaN` y se descarta. El sort de sala (`horaLlegada.localeCompare`) asume `HH:MM` con cero a la izquierda (`9:05` iría **después** de `10:05`). Agrupa por `tipoServicio` **sin** lowercasing. La **tabla** `#waitTimeStatsBody` lista todos los servicios (promedio + conteo) vía `formatMinutesToTime`: `hrs = Math.floor(min/60)`, `mins = Math.round(min % 60)` **sin** pasar 60 minutos a la hora siguiente. Promedio 59.6 → etiqueta `0h 60m` (el eje Y del bar sigue en minutos crudos, ~59.6). Promedio 119.6 → `1h 60m`. El **bar chart** ordena por promedio y hace `.slice(0, 10)`: el 11.º no sale en el canvas. Paleta de 10 colores (alineada al cap).

`renderizarGraficosPersonalServicios` parte `medicoAtiende` por coma y cuenta **cada** persona. Un ticket `Dr. …, Tec. …` incrementa dos filas. Sin valor → `['Sin asignar']`. `totalServicios` en esa tabla es **número de tickets** (un ++ por ticket), no de asignaciones: `% del Total` = `cantidad / tickets`. Doctor y técnico al 100 % cada uno es coherente con el código (suma de % **>100**). El pie `chartDistribucionServicios` sí es 1 ticket = 1 servicio (los % del tooltip suman ~100). Ese pie **no** recorta a 10; `colores.slice(0, servicios.length)` deja el 11.º slice sin `backgroundColor`. El stacked bar reutiliza color con `index % 10`.

`filtrarTicketsPorPeriodoGlobal('semana')` arma domingo 00:00 **local** → sábado 23:59 **local**, pero compara `new Date(fechaConsulta)` (`YYYY-MM-DD` = UTC midnight). En Costa Rica (UTC−6) el domingo local queda **antes** de `inicio` y el domingo siguiente (UTC) cae el sábado local **dentro**. El mismo parse aplica a **`mes`** y **`ano`**: las cotas (`new Date(y, m, 1)` / 31 dic) son locales, el ticket es UTC midnight. `fechaConsulta` del **día 1** = tarde del día **0** local → queda **fuera** de “este mes”/“este año”. `fechaConsulta` del día 1 del **mes siguiente** = tarde del último día de este mes → **entra**. `exportarMes` tiene el mismo sesgo (ya documentado). “Hoy” compara strings con `getLocalDateString()`, **pero** el match es `fechaConsulta || toISOString(fecha).split('T')[0]` (UTC del ISO de alta). Ver Consultas **solo** usa `fechaConsulta`: un ticket sin ese campo (solo `fecha` ISO) puede entrar en “Hoy” / Horario y **no** en sala. Ediciones “semana” (`cargarHistorialEdiciones`) es **otro** recorte: `getLocalDateString(domingo)` → `getLocalDateString(hoy)` contra `ticket_edits.fecha` (ya UTC). Ediciones mes/ano cortan en **hoy** con strings `YYYY-MM-DD` (el día 1 **sí** entra). No reutilizar un recorte como si fuera el otro.

`#filtroPeriodoEdiciones` incluye `todo` (`fechaInicioFiltro = '2000-01-01'`, `fechaFinFiltro = '2100-12-31'`). `#filtroPeriodoGlobal` (Estadísticas) no: solo `hoy` / `semana` / `mes` / `ano` / `personalizado`. No hay “todo el histórico” simétrico en stats salvo el fallback de personalizado **sin** fechas (que pinta todo por accidente).

`filtrarTicketsPorPeriodoGlobal('personalizado')` sin ambas fechas (`#fechaInicioEstadisticasGlobal`, `#fechaFinEstadisticasGlobal`) hace `return tickets` (**todo** el array). El `change` de `#filtroPeriodoGlobal` llama `updateStatsGlobal()` al instante, antes de que el usuario elija fechas. El botón “Aplicar filtros” sí exige las dos y avisa; para entonces los números/canvas ya se pintaron con el histórico completo. Los `change` de cada input de fecha también llaman `updateStatsGlobal`: con una sola fecha rellena sigue el fallback de “todas”.

`renderizarGraficosPersonalServicios` lee `#filtroPersonal` y `#filtroServicio`. **Ninguno existe** en `index.html`. `llenarSelectorPersonal()` es no-op. No hay filtro de médico/servicio usable en la UI.

### Allowlists de laboratorio (no coinciden)

Cuatro listas distintas en el código presente:

| Superficie | Roles |
|---|---|
| Nav + `hasLabAccess()` | `admin`, `consulta_externa`, `internos`, `quirofano`, `laboratorio` |
| `.filter-btn[data-filter="laboratorio"]` | `admin`, `laboratorio`, `consulta_externa` |
| `#labFilterBtn` (`renderLabResults`) | `admin`, `consulta_externa`, `internos`, `laboratorio` (**sin** `quirofano`) |
| `#labSheetBtn` (hoja legacy) | `consulta_externa`, `laboratorio`, `admin` |

`quirofano` ve el módulo vigente y **no** las superficies legacy (aunque esas superficies no tienen HTML en este checkout).

## Catálogo de servicios lab

`laboratorio.js` lee `SERVICIOS_LABORATORIO`: objeto de categorías con `{ titulo, servicios: [{ id, nombre, descripcion, precio }] }`. Precios en colones; la UI avisa que pueden no coincidir con el sistema de facturación.

`createServiceItem` / `createEditServiceItem` / `formatPrice` hacen `service.precio.toLocaleString()` **sin** comprobar tipo. Un ítem con `precio` ausente, `null` o string no numérico lanza y **deja el catálogo vacío** (el `forEach` de `displayServices` aborta). El total del alta (`getSelectedServicesData`) sí reduce con `service.precio` crudo; un `NaN` en un ítem seleccionado contagia el total.

Las razas **sí** están en este archivo (`razasCaninas`, `razasFelinas`, `razasOtras`). No hay nodo Firebase ni `services-data.js` para razas. Cualquier valor persistido que no coincida carácter a carácter con esas listas se pierde al abrir el modal de edición.

## Superficie pública (funciones globales útiles)

Definidas o asignadas a `window` en el código presente:

- Consultas (UI viva): `addTicket`, `editTicket`, `saveEditedTicket`, `endConsultationByRandomId`, `deleteTicketByRandomId`, `renderTickets`, `navigateToSection`, `navigateToConsultas`
- Consultas (sin callers en este checkout): `changeStatus`, `setDefaultFilterDate`, `showSectionById`
- Reparación / overlays: `fixDuplicateTicketIds()` (async, global; renumera `id` **de todo el array**, no por `fechaConsulta`; sin botón HTML), `showLoading()` / `hideLoading()` (overlay de arranque). Globals de Ediciones: `paginaActualEdiciones`, `elementosPorPagina`, `edicionesGlobales`. `edicionesBtn` se captura al parsear y no se usa.
- Lab (UI viva): `initLaboratorioSystem`, `showLabSection`, `editLabTicket`, `saveEditedLabTicket`, `toggleServiceStatus`, `navigateToLab`, `forceUpdateClientesData`
- Lab (definidas, **sin callers**): `changeLabStatus`, `setupLabFacturaSyncForCreate`, `filterLabTicketsByDate`, `loadClientesData`, `clearClientesSearchCache`
- Lab (nombre distinto al HTML): el empty state llama `forceReloadClientesData` (no existe; la definida es `forceUpdateClientesData`)
- Legacy (sin callers / sin HTML): `openLabSheetModal`, `renderLabResults`. El chip `.filter-btn[data-filter="laboratorio"]` llama `renderLabSheets()` si `typeof === 'function'`. El `onclick` de `#labSheetBtn` llama `window.renderLabSheetList`. **Ninguna** de las dos está definida en este checkout (nombres distintos, mismo vacío). `openLabSheetModal` reutiliza el id `#labEstado` del alta lab y lee `window.labSheets`, que este repo **nunca asigna**.
- Utilidad: `showNotification`, `getLocalDateString`, `window.tickets`, `window.noRedirectOnAuth`, `window.laboratorioInitialized`
- Evento DOM: `clientesDataUpdated` (índice de clientes lab reconstruido)
- `window.laboratorioInitialized` — se pone a `true` tras `initLaboratorioSystem()`; **nadie lo lee** en este checkout
- `isDataLoaded` — se pone a `true` tras `loadTickets`; **nadie lo lee**

`showNotification` crea un `.notification` fijo en `bottom: 20px; right: 20px` (z-index **1001**) y lo retira a los 3 s. `.edit-modal` es z-index **1000**; `#adminUsersModal` inline es **2000**; `#loadingOverlay` es **9999**. Un toast se pinta **encima** de un editor abierto (y debajo del overlay “Conectando…”). No hay cola: un segundo toast se pinta **encima** del primero (mismo sitio). Varios `success` seguidos (alta + sync, Guardar + “listo para facturar”) se leen como uno solo. `notification.innerText` (no `innerHTML`): el mensaje no interpreta markup.

`window.updateConsultaTicketFactura` y `window.syncFacturaBetweenSystems` son **invocados** (el segundo desde el modal de edición; el primero solo si alguien llamara `setupLabFacturaSyncForCreate`) y **no están definidos** en los archivos de este repo.

`openLabSheetModal` usa `userRole` **sin** `sessionStorage.getItem` (no es un `const` local). El botón Eliminar de la hoja solo aparece si existe un global `userRole === 'admin'`. No hay `onclick` ni llamada en los archivos de este repo. El submit hace `document.getElementById('labEstado')`: el alta (`index.html` `#labEstado`, valores `pendiente` / `procesando` / `reportado` / …) va **antes** en el DOM que el `<select>` del modal (valores `en proceso` / `pendiente reportar` / `reportados`). El nodo `lab_sheets/{ticket.id}` queda con el estado del formulario de crear lab, no el que el usuario eligió en la hoja. El prefill de exámenes/estado mira `window.labSheets`; el `set` a Firebase no escribe ese global, así que reabrir la hoja sale vacía aunque el nodo exista.

`#menuToggle` del HTML no está enganchado. El toggle de visitas es `#menuToggleBtn` (`setupVisitasSidebarToggle`): pone `sidebar-hidden` en **`.main-container`**, no en `body`. Las reglas `body.visitas-role.sidebar-hidden` (sidebar 40px, y el `@media (max-width: 980px)` que mueve `left`) **nunca aplican**. Lo que sí oculta el menú es `body.visitas-role .main-container.sidebar-hidden .sidebar { display: none !important }`. `#conejoImg` no existe; los listeners de conejo son no-op.

Horario: `@media (max-width: 768px)` oculta la 4.ª columna (Tipo de mascota); `@media (max-width: 480px)` oculta la 5.ª (Estado). Las celdas siguen en el DOM; solo el CSS las esconde. Export CSV no se ve afectado.

`closeModal` hace `document.querySelector('.edit-modal')` sobre **el primero**, le pone `modal-closing` y hace `remove()` a los **300 ms**. No desuscribe `window._ticketEdicionesListener`, no llama `hideLoadingButton`. Edición de consulta, edición lab, confirms de borrar (consulta y lab), Terminar Consulta y `changeLabStatus` (si se invocara) usan la misma clase.

`saveEditedTicket`, `confirmEndConsultationByFirebaseKey` y `confirmDeleteByFirebaseKey` llaman `hideLoadingButton` **solo en `.catch`**. El `.then` de éxito hace `closeModal()` + toast y **deja** el nodo que `querySelector('.btn-save'|'.btn-delete')` había marcado: si era `#adminUsersModal` “Crear usuario” o un basurero de Horario, queda `button-loading` + `disabled` hasta F5 (el overlay dinámico sí desaparece). `saveLabTicket` / `saveEditedLabTicket` / `confirmDeleteLabTicket` sí limpian en `.finally`.

Ese “primero” **no** es un overlay dinámico. El HTML trae `#adminUsersModal` con `class="edit-modal"` y `style="display:none"` (más un `.btn-save` “Crear usuario”). Hasta que alguien lo quite, `querySelector('.edit-modal')` y `querySelector('.btn-save')` apuntan a ese nodo oculto:

1. `editTicket` (consulta) llama `closeModal()` **antes** de montar → `#adminUsersModal` recibe `modal-closing` y se **borra del DOM** a los 300 ms.
2. **No** llaman `closeModal` al abrir: `editLabTicket`, `deleteTicketByFirebaseKey`, `endConsultationByFirebaseKey`, `deleteLabTicket`. Quedan `#adminUsersModal` (oculto) + el overlay nuevo. El primer Cancelar/X (o el `closeModal()` de éxito en Terminar/Eliminar) cierra el de usuarios y **deja** el confirm/editor. Hay que cancelar otra vez.
3. Tras el primer `closeModal` efectivo, “Administrar usuarios” no existe hasta F5. `#adminUsersBtn` tampoco ayuda: es `admin-btn` con `display:none` inline; `applyRoleBasedUI` solo pone `display:block` en `.admin-only`.
4. `saveEditedTicket` / `saveEditedLabTicket` / `confirmEndConsultationByFirebaseKey` llaman `showLoadingButton(document.querySelector('.btn-save'))`. Mientras `#adminUsersModal` siga en el árbol, el spinner cae en “Crear usuario”, no en Guardar/Terminar.
5. `confirmDeleteByFirebaseKey` / `confirmDeleteLabTicket` usan `querySelector('.btn-delete')`. Horario pinta un `.btn-delete` **por fila** y no lo limpia al navegar a sala (`mostrarHorario` deja el `<tbody>`). El primer hit suele ser el basurero de una fila, no el del confirm.

`showLoadingButton` hace `button.innerHTML = button.innerHTML.replace(/<i.*<\/i>/, '')` y `disabled = true`. `hideLoadingButton` solo quita la clase y re-habilita: **no restaura el icono**. Tras el primer `addTicket` / `saveLabTicket`, los `.btn-submit` de alta (consulta y lab) quedan sin `<i>` hasta F5. Si el loading cayó en un basurero de Horario, esa fila queda sin icono y `disabled` hasta que se vuelva a pintar Horario. `addTicket` usa `querySelector('.btn-submit')` **sin** scope: el primer match es “Agregar Consulta” (`index.html` va antes que el submit lab). Lab alta sí acota `#labTicketForm .btn-submit`.

`editTicket` llama `closeModal()` y acto seguido `appendChild` del modal nuevo: durante 300 ms hay dos `.edit-modal` (usuarios + editor, o dos editores si ya se había destruido el de usuarios). Un Cancelar en esa ventana vuelve a seleccionar el más viejo y **deja el nuevo**. Hay que pulsar Cancelar otra vez cuando el primero ya no está en el DOM.

La X (`.close-modal`) tiene un listener extra que hace `ticket_edits.off('value', window._ticketEdicionesListener)` **y** `onclick="closeModal()"`. El botón Cancelar **solo** llama `closeModal()`: el `on('value')` del árbol `ticket_edits` sigue activo hasta la próxima apertura admin (esa sí hace `off` del listener previo) o un F5.

`applyRoleBasedUI` añade `document.body.classList.add(\`${role}-role\`)` y **no elimina** una clase `*-role` previa. Reaplicar con otro rol (re-auth, `applyRoleBasedUI('admin')` en consola tras una sesión `visitas`) deja **ambas**. CSS en `index.css` usa `body.visitas-role` (sidebar, tickets, **y** `#dateFilterContainer { display: none !important }`) y `body.admin-role` (export/backup): el `!important` de visitas sigue ganando aunque también esté `admin-role`. El botón Terminar **vivo** es `class="action-btn btn-terminar"` (`renderTickets`). Las reglas `body:not(.admin-role):not(.consulta_externa-role) .btn-terminar-consulta-grande` / `.btn-terminar-consulta` **no matchean** ese nodo: el énfasis/ocultado CSS de Terminar es código muerto. Quién ve el botón lo decide JS (`canDeleteTickets` **o** `consulta_externa`). Cada llamada reengancha `#logoutBtn` (`signOut`) sin quitar el listener anterior. Para `admin`, itera `.admin-only` y fuerza `style.display = 'block'` (el CSS de `.admin-only` / `.admin-btn` es `display: flex`). **No** toca `#adminUsersBtn`.

Urgencia: el form y el modal guardan `consulta` / `prequirurgico` / `emergencia` / `urgencia` / `leve`. `index.css` todavía define `.ticket-urgencia-alta`, `-media`, `-normal`, `-critico`, `-general` y `.horario-table .urgencia-alta` / `.urgencia-media` (pensados para un vocabulario viejo). `mostrarHorario` pone `class="urgencia-${ticket.urgencia}"` → `urgencia-emergencia`, **sin** regla en la tabla. El JS inyectado `#urgencia-styles` sí cubre `.ticket-info .urgencia-emergencia` / `-urgencia` / `-leve` / `-consulta` / `-prequirurgico` en las **tarjetas**. Un ticket sin `urgencia` en el modal defaulta a `'normal'` (no está en el `<select>`) y en sala recibe `ticket-urgencia-normal`.

Los modales de consulta (`editTicket`), el modal de edición lab (`editLabTicket`: `value="${ticket.nombre}"` y textareas de observaciones/notas), las filas de Horario y las tarjetas lab interpolan `nombre` / `mascota` / `motivo` / `porCobrar` / `observaciones` en `innerHTML` **sin escape**. Un `"` en el nombre cierra `value="…"` y el formulario queda irrecuperable hasta F5. Markup en motivo u observaciones se interpreta. `formatPorCobrarDisplay` inyecta el historial **sin escapar el cuerpo** tanto en el modal como en las tarjetas de sala (`renderTickets`).

Un segundo `DOMContentLoaded` (~L4016) registra, en **cada** `.filter-btn:not(#labFilterBtn)`, un click que hace `document.getElementById('labResultsContainer').classList.add('hidden')` y muestra `#ticketContainer`. `#labResultsContainer` **no existe** en `index.html` (superficie legacy de `renderLabResults`). El handler de `renderTickets` corre primero; este lanza `TypeError: Cannot read properties of null` en cada chip de sala. No cambia el filtro; llena la consola.

El IIFE de `index.html` y el `DOMContentLoaded` ~L4079 de `index.js` enganchan `keydown` en `#ticketForm` con grilla de 2 columnas. `e.preventDefault()` corre para ArrowLeft/Right/Up/Down **también** cuando el foco está en un `<textarea>` o en medio de un `<input type="text">`: el caret no se mueve; el foco salta al campo vecino. `#labTicketForm` no tiene este listener.
