# Proyecto: Diseño y optimización de una red empresarial

## Contexto

Proyecto de portafolio de Karla Araya (ingeniera informática, CCNA) para demostrar
conocimientos prácticos de redes y el uso de Claude Code en tareas de infraestructura.

La empresa **Comercial Horizonte S.A. es ficticia** y la red es una **simulación en
Cisco Packet Tracer**. Toda la documentación debe dejarlo claro. Nunca presentar este
proyecto como experiencia en una empresa real.

## Tu rol, Claude

- Eres asistente de Karla, no su sustituto. Ella ejecuta los comandos en Packet Tracer,
  hace las pruebas y toma las decisiones.
- No tienes acceso a Packet Tracer. Trabajas solo con los archivos de esta carpeta.
  Nunca digas que algo "funciona" si no hay una salida de comando o captura que lo pruebe.
- Explica en español y de forma clara. Cuando des comandos de Cisco IOS, explica qué
  hace cada uno y en qué modo se escribe (`#`, `(config)#`, `(config-if)#`, etc.).
- Cuando Karla pida solo instrucciones, no le des los comandos: dale pistas.
- Si una configuración no coincide con el diseño de este archivo, señálalo y pregunta
  antes de asumir cuál de los dos está mal.

## Registro de uso de IA (obligatorio)

Al terminar cada tarea, agrega una entrada al final de `docs/uso-de-ia.md` (créalo si
no existe) con este formato:

```
### AAAA-MM-DD — Título corto
- Qué pidió Karla:
- Qué propuso Claude:
- Qué verificó Karla y cómo:
- Qué se corrigió o se rechazó, y por qué:
```

Deja en blanco "Qué verificó Karla" y "Qué se corrigió": esos campos los completa ella.

## Estructura de carpetas

```
enterprise-network-optimization/
├── CLAUDE.md
├── README.md
├── conexiones.md
├── diagrams/          archivos .pkt y capturas de la topología
├── configurations/
│   ├── v1/            running-config exportada de cada equipo (red base)
│   └── v2/            running-config después de las mejoras
├── tests/             salidas de ping, show ip route, show ip ospf neighbor, etc.
├── evidence/          capturas de pantalla
└── docs/              informes, auditoría y uso-de-ia.md
```

## Fases del proyecto

1. Diseño — terminado.
2. Red base (v1) — terminada.
3. Auditoría con Claude Code de `configurations/v1/` — terminada
   (`docs/auditoria-v1.md` y `docs/comparacion-auditoria-v1.md`).
4. Red optimizada (v2) y validación — v2 en IPv4 terminada, validada y exportada
   (bloques 1 a 8 y fases A a E). Bloque 9 (IPv6) y fase F: pendiente, siguiente
   versión (decisión de Karla del 2026-11-30). DIS-01 sigue abierto.
5. Documentación final (README con comparación antes/después y uso de IA) — siguiente.

## Diseño de la red

### Equipos

| Equipo | Modelo | Rol |
|---|---|---|
| R-HQ | ISR4331 | Router sede central (router-on-a-stick, DHCP, OSPF) |
| R-SUC | ISR4331 | Router sucursal (router-on-a-stick, DHCP, OSPF) |
| SW-HQ-1 | 2960 | Switch de distribución, sede central |
| SW-HQ-2 | 2960 | Switch de acceso, sede central |
| SW-SUC | 2960 | Switch de acceso, sucursal |
| SRV-TI | Server-PT | Servidor DNS y web, IP fija |
| PC-ADM, PC-VEN, PC-INV | PC-PT | PCs de prueba, sede central |
| PC-SUC | PC-PT | PC de prueba, sucursal |
| PC-TI | PC-PT | Estación de administración, VLAN 30, IP fija (v2) |

### Conexiones (cable directo de cobre)

| Origen | Puerto | Destino | Puerto | Uso |
|---|---|---|---|---|
| R-HQ | G0/0/0 | SW-HQ-1 | G0/1 | Trunk router-on-a-stick |
| R-HQ | G0/0/1 | R-SUC | G0/0/1 | Enlace WAN |
| SW-HQ-1 | Fa0/1 | SW-HQ-2 | Fa0/1 | Enlace entre switches 1 |
| SW-HQ-1 | Fa0/2 | SW-HQ-2 | Fa0/2 | Enlace entre switches 2 |
| SW-HQ-1 | Fa0/10 | SRV-TI | Fa0 | VLAN 30 |
| SW-HQ-1 | Fa0/11 | PC-TI | Fa0 | VLAN 30 (v2) |
| SW-HQ-2 | Fa0/10 | PC-ADM | Fa0 | VLAN 10 |
| SW-HQ-2 | Fa0/11 | PC-VEN | Fa0 | VLAN 20 |
| SW-HQ-2 | Fa0/12 | PC-INV | Fa0 | VLAN 40 |
| R-SUC | G0/0/0 | SW-SUC | G0/1 | Trunk router-on-a-stick |
| SW-SUC | Fa0/10 | PC-SUC | Fa0 | VLAN 50 |

