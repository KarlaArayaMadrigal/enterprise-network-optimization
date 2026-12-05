# Incidentes y lecciones

> Proyecto de portafolio. Comercial Horizonte S.A. es una empresa ficticia y la red es
> una simulación en Cisco Packet Tracer.

Errores reales cometidos al construir la red, con cómo se detectaron, cómo se resolvieron
y qué se aprendió. Los incidentes 1 a 5 ocurrieron al armar la v1 (fase 2) y los 6 a 9
al aplicar las mejoras de la v2 (fase 4). No incluyen las debilidades puestas a propósito
en la v1, que están en `docs/auditoria-v1.md`.

## Incidentes

| # | Cuándo | Qué pasó | Cómo se detectó y resolvió | Lección |
|---|---|---|---|---|
| 1 | v1 | VLAN nativa distinta en los dos extremos de un trunk (SW-HQ-2 Fa0/1): STP bloqueó la VLAN 99 | Se devolvió la VLAN nativa a 1 | Cambiar los dos extremos de un trunk seguidos. En la v2 se aplicó al pasar a la nativa 999 |
| 2 | v1 | Exclusión DHCP con un rango entre dos redes (10.10.20.0 a 10.10.40.0) en R-HQ: habría dejado sin IP a Ventas | Se reemplazó por una exclusión por red | Una exclusión es un rango de direcciones, no una lista de redes |
| 3 | v1 | Dominios públicos (.com) en los pools DHCP | Se cambiaron por `horizonte.internal` | Usar un dominio que no pueda existir en Internet |
| 4 | v1 | Router-on-a-stick con la interfaz física apagada y una subinterfaz en `administratively down` (R-HQ y R-SUC) | `no shutdown` en las dos | La subinterfaz depende de la interfaz física: hay que encender las dos |
| 5 | v1 | La red WAN no se anunciaba en OSPF en R-HQ | Se agregó el `network` de la /30 | Revisar que cada router anuncie todas sus redes, incluido el enlace entre ellos |
| 6 | v2, bloque 2 | Configuración de un router pegada en el otro: al pegar en R-SUC las descripciones de R-HQ se crearon las subinterfaces .10, .20, .30 y .40. Los mismos comandos pegados en SW-HQ-1 se rechazaron todos | Se eliminaron con `no interface` y se escribieron las descripciones de R-SUC | El mismo error fue inofensivo en el switch y peligroso en el router, que aceptó los comandos. Revisar el prompt antes de pegar |
| 7 | v2, bloque 3 | Comandos de un switch pegados en otro: el rango Fa0/12-24 de SW-HQ-1 apagó en SW-HQ-2 el puerto de PC-INV, que quedó sin red | `show interfaces status`; se resolvió con `no shutdown`, sin violaciones de port-security | Las listas de puertos son distintas en cada equipo. Escribir línea por línea evita perder líneas, pero no aplicarlas en el equipo equivocado |
| 8 | v2, bloque 4 | Después de pasar a Rapid PVST+, y otra vez al cambiar las prioridades, los puertos de las tres PCs de SW-HQ-2 quedaron bloqueados ("Desg BLK") con PortFast activo. Solo en SW-HQ-2, el único switch que no es raíz | `shutdown` y `no shutdown` en los tres puertos, las dos veces, sin violaciones de port-security. No se repitió al subir el Po1. Hipótesis no confirmada, y debilitada porque no se repitió con el Po1: la sincronización de RSTP del switch no raíz bloquea los puertos de acceso porque Packet Tracer no los trata como edge | Después de cualquier cambio de STP, revisar los puertos de acceso del switch no raíz con `show spanning-tree` y un ping |
| 9 | v2, bloque 6 (detectado en el 7) | La clave de OSPF era literalmente `<clave-ospf>`: se escribió el marcador del comando sin reemplazarlo | Se vio en la running-config de R-HQ al revisar el cifrado. Se cambió en los dos routers y la vecindad volvió a FULL | Antes de ejecutar un comando copiado, buscar `<` y `>` en la línea |

## Casi incidentes (sin efecto comprobado)

- **VLAN nativa 99 en vez de 999** en SW-HQ-1 Gi0/1 (bloque 3, error de un dígito).
  `show interfaces trunk` lo detectó y se corrigió antes de seguir. No hay evidencia de
  su efecto, porque los pings se hicieron después de corregirlo. Efecto probable
  (análisis, no comprobado): la VLAN 99 saldría sin etiqueta hacia R-HQ, cuya
  subinterfaz .99 espera tramas etiquetadas, y la gestión de la central perdería su
  gateway.
- **Usuario sin contraseña** en SW-HQ-2 (bloque 7): al explorar con `?`, se ejecutó
  `username … privilege 15` sin `secret`. Se corrigió.
- **`enable secret` con texto de más** en R-SUC (bloque 7): todo lo que va después de
  `secret` forma parte de la contraseña. Se corrigió.
- **Línea de más en ACL6-INVITADOS** (bloque 9): al explorar con `?`, se presionó Enter
  sobre `permit icmp any any` y la línea se agregó después del deny final, sin efecto. Se
  quitó con `no permit icmp any any`.

## Lecciones de método

- **Escribir los comandos línea por línea** (bloque 3): al pegar bloques de comandos en la
  CLI de Packet Tracer se perdieron líneas (el trunk de SW-HQ-1 no cambió al primer
  intento). Desde entonces se escriben de a uno, comprobando el prompt.
- **Comprobar después de `login local`** (bloque 7): en SW-HQ-2, `login local` se perdió
  dos veces sin aviso. Desde entonces se hace un `do show` antes de salir de la línea.
- **Borrar la línea después de un `?`** (bloque 9): dos veces, un Enter después de
  explorar con `?` ejecutó un comando incompleto (el usuario sin contraseña en el bloque 7
  y la línea de más en la ACL6 de Invitados en el bloque 9). Después de consultar con `?`,
  borrar la línea antes de presionar Enter.
- **Pruebas después de cada bloque:** cada bloque de la v2 terminó con sus pruebas y la
  regresión de las anteriores, así que cada incidente se detectó en el bloque donde se
  produjo.
