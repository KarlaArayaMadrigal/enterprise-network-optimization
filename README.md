# Diseño y optimización de una red empresarial

> **Proyecto personal de portafolio.** Comercial Horizonte S.A. es una **empresa
> ficticia** y la red es una **simulación en Cisco Packet Tracer**. Este proyecto no
> corresponde a experiencia en una empresa real.
>
> **Versión actual:** v2 en IPv4, terminada y validada. IPv6 queda para la siguiente
> versión.

Proyecto de Karla Araya (ingeniera informática, con formación CCNA en Cisco Networking
Academy).

## Resumen

- Red de dos sedes para una pyme ficticia, construida dos veces: una **v1** armada "con
  prisa" a propósito y una **v2** con las mejoras aplicadas.
- Una auditoría de la v1, revisada después contra las debilidades sembradas, dejó
  **21 hallazgos** ([auditoría](docs/auditoria-v1.md)). La v2 corrige **20**; el que
  falta es IPv6, planificado para la siguiente versión.
- Cada mejora se validó con pruebas antes y después: lo que debía seguir funcionando
  funciona, y lo que debía bloquearse falla con el contador de su ACL subiendo
  ([plan de pruebas](docs/plan-pruebas-v2.md), evidencia en [`tests/`](tests/)).
- Claude Code fue el asistente de auditoría, planificación y documentación, y Claude en
  claude.ai dio los comandos de Cisco IOS; las decisiones, la configuración y las pruebas
  en Packet Tracer las hizo Karla ([registro de uso de IA](docs/uso-de-ia.md)).

## Qué demuestra este proyecto

| Puesto | Qué muestra el proyecto |
|---|---|
| Soporte técnico | Diagnóstico con comandos `show` y pruebas desde las PCs (DHCP, ping, DNS, web); registro de cada problema con cómo se detectó, cómo se resolvió y la lección ([incidentes](docs/incidentes.md)) |
| Redes | VLANs, trunks, router-on-a-stick, OSPF con autenticación, Rapid PVST+, EtherChannel LACP, DHCP snooping, ACLs extendidas y SSH; diseño, auditoría y corrección de una red completa |
| NOC | Cambios aplicados por bloques con pruebas de regresión después de cada uno; NTP y syslog centralizados; evidencia guardada para cada verificación; distinción entre lo comprobado y lo deducido |

## Qué es el proyecto

Una red de dos sedes (central y sucursal) unidas por un enlace WAN:

- **v1, red base:** funciona, pero no aplica buenas prácticas. Las debilidades son
  intencionales y representan una red armada "con prisa".
- **Auditoría:** Claude Code revisó las configuraciones de la v1 y documentó los
  hallazgos. Después se comparó con las debilidades sembradas
  ([comparación](docs/comparacion-auditoria-v1.md)).
- **v2, red optimizada:** las correcciones decididas por Karla a partir de la auditoría,
  aplicadas en 8 bloques con pruebas después de cada uno ([plan de la v2](docs/plan-v2.md)).

| Fase | Estado |
|---|---|
| 1. Diseño | Terminada |
| 2. Red base (v1) | Terminada y verificada |
| 3. Auditoría de la v1 con Claude Code | Terminada |
| 4. Red optimizada (v2) y validación | Terminada en IPv4. IPv6 (bloque 9): siguiente versión |
| 5. Documentación final | Este README |

## Diseño

![Topología de la v2 en Packet Tracer](diagrams/topologia-v2.png)

| Equipo | Rol |
|---|---|
| R-HQ, R-SUC (ISR4331) | Routers de cada sede: enrutamiento entre VLANs (router-on-a-stick), DHCP y OSPF |
| SW-HQ-1 (2960) | Switch de distribución de la central; raíz de STP |
| SW-HQ-2, SW-SUC (2960) | Switches de acceso |
| SRV-TI | Servidor DNS, web, NTP y syslog |
| PC-TI | Estación de administración (v2) |
| PC-ADM, PC-VEN, PC-INV, PC-SUC | PCs de prueba de cada VLAN |