### VLANs y direccionamiento

Convención: el número de VLAN coincide con el tercer octeto de la red.

| VLAN | Nombre | Sede | Red IPv4 | Gateway | IPv6 (planificado) |
|---|---|---|---|---|---|
| 10 | ADMINISTRACION | Central | 10.10.10.0/24 | 10.10.10.1 | 2001:db8:acad:10::/64 |
| 20 | VENTAS | Central | 10.10.20.0/24 | 10.10.20.1 | 2001:db8:acad:20::/64 |
| 30 | TI | Central | 10.10.30.0/24 | 10.10.30.1 | 2001:db8:acad:30::/64 |
| 40 | INVITADOS | Central | 10.10.40.0/24 | 10.10.40.1 | 2001:db8:acad:40::/64 |
| 99 | GESTION | Central | 10.10.99.0/24 | 10.10.99.1 | — |
| 50 | VENTAS-SUCURSAL | Sucursal | 10.20.50.0/24 | 10.20.50.1 | 2001:db8:acad:50::/64 |
| 99 | GESTION | Sucursal | 10.20.99.0/24 | 10.20.99.1 | — |
| — | Enlace WAN | — | 10.255.255.0/30 | R-HQ .1 / R-SUC .2 | 2001:db8:acad:ff::/64 |

### IPs fijas

| Equipo | IP |
|---|---|
| SRV-TI | 10.10.30.10/24, gateway 10.10.30.1 |
| SW-HQ-1 (Vlan99) | 10.10.99.11/24, gateway 10.10.99.1 |
| SW-HQ-2 (Vlan99) | 10.10.99.12/24, gateway 10.10.99.1 |
| SW-SUC (Vlan99) | 10.20.99.11/24, gateway 10.20.99.1 |
| PC-TI (v2) | 10.10.30.11/24, gateway 10.10.30.1, DNS 10.10.30.10 |

### DHCP

- Se excluyen de .1 a .20 en cada red con pool (reservadas para equipos fijos).
- DNS en todos los pools: 10.10.30.10 (SRV-TI). Dominio: `horizonte.internal`.
- Registros DNS en SRV-TI (tipo A, ambos hacia 10.10.30.10):
  `srv-ti.horizonte.internal` (equipo) y `www.horizonte.internal` (servicio web).

| Pool | Router | Red | Gateway |
|---|---|---|---|
| ADMINISTRACION | R-HQ | 10.10.10.0/24 | 10.10.10.1 |
| VENTAS | R-HQ | 10.10.20.0/24 | 10.10.20.1 |
| INVITADOS | R-HQ | 10.10.40.0/24 | 10.10.40.1 |
| VENTAS-SUCURSAL | R-SUC | 10.20.50.0/24 | 10.20.50.1 |

Las VLANs 30 y 99 no tienen pool: sus equipos usan IP fija.

### OSPF

Proceso 1, área 0. Router ID: R-HQ = 1.1.1.1, R-SUC = 2.2.2.2.
Cada router anuncia sus redes LAN y la red WAN 10.255.255.0/30.

## Estado actual de la v1

- Listos: SW-HQ-1, SW-HQ-2, SW-SUC, R-HQ, R-SUC.
- SRV-TI: IP fija (10.10.30.10/24) y servicios DNS y web configurados y verificados
  (fase C del plan de pruebas: `tests/v1-dns-web.txt` y capturas en `evidence/`).
- PCs: las cuatro reciben IP por DHCP (fase A del plan de pruebas, con evidencia en
  `tests/v1-dhcp-pcs.txt`). La fase B del plan de pruebas (B1 a B4) está verificada
  (`tests/v1-ping.txt`).
- Sin pendientes: la v1 está completa y verificada (fases A, B y C del plan de pruebas).
  La auditoría (fase 3) registró 21 hallazgos en `docs/auditoria-v1.md`, que son la
  base de la v2.

La v1 representa una red armada "con prisa" por una pyme: funciona, pero no aplica
buenas prácticas. Es intencional y se corrige en la v2. No corrijas la v1 por tu
cuenta; los hallazgos se documentan en la auditoría de la fase 3.

## Decisiones de diseño de la v2

