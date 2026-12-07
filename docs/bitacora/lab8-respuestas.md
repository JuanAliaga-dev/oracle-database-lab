# Laboratorio 8 · Respuestas · E002

## Parte B · C01 · La sesión bloqueadora

1. En el árbol de `t8 bloqueos`, ¿quién bloqueaba, en qué estado (STATUS) y cuántos segundos llevaba así? ¿Cuántas sesiones esperaban y qué evento?

La sesión bloqueadora era la SID 18, SERIAL# 50626, en estado INACTIVE durante 16 segundos. Había tres sesiones esperando (64, 224 y 227) con el evento enq: TX - row lock contention. La sesión mantenía una transacción abierta sobre la cuenta 1.

Evidencia: `docs/bitacora/lab8/evidencia/casos/20261207T100456Z_C01_diagnosticar.txt`.

2. ¿Por qué no se arregla subiendo el aislamiento ni reiniciando la base? ¿Qué hace MAX_IDLE_BLOCKER_TIME y qué valor pusiste?

Aumentar el aislamiento no libera los bloqueos de una transacción abierta. Reiniciar la instancia sería una medida desproporcionada que afectaría al resto de usuarios. MAX_IDLE_BLOCKER_TIME permite terminar sesiones inactivas que bloquean a otras. Se configuró a 5 minutos.

Evidencia: `docs/bitacora/lab8/evidencia/casos/20261207T100717Z_C01_solucionar.txt`.

## Parte B · C02 · El interbloqueo (ORA-00060)

1. Copia las dos filas del grafo (*deadlock graph*) y explica qué tenía y qué pedía cada sesión.

    TX-0008000E-00000343-CE1992F3-00000000         84      47     X        25919      85     224           X   3807
    TX-0006000E-0000030F-CE1992F3-00000000         85     224     X         3807      84      47           X  25919

La sesión 47 tenía un bloqueo exclusivo sobre un recurso y solicitaba el que poseía la sesión 224. Esta segunda sesión solicitaba a su vez el recurso de la primera, formando un ciclo de espera.

Evidencia: `docs/bitacora/lab8/evidencia/casos/20261207T100757Z_C02_diagnosticar.txt`.

2. ¿Qué deshizo Oracle exactamente (la sentencia o la transacción)? ¿Por qué el orden fijo de bloqueo lo evita?

Oracle detectó el ciclo y deshizo la sentencia de una de las sesiones, devolviendo ORA-00060. La aplicación realizó posteriormente el rollback de su transacción. Bloquear las cuentas siempre en orden ascendente evita la dependencia circular. Tras el arreglo, ambas transferencias terminaron correctamente, con saldos de 1010 y 990.

Evidencias: `docs/bitacora/lab8/evidencia/casos/20261207T100755Z_C02_provocar.txt` y `docs/bitacora/lab8/evidencia/casos/20261207T101006Z_C02_validar.txt`.

## Parte B · C03 · La clave ajena sin índice

1. ¿Qué evento y qué petición (REQUEST) tenía el DELETE en 26ai, y sobre qué tabla apuntaba ROW_WAIT_OBJ#?

La sesión 162 esperaba a la sesión 47 mediante el evento enq: TX - row lock contention, solicitando modo S(4). ROW_WAIT_OBJ# apuntaba a MOVIMIENTO, aunque el DELETE se realizaba sobre CUENTA. La causa era la clave ajena FK_MOV_CUENTA sin índice.

Evidencia: `docs/bitacora/lab8/evidencia/casos/20261207T101036Z_C03_diagnosticar.txt`.

2. Tiempo del DELETE antes y después del índice. ¿Por qué creaste el índice ONLINE?

Antes del arreglo se observaron 4 segundos de espera mientras el DELETE seguía bloqueado. Después de crear IX_MOV_CUENTA, el DELETE tardó 0,00 segundos. La creación ONLINE tardó 0,45 segundos y permite mantener el DML concurrente durante gran parte de la construcción del índice.

