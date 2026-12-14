# Diario de cambios

Registro cronológico de los cambios relevantes hechos en el proyecto (qué se cambió y por qué). Se añade una entrada nueva arriba del todo cada vez que se hace un cambio significativo.

---

## 2026-12-14

- **Importar un log de Metronia ya no avisa por la revisión de bolas.** Viene con Gregal 1.0.26 (librería compartida `Gregal.Protocolo`): Metronia hace la revisión de bolas como una partida, las 90 bolas seguidas sin número de partida y cerrada con `*F#`. Ahora se reconoce como revisión y se descarta sin avisos; antes daba dos avisos por revisión (log de Terrassa del 2026-12-11). Las partidas importadas son las mismas.

## 2026-12-02

- **La versión se ve en el título de la ventana principal** ("Bingo Histórico - Editor 1.6.10"), para saber de un vistazo, o por teléfono con la sala, qué versión está instalada. Sale del propio ensamblado, así que no hay que tocarla a mano en cada versión.

## 2026-11-19

Revisión de código (fallos y código muerto). Arreglos del panel principal:

- **Guardar ya no cambia la hora de inicio (`FECHA`) de una partida existente.** Antes el `UPDATE OR INSERT` la ponía a la hora de la edición, también al guardar en lote. Ahora una partida existente se actualiza sin tocar `FECHA` y solo la nueva se crea con la hora actual (`GuardarUnaAsync`). Probado sobre una copia de `AAMSLOG.FDB`.
- **"Guardar lote" pide confirmación** y dice cuántas partidas se crean y cuántas existentes se sobrescriben (precio, vendidos, línea y bingo a 0). Al cargar un día el rango se pone solo de la primera a la última partida, así que un clic sobrescribía la sesión entera. Las sobrescritas quedan en el log de operaciones.
- **Guardar con el número de otra partida que ya existe pregunta antes de sobrescribirla.** Además, se guarda una copia: si falla, la rejilla no enseña valores que no están en la BD.
- **Al cambiar de día se olvida la partida seleccionada.** En un día sin partidas seguía seleccionada la del día anterior, y Eliminar o Guardar actuaban sobre ella.
- **Precio, línea y bingo con 2 decimales.** Antes un 12,50 se veía como 13 y, si se tocaba el campo, se guardaba redondeado.
- **"Buscar faltante" con un hueco de una sola partida** daba un error falso de base de datos.
- **Lote (guardar y eliminar)**: la fecha y la sala se fijan antes de consultar la BD, para que lo que se confirma sea lo que se cambia.
- Código muerto eliminado: `UsuarioManager`, `ConfirmDialog`, `btnNueva_Click`, `AgregarControlEdicion` (dos copias), `AsignarLimitesPartidasLote`, `VerificarOperacionesAsync`, `ObtenerCountOperacionesAsync`, `ObtenerOperacionesPorUsuarioAsync`, `LogService.AuditDB`, `UserStore.AgregarUsuario`, `PasswordHelper.EsTextoPlano` y los paquetes `Serilog.Extensions.Logging`, `Serilog.Formatting.Compact`, `Serilog.Settings.Configuration` y `Serilog.Sinks.Console`.

## 2026-11-16

- **La sesión acaba a las 07:00, no a medianoche.** Lo jugado de madrugada pertenece a la sesión del día anterior (`FECHA_SESION`), igual que en Gregal 1.0.21; la regla está en la librería compartida (`Gregal.Config.SesionBingo`).
  - Al abrir, la ventana principal se coloca en el día de la sesión en curso: a las 02:00 del 15, en el 14.
  - Importar un log de Gregal asigna las partidas de madrugada a la sesión del día anterior.
  - La ayuda del campo FECHA_SESION en la ficha lo explica.
  - Los datos ya guardados no se cambian: las partidas de madrugada anteriores a este cambio siguen con la fecha de calendario.
  - Comprobado en `aamslog.FDB`: el sistema anterior a Gregal ya aplicaba esta regla (las 16.043 partidas empezadas antes de las 07:00 tienen la sesión del día anterior).
- **`FECHA_SESION_MES` (mes de la sesión, 1-12) se rellena.** El sistema anterior lo rellenaba siempre (el mes de `FECHA_SESION`, en las 50.295 filas de `aamslog.FDB`), pero Gregal y BHE lo dejaban a 0.
  - Al guardar desde la ventana principal (una partida o un lote) y al importar un log de Gregal.
  - Al cambiar la fecha de sesión de una partida en la ficha, el mes pasa a ser el de la fecha nueva, salvo que se cambie también a mano en la misma edición.
  - Probado contra una copia de la base: guardar, guardar en lote, mover a otro mes, mover con el mes puesto a mano, y cambiar solo el número.

## 2026-11-13

- **Log de errores: `logs\errores<fecha>.log`**, junto al de operaciones. Texto legible, una entrada por fallo con fecha, usuario y la traza completa de la excepción; se guardan los 60 últimos días. Antes los fallos solo se veían en pantalla (o ni eso: los de la tabla de operaciones iban a la salida de depuración) y no quedaba rastro para revisarlos después.
  - Recoge los errores que ya se capturaban: cargar, guardar o eliminar partidas y lotes, la ficha, importar un log de Gregal, pasar a HISTORICO, auditoría, usuarios, configuración y la conexión a la BD.
  - Y los que no se capturaban: un fallo inesperado en una ventana se anota y se avisa con un mensaje (el programa sigue); uno fuera de las ventanas se anota como `FTL` antes de que el programa se cierre. Antes solo dejaban rastro en el Visor de eventos de Windows.
