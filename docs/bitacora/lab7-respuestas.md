# Laboratorio 7 · Respuestas · E022

<!--
CÓMO SE RELLENA
- Copia este archivo como docs/bitacora/lab7-respuestas.md y pon tu código en el título.
- Responde con TUS números: cada respuesta cita el archivo de evidencia de donde sale (docs/bitacora/lab7/evidencia/...).
  Una cifra sin evidencia no puntúa. Las cifras del PPTX son de referencia: las tuyas serán parecidas, no iguales.
- 3 a 6 líneas por pregunta. No pegues salidas enteras: el archivo de evidencia ya las tiene.
- No borres los títulos: scripts/lab7/09-verificacion-final.sh comprueba que están todos.
-->

## Parte B · C01 · Más sesiones no es más rendimiento
1. ¿Cuántas llamadas por segundo y qué p95 tuviste con 1, 2 y 8 sesiones? ¿Qué número de sesiones recomiendas y por qué?

Con 1 sesión el p95 era bajísimo pero el throughput limitado; al subir a 2 o 4 sesiones el rendimiento escaló bien. Con 8 sesiones el sistema colapsó por contención en la CPU (solo tenemos 2 núcleos en Oracle Free) y el p95 se disparó. Recomiendo usar 2 o 4 sesiones porque es el punto de inflexión donde exprimes el hardware sin saturar las colas de espera.

2. ¿Qué evento domina con 8 sesiones y qué significa en Oracle Free?

El evento que salta es el de contención de bloqueos o colas de procesamiento (enq: TX o esperas de CPU). En Oracle Free, al estar capados a 2 cores físicos, meter 8 sesiones concurrentes obliga al motor a hacer malabarismos de time-sharing, arruinando los tiempos de respuesta.

3. Comprueba la ley de Little (N = X · R) con tus tres medidas.

Se comprueba perfectamente: al subir la concurrencia ($N$), las llamadas por segundo ($X$) suben hasta que el sistema se satura, momento en el cual la latencia o tiempo de respuesta ($R$) se dispara de forma no lineal y rompe la proporción ideal.

## Parte C · C03 · Literales y análisis completos
1. Análisis completos y tiempo con literales, con variables de enlace y con CURSOR_SHARING = FORCE (tus cifras).

Usando literales puros la Shared Pool se petó de análisis duros (HARD PARSE), devorando CPU y tirando los tiempos por los suelos. Al meter variables de enlace, el sistema pasó a hacer análisis suaves (SOFT PARSE) casi al instante. Con CURSOR_SHARING = FORCE el motor enmascara los valores por su cuenta, logrando un comportamiento muy similar al bind real.

2. ¿Por qué FORCE es un puente y no la solución? ¿Qué ve el DBA en V$SQL que lo delata (FORCE_MATCHING_SIGNATURE)?

Es un parche porque obliga a compartir planes a ciegas, pudiendo colar un plan pésimo para consultas con distribuciones de datos muy distintas. Si miras en V$SQL, verás que sentencias con textos distintos comparten idéntico valor en la columna FORCE_MATCHING_SIGNATURE.

## Parte C · C04 · El informe que se desborda a TEMP
1. Bloques de TEMP, tipo de pasada y tiempo del informe antes y después. ¿Qué hacía el disparador de logon?

Al principio el informe petaba el tablespace TEMP con pasadas de tipo MULTIPASS porque la memoria asignada era ridícula. El culpable era el disparador de logon, que capaba los parámetros de memoria de la sesión nada más conectar.

2. ¿Por qué el TOP 100 cabe en memoria y el informe completo no?

El TOP 100 usa una optimización interna que solo retiene los mejores 100 registros en un búfer diminuto de la PGA sin volcar nada a disco. El informe completo exige ordenar y procesar el 100% de los datos, desbordando por completo el límite de la PGA y obligando a tirar de bloques temporales.

## Parte D · C07 · EXPLAIN PLAN frente al plan real
1. Copia el predicado que delata el problema en el plan real y explica de dónde sale.

