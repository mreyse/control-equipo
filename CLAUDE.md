# Agenda Colaboración (repo control-equipo) · Servicios de Colaboración

Página web para controlar **horarios rotativos, guardias, vacaciones/ausencias, festivos y solicitudes** del equipo de Servicios de Colaboración. Propietario: el dueño de la cuenta de GitHub `mreyse`.

> ⚠️ Este repositorio es **público**: no agregar nombres, correos, teléfonos personales, datos de salud ni ningún dato del equipo. Esa información vive solo en Firebase.

- **URL pública:** https://mreyse.github.io/control-equipo/
- **Código:** un solo archivo `index.html` (HTML + CSS + JS, sin build). Publicar = hacer commit y push a `main`; GitHub Pages lo sirve en 1–5 min.
- **Datos:** Firebase Realtime Database (proyecto `control-equipo-e46f2`, plan gratuito Spark). El código **no** contiene datos del equipo; todo se carga de Firebase al iniciar sesión.
- **Idioma:** toda la interfaz y la comunicación con el usuario en **español (México)**.

## Arquitectura

| Pieza | Detalle |
|---|---|
| Autenticación | Firebase Auth, correo/contraseña. Registro libre desactivado; los usuarios los crea el propietario en la consola. |
| Base de datos | `/controlEquipo` (todo el estado de la app en un objeto), `/editors/{uid}` (administradores), `/requests/{pushId}` (solicitudes de usuarios), `/overtime/{pushId}` (horas extras). |
| SDK | firebase compat 10.14.1 desde gstatic (app, auth, database). |
| Caché local | `localStorage` clave `controlEquipo.v2` (solo caché; la fuente de verdad es Firebase). |
| Migraciones | Banderas `S.mig3`, `S.mig4`, `S.mig5` en los datos; se aplican cuando entra un editor. |

### Roles
- **👑 Propietario:** UID `OjirKqjwMNX1xhXs6o3Ww23WsBH2` (constante `EDITOR_UID`). Único que agrega/quita administradores (Ajustes → Administradores).
- **✏️ Administrador:** UID presente en `/editors`. Edita todo y aprueba solicitudes.
- **👁 Solo lectura:** cualquier otro usuario autenticado. No ve alertas/conflictos, ni "Guardias por persona", ni saldos ajenos, ni Reglas/Datos en Ajustes. Puede enviar solicitudes.
- **Vinculación usuario ↔ integrante:** por **correo** (campo Correo de la ficha en Equipo = correo de Firebase Auth). Función `myMember()`.

### Reglas de Firebase vigentes
Ver `database.rules.json`. Resumen: lectura para cualquier autenticado; `/controlEquipo` solo propietario y editores; `/editors` solo propietario; `/requests` crear a su nombre, modificar solo creador o compañero destino (`targetEmail`), nadie puede marcar `Aprobada` salvo editores, no se puede borrar. `/overtime`: editores leen/escriben todo; cada usuario solo lee (consulta `orderByChild('email').equalTo(su correo)`, `.indexOn: email`) y crea/edita/borra sus registros (`email` = `auth.token.email`, en minúsculas).