- **El log de operaciones se cierra bien al salir.** `LogService.Close()` cerraba el logger global de Serilog, que no se usa, en vez del suyo.

## 2026-11-11

- **Ventana principal: tamaño mínimo 1024×768.** Antes se podía encoger sin límite (abre a 1266×789, como siempre). A 1024 de ancho el título y el selector de sala se cortaban, así que la cabecera se ha compactado:
  - Columnas de los botones algo más estrechas, menos margen a los lados, y la columna de 🛡 AUDITORÍA no ocupa sitio si el usuario no es administrador.
  - El selector de sala se ensancha lo justo para que se lea entero (antes cortaba «(configurada)»).
  - El estado de la conexión pierde el prefijo «Estado:» y va a la derecha del selector; si no cabe (administrador con la ventana al mínimo), queda un punto ● de su color y el texto sale al pasar el ratón.
  - Probado a 1024×768 con y sin el botón de auditoría.

## 2026-11-09

- **Textos que se cortaban en las ventanas de "⇩ LOG DE GREGAL"**:
  - En "Pasar a HISTORICO", el resumen del pie (p. ej. "No hay partidas de la sala… Importa antes un log de Gregal.") compartía línea con los botones y se metía debajo de ellos. Ahora va en su propia línea, encima, a todo el ancho; si aun así no cabe, acaba en "…" y muestra el texto entero al pasar el ratón. En la ficha de partida, el contador de cambios del pie se ajusta igual al espacio que dejan los botones.
  - En "Importar log", la explicación tenía un ancho fijo de 900 px: con la ventana más estrecha se cortaba por la derecha. Ahora se parte al ancho de la ventana.
  - Los botones de esas ventanas y de la ficha tienen un ancho mínimo, pero crecen si su texto no cabe (letra más grande en pantallas al 125 % o 150 %).
  - Probado con las dos ventanas a su tamaño normal y a su tamaño mínimo.
- **Tooltips** con una explicación breve en los controles que no tenían: login, verificar identidad, restablecer administrador, crear usuario, gestión de usuarios, cambiar contraseña, Configuración (Guardar/Cancelar), Auditoría, Importar log, Pasar a HISTORICO (también en las cabeceras Pasar y Estado), la ficha (buscar, filtros, Cerrar) y la ventana principal (registro, tabla de partidas, estado de conexión y las pestañas).

## 2026-11-06

- **El calendario marca en negrita los días con partidas** de la pestaña que se esté viendo (HISTORICO o la del log), así se ve de un vistazo qué días se pueden cargar. El desplegable del selector de fecha de Windows no deja marcar días, así que se cierra al abrirse y sale en su lugar un calendario propio. Hacer clic en un día (o Intro) lo carga; pasar de mes no carga nada. Escribir la fecha a mano sigue funcionando igual.
  - Probado con el programa de prueba sobre una copia de `AAMSLOG.FDB` (sala 29, 436 días): sale el calendario con los 436 días en negrita, abrirlo no carga y elegir un día lo carga.
- **Selector de sala** bajo el título, donde estaba el texto "SALA: x | CONCESIONARIO: y": lista las salas/concesionarios que tienen partidas en HISTORICO o en la tabla del log, más la configurada (marcada "configurada"). Elegir otra la carga en su último día. Sirve para ver varias salas desde un mismo PC con una BD que tenga varias. El cambio vale hasta cerrar el programa: no se guarda, y al guardar ⚙ Configuración se vuelve a la configurada. Todo lo que se haga (editar, lote, importar el log, pasarlo a HISTORICO) es sobre la sala elegida.
  - Probado sobre una copia de `AAMSLOG.FDB`: lista la sala 29/999 (configurada) y la 0/0, y al elegir la 0/0 carga su último día (24/04/2026, 2 partidas), todas de esa sala.
- **Icono propio**: una bola de bingo naranja con una «H». Lo llevan el exe, todas las ventanas, el instalador y los accesos directos (también "Actualizar"). Para las ventanas se cambia el icono por defecto de `Form` en `Program.PonerIconoEnVentanas`, en vez de ponerlo ventana a ventana.

- **Elegir una fecha ya carga sus partidas**, sin tener que pulsar nada. Con el calendario desplegado espera a que se cierre, para no cargar cada mes por el que se pasa. El botón BUSCAR, que ya no hacía falta, pasa a ser **"⏭ ÚLTIMO DÍA"**: va al último día con partidas de la pestaña que se esté viendo (HISTORICO o la del log) y las carga, aunque ya se esté en ese día (así se ven las que Gregal ha ido añadiendo hoy).
  - Probado con un programa de prueba que abre la `MainForm` real sobre una copia de `C:\DatosCV\AAMSLOG.FDB` (sala 29, 436 días): arranque en el último día, cambio de fecha, calendario abierto (no carga) y al cerrarlo (carga), un día sin partidas y el botón.

## 2026-11-04