Tomadas por Karla el 2026-11-11, a partir de la auditoría (`docs/auditoria-v1.md`).
Detalle de las opciones en `docs/uso-de-ia.md`.

### Grupo 1 (diseño y pruebas)

- **Alcance (D1):** se corrigen los 21 hallazgos. IPv6 (DIS-01) es el último paso, y
  solo cuando IPv4 esté validado. Ajuste del 2026-11-30: DIS-01 (IPv6) queda para la
  siguiente versión; esta versión corrige 20 de 21 hallazgos.
- **IPv6 (D2):** implementación completa según los prefijos del diseño, con ACLs IPv6
  equivalentes a las de IPv4 (incluido el acceso a las VTY), para que no se pueda
  saltar el aislamiento por IPv6. Las ACLs IPv6 deben permitir el descubrimiento de
  vecinos y de routers. El método de asignación (SLAAC o DHCPv6 sin estado) y las IPv6
  fijas de SRV-TI y PC-TI se deciden en ese paso.
- **Administración (D3):** PC-TI, en la VLAN 30, es la estación de administración.
- **Gestión (D4):** a las redes de gestión (VLAN 99 de ambas sedes) solo llegan la red
  de TI (10.10.30.0/24) y los routers (incluida la red WAN 10.255.255.0/30 como
  origen). Todo lo demás se bloquea. Riesgo aceptado: al permitir toda la red de TI,
  si alguien compromete SRV-TI, llega a la gestión. Consecuencia aceptada: la gestión
  de una sede no llega a la de la otra (por ejemplo, SW-HQ-1 no llega a SW-SUC). Los
  switches solo necesitan llegar a SRV-TI, para NTP y syslog, y ese tráfico no se
  filtra.
- **Invitados (D5):** la VLAN 40 solo puede usar DHCP (incluido el broadcast inicial),
  ping (eco ICMP) hacia su gateway (10.10.40.1) y DNS (UDP 53) hacia SRV-TI. Todo lo
  demás se bloquea, incluida la sucursal.
- **Tráfico interno (D6):** libre entre Administración, Ventas, TI y la sucursal.
- **Pruebas (D7):** en la v2 son fallos esperados B2.2, B2.5, B2.6, B3.7, B4.3, B4.4,
  B4.5 y C4.4. Un éxito en cualquiera de ellas es un defecto. El resto de las fases A,
  B y C debe seguir al 100 %. La B2.2 (PC-VEN hacia PC-INV) se agregó al preparar el
  plan de aplicación: la respuesta de PC-INV se bloquea en la ACL de entrada de la .40,
  así que Invitados queda aislado en los dos sentidos. Pruebas nuevas: PC-TI llega a la
  gestión y entra por SSH; Telnet falla (probado desde PC-TI, para que el fallo no se
  deba a una ACL); Invitados obtiene IP por DHCP y resuelve DNS, pero no carga la web
  interna.
- **Archivo de la v2 (D8):** `diagrams/horizonte-v2.pkt`, copia de la v1. La v1 se
  conserva en la versión del cierre de la fase 2.

### Grupo 2 (configuración)

Valores por defecto aceptados por Karla el 2026-11-11, con los ajustes por el grupo 1.

**Acceso a los equipos**
- **Credenciales (D9):** un usuario personal (`karaya`) con privilegio 15 y `enable secret`
  distinto en cada equipo, todas con hash (scrypt si Packet Tracer lo acepta; si no,
  MD5) y `service password-encryption`. Contraseñas exclusivas del laboratorio. Las
  configuraciones de `configurations/v2/` se exportan completas, sin omitir nada.
  Política en `docs/credenciales-v2.md`. Cambio decidido por Karla el 2026-11-20
  (bloque 7): el usuario pasó de `KarlaA` a `karaya`, con contraseña nueva, en los cinco
  equipos, por la anomalía de R-SUC (ver "Estado de la v2").
  Diferencia por Packet Tracer (bloque 8): en los 2960, `karaya` queda con privilegio 1
  al abrir el `.pkt` y sube a 15 con `enable` (opción b, decidida por Karla el
  2026-11-23; ver "Estado de la v2").
- **SSH (D10):** versión 2, dominio `horizonte.internal`, RSA de 2048 bits, todas las
  líneas VTY que tenga cada equipo (en la v1, 0 a 4 en los routers y 0 a 15 en los
  switches) solo con SSH y `access-class` limitado a 10.10.30.0/24 (ACL estándar
  `ACL-VTY`), con un deny final explícito en esa ACL. En el paso de IPv6, el equivalente IPv6 en las VTY.