## Modelo de datos (`S`)
- `members[]`: `{id,name,group('Colaboración'|'MM'|'Desarrollo'),role,email,phone,color,vacDays,oncall,shifts,fixed:{start,end,days[]}|null}`
- `rotation`: `{anchor:'2026-11-09', order[memberIds], positions[{name,days[7]}], overrides{'mid|YYYY-MM-DD':{shift,note}}, breaks[{memberId,start,end,returnPos,reason}], hours{turno:{start,end}}}`
- `oncall[]` (guardias): `{id,memberId,team('Colaboración'|'MM'),type,start,end,notes}` — semanas lunes a domingo.
- `vacations[]`: `{id,memberId,type,start,end,tStart?,tEnd?,status,requestedAt,notes,fromRequest?}`
- `holidays[]`: festivos de empresa `{date,name}` o desactivación de un oficial `{date,off:true}`.
- `settings`: `{maxOff, defaultDays:18, guardPhones:{Colaboración,MM}, mail:{enabled,fromName,replyTo}}`
- `notices[]` (avisos): `{id,icon,text(**negritas**),date?,dateEnd?,tStart?,tEnd?,from?,to?,createdAt}` — se muestran en Resumen y en el correo semanal.
- `delegates[]`: `{id,memberId,start,end,notes}` — delegado del área por fechas (vista **Delegados**, solo administradores: delegado hoy, calendario solo con las semanas que tienen vacaciones del predeterminado o delegado asignado (💂 = delegado; colores: gris = uno de los delegados de vacaciones, naranja = los dos fuera, rojo suave = festivo; solo días hábiles requieren delegado; clic en un día para asignar), vigentes/próximas e historial; aviso si se traslapan). `settings.defaultDelegate` = delegado predeterminado cuando no hay asignación (se elige en la vista, no en código). Al aprobar/registrar una ausencia del predeterminado se abre la ventana para asignar delegado en esas fechas (`checkDelegateGap`). **Delegado efectivo** (`effDelegate`): asignado no ausente → 1° predeterminado (`settings.defaultDelegate`) no ausente → 2° secundario (`settings.secondDelegate`, `secDel()`) no ausente → nadie = «día sin delegado» (`isGapDay`, `gapRanges`, solo días hábiles); aplica también si el delegado asignado está ausente. La vista lista los días sin delegado disponible; el Resumen (admins) muestra un aviso y al entrar se abre la ventana una vez por sesión (`maybePromptDelegate`).
- `members[].mail` (bool): recibe el correo semanal (apagado por defecto; el propietario decide a quién).
- `/overtime/{id}`: `{uid,email(minúsculas),memberId,name,report,date,start,end,hours,notes,uses:[{hours,date}],createdAt}` — Horas extras: total por hora inicio/fin (cruza medianoche); **lo trabajado entre 00:00 y 06:00 cuenta ×3** (`otCalc` → real, night, total; `otH(o)` recalcula desde inicio/fin), «🔁 Cambiar» registra horas usadas y fecha; los botones de usuario (+ Registrar horas, Cambiar, Editar) llevan la clase `.ro-ok` para que la regla CSS `body.ro button[onclick*="Form("]` no los oculte a usuarios de solo lectura (cualquier botón nuevo que deban usar los de solo lectura y llame a `*Form(` necesita `.ro-ok`); estados Disponible / Parcial / Cambiada. Admin: filtro por persona, «Saldo por persona», CSV.
- `/requests`: `kind` = `vac` | `swap` (turno) | `gswap` (guardia); estados: `Pendiente`, `Esperando compañero`, `Por aprobar`, `Aprobada`, `Rechazada`, `Cancelada`.

## Reglas de negocio
- **Rotación semanal (Colaboración, 9 roles):** Mañana, Mutante, Tarde, Oficina 1–6. Cada semana todos bajan una posición; el último pasa a Mañana. El orden de referencia (`rotation.anchor` + `rotation.order`) está en Firebase.
- **Patrón por rol (Lun–Dom):** Mañana L–V; Mutante descansa lunes, Mar–Vie Mutante, sábado Oficina; Tarde: Lun y Mar Oficina, Mié–Vie Tarde; Oficina 1: Lun y Mar Tarde, resto Oficina; Oficina 2–6: L–V Oficina.
- **Horarios:** Mañana 08:00–18:00 · Mutante 10:00–20:00 · Tarde 14:00–22:30 · Oficina 09:00–19:00 · Home office 09:00–19:00. **Todos incluyen 1:30 h de comida**; "Hrs" muestra horas efectivas.
- **MM** (3 integrantes): horario fijo 08:30–18:30 L–V; su propia rotación de guardia.
- Hay integrantes que solo participan en guardias (sin horarios) y uno de Desarrollo sin horarios ni guardias; se controla con `oncall`, `shifts` y `group`.
- **Pausas en la rotación** (`rotation.breaks`): la persona sale del rol durante la pausa, los demás siguen rotando y regresa en el rol indicado (`returnPos`).
- **Rotación de guardias Colaboración:** tantas semanas como integrantes con guardia (vista Guardias = 1 vuelta completa desde la semana actual). MM se adapta a esas mismas semanas.
- **Teléfonos de guardia:** editables en Ajustes (`settings.guardPhones`).
- **Vacaciones:** 18 días hábiles por año; festivos no cuentan. Tipo "Horas extras a cambiar" registra día + horas y no cuenta como ausencia.
- **Festivos:** LFT art. 74 calculados por año + festivos de empresa en Ajustes. En Horarios se muestran como "🎉 Festivo" salvo cambio manual.
- **"Sin cubrir"** solo se marca cuando el rol debería existir ese día (`expectedShift`).

## Correo semanal (viernes 16:00, hora de Monterrey)
- Lo envía **Google Apps Script** desde una **cuenta de Gmail dedicada** (miembro del proyecto de Firebase con rol Visor) que lee Firebase por REST con su token OAuth.
- Código en `mail/Code.gs` + `mail/appsscript.json`. **`mail/Code.gs` se genera** con `python3 tools/build_mail.py`, que copia de `index.html` el motor de horarios y `buildWeeklyEmail()`. Si cambias algo de horarios, guardias o del correo en `index.html`, **regenera `mail/Code.gs`** y avisa al usuario que debe volver a pegarlo en Apps Script.
- Solo se envía a integrantes con `mail === true` y correo registrado. Se activa/pausa en Ajustes → Correo semanal (`settings.mail.enabled`). Ajustes tiene vista previa por persona.
- Funciones de Apps Script: `probar()` (copias a la cuenta del bot), `enviarResumenSemanal()`, `instalarDisparador()`, `quitarDisparador()`.

