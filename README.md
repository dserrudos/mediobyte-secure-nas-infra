# MedioByte: NAS seguro para PYME en un solo servidor

Infraestructura que reúne **almacenamiento, firewall, monitorización de seguridad y acceso remoto** en un único servidor físico, separando cada función en su propia máquina virtual. Proyecto de grupo del ciclo de Administración de Sistemas Informáticos en Red (ASIR).

**Idea central:** una pequeña empresa guarda sus datos en un servidor que controla ella misma, sin cuotas de nube y con las mismas capas de seguridad que se piden en entornos profesionales: permisos por grupos, cifrado, copias, firewall con IPS y un SIEM que lo vigila todo.

## Arquitectura

El acceso remoto entra por **Tailscale** (VPN, en un contenedor Docker). Todo lo demás corre sobre **Proxmox VE**, que es la capa base: el hipervisor del servidor físico. Cada función es una VM dentro de Proxmox.

![Diagrama de la arquitectura de MedioByte](docs/1-arquitectura-mediobyte.jpg)

*Diagrama general de la arquitectura.* Versión en texto:

```
                          Internet
                             │
                  ┌──────────┴───────────┐
                  │  Tailscale (VPN)     │  acceso remoto seguro
                  │  contenedor Docker   │  y gestión de red
                  └──────────┬───────────┘
                             │
┌────────────────────────────┴─────────────────────────────────┐
│  Servidor físico: HP Workstation Z230                        │
│ ┌──────────────────────────────────────────────────────────┐ │
│ │  Proxmox VE (hipervisor, snapshots de VMs)               │ │
│ │                                                          │ │
│ │ ┌────────────┐ ┌────────────┐ ┌────────────┐ ┌─────────┐ │ │
│ │ │  TrueNAS   │ │  OPNsense  │ │  Ubuntu    │ │ Ubuntu  │ │ │
│ │ │  SCALE     │ │ firewall y │ │  Server    │ │ Desktop │ │ │
│ │ │ ZFS RAID-Z1│ │ control de │ │ con Wazuh  │ │         │ │ │
│ │ │ SMB, NFS   │ │ red        │ │ (SIEM)     │ │         │ │ │
│ │ └────────────┘ └────────────┘ └────────────┘ └─────────┘ │ │
│ └──────────────────────────────────────────────────────────┘ │
└──────────────────────────────────────────────────────────────┘
```

Detalle de cada pieza en [docs/arquitectura.md](docs/arquitectura.md).

## Qué se puede hacer con esta arquitectura

- Ofrecer carpetas compartidas (SMB/NFS) con permisos por grupos de seguridad.
- Cifrar datos por dataset y recuperar versiones anteriores con snapshots.
- Segmentar la red y filtrar el tráfico con OPNsense, con detección de intrusos (IPS).
- Recoger logs de los equipos con agentes Wazuh y recibir alertas en tiempo real.
- Administrar todo de forma remota y segura por VPN, sin abrir puertos de gestión a Internet.
- Reconstruir o mover cualquier servicio por separado, porque cada función vive en su propia VM.

## Por qué se diseñó así

| Decisión | Motivo |
|---|---|
| Un solo servidor con Proxmox VE | Consolidar servicios en hardware modesto y poder tomar snapshots de cada VM antes de tocar nada. |
| Una VM por función | Aislar fallos y poder reconstruir una pieza sin afectar a las demás. |
| TrueNAS SCALE con ZFS RAID-Z1 | Integridad de datos, snapshots y cifrado por dataset sin licencias. |
| OPNsense como firewall y control de red | Un único punto de control del tráfico, con NAT, segmentación e IPS. |
| Wazuh como SIEM | Monitorización centralizada y alertas, con herramientas abiertas. |
| Tailscale | Acceso remoto sin exponer servicios y fácil de repartir entre administradores. |

## Documentación

- [Arquitectura y componentes](docs/arquitectura.md)
- [Equipo y reparto del trabajo](docs/equipo.md)
- [Puntos de mejora y siguientes pasos](docs/mejoras.md)

## Equipo

Proyecto realizado en grupo (grupo MedioByte). Cada miembro montó y documentó una parte; el reparto está en [docs/equipo.md](docs/equipo.md).

## Nota sobre este repositorio

Es documentación de diseño. No contiene configuraciones reales, direcciones IP ni credenciales. La única imagen es el diagrama de arquitectura.

cloud_browser_execute_js