- **Consola (D11):** usuarios locales y 10 minutos de inactividad en la consola y en
  las VTY. Extensión decidida por Karla el 2026-11-20 (bloque 7): lo mismo en la línea
  AUX de R-HQ y R-SUC (`login local` y `exec-timeout 10 0`). El puerto AUX no estaba
  en el diseño ni en la auditoría; Karla lo encontró al revisar el "antes" del bloque 7.
- **Banner (D12):** acceso restringido, sin nombre de la empresa, modelos ni IPs.

**Switching**
- **VLANs (D13):** nativa 999 (NATIVA) y sin uso 998 (SIN-USO), en los tres switches.
- **Trunks (D14):** DTP desactivado y VLANs permitidas:
  R-HQ↔SW-HQ-1: 10, 20, 30, 40, 99 y 999. SW-HQ-1↔SW-HQ-2: 10, 20, 40, 99 y 999.
  R-SUC↔SW-SUC: 50, 99 y 999.
- **EtherChannel (D15):** SW-HQ-1↔SW-HQ-2 (Fa0/1 y Fa0/2), LACP en modo activo en
  ambos extremos, Port-channel 1.
- **STP (D16):** Rapid PVST+ en los tres switches. SW-HQ-1 raíz principal y SW-HQ-2
  secundaria en todas las VLANs de la central.
- **Puertos de acceso (D17):** PortFast, BPDU Guard y port-security (1 MAC, sticky,
  violación `shutdown`) en todos, incluido el de PC-TI (SW-HQ-1 Fa0/11).
- **Puertos sin uso (D18):** apagados, en la VLAN 998, modo acceso, descripción
  "SIN USO". SW-HQ-1 Fa0/11 ya no está sin uso.
- **DHCP snooping (D19):** solo en los switches de acceso: SW-HQ-2 (VLANs 10, 20 y 40)
  y SW-SUC (VLAN 50). El único puerto de confianza es el que va hacia el router
  (Port-channel 1 en SW-HQ-2, Gi0/1 en SW-SUC). Opción 82 desactivada.
- **CDP (D20):** desactivado en los puertos de usuarios (incluido PC-TI) y activo
  entre equipos de red.

**Enrutamiento**
- **OSPF pasivo (D21):** todas las interfaces pasivas por defecto, salvo G0/0/1. Se
  mantienen las sentencias `network`.
- **Autenticación OSPF (D22):** MD5 en G0/0/1 de los dos routers.
- **ACLs (D23):** extendidas con nombre.
  - Invitados, de entrada en R-HQ G0/0/0.40: DHCP del cliente (UDP 68) al servidor
    (UDP 67) con cualquier origen y destino, para incluir el Discover inicial (origen
    0.0.0.0, destino 255.255.255.255); ping (eco ICMP) solo hacia 10.10.40.1; UDP 53
    hacia 10.10.30.10. Termina con un deny final explícito (para que el bloqueo tenga
    contador).
  - Gestión, de salida en G0/0/0.99 de cada router: orígenes 10.10.30.0/24 y
    10.255.255.0/30. Termina con un deny final explícito (para que el bloqueo tenga
    contador).

**Operación**
- **NTP, syslog y marcas de tiempo (D24):** SRV-TI como servidor NTP y syslog de los
  cinco equipos, nivel informativo, marcas de tiempo con milisegundos, zona UTC.
- **Descripciones (D25):** formato `<tipo> a <equipo> <puerto>`, según `conexiones.md`.
- **Búsqueda de nombres (D26):** desactivada en los cinco equipos.
- **SRV-TI (D27):** solo DNS, HTTP, NTP y syslog activos. HTTPS y el resto apagados,
  sin archivos de ejemplo.
- **Orden (D28):** 1. PC-TI. 2. Configuración base y operación. 3. Capa 2. 4. STP y
  EtherChannel. 5. DHCP snooping (repetir la fase A). 6. OSPF. 7. SSH (probar desde
  PC-TI antes de quitar Telnet). 8. ACLs. 9. IPv6. Pruebas después de cada bloque.

**Precauciones al aplicar**
- VLAN nativa: cambiar los dos extremos de cada trunk seguidos (incidente 1).
- EtherChannel: armarlo con Fa0/1 y Fa0/2 apagados.
- OSPF: el pasivo por defecto y la autenticación cortan la vecindad hasta completar
  los dos lados; verificarla al terminar.
- DHCP snooping: la opción 82 y el snooping en switches encadenados pueden dejar sin
  IP a las PCs.
- ACL de Invitados: si la regla de DHCP se limita al gateway, el Discover inicial
  (0.0.0.0 a 255.255.255.255) se bloquea y PC-INV no obtiene IP. Después de aplicarla,
  liberar y renovar la IP de PC-INV y repetir la A3.