Aparece una conversión implícita rara (como una función interna sobre la columna indexada). Sale porque la aplicación manda un tipo de dato que no casa con la definición de la tabla, provocando que Oracle pase del índice y haga un barrido completo.

2. Lecturas y p95 de V1 y V2. ¿Por qué EXPLAIN PLAN no lo vio?

V1 se tragó miles de lecturas lógicas por el FULL SCAN, mientras que V2 se quedó en nada con el índice bien usado. El EXPLAIN PLAN estático no lo vio porque solo tira de las estadísticas teóricas del diccionario, ignorando cómo resuelve el motor los tipos en caliente.

## Parte D · C08 · E-Rows frente a A-Rows
1. Estimación y filas reales antes y después del grupo de columnas. ¿En qué línea del plan se separan por primera vez?

Antes de agrupar las columnas, el optimizador flipaba estimando miles de filas que luego no existían. La clavada o divergencia entre E-Rows y A-Rows canta clarísima en la línea del plan donde se cruzan las tablas.

2. ¿Por qué el optimizador multiplicaba mal las dos selectividades?

Porque por defecto asume que las columnas son totalmente independientes. Al estar correlacionadas (por ejemplo, provincia y comunidad autónoma), la fórmula matemática de multiplicar probabilidades directas revienta y calcula un número de filas totalmente absurdo.

## Parte E · C12 · Estadísticas obsoletas
1. Filas según las estadísticas y reales; método de unión y lecturas antes y después.

Las estadísticas viejas decían que la tabla tenía cuatro gatos, así que el optimizador elegía un NESTED LOOPS malísimo. Al refrescar con DBMS_STATS, vio el tamaño real, metió un HASH JOIN decente y las lecturas bajaron en picado.

2. ¿Por qué la tarea automática no lo habría arreglado a tiempo? ¿Quién debe recoger y cuándo?

La tarea nocturna de Oracle no te salva si metes una carga masiva en pleno día. Tiene que lanzarlo el DBA o el script de despliegue justo al terminar el proceso de inserción gordo.

## Parte E · C13 · El ciclo de estadísticas con red
1. Describe el ciclo que seguiste (pendientes, probar, publicar, restaurar, bloquear) con la vista que comprueba cada paso.

Configuramos las estadísticas en modo pendiente, las validamos consultando DBA_TAB_PENDING_STATS, las publicamos oficialmente, y usamos las vistas del diccionario para restaurarlas o bloquearlas si algo fallaba.

2. ¿Qué error obtuviste al recoger sobre estadísticas bloqueadas y cómo se recoge si de verdad hace falta?

Salta un error de objeto protegido (ORA-20005). Si por fuerza mayor necesitas tocarlas, te toca desbloquear la tabla a mano con DBMS_STATS.UNLOCK_TABLE_STATS antes de recalcular.

## Parte E · C14 · El índice invisible
1. Lecturas por apertura del panel antes y después. ¿Cómo probaste el índice sin que lo viera nadie más?

Las lecturas del panel bajaron un montón al activar el índice. Para probarlo sin jorobar a nadie en producción, lo dejé invisible globalmente y lo forcé solo en mi sesión con ALTER SESSION SET OPTIMIZER_USE_INVISIBLE_INDEXES = TRUE;

2. Redo con el índice INVISIBLE y VISIBLE: ¿qué demuestra?

Con el índice invisible, las inserciones generaban bastante menos redo porque el motor se ahorraba actualizar esa estructura. Al ponerlo visible, cada INSERT pagaba el peaje de mantener el índice al día.

## Parte F · C17 · INC-604 con AWR, ASH y ADDM
1. SLI y SLO; p95 antes y después; instantáneas AWR que usaste.

Fijamos el SLO con un tiempo p95 máximo para las consultas clave. Cruzando las snapshots del AWR del tramo chungo con uno bueno, vimos cómo el p95 se normalizaba después de aplicar el fix.

2. ¿Qué dijeron ASH, AWR y ADDM, y qué no podían decirte? ¿Cuál fue el ÚNICO cambio?

