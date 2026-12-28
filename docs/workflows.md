# Flujos de trabajo

## Consulta (sala de espera)

Tras autenticarse, la app abre **Crear Consulta** (`crearTicketSection`), no la lista. Entre `checkAuth` y el fin de `loadTickets` hay overlay `#loadingOverlay` (“Conectando…”). El chip Lista, la búsqueda de sala y el date filter se cablean **antes** de que ese `then` corra (mismo `DOMContentLoaded`, fuera del promise): si `sessionStorage.userRole` aún no es `visitas`, Lista queda inyectada.

Los botones del sidebar tienen `onclick` **y** listeners en `index.js`. Un click en Ver Consultas / Horario / Estadísticas corre el flujo dos veces. En Estadísticas el segundo paso pisa los gráficos: [architecture.md](architecture.md#navegación-duplicada-sidebar).

Tras entrar a un ítem (Crear Consulta, Ver Consultas, lab, Horario, Stats), `setActiveButton` / `showLabSection` quitan `.active` del **botón de categoría**. El submenú sigue abierto; el chevron apunta hacia abajo. Para plegarlo hay que pulsar la categoría **dos** veces (el primero re-marca el botón; el segundo cierra el panel). No es un fallo de CSS del hijo: `.nav-submenu.active` no se limpia.

Cualquier `child_added` / `child_changed` / `child_removed` de `tickets` mientras Estadísticas está `active` vuelve a pintar los canvas con **todos** los tickets (no el periodo). Los números de las tarjetas sí se refrescan con `updateStatsGlobal()`.

Los canvas **ya existen** desde el login: `loadTickets().then` llama `updateStatsGlobal()` con `#estadisticasSection` en `.hidden`. Chart.js mide 0×0. La primera visita a Estadísticas puede mostrar barras vacías hasta el timeout de ~200 ms (que además pinta el histórico completo) o un resize. El primer `destroy()` de cada gráfico tira en consola porque `window.waitTimeChart` todavía es el `<canvas>` (mismo `id`).

### Crear

Tras login la app **siempre** abre esta sección (`showSection(crearTicketSection)`), aunque `canCreateTickets` sea false. Esa flag solo oculta `#crearTicketBtn` (roles no-admin). `addTicket()` no la revalida: un refresh o el form que sigue en el DOM puede hacer `ticketsRef.push` si las reglas RTDB lo permiten.

1. Navegación: Consultas → Crear Consulta (`crearTicketSection`).
2. Campos obligatorios en HTML: cliente, cédula, mascota, tipo, ID paciente, fecha, estado, urgencia, tipo de servicio, motivo de llegada. `#porCobrar` **no** es obligatorio y **no** mira `canEditTickets`: el alta lo persiste tal cual. El gate de “Por cobrar” solo vive en el modal de edición.
3. `hora` (cita) solo se muestra si el rol es `admin`, `recepción` (con tilde) o `quirofano`. El alta de usuarios guarda `recepcion` **sin** tilde: recepción no ve el campo en alta ni en el modal. El resto (`visitas`, etc.) tampoco.
4. Flechas del teclado **roban el cursor**: no mueven el caret dentro del campo, cambian de control en una grilla de 2 columnas (`cols = 2`). Flecha izquierda/derecha en `#nombre` / `#cedula` saltan al campo vecino; flecha abajo en `#motivo` / `#motivoLlegada` (textarea de ancho completo) salta a **otro** input en vez de a la línea siguiente. `preventDefault` corre aunque el target sea un textarea. La misma lógica está en `index.html` (IIFE al parsear) **y** en `index.js` (~L4079, `DOMContentLoaded`): listeners dobles, un solo salto por tecla. El form de laboratorio **no** registra este handler.
5. Submit → `addTicket()`:
   - Calcula `id` del día con los tickets ya cargados en memoria (`fechaConsulta`).
   - Genera `randomId`.
   - `horaLlegada` = ahora. Si el estado inicial es `consultorio1`–`consultorio5`, también `horaAtencion`.
   - `ticketsRef.push(...)`.
6. Tras éxito: reset del form (fecha = hoy) y pasa a Ver Consultas (delay 1.5 s). No llama `renderTickets` a mano: espera `child_added`.

El `id` no es único global: se reutiliza cada día. Para operaciones usar `randomId` o `firebaseKey`.

El alta no ofrece `cliente_se_fue` (solo aparece al cambiar estado). Sí ofrece `terminado`: un ticket puede nacer ya cerrado. `addTicket` no escribe `horaFinalizacion` en ese caso (solo `horaAtencion` si el estado inicial es `consultorio*`). Alta directa a `rayosx` / `quirofano` tampoco sella `horaAtencion`. Esos tickets no entran al gráfico de espera (falta marca de fin) y `terminado` aparece en “Terminados” / “Atendidos” el mismo día.

El `<select id="estado">` guarda Rayos X como `rayosx`. El `<select id="tipoServicio">` guarda el servicio como `rayosX`. Un ticket “en Rayos X” haciendo un servicio distinto (o al revés) no es inconsistencia de Firebase: son campos distintos.

Tras éxito, `addTicket` hace `showSection(verTicketsSection)` (delay 1.5 s) **sin** `navigateToConsultas()`: no resetea el chip. El `child_added` re-pinta con el `.filter-btn.active` (o `'todos'`). `showLoadingButton` sobre `.btn-submit` deja **Agregar Consulta** sin icono (ver [runbook](runbook.md)).

`#horaAtencion` no existe en el form de alta; el código lo lee por si acaso.

El alta guarda `Dr. Gustavo Gonzalez` (sin tilde). El modal de edición usa `Dr. Gustavo González`. Ver [architecture.md](architecture.md#médicos-hardcodeados-listas-que-no-coinciden).

### Ver y filtrar

`renderTickets(filter, date)` aplica **siempre** la fecha de `#filterDate` (hoy por defecto) contra **`fechaConsulta` solamente**. El argumento `date` **se ignora**. Tickets sin `fechaConsulta` (solo `fecha` ISO) no salen en ninguna cola de sala. Horario sí hace fallback a `fecha`.

Ese input de fecha se muestra en JS con `canViewSchedule`. Para `visitas`, `body.visitas-role #dateFilterContainer { display: none !important }` gana: no pueden cambiar el día aunque la flag sea true.

Cada chip de sala también dispara un listener legacy (~L4016) que hace `labResultsContainer.classList.add('hidden')`. El nodo no está en el HTML: **TypeError** en consola en cada click (el `renderTickets` real ya corrió).

| Filtro | Criterio |
|---|---|
| `todos` | Día seleccionado, excluye `terminado` y `cliente_se_fue`. Un filtro desconocido (`fecha`, `data-filter` nulo) **no** es esto: incluye terminados |
| `fecha` (u otro desconocido) | Solo recorta por `fechaConsulta`; incluye `terminado` / `cliente_se_fue`. `canViewSchedule` lo llama al cargar (lista aún vacía) |
| `espera` | `estado === 'espera'` |
| `consultorio` | Consultorios 1–5, `rayosx`, `quirofano` |
| `terminado` | `terminado` o `cliente_se_fue` |
| `porFacturar` | Sin `numFactura` y `sinCosto !== true`. **No** filtra por estado: espera/consultorio/rayos/quirófano del día sin factura también salen. `sinCosto` **no se escribe** en este repo. Llama `numFactura.trim()`: un número en Firebase tira TypeError y deja la cola vacía |
| `lista` | **Todo** el día en tabla (incluye terminados); no `visitas`; se inyecta el botón en JS **después** de capturar `filterBtns` (y **antes** de `checkAuth`, si `userRole !== 'visitas'`). Columnas: `#` = `index + 1` del array **sin ordenar** (no es `ticket.id` ni puesto en cola), ticket, cliente, mascota, ID, estado **crudo**, horas, médico, urgencia, motivo. No pinta cédula ni factura. **No** hay click en fila → no abre `editTicket`. `return` antes del sort por `horaLlegada`. Tras Lista, un chip estático deja **ambos** `active`; `querySelector('.filter-btn.active')` toma el primero del DOM. CSS `:contains('ALTA')` es inválido; `td:last-child` (negrita) es Motivo, no Urgencia |
| `urgentes` | `urgencia === 'alta'` — **no coincide** con los valores del form (`emergencia`, `urgencia`, …) |

Búsqueda (roles ≠ `visitas`): cliente (`nombre`), mascota, ID paciente, factura. **No busca cédula.** `idPaciente.toLowerCase()` / `numFactura.toLowerCase()`: un valor no-string tira y tumba `renderTickets`. Sin chip `.active`, este `input` (y el `change` de `#filterDate`) recae a filtro `'espera'`; un `child_added` en vivo recae a `'todos'`.

Default al abrir Ver Consultas: `admin` → `todos`; resto → `espera`. El botón “Todos” se oculta si el rol no es `admin`.

Orden: “Terminados” por `id` descendente; el resto por `horaLlegada` (fallback `horaCreacion`, luego `id`).

Rol sin `canViewFullTicket` (pensado para `visitas`): tarjeta reducida — mascota, icono, #, **nombre**, médico, ID paciente, motivo de llegada, fecha/horas, urgencia, estado. **No** cédula, motivo de consulta, factura ni por cobrar. Click no abre el modal.

### Editar

Click en el ticket → `editTicket(randomId)`. No hay chequeo de `canEditTickets` (tampoco en el lápiz de Horario, que se pinta siempre). Cualquier rol ≠ `visitas` abre el modal completo. `canEditTickets` solo controla el textarea “Por cobrar”.

El HTML del modal se arma con template strings sobre `safeTicket.*` **sin escape**. Un cliente cuyo nombre tenga `"` o `<` rompe el formulario (el `value="…"` se cierra a mitad) o inyecta markup. Cerrar con F5; no hay sanitización. `editTicket` llama `closeModal()` (animación 300 ms) antes de montar el nuevo: el primer hit es `#adminUsersModal` (HTML estático, también `.edit-modal`) y lo **borra**. `editLabTicket` no hace ese close al abrir — el primer Cancelar del lab se lo come. Detalle: [architecture.md](architecture.md).

Antes de pintar el form, `editTicket` reescribe `#urgencia-styles`: el selector `.listo-para-facturar-badge` pasa de verde + `pulseGreen` a naranja estático. El cambio aplica a **todas** las tarjetas de sala, no solo al modal, y no se revierte al cerrar.

- “Por cobrar”: historial de solo lectura (un `<div>` aparte) + textarea para **añadir** (nace vacío). Cada entrada se concatena con `--- {fecha hora} ({userName}) ---`. No se reescribe el texto viejo. El listener de Backspace/`originalLength` corre sobre el textarea vacío: no protege el historial (ya es solo lectura).
- `recepcion` no puede añadir “Por cobrar”.
- `consulta_externa`: `editCount` se incrementa en memoria **antes** de `saveEditedTicket`. Si el `update` falla, el contador local ya subió. Un save sin cambios también consume un cupo. Con `editCount >= 7` el botón Guardar se deshabilita por completo (“Límite de ediciones alcanzado”), no solo el campo “Por cobrar”.
- Checkbox “Listo para facturar”: escribe `listoParaFacturar` en Firebase al cambiar (`firebase.database().ref('tickets')`, no `ticketsRef`), sin esperar el submit y **sin** incrementar `editCount`. `consulta_externa` con Guardar deshabilitado (≥7) sigue pudiendo marcar/desmarcar.
- Guardar → `saveEditedTicket`: `update` en `tickets/{firebaseKey}` (sin la propiedad `firebaseKey`) y, si hay diff, `ticket_edits.push`. Es el **único** writer de auditoría: Terminar / Eliminar no loguean. Conserva el filtro de sala activo si `#verTicketsSection` está `active`. Si la sección activa no es Ver Consultas ni Horario, llama `renderTickets()` **sin** filtro (default `todos`) y puede mostrar esa cola aunque el usuario no sea admin. El spinner (`querySelector('.btn-save')`) se limpia **solo si el `update` falla**; en éxito `closeModal()` no llama `hideLoadingButton`. Si el match fue “Crear usuario”, ese botón del HTML estático queda `disabled`.
- El payload **omite** `randomId`, `fecha` (ISO de alta), `horaLlegada`, `horaCreacion`, `horaConsulta`. El merge de Firebase los conserva.
- `#editFecha` **sí** se lee y se escribe como `fechaConsulta`. Cambiar el día saca el ticket de la cola de `#filterDate` (hoy) y lo deja en Horario/sala de esa otra fecha.
- `#editHora` (hora de cita, roles `admin` / `recepción` / `quirofano`) **no se lee** en el submit. Cambiar la cita en el modal no persiste.
- El input de hora de atención no tiene `id`. El preview al cambiar `#editEstado` busca `#editHoraAtencion` y no hace nada.
- El modal de admin muestra historial en vivo de `ticket_edits` filtrado por `randomId` (`window._ticketEdicionesListener`). Ese listener es `on('value')` **sin** índice: descarga todo el nodo. Filas **sin** `edit.randomId` no salen (Ediciones sí las lista por `idTicket`).

Si el ticket tiene `Dr. Gustavo Gonzalez` y se guarda sin reelegir doctor, el médico desaparece del campo concatenado. Igual con `Tec. Jimena Urtecho`: el modal compara contra `"Tec.  Jimena Urtecho"` (dos espacios) y no la preselecciona. Reelegirla (un espacio en el `value`) la vuelve a persistir.

El `<select>` de tipo de servicio en edición tiene un valor extra `prequirurgico` (en alta eso es urgencia) y `test_sida_leucemia` dos veces. Guardar un ticket cuyo servicio no esté en la lista puede cambiarlo al primer option.

### Cambiar estado

Camino vivo: click en la tarjeta (roles ≠ `visitas`) abre `editTicket`. El estado se cambia en `#editEstado` y se guarda con el resto del formulario. No hay botón “Cambiar estado” en la tarjeta (comentario en código: se quitaron).

Efectos laterales en ese camino: [architecture.md](architecture.md#estados-de-consulta). `horaAtencion` solo se escribe si el ticket pasaba de `espera` a `consultorio*`.

`changeStatus` queda en `index.js` **sin callers**. Si se llama desde consola: estados que no son fin de consulta fuerzan el filtro Terminados; `terminado` / `cliente_se_fue` no cierran el modal.

Terminar consulta (`endConsultationByFirebaseKey`) monta el confirm **sin** `closeModal()` previo. Si `#adminUsersModal` sigue en el DOM, Cancelar o el `closeModal()` de éxito lo borran y **dejan** el confirm. `querySelector('.btn-save')` del spinner apunta a “Crear usuario”. El `update` manda **todo** el objeto local (`…ticket` + estado/hora). Un ticket que otro cliente editó mientras el modal estaba abierto puede perder esos campos. Si `horaAtencion` estaba vacío, se copia `horaFinalizacion` (mismo `HH:MM`): el gráfico de espera cuenta ~0 para rayos/quirófano / tickets que nunca pasaron por consultorio. **No** escribe `ticket_edits`.

### Borrar y terminar

- Eliminar: `deleteTicketByFirebaseKey` exige `hasPermission('canDeleteTickets')`. El confirm es `.edit-modal` sin close previo (misma colisión con `#adminUsersModal`). `confirmDeleteByFirebaseKey` toma el primer `.btn-delete` del documento: si Horario ya se pintó, el spinner cae en una **fila** y `hideLoadingButton` no le devuelve el icono. El `remove()` **no** deja rastro en `ticket_edits`.
- Terminar consulta: botón en la tarjeta si `canDeleteTickets` **o** rol `consulta_externa`, y el estado no es ya `terminado` / `cliente_se_fue`. Confirma y pasa a `terminado`. El CSS `.btn-terminar-consulta-grande` **no** aplica: el botón vivo es `.btn-terminar`. Tampoco audita: Ediciones no muestra el cierre.
- En Horario, las filas siempre pintan el botón borrar; el handler sigue exigiendo `canDeleteTickets`. Esos `.btn-delete` permanecen en el DOM al volver a sala.

---

## Laboratorio

Visible en el sidebar si el rol está en `admin`, `consulta_externa`, `internos`, `quirofano`, `laboratorio`. `initLaboratorioSystem()` sale si `hasLabAccess()` es falso (misma lista). Otras superficies lab usan listas distintas: [architecture.md](architecture.md#allowlists-de-laboratorio-no-coinciden).

### Crear ticket lab

1. Crear Ticket Lab → `showLabSection('crearLabSection')` → `initServiceSelection()` (necesita `SERVICIOS_LABORATORIO`). **No** vacía `selectedServices`. Si antes se abrió un ticket en el modal de edición, el catálogo y el total del alta salen precargados con esos servicios.
2. Buscar cliente (`#labClienteSearch`): índice en memoria desde `tickets`. Rebuild `value`: `Map` clave `cedula || idPaciente` — **una fila por dueño**, no por mascota; `Nombre` / `'nombre mascota'` / `Especie` se pisan con el último ticket del snapshot. `consultas[]` acumula visitas (fecha, randomId, estado, motivoLlegada, tipoServicio, horas; `medicoAtiene` siempre `undefined`). Incremental `child_*`: match OR cédula/idPaciente y **borra** `consultas`. Mínimo 2 caracteres. Máximo **8** resultados visibles; coincidencias que empiezan por el query primero, luego `ultimaActualizacion` (en la práctica, tras un rebuild `value` todos tienen timestamp de “ahora”). El dropdown (`#labClienteResults`, `position: absolute`) vive dentro de `#labTicketForm { overflow: hidden }`: se recorta al box del form, no overlaya el resto. Cada fila lleva `data-cliente` con `JSON.stringify` del cliente **entero** (`consultas[]` sin tope), no solo las 8 filas.
3. `#labFechaFiltro` es **obligatorio** en la búsqueda: solo muestra clientes con una consulta en esa fecha (`cliente.consultas[].fecha`). Si el input está vacío, se rellena con hoy y **sale sin buscar** (hay que teclear de nuevo). Es un input **distinto** de `#labFecha` (fecha de servicio que se guarda en `ticket.fecha`). `setDefaultLabDate` pone hoy en ambos; cambiar uno no actualiza el otro. Una búsqueda “del día” con `#labFecha` en mañana crea el ticket con fecha de servicio distinta a la consulta encontrada.
4. Tras un rebuild de `tickets`, `notifyClientesDataUpdated` relanza la búsqueda activa **dos veces** (inmediato + 300 ms) si el input tiene ≥2 caracteres. El `input` del campo debouncea **200 ms**; el `change` de `#labFechaFiltro` relanza **en el acto** (sin debounce) si ya hay ≥2 caracteres.
5. Elegir un resultado rellena nombre, cédula, mascota, ID y tipo. **No** refresca razas (`selectCliente` cambia `labTipoMascota` sin `change`). **No** copia edad, peso, sexo, correo ni teléfono. Si el paciente no es perro, reabrir el tipo o cambiarlo a mano para cargar `razasFelinas` / `razasOtras`. Enter **no** elige el primer resultado: `selectedIndex` arranca en `-1`; hay que pulsar flecha abajo primero. `displaySearchResults` sí marca el primero con `.first-result` y `.keyboard-selected` (parece seleccionado; Enter no lo toma) y **no** resetea el índice. Si ya se había usado flecha y luego cambia el query / la fecha / un `value` de `tickets`, Enter usa el índice **viejo** sobre la lista nueva (o no elige si esa lista es más corta). Hover pone `.selected` (otra clase) **sin** mover el índice **y** quita `.selected` de la fila del teclado: Enter sigue en −1 o en la fila de las flechas, no en la que se ve bajo el mouse. El segundo bloque CSS pinta `.selected` como un hover claro, no el azul del primero. `selectCliente` oculta el dropdown (`display:none`) **sin** llamar `hideSearchResults()`: los `.cliente-search-item` siguen en el DOM y `selectedIndex` **no vuelve a −1**. El foco permanece en `#labClienteSearch` (ahora con valor `Nombre - mascota`). Enter otra vez elige `items[selectedIndex]` de esa lista oculta y **pisa** el form. Un `value` de `tickets` dispara `clientesDataUpdated` / `updateActiveClienteSearch` (el input tiene ≥2 chars) y **vuelve a pintar** el dropdown. Las fechas de ese historial usan el `formatDate` **ganador** (`index.js`): `YYYY-MM-DD` bien; ISO garbled — [architecture.md](architecture.md#colisión-de-nombres-globales-formatdate-getestadolabel).
6. Marcar ≥1 servicio. Total en colones (orientativo). El array es el global `selectedServices` (objetos de `getAllServices()`: catálogo + `categoria` + `categoriaTitulo`). Esos extras **se guardan** en `lab_tickets.serviciosSeleccionados`. `createServiceItem` llama `precio.toLocaleString()` sin guardia: un ítem del catálogo sin `precio` numérico tira y deja el grid vacío.
7. Examen de regalía: visible y auto-`si` solo para `Dr. Luis Coto` y `Dr. Randall Azofeifa`. El alta **no** persiste `firmaDigital`.
8. Submit → validación → `labTicketsRef.push`. `validateLabTicketData` exige cédula `/^\d{8,12}$/` (sin `-` ni espacios). El alta de consulta **no** valida formato: un pasaporte con letras rellena `#labCedula` desde la búsqueda y el submit lab falla (“Formato de cédula inválido”). Default de estado en el form: `pendiente`. El `<select>` **permite** `reportado` / `reportado_cliente` / `cliente_no_contesta` y el alta **no** escribe `fechaReportado*`. `#labFechaFiltro` es `required` en el mismo form y **no** se persiste: vaciarlo bloquea el submit.
9. Éxito → `resetLabForm()` (ahora sí vacía `selectedServices`) y abre Ver Tickets Lab (filtro por defecto, no el que hubiera quedado activo). `showLoadingButton` deja **Crear Ticket de Laboratorio** sin icono.

Factura (`#labFactura`): `setupLabFacturaSyncForCreate()` **nunca se llama**. Escribir en el alta no busca consultas ni invoca `window.updateConsultaTicketFactura`. En edición, `setupLabFacturaSyncForEdit` sí se engancha y espera `window.syncFacturaBetweenSystems` (tampoco está aquí). El aviso de “Factura sincronizada” del alta **no puede aparecer** con el código presente.

Si la búsqueda no encuentra nada, `displaySearchResults` interpola `${query}`, que **no existe** en ese scope (`queryLower` sí). Eso lanza `ReferenceError` en el empty state. Los botones “Diagnosticar” / “Recargar” llaman `diagnoseLaboratorySearch` y `forceReloadClientesData`. Aquí solo existe `forceUpdateClientesData()` (otro nombre); desde consola se puede llamar esa.

### Ver tickets lab

Default al **entrar** a la sección: `admin` → filtro `todos`; otros → `pendiente`. `showLabSection` **no** marca el botón correspondiente. Si se entra desde Crear Lab después de haber usado otro filtro, el botón activo y la lista pueden no coincidir. Recalcar el filtro deseado.

El click de los chips usa `e.target` (no `currentTarget`) y pone `active` en ese target. En “Por reportar al cliente” hay un `<br>`; click en el salto o el texto interno deja `data-filter` nulo y puede dejar `active` en el `<br>`. Pulsar el padding del botón (no el texto) sí funciona. Cambiar de chip **siempre** resetea `#labMedicoFilter` a vacío. Un Guardar / delete / `value` con el `<br>` activo lee `data-filter === null` y pinta **todos**.

El listener `value` de `lab_tickets` solo re-renderiza si `#verLabSection` está visible. Los contadores de abajo son globales (todos los tickets), no del filtro. `internos` cuenta `departamento`, no un estado: un interno pendiente incrementa Pendientes **y** Internos; sumar las 8 tarjetas no da el total.

Filtro de **fecha** (`#labFilterDate`): el contenedor solo se muestra en `reportado_cliente` y `cliente_no_contesta`. Pendiente, procesando, lab externo, internos y reportado lab **ignoran** la fecha. El match acepta `fechaCreacion`, `fecha`, `fechaReportado` o `fechaReportadoCliente`. `filterLabTicketsByDate` existe pero **no se usa**; el `change` de `#labFilterDate` llama `renderLabTickets`.

Filtro de **médico**: visible en `reportado`, `reportado_cliente` y `cliente_no_contesta`. En los demás estados, un valor en `#labMedicoFilter` no se aplica (aunque el `<select>` tenga valor). El match es `medicoSolicita.includes(...)`.

Búsqueda (`#labSearchInput`): filtra por `textContent` de las tarjetas ya renderizadas (no relanza `renderLabTickets`). El placeholder dice “tipo de examen”; también matchean estado (“pendiente”), “cliente”, “realizado”, prioridad. `formatMedicoWithLineBreak` parte el apellido con `<br>`: buscar el nombre completo con espacio falla. Si todas quedan `display:none`, el área se ve vacía **sin** el empty state de `renderLabTickets`. El siguiente `renderLabTickets` (otro chip, otro médico, `value` de Firebase) **tira** ese recorte: las tarjetas nuevas salen todas visibles aunque el input siga con texto. El sort usa `fechaCreacion` + `horaCreacion`; tickets viejos sin hora salen en orden inestable.

Orden de la lista: `fechaCreacion` + `horaCreacion`, más recientes primero.

Click en la tarjeta (fuera de Eliminar) → `editLabTicket`. El submit se engancha **antes** de `setupEditExamenRegaliaAndFirma(ticket)`. Esa función no está en este repo: si lanza, no corre `initEditServiceSelection` (catálogo de edición vacío) aunque el formulario ya se pueda enviar. Eliminar solo se pinta si `userRole === 'admin'`.

`getUserReportOption` hoy devuelve **todas** las opciones de reporte a cualquier rol (comentario: “mostrar todas las opciones”).

### Editar ticket lab

- `initEditServiceSelection` copia `ticket.serviciosSeleccionados` al global `selectedServices`. Cada apertura vuelve a registrar listeners del catálogo (se acumulan).
- Guardar exige ≥1 servicio y `validateLabTicketData` (nombre, cédula, mascota, raza, sexo, idPaciente, médico, departamento). La cédula vuelve a pasar por `/^\d{8,12}$/`. Peso / correo / teléfono **no** están en esa lista ni son `required` en el HTML del modal (`#editLabPeso`, `#editLabCorreo`, `#editLabTelefono`). El alta sí los marca `required`.
- El payload hace `...ticket` + campos del form. Actualiza `serviciosSeleccionados`. **No** toca `serviciosIds`, `serviciosNombres` ni `totalServicios`: un ticket al que se le quitaron o añadieron servicios queda con totales/nombres viejos.
- Desmarcar y volver a marcar un servicio hace `push(getServiceById())`: se pierde `realizado`. El `querySelector('[data-service-id]')` puede pintar el checkbox del alta (sigue en el DOM), no el del modal.
- Médico en edición es `<input>` libre (`#editLabMedico`), no el `<select>` del alta. Un nombre que no está en `#labMedicoFilter` no entra en las colas con filtro de médico (`toLowerCase().includes`; solo chips `reportado*`).
- Raza: `setupEditRazasSelector` reconstruye el combo desde las listas hardcodeadas. Si `ticket.raza` no es un valor **exacto** de esa lista, queda “Seleccionar raza” y Guardar falla (`validateLabTicketData`). Elegir una opción de la lista (p. ej. `Labrador Retriever` o `SRD`) y volver a guardar.
- No hay input de `fecha` de servicio en el modal: se conserva la original. Las etiquetas de fecha en la SPA combinada usan el `formatDate` de `index.js` (split, **sin** sesgo UTC en `YYYY-MM-DD`). Un valor ISO sí se pinta mal. Ver [architecture.md](architecture.md#colisión-de-nombres-globales-formatdate-getestadolabel).
- El HTML del modal interpola `ticket.nombre` / `mascota` / observaciones en `value="…"` y textareas **sin escape** (misma rotura que `editTicket` si hay `"`).
- Cerrar el modal **no** restaura `selectedServices` del alta. Volver a Crear Ticket Lab pinta esos servicios. `currentSearchTerm` / `currentFilterCategory` tampoco se limpian: un `change` de categoría en la siguiente visita re-aplica el término viejo.
- `closeModal` anima 300 ms y solo apunta al primer `.edit-modal`. Un confirm de borrar encima del editor, o abrir otro ticket antes de que el anterior desaparezca, deja overlays. Cancelar **no** suelta el listener de `ticket_edits` (solo la X).

### Marcar servicio realizado

Checkboxes visibles para `laboratorio` y `admin`. `toggleServiceStatus` **rechaza** cualquier rol distinto de `laboratorio` (admin ve el control y recibe error al usarlo). El `onclick` con `stopPropagation` está solo en el `<input>`: click en el **nombre** del servicio abre `editLabTicket` (y, en `laboratorio`, también persiste el toggle). En `admin` el check se ve cambiado hasta el próximo render.

El `realizado` se invierte **en memoria** antes del `if (ticket.firebaseKey)`. Sin key no hay `update` ni revert: el check queda mentiroso hasta el próximo `value`. El update (si corre) manda **todo** el objeto del ticket, no solo el flag.

Cambiar a `reportado` / `reportado_cliente` **desde el modal de edición no sella** `fechaReportado*`. Esas marcas solo viven en `changeLabStatus` (sin callers). Para que el filtro de fecha las vea, hay que escribir las fechas a mano en Firebase o recuperar esa función.

---

## Administrativo (admin)

El bloque `#administrativoCategory` es `admin-only`. Un rol no-admin con `canViewSchedule` / `canViewStats` **no** ve Horario ni Estadísticas en el menú.

Sidebar “Administrativo”:

- **Horario**: tabla del día (`mostrarHorario`). Entrar a la sección (onclick `navigateToSection` **y** `safeAddEventListener` de `#horarioBtn`) **siempre** escribe `getLocalDateString()` en `#fechaHorario` y pinta ese día. Cambiar la fecha, ir a Estadísticas y volver **pierde** el día elegido; “Exportar día” usa el valor ya reseteado. Tickets sin `fechaConsulta` se comparan con `new Date(fecha).toISOString().split('T')[0]` (UTC; puede desalinear el día). Ordena solo si **ambos** tickets tienen `horaConsulta`; si falta, el relative queda `0`. Primera columna = `horaConsulta || horaCreacion` (**cita / alta**, no `horaLlegada`). **No** hay columna de `id` visual ni cédula (sí ID paciente, factura, hora de atención). Cada fila pinta editar y borrar; el delete sigue exigiendo `canDeleteTickets`. La celda **Por cobrar** interpola `ticket.porCobrar` **crudo** (sin `formatPorCobrarDisplay`): un historial con `--- {fecha} ({user}) ---` se ve como un párrafo. El CSV de día/mes hace lo mismo. En viewport ≤768px el CSS oculta la columna **Tipo**; ≤480px oculta **Estado** (siguen en el DOM y en el CSV).
- **Export CSV**:
  - Día: exige `canExportData`. Fallback UTC de `fecha` como Horario, **pero sin** `isNaN`: un `fecha` inválido lanza y aborta el CSV entero. Horario sí descarta esos nodos.
  - Mes: **no** comprueba permiso. Parsea `fechaConsulta` con `new Date('YYYY-MM-DD')` (UTC; el día 1 local puede caer en el mes anterior).
  - Separador `;`, BOM UTF-8 (`\uFEFF`) — Excel en locale es-CR/es-ES. Columnas: ID, cliente, mascota, tipo, cédula, ID paciente, médico, fecha, hora (`horaConsulta` o `horaCreacion` — **no** llegada), estado, urgencia, factura, motivos, por cobrar. **No** exporta `tipoServicio`, `horaLlegada`, `horaAtencion`, `horaFinalizacion`, `expediente` ni `listoParaFacturar`.
  - Cada celda: `"${(cell || '').toString()…}"`. `0` / `false` salen **vacíos**. `porCobrar` con saltos de línea queda entre comillas (válido); Excel lo ve como una celda.
- “Exportar a Google” abre Google Sheets y muestra un aviso; **no hay integración**.
- **Estadísticas**:
  - Contadores del periodo (`hoy` / semana / mes / año / personalizado) vía `updateStatsGlobal` → `filtrarTicketsPorPeriodoGlobal`.
  - “Hoy” usa `getLocalDateString` contra `fechaConsulta` **o**, si falta, la fecha UTC de `ticket.fecha`. Ver Consultas no tiene ese fallback: “Hoy” puede ser mayor que la cola de sala.
  - Semana / mes / año / personalizado parsean `fechaConsulta` con `new Date('YYYY-MM-DD')` (UTC) y lo comparan con cotas **locales**. En CR el día **1** del mes queda **fuera** de “este mes”/“este año”; el día 1 del mes siguiente **entra**. No hay periodo “Todo” (Ediciones sí: `2000-01-01`…`2100-12-31`).
  - “En Consulta” = solo `consultorio1`–`5` (no `rayosx` / `quirofano`). “Atendidos” = `terminado`.
  - Chart.js de “tiempo de espera”: `horaLlegada` vs (`horaFinalizacion` || `horaAtencion`). Si ya hay `horaFinalizacion`, el valor es espera + consulta, no solo cola. La **tabla** lista todos los `tipoServicio` con `formatMinutesToTime` (59.6 min → `0h 60m`; la barra usa minutos crudos). El **bar chart** solo los **10** de mayor promedio. Gráficos por personal/servicio: `medicoAtiende.split(',')` cuenta doctor y técnico por separado; `% del Total` es sobre **tickets** (puede sumar >100). `tipoServicio` se lowercased ahí (`rayosX` → label `rayosx`); el gráfico de espera no. Semana = domingo–sábado vía `new Date(fechaConsulta)` (UTC midnight): en CR el domingo local puede caer **fuera** y el domingo siguiente **dentro**. Ediciones “semana” es otro recorte (domingo local → **hoy**, strings `YYYY-MM-DD`). Ediciones “mes”/“año” cortan en **hoy** (el día 1 **sí** entra; son strings); stats “mes”/“año” cubren el mes/año calendario **con** el sesgo UTC del día 1.
  - Click en `#estadisticasBtn` (sidebar): `onclick` pinta el periodo; el listener de `index.js` **200 ms después** llama `renderizarGraficos*(tickets)` con **todos** los tickets. Los canvas no respetan el periodo. Los números de las tarjetas sí (se escriben antes).
  - Mientras la sección está `active`, cada cambio en vivo de `tickets` **repite** ese overwrite de canvas.
  - `#filtroPersonal` / `#filtroServicio` no existen en el HTML; no hay filtro de médico/servicio en la UI.
  - Cambiar `#filtroPeriodoGlobal` a `personalizado` llama `updateStatsGlobal()` **al momento**. Sin las dos fechas, `filtrarTicketsPorPeriodoGlobal` devuelve **todo** `tickets` (números y canvas). “Aplicar filtros” sí exige ambas fechas, pero no deshace el pintado previo. Cada `change` de un input de fecha vuelve a llamar `updateStatsGlobal` (con una sola fecha, otra vez el array completo).
- **Ediciones**: historial `ticket_edits` (paginado, 25) — sección en HTML, **sin entrada de menú**. `navigateToSection('edicionesSection')` no dispara la carga: hay que llamar `cargarHistorialEdiciones()` o pulsar un control de filtro/página. Join por `id` visual diario **con `===`**: `id` string vs `idTicket` number → Cliente/Mascota `N/A`. La columna Factura del `<thead>` no se pinta en las filas. La búsqueda hace `.toLowerCase()` sobre `idPaciente` / `numFactura` del ticket unido: un valor numérico tira y deja “Cargando…”. `orderByChild('fecha')` necesita índice RTDB. Periodo “semana” = domingo local → **hoy** (no sábado), contra `edit.fecha` UTC. Periodo “mes” = día 1 → **hoy**; “año” = 1 ene → **hoy** (stats cubre el calendario completo). Periodo **Todo** = `2000-01-01`…`2100-12-31` (Estadísticas no tiene equivalente). El historial **del modal** (admin) sí pinta Factura, pero con el `numFactura` **actual** del ticket, no el de aquella edición, y **omite** logs sin `randomId`.
- **Respaldo / limpieza**: ver [runbook.md](runbook.md). `backupData` no llama `hasPermission`. El `<a download>` del JSON **no** se inserta en el DOM (`exportToCSV` sí): si el click no descarga, no es un fallo de Firebase. El CSV de día/mes no revoca el blob URL.

`#adminUsersBtn` (`admin-btn`, `display:none`) **no** lo muestra `applyRoleBasedUI`. El modal `#adminUsersModal` está en el HTML (`class="edit-modal"`) pero el primer `closeModal()` de cualquier editor de ticket lo **elimina**. La lógica de alta está en `admin-users.js` (ausente). Roles del `<select>`: `recepcion`, `consulta_externa`, `quirofano`, `internos`, `visitas`.

---

## Consentimientos

UI en `consentimientosSection`: búsqueda de cliente + plantillas (`anestesia`, `cirugia`, `emergencias`, `internamiento`, `transfusion`, `cesarea`, `eutanasia`, `alta_voluntaria`) cargadas en un iframe. El módulo `consentimientos-module.js` no está en el repo; la sección se muestra para todos los roles salvo `visitas`.

Un listener al final de `index.js` busca `#btn-consentimientos-container` / `#btn-consentimientos`. Esos ids **no están** en el HTML; el menú real usa `#consentimientosBtn`.
