# Limitaciones de Packet Tracer y observaciones

> Proyecto de portafolio. Comercial Horizonte S.A. es una empresa ficticia y la red es
> una simulación en Cisco Packet Tracer.

Packet Tracer simula Cisco IOS, pero no lo reproduce completo. Durante la v2 aparecieron
comandos que no existen, salidas distintas de las de un equipo real y comportamientos
sin explicación. Este documento los reúne para que un lector sepa qué evidencia se usó
en su lugar y qué diferencias con el diseño vienen del simulador y no de la red.

- **Limitación:** comprobada en el simulador (el comando da error o la salida no
  muestra el dato). Casi ninguna se comparó con un equipo real; cuando se dice cómo es en
  IOS real, es referencia, no prueba.
- **Observación:** comportamiento visto una o más veces, con la causa sin determinar.

Equipos: ISR4331 (routers R-HQ y R-SUC) y 2960 (switches SW-HQ-1, SW-HQ-2 y SW-SUC). El
detalle de cada caso está en el archivo de `tests/` del bloque donde apareció.

## Limitaciones que cambiaron el diseño

| Limitación | Equipo | Efecto en la v2 | Dónde |
|---|---|---|---|
| No hay scrypt para los hashes de contraseñas | Los 5 | Se usa MD5 (tipo 5) en vez de scrypt (D9) | Bloque 7 |
| El 2960 no guarda `privilege 15` en el usuario | 2960 | En los switches, `karaya` entra con privilegio 1 y sube a 15 con `enable`. Diferencia con la D9 aceptada por Karla | Bloques 7 y 8 |
| `logging trap` solo acepta `debugging` (nivel 7); `informational` da error | Los 5 | Syslog en nivel 7, que incluye el informativo. Diferencia con la D24 | Bloque 2 |
| El Port-channel no acepta `ip dhcp snooping trust`, y con la confianza en sus miembros SW-HQ-2 descarta el Offer de R-HQ | SW-HQ-2 | SW-HQ-2 queda sin DHCP snooping; en SW-SUC funciona como dice la D19. SW-05 queda corregido solo en la sucursal | Bloque 5 |
| `service password-encryption` no cifra la clave de OSPF | ISR4331 | La clave queda en texto plano en la configuración (en IOS real sería tipo 7, reversible) | Bloque 7 |

## Comandos que no existen o se comportan distinto

| Comando | Equipo | Qué pasa | Qué se usó en su lugar |
|---|---|---|---|
| `show interfaces description` | ISR4331 y 2960 | No existe | Routers: `show running-config \| include interface\|description`. Switches: el export de la running-config y la columna Name de `show interfaces status` (corta el texto a 18 caracteres) |
| `terminal length 0` | ISR4331 y 2960 | No existe | La barra espaciadora en `--More--`. La paginación puede cortar las salidas al copiarlas |
| `show interfaces port-channel 1 switchport` | 2960 | No existe (tampoco con `po1`) | `show interfaces trunk`, o `show interfaces <miembro> switchport` sobre Fa0/1 |
| `show line` | 2960 | No existe | La running-config. En el ISR4331 existe, pero la columna AccI no muestra la `access-class` |
| `show startup-config \| …` | 2960 | No acepta filtros | La salida de `copy running-config startup-config` o la startup-config completa |
| `transport input` con dos protocolos | 2960 | No lo acepta | No afectó: la v2 usa solo SSH |
| `show access-lists <nombre>` | Los 5 | No muestra los números de secuencia | `show access-lists` sin nombre |
| `permit icmp any any router-solicitation` (ACL IPv6) | ISR4331 | La palabra clave no existe: el `?` muestra `nd-na`, `nd-ns`, `echo-request`, `echo-reply` y los unreachable | El tipo ICMPv6 por número: `permit icmp any any 133` (bloque 9) |

## Salidas que no muestran lo esperado