Evidencias: `docs/bitacora/lab8/evidencia/casos/20261207T101034Z_C03_entender.txt`, `docs/bitacora/lab8/evidencia/casos/20261207T101129Z_C03_solucionar.txt` y `docs/bitacora/lab8/evidencia/casos/20261207T101136Z_C03_validar.txt`.

## Parte B · C04 · La actualización perdida

1. Saldo esperado y saldo obtenido. Dibuja (en texto) la secuencia de lecturas y escrituras que pierde el ingreso.

El saldo esperado era 1300, pero se obtuvieron 1100.
I1 lee 1000, I2 lee 1000 e I3 lee 1000.
I1 escribe 1100, I2 escribe 1100 e I3 escribe 1100.
Cada sesión sobrescribe el resultado anterior, perdiéndose dos ingresos de 100 sin que se produzca ningún error en los ingresos.

Evidencia: `docs/bitacora/lab8/evidencia/casos/20261207T101219Z_C04_entender.txt`.

2. Compara SELECT ... FOR UPDATE, UPDATE atómico y control optimista con versión: qué ganas y qué pierdes con cada uno.

SELECT FOR UPDATE protege la lectura bloqueando la fila, pero serializa las operaciones. En el laboratorio los tres ingresos tardaron 3 segundos. UPDATE saldo = saldo + importe evita la lectura previa y simplifica las sumas concurrentes. El control optimista comprueba una versión antes de actualizar y requiere reintentos si otro usuario modificó la fila.

Evidencia: `docs/bitacora/lab8/evidencia/casos/20261207T101249Z_C04_validar.txt`.

## Parte B · C09 · ORA-00054 y la cola de pagos

1. ¿Qué sesión, MODULE/ACTION y modo (LOCKED_MODE) tenía la tabla cuando falló el ALTER TABLE? ¿Cuánto valía DDL_LOCK_TIMEOUT?

La sesión SID 64, con MODULE L8-C09 y ACTION cobros, mantenía bloqueada PAGO_PENDIENTE en modo RX(3). Estaba INACTIVE durante 4 segundos. DDL_LOCK_TIMEOUT valía 0, por lo que el ALTER TABLE falló inmediatamente.

Evidencia: `docs/bitacora/lab8/evidencia/casos/20261207T101341Z_C09_diagnosticar.txt`.

2. ¿Qué filas cogió el segundo cobrador con SKIP LOCKED y cuántos segundos esperó el ALTER TABLE con DDL_LOCK_TIMEOUT = 60? ¿Qué diferencia hay entre NOWAIT, WAIT n y SKIP LOCKED?

El segundo cobrador obtuvo los pagos 3, 4, 5 y 6, evitando los pagos 1 y 2 bloqueados. El ALTER TABLE tardó 5,10 segundos con DDL_LOCK_TIMEOUT = 60. NOWAIT falla inmediatamente, WAIT n espera hasta n segundos y SKIP LOCKED omite las filas bloqueadas.

Evidencia: `docs/bitacora/lab8/evidencia/casos/20261207T101413Z_C09_solucionar.txt`.

## Parte B · C13 · SAVEPOINT y LOCK TABLE

1. Saldos de 501, 502 y 503 antes y después del arreglo. ¿Qué deshace ROLLBACK TO SAVEPOINT, qué deja y por qué la transacción sigue abierta?

Antes del arreglo los saldos eran 1000, 1000 y 0. Después fueron 900, 1100 y 0. ROLLBACK TO SAVEPOINT deshace los cambios posteriores al punto de guardado y conserva los anteriores. La transacción sigue abierta hasta ejecutar COMMIT o ROLLBACK completo.

Evidencias: `docs/bitacora/lab8/evidencia/casos/20261207T095907Z_C13_entender.txt` y `docs/bitacora/lab8/evidencia/casos/20261207T100001Z_C13_validar.txt`.

2. ¿Por qué S2, que ya esperaba la fila 502, siguió esperando tras el ROLLBACK TO, y S3 sí la obtuvo? ¿Qué modo TM tenía la tabla y por qué SHARE NOWAIT dio ORA-00054 y ROW SHARE no?