## Preferencias de diseño del usuario (ya aplicadas)
- Calendario: vista predeterminada **Semana** (también Día y Mes). Turnos sin relleno; **ausencias aprobadas sombreadas en gris claro único** (`tint()` = #eef0f3) + línea de color a la izquierda; pendientes en blanco con línea punteada. Guardia + vacaciones de la misma persona en **una sola línea** (🚨🌴).
- Resumen: tarjetas en orden **De guardia hoy · Ausentes hoy · Integrantes (solo lectura: «Lo que sigue para ti», semanas para su guardia y para Mañana/Mutante/Tarde) · Solicitudes pendientes**; luego Turnos de hoy (3 columnas: Turnos / Oficina / Horario fijo) a la izquierda y Próximas guardias (línea de tiempo) a la derecha; después Ausencias próximas (Avisos van antes que Próximo día festivo, arriba de Turnos de hoy); luego Pendientes/Mis solicitudes y Saldo; Conflictos al final (solo editores).
- **Acomodo del Resumen por persona:** `settings.dashLayout = {memberId: 'turnos'}` (Ajustes → Acomodo del Resumen). `general` = Avisos y festivo arriba; `turnos` = Turnos de hoy + Próximas guardias, luego Ausencias próximas, después Avisos y festivo. Se aplica según `myMember()` (también en Vista usuario).
- Menú lateral en orden: Resumen · Horarios · Vacaciones/Ausencias · Vacaciones decembrinas · Guardias · Horas extras · Calendario · Equipo · Delegados (solo editores) · Vista usuario (solo editores) · Ajustes.
- **Simulador de intercambio** (ventana flotante, no es vista del menú): botón azul fijo abajo a la derecha «🔀 Simular intercambio» (`#simFab`, visible con `body.simon` si `simCanUse()`: integrantes en la rotación y administradores; en móvil solo ícono, arriba de la barra inferior). Abre `simOpen()`/`simDraw()` en `openModal(html, true)` (`.modal.wide`). Modo **Semana** (Lun–Sáb, casillas por día para elegir cuáles intercambiar el mismo día; tachado = antes, azul = después; Hrs antes → después; no intercambia si alguien está ausente, es festivo o es el mismo turno) y modo **Día** (mi día + día del compañero, misma lógica que `reqSwap`). Administradores pueden elegir a cualquier integrante. **No guarda nada**; si el usuario es quien simula y el compañero tiene correo, «Enviar solicitud(es)» crea una solicitud `kind:'swap'` por cada día que cambia (`simSend`). En Vista usuario solo se mira.
- **Vista usuario:** el editor elige a una persona y ve toda la página como ella (`ui.asMember`, fuerza solo lectura; acciones de solicitudes bloqueadas). Banner amarillo para cambiar de persona o salir.
- Festivos en Resumen: los que faltan del mes en curso; si no hay, el próximo. Cada uno con emoji temático (`holidayEmoji`).
- Horarios: diseño minimalista (sin encabezados oscuros ni cuadrícula; columna Rol en gris; etiquetas suaves solo para Mañana/Mutante/Tarde/Home office; 🚨 = guardia; ✎ = cambio manual; 🏢 Presencial = días que el rol debe acudir a la oficina (`positions[].onsite`, Oficina 1 y 3 los viernes); columnas Rol · Ingeniero; tablas tituladas «Horario Colaboración» (rotación), «MM» y una tercera sin título (horario fijo excepto MM), en ese orden).
- **Cambio manual con «Quién cubre»** (`overrides[k].cover` / `coverFor`): entre semana intercambia turnos el mismo día; en **sábado** (turno único) intercambia sábado por sábado: quien cubre trabaja este sábado y la persona cubre el próximo sábado de quien cubre (`isSatSwap`, `nextWorkSaturday`).
- **Vacaciones decembrinas** (`xmas()`, `ui.xmY`, `ui.xmGroup`, `ui.xmMember`, `ui.xmQ`; filtros: buscador por nombre sin acentos, grupo, integrante y «Limpiar»; los totales se recalculan con los filtrados): **cuadrícula** 1 dic – 15 ene del año siguiente, **solo lunes a viernes** (sin sábados ni domingos; una barra gris vertical `.wk` marca el fin de semana entre viernes y lunes), una fila por integrante (Colaboración, MM, Desarrollo) con columna Grupo; casillas **Ausencia** (solo aprobadas; rosa neutro #f8caca, `.aus`) / festivo (verde navideño #cde7d3, encabezado en verde #1e7b45); **no se muestran pendientes**; columna «Días» = días hábiles aprobados en el periodo; totales por día: Ausentes (ámbar = `maxOff`, rojo = más), por grupo, Disponibles (**en festivos no se muestran números**); **sin tarjetas de indicadores arriba** (máximo de ausentes, días sobre el máximo, sin vacaciones: el usuario las retiró). Editores: clic en casilla vacía = nueva ausencia, en una ausencia = editar (`vacForm(id, pre)`); ✕ junto al nombre quita del tablero (`settings.xmasHidden`), «Fuera del tablero» ↩ lo regresa; los ocultos no cuentan en totales. **Turnos de días navideños** (`S.holCover = {'YYYY-MM-DD':[colabD, colabT, mmD, mmT]}` — 2 de Colaboración + 2 de MM, Colaboración: D = Turno 8 a 2, T = Turno 2 a 8; MM: D = Turno 8:30 a 1:30, T = Turno 1:30 a 6:30 (`COVER_SHIFTS`, `COVER_SHIFTS_MM`, `coverShiftsOf(gi)`, `coverShift(gi,k)`); `COVER_GROUPS`, `COVER_N = 4`, `coverGi(m)`; días = 24 y 31 dic + festivos 25 dic y 1 ene, `isCoverDay`, `coverLabel`, `coverEmoji`): la casilla de quien cubre se pinta en **amarillo suave** #fdeaa7 (`.cvr`; el tartán se descartó) con un círculo **D** (día, Turno 8 a 2: blanco con letra naranja oscuro) o **T** (tarde, Turno 2 a 8: azul marino con letra blanca) — `COVER_LETTER`, clases `.sh0/.sh1`; tooltip con su turno; editores: clic en el número del día en el encabezado = ventana con «Turno 8 a 2» y «Turno 2 a 8» para Colaboración y para MM (cada selector solo lista a su grupo) (`holCoverForm`, `saveHolCover`); clic en la casilla = asigna al primer turno libre de su grupo o quita (`toggleHolCover`); **arriba de la cuadrícula** (dentro del panel), una tarjeta por día con los turnos de Colaboración y de MM; la leyenda y las indicaciones van **debajo** de la cuadrícula. **Deben ser 4 en turno** esos 4 días (2 Colaboración + 2 MM): en el pie, la fila Disponibles muestra «4/4» (verde) o menos (rojo) — `covN(d)`; esos días no muestran Ausentes ni cuentan para máximo/días sobre el máximo; la tarjeta del día se marca en rojo con «⚠ sin asignar» y «falta N» si no hay 2. Los nombres se asignan en la app (Firebase), nunca en el código. **El usuario probó y descartó** otros diseños (Gantt con barras, colores invertidos, tarjetas por día, patchwork navideño en ausencias, ausencias en tartán): mantener esta cuadrícula salvo que pida cambios puntuales.
- **Vacaciones/Ausencias, vista de usuario (solo lectura):** no se muestra la tabla general de ausencias del equipo (Integrante/Tipo/Fechas/Duración/Estado/Solicitada); solo «Mis solicitudes» y «Ausentes la próxima semana». La tabla y el historial quedan para editores.
- **Ausentes la próxima semana** (`nextWeekAbsentPanel(weeks)`): en Vacaciones (usuarios: debajo de Mis solicitudes; editores: arriba de Solicitudes del equipo) y en Resumen (semana 1 y 2, en lugar de «Ausencias próximas»). Incluye el descanso del lunes del Mutante; ausencias de más de 30 días al final con «fuera hasta». Casillas Lu–Vi: días que **sí está** en **azul** sólido (#2563eb); días **fuera** (vacaciones/ausencia o descanso del Mutante) en **rojo claro con borde punteado rojo**; festivo en amarillo.
- Vista móvil: barra de navegación inferior solo con íconos (sin nombres) y calendario en lista.

## Flujo de trabajo para cambios
1. Editar `index.html`.
2. Verificar sintaxis JS y probar en navegador headless (Firebase no carga en el sandbox; simular datos con `hydrate()`).
3. Commit en `main` y push. Avisar al usuario que recargue con **Ctrl + F5** en 1–5 min.
4. Si el cambio modifica datos ya guardados (horarios, roles, etc.), agregar una migración con bandera `S.migN` que se aplique al entrar un editor.
5. Si cambian permisos, entregar al usuario el JSON completo de reglas para pegar en Firebase → Realtime Database → Reglas, y actualizar `database.rules.json`.