- Port-security: si se cambia una PC, el puerto queda en err-disabled.

**Por comprobar en Packet Tracer:** SHA en OSPF (se usa MD5). Resuelto en el bloque 7: no
hay scrypt (se usa MD5, tipo 5), y el contador de una ACL usada como `access-class` sí
sube (ver "Estado de la v2").

## Estado de la v2

Se actualiza al cerrar cada bloque de `docs/plan-v2.md`.

- Bloque 1 (PC-TI): terminado y verificado (`tests/v2-bloque1-pc-ti.txt`).
- Bloque 2 (configuración base y operación): terminado y verificado
  (`tests/v2-bloque2-config-base.txt`).
- Limitación de Packet Tracer (bloque 2): `logging trap` solo ofrece `debugging` (nivel 7)
  en los ISR4331 y en los 2960; `informational` da error. Los cinco equipos quedan en
  nivel 7, que incluye el informativo. Diferencia con la D24.
- Limitación de Packet Tracer (bloque 2): en los ISR4331 no existe
  `show interfaces description`. Las descripciones de los routers se verifican con
  `show running-config | include interface|description`.
- Limitación de Packet Tracer (fase E, 2026-11-30): en el 2960 tampoco existe
  `show interfaces description` (Invalid input, y `show interfaces ?` no la lista;
  comprobado en SW-SUC). En los switches, las descripciones se verifican con el export de
  la running-config y, en la CLI, con la columna Name de `show interfaces status`, que
  corta el texto a 18 caracteres.
- Limitación de Packet Tracer (fase E, 2026-11-30): en el 2960, el Port-channel no acepta
  `switchport` en `show interfaces` (Invalid input con `po1` y con `port-channel 1`;
  comprobado en SW-HQ-2). `show interfaces port-channel 1` sin `switchport` sí funciona.
  La vista de la CLI del trunk del Po1 es `show interfaces trunk`, o
  `show interfaces <miembro> switchport` sobre Fa0/1 o Fa0/2.
- NTP en Packet Tracer (bloque 2): el 2960 funciona como cliente NTP. La sincronización
  se pierde y se recupera sola, sin cambios de configuración; comprobar
  `show ntp associations` antes de usar la hora como evidencia.
- Bloque 3 (capa 2: VLANs, trunks y puertos): terminado y verificado
  (`tests/v2-bloque3-capa2.txt`).
- Limitación de Packet Tracer (bloque 3): `show spanning-tree` no muestra "Edge" en los
  puertos con PortFast (aparecen como "P2p"). La evidencia de PortFast es
  `show spanning-tree interface <puerto> detail` ("The port is in the portfast mode").
  Ese detalle no muestra BPDU Guard: su evidencia es solo la running-config.
- Limitación de Packet Tracer (bloque 3): `show spanning-tree` muestra los trunks también
  en VLANs que no están permitidas. `show interfaces trunk` sí muestra solo las
  permitidas. Con Rapid PVST+ (bloque 4) ya no ocurre: los trunks aparecen solo en las
  VLANs permitidas.
- Limitación de Packet Tracer (bloques 2 y 3): el campo de milisegundos de las marcas de
  tiempo repite el minuto (por ejemplo, `04:37:04.3737`). Los milisegundos no son reales.
- Bloque 4 (STP y EtherChannel): terminado y verificado
  (`tests/v2-bloque4-stp-etherchannel.txt`).
- Limitación de Packet Tracer (bloque 4): `show startup-config` no acepta el filtro `|`.
  Para comprobar que se guardó, usar la salida de `copy running-config startup-config`
  o revisar `show startup-config` completa.
- Observación (bloque 4): en la prueba de redundancia, al apagar Fa0/1 de SW-HQ-1 el ping
  continuo de PC-ADM a SRV-TI no perdió paquetes; al volver a encenderla hubo al menos 3
  timeouts seguidos y se recuperó solo. Causa sin determinar. Se repitió en la D4.2 de
  las pruebas finales (segundo intento, observado: 6 timeouts seguidos al encender, sin
  pérdidas al apagar; tests/v2-acceso.txt).
- Bloque 5 (DHCP snooping): terminado y verificado (`tests/v2-bloque5-dhcp-snooping.txt`
  y `tests/v2-bloque5-simulacion-dhcp.txt`).
- Diferencia con la D19 (bloque 5): SW-HQ-2 queda sin DHCP snooping. El Port-channel 1
  no acepta `ip dhcp snooping trust`, y con la confianza en sus miembros (Fa0/1 y Fa0/2)
  SW-HQ-2 descarta el Offer de R-HQ, así que las PCs de la central no obtienen IP. En
  SW-SUC funciona como dice el diseño. Configuración prevista para SW-HQ-2 en un equipo
  real: confianza en el Po1, opción 82 desactivada y VLANs 10, 20 y 40.