S2 (SID 210) seguía esperando a S1 (SID 223) porque ya estaba esperando a su transacción. S3 pudo bloquear la fila 502 porque ROLLBACK TO había liberado ese bloqueo. CUENTA tenía un bloqueo TM RX(3), incompatible con SHARE, que produjo ORA-00054, pero compatible con ROW SHARE.

Evidencia: `docs/bitacora/lab8/evidencia/casos/20261207T095924Z_C13_diagnosticar.txt`.

## Parte B · C14 · Lectura consistente del cuadre

1. DIFERENCIA con READ COMMITTED, con SERIALIZABLE y con READ ONLY. ¿Por qué cambia, si cada consulta es consistente por sí sola?

Con READ COMMITTED la diferencia fue 500, mientras que con SERIALIZABLE y READ ONLY fue 0. READ COMMITTED proporciona una imagen consistente al comienzo de cada sentencia. Los otros dos modos mantienen la misma imagen durante toda la transacción, sin incorporar el ingreso concurrente en el informe.

Evidencias: `docs/bitacora/lab8/evidencia/casos/20261207T101442Z_C14_entender.txt`, `docs/bitacora/lab8/evidencia/casos/20261207T101447Z_C14_diagnosticar.txt` y `docs/bitacora/lab8/evidencia/casos/20261207T101523Z_C14_validar.txt`.

2. ¿Qué error dio el UPDATE dentro de READ ONLY? ¿Qué precio tiene alargar una transacción de solo lectura (piensa en el undo y en ORA-01555)?

El UPDATE produjo ORA-01456, porque una transacción READ ONLY no permite modificar los datos. Mantener una transacción de lectura durante mucho tiempo exige disponer del undo necesario para reconstruir su imagen inicial. Si se reutiliza ese undo, puede aparecer ORA-01555.

Evidencias: `docs/bitacora/lab8/evidencia/casos/20261207T101447Z_C14_diagnosticar.txt` y `docs/bitacora/lab8/evidencia/casos/20261207T101524Z_C14_observar.txt`.

## Parte C · C05 · ORA-01555

1. Tamaño del undo, AUTOEXTENSIBLE, UNDO_RETENTION y a qué segundo falló el informe. ¿Qué dicen MAXQUERYLEN y SSOLDERRCNT de V$UNDOSTAT?

UNDO_L8 tenía 10 MB, AUTOEXTENSIBLE = NO y UNDO_RETENTION = 900 segundos. El informe falló tras 20,16 segundos, habiendo leído una fila. MAXQUERYLEN era 0 en la muestra y SSOLDERRCNT era 1. La retención ajustada era de 16 segundos, inferior a la duración del informe.

Evidencias: `docs/bitacora/lab8/evidencia/casos/20261207T101932Z_C05_entender.txt` y `docs/bitacora/lab8/evidencia/casos/20261207T101933Z_C05_diagnosticar.txt`.

2. ¿Quién sufre el error y quién lo provoca? ¿Por qué RETENTION GUARANTEE no es gratis?

El lector recibe ORA-01555 porque necesita versiones antiguas que ya no están disponibles debido a la reutilización del undo generado por los escritores. RETENTION GUARANTEE protege el undo no expirado, pero puede provocar falta de espacio para nuevas transacciones y ORA-30036. Se amplió el undo a 200 MB y la retención a 1800 segundos.

Evidencia: `docs/bitacora/lab8/evidencia/casos/20261207T102045Z_C05_validar.txt`.

## Parte C · C06 · ORA-30036

1. Bloques y MB de undo que necesitaba la carga (USED_UBLK) y tamaño del undo cuando falló.

El UPDATE de 200000 filas necesitó 5651 bloques de undo, equivalentes a 44,1 MB. El tablespace inicial tenía solamente 10 MB y no podía crecer. Después de ampliarlo a 200 MB y habilitar AUTOEXTEND, la actualización terminó correctamente.

Evidencias: `docs/bitacora/lab8/evidencia/casos/20261207T102130Z_C06_diagnosticar.txt` y `docs/bitacora/lab8/evidencia/casos/20261207T102207Z_C06_validar.txt`.

