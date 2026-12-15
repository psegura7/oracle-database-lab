# Laboratorio 8 · Respuestas · E0NN

<!--
CÓMO SE RELLENA
- Copia este archivo como docs/bitacora/lab8-respuestas.md y pon tu código en el título.
- Responde con TUS números: cada respuesta cita el archivo de evidencia de donde sale (docs/bitacora/lab8/evidencia/...).
  Una cifra sin evidencia no puntúa. Las cifras del PPTX son de referencia: las tuyas serán parecidas, no iguales.
- 3 a 6 líneas por pregunta. No pegues salidas enteras: el archivo de evidencia ya las tiene.
- No borres los títulos: scripts/lab8/09-verificacion-final.sh comprueba que están todos.
-->

## Parte B · C01 · La sesión bloqueadora
1. En el árbol de `t8 bloqueos`, ¿quién bloqueaba, en qué estado (STATUS) y cuántos segundos llevaba así? ¿Cuántas sesiones esperaban y qué evento?

En diagnosticar (con BLOCKING_SESSION y las consultas de bloqueo del caso), la sesión que bloqueaba era la SID 182 (SERIAL# 1122, usuario U8, acción pantalla-ana), que estaba en estado INACTIVE desde hacía 17 segundos (LAST_CALL_ET) tras ejecutar un UPDATE sobre la cuenta 1 sin cerrar la transacción (iniciada a las 10:26:15 con USED_UREC = 1 y bloqueo TX en modo X(6) con BLOCK = 1 sobre la fila de Ana, ID_CUENTA = 1). Había 3 sesiones esperando (SID 61 con transferencia-3 esperando 11 s, SID 208 con transferencia-2 esperando 12 s y SID 219 con transferencia-1 esperando 14 s) bajo el evento enq: TX - row lock contention (solicitando REQUEST X(6)).

== EVIDENCIA alumno=E022 hora=2026-12-15T10:26:33Z origen=t8/C01_diagnosticar
== EVIDENCIA contenedor=8b616689b839 dbid=1509902213 arranque=2026-12-15T09:47:42 scn=6361770

2. ¿Por qué no se arregla subiendo el aislamiento ni reiniciando la base? ¿Qué hace MAX_IDLE_BLOCKER_TIME y qué valor pusiste?

Subir el nivel de aislamiento o reiniciar la base de datos no soluciona bien el problema: el aislamiento controla cómo se leen o ven los datos (en entender, leer el saldo 1000 ni siquiera espera gracias a MVCC), pero no impide que una transacción abierta mantenga bloqueada una fila; y reiniciar toda la instancia es una medida drástica que corta el servicio general cuando el bloqueo es de una sesión concreta. El parámetro MAX_IDLE_BLOCKER_TIME (en minutos, en Oracle 26ai) hace que se termine automáticamente una sesión que esté INACTIVE y bloqueando durante más tiempo del indicado. En solucionar puse el valor 5 (ALTER SYSTEM SET max_idle_blocker_time = 5;), tras terminar la sesión bloqueadora con ALTER SYSTEM KILL SESSION '182,1122' IMMEDIATE;.

== EVIDENCIA alumno=E022 hora=2026-12-15T10:26:31Z origen=t8/C01_entender
== EVIDENCIA contenedor=8b616689b839 dbid=1509902213 arranque=2026-12-15T09:47:42 scn=6361768

== EVIDENCIA alumno=E022 hora=2026-12-15T10:26:38Z origen=t8/C01_solucionar
== EVIDENCIA contenedor=8b616689b839 dbid=1509902213 arranque=2026-12-15T09:47:42 scn=6361794

== EVIDENCIA alumno=E022 hora=2026-12-15T10:26:39Z origen=t8/C01_validar
== EVIDENCIA contenedor=8b616689b839 dbid=1509902213 arranque=2026-12-15T09:47:42 scn=6361795

## Parte B · C02 · El interbloqueo (ORA-00060)
1. Copia las dos filas del grafo (*deadlock graph*) y explica qué tenía y qué pedía cada sesión.

La sesión 224 (process 85, serial# 14131) tenía bloqueado en modo exclusivo (X) el recurso TX-0001000C-... y esperaba (X) el recurso TX-0009001D-..., mientras que la sesión 63 (process 86, serial# 17212) tenía bloqueado en modo exclusivo (X) el recurso TX-0009001D-... y esperaba (X) el recurso TX-0001000C-.... Al ir cada transferencia bloqueando primero p_origen y luego p_destino (en provocar / diagnosticar), L1 (201 -> 202) y L2 (202 -> 201) se quedaron esperando en ciclo.

== EVIDENCIA alumno=E022 hora=2026-12-15T10:34:09Z origen=t8/C02_diagnosticar
== EVIDENCIA contenedor=8b616689b839 dbid=1509902213 arranque=2026-12-15T09:47:42 scn=6362151

2. ¿Qué deshizo Oracle exactamente (la sentencia o la transacción)? ¿Por qué el orden fijo de bloqueo lo evita?

Cuando Oracle detecta el interbloqueo, elige una sesión víctima (en la prueba falló L1 con ORA-00060) y deshace únicamente su sentencia actual, dejando la transacción abierta para que la aplicación decida cómo continuar (en el bloque PL/SQL del caso, el manejador de excepciones capturó el error y ejecutó ROLLBACK, por lo que L2 quedó OK y la suma de 201 y 202 siguió siendo 2000, con 201 = 1020 y 202 = 980).

== EVIDENCIA alumno=E022 hora=2026-12-15T10:34:07Z origen=t8/C02_entender
== EVIDENCIA contenedor=8b616689b839 dbid=1509902213 arranque=2026-12-15T09:47:42 scn=6362147

== EVIDENCIA alumno=E022 hora=2026-12-15T10:34:18Z origen=t8/C02_validar
== EVIDENCIA contenedor=8b616689b839 dbid=1509902213 arranque=2026-12-15T09:47:42 scn=6362200

== EVIDENCIA alumno=E022 hora=2026-12-15T10:34:20Z origen=t8/C02_observar
== EVIDENCIA contenedor=8b616689b839 dbid=1509902213 arranque=2026-12-15T09:47:42 scn=6362201

## Parte B · C03 · La clave ajena sin índice
1. ¿Qué evento y qué petición (REQUEST) tenía el DELETE en 26ai, y sobre qué tabla apuntaba ROW_WAIT_OBJ#?

En entender y diagnosticar, la sesión 208 (bajas, haciendo DELETE sobre la cuenta 10003, sin movimientos) quedaba esperando a la sesión 49 (cafeteria, que tenía abierto un INSERT en MOVIMIENTO sobre la cuenta 55) bajo el evento enq: TX - row lock contention, con petición REQUEST = S(4) sobre el bloqueo TX y ROW_WAIT_OBJ# apuntando a la tabla hija MOVIMIENTO (porque la clave ajena FK_MOV_CUENTA en MOVIMIENTO.ID_CUENTA no tenía índice).

== EVIDENCIA alumno=E022 hora=2026-12-15T10:38:26Z origen=t8/C03_entender
== EVIDENCIA contenedor=8b616689b839 dbid=1509902213 arranque=2026-12-15T09:47:42 scn=6362395

== EVIDENCIA alumno=E022 hora=2026-12-15T10:38:30Z origen=t8/C03_diagnosticar
== EVIDENCIA contenedor=8b616689b839 dbid=1509902213 arranque=2026-12-15T09:47:42 scn=6362396

2. Tiempo del DELETE antes y después del índice. ¿Por qué creaste el índice ONLINE?

Sin el índice en la clave ajena MOVIMIENTO(ID_CUENTA), el DELETE en entender se quedaba bloqueado esperando a la transacción abierta en la tabla hija (5 s ya al consultar en entender, y en diagnosticar seguía esperando a la sesión 49). Tras crear el índice u8.ix_mov_cuenta sobre u8.movimiento(id_cuenta) en solucionar (tardó 00:00:00.98 en crearse), en validar el DELETE de la cuenta sin hijos terminó al instante (00:00:00.00 en Elapsed) incluso con un INSERT abierto en la hija. Crearlo con ONLINE permite construir el índice sin bloquear las operaciones DML habituales (INSERT/UPDATE/DELETE) sobre la tabla mientras se genera.

== EVIDENCIA alumno=E022 hora=2026-12-15T10:38:34Z origen=t8/C03_solucionar
== EVIDENCIA contenedor=8b616689b839 dbid=1509902213 arranque=2026-12-15T09:47:42 scn=6362602

== EVIDENCIA alumno=E022 hora=2026-12-15T10:38:43Z origen=t8/C03_validar
== EVIDENCIA contenedor=8b616689b839 dbid=1509902213 arranque=2026-12-15T09:47:42 scn=6362621

== EVIDENCIA alumno=E022 hora=2026-12-15T10:38:44Z origen=t8/C03_observar
== EVIDENCIA contenedor=8b616689b839 dbid=1509902213 arranque=2026-12-15T09:47:42 scn=6362636

## Parte B · C04 · La actualización perdida
1. Saldo esperado y saldo obtenido. Dibuja (en texto) la secuencia de lecturas y escrituras que pierde el ingreso.


Al lanzar en entender tres ingresos simultáneos de 100 sobre la cuenta 400 (que partía de 1000), el saldo esperado era 1300 y el saldo obtenido fue 1100, sin que saltara ningún error ni espera en v$session (ESPERANDO_TX = 0), porque el procedimiento u8.l8_ingresar leía saldo sin FOR UPDATE, esperaba 1 segundo en DBMS_SESSION.SLEEP(1) y luego escribía un valor absoluto (v_saldo + p_importe) haciendo COMMIT.

Tras corregir el procedimiento con SELECT ... FOR UPDATE en solucionar, en validar y observar la cuenta 400 alcanzó el saldo 1300 (0 errores), a costa de serializar las escrituras sobre la misma fila (unos 3 s en total para los tres ingresos).

== EVIDENCIA alumno=E022 hora=2026-12-15T10:43:15Z origen=t8/C04_entender
== EVIDENCIA contenedor=8b616689b839 dbid=1509902213 arranque=2026-12-15T09:47:42 scn=6363746

== EVIDENCIA alumno=E022 hora=2026-12-15T10:43:16Z origen=t8/C04_diagnosticar
== EVIDENCIA contenedor=8b616689b839 dbid=1509902213 arranque=2026-12-15T09:47:42 scn=6363747

== EVIDENCIA alumno=E022 hora=2026-12-15T10:43:22Z origen=t8/C04_validar
== EVIDENCIA contenedor=8b616689b839 dbid=1509902213 arranque=2026-12-15T09:47:42 scn=6363778

2. Compara SELECT ... FOR UPDATE, UPDATE atómico y control optimista con versión: qué ganas y qué pierdes con cada uno.

SELECT ... FOR UPDATE (bloqueo pesimista):

Qué ganas: bloquea la fila desde el momento en que lees, evitando que otra sesión modifique ese registro mientras haces comprobaciones o cálculos hasta el COMMIT/ROLLBACK.

Qué pierdes: serializas a las sesiones que tocan la misma fila (en validar tardó unos 3 s en total), por lo que si la transacción tarda o hay mucha contención, otras sesiones esperan.

UPDATE atómico (SET saldo = saldo + importe):

Qué ganas: evitas leer el valor en PL/SQL/aplicación para escribir luego un valor absoluto; la base aplica el incremento directamente sobre el valor actual de la fila en una sola sentencia, de forma sencilla y sin tener que gestionar bloqueos largos previos a la escritura.

Qué pierdes: solo sirve bien cuando la operación se puede expresar directamente en el propio UPDATE (como sumar o restar); si necesitas leer antes para tomar decisiones complejas o devolver datos calculados previamente, no cubre todo el flujo por sí solo.

Control optimista con versión (VERSION y WHERE version = :v_leida):

Qué ganas: no bloqueas filas durante la lectura ni las retienes mientras el usuario o la lógica piensan, lo que da buen rendimiento cuando hay poca colisión concurrente.

Qué pierdes: si otra sesión cambió la fila antes (0 filas actualizadas al comprobar la versión), la actualización no aplica y tu código tiene que detectar el conflicto y reintentar o avisar al usuario, complicando la lógica de reintentos si hay mucha contención.

== EVIDENCIA alumno=E022 hora=2026-12-15T10:43:17Z origen=t8/C04_solucionar
== EVIDENCIA contenedor=8b616689b839 dbid=1509902213 arranque=2026-12-15T09:47:42 scn=6363754

== EVIDENCIA alumno=E022 hora=2026-12-15T10:43:24Z origen=t8/C04_observar
== EVIDENCIA contenedor=8b616689b839 dbid=1509902213 arranque=2026-12-15T09:47:42 scn=6363779

## Parte B · C09 · ORA-00054 y la cola de pagos
1. ¿Qué sesión, MODULE/ACTION y modo (LOCKED_MODE) tenía la tabla cuando falló el ALTER TABLE? ¿Cuánto valía DDL_LOCK_TIMEOUT?

En diagnosticar, la sesión que tenía bloqueada la tabla PAGO_PENDIENTE cuando falló el ALTER TABLE en entender (ORA-00054, junto con ORA-40097 y el ID de transacción 4.32.661 al intentar FOR UPDATE NOWAIT sobre id_pago = 1) era la sesión 224, con MODULE = L8-C09 y ACTION = cobros (en estado INACTIVE, llevando 6 segundos inactiva), manteniendo sobre PAGO_PENDIENTE un bloqueo de tabla (TM) en modo RX(3) (Row Exclusive). En ese momento DDL_LOCK_TIMEOUT valía 0 (por defecto no espera).

== EVIDENCIA alumno=E022 hora=2026-12-15T10:47:13Z origen=t8/C09_entender
== EVIDENCIA contenedor=8b616689b839 dbid=1509902213 arranque=2026-12-15T09:47:42 scn=6363932

== EVIDENCIA alumno=E022 hora=2026-12-15T10:47:14Z origen=t8/C09_diagnosticar
== EVIDENCIA contenedor=8b616689b839 dbid=1509902213 arranque=2026-12-15T09:47:42 scn=6363933

2. ¿Qué filas cogió el segundo cobrador con SKIP LOCKED y cuántos segundos esperó el ALTER TABLE con DDL_LOCK_TIMEOUT = 60? ¿Qué diferencia hay entre NOWAIT, WAIT n y SKIP LOCKED?

En solucionar, al ejecutar SELECT id_pago, importe FROM pago_pendiente WHERE estado = 'PENDIENTE' ORDER BY id_pago FOR UPDATE SKIP LOCKED, el segundo cobrador (W2) omitió las filas reservadas (1 y 2) y cogió las 4 filas disponibles siguientes: id_pago 3 (importe 30), 4 (40), 5 (50) y 6 (60). Después, al poner ALTER SESSION SET ddl_lock_timeout = 60; y lanzar ALTER TABLE pago_pendiente MODIFY (estado VARCHAR2(12));, el ALTER TABLE esperó 00:00:05.12 (unos 5 segundos, hasta que terminó la sesión de cobro y liberó la tabla) y completó el cambio sin fallar, quedando validado en validar y observar.

La diferencia entre los modos es:

NOWAIT: si la fila/recurso está bloqueado por otra sesión, no espera y falla al instante con ORA-00054 (y en 26ai ORA-40097).

WAIT n: espera hasta un máximo de n segundos a que se libere el bloqueo; si pasado ese tiempo sigue ocupado, falla con ORA-00054.

SKIP LOCKED: en consultas SELECT ... FOR UPDATE sobre una cola, salta las filas que ya tienen bloqueadas otras sesiones y devuelve únicamente las filas libres que puede bloquear en ese momento, sin quedarse esperando.

== EVIDENCIA alumno=E022 hora=2026-12-15T10:47:23Z origen=t8/C09_solucionar
== EVIDENCIA contenedor=8b616689b839 dbid=1509902213 arranque=2026-12-15T09:47:42 scn=6363957

== EVIDENCIA alumno=E022 hora=2026-12-15T10:47:24Z origen=t8/C09_validar
== EVIDENCIA contenedor=8b616689b839 dbid=1509902213 arranque=2026-12-15T09:47:42 scn=6363958

== EVIDENCIA alumno=E022 hora=2026-12-15T10:47:25Z origen=t8/C09_observar
== EVIDENCIA contenedor=8b616689b839 dbid=1509902213 arranque=2026-12-15T09:47:42 scn=6363966

## Parte B · C13 · SAVEPOINT y LOCK TABLE
1. Saldos de 501, 502 y 503 antes y después del arreglo. ¿Qué deshace ROLLBACK TO SAVEPOINT, qué deja y por qué la transacción sigue abierta?

Al ejecutar l8_pagar(501, 502, 100, 503) antes de aplicar el cambio, el intento de cobrar la comisión en la cuenta 503 (que estaba a 0) disparó el error ORA-02290: check constraint (U8.CK_SALDO_NO_NEGATIVO) violated; como el bloque EXCEPTION hacía un ROLLBACK total, se deshizo también la transferencia entre 501 y 502 y los saldos se quedaron igual que al principio (501 = 1000, 502 = 1000 y 503 = 0). Tras corregir el procedimiento con SAVEPOINT y ROLLBACK TO SAVEPOINT, al fallar la comisión solo se revierte la parte de la comisión y se registra en u8.pago_pendiente (ID_PAGO = 7, IMPORTE = 2, ESTADO = COMISION), mientras que el pago sí se conserva y los saldos finales quedan en 501 = 900, 502 = 1100 y 503 = 0.

En la prueba de diagnosticar, hacer ROLLBACK TO SAVEPOINT antes_destino deshizo únicamente los cambios (y los bloqueos de fila asociados) realizados después de crear ese SAVEPOINT, por lo que la cuenta 501 mantuvo su saldo en 900 y la 502 volvió a 1000. La transacción sigue abierta —de hecho, DBMS_TRANSACTION.LOCAL_TRANSACTION_ID sigue devolviendo el identificador activo 4.12.658— porque retroceder a un SAVEPOINT no finaliza la transacción; para cerrarla hace falta un COMMIT o un ROLLBACK completo.

== EVIDENCIA alumno=E022 hora=2026-12-15T10:02:15Z origen=t8/C13_entender
== EVIDENCIA contenedor=8b616689b839 dbid=1509902213 arranque=2026-12-15T09:47:42 scn=6357402
== EVIDENCIA alumno=E022 hora=2026-12-15T10:02:32Z origen=t8/C13_diagnosticar
== EVIDENCIA contenedor=8b616689b839 dbid=1509902213 arranque=2026-12-15T09:47:42 scn=6357440
== EVIDENCIA alumno=E022 hora=2026-12-15T10:02:36Z origen=t8/C13_validar
== EVIDENCIA contenedor=8b616689b839 dbid=1509902213 arranque=2026-12-15T09:47:42 scn=6357468

2. ¿Por qué S2, que ya esperaba la fila 502, siguió esperando tras el ROLLBACK TO, y S3 sí la obtuvo? ¿Qué modo TM tenía la tabla y por qué SHARE NOWAIT dio ORA-00054 y ROW SHARE no?

En la prueba de diagnosticar, la sesión S2 (SID 58) ya estaba bloqueada esperando por el evento enq: TX - row lock contention frente a S1 (SID 182) antes de que se hiciera el ROLLBACK TO; aunque retroceder al SAVEPOINT libera el bloqueo de fila sobre la cuenta 502, quien ya estaba en espera en la cola de la transacción TX no se desbloquea hasta que S1 cierre su transacción completa (COMMIT o ROLLBACK). En cambio, la sesión S3 llegó después del ROLLBACK TO con un SELECT ... FOR UPDATE NOWAIT y, al estar ya libre la fila 502 y no estar en espera previa, pudo bloquearla sin problema.

Respecto a la tabla U8.CUENTA, el UPDATE que tenía abierto S1 (SID 182) mantenía un bloqueo TM en modo RX(3) (Row Exclusive). Por eso LOCK TABLE cuenta IN SHARE MODE NOWAIT dio error ORA-00054: el modo S(4) (Share) no es compatible con RX(3) (porque impide que otras sesiones modifiquen filas) y, al llevar NOWAIT, falla al instante en lugar de esperar. En cambio, LOCK TABLE cuenta IN ROW SHARE MODE NOWAIT sí salió bien (Table(s) Locked) porque el bloqueo RS(2) (Row Share) es compatible con RX(3).

== EVIDENCIA alumno=E022 hora=2026-12-15T10:02:32Z origen=t8/C13_diagnosticar
== EVIDENCIA contenedor=8b616689b839 dbid=1509902213 arranque=2026-12-15T09:47:42 scn=6357440

## Parte B · C14 · Lectura consistente del cuadre
1. DIFERENCIA con READ COMMITTED, con SERIALIZABLE y con READ ONLY. ¿Por qué cambia, si cada consulta es consistente por sí sola?

En las pruebas del informe de cuadre (que suma saldo dos veces mientras en medio se confirma un ingreso de 500 sobre la cuenta 1):

Con READ COMMITTED, salió DIFERENCIA=500.

Con SERIALIZABLE, salió DIFERENCIA=0.

Con READ ONLY (SET TRANSACTION READ ONLY;), también salió DIFERENCIA=0 (y en validar se comprobó DIFERENCIA=0 con el ingreso de 500 confirmado, dejando el saldo de la cuenta 1 en 1500).

Aunque cada consulta individual en Oracle es consistente por sí sola (lee la foto confirmada en el momento en que empieza esa sentencia concreta), en READ COMMITTED cada SELECT toma su propia instantánea: entre la primera suma (:t1) y la segunda suma, otra sesión confirmó el ingreso de 500, por lo que el segundo SELECT ya ve ese cambio y la resta da 500. En cambio, tanto SERIALIZABLE como SET TRANSACTION READ ONLY fijan la foto/SCN de la transacción, haciendo que todas las consultas de esa transacción vean el mismo estado consistente aunque otras transacciones confirmen cambios mientras tanto.

== EVIDENCIA alumno=E022 hora=2026-12-15T10:53:15Z origen=t8/C14_entender
== EVIDENCIA contenedor=8b616689b839 dbid=1509902213 arranque=2026-12-15T09:47:42 scn=6364212

== EVIDENCIA alumno=E022 hora=2026-12-15T10:53:21Z origen=t8/C14_diagnosticar
== EVIDENCIA contenedor=8b616689b839 dbid=1509902213 arranque=2026-12-15T09:47:42 scn=6364228

== EVIDENCIA alumno=E022 hora=2026-12-15T10:53:27Z origen=t8/C14_validar
== EVIDENCIA contenedor=8b616689b839 dbid=1509902213 arranque=2026-12-15T09:47:42 scn=6364243

2. ¿Qué error dio el UPDATE dentro de READ ONLY? ¿Qué precio tiene alargar una transacción de solo lectura (piensa en el undo y en ORA-01555)?

Al intentar ejecutar un UPDATE (UPDATE cuenta SET saldo = saldo WHERE id_cuenta = 1;) dentro de una transacción READ ONLY, Oracle devolvió el error ORA-01456 (ORA-01456: may not perform insert, delete, update operation inside a READ ONLY transaction), porque una transacción de solo lectura prohíbe cualquier operación de escritura.

Alargar mucho una transacción de solo lectura obliga a Oracle a mantener durante más tiempo las imágenes anteriores de los datos modificados en el espacio UNDO (UNDOTBS1, con undo_retention = 900 en la prueba) para poder reconstruir la foto inicial de la transacción. Si la transacción dura tanto o hay suficiente actividad de escritura que reutiliza/sobrescribe el espacio UNDO antes de que la consulta termine de leer esos bloques antiguos, Oracle no puede reconstruir la lectura consistente y aparece ORA-01555: snapshot too old.

== EVIDENCIA alumno=E022 hora=2026-12-15T10:53:21Z origen=t8/C14_diagnosticar
== EVIDENCIA contenedor=8b616689b839 dbid=1509902213 arranque=2026-12-15T09:47:42 scn=6364228

== EVIDENCIA alumno=E022 hora=2026-12-15T10:53:22Z origen=t8/C14_solucionar
== EVIDENCIA contenedor=8b616689b839 dbid=1509902213 arranque=2026-12-15T09:47:42 scn=6364229

== EVIDENCIA alumno=E022 hora=2026-12-15T10:53:28Z origen=t8/C14_observar
== EVIDENCIA contenedor=8b616689b839 dbid=1509902213 arranque=2026-12-15T09:47:42 scn=6364247

## Parte C · C05 · ORA-01555
1. Tamaño del undo, AUTOEXTENSIBLE, UNDO_RETENTION y a qué segundo falló el informe. ¿Qué dicen MAXQUERYLEN y SSOLDERRCNT de V$UNDOSTAT?

En provocar y diagnosticar, el tablespace de undo activo era UNDO_L8 con un tamaño de 10 MB, AUTOEXTENSIBLE = NO (MAX_MB = 0) y UNDO_RETENTION = 900 segundos (undo_management = AUTO). En entender, el informe falló con ORA-01555 (snapshot too old: rollback segment number 14 with name "_SYSSMU14_263156521$" too small) tras leer 1 fila, a los 20.19 segundos (Elapsed: 00:00:20.19).

En V$UNDOSTAT (franja 10:47–10:57), SSOLDERRCNT (ORA_01555) vale 1, confirmando que se produjo un error ORA-01555 en ese intervalo (con 6411 bloques de undo y 9 MB en estado UNEXPIRED en DBA_UNDO_EXTENTS), mientras que MAXQUERYLEN marca 0 (en este muestreo no quedó registrada duración mayor en esa columna, aunque el cursor del informe estuvo unos 20 s reconstruyendo la foto consistente). Tras ampliar UNDO_L8 a 200 MB con AUTOEXTEND ON y subir undo_retention a 1800 en solucionar, en validar el informe completó las 200000 filas sin ORA-01555.

== EVIDENCIA alumno=E022 hora=2026-12-15T10:56:47Z origen=t8/C05_provocar
== EVIDENCIA contenedor=8b616689b839 dbid=1509902213 arranque=2026-12-15T09:47:42 scn=6365519

== EVIDENCIA alumno=E022 hora=2026-12-15T10:57:09Z origen=t8/C05_entender
== EVIDENCIA contenedor=8b616689b839 dbid=1509902213 arranque=2026-12-15T09:47:42 scn=6366056

== EVIDENCIA alumno=E022 hora=2026-12-15T10:57:10Z origen=t8/C05_diagnosticar
== EVIDENCIA contenedor=8b616689b839 dbid=1509902213 arranque=2026-12-15T09:47:42 scn=6366057

2. ¿Quién sufre el error y quién lo provoca? ¿Por qué RETENTION GUARANTEE no es gratis?

El error ORA-01555 lo sufre el lector (la sesión del informe cierre que necesita leer una foto consistente de los datos según el SCN de apertura de su cursor), y lo provocan las sesiones escritoras (los lotes que actualizan movimiento haciendo COMMIT en bucle y generan/reutilizan undo antes de que el lector termine de reconstruir su instantánea).

Activar RETENTION GUARANTEE no es gratis porque obliga a Oracle a priorizar la retención del undo por encima del espacio libre para nuevas transacciones: si el tablespace de undo está limitado o no puede crecer y se agota el espacio reutilizable mientras se intenta respetar la retención garantizada, las sesiones que escriben pueden quedarse sin espacio para su undo y fallar con ORA-30036 (bloqueando o impidiendo escrituras normales).

== EVIDENCIA alumno=E022 hora=2026-12-15T10:57:13Z origen=t8/C05_solucionar
== EVIDENCIA contenedor=8b616689b839 dbid=1509902213 arranque=2026-12-15T09:47:42 scn=6366082

== EVIDENCIA alumno=E022 hora=2026-12-15T10:57:36Z origen=t8/C05_validar
== EVIDENCIA contenedor=8b616689b839 dbid=1509902213 arranque=2026-12-15T09:47:42 scn=6366541

== EVIDENCIA alumno=E022 hora=2026-12-15T10:57:39Z origen=t8/C05_observar
== EVIDENCIA contenedor=8b616689b839 dbid=1509902213 arranque=2026-12-15T09:47:42 scn=6366667

## Parte C · C06 · ORA-30036
1. Bloques y MB de undo que necesitaba la carga (USED_UBLK) y tamaño del undo cuando falló.

Cuando falló la carga masiva (UPDATE movimiento SET relleno = REVERSE(relleno);) en entender a los 0.94 segundos (ORA-30036: unable to extend segment by 8 in undo tablespace 'UNDO_L8'), el tablespace de undo UNDO_L8 tenía un tamaño fijo de 10 MB y AUTOEXTENSIBLE = NO, con 8.4 MB en estado UNEXPIRED y 0.6 MB en EXPIRED en diagnosticar (registrándose en V$UNDOSTAT con NOSPACEERRCNT = 1). Tras ampliar UNDO_L8 a 200 MB con AUTOEXTEND en solucionar, la carga completa de 200000 filas en validar necesitó 5651 bloques de undo (44.1 MB).

== EVIDENCIA alumno=E022 hora=2026-12-15T11:01:59Z origen=t8/C06_provocar
== EVIDENCIA contenedor=8b616689b839 dbid=1509902213 arranque=2026-12-15T09:47:42 scn=6367888

== EVIDENCIA alumno=E022 hora=2026-12-15T11:02:02Z origen=t8/C06_entender
== EVIDENCIA contenedor=8b616689b839 dbid=1509902213 arranque=2026-12-15T09:47:42 scn=6367948

== EVIDENCIA alumno=E022 hora=2026-12-15T11:02:03Z origen=t8/C06_diagnosticar
== EVIDENCIA contenedor=8b616689b839 dbid=1509902213 arranque=2026-12-15T09:47:42 scn=6367949

2. ¿Qué pasaría con la atomicidad si partieras la carga en lotes con COMMIT? ¿Cuándo lo aceptarías?

Si partes una carga o actualización masiva en varios lotes haciendo COMMIT entre lote y lote, pierdes la atomicidad de la operación completa: si falla a mitad (por ejemplo en el lote 80 de 200), los primeros 79 lotes ya habrán quedado confirmados en la base de datos y el resto no, dejando un estado intermedio o a medias, además de que hacer COMMIT intermedios puede facilitar que lectores concurrentes sufran ORA-01555.   

Solo lo aceptaría cuando el proceso esté diseñado para ser idempotente o reanudable de forma segura (con un control claro de qué lotes ya se procesaron para poder continuar o repetir sin duplicar ni corromper datos), cuando el negocio admita estados parciales o cuando el volumen sea tan enorme que hacer un único ROLLBACK o retener undo durante toda la carga sea inviable frente a dimensionar bien el espacio de undo o usar estrategias nativas de carga por lotes controladas.

== EVIDENCIA alumno=E022 hora=2026-12-15T11:02:06Z origen=t8/C06_solucionar
== EVIDENCIA contenedor=8b616689b839 dbid=1509902213 arranque=2026-12-15T09:47:42 scn=6367966 

== EVIDENCIA alumno=E022 hora=2026-12-15T11:02:11Z origen=t8/C06_validar
== EVIDENCIA contenedor=8b616689b839 dbid=1509902213 arranque=2026-12-15T09:47:42 scn=6368091

== EVIDENCIA alumno=E022 hora=2026-12-15T11:02:11Z origen=t8/C06_validar
== EVIDENCIA contenedor=8b616689b839 dbid=1509902213 arranque=2026-12-15T09:47:42 scn=6368091

## Parte C · C12 · Recuperación de la instancia
1. ¿Qué valores tenían las cuentas 1 y 2 tras la caída y por qué una sobrevive y la otra no? Copia las líneas del alert log que lo prueban.

Tras la caída con SHUTDOWN ABORT y el posterior arranque/crash recovery, la cuenta 1 quedó en 1111 (sobrevivió porque su cambio estaba confirmado con COMMIT, garantizando durabilidad con el redo escrito por LGWR) y la cuenta 2 quedó en 1000 (se deshizo porque no estaba confirmada al caer la instancia sin checkpoint ni cierre limpio).

== EVIDENCIA alumno=E022 hora=2026-12-15T11:05:41Z origen=t8/C12_provocar
== EVIDENCIA contenedor=8b616689b839 dbid=1509902213 arranque=2026-12-15T09:47:42 scn=

== EVIDENCIA alumno=E022 hora=2026-12-15T11:05:43Z origen=t8/C12_diagnosticar
== EVIDENCIA contenedor=8b616689b839 dbid=1509902213 arranque=2026-12-15T09:47:42 scn=

== EVIDENCIA alumno=E022 hora=2026-12-15T11:05:58Z origen=t8/C12_solucionar
== EVIDENCIA contenedor=8b616689b839 dbid=1509902213 arranque=2026-12-15T11:05:45 scn=7368631

2. ¿Qué parte hace el roll forward (redo) y qué parte el rollback (undo)? ¿Por qué no hubo que restaurar nada?

Durante la recuperación de la instancia, el roll forward (redo) reaplica los registros de los ficheros de redo en línea para llevar los bloques de datos al estado del momento de la caída (reaplicando todo, incluidos cambios de transacciones no confirmadas). Una vez abierta la base de datos, el rollback (undo) deshace las modificaciones de las transacciones que quedaron pendientes sin confirmar usando la información de undo (tarea que realizan SMON y las sesiones que consultan o modifican esas filas).

No hizo falta restaurar copias de seguridad ni archivelogs porque el fallo fue de instancia (SHUTDOWN ABORT, dejando la instancia parada con ORA-12514 en la aplicación y ORA-01034 en el DBA), no una pérdida de ficheros de datos: todo lo necesario para rehacer y deshacer estaba disponible en los redo logs en línea y en el undo, por lo que bastó con STARTUP y abrir la PDB.

== EVIDENCIA alumno=E022 hora=2026-12-15T11:05:42Z origen=t8/C12_entender
== EVIDENCIA contenedor=8b616689b839 dbid=1509902213 arranque=2026-12-15T09:47:42 scn=

== EVIDENCIA alumno=E022 hora=2026-12-15T11:06:01Z origen=t8/C12_validar
== EVIDENCIA contenedor=8b616689b839 dbid=1509902213 arranque=2026-12-15T11:05:45 scn=7370166

== EVIDENCIA alumno=E022 hora=2026-12-15T11:06:02Z origen=t8/C12_observar
== EVIDENCIA contenedor=8b616689b839 dbid=1509902213 arranque=2026-12-15T11:05:45 scn=7370171

## Parte C · C15 · Flashback, undo temporal y cambio de undo
1. SCN anotado, filas de la cuenta 77 antes del borrado, después y recuperadas con AS OF SCN. ¿Hasta cuándo habrías podido recuperarlas?

El SCN anotado antes del borrado fue 7371292. Para la cuenta 77 en u8.movimiento:

Antes del borrado: 20 filas.

Después del borrado y COMMIT: 0 filas.

Recuperadas con AS OF SCN 7371292: 20 filas (y reinsertadas después con INSERT ... SELECT ... AS OF SCN y COMMIT, volviendo a quedar 20 filas).

Se habrían podido recuperar mientras la información de undo necesaria para reconstruir la foto de ese SCN siga disponible en el tablespace de undo según la política de retención (UNDO_RETENTION = 900 segundos, es decir, 15 minutos como objetivo, o más si hay espacio libre y no se ha reutilizado/sobrescrito, o con RETENTION GUARANTEE si estuviera activado); si ese undo ya se reutilizó, fallaría con ORA-01555.

== EVIDENCIA alumno=E022 hora=2026-12-15T11:12:14Z origen=t8/C15_provocar
== EVIDENCIA contenedor=8b616689b839 dbid=1509902213 arranque=2026-12-15T11:05:45 scn=7371328

== EVIDENCIA alumno=E022 hora=2026-12-15T11:12:15Z origen=t8/C15_entender
== EVIDENCIA contenedor=8b616689b839 dbid=1509902213 arranque=2026-12-15T11:05:45 scn=7371332

== EVIDENCIA alumno=E022 hora=2026-12-15T11:12:20Z origen=t8/C15_solucionar
== EVIDENCIA contenedor=8b616689b839 dbid=1509902213 arranque=2026-12-15T11:05:45 scn=7371657

2. Redo generado por la carga en la tabla temporal con TEMP_UNDO_ENABLED = FALSE y = TRUE. Al cambiar UNDO_TABLESPACE, ¿qué estado tenían los segmentos del undo antiguo y del nuevo?


Al insertar 20000 filas en la tabla temporal global u8.l8_tmp, la variación de redo size (REDO_DEL_INSERT) fue de 124776 bytes con TEMP_UNDO_ENABLED = FALSE y de 280 bytes con TEMP_UNDO_ENABLED = TRUE (porque el undo de tablas temporales pasa a TEMP y apenas genera redo).

Al cambiar en caliente el tablespace de undo a UNDO_L8B (ALTER SYSTEM SET undo_tablespace = UNDO_L8B;), en la consulta a DBA_ROLLBACK_SEGS se vieron 10 segmentos en estado OFFLINE para UNDOTBS1 (el undo anterior) y 10 segmentos en estado ONLINE para UNDO_L8B (el nuevo undo activo).

== EVIDENCIA alumno=E022 hora=2026-12-15T11:12:19Z origen=t8/C15_diagnosticar
== EVIDENCIA contenedor=8b616689b839 dbid=1509902213 arranque=2026-12-15T11:05:45 scn=7371589

== EVIDENCIA alumno=E022 hora=2026-12-15T11:12:22Z origen=t8/C15_validar
== EVIDENCIA contenedor=8b616689b839 dbid=1509902213 arranque=2026-12-15T11:05:45 scn=7371658

== EVIDENCIA alumno=E022 hora=2026-12-15T11:12:23Z origen=t8/C15_observar
== EVIDENCIA contenedor=8b616689b839 dbid=1509902213 arranque=2026-12-15T11:05:45 scn=7371659

## Parte D · Incidente 1 · INC-801
- **Síntoma (con números):*Desde las 11:00 ninguna transferencia de la cuenta 122 termina y la operación se queda bloqueada sin devolver error; al comprobar el estado inicial hay 4 sesiones esperando por un bloqueo de fila (enq: TX - row lock contention), las 3 transferencias de +5 € están pendientes de confirmarse (el saldo de la cuenta 122 sigue en 1000 en lugar de 1015) y el parámetro de prevención MAX_IDLE_BLOCKER_TIME está en 0 minutos.*
- **Pasos del PB-8 seguidos (herramientas y vistas):*Se inyectó y diagnosticó el incidente con incidente8 INC-801 romper, incidente8 INC-801 pistas e incidente8 INC-801 verificar; después se ejecutó t8 bloqueos (apoyado en las vistas V$SESSION y V$LOCK de la PDB FREEPDB1) para inspeccionar el árbol de bloqueos, el evento de espera (enq: TX - row lock contention), el objeto afectado (CUENTA) y los campos STATUS, SEG_ESTADO (LAST_CALL_ET), MODULO y ACCION de la sesión bloqueadora raíz.*
- **Causa raíz:*La sesión raíz 65,11433 del usuario U8 (MODULO=INC-801, ACCION=pantalla) dejó una transacción abierta sobre la fila de la cuenta 122 y quedó abandonada en estado INACTIVE durante 207 segundos (SQL*Net message from client), reteniendo el bloqueo exclusivo de fila (TX) e impidiendo que avanzaran las sesiones de transferencia sobre esa misma cuenta.*
- **Arreglo aplicado (órdenes exactas) y por qué ese:*Se eligió terminar la sesión abandonada porque llevaba 207 segundos inactiva desde una pantalla de ajustes sin estar ejecutando trabajo real, liberando así su transacción inconclusa para desbloquear la fila de la cuenta 122 y permitir que las tres transferencias pendientes de +5 € se completaran y confirmaran, además de configurar MAX_IDLE_BLOCKER_TIME a 5 minutos para evitar que vuelva a repetirse:ALTER SESSION SET CONTAINER = FREEPDB1;
ALTER SYSTEM KILL SESSION '65,11433' IMMEDIATE;
ALTER SYSTEM SET max_idle_blocker_time = 5 SCOPE = BOTH;*
- **Verificación (archivo de evidencia con todo OK):*== EVIDENCIA alumno=E022 hora=2026-12-15T11:33:39Z origen=t8/INC-801_verificar
== EVIDENCIA contenedor=8b616689b839 dbid=1509902213 arranque=2026-12-15T11:05:45 scn=7373576*
- **Prevención (qué evitaría que se repita) y qué precio aceptas:*Configurar el parámetro MAX_IDLE_BLOCKER_TIME = 5 (minutos) hace que Oracle termine automáticamente cualquier sesión que mantenga bloqueos activos mientras permanece inactiva más de 5 minutos, evitando que una sesión olvidada o abandonada (como la sesión 65,11433 en estado INACTIVE) bloquee a otras operaciones. El precio que se acepta es que cualquier sesión que tenga un bloqueo y supere los 5 minutos de inactividad será desconectada y verá revertida (ROLLBACK) su transacción sin confirmar, obligando a reconectar o reintentar la operación si no se cerró a tiempo.*

## Parte D · Incidente 2· INC-808
- **Síntoma (con números):*La campaña de marketing sale vacía (0 clientes devueltos en lugar de los 1200 clientes esperados con segmento válido y no vetado), a pesar de existir el segmento vetado PREMIUM y 1 fila con NULL en la tabla de vetados.*
- **Pasos del PB-8 seguidos (herramientas y vistas):*Se inyectó y revisó el incidente con incidente8 INC-808 romper, incidente8 INC-808 pistas e incidente8 INC-808 verificar; dentro de la PDB FREEPDB1 se consultaron DBA_VIEWS (para obtener la definición actual de U8.V_CAMPANA) y la tabla U8.SEGMENTO_VETADO (para comprobar los valores de SEGMENTO y la presencia del registro NULL), validando posteriormente el conteo de la vista y ejecutando incidente8 INC-808 verificar.*
- **Causa raíz:La vista U8.V_CAMPANA filtraba con WHERE segmento NOT IN (SELECT segmento FROM u8.segmento_vetado), y U8.SEGMENTO_VETADO contenía una fila con SEGMENTO IS NULL; en SQL, la lógica de tres valores hace que NOT IN con un NULL en la subconsulta devuelva UNKNOWN para todas las filas y deje vacía la campaña.**
- **Arreglo aplicado (órdenes exactas) y por qué ese:Se reescribió la vista U8.V_CAMPANA usando NOT EXISTS (junto con c.segmento IS NOT NULL) en lugar de NOT IN, porque NOT EXISTS evalúa de forma segura la existencia de coincidencia sin que el NULL de U8.SEGMENTO_VETADO anule el resultado y sin necesidad de borrar datos de la tabla de vetados**
- **Verificación (archivo de evidencia con todo OK):== EVIDENCIA alumno=E022 hora=2026-12-15T11:45:22Z origen=t8/INC-808_verificar
== EVIDENCIA contenedor=8b616689b839 dbid=1509902213 arranque=2026-12-15T11:05:45 scn=7374588**
- **Prevención (qué evitaría que se repita) y qué precio aceptas:Evitar el uso de NOT IN sobre columnas o subconsultas que puedan contener valores NULL—sustituyéndolo por NOT EXISTS o filtrando explícitamente IS NOT NULL—y aplicar validaciones/restricciones de integridad o revisiones de código en vistas impide que un dato NULL vacíe campañas o informes. El precio aceptado es escribir consultas un poco más largas y explícitas (NOT EXISTS y comprobación de IS NOT NULL), lo que puede requerir algo más de atención en la revisión de SQL, a cambio de evitar resultados vacíos silenciosos cuando entran datos incompletos.**


## Parte E · Reflexión
1. De los once casos ★, ¿cuál se parece más a algo que hayas visto en una aplicación real o en tus prácticas? ¿Qué harías distinto ahora?

El caso de bloqueos de filas (enq: TX - row lock contention por sesiones abiertas/inactivas que retienen una transacción sin confirmar, como el escenario base de C01 en INC-801) es el que más se parece a lo que he visto en las prácticas de clase y en proyectos de asignatura donde varias peticiones o terminales tocan los mismos registros de una tabla. Antes, cuando algo se quedaba colgado en una prueba o aplicación de práctica, tendía a reiniciar el servicio o el contenedor de golpe sin mirar quién estaba bloqueando ni cuánto llevaba inactivo. Ahora haría distinto empezar siempre por revisar el árbol de bloqueos y las vistas dinámicas (V$SESSION, V$LOCK) para identificar la sesión bloqueadora raíz, comprobar su estado real y su tiempo de inactividad antes de cortar nada, y configurar parámetros o controles de sesión (como MAX_IDLE_BLOCKER_TIME) para que una sesión olvidada no paralice al resto.

2. Un caso sin ★ (C07, C08, C10 o C11) que hayas hecho y qué aprendiste de él (opcional, cuenta para la certificación).

De los casos sin ★ (C07, C08, C10 o C11), he trabajado C07 (el del filtro con NOT IN sobre una subconsulta o tabla que contiene un valor NULL, base de INC-808). Aprendí lo traicionero que es NOT IN en SQL cuando hay un NULL en los datos: aunque a simple vista la consulta parezca lógica, la lógica de tres valores hace que la condición devuelva UNKNOWN y deje una vista o consulta vacía (0 filas) sin lanzar ningún error. También aprendí a no "arreglarlo" borrando datos válidos de la tabla solo para que salga el resultado, sino resolviéndolo bien en la consulta con NOT EXISTS y comprobando explícitamente IS NOT NULL cuando corresponda.