| Salida | Qué pasa | Evidencia usada |
|---|---|---|
| `show spanning-tree` | Los puertos con PortFast aparecen como "P2p", no como "Edge" | `show spanning-tree interface <puerto> detail` ("The port is in the portfast mode") |
| `show spanning-tree interface … detail` | No muestra BPDU Guard | Solo la running-config |
| `show spanning-tree` (con PVST) | Muestra los trunks en VLANs no permitidas. Con Rapid PVST+ ya no ocurre | `show interfaces trunk` |
| Marcas de tiempo con milisegundos | El campo de milisegundos repite el minuto (por ejemplo, `04:37:04.3737`) | Los milisegundos no se usan como evidencia |
| `show ssh` | Muestra la versión 1.99 con SSH v2 configurado | `show ip ssh` ("version 2.0") |
| `show ip dhcp snooping` | Sigue mostrando interfaces que ya no tienen configuración; el lease del binding aparece como 0 | La running-config |
| Línea `version` del export de los routers | Dice 15.4, y `show version` muestra IOS XE 03.16.05.S (15.5(3)S5). En los 2960 coinciden | `show version` |
| `show logging` en los routers | El Log Buffer muestra cada mensaje dos veces; los contadores cuentan cada uno una sola vez | Los contadores |
| Paquete bloqueado por una ACL | La PC muestra "Destination host unreachable" (en IOS real, "administratively prohibited"; no comparado) | El contador del deny de la ACL |
| Hash MD5 | La sal es fija (`$1$mERr$`): la misma contraseña da el mismo hash en todos los equipos | La prueba del `enable` de cada equipo, no el hash |

## Contadores de las ACLs

- Los contadores vuelven a cero al abrir el `.pkt`.
- El tráfico generado por el propio router no pasó por su ACL de salida (observado con
  los contadores en la B4.1).
- En una ACL usada como `access-class`, el deny suma tantas coincidencias como líneas VTY
  tiene el equipo por cada intento rechazado (16 en los switches, 5 en R-HQ). El
  mecanismo no se determinó; el criterio de las pruebas es que el deny suba.
- Cada conexión TCP bloqueada por ACL-INVITADOS sumó 12 en el deny (navegador y SSH: dos
  mediciones, no una regla).
- La línea 10 de ACL-GESTION sube sola con el NTP de los switches.
- En la `access-class` de los switches de la central, el permit sumó 2 por cada SSH y 1
  por cada Telnet; en SW-SUC sumó 2 de más, sin explicación.

## Observaciones sin causa determinada

| Observación | Dónde | Estado |
|---|---|---|
| En R-SUC, el usuario `KarlaA` dejó de autenticar con cualquier contraseña, aunque el nombre y el hash eran idénticos a los de los equipos donde sí entraba. Otros usuarios creados en R-SUC sí autenticaban. Se descartaron la `access-class`, `transport input ssh`, el cliente y el tipo de hash | Bloque 7 | Resuelto cambiando el usuario a `karaya` en los cinco equipos |
| El NTP del 2960 pierde la sincronización y la recupera solo, sin cambios de configuración. Después de aplicar la ACL de R-HQ, el de SW-HQ-2 apareció reiniciado (.INIT., stratum 16) y volvió a sincronizar con la ACL aplicada | Bloques 2 y 8 | Se comprueba `show ntp associations` antes de usar la hora como evidencia |
| Al activar el pasivo por defecto y la autenticación MD5 en OSPF, la vecindad se reinició brevemente y se recuperó sola; el DR del enlace WAN cambió dos veces (deducido de las salidas, sin mensajes de log) | Bloque 6 | Sin causa |
| No se determinó si, al abrir el `.pkt`, Packet Tracer carga la startup-config o la running-config guardada en el archivo | Bloque 8 | Sin determinar |
| Al volver a encender un miembro del EtherChannel, el ping continuo perdió entre 3 y 6 paquetes seguidos y se recuperó solo; al apagarlo no perdió ninguno | Bloque 4 y D4.2 | Sin causa |
| R-HQ entregó por DHCP IPs no consecutivas (.32, .25, .24) aunque la .21 a la .23 estaban libres | Bloque 5 | Sin causa |
| Las subinterfaces OSPF pasivas quedan en estado WAITING, sin DR. No afecta: sus redes se anuncian | Bloque 6 | Posible limitación, sin confirmar |
| Telnet con `transport input ssh` se abre y se cierra, sin "Connection refused" | Bloque 7 | No comparado con IOS real |
| Las claves RSA parecen persistir tras un reinicio sin guardar | Bloque 7 | Sin comprobar |
| El primer intento del navegador hacia `www.horizonte.internal` dio "Host Name Unresolved" y el segundo cargó (C4.1 y C4.2; la C4.3 cargó al primero) | Pruebas finales | Investigación en modo Simulation pendiente, opcional |
| Los tres switches mostraron "uptime 39 minutes" en momentos distintos de la misma sesión | Fase E | Sin causa |
| Los mensajes de arranque de los switches cuentan como enviados en `show logging`, pero no llegan a SRV-TI. Deducción: se envían antes de que la red esté lista | Fase E | Para comprobar el syslog, generar un mensaje con `configure terminal` y `end` |
| Los equipos del mismo modelo comparten el Processor board ID y los números de serie | Fase E | Parece un valor fijo del simulador |