2. ¿Qué pasaría con la atomicidad si partieras la carga en lotes con COMMIT? ¿Cuándo lo aceptarías?

Cada lote sería una transacción independiente. Si uno fallase, los anteriores quedarían confirmados y se perdería la atomicidad de la carga completa. Lo aceptaría cuando los lotes fueran independientes y existiese un mecanismo seguro de recuperación o reanudación. Los commits frecuentes también pueden favorecer ORA-01555 en lectores concurrentes.

Evidencia: `docs/bitacora/lab8/evidencia/casos/20261207T102209Z_C06_observar.txt`.

## Parte C · C12 · Recuperación de la instancia

1. ¿Qué valores tenían las cuentas 1 y 2 tras la caída y por qué una sobrevive y la otra no? Copia las líneas del alert log que lo prueban.

Tras la recuperación, la cuenta 1 conservó 1111 porque tenía COMMIT y la cuenta 2 volvió a 1000 porque su modificación a 2222 no estaba confirmada. El alert log registró:

    10:23:20 Started redo application at
    10:23:21 Completed redo application of 61.48MB
    10:23:21 Completed crash recovery at

Evidencias: `docs/bitacora/lab8/evidencia/casos/20261207T102326Z_C12_solucionar.txt` y `docs/bitacora/lab8/evidencia/casos/20261207T102329Z_C12_validar.txt`.

2. ¿Qué parte hace el roll forward (redo) y qué parte el rollback (undo)? ¿Por qué no hubo que restaurar nada?

El roll forward reaplica mediante redo los cambios necesarios, incluidos los de transacciones no confirmadas. El rollback utiliza undo para deshacer las transacciones pendientes. No fue necesario restaurar una copia porque solo cayó la instancia y los ficheros de la base seguían disponibles.

Evidencia: `docs/bitacora/lab8/evidencia/casos/20261207T102331Z_C12_observar.txt`.

## Parte C · C15 · Flashback, undo temporal y cambio de undo

1. SCN anotado, filas de la cuenta 77 antes del borrado, después y recuperadas con AS OF SCN. ¿Hasta cuándo habrías podido recuperarlas?

El SCN anotado fue 11470562. Antes del borrado había 20 movimientos, después quedaron 0 y mediante AS OF SCN se recuperaron los 20. La retención configurada era de 900 segundos, pero la recuperación dependía de que el undo necesario siguiera disponible, sin una garantía temporal exacta.

Evidencias: `docs/bitacora/lab8/evidencia/casos/20261207T102416Z_C15_diagnosticar.txt` y `docs/bitacora/lab8/evidencia/casos/20261207T102702Z_C15_validar.txt`.

2. Redo generado por la carga en la tabla temporal con TEMP_UNDO_ENABLED = FALSE y = TRUE. Al cambiar UNDO_TABLESPACE, ¿qué estado tenían los segmentos del undo antiguo y del nuevo?

Con FALSE se generaron 124708 bytes de redo y con TRUE solamente 280 bytes, una reducción aproximada del 99,78 %. Al cambiar a UNDO_L8B, sus 10 segmentos estaban ONLINE y los 10 segmentos de UNDOTBS1 estaban OFFLINE. No se observó PENDING OFFLINE en la ejecución.

Evidencia: `docs/bitacora/lab8/evidencia/casos/20261207T102416Z_C15_diagnosticar.txt`.

## Parte D · Incidente 1 · INC-807

