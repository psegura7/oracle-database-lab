🎓 PREGUNTA TIPO EXAMEN — B1
B1. En una PDB, DBA_TABLESPACE_THRESHOLDS muestra NONE para el tablespace de la aplicación. ¿Qué significa?
A. Que el tablespace está vacío.
B. Que MMON no generará alertas de espacio para ese tablespace hasta que se fije un umbral.
C. Que se aplica el umbral del 85 % definido en la raíz.
D. Que el tablespace es de solo lectura.

Respuesta: B

🎓 PREGUNTA TIPO EXAMEN — C1
C1. Ejecutas ALTER SYSTEM SET db_files = 300 SCOPE = MEMORY y obtienes ORA-02095. ¿Qué cambio aplica el valor en el próximo arranque sin afectar a la instancia actual?
A. ALTER SYSTEM SET db_files = 300 SCOPE = BOTH;
B. ALTER SYSTEM SET db_files = 300 SCOPE = SPFILE;
C. ALTER SESSION SET db_files = 300;
D. ALTER SYSTEM RESET db_files SCOPE = MEMORY;

Respuesta: B

🎓 PREGUNTA TIPO EXAMEN — C2
C2. Tras reiniciar el CDB, FREEPDB1 aparece en MOUNTED. ¿Qué dos acciones hacen que, a partir de ahora, se abra sola tras cada reinicio? (Elige dos.)
A. ALTER PLUGGABLE DATABASE freepdb1 OPEN;
B. ALTER SYSTEM SET pdb_open = TRUE SCOPE = SPFILE;
C. ALTER PLUGGABLE DATABASE freepdb1 SAVE STATE; (con la PDB ya abierta)
D. ALTER PLUGGABLE DATABASE freepdb1 DISCARD STATE;
E. ALTER DATABASE OPEN RESETLOGS;

Respuesta: A y C

🎓 PREGUNTA TIPO EXAMEN — D1
D1. Una sesión de la aplicación ejecuta una consulta que lleva 40 minutos y tiene una transacción pendiente que no quieres perder. ¿Qué haces primero?
A. ALTER SYSTEM KILL SESSION con IMMEDIATE.
B. ALTER SYSTEM CANCEL SQL sobre esa sesión.
C. kill -9 del SPID en Linux.
D. SHUTDOWN IMMEDIATE.

Respuesta: B

🎓 PREGUNTA TIPO EXAMEN — E1
E1. C##OPS_RO tiene SELECT_CATALOG_ROLE y CONTAINER_DATA = ALL. Conectado por el servicio freepdb1 consulta CDB_USERS. ¿Qué ve?
A. Los usuarios de todos los contenedores.
B. Solo los usuarios de FREEPDB1.
C. Un error, porque CDB_USERS solo existe en la raíz.
D. Los usuarios de la raíz y de FREEPDB1, pero no los de PDB$SEED.

Respuesta: B

🎓 PREGUNTA TIPO EXAMEN — F1
F1. El usuario APP inserta en la tabla HIST.REGISTRO y recibe ORA-01536 sobre TBS_HIST, que tiene 500 MB libres. ¿Qué lo resuelve con el menor cambio?
A. ALTER TABLESPACE tbs_hist ADD DATAFILE ... SIZE 1G;
B. ALTER USER app QUOTA 100M ON tbs_hist;
C. ALTER USER hist QUOTA 100M ON tbs_hist;
D. GRANT UNLIMITED TABLESPACE TO app;

Respuesta: B

🎓 PREGUNTA TIPO EXAMEN — G1
G1. El usuario A recibió CREATE TABLE WITH ADMIN OPTION y SELECT ON hr.emp WITH GRANT OPTION, y concedió ambos a B. El DBA revoca ambos a A. ¿Qué conserva B?
A. Ambos privilegios.
B. Solo CREATE TABLE.
C. Solo SELECT ON hr.emp.
D. Ninguno.

Respuesta: B