| VLAN | Nombre | Sede | Red |
|---|---|---|---|
| 10 | ADMINISTRACION | Central | 10.10.10.0/24 |
| 20 | VENTAS | Central | 10.10.20.0/24 |
| 30 | TI | Central | 10.10.30.0/24 |
| 40 | INVITADOS | Central | 10.10.40.0/24 |
| 50 | VENTAS-SUCURSAL | Sucursal | 10.20.50.0/24 |
| 99 | GESTION | Las dos | 10.10.99.0/24 y 10.20.99.0/24 |
| — | Enlace WAN | — | 10.255.255.0/30 |

Cableado completo en [`conexiones.md`](conexiones.md). Archivos de Packet Tracer en
[`diagrams/`](diagrams/) (`horizonte-v1.pkt` y `horizonte-v2.pkt`).

## Antes y después (v1 → v2)

La auditoría encontró 11 de las 12 debilidades sembradas en la v1 y otros hallazgos que
no se habían sembrado. Dos hallazgos se agregaron después, al compararla con las
debilidades sembradas: DIS-01 (IPv6, la que no había encontrado) y SW-06 (CDP en los
puertos de usuarios). Configuraciones completas: [`configurations/v1/`](configurations/v1/)
y [`configurations/v2/`](configurations/v2/).

| ID | Sev. | v1 | v2 | Estado |
|---|---|---|---|---|
| SEC-01 | Alta | Acceso remoto solo por Telnet | SSH v2 (RSA 2048) en todas las líneas VTY, solo desde la red de TI | Corregido |
| SEC-02 | Alta | `enable password` igual en todos los equipos | `enable secret` con hash, distinto en cada equipo | Corregido (MD5: no hay scrypt) |
| SEC-03 | Alta | Contraseñas en texto plano y VTY sin usuarios | Usuario local con hash, `service password-encryption` y `login local` | Corregido* |
| SEG-01 | Alta | Invitados llega a las redes internas y a la sucursal | ACL de Invitados: solo DHCP, ping a su gateway y DNS | Corregido |
| SEG-02 | Alta | La gestión se alcanza desde las VLANs de usuarios | ACL de gestión: solo la red de TI y los routers | Corregido |
| SEC-04 | Media | Consola sin contraseña ni tiempo de inactividad | Usuarios locales y 10 minutos en consola, VTY y AUX | Corregido |
| SW-01 | Media | Puertos sin uso activos y en la VLAN 1 | Apagados, en la VLAN 998 y con descripción | Corregido |
| SW-02 | Media | Trunks con nativa 1, todas las VLANs y DTP | Nativa 999, solo las VLANs necesarias y sin DTP | Corregido |
| SW-03 | Media | Puertos de acceso sin protecciones | PortFast, BPDU Guard y port-security en todos | Corregido |
| SW-04 | Media | STP sin raíz definida y enlaces redundantes sueltos | Rapid PVST+, raíz y secundaria fijas, EtherChannel LACP | Corregido |
| RT-01 | Media | OSPF envía hellos a las LAN | Interfaces pasivas por defecto, salvo la WAN | Corregido |
| RT-02 | Media | OSPF sin autenticación | Autenticación MD5 en el enlace WAN | Corregido |
| SW-05 | Media | Sin DHCP snooping | DHCP snooping en SW-SUC | Solo en la sucursal* |
| SW-06 | Baja | CDP en los puertos de usuarios | CDP desactivado en esos puertos | Corregido |
| DIS-01 | Baja | IPv6 planificado y no implementado | — | Siguiente versión |
| SEC-05 | Baja | Sin banner de aviso legal | Banner de acceso restringido, sin datos de la empresa | Corregido |
| OP-01 | Baja | Sin marcas de tiempo, NTP ni syslog | NTP y syslog en SRV-TI, marcas de tiempo | Corregido* |
| OP-02 | Baja | Interfaces sin descripción | Descripción en todas las interfaces en uso | Corregido |
| OP-03 | Baja | Un switch busca nombres por DNS al equivocarse en un comando | Búsqueda desactivada en los cinco equipos | Corregido |
| OP-04 | Baja | SRV-TI con HTTPS y archivos de ejemplo | Solo DNS, HTTP, NTP y syslog | Corregido |
| INFO-01 | Info | En los switches, `line vty 5 15` con `login` y sin contraseña, distinta de la 0 a 4 | Todas las líneas VTY con la misma configuración | Corregido |