- **Actualizar con un clic**: el instalador deja en el escritorio "Actualizar Bingo Histórico Editor". Mira en GitHub si hay una versión más nueva que la instalada, enseña sus cambios y, si se acepta, cierra la aplicación (como con la X, así que avisa si hay cambios sin guardar), descarga el instalador, lo ejecuta en silencio y vuelve a abrirla. Conserva la configuración, los usuarios, los logs y la BD local, como cualquier actualización. No pide administrador. Antes había que entrar en GitHub desde cada PC, descargar y ejecutar el instalador a mano.
  - Una sala con una versión anterior lo tendrá después de actualizarla una vez a mano.
  - Probado contra GitHub de verdad: con la versión al día dice que no hay nada; simulando una versión vieja enseña los cambios, descarga el instalador entero (comprobando el tamaño) y lo borra al terminar. La instalación en silencio no se ejecutó en la prueba, para no tocar la instalación real de este PC.

## 2026-11-03

- **El instalador instala en `C:\BingoHistoricoEditor`** (como Gregal en `C:\Gregal`) en vez de en `%LOCALAPPDATA%\Programs\BingoHistoricoEditor`. Sigue sin pedir administrador: en la raíz de `C:\` cualquier usuario puede crear carpetas y Windows da permiso de modificación en ellas a todos los usuarios, así que la app puede escribir su configuración, usuarios, logs y BD local.
  - Al actualizar un PC que la tenía en la carpeta de usuario, el instalador mueve `appsettings.json`, `users.json` (y sus copias `.bak-*`), `logs\` y `BBDD\` a la carpeta nueva y desinstala la copia vieja (programa, accesos directos y entrada de "Aplicaciones"). Si la app está abierta, o no se puede mover algo (p. ej. Firebird tiene abierta la BD de `BBDD\`), se para y pide cerrarla, sin mover nada a medias del programa.
  - Probado con instaladores de prueba (otro GUID, otro nombre y carpetas temporales, sin tocar la instalación real del PC): instalación vieja con datos → actualización con la app "abierta" (se para) → con la app cerrada (mueve todo, conserva la configuración, borra la vieja) → otra actualización en el sitio nuevo (no mueve nada) → desinstalación. La prueba destapó que faltaba una llave en `AppId={{{#MyAppGuid}}`: la clave de registro salía sin `}` y el siguiente instalador no habría reconocido la instalación.

## 2026-11-02

- **La configuración se aplica sin reiniciar**: al guardar en ⚙ Configuración, la app se reconecta a la BD con los datos nuevos (modo, servidor, puerto, ruta, usuario, contraseña, charset, dialecto), actualiza sala/concesionario y el precio por defecto de los paneles, y vuelve a cargar el último día con partidas, igual que al arrancar. Si la conexión nueva falla, la tabla se vacía para no dejar a la vista las partidas de la BD anterior. Antes había que reiniciar porque la cadena de conexión se construía una sola vez al crear `FirebirdService`.
  - Corregido de paso: al volver a abrir ⚙ Configuración sin reiniciar se veían los valores antiguos, porque la configuración en memoria no se recargaba al guardar `appsettings.json`. Ahora `Program.GuardarJson` la recarga después de cada escritura.
  - Corregido (encontrado al probarlo): si se guardaba la configuración con una carga de partidas en marcha, esa carga acababa después y llenaba la tabla con datos de la BD anterior. Ahora `MainForm._conexion` sube con cada cambio de configuración y una carga empezada antes se descarta.
  - Corregido (ya existía antes): el precio por defecto (`PrecioPartida`) se leía con la cultura del sistema, y en español el punto es separador de miles, así que el `"0.50"` de `appsettings.json` se leía como **50**. Ahora `SettingsValidator.TryParseDecimal` acepta punto o coma como decimal (sin miles), y `SettingsForm` lo guarda siempre con punto.
  - Probado con un programa de prueba que abre la `MainForm` real sobre copias de la BD y rellena y guarda la ventana de Configuración: BD inexistente (estado en rojo, tabla vacía), vuelta a otra BD válida, precio con coma, cambio de sala.

## 2026-10-30

- **Ver `HISTORICO_LOG` en la pantalla principal**: dos pestañas encima de la tabla de partidas, "HISTORICO" y "HISTORICO_LOG (importado del log)". Misma fecha y mismo BUSCAR; en la del log la vista es **solo de consulta** (el panel de edición y el de lote se desactivan, porque escriben en `HISTORICO`), el doble clic abre la ficha completa en modo consulta y hay un botón "⇧ Pasar a HISTORICO…". Si el día elegido no tiene partidas en el log, se dice qué días sí hay. Al terminar una importación la pantalla salta sola a esa pestaña y al día importado.
  - Corregido de paso un fallo de la rejilla: si coincidían dos cargas (arranque, BUSCAR, cambio de pestaña), la rejilla podía fallar ("Index was out of range", "columna de relleno automático") y dejar filas en blanco — lo vio el usuario en la sexta fila de `HISTORICO_LOG`. Ahora solo hay una carga a la vez (si llega otra, se repite al acabar) y la rejilla está enlazada a un `BindingSource` fijo, en vez de vaciar y regenerar las columnas en cada carga.

- **Pasar partidas de `HISTORICO_LOG` a `HISTORICO`**: el botón de la cabecera pasa a ser "⇩ LOG DE GREGAL ▾", con dos opciones: importar un log (lo de antes) y la nueva, pasar a `HISTORICO`. Se elige un día y sale la lista de partidas de `HISTORICO_LOG` comparada con `HISTORICO` (falta / distinta, con cuántos campos y huecos / igual) y, abajo, el detalle campo a campo. Por defecto se marcan las que faltan, salvo las dudosas (sin cabecera o con 0 cartones vendidos, p. ej. las tramas de prueba). Decisiones del usuario: lista comparativa; si una marcada ya existe con datos distintos, **se pregunta** al pasar si sustituir la fila entera o solo rellenar los huecos (campos vacíos o a 0 en `HISTORICO`); lo pueden hacer todos los usuarios; `HISTORICO_LOG` no se toca.
  - Todo en una transacción. Si `HISTORICO` ha cambiado desde la comparación (Gregal puede estar guardando ese día), no se pisa nada y se pide volver a comparar.
  - Lo que se pasa entra en la replicación de la sala y en la auditoría, como cualquier otro cambio en `HISTORICO`. Queda registrado como `DB_LOG_A_HISTORICO` con cada campo antes/después.
  - Probado contra una copia de `AAMSLOG.FDB` con el log de Blanes importado: añadir, rellenar huecos (no toca lo que tiene valor), sustituir, rechazo por concurrencia con rollback, triggers de replicación disparados y `HISTORICO_LOG` intacta.

- **Importar un log de Gregal**: botón "⇩ IMPORTAR LOG" en la cabecera. Se elige un log de Gregal (`gregal<AAAAMMDD>.log`) y el fabricante (MCB/Metronia, se recuerda), y se importan **todas** sus partidas a una tabla aparte, `HISTORICO_LOG` (configurable con `BingoSettings:TablaImportacionLog`), nunca a `HISTORICO`. Decisiones del usuario: tabla nueva en la misma BD, importar todas automáticamente, fabricante elegido al importar y parser compartido con Gregal.
  - **Parser compartido**: el código del protocolo se sacó de Gregal a una librería, `Gregal.Protocolo` (en el repo de Gregal), que este proyecto referencia por ruta relativa. Las partidas se reconstruyen exactamente como en el servicio (mismo acumulador, mismas reglas MCB/Metronia, bola plus, cantos `Y`, partidas sin T…) y se escriben con los mismos valores por defecto. Para compilar hace falta el repo de Gregal al lado.
  - Las horas (inicio, venta, línea, bingo, fin) y la fecha de sesión salen del propio log, no del momento de importar.
  - La tabla se crea sola la primera vez, copiando columnas, tipos y clave primaria de `HISTORICO`, **sin triggers**, para que lo importado no entre en la replicación de la sala ni en la auditoría.
  - Una partida que ya está en la tabla se sobrescribe; si el mismo número sale varias veces en el log, queda la última. Al terminar se muestra un resumen (nuevas, sobrescritas, repetidas, la lista de partidas y los avisos agrupados) y se registra como `IMPORTAR_LOG_GREGAL`.
  - Probado con el log real de Blanes del 29/10 contra una copia de `AAMSLOG.FDB`: salen las mismas 41 partidas que Gregal guardó ese día, en el mismo orden (37 claves distintas, porque las partidas de prueba de las 12:38 repiten número). Reimportar las sobrescribe sin duplicar, y `HISTORICO` y `LOGREPLICACION` quedan intactas.

- **Ficha con todos los campos de la partida**: la pantalla principal solo dejaba editar 5 de las 152 columnas de `HISTORICO` (partida, precio, vendidos, línea, bingo). Nueva ventana `FichaPartidaForm` (botón "📝 EDITAR TODOS LOS CAMPOS" o doble clic en una partida de la tabla) con todas: la clave arriba, el resto en pestañas (General, Venta y caja, Series, Bolas y cantos, Premios, Otros), buscador por nombre o descripción (Ctrl+F), "Solo modificados", los 99 `PREMIOn` en una rejilla con "Solo con valor", campos modificados en negrita, "Deshacer todo" y un resumen antes→después que hay que confirmar antes de guardar.
  - Las columnas se leen de la propia BD (`RDB$RELATION_FIELDS`), no de una lista fija: cada sala puede tener alguna distinta y cada campo recibe el control de su tipo (número con sus decimales y límites, fecha, hora, fecha y hora, texto con su longitud máxima) y una casilla "vacío" para NULL si la columna lo admite.
  - Solo se escriben los campos modificados, en un `UPDATE` cuyo `WHERE` exige que sigan teniendo el valor leído al abrir la ficha (`IS NOT DISTINCT FROM`): si otro programa o Gregal los ha cambiado mientras tanto, no se pisan y se avisa.
  - La clave (`COD_SALA`, `COD_CONC`, `FECHA_SESION`, `PARTIDA_DIA`) también se puede cambiar —decisión del usuario—, con aviso, comprobando que no exista ya otra partida con la clave nueva. Mover la partida se hace **copiando la fila con la clave nueva y borrando la original** (en la misma transacción), no con un `UPDATE` de la clave: los triggers de la sala `HISTORICO_AI`/`HISTORICO_AD` apuntan cada clave en `LOGREPLICACION` para la replicación, y con un `UPDATE` la clave antigua nunca se apuntaría como borrada (quedaría duplicada en el destino).
  - Cada guardado queda en el log y en `operacionesBGEditor` como `DB_UPDATE_FICHA`, con la lista de campos y sus valores antes y después.
  - Probado contra una copia de `AAMSLOG.FDB` (no contra la original): tipos de las 152 columnas, guardado de importe/hora/texto/fecha/NULL/premio, rechazo por concurrencia, rechazo de clave ocupada con rollback, movimiento a una clave libre (todas las columnas copiadas y las dos claves en `LOGREPLICACION`), y la ventana: ninguna columna sale como modificada al abrirla.

## 2026-10-29

- **Release v1.1.0 publicado**: el usuario preguntó si el Release/instalador de GitHub estaban actualizados — no lo estaban, `v1.0.0` era de antes del instalador de Inno Setup, de permitir la partida 0 y de la recuperación de acceso (5 commits de diferencia). Subida `<Version>` a 1.1.0 en el `.csproj` y en `installer/BingoHistoricoEditor.iss` (deben ir siempre a la par), reconstruido el build, comprobado que la carpeta de publicación no tenía secretos (incluyendo ahora también `users.json.bak-*`, el nuevo tipo de fichero que puede dejar el enlace de restablecer administrador), compilado el instalador y verificado extrayéndolo e instalándolo en una carpeta de prueba — esta vez desinstalado correctamente al terminar, para no repetir el registro huérfano que quedó la vez anterior. Publicado como Release nuevo (no se sobreescribió `v1.0.0`, que queda como histórico) con `BingoHistoricoEditor-Setup-1.1.0.exe` y `BingoHistoricoEditor-v1.1.0-win-x64.zip`.
  - Lección para el futuro: **un Release de GitHub no se actualiza solo** cuando se hacen más commits — hay que acordarse de repetir todo el proceso (publish → revisar secretos → zip/instalador → tag → release) cada vez que haya cambios que merezca la pena distribuir.

- **Pedida y rechazada una puerta trasera**: se pidió explícitamente un login/contraseña oculto que funcionase "sin configurar" para administradores, en todas las instalaciones. Rechazado — motivos: (1) el repo ya es público en GitHub, cualquier credencial en el código quedaría expuesta; (2) aunque no estuviera en el código fuente visible, un binario .NET se descompila trivialmente, así que "oculto en el .exe" no es seguro; (3) socavaría todo el trabajo de auditoría ya hecho (roles, trigger de BD, registro de quién hizo qué); (4) al ser "sin configurar", la misma puerta serviría para todas las instalaciones, no solo esta — justo el patrón que hace que una sola filtración comprometa a todos los clientes a la vez.
- **Alternativa implementada: recuperación de acceso sin puerta trasera.** Nuevo enlace discreto "¿Olvidaste el acceso? Restablecer administrador" en `LoginForm`:
  - Pide escribir la palabra `ELIMINAR` para confirmar (`ConfirmarRestablecerForm`) — un simple Sí/No sería demasiado fácil de pulsar sin querer para algo tan destructivo.
  - `UserStore.EliminarTodosLosUsuarios()` hace una copia de seguridad de `users.json` (como `users.json.bak-<fecha-hora>`) y lo borra; `Program.LimpiarCredencialesIniciales()` borra `AppUser`/`AppPasswordHash` de `appsettings.json`.
  - La app se reinicia (`Application.Restart()`) y, como ya no hay credenciales, el chequeo de "primer arranque" que ya existía en `Program.Main()` vuelve a mostrar `SetPasswordForm` para crear un administrador nuevo.
  - Por qué esto SÍ es seguro y la puerta trasera no: requiere acceso físico al ordenador concreto (no es remoto ni universal) y una confirmación explícita y destructiva — es el mismo nivel de confianza que ya hacía falta para editar `appsettings.json` a mano, solo que con una UI más cómoda y con copia de seguridad.
  - Se registra en el log de fichero (`LogService.Sistema`) que ocurrió un reset, aunque no en la tabla de auditoría de la BD (en este punto del flujo `LogService` todavía no tiene asignado el `FirebirdService`, igual que pasa con los intentos de login).

## 2026-10-28

- **Ahora sí se puede asignar la partida 0**: hasta ahora `nudPartida.Minimum`/`nudPartidaInicial.Minimum` estaban fijados a 1, así que ni a mano ni con las flechas del control se podía bajar de ahí (esto era by design, no el bug del mismo día que evitaba el crash si una partida 0 ya existía por otra vía). A petición explícita, cambiado a `Minimum = 0` en `MainForm.ConfigurarLimitesNumericos` para los campos "Partida" (edición individual) y "Partida Inicial" (lote) — para por ejemplo, salas que numeran la primera partida del día como 0.

- **Instalador/actualizador con Inno Setup que no sobreescribe la configuración**: pedido explícitamente porque un instalador normal sobreescribiría `appsettings.json` del ordenador de la sala en cada actualización. Nuevo `installer/BingoHistoricoEditor.iss`:
  - Usa un `AppId` fijo (GUID), lo que permite que el mismo `setup.exe` sirva tanto para instalar como para actualizar: si detecta una instalación previa con ese `AppId`, actualiza en el mismo sitio en vez de instalar una copia en paralelo.
  - `appsettings.json` se instala con `Flags: onlyifdoesntexist uninsneveruninstall` — solo se copia la plantilla si el fichero no existe ya; en una actualización (o al desinstalar) la configuración real del operador se queda intacta. El resto de binarios se sobrescriben siempre (`ignoreversion`).
  - `users.json`, `logs\` y `BBDD\` nunca forman parte del paquete del instalador (los crea la propia app en tiempo de ejecución), así que tampoco los toca nunca.
  - Instalación por usuario (`PrivilegesRequired=lowest`), sin necesitar permisos de administrador ni UAC — evita problemas de permisos de escritura en la carpeta de instalación.
  - **Probado manualmente** (no solo compilado a ciegas): instalación en una carpeta temporal, edición a mano de `appsettings.json` simulando la configuración real del operador, y reinstalación sobre la misma carpeta — se confirmó que `DbPass`/`CodSala` editados sobreviven intactos y el `.exe` se sustituye con normalidad.
  - Compilado con Inno Setup 6 (`ISCC.exe`, instalado en esta sesión vía `winget install JRSoftware.InnoSetup` porque no estaba presente). El `.exe` generado (`installer/Output/*.exe`) no se versiona en git (añadido a `.gitignore`): se publica como asset del Release de GitHub, igual que el `.zip`. Subido `BingoHistoricoEditor-Setup-1.0.0.exe` al Release `v1.0.0` ya existente.
  - **Aviso repetido, esta vez con una vuelta de tuerca**: al generar el build de publicación para este instalador, se volvió a colar en `bin/.../publish/win-x64/appsettings.json` un fichero con `AppUser`/`AppPasswordHash` reales (no el de desarrollo con la contraseña de Firebird esta vez, sino uno creado por una ejecución accidental de la app en una carpeta de prueba). Se detectó y se corrigió antes de compilar el instalador final. Confirma la regla ya anotada: **revisar siempre `bin/.../publish/.../` a mano antes de empaquetar nada para distribuir**, nunca asumir que sigue limpio de una vez para otra.

- **Repositorio subido a GitHub y primer Release publicado**: el remoto `origin` apuntaba a `fralurbe/BingoHistoricoEditor`, que no existía ni era accesible con la cuenta autenticada (`gh auth login` → `FranciscoVaprel`). Se creó el repositorio público `github.com/FranciscoVaprel/BingoHistoricoEditor`, se actualizó el remoto y se subieron los 25 commits que había en local.
  - Añadido `<Version>1.0.0</Version>` al `.csproj` (no tenía ninguno antes).
  - Generado un build de publicación self-contained win-x64 con el `FolderProfile.pubxml` ya existente, empaquetado como `BingoHistoricoEditor-v1.0.0-win-x64.zip` y publicado como asset del tag/Release `v1.0.0` (no se versiona en git, solo vive en la pestaña Releases).
  - **Importante, revisado antes de subir nada**: el build de publicación copió por defecto el `appsettings.json` real de desarrollo (con la contraseña de Firebird y el hash de usuario reales) y también un `users.json` y una carpeta `logs/` con datos reales de pruebas, todos generados/presentes localmente. Se sustituyeron/eliminaron a mano en la carpeta de publicación antes de empaquetar el zip, dejando solo la plantilla `appsettings.example.json` sin credenciales. Si se vuelve a publicar en el futuro, revisar siempre el contenido de `bin/.../publish/.../` antes de comprimir y subir nada.



- **Corregido crash al seleccionar una partida fuera de los límites habituales de la UI** (p. ej. `PARTIDA_DIA = 0`, o un precio/premio superior al máximo del control): `MainForm.grid_SelectionChanged` asignaba `_seleccionada.PartidaDia`/`Precio`/`Vendidos`/`Premio1`/`Premio2` directamente a los `NumericUpDown` (`nudPartida`, `nudPrecio`, `nudVendidos`, `nudLinea`, `nudBingo`, `nudPartidaInicial`, `nudPartidaFinal`) sin comprobar límites. Como `nudPartida.Minimum = 1`, si ya existiera en la BD una partida con `PARTIDA_DIA = 0` (insertada por otra vía, p. ej. SQL directo, ya que la UI no deja crear una así) al seleccionarla en la rejilla `NumericUpDown.Value` lanzaba `ArgumentOutOfRangeException` y la app se caía. Añadido `AsignarAcotado(control, valor)`, que acota el valor a `[Minimum, Maximum]` antes de asignarlo, usado en los siete controles de ese método.
  - Nota: sigue sin ser posible **crear** una partida 0 desde la UI (`nudPartida.Minimum = 1` se mantiene); este arreglo cubre el caso de que ya exista una así por otra vía.

---

## 2026-09-30

- **Selector de fichero .fdb para Ruta Relativa/Absoluta**: en `SettingsForm`, junto a esos dos campos hay ahora un botón "…" que abre un `OpenFileDialog` filtrado a `*.fdb`. Al elegir un fichero: para Ruta Absoluta se usa la ruta completa tal cual; para Ruta Relativa se calcula con `Path.GetRelativePath` respecto a la carpeta de la aplicación. El diálogo permite seleccionar una ruta que todavía no exista (`CheckFileExists = false`), porque Firebird crea el `.fdb` la primera vez que se conecta si no está ya creado.

- **Campos de conexión a BD editables en `SettingsForm`**: cambio de diseño explícitamente pedido — hasta ahora Modo BD, Servidor, Puerto, Ruta Relativa/Absoluta/Remota, Usuario/Contraseña BD, Charset y Dialecto eran de solo lectura (documentado así en `CLAUDE.md`). Ahora son editables:
  - `cmbDbModo`/`cmbDbCharset` pasan a `ComboBoxStyle.DropDownList` (solo se puede elegir de la lista, no escribir libremente) para evitar valores inválidos.
  - `ValidarTodosLosValores` en `SettingsForm.cs` valida ahora también estos campos con `SettingsValidator` (Modo, Servidor, Puerto, Usuario/Contraseña/Charset/Dialecto BD), más una comprobación de coherencia nueva: en modo Local hace falta Ruta Absoluta o Relativa; en modo Remoto/Alias hace falta Ruta Remota.
  - `btnGuardar_Click` ya no pasa `null` para los campos de BD a `Program.GuardarConfiguracion`; se guardan de verdad.
  - Recuerda que, como ya pasaba con Código Sala/Conc, los cambios de BD requieren reiniciar la app (el connection string se construye una sola vez al crear `FirebirdService`).
  - `CLAUDE.md` actualizado para reflejar esto (ya no dice que la BD es "read-only in the UI by design"), y de paso corregida una frase desfasada que aún describía la escritura de `appsettings.json` como "string search/replace" en vez de `JsonNode`.

- **Corregido bug del doble clic en "Configuración"**: `btnConfiguracion.Click` estaba suscrito dos veces (una en `MainForm.Designer.cs` y otra, redundante, en el constructor de `MainForm.cs`). Por eso al cerrar la ventana de Configuración (con Cancelar o Guardar) se abría otra igual justo debajo: el cierre disparaba la segunda suscripción pendiente del mismo clic original. Eliminada la suscripción duplicada.

- **Tooltips explicativos en `SettingsForm`**: añadido un `ToolTip` con explicaciones al pasar el ratón por cada campo de la pestaña "Base de Datos" y "Aplicación" — en particular, aclara la prioridad real entre Ruta Relativa/Absoluta/Remota según el Modo BD (motivado por una pregunta sobre cuál de las dos rutas se estaba usando realmente), y deja claro que "Usuario App" ya no controla el login (eso lo gestiona `UserStore`).

---

## 2026-09-22

- **Corregido espaciado del diálogo "Verificar identidad"** (`AutenticacionPrevia` en `LoginForm.cs`): la etiqueta "Contraseña" quedaba casi pegada a la caja de texto de usuario (2 px de separación), controles demasiado apretados verticalmente. Se rehizo el layout con márgenes consistentes (~12 px entre etiqueta y campo anterior), se cambió `Size` por `ClientSize` (igual que en la pantalla de login, para que el borde/barra de título de Windows no recorte espacio) y se fijó explícitamente `Font = "Segoe UI", 9f` en el formulario, que antes no lo tenía.

- **Roles de usuario (admin) y pantalla de auditoría**: `UserEntry` incorpora `IsAdmin`. El usuario creado en la configuración inicial (primer arranque) es admin automáticamente; al añadir usuarios nuevos desde "Gestionar usuarios" se puede marcar la casilla "Es administrador". Nuevo `AuditoriaForm` (`MainForm` → botón "🛡 AUDITORÍA", solo visible para administradores) que lista el contenido de `operacionesBGEditor` usando `FirebirdService.ObtenerOperacionesAsync`.
  - `UserStore.AsegurarAdminExiste()` promueve al primer usuario existente si una instalación previa (sin roles) no tiene ningún admin, para no dejar la auditoría inaccesible tras la actualización.
  - `UserStore.EliminarUsuario` ahora impide borrar al último administrador restante (además de seguir impidiendo borrar al último usuario), para no perder el acceso a la auditoría.
  - Comprobación de rol duplicada a propósito: el botón se oculta si no eres admin, y el propio `btnAuditoria_Click` vuelve a comprobarlo antes de abrir el formulario (mismo patrón de "defensa en profundidad" que ya se usaba para las acciones sensibles de `UserManagerForm`).

- **Auditoría a nivel de base de datos**: nuevo trigger `TRG_HISTORICO_AUDITORIA` sobre `HISTORICO` (`AFTER INSERT OR UPDATE OR DELETE`) que inserta automáticamente una fila en `operacionesBGEditor` con los valores antes/después de cada cambio (`OPERACION` = `DB_TRIGGER_INSERT` / `DB_TRIGGER_UPDATE` / `DB_TRIGGER_DELETE`).
  - Por qué: hasta ahora el registro de auditoría solo lo escribía la aplicación (`LogService`) *después* de guardar; cualquiera que modificara `HISTORICO` con otra herramienta (IBExpert, `isql`, etc.) usando las credenciales de `appsettings.json` no dejaba ningún rastro. El trigger vive dentro de Firebird, así que salta siempre, venga el cambio de donde venga.
  - Se crea automáticamente al arrancar la app (`FirebirdService.CrearTriggerAuditoriaHistoricoAsync`, llamado desde `MainForm.OnLoad` justo después de `CrearTablaOperacionesAsync`), igual que ya se hacía con la tabla/generador/trigger de `operacionesBGEditor`.
  - Limitación conocida: como todos los usuarios de la app comparten las credenciales `SYSDBA` de Firebird, el campo `USUARIO` que graba el trigger (`CURRENT_USER`) será siempre `SYSDBA`, no el usuario de la app que hizo el cambio (eso sigue quedando registrado, con el usuario real, en las filas que ya inserta la propia app). Para poder atribuir también a nivel de BD haría falta dar a cada operador su propio usuario de Firebird en vez de una cuenta compartida.
  - **Pendiente de verificar contra un servidor Firebird real**: el trigger se ha escrito y compila como código C#, pero su sintaxis PSQL no se ha podido probar en este entorno (no hay Firebird disponible). Revisar el log de depuración (`Debug.WriteLine`) o `SELECT * FROM RDB$TRIGGERS WHERE RDB$TRIGGER_NAME = 'TRG_HISTORICO_AUDITORIA'` la primera vez que se arranque contra una base real.

- **Auditoría de aplicación ampliada con valores reales**: el campo `DETALLES` de `operacionesBGEditor` (y del log de fichero) ahora guarda los valores concretos de cada operación (precio, vendidos, premios, rango) en vez de quedar casi siempre vacío. En el borrado (individual y en lote) los valores se capturan *antes* de eliminar. De paso, el campo `OPERACION` dejó de contener la línea completa del log (fecha+usuario+texto) y pasa a ser solo el tipo de acción, ya que fecha/usuario tienen sus propias columnas.

- **Guardado en lote con transacción única**: `FirebirdService.GuardarLoteAsync` reemplaza el bucle que abría una conexión por partida; ahora usa una sola conexión + `FbTransaction` para todo el rango, con `Rollback` si algo falla a mitad.

- **Carga automática del último día con datos**: al arrancar, `MainForm` consulta `MAX(FECHA_SESION)` para la sala/concesionario configurados y coloca ahí el selector de fecha (antes siempre abría en el día de hoy, aunque no hubiera datos).

- **`appsettings.json` se escribe como JSON real**: `Program.GuardarCredenciales`/`GuardarConfiguracion` pasaron de buscar comillas y llaves a mano a usar `System.Text.Json.Nodes.JsonNode`. Ya no depende de asumir una estructura de anidación fija ni se rompe con valores que contengan comillas.

- **Corregida inconsistencia en `DbModo`**: el validador (`SettingsValidator.ValidateDbModo`) aceptaba `"Local"`/`"Remote"` (inglés) pero la resolución real de ruta (`FirebirdService.ResolverRuta`) esperaba `"Local"`/`"Remoto"`/`"Alias"` (español). Ahora ambos coinciden.

- **Corregido centrado del login**: al pasar la ventana de `FormBorderStyle.None` a `FixedDialog` (ver rediseño de colores), se seguía fijando `this.Size` en vez de `this.ClientSize`, así que el borde/barra de título de Windows descuadraba el panel central. Ahora se fija `ClientSize`.

- **Rediseño visual con colores de Windows**: sustituida la paleta oscura personalizada (RGB fijos) por `SystemColors` de Windows Forms en todos los formularios (`MainForm`, `LoginForm`, `SetPasswordForm`, `SettingsForm`, `UserManagerForm`) — fondos, cajas de texto, botones estándar del sistema, etc.

- **Corregido posible crash al arrancar sin BD disponible**: `FirebirdService.TestConnectionAsync` abría una conexión de prueba sin `try/catch` antes del bloque protegido; si Firebird no estaba accesible, la excepción se propagaba sin control. Simplificado a una única conexión protegida.

- **Gestión de usuarios sin autenticar (seguridad)**: desde la pantalla de login, sin escribir ninguna contraseña, se podía añadir o eliminar usuarios (`UserManagerForm`) — solo "cambiar contraseña" pedía verificación previa. Ahora las tres acciones sensibles (añadir, eliminar, cambiar contraseña) exigen `AutenticacionPrevia`.

- **`CLAUDE.md`**: creado con la arquitectura del proyecto (flujo de arranque, capa de datos, los dos sistemas de usuarios existentes —`UserStore` activo vs. `UsuarioManager` código muerto—, los tres destinos del log) para futuras sesiones de trabajo sobre este repo.

### Pendiente / sugerido, no implementado todavía

- Rol de Firebird con permisos mínimos en vez de usar `SYSDBA` para la conexión de la app (y sin permisos de `UPDATE`/`DELETE` sobre `operacionesBGEditor`, para que la auditoría no se pueda manipular ni desde la propia app).
- Eliminar código muerto: `UsuarioManager.cs`/`usuarios.json` (sustituido por `UserStore`) y `ConfirmDialog.cs`/`.Designer.cs` (no referenciado desde ningún sitio).
- Limpiar los avisos de compilación de nullable (`CS8600`/`CS8604`/`CS8618`/`CS8622`/`CS8625`) que ya existían antes de esta sesión.