- **Síntoma (con números):** El mantenimiento fallaba con ORA-00054. ESTADO tenía longitud 10 y debía ampliarse a 14. Existía una sesión bloqueadora.
- **Pasos del PB-8 seguidos (herramientas y vistas):** Se reprodujo el error ejecutando el mantenimiento. Se utilizó t8 locks PAGO_PENDIENTE y t8 transacciones para identificar la sesión 176, SERIAL# 40969, con bloqueo TM RX(3), TX X(6) y estado INACTIVE.
- **Causa raíz:** Una transacción de cobros permanecía abierta sin confirmar. El bloqueo llevaba 534 segundos cuando se comprobó por última vez.
- **Arreglo aplicado (órdenes exactas) y por qué ese:** Primero se ejecutó ALTER SESSION SET ddl_lock_timeout = 60 y se reintentó ALTER TABLE pago_pendiente MODIFY (estado VARCHAR2(14)). El intento falló. Después se ejecutó t8 matar 176 y se comprobó la liberación del bloqueo. Finalmente se volvió a ejecutar el script /tmp/t8/mantenimiento_807.sql correctamente como U8. Se terminó únicamente la sesión simulada bloqueadora, sin reiniciar Oracle.
- **Verificación (archivo de evidencia con todo OK):** `docs/bitacora/lab8/evidencia/incidentes/20261207T103834Z_INC-807_verificar.txt`. Longitud de ESTADO = 14 y sesiones bloqueadoras = 0.
- **Prevención (qué evitaría que se repita) y qué precio aceptas:** Mantener transacciones cortas, gestionar correctamente COMMIT y ROLLBACK, configurar tiempos de espera y coordinar el mantenimiento. En producción, finalizar una sesión de cobros requiere valorar la pérdida de operaciones pendientes y disponer de un mecanismo de reintento.

Evidencia inicial: `docs/bitacora/lab8/evidencia/incidentes/20261207T102826Z_INC-807_verificar.txt`.

## Parte D · Incidente 2 · INC-804

- **Síntoma (con números):** ORA-01555 en el informe de cierre tras leer una fila. Los informes pueden durar 22 minutos (1320 segundos), pero UNDO_RETENTION era 300 segundos.
- **Pasos del PB-8 seguidos (herramientas y vistas):** Se utilizaron t8 undo, t8 parametros y t8 alert 15 ORA-01555. Se comprobó UNDO_L8 con 10 MB, sin autoextensión, retención ajustada de 56 segundos y SSOLDERRCNT = 1.
- **Causa raíz:** El undo tenía un tamaño fijo insuficiente y una retención inferior a la duración máxima del informe. Los escritores reutilizaban versiones necesarias para la lectura consistente.
- **Arreglo aplicado (órdenes exactas) y por qué ese:** En FREEPDB1 se ejecutó ALTER DATABASE DATAFILE sobre el fichero de UNDO_L8 con RESIZE 200M y AUTOEXTEND ON NEXT 50M MAXSIZE 2G. También se ejecutó ALTER SYSTEM SET undo_retention = 1800. Se aumentaron el espacio y la retención, dejando margen respecto a los 22 minutos requeridos.
- **Verificación (archivo de evidencia con todo OK):** `docs/bitacora/lab8/evidencia/incidentes/20261207T110247Z_INC-804_verificar.txt`. El informe leyó 200000 filas con los lotes en marcha y la configuración superó las comprobaciones.
- **Prevención (qué evitaría que se repita) y qué precio aceptas:** Monitorizar V$UNDOSTAT, la duración de las consultas y la generación de undo. Dimensionar los ficheros con margen y permitir autoextensión controlada. Se acepta mayor consumo de almacenamiento a cambio de mantener la consistencia de las consultas largas.

Evidencia inicial: `docs/bitacora/lab8/evidencia/incidentes/20261207T105841Z_INC-804_verificar.txt`.

## Parte E · Reflexión

1. De los once casos ★, ¿cuál se parece más a algo que hayas visto en una aplicación real o en tus prácticas? ¿Qué harías distinto ahora?

El C04 me parece especialmente relevante para el desarrollo de aplicaciones informáticas. Cuando varios usuarios modifican simultáneamente un dato compartido, leer y escribir un valor calculado sin controlar la concurrencia puede provocar inconsistencias sin generar errores. Ahora utilizaría actualizaciones atómicas cuando fuera posible y aplicaría bloqueos o control optimista cuando necesitara una lectura previa.

2. Un caso sin ★ (C07, C08, C10 o C11) que hayas hecho y qué aprendiste de él (opcional, cuenta para la certificación).

No he realizado casos opcionales. He centrado el laboratorio en los once casos obligatorios y los dos incidentes personalizados.
