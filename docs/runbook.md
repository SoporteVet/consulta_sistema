# Runbook operativo y desarrollo

## Backup de consultas

Botón “Generar respaldo” (`backupData` en `index.js`):

- Descarga `backup_veterinaria_YYYY-MM-DD.json`. El día del nombre sale de `toISOString()` (**UTC**), no de `getLocalDateString()`. En Costa Rica (UTC−6) un respaldo de noche puede llevar la fecha del día siguiente; de madrugada, la del día anterior.
- Contenido: `{ tickets, currentTicketId, timestamp, version: '1.0' }`.
- Cada ticket **sin** `firebaseKey`.
- **No** incluye `lab_tickets`, `ticket_edits` ni `lab_sheets`.
- **No** llama `hasPermission`. El botón está en un bloque `admin-only` del HTML.
- El `<a download>` se crea, se le asigna `href`/`download` y se hace `click()` **sin** `appendChild` al documento. `exportToCSV` sí inserta el nodo (y no revoca el blob). Si el JSON no baja y no hay error de Firebase, es este `<a>` huérfano (típico en algunos Firefox / Safari). Workaround: `JSON.stringify` de `window.tickets` desde consola, o usar Exportar día (CSV) que sí monta el enlace.

No hay restore en la app. Restaurar implica reescribir Firebase a mano (o un script externo). Un `push` masivo regeneraría keys y duplicaría `id` visuales.

## Limpieza de consultas antiguas

Hay **dos** declaraciones `function cleanOldData()` en `index.js`:

1. ~L2061: pide confirmación y borra `tickets` con `estado === 'terminado'` cuya `ticket.fecha` (ISO de **creación**, no `fechaConsulta`) tiene más de **3 meses**. No toca lab, ediciones ni `cliente_se_fue`.
2. ~L3887: `alert('Función de limpieza no implementada.')`.

En JS gana la **última** declaración. El botón “Limpiar datos antiguos” (`#cleanDataBtn`) ejecuta el alert. El borrado de 3 meses **no corre** con el código actual.

`fixDuplicateTicketIds()` reasigna `id` globalmente cuando hay duplicados (no es por día). No hay botón en el HTML; llamarla a mano puede romper la numeración diaria.

## Contador visual de tickets

`id` de consulta es `max(id del día) + 1`. `settings.currentTicketId` se lee/escribe en `loadTickets` como máximo **global**. El alta usa el cálculo por día. Si settings es menor que el max global, `loadTickets` lo sobrescribe; el `DOMContentLoaded` posterior vuelve a poner `currentTicketId` al max del día.

## Fallos frecuentes

### Overlay “Conectando…” que no se va / spinners sin CSS

`showLoading()` pinta `#loadingOverlay`. `hideLoading()` lo quita al terminar `loadTickets` o si `initAuth`/`loadTickets` fallan. Si `checkAuth` nunca resuelve (home.html 404, Promise colgada), el overlay **no llega a existir** (se crea dentro del `then`). Si se llama `showLoading()` dos veces (consola), hay dos overlays y `hideLoading` solo quita uno: `document.querySelectorAll('#loadingOverlay').forEach(n => n.remove())`.

Las reglas `.button-loading` viven en `#loading-styles`, inyectadas en la **primera** `showLoading()`. Un Guardar **antes** de que el arranque haya llamado `showLoading` (raro; p. ej. submit a mano con auth bypass) no tiene spinner CSS.

### Página en blanco / redirect infinito a `home.html` / “Sesión expirada”

`index.html` exige `home.html`, `firebase-config.js` y `auth.js`. Si faltan, el arranque falla o `initAuth` / `checkAuth` redirigen. Comprobar Network y que Firebase Auth tenga un usuario persistido.

Tres caminos distintos:

1. `checkAuth()` resuelve **falsy** → `location.href = 'home.html'`.
2. `checkAuth()` **rechaza** → no redirige. Reemplaza `.main-container` por “Sesión expirada” + botón a `home.html`. El sidebar y los forms **ya no están** en el DOM. F5 o el botón; no es un 404 de `index.html`. `hideLoading()` en ese catch es no-op (el overlay se crea en el `then`).
3. `checkAuth()` resuelve OK y `applyRoleBasedUI` lanza (`PERMISSIONS is not defined`) → UI a medias, **sin** “Sesión expirada” (el throw es dentro del `then`).

`initAuth` no rechaza la Promise cuando no hay user: solo redirige. Si el redirect no ocurre (p. ej. `home.html` 404), el `then` de `loadTickets` nunca corre.

### `ticketsRef is not defined` / `Error con la base de datos`

`addTicket` y `loadTickets` usan el global `ticketsRef`. Debe asignarse al inicializar Firebase. Laboratorio usa `window.database`; si solo existe uno de los dos, un módulo vive y el otro no.

Un script ausente **no** detiene los siguientes. El error aparece al usar el global, no en el 404.

El checkbox “Listo para facturar” escribe con `firebase.database().ref('tickets')`, no con `ticketsRef`. Puede guardar aunque el alias falle.

### Tickets desaparecidos al recargar

`loadTickets` **elimina** nodos de `tickets` sin `id` y `mascota`. No guardar stubs. Backups incompletos reimportados así se auto-destruyen.

Tickets **con** `id`+`mascota` pero **sin** `fechaConsulta` no se borran, pero **no aparecen** en Ver Consultas (todos los filtros exigen ese campo). Sí pueden verse en Horario (fallback UTC de `fecha`). Completar `fechaConsulta` o filtrar en Horario.

`child_changed` no inserta keys nuevas. Un ticket que se podó y luego se editó en Firebase no vuelve hasta F5.

### Laboratorio no aparece en el menú

Rol fuera de `admin | consulta_externa | internos | quirofano | laboratorio`. `recepcion` y `visitas` no ven el módulo.