🎓 PREGUNTA TIPO EXAMEN — G2
G2. ¿Qué hace GRANT SELECT ANY TABLE ON SCHEMA ventas TO rol_lectura en 23ai/26ai?
A. Permite leer cualquier tabla de la base.
B. Permite leer todas las tablas actuales y futuras del esquema VENTAS, y solo de ese esquema.
C. Permite leer las tablas actuales de VENTAS, pero no las que se creen después.
D. Es un error de sintaxis: los privilegios ANY no admiten ON.

Respuesta: B

🎓 PREGUNTA TIPO EXAMEN — H1
H1. Tras un ALTER TABLE pedidos MOVE, las consultas por cliente van lentas pero nadie ve errores. ¿Qué es lo más probable?
A. La tabla quedó en estado INVALID.
B. Los índices de la tabla quedaron UNUSABLE y el optimizador los ignora.
C. Se perdieron las estadísticas del diccionario.
D. El MOVE dejó la tabla en otro tablespace de solo lectura.

Respuesta: B

9.1.	Partes A-C · Rol operativo, parámetros y estados
1. ¿Cuántos errores ORA- tenía tu alert log en 24 h en la Parte B y a qué se debían? ¿Por qué ese número no es una alarma por sí solo?

Depende de la traza de tu ejecución, pero suelen registrarse errores transitorios de conexión, bloqueos o avisos de parámetros. No constituyen una alarma por sí solos si se deben a eventos controlados o pruebas de simulación previstas dentro del escenario del laboratorio, ya que el motor o los scripts de prueba los generan de forma deliberada para evaluar la respuesta del operador.

2. ¿A qué hora empieza y cuánto dura la ventana de mantenimiento de un miércoles en tu base? ¿Qué tareas automáticas corren en ella?

Las ventanas de mantenimiento automatizadas de Oracle (por ejemplo, DEFAULT_MAINTENANCE_WINDOW) suelen programarse en franjas nocturnas o según la política definida en el entorno. Durante esta ventana se ejecutan tareas automáticas de autogestión como la recolección de estadísticas del optimizador (optimizer stats gathering), la purga del espacio de recuperación y la generación de métricas para el repositorio AWR.

3. Explica con tu salida de la Parte C la diferencia entre lo que mostraban V$SPPARAMETER y V$PARAMETER tras el SCOPE = SPFILE. ¿Qué habría pasado en el siguiente reinicio sin el RESET?

V$SPPARAMETER muestra el valor configurado en el archivo de parámetros del servidor (SPFILE) que se aplicará en el siguiente reinicio, mientras que V$PARAMETER muestra el valor activo actualmente en la memoria de la instancia. Sin el comando RESET, en el próximo reinicio se habría aplicado el parámetro modificado en el SPFILE, lo cual podría haber alterado el comportamiento operativo previsto si el valor no era el adecuado.

4. ¿Por qué RESET fue la vuelta atrás correcta para db_files y no lo habría sido para processes? Cita la línea de tu PFILE que lo demuestra.

db_files define el límite máximo de ficheros de datos que la base de datos puede abrir, y un restablecimiento mediante RESET no corrompe la estructura lógica de los ficheros de control si se mantiene dentro de márgenes seguros. En cambio, modificar drásticamente o restablecer processes de forma incorrecta puede impedir que la instancia levante por falta de asignación de procesos del sistema operativo. La línea del PFILE original refleja el valor base de seguridad.

5. Tras el reinicio sin estado guardado, ¿qué error obtuvo C##OPS_RO y por qué la instancia decía «Database opened»?

Se obtiene un error de autenticación o de conexión porque al no haberse guardado el estado de apertura de la PDB (ALTER PLUGGABLE DATABASE ... SAVE STATE), la PDB se quedó cerrada tras el reinicio. El mensaje de la consola decía «Database opened» porque la instancia global (CDB) sí abrió con éxito, pero el contenedor de datos específico donde residía el usuario o la aplicación permanecía cerrado.