\* **Diferencias aceptadas por limitaciones de Packet Tracer**
([detalle](docs/limitaciones-packet-tracer.md)):
- **SEC-03:** en los switches, el usuario entra con privilegio 1 y sube a 15 con
  `enable`, porque el 2960 no guarda el privilegio. La clave de OSPF queda en texto plano.
- **SW-05:** en SW-HQ-2, el EtherChannel no acepta el comando de confianza del snooping,
  y con la confianza en sus dos miembros el switch descarta las respuestas del servidor
  DHCP (el mecanismo no se determinó). SW-HQ-2 queda sin snooping.
- **OP-01:** syslog en nivel 7 (debugging), porque el simulador no acepta el nivel
  informativo.

Credenciales: las de la v1 son débiles a propósito; las de la v2 son exclusivas del
laboratorio y las configuraciones solo tienen sus hashes, salvo la clave de OSPF
([política de credenciales](docs/credenciales-v2.md)).

## Cómo se validó

Las pruebas de las fases A, B y C de la v1 se repitieron en la v2, con dos nuevas (A5,
PC-TI, y B4.6, gestión desde la WAN), y se agregaron las fases D y E. En la v2, ocho
pruebas que antes daban éxito tienen que fallar (son los accesos que la v2 bloquea), y
todas las demás tienen que seguir dando éxito.

| Fase | Qué prueba | v1 | v2 | Evidencia |
|---|---|---|---|---|
| A. DHCP | Cada PC obtiene IP, gateway y DNS | 4 de 4 | 4 de 4 (más PC-TI, con IP fija), con DHCP snooping (en la sucursal) y la ACL de Invitados aplicados | [`v2-dhcp-pcs.txt`](tests/v2-dhcp-pcs.txt) |
| B. Conectividad | Gateways, entre VLANs, entre sedes y hacia la gestión | Todo con éxito, incluidos los 7 accesos que la v2 bloquea (las 5 pruebas con ⚠, más la B2.2 y la B4.3) | Fallan los 7 accesos bloqueados por diseño; el resto, con éxito | [`v2-ping.txt`](tests/v2-ping.txt) |
| C. DNS y web | Resolución de nombres y web interna | Todo con éxito, incluido Invitados | Invitados resuelve DNS pero no carga la web; el resto, con éxito | [`v2-dns-web.txt`](tests/v2-dns-web.txt) |
| D. Pruebas nuevas | SSH desde PC-TI, Telnet rechazado, acceso no autorizado, port-security y redundancia del EtherChannel | — | Todas con el resultado esperado | [`v2-acceso.txt`](tests/v2-acceso.txt) |
| E. Configuración | Un comando `show` o el export para cada hallazgo | — | Los 20 hallazgos corregidos, con evidencia | [`v2-config-show.txt`](tests/v2-config-show.txt) |

Método:
- **Pruebas después de cada bloque** de la v2, con regresión de las anteriores
  (`tests/v2-bloque1-…` a `tests/v2-bloque8-…`).
- **Cada fallo esperado**, en dos intentos, con el contador del deny de su ACL leído
  antes y después, y una prueba de control que demuestra que el destino funciona.
- **Excepciones documentadas:** las lecturas de contadores que faltaron o se tomaron en
  el router equivocado, y los intentos que se hicieron seguidos, están documentados en
  cada archivo de `tests/`.
- **Lo deducido se marca como deducido, y lo que no se pudo explicar queda como
  observación sin causa.** Ejemplo: en la redundancia del EtherChannel, apagar un enlace
  no perdió paquetes, pero al volver a encenderlo se perdieron 6 seguidos.

## Incidentes y limitaciones de Packet Tracer

Errores cometidos al construir la red ([detalle](docs/incidentes.md)):

| # | Incidente | Lección |
|---|---|---|
| 1 | VLAN nativa distinta en los extremos de un trunk | Cambiar los dos extremos seguidos |
| 2 | Exclusión DHCP que abarcaba dos redes | Una exclusión por red |
| 3 | Dominios públicos en los pools DHCP | Usar un dominio interno |
| 4 | Interfaz física apagada en router-on-a-stick | Encender la física y las subinterfaces |
| 5 | Red WAN sin anunciar en OSPF | Revisar todas las redes de cada router |
| 6 | Configuración de un router pegada en el otro | Revisar el prompt antes de pegar |
| 7 | Comandos de un switch pegados en otro: una PC sin red | Las listas de puertos son distintas en cada equipo |
| 8 | Puertos de acceso bloqueados por STP tras un cambio | Revisar el switch no raíz después de cada cambio de STP |
| 9 | Clave de OSPF con el marcador `<clave-ospf>` | Buscar `<` y `>` antes de ejecutar un comando copiado |