Si el rol ve el menú pero no una lista/hoja legacy, revisar las [allowlists distintas](architecture.md#allowlists-de-laboratorio-no-coinciden).

Si el menú falta **y** hay `PERMISSIONS is not defined`, el throw de `applyRoleBasedUI` cortó la visibilidad.

Horario / Estadísticas tampoco aparecen para no-admin: el padre `#administrativoCategory` es `admin-only`, aunque `canViewSchedule` / `canViewStats` sean true.

### “Sistema de laboratorio no disponible”

`initLaboratorioSystem` no está en el scope (script `laboratorio.js` no cargó) o `hasLabAccess()` es falso. Si `window.database` es null, el init retorna sin listeners.

### Búsqueda de clientes lab vacía / “Cargando datos…” / empty state roto

`initLaboratorioSystem` llama `setupLabEventListeners` → `setupExamenRegaliaAndFirma()`. Esa función **no está** en este repo. Si lanza, el `catch` de init **omite** `setupClientesDataListener` y el índice `clientesData` queda vacío.

El botón “recargar” llama `forceReloadClientesData()`, **indefinida** aquí. La función real se llama `forceUpdateClientesData()`. Desde consola: `forceUpdateClientesData()`. El fallback interno usa `window.database.ref('tickets').once`.

La búsqueda exige `#labFechaFiltro` y una consulta ese día en `cliente.consultas`. Causas extra de “cero resultados” aunque el cliente exista:

1. `addClienteFromTicket` (listener `child_added` / `child_changed`, **después** del `value`) **borra** `consultas`. Tras crear o editar una consulta, ese cliente no pasa el filtro de fecha hasta el próximo rebuild por `value` (entonces se dispara `clientesDataUpdated` y, si el input tiene ≥2 chars, se relanza **dos veces**: inmediato + 300 ms). El match es `cedula` **o** `idPaciente`: una cédula vacía puede pisar la fila de otro cliente.
2. `consultas[].fecha` se llena con `fechaConsulta || fecha`. `fecha` es ISO; el filtro es `YYYY-MM-DD`. Tickets viejos sin `fechaConsulta` no matchean.
3. `ultimaActualizacion` no es la fecha del ticket: el rebuild la sella con `Date.now()`. No usar el punto “reciente” ni el orden como señal de “última visita”.

Si hay datos pero **cero** matches, `displaySearchResults` usa `${query}` (variable inexistente) y lanza `ReferenceError`. El empty state no se pinta. “Diagnosticar” llama `diagnoseLaboratorySearch()`, tampoco definida aquí.

`loadClientesData()` vuelve a registrar listeners. No llamarla en consola “para recargar”: duplica `value` / `child_*`. Usar `forceUpdateClientesData()`.

### Enter en la búsqueda lab no elige el primer cliente

`selectedIndex` empieza en `-1`. El primer resultado **se ve** seleccionado (`.keyboard-selected` / `.first-result`); Enter igual no lo toma. Hover pone `.selected`, **quita** el `.selected` del teclado y tampoco mueve el índice: Enter no sigue al mouse. Flecha abajo (pasa a índice 0) y luego Enter, o click. Debounce del input: 200 ms. Cambiar `#labFechaFiltro` relanza enseguida. No es un fallo de datos.

Si ya se usó flecha y **después** se teclea más, cambia la fecha o llega un `value` de `tickets`, el índice **no se resetea**. Enter puede elegir la 3.ª fila de la lista nueva, o no hacer nada si esa lista tiene menos ítems. Escape (oculta resultados y pone índice −1) o click.

### Elegí un cliente lab y Enter / un alta en vivo pisa el formulario

`selectCliente` oculta el dropdown (`display:none`) **sin** `hideSearchResults()`: los ítems siguen en el DOM y `selectedIndex` no vuelve a −1. El foco permanece en `#labClienteSearch` (ahora `Nombre - mascota`). Enter **no** envía el alta (`preventDefault`); llama `selectCliente(items[índice viejo])` y pisa nombre/cédula/mascota. Tabular a otro campo, o Escape **antes** de elegir, deja el índice en −1.

Como el input queda con ≥2 caracteres, un `value` de `tickets` dispara `clientesDataUpdated` (inmediato) + `updateActiveClienteSearch` (300 ms) y **vuelve a abrir** el dropdown. Click fuera o Escape para cerrarlo de verdad.

### Las flechas en Crear Consulta saltan de campo / no bajan línea en motivo

Esperado. El IIFE de `index.html` y `index.js` ~L4079 escuchan `keydown` en `#ticketForm` con grilla de 2 columnas y hacen `preventDefault`. Flecha izquierda/derecha en `#nombre` no mueven el caret; flecha abajo en `#motivo` salta a otro control. El form de lab no tiene este handler. Usar el mouse o Tab.

### Volví a Horario y se me fue el día que había elegido / Exportar día bajó hoy

`navigateToSection('horarioSection')` y el listener extra de `#horarioBtn` **siempre** escriben `#fechaHorario = hoy` y llaman `mostrarHorario()`. No hay memoria del día. Volver a elegir la fecha y pulsar “Ver horario” **sin** cambiar de sección. `exportarDia` lee `#fechaHorario` en ese instante (ya reseteado si se reentró).

### Busqué un médico lab por nombre completo y no sale / “pendiente” lista todo

`#labSearchInput` recorta por `textContent` de la tarjeta, no por campos. `formatMedicoWithLineBreak` pinta `Dr. Gustavo<br>Gonzalez`: el espacio del nombre no está en el texto. Buscar el apellido solo, o el nombre de pila. “pendiente”, “cliente”, “realizado”, “urgente” también matchean labels/estado. Un cambio de chip tira el recorte.

### Las tarjetas de stats lab no suman el total

`internos` no es un estado: cuenta `departamento === 'internos'` **además** del cubo de estado. Un interno pendiente incrementa Pendientes e Internos. No usar la suma de las 8 tarjetas como total (`#totalLabTickets` sí es el recuento real).

### Ediciones “semana” y Estadísticas “semana” no coinciden

Son recortes distintos. Ediciones: domingo **local** → **hoy**, comparado con `ticket_edits.fecha` (UTC `toISOString`). Stats: domingo–sábado con `new Date(fechaConsulta)` (UTC midnight); en CR el domingo local puede quedar fuera. Un edit hecho el domingo CR de noche (`fecha` = lunes UTC) no sale en Ediciones “hoy” ni en “semana” de ese domingo. Ediciones “mes”/“año” también cortan en **hoy**; stats cubre el mes/año calendario. Ver [Ediciones “mes”](#ediciones-mes-no-trae-todo-el-mes--cliente-na-con-el-ticket-a-la-vista).

### Guardar un ticket lab falla con “Raza es requerido” aunque el paciente ya tenía raza

El modal reconstruye `#editLabRaza` desde `razasCaninas` / `razasFelinas` / `razasOtras`. Solo marca `selected` con igualdad estricta. “Labrador” no es “Labrador Retriever”; una raza escrita a mano en Firebase tampoco coincide. El combo queda en “Seleccionar raza” y `validateLabTicketData` bloquea. Elegir una opción de la lista (o `SRD`) y guardar. En el alta, `selectCliente` tampoco refresca razas: hay que cambiar el tipo o elegir raza a mano.

### Click en el nombre de un servicio lab abre el editor / el check de admin no se queda

`stopPropagation` está solo en el `<input>`. Click en el texto del servicio dispara el `click` de la tarjeta → `editLabTicket`. En rol `laboratorio` además persiste `realizado`. En `admin`, `toggleServiceStatus` muestra error y **no** revierte el checkbox: se ve marcado hasta el próximo render. Para marcar realizado hay que usar una sesión `laboratorio` y pulsar el cuadrado del check (no el nombre).

### La búsqueda de sala y un alta en vivo pintan colas distintas

`#ticketSearchInput` / `#filterDate` sin chip `.active` usan `'espera'`. `child_added` / `saveEditedTicket` usan `'todos'`. Recalcar un chip (Espera/Todos) para alinear. Tras Lista + otro filtro, hay dos `.active`; `querySelector` toma el primero del DOM.

### La fecha del ticket lab se ve un día antes / sale `05T15:00:00.000Z/10/2026`

En la SPA combinada **no** corre el `formatDate` de `laboratorio.js` (UTC). Gana el de `index.js` (split `-`, sin `Date`): [architecture.md](architecture.md#colisión-de-nombres-globales-formatdate-getestadolabel).

- Etiqueta `YYYY-MM-DD` (alta lab, `#labFechaFiltro`, `ticket.fecha` de servicio): día **correcto**. Si ves un día menos, `index.js` no cargó o un `lab.js` recuperado redefinió `formatDate`.
- Etiqueta tipo `05T15:00:00.000Z/10/2026` en el historial de búsqueda lab: `consultas[].fecha` es el ISO de `ticket.fecha` (consulta sin `fechaConsulta`). Completar `fechaConsulta` en el nodo; no restar un día a mano.
- Valor persistido (`ticket.fecha`, `#labFechaFiltro`) no se toca al pintar. No “corregir” restando un día.

### El médico del filtro lab no encuentra el ticket que acabo de editar

El modal de edición es texto libre (`#editLabMedico`). El filtro es `toLowerCase().includes(...)` contra las opciones del `<select>` (no distingue mayúsculas; sí distingue un typo, una tilde o el orden del nombre). Solo se aplica con chip `reportado` / `reportado_cliente` / `cliente_no_contesta`. Reescribir el nombre igual que en el filtro, o vaciar `#labMedicoFilter`.

### Desmarcar y volver a marcar un servicio lab perdió el check “realizado”

`toggleEditServiceSelection` reinserta el objeto del catálogo, sin `realizado`. Volver a marcar el checkbox del servicio en la tarjeta (rol `laboratorio`) o setear `realizado: true` en Firebase.

### El catálogo de edición no se marca / se marca el de Crear Lab

`querySelector('[data-service-id]')` toma el primer nodo (el grid de alta, aunque esté `hidden`). El modal y el alta comparten ids. Tratarlo como bug de UI: el array `selectedServices` es el que se guarda.

### Borré un ticket lab desde consola sin ser admin

`deleteLabTicket` / `confirmDeleteLabTicket` no miran el rol. El botón solo se oculta en la tarjeta. Las reglas RTDB (ausentes aquí) son el único freno real.

### “Agregar Consulta” / “Crear Ticket Lab” perdieron el icono

`showLoadingButton` borra el `<i>` del `innerHTML`. `hideLoadingButton` no lo restaura. Pasa en el primer alta (consulta o lab). Cosmético hasta F5. Si el spinner cayó en un `.btn-delete` de Horario (siguiente apartado), esa fila queda **sin icono y disabled**.

### Guardé / Terminé / Eliminé bien y “Crear usuario” o un basurero de Horario quedaron inertes

`saveEditedTicket`, `confirmEndConsultationByFirebaseKey` y `confirmDeleteByFirebaseKey` **no** llaman `hideLoadingButton` en el éxito (solo en catch). Si `querySelector('.btn-save')` / `.btn-delete` apuntó al HTML estático o a Horario, ese nodo sigue `disabled` + `.button-loading`. F5, o `hideLoadingButton(document.querySelector('.btn-save'))` / el `.btn-delete` de la fila. Lab sí limpia en `finally`.

### El badge “Listo para facturar” dejó de latir / se volvió naranja

Esperado tras el primer `editTicket` de la sesión. El regex sobre `#urgencia-styles` sustituye el bloque verde + `pulseGreen` por naranja estático, **global**. No hay restore. F5 recupera el verde hasta el próximo modal.

### La búsqueda lab muestra otra mascota del mismo dueño

El rebuild clavea por `cedula || idPaciente`. Dos pacientes con la misma cédula colapsan a **una** fila; gana la última del snapshot. Completar el alta a mano o buscar por el otro `idPaciente` (si esa visita no tiene cédula y formó otra key). No es un fallo del filtro de fecha.

### Lista numera 1, 2, 3 distinto al N° Ticket / no es el orden de llegada

La columna `#` es `index + 1` **sin** sort. “N° Ticket” es `ticket.id`. Para orden de cola usar las tarjetas (sort por `horaLlegada`), no Lista.

### Horario / CSV muestra el historial de Por cobrar como un bloque

`mostrarHorario` y `exportToCSV` no llaman `formatPorCobrarDisplay`. Las tarjetas de sala sí. No “arreglarlo” editando Firebase: el `---` es el formato de concatenación del modal.

### Un ticket en Rayos X no sale al filtrar `rayosX`

El estado es `rayosx`; el tipo de servicio es `rayosX`. Sala/stats usan estado. Export de “tipo” usa `tipoServicio`.

### Ediciones: `edicionesBtn is null` / paginación se queda en página 3

`getElementById('edicionesBtn')` al parsear es `null` (no hay ese id). No es un error de carga. `paginaActualEdiciones` solo vuelve a 1 si cambia el periodo/búsqueda/Aplicar, o si la página queda fuera de rango. `cargarHistorialEdiciones()` a mano respeta la página actual.

### Eliminar / Terminar consulta no cierra el confirm

Igual que el primer Cancelar del lab: el confirm es `.edit-modal` y `#adminUsersModal` va primero. Cancelar o el `closeModal()` de éxito quitan el de usuarios y dejan el overlay. Pulsar Cancelar otra vez. Mientras tanto el spinner de Terminar puede estar en “Crear usuario”; el de Eliminar, en el primer `.btn-delete` de Horario (el `<tbody>` sobrevive al cambiar de sección).

### Por Facturar / búsqueda de sala se queda en blanco (TypeError)

`numFactura.trim()` y `idPaciente.toLowerCase()` / `numFactura.toLowerCase()` exigen string. Un nodo con número (consola Firebase, sync) tira y `renderTickets` aborta: contenedor vacío. Lo mismo en la búsqueda de Ediciones. Convertir esos campos a string en el nodo, o recargar tras corregir el dato.

### El alta lab “Reportado” no aparece en el filtro de fecha

`#labEstado` permite `reportado` / `reportado_cliente` al crear. El submit no escribe `fechaReportado*`. El recorte por fecha de esas colas usa también `fechaCreacion` / `fecha`: el ticket sale el día de alta/servicio, no como “recién reportado”. Las etiquetas de la tarjeta no muestran “Reportado: …”.

### Búsqueda de Ver Lab deja el área vacía sin mensaje

`#labSearchInput` oculta tarjetas con `display:none`. Si ninguna coincide, no se pinta “No hay tickets…”. Borrar el input o cambiar de chip (eso relanza `renderLabTickets` y **ignora** el texto del search).

### Hover en un cliente lab y Enter elige otro / no elige

Hover pone `.selected` y **quita** `.selected` de la fila del teclado; `selectedIndex` no se mueve. Enter usa el índice, no la fila bajo el mouse. El dropdown además se recorta (`#labTicketForm { overflow: hidden }`): puede parecer que hay menos de 8 resultados. Flecha abajo, o click. No usar hover + Enter.

### Click en Espera/Todos tira TypeError (`labResultsContainer`)

Esperado con este checkout. Un listener legacy (~L4016) hace `getElementById('labResultsContainer').classList.add('hidden')` en cada chip de sala. Ese nodo no está en `index.html`. El filtro **sí** cambia (`renderTickets` corre antes). Ignorar el error, o no tratarlo como “filtros rotos”.

### Un rol “sin crear” igual llega a Crear Consulta / deja Por cobrar

`canCreateTickets` solo oculta `#crearTicketBtn`. Tras login la app abre el form y `addTicket()` no mira la flag. `#porCobrar` del alta **no** usa `canEditTickets` (esa flag solo cubre el textarea del modal). Para bloquear altas hay que reglas RTDB o no montar `#ticketForm`.

### Tras filtrar “Por reportar al cliente” se pintan todos los tickets

Click en el `<br>` deja `active` ahí. Guardar, borrar o un `value` de `lab_tickets` lee `data-filter === null` y cae a `todos`. Pulsar el padding del chip (el `<button>`) y volver a filtrar.

### Desapareció “Administrar usuarios” / el botón no aparece

`#adminUsersBtn` es `admin-btn` con `style="display:none"`. `applyRoleBasedUI` solo muestra `.admin-only`. Con el checkout actual el botón **nunca** se enciende (el JS ausente `admin-users.js` es el que se esperaría que lo hiciera).

El modal `#adminUsersModal` ya está en el HTML con clase `edit-modal`. `closeModal()` toma el **primer** `.edit-modal` y a los 300 ms lo `remove()`. `editTicket` (consulta) llama `closeModal()` al montar → el de usuarios se borra. `editLabTicket` no: el **primer** Cancelar del lab cierra usuarios y deja el formulario; el segundo sí cierra lab. Tras un `closeModal` efectivo hace falta F5 para recuperar el alta de usuarios.

Mientras ese modal siga en el árbol, `querySelector('.btn-save')` es el “Crear usuario” oculto: el spinner de Guardar / Terminar de la consulta/lab no se ve. `querySelector('.btn-delete')` puede ser una fila de Horario.

### Lista y Espera quedan los dos marcados / no puedo editar desde Lista

El chip Lista se inyecta tarde; los chips del HTML no le quitan `active`. Pulsar Espera/Todos/etc. después de Lista deja dos botones pintados. `child_added` y Guardar leen el **primer** `.filter-btn.active` del DOM (casi nunca Lista). Para editar: volver a tarjetas (Espera/Todos) y click en la tarjeta. Las filas de Lista no tienen handler. Recalcar Lista limpia los otros chips.

### Cambié la fecha en el modal y el ticket “desapareció” de hoy

Esperado: `#editFecha` se persiste como `fechaConsulta`. Ver Consultas filtra solo ese campo contra `#filterDate`. Poner `#filterDate` (o Horario) en el día nuevo, o devolver la fecha original.

### El alta lab guardó otra fecha que la de la búsqueda

`#labFechaFiltro` recorta clientes; `#labFecha` es la fecha de servicio. Alinearlos a mano antes de enviar, o aceptar que el ticket quede con `fecha` ≠ día de la consulta.

### Quedó un modal lab/consulta tapando la pantalla

`closeModal` marca el **primer** `.edit-modal` con `modal-closing` y lo `remove()` a los 300 ms. Ese primero suele ser `#adminUsersModal` (oculto) si nadie lo ha borrado: Cancelar en el **primer** editor lab, o en Terminar/Eliminar, “no hace nada” (cerró el de usuarios). Abrir otro editor/confirm en la ventana de 300 ms deja dos nodos. En consola: `document.querySelectorAll('.edit-modal').forEach(m => m.remove())` (también elimina el de usuarios).

Si un admin abrió una consulta y pulsó Cancelar, `ticket_edits` puede seguir con `on('value')` (`window._ticketEdicionesListener`). En consola: `firebase.database().ref('ticket_edits').off('value', window._ticketEdicionesListener)`.

### El modal de edición sale en blanco / los campos no se pueden guardar

`editTicket` mete `nombre`, `mascota`, `motivo`, etc. en `innerHTML` sin escape. Una comilla (`O'Connor`, `José "Pepe"`) rompe el atributo `value`. Markup en motivo se interpreta. Cerrar con F5 (o el snippet de `.edit-modal` de arriba) y editar el nodo en Firebase, o quitar las comillas del nombre a mano. Horario y tarjetas lab interpolan igual: un `<` en observaciones se vuelve HTML.

### Estadísticas “Personalizado” muestra todo el histórico

El `<select id="filtroPeriodoGlobal">` llama `updateStatsGlobal()` al cambiar. Sin `#fechaInicioEstadisticasGlobal` y `#fechaFinEstadisticasGlobal`, `filtrarTicketsPorPeriodoGlobal` hace `return tickets`. El botón “Aplicar filtros” sí valida, pero los números/canvas ya se pintaron. Elegir las dos fechas (cada `change` vuelve a pintar; con una sola fecha sigue el array completo) o volver a “Hoy”. Esto se suma al overwrite de canvas del sidebar (~200 ms, array completo).

### Tras elegir un cliente lab, faltan raza / peso / contacto

`selectCliente` asigna `labTipoMascota` sin disparar `change`. `updateRazasSelect` no corre. Tampoco copia edad, peso, sexo, correo ni teléfono (el índice no los guarda). Completar esos campos a mano. Cambiar el tipo (o volver a “Perro” y al tipo real) recarga `razasFelinas` / `razasOtras`.

En **edición**, peso/correo/teléfono no son `required` ni entran en `validateLabTicketData`: se puede guardar el ticket sin ellos aunque el alta los exigiera. El dropdown de búsqueda se recorta al form (`overflow: hidden`); si “faltan” resultados, scrollear dentro del form o achicar zoom. `data-cliente` lleva **todas** las `consultas[]` del cliente (no solo las 8 filas).

### Catálogo de servicios vacío

`SERVICIOS_LABORATORIO` sale de `services-data.js`. Sin ese archivo, `getAllServices()` lanza al enumerar `Object.keys`.

### Crear Lab trae servicios de otro ticket

`selectedServices` es global. Abrir un ticket lab (`initEditServiceSelection`) pisa el array. Cerrar el modal no lo restaura. Volver a Crear Ticket Lab llama `initServiceSelection`, que **no** vacía el array: checkboxes y total muestran los servicios del ticket editado. Quitarlos a mano o enviar un alta dummy que pase por `resetLabForm`, o en consola: `selectedServices = [];` y reabrir Crear Lab.

Tras un alta, `resetLabForm` **tampoco** limpia `currentSearchTerm` / `currentFilterCategory`. El catálogo se ve completo (`loadAllServices`), pero cambiar `#categoryFilter` re-aplica el término viejo (el input ya está vacío). En consola: `currentSearchTerm = ''; currentFilterCategory = '';`. Cada visita a Crear Lab duplica los listeners de búsqueda/categoría.

### Checkbox de servicio lab no guarda (admin)

La UI muestra el checkbox a `admin` y `laboratorio`; el handler solo acepta `laboratorio`. Usar una cuenta con rol `laboratorio` para marcar `realizado`.

### Factura de lab no llega a la consulta

En el **alta**, no hay listener: `setupLabFacturaSyncForCreate` nunca se llama. Copiar el número a mano en la consulta.

En **edición**, `setupLabFacturaSyncForEdit` espera `window.syncFacturaBetweenSystems`, no definido en este repo. Mismo workaround.

### Edité los servicios de un ticket lab y el total / nombres no cambian

`saveEditedLabTicket` persiste `serviciosSeleccionados` y deja `serviciosIds`, `serviciosNombres` y `totalServicios` como en el alta. Cualquier lector de esos campos denormalizados (fuera de la tarjeta, que usa `serviciosSeleccionados`) verá datos viejos. Recalcularlos a mano en Firebase o alinear el save.

### Filtro de fecha en lab “no funciona”

Diseño actual: la fecha solo recorta `reportado_cliente` y `cliente_no_contesta`. El resto de colas muestra el histórico completo. El input ni siquiera se muestra en las otras colas.

Si el ticket se reportó **desde el modal de edición**, no tiene `fechaReportado` / `fechaReportadoCliente` (solo `changeLabStatus` las escribe, y no se llama). Esos tickets no entran en el recorte por fecha aunque el estado sea el correcto.

### Ver Lab muestra “Todos” / “Pendiente” pero el botón activo es otro

`showLabSection('verLabSection')` pinta el filtro por defecto y **no** actualiza `.lab-filter-btn.active`. Volver a pulsar el filtro deseado.

Los números de stats de abajo no siguen el filtro: son totales de `labTickets`.

Cambiar de chip **borra** el médico seleccionado en `#labMedicoFilter`.

`#labSearchInput` solo oculta tarjetas ya pintadas. Un re-render (otro filtro, un `value` de `lab_tickets`) las vuelve a mostrar todas aunque el input tenga texto. Volver a teclear.

### Click en “Por reportar al cliente” no filtra

El handler usa `e.target.getAttribute('data-filter')` y `e.target.classList.add('active')`. Ese botón tiene un `<br>` y texto en más de un nodo. Click en el texto o el salto no hereda `data-filter` y puede dejar `active` en el `<br>`. Pulsar el borde/padding del botón (el elemento con la clase) sí. Un Guardar / `value` de Firebase posterior lee ese `<br>.active` y pinta **todos**.

### Abrir un ticket lab no carga servicios / lanza en consola

`editLabTicket` llama `setupEditExamenRegaliaAndFirma(ticket)` (ausente aquí) **antes** de `initEditServiceSelection`. Si lanza, el catálogo de edición no se inicializa. El submit ya está enganchado: se puede guardar con `selectedServices` residual del alta. Recuperar esa función o envolverla en `typeof === 'function'`.

### Filtro “Urgentes” vacío

`renderTickets('urgentes')` busca `urgencia === 'alta'`. El formulario guarda `emergencia` / `urgencia` / `leve` / `consulta` / `prequirurgico`. El botón de ese filtro no está en el HTML base (sí `todos`, `espera`, `consultorio`, `terminado`, `porFacturar`).

### Recepción no ve “Hora de Consulta”

El allowlist es `admin` / `recepción` / `quirofano`. El `<select id="newUserRole">` guarda `recepcion` sin tilde. No es un fallo de CSS: el rol no coincide. Mostrar el campo implica alinear el string (o editar `sessionStorage.userRole` solo en prueba).

### El historial del modal muestra la factura de hoy en todas las filas

Esperado. Cada fila pinta `ticket.numFactura` actual, no el de aquella edición. El diff de `cambios` sí tiene el valor de entonces si se tocó el campo.

### No encuentro un cliente por cédula en sala de espera

`#ticketSearchInput` no incluye `cedula`. Buscar por nombre, mascota, ID paciente o factura. La cédula sí entra en la búsqueda de **laboratorio**.

### Visitas ve nombre del dueño / médico / ID / no cambia la fecha de sala

Esperado. Sin `canViewFullTicket` la tarjeta **no** es anónima: oculta cédula, motivo de consulta, factura y por cobrar, pero pinta nombre, médico, ID paciente, motivo de llegada y horas. El click no abre el editor. `#dateFilterContainer` se oculta con `body.visitas-role { display: none !important }` aunque `canViewSchedule` sea true: solo ven el día cargado (hoy).

### Cambio de estado no registra hora de atención

El camino vivo es el modal de edición, no `changeStatus` (sin callers). `saveEditedTicket` solo escribe `horaAtencion` en el tránsito `espera` → `consultorio1`–`5`. Pasar a `rayosx` / `quirofano`, o a consultorio desde otro estado, deja el campo vacío.

El input de hora de atención del modal **no tiene `id`**. El listener de `#editEstado` busca `#editHoraAtencion` y no corre: no hay preview. El valor que se persiste sale de `ticket.horaAtencion` en memoria + la regla `espera` → `consultorio*`.

“Terminar Consulta” sí rellena `horaFinalizacion` y, si faltaba, copia ese mismo `HH:MM` en `horaAtencion` (no es llegada→mesa). Un ticket de rayos/quirófano terminado así entra al gráfico de espera con ~0.

`changeStatus` (solo consola) sí fuerza el filtro Terminados en estados que no son fin de consulta, y no cierra el modal en `terminado` / `cliente_se_fue`.

### Cambié la hora de cita en el modal y no se guardó

`#editHora` se pinta para `admin` / `recepción` / `quirofano` y **no se lee** en el submit. `saveEditedTicket` hace `update` sin `horaConsulta`, así que Firebase conserva el valor viejo. Para cambiar la cita hay que editar el nodo a mano o crear de nuevo.

### Al editar a un paciente de Gustavo se pierde el doctor

Alta y lab guardan `Dr. Gustavo Gonzalez`. El modal ofrece `Dr. Gustavo González`. El `<select>` no preselecciona. Guardar sin volver a elegir al doctor escribe solo el técnico (o vacío). Reelegir el nombre **con tilde** en el modal, o alinear las tres listas.

El mismo síntoma con **Jimena**: el alta guarda `Tec. Jimena Urtecho` (un espacio). El modal compara contra `"Tec.  Jimena Urtecho"` (dos). No queda `selected`. Reelegirla en el `<select>` (el `value` sí tiene un espacio) y guardar.

### Un rol sin `canEditTickets` igual cambia la consulta

Esperado con el código actual. `editTicket` no mira esa flag. Click en la tarjeta o el lápiz de Horario abre el modal. `canEditTickets` solo muestra el textarea “Por cobrar”. El alta igual persiste `#porCobrar` sin esa flag. Para impedir edición hay que ocultar la UI o endurecer reglas RTDB (no están en este repo).

### `consulta_externa` sigue marcando “Listo para facturar” con el límite alcanzado

El checkbox escribe al cambiar y no toca `editCount`. El tope de 7 solo deshabilita Guardar. Deshacer el flag implica volver a pulsar el checkbox o editar el nodo a mano.

### “Por Facturar” llena de tickets que aún están en sala

El filtro no exige `terminado`. Cualquier ticket del día sin `numFactura` y sin `sinCosto` entra, incluido espera/consultorio. No es un fallo de datos.

### Creé una consulta ya “Terminada” y no tiene hora de fin

El `<select>` de alta incluye `terminado`. `addTicket` no sella `horaFinalizacion`. El gráfico de espera la ignora. Poner el estado en `espera`/`consultorio*` al crear, o escribir `horaFinalizacion` a mano.

### Ediciones: sección vacía aunque quite `hidden`

`navigateToSection('edicionesSection')` no llama `cargarHistorialEdiciones()`. Después de mostrar la sección: `cargarHistorialEdiciones();` o pulsar “Aplicar filtros” / una página.

### `consulta_externa` ve “Límite de ediciones alcanzado”

Tras 7 guardados de ese rol (`editCount`), incluido un save sin cambios. El submit del modal se deshabilita entero. El límite no se resetea en la UI.

### Horas de espera en cero / “En Consulta” bajo / gráficos que no respetan el periodo

El gráfico usa `horaLlegada` y (`horaFinalizacion` o `horaAtencion`) como `HH:MM` locales. Tickets **abiertos** sin esas marcas no entran (típico si se movió a rayos/quirófano o a consultorio sin venir de `espera`). Tras Terminar, `horaAtencion` se rellena con `horaFinalizacion` y **sí** entran, con espera ≈ 0. Cruce de midnight da negativo y se descarta (`tiempoTotal >= 0`). Periodos distintos de “hoy” parsean `fechaConsulta` con `new Date('YYYY-MM-DD')` (UTC). “Hoy” también cuenta tickets **sin** `fechaConsulta` vía UTC de `ticket.fecha` (sala no). Chart.js viene **sin pin**; un breaking change del CDN puede tumbar los canvas.

`#pacientesConsulta` no cuenta `rayosx` ni `quirofano`. Esos pacientes siguen en el filtro de sala “En Consultorio”.

El gráfico de espera, además, usa `horaFinalizacion` cuando existe: el número **no** es solo cola (llegada → atención), es llegada → fin de consulta. La tabla de debajo lista **todos** los tipos de servicio; el bar chart solo los **10** de mayor promedio. Un 11.º servicio “falta” en el canvas y **sí** está en la tabla: no es un fallo de datos.

Al abrir Estadísticas desde el sidebar, los **números** de las tarjetas sí usan el periodo (`updateStatsGlobal`). Los **canvas** se vuelven a pintar ~200 ms después con `tickets` completo (handler duplicado). El mismo overwrite ocurre en cada `child_added` / `child_changed` / `child_removed` mientras la sección está `active`. Para ver gráficos del periodo, llamar `updateStatsGlobal()` en consola **después** de ese timeout / del último cambio en vivo, o no usar el botón del menú.

`#filtroPersonal` / `#filtroServicio` no están en el HTML: no hay filtro de médico/servicio que ajustar.

### Los % de personal suman más de 100 / sale `rayosx` en vez de “Rayos X” / falta un servicio en el gráfico de espera

Esperado.

- Tabla “Detalles por Personal”: `medicoAtiende.split(',')` cuenta doctor **y** técnico. `% del Total` = filas de esa persona / **tickets** (no / asignaciones). Un día de 10 consultas con doctor+asistente puede mostrar 100 % + 100 %. Sin médico → fila `Sin asignar`. El pie “Distribución de Servicios” sí es 1 ticket = 1 slice (~100 %).
- Personal/servicios y el pie hacen `tipoServicio.toLowerCase()` antes de traducir. `rayosX` / `retiroHilos` / `corteUnas` / `quitarPuntos` / `tomaMuestras` salen crudos (`rayosx`). El gráfico de espera **no** lowercased y sí pinta “Rayos X”.
- Más de 10 tipos de servicio: el bar de espera corta en 10; el pie no corta y el 11.º slice puede salir **sin color** (paleta de 10).

### Ediciones “mes” no trae todo el mes / Cliente `N/A` con el ticket a la vista

Ediciones `mes` y `ano` cortan en **hoy** (month-to-date / year-to-date). Estadísticas `mes`/`ano` cubren el mes/año calendario. Un edit del 31 con “mes” visto el día 10 no sale en Ediciones y sí en stats si se mira después.

El join es `tickets.find(t => t.id === edit.idTicket)`. Tras un import con `id: "3"` (string) y un log con `idTicket: 3`, Cliente/Mascota salen `N/A`. Corregir el tipo en el nodo, no “el ticket se borró”.

### Export CSV / mes sin permiso

El CSV usa `;` y BOM UTF-8 (Excel). Abrirlo con coma como separador parte mal las columnas.

`exportarMes` **no** llama `hasPermission('canExportData')`. El botón de mes es visible para admin (clase `admin-only` / export controls). Un rol con horario visible pero sin export no debería llegar al botón; si el HTML se muestra, el mes igual descarga.

El mes clasifica con `new Date('YYYY-MM-DD')` (UTC). Un ticket del día 1 en Costa Rica puede caer en el mes anterior.

La columna **Hora** es `horaConsulta || horaCreacion`, no `horaLlegada`. Una cita a las 10:00 con llegada 14:05 exporta 10:00. No hay columna de tipo de servicio ni de horas de cola/atención/fin. Horario (primera columna) usa el mismo criterio y **no** pinta `id` visual ni cédula: cruzar con sala vía Lista (“N° Ticket”) o el modal.

`exportarDia`, si un ticket del día no tiene `fechaConsulta` y su `fecha` no parsea, lanza (`toISOString` sobre Invalid Date) y **no** descarga nada. `mostrarHorario` sí salta esos nodos. Completar `fechaConsulta` o corregir el ISO.

Cada celda pasa por `(cell || '')`. Un `id` o `numFactura` numérico `0` se exporta **vacío** (igual que `false` en Ediciones). Convertir a string en Firebase, o no usar `0` como factura.

En móvil (≤768px) Horario oculta Tipo; ≤480px oculta Estado. El CSV sigue trayendo esas columnas.

### Estadísticas “este mes” no cuadra con el 1 / la tabla dice `0h 60m`

En CR, `filtrarTicketsPorPeriodoGlobal('mes'|'ano')` compara `new Date(fechaConsulta)` (UTC midnight = tarde del día **anterior** local) con el 1 del mes a las 00:00 **locales**. El día 1 queda **fuera**; el día 1 del mes siguiente **entra**. “Hoy” no tiene ese sesgo (strings). Ediciones mes/ano cortan en hoy con strings: el día 1 **sí** entra ahí. No “arreglarlo” moviendo `fechaConsulta`.

`formatMinutesToTime` redondea los minutos (`Math.round(min % 60)`) y **no** acarrea a la hora. Un promedio 59.6 min pinta `0h 60m` en la tabla y el tooltip; la barra del chart está en ~59.6. No es un fallo de datos.

Las horas se guardan con `toLocaleTimeString('es-ES', { hour: '2-digit', minute: '2-digit' })` sin `hour12: false`. Si el motor emite `2:05 p. m.`, `convertTimeToMinutes` da `NaN` y ese ticket **no** entra al gráfico.

### El alta lab rechaza la cédula del cliente que acabo de atender

`validateLabTicketData` exige `/^\d{8,12}$/` tras quitar `-` y espacios. Crear Consulta no valida formato. Un pasaporte (`AB123456`) o 7 dígitos rellena el form lab desde la búsqueda y el submit falla. Poner solo dígitos (8–12) en `#labCedula`, o corregir el nodo de la consulta.

### El toast tapa el modal / Horario en el teléfono pierde columnas

`.notification` es z-index 1001; `.edit-modal` es 1000. Un “Consulta actualizada” se pinta **encima** del editor si aún no cerró. Esperar 3 s o leer el último. `#loadingOverlay` (9999) sí tapa toasts y modales.

El toggle de visitas pone `sidebar-hidden` en `.main-container`. Las reglas `body.visitas-role.sidebar-hidden` no corren; el menú se oculta con `display: none` en el sidebar hijo.

### Exportar a Google Sheets

Placeholder: abre `https://docs.google.com/spreadsheets`. No hay API configurada.

### Terminé o borré una consulta y no sale en Ediciones

Esperado. `ticket_edits` solo lo escribe `saveEditedTicket` (modal Guardar, con diff). `confirmEndConsultationByFirebaseKey` y `confirmDeleteByFirebaseKey` tocan `tickets` y **no** hacen `push` al log. Para auditar un cierre hay que cambiar `#editEstado` a `terminado` y Guardar, no usar el botón Terminar de la tarjeta. Un borrado no deja rastro en esta app.

### La sala parpadea N veces al cargar / al recargar

`loadTickets` registra `child_added` en el mismo tick que `once('value')`. Si el SDK entrega los hijos existentes por `child_added` primero, cada uno llama `renderTickets` y luego el `once` vacía `tickets[]` y reconstruye. No duplica filas al final. No es un fallo de datos; no “arreglarlo” borrando tickets.

### Reapliqué el rol y visitas sigue ocultando la fecha / logout dispara dos veces

`applyRoleBasedUI` **añade** `body.{role}-role` y no quita la clase anterior. También reengancha `#logoutBtn` en cada llamada. Un `applyRoleBasedUI('admin')` tras una sesión `visitas` deja las dos clases: el `!important` de visitas gana. F5, o en consola quitar a mano `document.body.classList.remove('visitas-role')`.

### El número visual Lab #91 / settings.currentTicketId raro tras un import

`currentLabTicketId` y `currentTicketId` hacen `id + 1` sin `Number()`. Si Firebase tiene `id: "9"` (string, típico de un JSON pegado), el siguiente es `"91"`. El alta de consulta del día sí usa `parseInt`. Corregir los `id` a número en el nodo, o no usar el valor de `settings.currentTicketId` como fuente de verdad (el visible sale del max del día).

### Lista no pinta urgencia ALTA en rojo / el motivo va en negrita

El selector `.excel-tickets-table td:last-child:contains('ALTA')` no es CSS válido. `last-child` además es Motivo de llegada. `.excel-tickets-table td:last-child { font-weight: bold }` pone en negrita el motivo de **todas** las filas. La columna Urgencia pinta `EMERGENCIA` / `URGENCIA` / etc. (toUpperCase del valor del form), no `ALTA`.

Horario usa `class="urgencia-${ticket.urgencia}"` (`urgencia-emergencia`). Las reglas `.horario-table .urgencia-alta` / `.urgencia-media` no matchean. Un ticket viejo sin urgencia, en el modal, defaulta a `'normal'` (no está en el `<select>`).

### El catálogo lab sale en blanco / un servicio sin precio tumba el grid

`createServiceItem` hace `service.precio.toLocaleString()`. Un ítem de `SERVICIOS_LABORATORIO` sin `precio` numérico lanza y aborta `displayServices`. Revisar el catálogo; los totales del reduce no tienen la misma guardia (`NaN` contagia el total si el ítem ya estaba seleccionado).

### Marqué realizado en un ticket lab y no se guardó (sí se ve el check)

Además del caso admin (ya documentado): `toggleServiceStatus` muta el array **antes** de comprobar `firebaseKey`. Sin key no hay `update` ni revert. El próximo `value` de `lab_tickets` restaura el check. Típicamente un stub o un objeto sin key de Firebase.

### Tickets lab `tomada` / `completado` (legacy)

El form vivo no ofrece esos estados. El CSS **sí** existe: un nodo con `estado: 'completado'` lleva el verde del chip. `getLabStatusDisplay` no traduce el label (sale el string crudo). Los filtros Pendiente/Procesando/… no los incluyen; solo `todos`. No hay botones de print/edit/status en la tarjeta (el CSS `.lab-btn-*` está muerto). `#adminModal` / `#editModal` / `#statusModal` son cascarones `.hidden` sin callers.

### El submenú no se cierra / hay que pulsar la categoría dos veces

Esperado tras visitar un hijo. `setActiveButton` y `showLabSection` quitan `.active` de **todos** los `nav button` (también `.nav-category-btn`). El `div.nav-submenu` sigue con `.active` (`max-height: 200px`). El chevron apunta hacia abajo aunque el panel esté abierto. `toggleSubmenuHTML` mira el botón: el primer click lo vuelve a marcar (panel ya abierto); el segundo cierra. No “arreglarlo” recargando; es el doble handler del sidebar.

### Estadísticas abre con gráficos vacíos / “destroy is not a function”

Al login, `loadTickets().then` llama `updateStatsGlobal()` con `#estadisticasSection` en `.hidden` (`display: none`). Chart.js `responsive: true` toma un canvas de 0×0. Abrir Estadísticas puede mostrar barras planas hasta el overwrite de ~200 ms (histórico completo, no el periodo) o un resize de ventana.

Los ids `waitTimeChart`, `chartServiciosPersonal` y `chartDistribucionServicios` crean `window.<id>` = el `<canvas>`. El primer `destroy()` es sobre el elemento, no sobre un `Chart` → `is not a function` (capturado; el de personal/servicios pone el global a `null`). El siguiente `new Chart()` ya pisa el global con la instancia. No reinstalar Chart.js por ese log.

### Ediciones muestra `expediente: true →` (vacío) al desmarcar

`getTicketDiff` compara con `!==` y **guarda** `value || ''`. `false` y `0` se vuelven string vacío. Desmarcar expediente / listo-para-facturar es `true → ''` en la tabla, no `true → false`. Un ticket que nunca tuvo el boolean puede loguear vacío → vacío. El `update` a Firebase sí escribe `false`; solo el log se ve mal.

### “Generar respaldo” no descarga el JSON

El `<a>` de `backupData` no entra al DOM. Probar Exportar día (CSV), o en consola copiar `JSON.stringify({ tickets: window.tickets.map(({firebaseKey, ...t}) => t), currentTicketId, timestamp: new Date().toISOString(), version: '1.0' })`. El filename UTC del JSON sigue pudiendo ser el día anterior/siguiente en CR.

### Los toasts se tapan unos a otros

`showNotification` siempre usa `bottom: 20px; right: 20px`. Un segundo aviso (p. ej. “Consulta actualizada” + “Marcado como listo para facturar”) cubre al primero. Esperar 3 s o leer el último.

### `renderLabSheets` / `renderLabSheetList` is not defined

Son **dos** nombres. El chip Laboratorio (si existiera el HTML) llama `renderLabSheets`. `#labSheetBtn` llama `window.renderLabSheetList`. Ninguna está en este checkout. El `typeof === 'function'` evita el throw del chip; el `if (window.renderLabSheetList)` evita el del botón. No recuperar una sin alinear el nombre.

### Historial de ediciones no aparece en el menú / columnas raras / cliente equivocado

`#edicionesSection` está en el HTML. No hay `#edicionesBtn` en el sidebar. Para verlo: `navigateToSection('edicionesSection', 'verTicketsBtn'); cargarHistorialEdiciones();` en consola (o quitar `hidden` a mano).

La cabecera tiene columna Factura; las filas no la pintan (8 celdas vs 9 headers). El join con `tickets` es por `id` visual del día: un edit viejo del #3 puede mostrar el paciente del #3 de hoy. El historial del modal de edición (admin) une por `randomId` y es el fiable **solo si el log trae ese campo**: `saveEditedTicket` lo omite cuando no lo resolvió, y el modal dice “No hay ediciones”. Esos edits sí salen en Ediciones. Periodo **Todo** recorta `2000-01-01`…`2100-12-31` (stats no tiene ese option). El listener del modal es `on('value')` sin `orderByChild`: en un nodo grande es lento. `ticket_edits.fecha` se guarda en UTC (`toISOString()`), no con `getLocalDateString`.

`orderByChild('fecha')` (sección Ediciones) necesita `.indexOn: "fecha"` en las reglas de `ticket_edits`. Sin índice, la consola de Firebase avisa y la carga puede ser lenta.

### Hojas `lab_sheets` mezclan días / el estado guardado no es el del modal

`openLabSheetModal` escribe `lab_sheets/{ticket.id}`. `id` se reinicia cada día: la hoja del ticket #3 de hoy pisa la del #3 de ayer. En este checkout **nadie llama** esa función (ni hay `#labSheetBtn`).

El botón Eliminar de esa hoja mira un `userRole` global, no `sessionStorage`. Si no hay global, el botón no se pinta aunque el usuario sea admin.

El modal crea un `<select id="labEstado">` con `en proceso` / `pendiente reportar` / `reportados`. El alta lab **ya** tiene `#labEstado` (`pendiente` / `procesando` / `reportado` / …). Al Guardar, `getElementById` lee el del alta: la hoja queda con el estado del formulario de crear lab. El prefill usa `window.labSheets`, que este repo no carga; reabrir la hoja sale vacía aunque Firebase tenga el nodo.

`window.ticketsRef` no se asigna: el refresh “en vivo” de `renderLabResults` nunca se suscribe.

### Consentimientos / usuarios / logo / `lab.js` rotos

Módulos y assets no versionados: `consentimientos-module.js`, `consentimientos.css`, `debug-consentimientos.js`, `admin-users.js`, `empresa.jpg`, `lab.js`.

### Modal de usuarios no crea admin ni laboratorio / el modal ya no está

El `<select id="newUserRole">` solo lista `recepcion`, `consulta_externa`, `quirofano`, `internos`, `visitas`. Crear `admin` / `laboratorio` implica editar Firebase (o el JS ausente) a mano.

Si el modal ni siquiera abre: el botón no se muestra (`admin-btn` + `display:none`) y, si ya se editó un ticket en esta carga, `#adminUsersModal` fue `remove()` por `closeModal`. Ver [Desapareció “Administrar usuarios”](#desapareció-administrar-usuarios--el-botón-no-aparece).

### Por Facturar no excluye un ticket “sin costo”

`sinCosto` solo se lee. Este checkout no tiene checkbox ni writer. Marcar un ticket como sin costo implica setear `sinCosto: true` en Firebase a mano.

## Qué no inventar al operar Firebase

- No borrar a ciegas `tickets`: la app ya poda incompletos.
- No usar `id` como clave primaria (se repite cada día). Preferir la key de Firebase o `randomId`. `cargarHistorialEdiciones` aún une por `id`; no fiarse de cliente/mascota en esa tabla.
- No escribir `firebaseKey` dentro del nodo (es metadato de cliente).
- `lab_tickets` y `tickets` son árboles distintos; unirse por `cedula` / `idPaciente`, no por `id`.
- No asumir que “Limpiar datos antiguos” borra nada: hoy solo muestra un alert.
- No inventar el mapa `PERMISSIONS` ni el contenido de `firebase-config.js`: no están en este repo.
- No tratar `sessionStorage.userRole` como control de servidor: en este checkout la UI decide visibilidad; las reglas de RTDB no están versionadas.
- No asumir que `canCreateTickets === false` impide el alta: solo oculta el botón del menú. `addTicket()` no revalida. Tampoco asumir que “Por cobrar” del alta respeta `canEditTickets`.
- No tratar el `TypeError` de `labResultsContainer` al pulsar un chip de sala como filtros rotos: el `renderTickets` real ya corrió.
- No igualar “Hoy” de Estadísticas con la cola de Ver Consultas: stats cae a UTC de `ticket.fecha` si falta `fechaConsulta`.
- No leer `horaAtencion` tras Terminar como “hora de mesa”: se copia `horaFinalizacion` si estaba vacía (espera ≈ 0).
- No esperar que `canViewSchedule` muestre `#dateFilterContainer` a visitas: el CSS `!important` lo oculta.
- No buscar un equivalente “Todo” en Estadísticas: solo existe en Ediciones (`2000-01-01`…`2100-12-31`).
- No fiarse del historial del modal admin como auditoría completa: omite logs sin `randomId`.
- No tratar el dropdown lab como overlay de página: `#labTicketForm { overflow: hidden }` lo recorta. `data-cliente` no está acotado a 8 filas.
- No exigir peso/correo/teléfono en el modal lab: solo el HTML del alta los marca `required`.
- No buscar estilos de `.btn-terminar-consulta-grande` sobre el botón vivo: la clase real es `.btn-terminar`.
- No asumir que editar `#editHora` cambia `horaConsulta`: el submit no lo envía. `#editFecha` **sí** cambia `fechaConsulta`.
- No tratar `#labFechaFiltro` y `#labFecha` como el mismo campo: uno busca clientes, el otro se persiste.
- No fiarse de que “Administrar usuarios” siga en el DOM después de abrir un ticket: `closeModal` borra `#adminUsersModal`. El botón `#adminUsersBtn` no lo enciende este checkout.
- No asumir que escribir `#labFactura` en el alta copia el número a la consulta: el listener de sync no está enganchado.
- No tratar `serviciosIds` / `totalServicios` como fuente de verdad tras una edición: solo se escriben en el alta.
- No asumir que `canEditTickets === false` bloquea el modal de consulta: solo oculta “Por cobrar”.
- No usar las etiquetas `formatDate` como fuente de verdad del día: en esta SPA el splitter de `index.js` pinta bien `YYYY-MM-DD` y **rompe** timestamps ISO. El sesgo UTC de `laboratorio.js` solo aplica si `index.js` no llegó a cargar.
- No fiarse de que Cancelar suelte listeners de Firebase: el `on('value')` de `ticket_edits` del modal admin sigue hasta la X, otra apertura o F5.
- No tratar el primer resultado lab resaltado como “ya elegido” para Enter.
- No fiarse de `consultas[].medicoAtiene` ni de un match OR cédula/idPaciente en el índice incremental.
- No asumir que una fila de **Lista** abre el editor: no hay click handler; el chip tampoco entra en el NodeList estático `filterBtns`.
- No tratar la tarjeta de `visitas` como anónima: oculta cédula/factura/motivo consulta, no el nombre ni el ID paciente.
- No asumir que Eliminar / Terminar cierran su propio overlay: `closeModal` puede comerse `#adminUsersModal` primero.
- No tratar `todos` y el `else` de `renderTickets` como el mismo filtro: el `else` incluye terminados.
- No guardar `numFactura` / `idPaciente` como número en Firebase: `.trim()` / `.toLowerCase()` tiran.
- No fiarse de hover + Enter en la búsqueda lab: hay que flecha o click. Tampoco fiarse de Enter tras haber usado flecha y luego teclear más: el índice no se resetea.
- No esperar empty state de `#labSearchInput`: solo oculta tarjetas.
- No crear lab ya en `reportado*` esperando `fechaReportado*`: el alta no las sella.
- No asumir que `hideLoadingButton` deja el botón como estaba: el `<i>` no vuelve.
- No reutilizar el id `#labEstado` en hojas legacy: el alta lab ya lo tiene; `getElementById` gana el del alta.
- No tratar `window.labSheets` como cache de Firebase: este repo no lo llena.
- No pulsar el **nombre** del servicio lab para marcar realizado: abre el editor. El cuadrado del check sí corta el click.
- No esperar que una raza libre (o un alias) sobreviva al modal de edición: tiene que coincidir con `razasCaninas` / `razasFelinas` / `razasOtras`.
- No mezclar el fallback de búsqueda de sala (`espera`) con el de `child_*` (`todos`) cuando no hay chip activo.
- No fiarse del HTML de Ediciones para valores con `<` / `"`: `cambios` se pinta sin escape.
- No tratar Enter tras elegir un cliente lab como “enviar el alta”: el foco sigue en `#labClienteSearch` y puede pisar el form con otra fila oculta. Escape o click fuera + Tab.
- No esperar que las flechas editen texto en Crear Consulta: saltan de campo. Motivo no baja de línea.
- No fiarse de `#fechaHorario` al reentrar a Horario: siempre vuelve a hoy.
- No buscar un médico lab por nombre+apellido con espacio: el `<br>` del apellido rompe el `textContent`. Tampoco usar “pendiente”/“cliente” como si filtraran identidad.
- No sumar las 8 tarjetas de stats lab: `internos` se solapa con los cubos de estado.
- No igualar Ediciones “semana” con Estadísticas “semana”: uno es domingo→hoy local vs `ticket_edits.fecha` UTC; el otro es domingo–sábado con `Date` UTC sobre `fechaConsulta`. Lo mismo para “mes”/“año” (Ediciones corta en hoy).
- No asumir que `form.reset()` del alta lab limpia `currentSearchTerm` / `currentFilterCategory`.
- No tratar el modal `editLabTicket` como escapado: `"` en el nombre lo rompe igual que `editTicket`.
- No buscar Terminar / Eliminar en Ediciones: esos caminos no escriben `ticket_edits`.
- No tratar `settings.currentTicketId` ni `currentLabTicketId` como enteros si hubo import: `id + 1` concatena strings.
- No reaplicar `applyRoleBasedUI` con otro rol sin F5: las clases `body.*-role` se **acumulan**.
- No esperar que Lista resalte `ALTA`: `:contains()` no es CSS; `last-child` es Motivo.
- No fiarse de `.horario-table .urgencia-alta` ni de `.ticket-urgencia-alta`: el form no guarda `alta`.
- No poner `precio` no numérico en `SERVICIOS_LABORATORIO`: `toLocaleString()` tumba el catálogo.
- No marcar realizado en un lab ticket sin `firebaseKey`: el check miente hasta el próximo `value`.
- No buscar UI de print/edit/status lab (`.lab-btn-*`) ni estados `tomada`/`completado` en el form vivo.
- No tratar el primer click en una categoría ya visitada como “cerrar”: el botón de categoría perdió `.active`; hace falta un segundo click. El panel (`.nav-submenu.active`) no se cierra al elegir un hijo.
- No reinstalar Chart.js por `destroy is not a function` al primer pintado: `window.waitTimeChart` es el `<canvas>` hasta la primera `new Chart()`. Tampoco tratar un gráfico vacío al abrir Estadísticas como “sin datos”: nació en `display:none` (0×0) en el login.
- No leer `false` en Ediciones para un uncheck de `expediente` / `listoParaFacturar`: el log guarda `value || ''`.
- No asumir que “Generar respaldo” falla por Firebase si no baja el archivo: el `<a>` no está en el DOM.
- No buscar `renderLabSheetList` y `renderLabSheets` como la misma función: son dos identificadores, ambos ausentes.
- No esperar una cola de toasts: el segundo `showNotification` tapa al primero en el mismo `bottom/right`.
- No llamar `setDefaultFilterDate` / `showSectionById` / leer `isDataLoaded` como API viva: no tienen callers (el flag se escribe y nadie lo consulta).
- No esperar a `checkAuth` para cablear sala: Lista/search/`canViewSchedule` corren en el mismo tick. Un `userRole` vacío inyecta Lista; `applyRoleBasedUI` no la quita.
- No tratar el overlay “Conectando…” como Chart.js: es `#loadingOverlay`. `.button-loading` nace en esa inyección, no en `index.css`.
- No asumir que un Guardar/Terminar/Eliminar **exitoso** rehabilita el botón que tenía el spinner: consulta solo limpia en catch. Lab sí usa `finally`.
- No tratar el naranja del badge “Listo para facturar” como un cambio de datos: es CSS global tras el primer `editTicket`.
- No esperar una fila lab por mascota: el `Map` colapsa por cédula. `consultas[]` sí lista visitas, con `medicoAtiene` vacío.
- No leer `serviciosSeleccionados[].categoria` como campo de negocio editable: lo añade `getAllServices()` al persistir.
- No igualar `estado: rayosx` con `tipoServicio: rayosX`.
- No usar la columna `#` de Lista como puesto en cola ni como `id`.
- No esperar `formatPorCobrarDisplay` en Horario ni en el CSV.
- No enganchar `edicionesBtn`: la constante existe, el nodo no. Paginación: `paginaActualEdiciones` / `edicionesGlobales` / `elementosPorPagina`.
- No llamar `fixDuplicateTicketIds()` en datos reales: renumera `id` **global** (rompe el visual diario).
- No tratar un `checkAuth` rechazado como redirect a `home.html`: pinta “Sesión expirada” y **borra** `.main-container`. `PERMISSIONS is not defined` es otro camino (dentro del `then`).
- No sumar los % de “Detalles por Personal” esperando 100: doctor y técnico se cuentan aparte sobre el número de tickets. `Sin asignar` es `medicoAtiende` vacío.
- No buscar el 11.º servicio en el bar de espera: la tabla sí lo tiene; el canvas corta en 10. El pie puede pintar ese slice sin color.
- No tratar `rayosx` en la tabla de personal como un tipo distinto de `rayosX`: es `toLowerCase()` antes de `getNombreServicio`. El gráfico de espera sí traduce.
- No igualar Ediciones “mes”/“año” con Estadísticas: Ediciones corta en **hoy**.
- No asumir que Cliente `N/A` en Ediciones = ticket borrado: `id === idTicket` falla si los tipos no coinciden (string vs number).
- No leer un `0` en el CSV como “sin factura”: `(cell || '')` lo vacía.
- No esperar que un toast quede detrás del modal: z-index 1001 vs 1000.
- No enganchar `body.sidebar-hidden` para visitas: la clase va en `.main-container`.
- No leer la columna Hora del CSV / Horario como llegada: es cita (`horaConsulta`) o `horaCreacion`. `horaLlegada` está en sala/Lista.
- No buscar `tipoServicio` ni el `#` visual en el CSV / la tabla de Horario: no se exportan / no se pintan.
- No tratar “Este mes” de Estadísticas como el mes calendario local: en CR el día 1 queda fuera y el 1 del mes siguiente entra. Ediciones mes (strings) sí incluye el día 1.
- No “corregir” un promedio `0h 60m`: `formatMinutesToTime` no acarrea el redondeo a 60. La barra está en minutos crudos.
- No esperar que una cédula con letras (pasaporte) pase el alta lab: `/^\d{8,12}$/`. La consulta sí la guarda.
- No fiarse de `exportarDia` si hay un ticket del día sin `fechaConsulta` y con `fecha` inválida: lanza y no baja el CSV. Horario sí lo omite.

## Checklist de developer al completar el checkout

1. Recuperar los JS/HTML/CSS/imagen listados en el [README](../README.md), incluido `lab.js`, `debug-consentimientos.js` y los parches que definen `setupExamenRegaliaAndFirma` / `setupEditExamenRegaliaAndFirma` / `forceReloadClientesData` / `diagnoseLaboratorySearch`.
2. Confirmar que `firebase-config.js` no se commitea con secretos innecesarios en branches públicas; las reglas de RTDB deben impedir lecturas anónimas. Si se usa Ediciones, indexar `ticket_edits.fecha`.
3. Verificar en consola: `firebase.apps.length`, `window.database`, `typeof hasPermission`, `typeof PERMISSIONS`, `typeof SERVICIOS_LABORATORIO`, `typeof setupExamenRegaliaAndFirma`, `typeof setupEditExamenRegaliaAndFirma`, `typeof forceUpdateClientesData`, `typeof setupLabFacturaSyncForCreate`.
4. Probar un ciclo: login → crear consulta (espera) → click tarjeta → `#editEstado` a consultorio → guardar (comprobar `horaAtencion` y que el filtro de sala no salta a Terminados) → cambiar `#editHora` y guardar de nuevo (la cita **no** debe cambiar) → Terminar Consulta → crear lab desde el mismo cliente (fecha = `#labFechaFiltro`) → si el paciente no es perro, refrescar razas a mano → completar peso/sexo/teléfono a mano → marcar servicio con rol `laboratorio` → editar el ticket lab a `reportado` y comprobar que **no** aparecen `fechaReportado*`.
5. Confirmar que una búsqueda lab sin matches no tira `ReferenceError` en consola (empty state de `query`). Recargar clientes con `forceUpdateClientesData()`, no con el botón que llama `forceReloadClientesData`. Enter sin flecha abajo no debe elegir cliente.
6. Confirmar que buscar por cédula en sala de espera no encuentra nada (esperado) y que sí funciona en lab.
7. Tras editar una consulta, repetir la búsqueda lab del mismo cliente el mismo día; si desaparece, es el overwrite de `addClienteFromTicket`.
8. En Ver Lab, pulsar el texto de “Por reportar al cliente” y luego el padding del botón: solo el segundo debe filtrar.
9. Crear una consulta con `Dr. Gustavo Gonzalez` + `Tec. Jimena Urtecho`, abrir el modal y guardar sin tocar personal: médico y Jimena deben desaparecer (bugs actuales). Reelegir `Dr. Gustavo González` y Jimena (un espacio) los reescribe.
10. Abrir Estadísticas, elegir periodo “hoy” y esperar 300 ms: las tarjetas deben ser del día y los canvas del histórico completo. Crear o editar una consulta con Estadísticas abierta: los canvas se vuelven a pintar con todo el histórico. Luego `updateStatsGlobal()` en consola para realinear gráficos. Un ticket **terminado** debe contar espera+consulta, no solo cola. Cambiar el periodo a “Personalizado” **sin** fechas: números y canvas deben pasar a **todo** el histórico; “Aplicar filtros” debe avisar y no pintar hasta tener ambas.
11. Escribir ≥3 caracteres en `#labFactura` del **alta**: no debe haber sync ni toast de factura (función no enganchada). En el modal de edición, el listener sí se registra y pasa `randomId` (no `firebaseKey`).
12. Abrir un ticket lab, cambiar servicios, guardar, y leer el nodo: `serviciosSeleccionados` nuevo, `totalServicios` viejo. Cerrar y abrir Crear Ticket Lab: el catálogo debe salir precargado con esos servicios. Desmarcar/remarcár un servicio en el modal: `realizado` debe perderse.
13. Crear una consulta con estado inicial `terminado`: no debe haber `horaFinalizacion`. Abrir “Por Facturar” con un ticket en espera sin factura: debe aparecer.
14. `navigateToSection('edicionesSection', 'verTicketsBtn')` sin `cargarHistorialEdiciones()`: tabla vacía. Después de llamar la carga, deben salir filas.
15. Con rol ≠ admin, en consola `deleteLabTicket('<randomId>')`: el confirm aparece (no hay guardia JS). No confirmar en datos reales.
16. Crear una consulta con nombre `Test "Comillas"` y abrir el modal: el formulario debe romperse (comilla en `value`). F5 y borrar el nodo de prueba.
17. En Ver Lab, el primer resultado de búsqueda (≥2 chars) debe verse marcado; Enter no lo elige hasta flecha abajo. `formatDate` de una consulta **con** `fechaConsulta` debe ser `DD/MM/YYYY`; una sin `fechaConsulta` (solo ISO) debe verse garbled en el historial del dropdown.
18. Abrir edición de consulta (admin), pulsar Cancelar, y en consola inspeccionar listeners de `ticket_edits`: el `on('value')` sigue. Abrir otro modal y pulsar la X: debe hacer `off`.
19. Click rápido en dos tarjetas de consulta (menos de 300 ms): pueden quedar dos `.edit-modal`; Cancelar una vez puede no cerrar el de arriba.
20. Antes de abrir un ticket, `document.getElementById('adminUsersModal')` debe existir. Tras `editTicket` (consulta) y 300 ms, debe ser `null`. Tras `editLabTicket`, el nodo **sigue** hasta el primer Cancelar; ese Cancelar lo borra y deja el editor lab. `#adminUsersBtn` sigue `display:none` para admin.
21. Inyectar Lista, pulsar Lista y luego Espera: ambos chips `active`. Click en una fila de Lista no abre el modal; click en una tarjeta de Espera sí.
22. Editar `#editFecha` a otro día, guardar: el ticket desaparece de la cola de hoy y aparece en Horario/sala de esa fecha.
23. En Crear Lab, poner `#labFechaFiltro` = hoy y `#labFecha` = mañana, elegir cliente y enviar: `lab_tickets.fecha` es mañana; la búsqueda usó consultas de hoy.
24. `backupData()` de madrugada en CR: el filename puede llevar el `YYYY-MM-DD` UTC del día anterior.
25. Crear una consulta: el botón **Agregar Consulta** debe perder el icono (no el texto). Igual **Crear Ticket de Laboratorio**.
26. Sin haber abierto un ticket ( `#adminUsersModal` aún en el DOM), pulsar Terminar Consulta y Cancelar: el confirm debe seguir; el de usuarios desaparece. Confirmar Eliminar desde sala tras haber visitado Horario: el spinner puede caer en una fila de Horario (icono de basura desaparece).
27. En Firebase, poner `numFactura: 12345` (número) en un ticket del día y abrir Por Facturar: la cola debe quedar vacía (TypeError en consola). Corregir a string.
28. Alta lab con estado `reportado_cliente`: el nodo no debe tener `fechaReportadoCliente`; la tarjeta no muestra “Reportado: …”.
29. En Ver Lab, escribir un search que no coincida: área vacía, sin “No hay tickets…”. Borrar el input no relanza solo; cambiar de chip sí muestra todo.
30. Resultados de cliente lab: hover la tercera fila y pulsar Enter (sin flechas): no debe elegir esa fila (`selectedIndex === -1`).
31. Click en el texto de “Por reportar al cliente”, editar un ticket y Guardar: la lista debe pasar a **todos** (`data-filter` nulo).
32. Sesión `recepcion` (sin tilde): `#hora` y `#editHora` hidden. `sessionStorage.userRole = 'recepción'` (con tilde) + recargar el form las muestra.
33. Búsqueda lab: flecha abajo dos veces, teclear otro carácter, Enter: no debe elegir el primero (índice viejo). Escape y volver a buscar sí deja índice −1.
34. Editar un ticket lab cuya `raza` no está en `razasCaninas`/`razasFelinas`/`razasOtras` (p. ej. `Labrador`): Guardar debe fallar “Raza es requerido” hasta elegir una opción de la lista.
35. Rol `admin` en Ver Lab: click en el **nombre** de un servicio debe abrir el editor y el check puede verse marcado; el nodo no debe cambiar. Click en el cuadrado: error “Solo los usuarios de laboratorio…”, sin persistir. Rol `laboratorio`: click en el cuadrado persiste; click en el nombre persiste **y** abre el modal.
36. Quitar `.active` de todos los chips de sala, escribir en `#ticketSearchInput`: debe pintar `espera`. Un `child_added` en esa ventana pinta `todos`.
37. Si se invocara `openLabSheetModal`, el nodo `lab_sheets/{id}` debe quedar con el `estado` de `#labTicketForm #labEstado` (alta), no con `en proceso` / `pendiente reportar`. `window.labSheets` sigue `undefined`.
38. En Ediciones, un `ticket_edits.cambios.motivo.despues` con `<b>x</b>` se debe renderizar como HTML (negrita), no como texto.
39. Búsqueda lab: flecha abajo (índice 0), click en ese cliente, Enter otra vez **sin** Escape: el form debe pasar al **siguiente** ítem de la lista oculta (o al mismo si el índice era 0). Escape antes de Enter no pisa. Un `child_added` de consulta con el input en `Nombre - mascota` debe **reabrir** el dropdown.
40. En `#nombre` de Crear Consulta, flecha derecha **no** mueve el caret (salta a cédula). En `#motivo`, flecha abajo **no** baja de línea. En `#labNombre` las flechas sí editan (no hay hijack).
41. Horario: elegir ayer, ir a Estadísticas, volver a Horario: `#fechaHorario` debe ser **hoy** y la tabla de hoy. `exportarDia()` en esa ventana descarga hoy, no ayer.
42. Ver Lab: buscar `gustavo gonzalez` (con espacio) no debe recortar al ticket de Gustavo; `gonzalez` sí. Buscar `pendiente` debe dejar visibles todos los que pintan ese label.
43. Un ticket lab `departamento: internos` + `estado: pendiente` debe incrementar **Pendientes** e **Internos**; la suma de las 8 tarjetas > `#totalLabTickets`.
44. Ediciones periodo “semana” un domingo: fin = hoy (ese domingo), no sábado siguiente. Stats “semana” el mismo día incluye hasta sábado (con sesgo UTC en `fechaConsulta`).
45. Alta lab: buscar un servicio, crear el ticket, volver a Crear Lab, cambiar categoría: el catálogo debe recortarse con el término **viejo** aunque `#servicesSearch` esté vacío. `currentSearchTerm = ''` lo deshace.
46. Crear un ticket lab con nombre `Test "Comillas"` y abrir el modal: el formulario de edición lab debe romperse igual que el de consulta.
47. Rol no-admin con `canCreateTickets === false`: `#crearTicketBtn` hidden, pero tras login debe verse `#ticketForm`. Submit (si las reglas RTDB lo permiten) debe crear el ticket. `#porCobrar` del alta se persiste aunque `canEditTickets` sea false.
48. Click en Espera/Todos/Consultorio: consola `TypeError` sobre `labResultsContainer`; la cola **sí** cambia.
49. Ticket del día **sin** `fechaConsulta` (solo `fecha` ISO de hoy UTC): no sale en Ver Consultas; **sí** entra en Estadísticas “Hoy”.
50. Ticket en `rayosx` sin `horaAtencion` → Terminar Consulta: el nodo debe tener `horaAtencion === horaFinalizacion`. El punto del gráfico de espera de ese ticket ≈ 0.
51. `body.visitas-role`: `#dateFilterContainer` no visible aunque `hasPermission('canViewSchedule')`. El día filtrado sigue siendo el de carga (hoy).
52. Ediciones periodo “Todo”: filas de `2000-01-01` a `2100-12-31`. `#filtroPeriodoGlobal` no tiene esa option.
53. Crear Lab: el dropdown de clientes no debe pintar por encima del form (queda recortado). `data-cliente` de una fila debe incluir `consultas` (no un stub de 8). Hover la 3.ª fila tras flecha abajo (índice 0) y Enter: elige la del teclado, no la del mouse.
54. Editar un ticket lab, vaciar `#editLabPeso` / `#editLabCorreo` / `#editLabTelefono` y Guardar: debe persistir (el alta con esos inputs vacíos no envía).
55. Log de `ticket_edits` sin `randomId` (borrar el campo a mano): Ediciones lo lista; el historial del modal de esa consulta dice “No hay ediciones”.
56. Inspeccionar el botón Terminar de una tarjeta: clase `btn-terminar`, no `btn-terminar-consulta-grande`. Las reglas CSS de `consulta_externa-role` sobre esa segunda clase no aplican.
57. Terminar Consulta y Eliminar un ticket: `ticket_edits` **no** debe ganar filas. El mismo ticket editado con Guardar sí.
58. Recargar con red lenta: la sala puede pintar N veces (una por `child_added`) y luego quedarse estable. No deben quedar tickets duplicados.
59. `applyRoleBasedUI('admin')` en una sesión que ya era `visitas`: `document.body.className` debe listar **ambos** `visitas-role` y `admin-role`; `#dateFilterContainer` sigue oculto.
60. En Firebase, poner `id: "9"` (string) en un `lab_tickets` y recargar: el próximo alta puede nacer como `Lab #91` (concatenación). Restaurar número.
61. Chip Lista: la columna Motivo va en **negrita**; Urgencia `EMERGENCIA` no se pinta roja. No hay regla `:contains`.
62. Horario: un ticket `urgencia: emergencia` **no** debe llevar el fondo rojo de `.urgencia-alta`.
63. Quitar `precio` de un ítem de `SERVICIOS_LABORATORIO` y abrir Crear Lab: el grid de servicios debe quedar en blanco (TypeError en consola).
64. `toggleServiceStatus` sobre un objeto en `labTickets` sin `firebaseKey`: el check cambia en pantalla; el nodo en Firebase no. Un `value` posterior lo revierte.
65. Un `lab_tickets.estado = 'completado'` (legacy): la tarjeta **sí** lleva el verde de `.lab-ticket-status.completado`; el label sale crudo; el chip Pendiente no lo lista. El form no permite crearlos. `#adminModal` / `#editModal` / `#statusModal` siguen en el DOM con `.hidden` y **cero** callers.
66. Abrir Consultas → Ver Consultas: el chevron de la categoría apunta hacia abajo y el submenú **sigue** abierto. Un click en “Consultas” no lo cierra; el segundo sí. Lo mismo al entrar a lab (`showLabSection`).
67. Recién autenticado, **sin** abrir Estadísticas: `window.waitTimeChart` debe ser el `<canvas>` o ya un `Chart` (el arranque llama `updateStatsGlobal()`). El primer `destroy` en consola es `is not a function`. Abrir Estadísticas con la ventana estrecha: los canvas pueden nacer vacíos; agrandar la ventana o esperar ~200 ms (entonces se pintan **todos** los tickets).
68. Editar una consulta, desmarcar “Paciente ingresado al expediente” y Guardar: Firebase debe tener `expediente: false`; Ediciones debe mostrar `true →` (vacío), no `false`.
69. “Generar respaldo”: si no hay descarga, el `<a>` no está en `document.body`. Exportar día sí debe bajar un CSV.
70. Guardar + marcar “Listo para facturar” seguido: un solo toast visible (el segundo tapa al primero); a los 3 s desaparece.
71. `typeof renderLabSheets` y `typeof renderLabSheetList` deben ser `'undefined'`. `typeof setDefaultFilterDate` / `showSectionById` son `'function'` sin callers. `isDataLoaded === true` tras el load y nadie lo lee.
72. Recién en `index.html` (antes de que `checkAuth` resuelva): si `sessionStorage.userRole` está vacío, el chip Lista **ya** está en el DOM. Un login `visitas` posterior **no** lo quita.
73. Durante `loadTickets` debe verse `#loadingOverlay` “Conectando…”. Tras éxito, `document.getElementById('loadingOverlay')` es `null` y existe `#loading-styles` (incluye `.button-loading`).
74. Abrir un ticket con `listoParaFacturar: true`: el badge de **otras** tarjetas pasa a naranja sin pulso. F5 restaura verde.
75. Sin haber borrado `#adminUsersModal`, Guardar un ticket (éxito): `document.querySelector('#adminUsersModal .btn-save').disabled` debe seguir `true`. Lab Guardar (éxito) debe rehabilitarlo (`finally`).
76. Dos consultas el mismo día, misma cédula, mascotas distintas: la búsqueda lab (≥2 chars, `#labFechaFiltro` = ese día) muestra **una** fila; `'nombre mascota'` es la del último ticket del snapshot. `JSON.parse(data-cliente).consultas.length` ≥ 2.
77. Alta lab: el nodo `lab_tickets` debe traer `serviciosSeleccionados[0].categoria` y `.categoriaTitulo` (no solo `id`/`nombre`/`precio`).
78. Alta consulta: `estado === 'rayosx'` y `tipoServicio === 'rayosX'` pueden coexistir; filtrar sala por `rayosX` (mayúscula) no debe devolver ese ticket.
79. Chip Lista: la primera columna recorre 1…N en el orden del array; “N° Ticket” puede ir 5, 2, 9. No hay sort por `horaLlegada`.
80. Horario: un ticket con dos entradas de Por cobrar (`---` en el texto) se ve como un bloque en la celda; la tarjeta de sala muestra el historial formateado.
81. `typeof edicionesBtn` en consola no aplica (es `const` de módulo: `null`). `typeof fixDuplicateTicketIds === 'function'`. `elementosPorPagina === 25`.
82. `cargarHistorialEdiciones()` en página 3 con un recorte que sigue teniendo ≥3 páginas: se queda en 3. Cambiar el `<select>` de periodo debe volver a 1.
83. Forzar `checkAuth` a reject (p. ej. mock): `.main-container` debe pasar a “Sesión expirada”; `document.querySelector('.sidebar')` es `null`. Un `checkAuth` que resuelve `null` redirige a `home.html` **sin** ese markup.
84. Diez consultas del día con doctor+técnico: “Detalles por Personal” puede mostrar ~100 % en cada uno; el pie de servicios ~100 % en total. Un ticket sin `medicoAtiende` suma en `Sin asignar`.
85. Once `tipoServicio` distintos con tiempos de espera: la tabla `#waitTimeStatsBody` tiene 11 filas; el bar chart 10 barras. El 11.º slice del pie puede no tener color.
86. Ticket `tipoServicio: 'rayosX'`: el gráfico de espera etiqueta “Rayos X”; la tabla de personal/el pie muestran `rayosx`.
87. Ediciones periodo “mes” el día 10: no deben salir edits con `fecha` del 11–31 de ese mes. Stats “mes” el mismo día sí incluye hasta el último día (con sesgo UTC).
88. En Firebase, `tickets/{key}.id = "3"` (string) y un `ticket_edits` con `idTicket: 3`: Ediciones pinta Cliente/Mascota `N/A`.
89. Exportar un ticket con `numFactura: 0` (número): la columna Factura del CSV sale `""`.
90. Abrir `editTicket` y disparar `showNotification('x','success')`: el toast se ve **encima** del overlay (z-index 1001 > 1000). `getComputedStyle(document.querySelector('.edit-modal')).zIndex === '1000'`.
91. Horario a 480px de ancho: columnas Tipo y Estado no visibles; el CSV del mismo día sí las trae.
92. Visitas: pulsar `#menuToggleBtn` pone `sidebar-hidden` en `.main-container`, **no** en `body`. `document.body.classList.contains('sidebar-hidden')` es false.
93. Ticket con cita 10:00 y `horaLlegada` 14:05: CSV “Hora” y primera columna de Horario = `10:00`. Lista muestra 14:05. El CSV no tiene columna `tipoServicio`.
94. Horario: no hay columna de `id` visual ni cédula. Lista “N° Ticket” sí.
95. Stats periodo “mes” el 15: un ticket con `fechaConsulta` = día 1 de este mes **no** debe entrar; uno con día 1 del mes **siguiente** sí. Ediciones “mes” el mismo día **sí** lista edits del día 1 (si `fecha` ≤ hoy).
96. Forzar un promedio de espera 59.6: `#waitTimeStatsBody` / tooltip → `0h 60m`; `chart.data.datasets[0].data[i]` ≈ 59.6.
97. Alta consulta con cédula `AB123456` → búsqueda lab la encuentra; submit lab debe fallar “Formato de cédula inválido”.
98. `exportarDia` con un ticket del día **sin** `fechaConsulta` y `fecha: 'no-es-fecha'`: no hay descarga (throw). `mostrarHorario` no tira.