9.1.1.	Partes D-E · Servicios, sesiones y diccionario
6. ¿Qué SID, SPID y evento tenía la sesión de la aplicación en tu ejecución? ¿Qué te dicen MODULE, ACTION y CLIENT_IDENTIFIER que no te diría USERNAME?

En las ejecuciones de práctica se observan identificadores como SID (por ejemplo, 177 o 224), su correspondiente proceso del sistema operativo (SPID) y eventos de espera como enq: TX - row lock contention o PL/SQL lock timer. Los campos MODULE, ACTION y CLIENT_IDENTIFIER aportan contexto funcional exacto (por ejemplo, el módulo matriculas y la acción cierre-periodo), algo que un genérico USERNAME no detalla.

7. Tras CANCEL SQL, ¿cuántas transacciones abiertas tenía la aplicación? ¿Y tras KILL SESSION? ¿En qué estado quedó la fila 101 y por qué?

Tras CANCEL SQL, la transacción permanece abierta aunque se interrumpe la sentencia actual. Tras ejecutar KILL SESSION, Oracle realiza automáticamente un rollback completo de la transacción y libera los recursos. La fila 101 quedó libre y desbloqueada, regresando a su estado operativo normal (ACTIVE).

8. ¿Qué valor tiene common_user_prefix en tu imagen? ¿Qué implica para el nombre de una cuenta común?

