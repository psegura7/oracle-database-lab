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
2. ¿Quién sufre el error y quién lo provoca? ¿Por qué RETENTION GUARANTEE no es gratis?

## Parte C · C06 · ORA-30036
1. Bloques y MB de undo que necesitaba la carga (USED_UBLK) y tamaño del undo cuando falló.
2. ¿Qué pasaría con la atomicidad si partieras la carga en lotes con COMMIT? ¿Cuándo lo aceptarías?

## Parte C · C12 · Recuperación de la instancia
1. ¿Qué valores tenían las cuentas 1 y 2 tras la caída y por qué una sobrevive y la otra no? Copia las líneas del alert log que lo prueban.
2. ¿Qué parte hace el roll forward (redo) y qué parte el rollback (undo)? ¿Por qué no hubo que restaurar nada?

## Parte C · C15 · Flashback, undo temporal y cambio de undo
1. SCN anotado, filas de la cuenta 77 antes del borrado, después y recuperadas con AS OF SCN. ¿Hasta cuándo habrías podido recuperarlas?
2. Redo generado por la carga en la tabla temporal con TEMP_UNDO_ENABLED = FALSE y = TRUE. Al cambiar UNDO_TABLESPACE, ¿qué estado tenían los segmentos del undo antiguo y del nuevo?

## Parte D · Incidente 1 · INC-8NN
- **Síntoma (con números):**
- **Pasos del PB-8 seguidos (herramientas y vistas):**
- **Causa raíz:**
- **Arreglo aplicado (órdenes exactas) y por qué ese:**
- **Verificación (archivo de evidencia con todo OK):**
- **Prevención (qué evitaría que se repita) y qué precio aceptas:**

## Parte D · Incidente 2 · INC-8NN
- **Síntoma (con números):**
- **Pasos del PB-8 seguidos (herramientas y vistas):**
- **Causa raíz:**
- **Arreglo aplicado (órdenes exactas) y por qué ese:**
- **Verificación (archivo de evidencia con todo OK):**
- **Prevención (qué evitaría que se repita) y qué precio aceptas:**

## Parte E · Reflexión
1. De los once casos ★, ¿cuál se parece más a algo que hayas visto en una aplicación real o en tus prácticas? ¿Qué harías distinto ahora?
2. Un caso sin ★ (C07, C08, C10 o C11) que hayas hecho y qué aprendiste de él (opcional, cuenta para la certificación).
