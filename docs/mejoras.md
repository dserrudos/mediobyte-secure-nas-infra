# Puntos de mejora y siguientes pasos

Valoración técnica de la arquitectura tal como está documentada. Pensada como guía para reconstruirla o llevarla más lejos.

## Lo que funciona bien

- **Separar por funciones** (firewall, NAS, SIEM, VPN) facilita reconstruir y probar cada pieza.
- **Permisos por grupos** y **cifrado por dataset** son buenas prácticas reales.
- **Snapshots antes de cada cambio** reducen el riesgo al experimentar.
- **VPN en lugar de exponer paneles** es la decisión correcta para administración remota.

## Limitaciones a tener en cuenta

1. **Un solo servidor físico es un punto único de fallo.** Si falla el hardware, caen NAS, firewall y SIEM a la vez.
2. **ZFS sobre discos virtuales no protege de un fallo de disco físico.** Para que RAID-Z1 tenga sentido real, TrueNAS debería recibir los discos directamente (paso del controlador o de los discos a la VM).
3. **Un snapshot no es una copia de seguridad.** Vive en el mismo equipo. Falta una réplica en otro disco, otro equipo o fuera de la oficina.
4. **Todo en el mismo host mezcla funciones críticas.** Firewall y SIEM en el mismo hardware que los datos que protegen es válido para un laboratorio, menos para producción.
5. **Wazuh necesita recursos.** El indexador consume bastante RAM y disco; conviene medirlo antes de dimensionar.

## Siguientes pasos

- Replicar los datasets a un segundo equipo o a un almacenamiento externo.
- Pasar los discos reales a TrueNAS y definir la política de reemplazo de discos.
- Documentar direccionamiento, VLAN y reglas del firewall como configuración reproducible.
- Valorar separar el firewall en hardware propio.
- Añadir pruebas periódicas de restauración.
