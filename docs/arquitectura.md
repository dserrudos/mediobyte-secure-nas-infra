# Arquitectura y componentes

## Hardware

Un único servidor físico, un **HP Workstation Z230**, que aloja todas las máquinas virtuales.

## Acceso remoto: Tailscale

Tailscale se ejecuta en un **contenedor Docker** y es la puerta de acceso remoto: da un túnel VPN para que el equipo administre la infraestructura desde fuera sin exponer los paneles a Internet.

## Virtualización: Proxmox VE

Proxmox VE es el hipervisor y la capa base del servidor. Sobre él se crean las VMs del proyecto: TrueNAS SCALE, OPNsense, Ubuntu Server (con Wazuh) y Ubuntu Desktop. Se usan **snapshots de Proxmox** de las VMs y del contenedor Docker antes de cada fase de cambios, como medida contra la pérdida de configuración.

## Red y seguridad perimetral: OPNsense

- Firewall y control de red en su propia VM.
- Interfaces WAN y LAN, enrutamiento y NAT.
- Segmentación de la red interna (VLAN).
- DHCP y DNS para la red interna.
- Detección y prevención de intrusos (IDS/IPS).

## Almacenamiento: TrueNAS SCALE

- Pool ZFS en **RAID-Z1**, con datasets y snapshots automáticos.
- Recursos compartidos por **SMB** y **NFS**.
- Usuarios y permisos gestionados con **grupos de seguridad** (por ejemplo, grupos ASIR y SMR) en lugar de usuarios sueltos.
- **Cifrado ZFS por dataset**.

## Monitorización: Wazuh

- Wazuh (SIEM) corre en la VM **Ubuntu Server**, con su indexador (OpenSearch) para guardar e indexar logs.
- Agentes instalados en los equipos Ubuntu para recoger eventos.
- Alertas y detección de eventos de seguridad en tiempo real.
- Paneles web de gestión (Proxmox, TrueNAS, Wazuh) con medidas de securización.

## Cómo encajan las piezas

1. Los administradores entran por Tailscale.
2. Proxmox aloja todas las VMs y guarda snapshots para poder volver atrás.
3. OPNsense filtra y segmenta el tráfico de la red interna.
4. TrueNAS sirve los datos a los equipos de la red interna.
5. Los agentes Wazuh envían eventos al servidor Wazuh para su análisis.

## Detalles que quedan por documentar

Estos datos no aparecen en el material de partida y se dejan sin rellenar a propósito:

- Direccionamiento de red, VLAN concretas y reglas del firewall.
- Recursos (CPU, RAM, disco) asignados a cada VM.
- Cuántos discos forman el RAID-Z1 y si TrueNAS los ve de forma directa o como discos virtuales.
- Dónde se ejecuta exactamente el contenedor Docker de Tailscale.
- Cuántos agentes Wazuh hay y en qué equipos.