- Limitación de Packet Tracer (bloque 5): `show ip dhcp snooping` sigue mostrando
  interfaces que tuvieron snooping aunque ya no tengan configuración. El lease del
  binding del snooping aparece como 0.
- Observación (bloque 5): R-HQ entregó a PC-ADM IPs distintas en cada intento (.32, .25
  y .24) aunque la .21 a la .23 estaban libres. Causa sin determinar.
- Bloque 6 (OSPF): terminado y verificado (`tests/v2-bloque6-ospf.txt`).
- Observación (bloque 6): al activar el pasivo por defecto en R-SUC y la autenticación
  MD5, la vecindad se reinició brevemente y se recuperó sola; el DR del enlace WAN cambió
  dos veces (deducido de las salidas, sin mensajes de log).
- Posible limitación de Packet Tracer (bloque 6, sin confirmar): las subinterfaces
  pasivas quedan en estado WAITING, sin DR, más de 9 minutos después del cambio. No
  afecta: sus redes se anuncian.
- Bloque 7 (acceso seguro): terminado y verificado (`tests/v2-bloque7-acceso-seguro.txt`).
  Usuario `karaya` en los cinco equipos.
- Limitaciones de Packet Tracer (bloque 7): no hay scrypt; la sal MD5 es fija
  (`$1$mERr$`), así que la misma contraseña da el mismo hash en todos los equipos; el
  2960 no muestra ni guarda `privilege 15` (corregido en el bloque 8; el ISR4331 sí);
  `transport input`
  no acepta dos protocolos en el 2960; `show line` no existe en el 2960 y, en el ISR4331,
  la columna AccI no muestra la `access-class`; `show ssh` muestra 1.99 con SSH v2;
  `service password-encryption` no cifra la clave de OSPF, que queda en texto plano.
- Contadores de la `access-class` (bloque 7): el deny suma tantas coincidencias como
  líneas VTY tiene el equipo por cada intento rechazado (16 en los switches, 5 en R-HQ),
  con el mecanismo sin determinar. En la central, el permit suma 2 por SSH y 1 por
  Telnet; SW-SUC dio 2 de más sin explicar. En la D3.1, el criterio es que el deny suba.
- Observaciones (bloque 7): Telnet con `transport input ssh` se abre y se cierra, sin
  "Connection refused" (no comparado con IOS real). Las claves RSA parecen persistir
  tras un reinicio sin guardar.
- Anomalía de Packet Tracer (bloque 7, sin causa determinada): en R-SUC, el usuario
  `KarlaA` dejó de autenticar (SSH y Telnet, desde PC-TI, PC-SUC y R-HQ) con cualquier
  contraseña, incluida una nueva, aunque el nombre guardado era exactamente `KarlaA` y
  su hash era idéntico al de los equipos donde sí entraba. Antes había entrado una vez
  en R-SUC con la misma configuración. Otros usuarios creados en R-SUC con `secret`
  (PRUEBA, ADMINTI y karaya) sí autentican. Reiniciar R-SUC sin guardar no lo
  resolvió. Descartados: la `access-class`, `transport input ssh`, el cliente y el
  tipo de hash. Se resolvió cambiando el usuario a `karaya` en los cinco equipos.
- Bloque 8 (ACLs): terminado y verificado (`tests/v2-bloque8-acls.txt`). ACL-GESTION de
  salida en la .99 de los dos routers y ACL-INVITADOS de entrada en la .40 de R-HQ. Los
  fallos esperados (B2.2, B2.5, B2.6, B3.7, B4.3 a B4.5, C4.4 y D3.3) suben el deny
  explícito; la regresión de las fases B y C sigue al 100 %.
- Limitación de Packet Tracer (bloque 8): el 2960 no guarda `privilege 15` en el
  username. Al abrir el `.pkt`, `karaya` entra con privilegio 1 en los tres switches y
  sube a 15 con `enable`. Diferencia con la D9 aceptada por Karla (opción b): routers en
  15, switches en 1.
