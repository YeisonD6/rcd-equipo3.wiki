# Declaración Obligatoria de Uso de Inteligencia Artificial (Sección 4.6)

## 1. Herramientas de IA Consultadas
* **ChatGPT / OpenAI Codex (con integración MCP de Cisco Packet Tracer)**
* **Google Gemini (Asistente de programación y documentación en el entorno de trabajo local)**
* **Claude (Anthropic), modelo Claude Fable 5.2:** revisión final de la Wiki (sección 5).

## 2. Enlace de Conversación e Instrucciones Suministradas
* **Enlace público de la conversación en ChatGPT:**\
  👉 [https://chatgpt.com/s/cx_6aee127155d48191abedc299873f795d](https://chatgpt.com/s/cx_6aee127155d48191abedc299873f795d)

### Transcripción de las instrucciones y consultas realizadas por el equipo:
1. **Diseño, montaje inicial y automatización con MCP:**
   > *"con el mcp, plantea y realiza eso"*\
   > *"PLEASE IMPLEMENT THIS PLAN: # Proyecto final RCD Equipo 3"* (especificando $X=3$, dominio `mvydjdr.net`, integrantes Juan David Rubio, Yeison David Niño y Miguel Medina, direccionamiento VLSM IPv4 `/30` en WAN, prefijos IPv6 `/64` por VLAN, EIGRP AS 3, OSPFv2/v3 Proceso 3, túnel IPv6, IPsec, ACLs, SNMP y Employee Tracker).\
   > *"revisa de nuevo, ya abri el proyecto y continua"*\
   > *"continua y acaba"*
2. **Revisión final, cierre de SNMP, pruebas interactivas en MIB Browser y consolidación de la Wiki:**
   > *"AYUDAME BAJANDO ESTE PROYECTO DE GIT, Y HACER UNA EXPLICACION EN GENERAL DE TODO LO QUE SE HA ECHO Y ESO"*\
   > *"Que hace falta, mira esta es la guia del laboratorio"*\
   > *"Pero como tal en la implementacion del laboratorio en cisco, que hace falta para hacerlo?"*\
   > *"A ver ayudame a terminar de configurar lo que falta paso a paso"*\
   > *"Listo, actualiza la wiki y completa todo lo que falte y añade este que es el montaje final con todo lo que me dijiste para que quedara el 100% terminado"*

## 3. Validación de la Veracidad y Aplicación a la Solución Alcanzada
El equipo contrastó las propuestas seleccionadas en las pruebas históricas directamente dentro de **Cisco Packet Tracer 9.0.1**:

1. **Validación de Enrutamiento y Redistribución:** Se verificó con `show ip route` y pruebas de `ping` bidireccional entre `PC4` (Bogotá) y `PC7` (Madrid) que el ajuste de distancia administrativa (`distance ospf external 175` en `ISP_FL`, `ISP_BOG` e `ISP_ESP`) eliminó el bucle de redistribución entre `EIGRP 3` y `OSPF 3`, y que la ruta estática específica hacia `10.3.81.0/24` en `R2_ESP` resolvió el retorno fuera del bloque sumarizado `/17`.
2. **Validación de Sintaxis IOS y Pruebas SNMP en MIB Browser:** Durante la configuración final en el CLI de `SW1_BOG`, `MLSW_MAD` y `R2_ESP`, el equipo detectó que el IOS simulado del switch 2960 rechazaba el parámetro de ACL al final del comando `snmp-server community RCD3-RO RO 80` (`% Invalid input detected at '^' marker`). Se corrigió aplicando la sintaxis estándar soportada (`snmp-server community RCD3-RO RO` y `snmp-server community RCD3-RW RW`) y delegando el filtrado por origen a la ACL extendida `SNMP-INTERNAL`. Posteriormente, se comprobó en el **MIB Browser**:
   * Lectura exitosa (`GET`) de `sysName.0` (`R1_BOG`) desde `PC4` (`evidencias/snmp_get_pc4.jpg`).
   * Escritura exitosa (`SET`) de `sysLocation.0` (`Sede_Bogota_RCD3`) desde `PC4` (`evidencias/snmp_set_pc4.jpg`).
   * Timeout compatible con el bloqueo configurado (`SNMP request timed out`) al consultar desde `PC1` en la VLAN 35 Guest (`evidencias/snmp_timeout_bloqueado_pc1.jpg`).
3. **Validación en Tiempo Real del Employee Tracker:** Se ejecutaron en orden las aplicaciones JavaScript en `PC7` (`RCD Dashboard`), `Tracker_Server` (`RCD Tracker`) y `PC4` (`RCD Sender`), verificando el envío de tramas TCP por el puerto `5000`, la respuesta `ACK`, el disparo de la alerta `CAMBIO_BRUSCO` en la secuencia 4, el disparo de la alerta `ZONA_RESTRINGIDA` al superar los 60 segundos continuos en la coordenada `(90,90)` y la recepción en el Dashboard de `PC7` por el puerto `5001`.


## 4. Auditoría del 8 de noviembre

**Herramientas.** El equipo utilizó ChatGPT para diagnosticar Bluetooth, sockets TCP, SLAAC, SNMP e IPsec y para organizar las evidencias. OpenAI Codex ayudó en la integración del paquete, la actualización del informe y la comprobación de integridad y enlaces.

**Registro de consultas.** [Conversación de auditoría compartida por el equipo](https://chatgpt.com/share/6af11005-fd58-83e9-b77f-858093f84483). Las consultas históricas anteriores permanecen en la sección 2. La conversación de auditoría se referencia con la URL facilitada por el equipo.

| Asistencia | Comprobación y aplicación |
|---|---|
| Recepción Bluetooth | Se observó el mensaje emitido por el beacon en la consola de PC4. El equipo reportó que la propuesta inicial con `BluetoothService.connect()` era incompatible y usó envío mediante `BluetoothService.send()` y recepción por evento. |
| Relay TCP y alertas | Se contrastaron el ACK de Tracker_Server y los registros independientes de PC7. La reapertura y el arranque ordenado restablecieron el flujo. Los intentos con `clear crypto` no resolvieron el problema según el informe del equipo. |
| SLAAC e IPsec | Se cotejó la configuración automática de PC4 y la conectividad IPv6 reportada con los contadores ESP del selector IPv4. El alcance del cifrado del protocolo 41 sigue abierto. |
| SNMP | Se distinguió el GET/SET a R2_ESP del timeout directo al switch multicapa y se conservó el diagnóstico de la PDU. |
| Cierre documental | Codex cotejó los archivos con el manifiesto del ZIP y revisó la sintaxis de los cuatro JavaScript y las rutas de las evidencias. La correspondencia exacta con Programming requiere comparación directa en el simulador. |

## 5. Revisión de la Wiki con Claude (10 de noviembre)

**Herramienta.** Claude (Anthropic), en una sesión con acceso al repositorio y a la Wiki.

**Instrucción enviada.** Se adjuntaron el enunciado y la rúbrica del proyecto y se pidió, textualmente en lo pertinente:

> *"revisame la [wiki] https://github.com/YeisonD6/rcd-equipo3 y dime si cumple con los parametros del documento que te envie [...] si no es asi dame la wiki perfecta y subela, hay unas [capturas] borrosas arreglalas [...] y que [todo] lo que el profe pide en la wiki"*

**Qué hizo la herramienta.** Comparó la Wiki con la sección 4 del enunciado y con la hoja `T_1` de la rúbrica, y aplicó cambios de redacción y organización sobre contenido que el equipo ya había producido:

| Cambio | Alcance |
|---|---|
| Índice y tabla de correspondencia con el enunciado en la portada | Organización. No añade resultados. |
| Respuestas explícitas a los puntos 1, 2, 9 y 10 del Procedimiento | Redactadas a partir de las configuraciones exportadas, el protocolo del Tracker y las tablas existentes. |
| Aviso de alcance en la portada | Sustituye el aviso anterior con la misma información. |

**Validación.** Cada cambio se puede comprobar contra el repositorio: el procedimiento del switch de capa 3 coincide con `MLSW_MAD_running.txt` (`ip routing`, `ipv6 unicast-routing`, `no switchport` en `GigabitEthernet1/0/1` y las SVI); y la tabla del Tracker coincide con los cuatro archivos de `tracker/`. El equipo revisó el texto resultante antes de la entrega. La herramienta no ejecutó Packet Tracer ni produjo resultados de prueba: todas las evidencias provienen de las sesiones del equipo en el simulador.

[Evidencias de validación](https://github.com/YeisonD6/rcd-equipo3/wiki/Evidencias-de-validacion) · [Transcripciones y alcance](https://github.com/YeisonD6/rcd-equipo3/wiki/Cierre-funcional)

## 6. Redacción de la Wiki con Claude (10 de noviembre)

**Herramienta.** Claude (Anthropic), en una segunda sesión con acceso a los archivos del equipo.

**Instrucción enviada.** Se adjuntaron el índice de evidencias del 10 de noviembre y las trece salidas de `show running-config` de ese día, y se pidió textualmente:

> *"dame la wiki ya hecha para copiar y pegar"*

> *"actualizala"*

**Qué hizo la herramienta.** Redactó la página principal de la Wiki con las capturas y configuraciones del 10 de noviembre, incorporó la tabla de correspondencia y los puntos 1, 2, 9 y 10 de la revisión descrita en la sección 5, y subió al repositorio las carpetas `evidencias/validacion_2026-11-10/` y `configuraciones/2026-11-10/`.

**Validación.** Los datos de direccionamiento, enrutamiento, ACL, SNMP e IPsec se contrastaron con los archivos `*_running.txt` y con `e1_r1_ipsec_sa.txt`. Las descripciones de las figuras provienen del índice de evidencias elaborado durante la sesión de pruebas. La herramienta no ejecutó Packet Tracer en esta sesión.


## Documento en Word

[Descargar resumen técnico y declaración de uso de IA](https://raw.githubusercontent.com/YeisonD6/rcd-equipo3/main/documentos/Resumen_y_Declaracion_IA_RCD_Equipo3_Final_Complementado.docx)

Documento de 18 páginas con el resumen técnico, la declaración de IA, las evidencias y el complemento técnico del proyecto.
