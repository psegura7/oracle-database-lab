## INC-601 · Bloqueo de sesión en ficha de alumno por contención de filas (TX)
- Detección: 14:23 UTC · Secretaría (Ana García) avisó mediante llamada indicando que la pantalla se quedaba colgada al guardar la ficha del alumno 101.
- Impacto: El usuario de secretaría no pudo guardar registros en la tabla `ACA_ESTUDIANTES` durante varios minutos, bloqueando su operativa en la PDB `FREEPDB1`.
- Diagnóstico: Se ejecutó el script de diagnóstico y se identificó que la sesión SID 224 (`ANA_GARCIA`, módulo `secretaria`) estaba en espera `enq: TX - row lock contention` sobre la fila 5, bloque 781 de la tabla `ACA_ESTUDIANTES`, siendo bloqueada por la sesión SID 177 (`APP_ACADEMIA`, módulo `matriculas`, en estado `Idle` con un bloqueo activo sobre la fila).
- Causa raíz: Contención de transacciones concurrentes (bloqueo de tipo fila `TX`) en la misma fila de la tabla de estudiantes debido a un proceso de cierre de periodo colgado o abierto previamente por el módulo de matrículas.
- Intervención: Análisis del bloqueador y finalización de la sesión bloqueadora mediante comandos de gestión de sesiones de Oracle (o liberación del proceso inactivo) para permitir que la transacción de secretaría concluyera con éxito.
- Validación: Se comprobó mediante la consulta de bloqueos y el flujo del consumidor en secretaría que la sesión desbloqueó la fila y la ficha del alumno 101 se guardó correctamente.
- Acción preventiva: Revisar los tiempos de inactividad y timeouts en el módulo de matrículas (`matriculas`) para evitar bloqueos prolongados en tablas críticas de gestión académica.

## INC-602 · Error de conexión ORA-12514 por servicio no registrado en el Listener
- Detección: 14:23 UTC · Equipo de matrículas avisó por mensaje indicando que ninguna instancia de la aplicación conectaba y aparecía el error `ORA-12514`.
- Impacto: Corte total de conectividad externa de los clientes y aplicaciones hacia la base de datos durante el tiempo que duró la incidencia.
- Diagnóstico: Se revisó el estado de los servicios mediante la comprobación de arranque, detectando que aunque la PDB `FREEPDB1` estaba abierta (`SI`), el servicio de aplicación `academia_app` no estaba registrado o activo correctamente para las peticiones de red.
- Causa raíz: Desincronización o falta de registro dinámico/estático del servicio de la aplicación en el listener de Oracle tras un reinicio o cambio operativo.
- Intervención: Se forzó el registro del servicio o se reinició la publicación del servicio afectado para que el listener volviera a aceptarlo.
- Validación: Se comprobó mediante prueba de conexión de la aplicación que el error `ORA-12514` desapareció y las peticiones volvieron a enrutarse con éxito.
- Acción preventiva: Incluir comprobaciones periódicas del estado del listener y de los servicios asociados (`lsnrctl services`) en el checklist rutinario de turnos.

## INC-602 (INC-603) · Bloqueo de cuenta APP_ACADEMIA por intentos fallidos (ORA-28000)
- Detección: 14:23 UTC · Equipo de matrículas reportó que tras el despliegue de las 21:00 la aplicación devolvía `ORA-28000` al intentar autenticarse, sin haber cambiado la contraseña.
- Impacto: Imposibilidad absoluta de acceso para el usuario de la aplicación `APP_ACADEMIA` debido al bloqueo de seguridad de la cuenta.
- Diagnóstico: Se consultó la vista de administración de cuentas de usuario y se verificó que la cuenta `APP_ACADEMIA` se encontraba en estado `LOCKED` debido a superación de intentos fallidos (asociado al script trimestral de bajas ejecutado en el turno de tarde).
- Causa raíz: Ejecución de procesos automatizados de mantenimiento o cambios en políticas que desencadenaron bloqueos de seguridad por credenciales erróneas consecutivas.
- Intervención: Se desbloqueó la cuenta y se restablecieron los parámetros de acceso mediante la sentencia de alteración del usuario: `ALTER USER APP_ACADEMIA ACCOUNT UNLOCK;`.
- Validación: Se validó mediante intento de conexión con la credencial correcta que el estado pasó a `OPEN` y la aplicación accedió sin errores.
- Acción preventiva: Coordinar los mantenimientos y scripts trimestrales de bajas con los ciclos de rotación de credenciales para evitar bloqueos involuntarios en cuentas de servicio críticas.