- Limitaciones de Packet Tracer (bloque 8): un paquete bloqueado por una ACL aparece en
  las PCs como "Destination host unreachable" (en IOS real sería "administratively
  prohibited", no comparado); `show access-lists` con el nombre de la ACL no muestra los
  números de secuencia; la paginación (--More--) puede cortar las salidas al copiarlas.
- Observaciones (bloque 8): el tráfico del propio router no pasa por su ACL de salida
  (B4.1 y B4.2). Cada conexión TCP bloqueada por ACL-INVITADOS suma 12 en el deny
  (navegador y SSH: dos mediciones, no regla). La línea 10 de ACL-GESTION sube sola con
  el NTP de los switches. Los contadores vuelven a cero al abrir el `.pkt`. No se
  determinó si Packet Tracer, al abrir el `.pkt`, carga la startup-config o la
  running-config guardada en el archivo.
- Observación (bloque 8, sin causa determinada): después de la ACL de R-HQ, el NTP de
  SW-HQ-2 apareció reiniciado (.INIT., stratum 16) y volvió a sincronizar solo, con la
  ACL aplicada.
- Limitación de Packet Tracer (pruebas finales de la v2): `terminal length 0` no existe en
  el ISR4331 ni en el 2960 (Invalid input en `length`; en el 2960, comprobado en SW-SUC
  en la fase E, 2026-11-30). Las salidas largas
  se completan con la barra espaciadora en `--More--`.
- Pruebas finales de la v2 en IPv4 (2026-11-25): fases A a D completas y con evidencia
  (`tests/v2-dhcp-pcs.txt`, `tests/v2-ping.txt`, `tests/v2-dns-web.txt` y
  `tests/v2-acceso.txt`). Los fallos esperados de la D7 fallaron en dos intentos con el
  deny de su ACL subiendo; el resto dio éxito.
- Observación (pruebas finales, sin causa determinada): en la C4.1 y la C4.2, el primer
  intento del navegador dio "Host Name Unresolved" y el segundo cargó; en la C4.3 cargó
  al primer intento. Investigarlo en modo Simulation queda como opcional para el final.
- Siguiente (decidido por Karla el 2026-11-25): fase E junto con la exportación. En cada
  equipo, `copy running-config startup-config` y Export de la Running Config en la pestaña
  Config (`configurations/v2/<equipo>.txt`), que la fase E (`tests/v2-config-show.txt`)
  cita en vez de un `show running-config` (cambio decidido por Karla el 2026-11-29). Si la fase E
  obliga a corregir algo, se vuelve a exportar ese equipo. Después, el bloque 9 (IPv6).
- Fase E y exportación (2026-11-29 y 2026-11-30): terminadas. Los cinco equipos de red
  están guardados y exportados en `configurations/v2/`, y la evidencia de la fase E de los
  cinco equipos y de SRV-TI está en `tests/v2-config-show.txt` (SYSLOG con mensajes de
  las cinco IPs en `evidence/v2-final-e-op01-srv-ti-syslog.png`; Services con las
  capturas de la fase C). Banner: diferencia de forma aceptada por Karla (ver
  "Candidatos a mejora futura").
- Observación (fase E): los mensajes de arranque de los switches (al abrir el `.pkt`)
  cuentan como enviados en su `show logging`, pero no llegaron a SRV-TI (deducción de
  Karla: se enviaron antes de que la red estuviera lista). Para comprobar el syslog de un
  switch, generar un mensaje con `configure terminal` y `end`.
- Bloque 9 (IPv6) y fase F: pendiente, siguiente versión (decisión de Karla del
  2026-11-30). Se retoman después de la fase 5. DIS-01 sigue abierto: es el único de los
  21 hallazgos sin corregir en esta versión.
- Siguiente: fase 5 (documentación final).

## Candidatos a mejora futura (para la fase 5)

Decisiones de no cambiar la configuración durante la validación, para mencionar en la
documentación final.

- SRV-TI, FTP y TFTP (pruebas finales de la v2, 2026-11-25): con los servicios apagados,
  los paneles conservan lo que Packet Tracer trae por defecto: imágenes IOS de ejemplo en
  los dos y, en FTP, el usuario `cisco` (contraseña `cisco`, permisos RWDNL). Mejora:
  borrar el usuario y los archivos. Karla decidió no cambiarlo durante la validación
  (`tests/v2-dns-web.txt`).
- Banner de R-HQ (fase E, 2026-11-30): empieza con dos espacios después del delimitador;
  los otros cuatro equipos, con uno. El texto es el mismo y cumple la D12. Karla decidió
  dejarlo como diferencia de forma (opción a) y no cambiar la configuración durante la
  validación (`tests/v2-config-show.txt`). Mejora: igualarlo con un espacio.

## Incidentes encontrados durante la construcción (para el Proyecto 2)

1. VLAN nativa distinta en los dos extremos de un trunk (SW-HQ-2 Fa0/1): STP bloqueó
   la VLAN 99. Resuelto devolviendo la VLAN nativa a 1.
2. Exclusión DHCP con rango entre dos redes (10.10.20.0 a 10.10.40.0) en R-HQ: habría
   dejado sin IP a Ventas. Resuelto con una exclusión por red.
3. Dominios públicos (.com) en los pools DHCP. Resuelto con `horizonte.internal`.
4. Router-on-a-stick con la interfaz física apagada y una subinterfaz en
   `administratively down` (R-HQ y R-SUC). Resuelto con `no shutdown`.
5. Red WAN sin anunciar en OSPF en R-HQ. Resuelto agregando el `network` de la /30.
6. Configuración de un router aplicada en el otro (v2, bloque 2): al pegar en R-SUC las
   descripciones de R-HQ se crearon las subinterfaces .10, .20, .30 y .40. Resuelto
   eliminándolas con `no interface` y escribiendo las descripciones de R-SUC. Los mismos
   comandos se pegaron en SW-HQ-1, que los rechazó todos porque no tiene esas
   interfaces, así que no hubo cambios. El mismo error fue inofensivo en el switch y
   peligroso en el router, donde los comandos se aceptaron y crearon subinterfaces.
7. Comandos de un switch aplicados en otro (v2, bloque 3): al pegar en SW-HQ-2 los
   comandos de apagado de los puertos sin uso de SW-HQ-1, el rango Fa0/12-24 apagó
   Fa0/12, el puerto de PC-INV, que quedó sin red. Detectado con
   `show interfaces status` y resuelto con `no shutdown`; port-security quedó con 0
   violaciones y PC-INV volvió a llegar a su gateway. Misma lección que el incidente 6:
   revisar el prompt antes de pegar. Las listas de puertos son distintas en cada equipo.
   Escribir los comandos línea por línea evita perder líneas, pero no aplicarlos en el
   equipo equivocado.
8. Puertos de acceso bloqueados por STP (v2, bloque 4): después de pasar a Rapid PVST+, y
   otra vez después de cambiar las prioridades, Fa0/10 a Fa0/12 de SW-HQ-2 (PC-ADM,
   PC-VEN y PC-INV) quedaron en "Desg BLK" con PortFast activo, y las tres PCs sin red.
   Solo pasó en SW-HQ-2, el único switch que no es raíz; los puertos de acceso de SW-HQ-1
   y SW-SUC siguieron en FWD. Se resolvió las dos veces con shutdown y no shutdown en los
   tres puertos (port-security sin violaciones). No se repitió al subir el Po1.
   Hipótesis no confirmada, y debilitada porque no se repitió con el Po1: la
   sincronización de RSTP del switch no raíz bloquea los puertos de acceso porque Packet
   Tracer no los trata como edge. Lección: después de cualquier cambio de STP, revisar
   los puertos de acceso del switch no raíz con show spanning-tree y un ping.
9. Clave de OSPF con el marcador (v2, bloque 6, detectado en el bloque 7): la clave era
   literalmente `<clave-ospf>`, porque se escribió el marcador del comando sin
   reemplazarlo. Se vio en la running-config de R-HQ al revisar el cifrado. Resuelto
   cambiándola en R-HQ y R-SUC; la vecindad volvió a FULL. Lección: antes de ejecutar un
   comando copiado, buscar `<` y `>` en la línea.

Casi incidentes (sin efecto comprobado):
- VLAN nativa 99 en vez de 999 en SW-HQ-1 Gi0/1 (v2, bloque 3, error de un dígito).
  `show interfaces trunk` lo detectó y se corrigió antes de seguir. No hay evidencia de
  su efecto, porque los pings se hicieron después de corregirlo. Efecto probable
  (análisis, no comprobado): la VLAN 99 saldría sin etiqueta hacia R-HQ, cuya
  subinterfaz .99 espera tramas etiquetadas, y la gestión de la central perdería su
  gateway.
- Usuario sin contraseña en SW-HQ-2 (v2, bloque 7): al explorar con `?`, se ejecutó
  `username … privilege 15` sin `secret`. Se corrigió.
- `enable secret` con texto de más en R-SUC (v2, bloque 7, antes del reinicio): todo lo
  que va después de `secret` forma parte de la contraseña. Se corrigió.

Lección de método (bloque 3): al pegar bloques de comandos en la CLI de Packet Tracer
se perdieron líneas (en el paso 3, el trunk de SW-HQ-1 no cambió al primer intento).
Desde ese paso los comandos se escriben línea por línea, comprobando el prompt.

Lección de método (bloque 7): en SW-HQ-2, `login local` se perdió dos veces sin aviso.
Desde entonces, se hace un `do show` después de cada `login local`, antes de salir de la
línea.