Packet Tracer no reproduce IOS completo. Las limitaciones más relevantes
([detalle](docs/limitaciones-packet-tracer.md)):
- **Hashes:** no hay scrypt, y la sal MD5 es fija.
- **Comandos inexistentes:** `show interfaces description`, `terminal length 0` y
  `switchport` sobre el Port-channel. En cada caso se usó otra evidencia.
- **Salidas incompletas:** PortFast no aparece como "Edge" y BPDU Guard no se ve en el
  detalle de STP.
- **Comportamientos sin causa determinada:** un usuario que dejó de autenticar en un
  solo router y pérdidas de paquetes al volver a encender un enlace del EtherChannel.

## Uso de IA

- **Claude Code** trabajó sobre los archivos del proyecto: auditó las configuraciones de
  la v1, preparó los planes de la v2 y de pruebas, revisó las salidas y los exports
  contra el diseño, transcribió la evidencia y redactó el registro de uso de IA, que
  Karla completa con lo que verificó y corrigió.
- **Claude en claude.ai** guió paso a paso la construcción de la v1, dio los comandos de
  Cisco IOS durante la v2 y ayudó a redactar el análisis de las predicciones, a partir de
  las respuestas de Karla.
- **Karla** tomó las decisiones de diseño, ejecutó todo en Packet Tracer, hizo las
  pruebas y revisó lo que propuso la IA.

Cada tarea tiene una entrada en [`docs/uso-de-ia.md`](docs/uso-de-ia.md) con lo que pidió
Karla, lo que propuso la IA, cómo se verificó y qué se corrigió. Incluye los errores de la
IA que Karla detectó. Por ejemplo, Claude Code propuso pasar a IPv6 sin hacer antes la
validación final, e indicó `terminal length 0` sin comprobar que existiera en el
simulador.

## Predicciones frente a resultados

Antes de empezar la v2, Karla escribió qué esperaba de las pruebas
([predicciones](docs/predicciones-v2.md), 2026-11-11).

| Predicción (texto de Karla) | Qué pasó en la v2 | Evidencia |
|---|---|---|
| "Quiero que las pruebas A, B y C sigan funcionando de la misma manera, o sea, al 100 %." | **Fase A:** las cuatro PCs con DHCP obtuvieron IP, gateway y DNS (A1 a A4). PC-TI, con IP fija, también (A5) | [`v2-dhcp-pcs.txt`](tests/v2-dhcp-pcs.txt) |
| (misma predicción) | **Fase B:** 16 de 23 pruebas dieron éxito; en dos de ellas, el primer ping perdió un paquete por ARP y la repetición llegó a 4 de 4. Las otras 7 fallaron en dos intentos (ver la fila siguiente) | [`v2-ping.txt`](tests/v2-ping.txt) |
| (misma predicción) | **Fase C:** 10 de 11 pruebas dieron éxito. En la C4.1 y la C4.2, el primer intento del navegador dio "Host Name Unresolved" y el segundo cargó la página. La C4.4 falló en dos intentos (ver la fila siguiente) | [`v2-dns-web.txt`](tests/v2-dns-web.txt) |
| "Las pruebas que pueden empezar a fallar son las que tienen el símbolo de precaución." | Las seis pruebas con ⚠ en la v1 (B2.5, B2.6, B3.7, B4.4, B4.5 y C4.4) fallaron en dos intentos, con el contador del deny de su ACL subiendo | [`v2-ping.txt`](tests/v2-ping.txt), [`v2-dns-web.txt`](tests/v2-dns-web.txt); ⚠ en [`plan-pruebas-v1.md`](docs/plan-pruebas-v1.md) |
| (misma predicción) | Fallaron también la B2.2 (PC-VEN hacia PC-INV) y la B4.3 (PC-ADM hacia la gestión de la sucursal), que no tenían ⚠ en la v1. Las dos son fallos esperados de la D7 | [`v2-ping.txt`](tests/v2-ping.txt) |
| "Los comandos que deben cambiar son los comandos show, por ejemplo: STP, trunks, puertos sin usar." | **STP:** Rapid PVST+, SW-HQ-1 raíz en todas las VLANs de la central, SW-HQ-2 secundaria y Po1 con LACP | v1: [`v1-sw-stp-vlans-trunks.txt`](tests/v1-sw-stp-vlans-trunks.txt). v2: [`v2-config-show.txt`](tests/v2-config-show.txt) (SW-04) |
| (misma predicción) | **Trunks:** nativa 999, solo las VLANs permitidas de cada trunk y negociación desactivada | v1: [`v1-sw-stp-vlans-trunks.txt`](tests/v1-sw-stp-vlans-trunks.txt). v2: [`v2-config-show.txt`](tests/v2-config-show.txt) (SW-02) |
| (misma predicción) | **Puertos sin uso:** en la VLAN 998, apagados y con la descripción "SIN USO" | v2: [`v2-config-show.txt`](tests/v2-config-show.txt) (SW-01) |