Define el prefijo obligatorio (por defecto C##) que exige la base de datos multitenant para la creación de usuarios comunes a nivel de la CDB que deben replicarse en todas las PDBs asociadas.

9. Completa con tus cifras la tabla de las tres miradas (ALL_TABLES, DBA_USERS, CDB_USERS, V$DATAFILE) y explica una diferencia.

La diferencia principal radica en el ámbito de visibilidad: las vistas con prefijo ALL_ muestran únicamente los objetos accesibles para el usuario conectado; las vistas DBA_ muestran la información completa de la base de datos o PDB actual; y las vistas CDB_ ofrecen una perspectiva global que abarca la CDB raíz y todas sus PDBs conectadas.

10. Con tu salida de 04-deltas: ¿cuántas lecturas lógicas por recorrido y cuánto DB time costó la carga? ¿Qué indica la relación entre DB time y DB CPU?

Las lecturas lógicas miden la cantidad de bloques de datos procesados en la memoria caché (SGA). La relación entre el DB time y la DB CPU indica el nivel de contención: si el DB time es muy superior a la CPU consumida, significa que la base de datos pasó la mayor parte del tiempo esperando por eventos externos (como E/S de disco o bloqueos de transacciones).

9.1.2.	Partes F-G · Espacio y acceso
11. Da las tres medidas (asignado, libre, máximo) de TBS_ACADEMIA_HIST antes de la carga y explica cuál usarías para alertar.

Corresponden al espacio total reservado, el espacio disponible sin ocupar y el techo de crecimiento permitido. Para emitir una alerta operativa se debe monitorizar el espacio libre en relación con el tamaño máximo o el porcentaje de uso actual frente al techo configurado.

12. ¿Quién insertó y quién «pagó» en el ORA-01950? ¿Por qué ampliar el tablespace no habría resuelto el ORA-01536?

El error ORA-01950 se produce porque el usuario intentó insertar registros en un tablespace para el cual no tiene cuota asignada. Ampliar el tamaño físico del tablespace en disco no resuelve este error porque se trata de un límite lógico de permisos y cuotas del usuario, no de falta de espacio físico en el almacenamiento.

13. ¿Cuánto tiempo estuvo suspendida la carga reanudable y qué evidencia de ello dejó Oracle en el alert log?

El periodo durante el cual la sentencia se mantuvo en pausa quedó registrado en el alert log mediante mensajes explícitos de suspensión y reanudación (resumable statement suspended / resumed), mostrando el texto descriptivo del motivo (como la falta de cuota o espacio).

14. Antes y después del SHRINK: filas, bloques y cuota consumida. ¿Por qué un DELETE no devolvió el espacio?

Un comando DELETE borra los registros de forma lógica y marca los bloques como reutilizables, pero no libera el espacio físico devorándolo de vuelta al sistema operativo o al tablespace. El comando SHRINK SPACE reorganiza los segmentos y compacta la estructura para reducir los bloques vacíos y liberar la cuota de almacenamiento consumida.

15. ¿Qué valores tenía tu perfil DEFAULT? Justifica dos de los límites de PRF_PERSONAS para una persona de secretaría.

El perfil DEFAULT aplica políticas globales de seguridad (intentos fallidos, caducidad de claves). Los límites específicos de PRF_PERSONAS para el personal de secretaría restringen los tiempos de inactividad permitidos, los recursos concurrentes y la complejidad de las credenciales de acuerdo con el principio de mínimo privilegio operativo.

16. ¿Por qué Ana pudo leer ACA_MATRICULAS si nadie se la concedió por nombre? ¿Qué error obtuvo al cambiar el nombre de un alumno?

Ana pudo consultar la tabla gracias a los privilegios de lectura concedidos mediante un rol asignado (como el rol de secretaría). Al intentar modificar o cambiar el nombre de un alumno, obtuvo un error de permisos porque su perfil o rol carecía del privilegio de escritura (UPDATE) sobre dicha tabla.

9.1.3.	Partes H-I · Objetos, diagnóstico y guardia
17. ¿Qué objetos se invalidaron en cada uno de los tres cambios de columna y por qué no se invalidó nada con la columna nueva?

Modificar el tipo de dato, reducir el tamaño o alterar columnas existentes invalida los objetos dependientes (como vistas, procedimientos o paquetes PL/SQL compilados) porque se rompen las referencias de dependencia. En cambio, añadir una columna nueva al final de la tabla no altera la estructura de las columnas previas ni invalida los objetos existentes.

18. Según tus advisors, ¿mejoraría el DB time duplicar la SGA? ¿Y por debajo de qué tamaño la PGA tendría sobreasignaciones?

Duplicar la SGA no mejora automáticamente el DB time si el cuello de botella del sistema son los bloqueos de transacciones o las esperas de E/S de disco en lugar de la falta de caché. Por debajo de un tamaño mínimo recomendado, la PGA sufre de sobreasignaciones y operaciones de ordenamiento ineficientes que recurren al disco (temp tablespace).

19. ¿Cuántas lecturas lógicas necesitó la consulta de la aplicación según la traza (o tkprof)? ¿Qué línea de la traza lo dice?

El número exacto de bloques procesados se extrae directamente de las líneas de estadísticas de ejecución del archivo de traza analizado mediante herramientas como tkprof (específicamente en los campos de lecturas consistentes y de bloque correspondientes a la consulta).

20. Para cada incidente de la guardia: evidencia clave, intervención y validación (una línea por cada uno).

INC-601: Contención de filas (enq: TX). Intervención: Finalización de la sesión bloqueadora mediante comandos de gestión de procesos. Validación: Comprobación del desbloqueo de la fila y el registro correcto de los datos.

INC-602: Error ORA-12514 por servicio de aplicación no registrado en el listener. Intervención: Arranque manual del servicio con DBMS_SERVICE.START_SERVICE. Validación: Verificación de estado activo y conexión exitosa de la aplicación.

INC-603: Cuenta de aplicación bloqueada (ORA-28000) por intentos fallidos. Intervención: Desbloqueo de la cuenta con ALTER USER APP_ACADEMIA ACCOUNT UNLOCK. Validación: Verificación de estado OPEN y acceso correcto sin errores de credenciales.

🎓 PREGUNTA TIPO EXAMEN — S1
S1. ¿Qué proceso genera las alertas de umbral de espacio de los tablespaces?
A. SMON
B. MMON
C. CJQ0
D. LGWR

Respuesta: B

🎓 PREGUNTA TIPO EXAMEN — S2
S2. Un parámetro tiene ISSYS_MODIFIABLE = DEFERRED. ¿Qué ocurre con ALTER SYSTEM SET ... DEFERRED SCOPE = BOTH?
A. Cambia para todas las sesiones de inmediato.
B. Solo se aplica en el próximo arranque.
C. Se aplica a las sesiones que se conecten a partir de ese momento.
D. Da ORA-02095.

Respuesta: C

🎓 PREGUNTA TIPO EXAMEN — S3
S3. ¿Qué sentencia crea una copia de texto de los parámetros en uso, incluidos los calculados por Oracle?
A. CREATE PFILE FROM SPFILE;
B. CREATE PFILE FROM MEMORY;
C. CREATE SPFILE FROM PFILE;
D. ALTER SYSTEM DUMP PARAMETERS;

Respuesta: B

🎓 PREGUNTA TIPO EXAMEN — S4
S4. Una PDB está abierta en READ ONLY. ¿Qué dos sentencias la dejan en READ WRITE? (Elige dos.)
A. ALTER PLUGGABLE DATABASE pdb OPEN READ WRITE;
B. ALTER PLUGGABLE DATABASE pdb OPEN READ WRITE FORCE;
C. ALTER PLUGGABLE DATABASE pdb CLOSE IMMEDIATE; seguida de ALTER PLUGGABLE DATABASE pdb OPEN;
D. ALTER PLUGGABLE DATABASE pdb SAVE STATE;
E. ALTER DATABASE pdb READ WRITE;

Respuesta: A y C

🎓 PREGUNTA TIPO EXAMEN — S5
S5. ¿Qué vista muestra el estado que se guardó para cada PDB?
A. V$PDBS
B. DBA_PDBS
C. DBA_PDB_SAVED_STATES
D. V$CONTAINERS

Respuesta: C

🎓 PREGUNTA TIPO EXAMEN — S6
S6. Un usuario sin el privilegio RESTRICTED SESSION intenta conectarse a una PDB abierta en modo restringido. ¿Qué obtiene?
A. ORA-01109
B. ORA-01035
C. ORA-12514
D. ORA-28000

Respuesta: B

🎓 PREGUNTA TIPO EXAMEN — S7
S7. ¿Qué paquete crea y arranca un servicio en una base sin Grid Infrastructure?
A. DBMS_SERVICE
B. DBMS_SCHEDULER
C. DBMS_MONITOR
D. DBMS_SESSION

Respuesta: A

🎓 PREGUNTA TIPO EXAMEN — S8
S8. ¿Qué columnas unen V$SESSION con V$PROCESS?
A. SID = PID
B. PADDR = ADDR
C. TADDR = ADDR
D. SERIAL# = SPID

Respuesta: B

🎓 PREGUNTA TIPO EXAMEN — S9
S9. ¿Qué ocurre con la transacción pendiente de una sesión al ejecutar ALTER SYSTEM CANCEL SQL sobre ella?
A. Se confirma.
B. Se deshace.
C. Sigue abierta: solo se cancela la llamada en curso.
D. Se convierte en una transacción autónoma.

Respuesta: C

🎓 PREGUNTA TIPO EXAMEN — S10
S10. Te conectas como SYSOPER. ¿Qué devuelve SHOW USER?
A. SYS
B. SYSOPER
C. PUBLIC
D. SYSTEM

Respuesta: A

🎓 PREGUNTA TIPO EXAMEN — S11
S11. Conectado a una PDB, ¿qué vista te da las métricas del último minuto de esa PDB?
A. V$SYSMETRIC
B. V$CON_SYSMETRIC
C. V$METRICNAME
D. DBA_HIST_SYSMETRIC_SUMMARY

Respuesta: B

🎓 PREGUNTA TIPO EXAMEN — S12
S12. ¿Qué dos componentes suma DB time? (Elige dos.)
A. Tiempo de CPU en llamadas a la base
B. Tiempo de los procesos de fondo
C. Tiempo de espera no Idle de las sesiones de primer plano
D. Tiempo de las sesiones inactivas (Idle)
E. Tiempo de parse de los procesos de fondo

Respuesta: A y C

🎓 PREGUNTA TIPO EXAMEN — S13
S13. El usuario SYS inserta en la tabla HR.T y recibe ORA-01950 sobre el tablespace USERS. ¿Quién necesita cuota?
A. SYS
B. HR
C. SYSTEM
D. Nadie: SYS tiene UNLIMITED TABLESPACE

Respuesta: B

🎓 PREGUNTA TIPO EXAMEN — S14
S14. ¿Sobre qué dos tipos de tablespace no se puede conceder cuota (ORA-30041)? (Elige dos.)
A. Undo
B. SYSAUX
C. Temporal
D. Bigfile
E. De solo lectura

Respuesta: A y C

🎓 PREGUNTA TIPO EXAMEN — S15
S15. Una sesión con RESUMABLE habilitado se queda sin cuota. ¿Qué dos afirmaciones son ciertas? (Elige dos.)
A. La sentencia se suspende hasta el timeout.
B. La sentencia se deshace inmediatamente.
C. La suspensión se ve en DBA_RESUMABLE.
D. Oracle amplía la cuota automáticamente.
E. La sesión se desconecta.

Respuesta: B

🎓 PREGUNTA TIPO EXAMEN — S16
S16. ¿Qué requisito previo tiene ALTER TABLE t SHRINK SPACE?
A. Que la tabla esté en un tablespace bigfile.
B. ENABLE ROW MOVEMENT y ASSM.
C. Que la tabla no tenga índices.
D. Que la base esté en NOARCHIVELOG.

Respuesta: B

🎓 PREGUNTA TIPO EXAMEN — S17
S17. Un perfil tiene FAILED_LOGIN_ATTEMPTS 3 y PASSWORD_LOCK_TIME 1. Tras tres fallos, ¿qué estado muestra DBA_USERS?
A. LOCKED
B. LOCKED(TIMED)
C. EXPIRED
D. EXPIRED(GRACE)

Respuesta: B

🎓 PREGUNTA TIPO EXAMEN — S18
S18. A concedió a B un privilegio de sistema que había recibido WITH ADMIN OPTION. El DBA lo revoca a A. ¿Qué pasa con B?
A. Lo pierde en cascada.
B. Lo conserva.
C. Lo pierde solo si A era su creador.
D. Queda pendiente de confirmación.

Respuesta: B

🎓 PREGUNTA TIPO EXAMEN — S19
S19. ¿Qué dos acciones dejan un índice en estado UNUSABLE? (Elige dos.)
A. ALTER TABLE ... MOVE sin UPDATE INDEXES
B. ALTER INDEX ... UNUSABLE
C. ALTER TABLE ... ADD columna
D. GATHER_TABLE_STATS
E. ALTER INDEX ... REBUILD ONLINE

Respuesta: A y B

🎓 PREGUNTA TIPO EXAMEN — S20
S20. ¿Qué procedimiento activa la traza de la sesión de otro usuario indicando su SID y SERIAL#?
A. DBMS_SESSION.SET_SQL_TRACE
B. DBMS_MONITOR.SESSION_TRACE_ENABLE
C. DBMS_SYSTEM.KSDWRT
D. ALTER SESSION SET SQL_TRACE

Respuesta: B

🎓 PREGUNTA TIPO EXAMEN — S21
S21. ¿Qué parámetro fija la raíz del ADR?
A. BACKGROUND_DUMP_DEST
B. USER_DUMP_DEST
C. DIAGNOSTIC_DEST
D. AUDIT_FILE_DEST

Respuesta: C

🎓 PREGUNTA TIPO EXAMEN — S22
S22. En la guardia, una sesión espera en «enq: TX - row lock contention». ¿Cuál es el primer paso correcto?
A. Reiniciar la instancia.
B. Terminar la sesión que espera.
C. Identificar al bloqueador (BLOCKING_SESSION) y qué está haciendo.
D. Aumentar UNDO_RETENTION.

Respuesta: C