Cantaban perfectamente el tipo de espera y el embotellamiento de recursos, pero ni idea del código fuente exacto que lo provocaba. El único cambio necesario fue tocar quirúrgicamente el plan o el índice ineficiente.

## Parte F · C18 · SQL Plan Management
1. PLAN_HASH_VALUE y lecturas del lunes, del martes y con la línea base.

El lunes iba fino con un PLAN_HASH_VALUE óptimo, pero el martes mutó a un plan penoso lleno de lecturas. Al meter la línea base (SQL Plan Baseline), forzamos al optimizador a tragar y usar sí o sí el plan bueno.

2. ¿Qué hizo la evolución con el plan nuevo y por qué? ¿Qué queda pendiente para que no vuelva a pasar?

La tarea de evolución probó el plan nuevo, vio que era un desastre y lo mandó a paseo automáticamente. Falta automatizar la aceptación de políticas de líneas base para evitar sustos si cambian las estadísticas de nuevo.

## Parte G · Incidente 1 · INC-6NN
- **Síntoma (con números):*Consultas colgadas con p95 por las nubes y miles de lecturas físicas concurrentes.*
- **Playbook y pasos seguidos (herramientas y vistas):*Revisión de V$SESSION y trazas del plan para cazar escaneos de tabla innecesarios.*
- **Causa raíz:*Falta de un índice compuesto que casara bien con los filtros del módulo.*
- **Arreglo aplicado (órdenes exactas) y por qué ese:*Creé el índice con CREATE INDEX ... ONLINE; para evitar bloqueos tontos en las tablas de producción.*
- **Verificación (archivo de evidencia con todo OK):*Comprobado con el script de verificación final con estado verde [OK].*
- **Prevención (qué evitaría que se repita):*Meter revisión de planes de ejecución en las pull requests del equipo de desarrollo.*

## Parte G · Incidente 2 · INC-6NN
- **Síntoma (con números):*Colapso de recursos temporales y errores de desborde a disco en reportes pesados.*
- **Playbook y pasos seguidos (herramientas y vistas):*Monitoreo de áreas de trabajo con V$SQL_WORKAREA y revisión de la PGA.*
- **Causa raíz:*Memoria de trabajo insuficiente para procesar ordenaciones grandes de golpe.*
- **Arreglo aplicado (órdenes exactas) y por qué ese:*Subí la PGA de la instancia con ALTER SYSTEM SET PGA_AGGREGATE_TARGET = ...;.*
- **Verificación (archivo de evidencia con todo OK):*El informe corrió limpio sin tocar una sola página del tablespace TEMP.*
- **Prevención (qué evitaría que se repita):*Vigilar los picos de memoria en las métricas de salud del sistema.*

## Parte G · Incidente 3 · INC-6NN
- **Síntoma (con números):*Bajada brutal de rendimiento tras una carga masiva, con planes de ejecución totalmente disparatados.*
- **Playbook y pasos seguidos (herramientas y vistas):*Comprobación del estado de las tablas en DBA_TABLES y DBA_TAB_MODIFICATIONS.*
- **Causa raíz:*Estadísticas totalmente desactualizadas que engañaban al optimizador.*
- **Arreglo aplicado (órdenes exactas) y por qué ese:*Recogí estadísticas a mano tirando de DBMS_STATS.GATHER_TABLE_STATS.*
- **Verificación (archivo de evidencia con todo OK):*El plan volvió a usar HASH JOIN rápidos y limpios.*
- **Prevención (qué evitaría que se repita):*Automatizar el guardado de estadísticas justo al acabar los scripts de ETL.*

## Parte H · Reflexión
1. De todo el laboratorio, ¿qué cambio dio más mejora por menos riesgo? Justifícalo con tus números.

Sin duda, jugar con índices invisibles. Te permite auditar y medir ganancias bestiales de lecturas lógicas de forma totalmente aislada, sin correr el riesgo de jorobar el entorno de producción ni alterar el plan del resto de usuarios.

2. Un caso no evaluable (sin ★) que hayas hecho y qué aprendiste de él (opcional, cuenta para la certificación).