### Análisis de Karla

**Lo que quise decir y lo que acerté.** Con la primera predicción quería decir que las pruebas que ya funcionaban en la v1 siguieran funcionando, y que las que tenían ⚠ se comportaran según lo esperado. En ese sentido se cumplió: todo lo que debía seguir funcionando siguió funcionando, y las seis pruebas con ⚠ fallaron como estaba previsto. Pero lo escribí como "al 100 %", y eso mezcla dos cosas distintas: lo que debía seguir igual y lo que debía empezar a fallar.

**Lo que no anticipé.** Para la segunda predicción solo miré las pruebas que tenían ⚠ en la v1. No las relacioné con las decisiones de diseño de la v2 (aislar Invitados y limitar la gestión a TI), y por eso no predije que también fallarían la B2.2 y la B4.3. En los comandos show nombré los que más había usado en esa fase (STP, trunks y puertos sin uso), pero en la v2 cambiaron muchas más cosas: SSH, usuarios, ACLs, OSPF y NTP.

**Lo que más me sorprendió.** [La anomalía del usuario KarlaA](docs/limitaciones-packet-tracer.md#observaciones-sin-causa-determinada): la misma configuración funcionó en cuatro equipos y en R-SUC no. Fui descartando causas una por una y, como no pude determinar la causa, terminé creando un usuario nuevo en los cinco equipos.

**Lo que haría distinto.** Para predecir el resultado de un cambio, revisaría las decisiones de diseño, y no solo los problemas que había visto en la versión anterior. También aprendí que tengo que prestar más atención a los detalles para no cometer errores que ralenticen el proceso: escribir un marcador como `<clave-ospf>` en lugar de la clave real, aplicar comandos en el equipo equivocado o leer un contador en el router que no correspondía me obligaron a repetir trabajo. Revisar el prompt y el comando antes de presionar Enter me ahorra tiempo.

## Próximos pasos

1. **IPv6 (siguiente versión):** direcciones en los routers según el diseño, OSPFv3 y ACLs
   IPv6 equivalentes a las de IPv4, incluidas las VTY, para que el aislamiento no se
   pueda saltar por IPv6. Después, repetir las pruebas en IPv6
   ([bloque 9](docs/plan-v2.md)).
2. **Mejoras pendientes en la v2:**
   - Borrar el usuario `cisco` y las imágenes de ejemplo que Packet Tracer deja en los
     paneles de FTP y TFTP de SRV-TI.
   - Igualar el banner de R-HQ, que tiene un espacio de más.
3. **Investigaciones opcionales:** el primer intento fallido del navegador y las
   pérdidas al volver a encender un enlace del EtherChannel.

## Estructura

```
├── conexiones.md      cableado entre equipos
├── diagrams/          archivos .pkt de la v1 y la v2, y la topología
├── configurations/
│   ├── v1/            running-config de cada equipo (red base)
│   └── v2/            running-config después de las mejoras
├── tests/             salidas de comandos usadas como evidencia
├── evidence/          capturas de pantalla
└── docs/              auditoría, planes, pruebas, incidentes, limitaciones y uso de IA
```

## Contacto

[LinkedIn](https://www.linkedin.com/in/karla-daniela-araya-madrigal)
