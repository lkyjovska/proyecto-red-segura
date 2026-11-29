# Proyecto Red Segura

Laboratorio de red segura y segmentada que reproduce, a pequeña escala y con criterios profesionales, la red de una organización: un perímetro defendido por un firewall, varias zonas de seguridad, identidad centralizada, acceso remoto autenticado y una red inalámbrica protegida con 802.1X.

Todo corre en **un único nodo Proxmox VE** (`pve1`) y está documentado en un diario técnico de 20 partes, del que sale esta documentación.

## Qué incluye

| Zona | Servicios | Estado |
|---|---|---|
| Perímetro | OPNsense (firewall, router, NAT, Kea DHCP) | ✅ Hecho |
| LAN | Samba AD DC (`REDSEGURA.LOCAL`), FreeRADIUS, cliente de pruebas | ✅ Hecho |
| VPN | OpenVPN en OPNsense, autenticación RADIUS + LDAP con CA propia | ✅ Hecho |
| DMZ | Servidor web (Nginx), proxy inverso con TLS, NAT 80/443 | ✅ Hecho |
| WLAN | Punto de acceso simulado (hostapd), 802.1X PEAP-MSCHAPv2, filtrado por MAC con ebtables | ✅ Hecho (automatización final pendiente) |
| Gestión | Zabbix, Wazuh, Proxmox Backup Server | ⏳ Planificado |

## Tecnologías

Proxmox VE · OPNsense · Debian 12 · Samba AD DC · FreeRADIUS 3 · OpenVPN · Nginx · hostapd · wpa_supplicant · ebtables · OpenSSL

## Enlaces rápidos

- [Arquitectura](architecture.md): zonas, IPs y diagramas.
- [Guía de despliegue](deployment.md): cómo montarlo desde cero.
- [Manual y troubleshooting](user_manual.md): comprobaciones y problemas ya resueltos.

!!! warning "Secretos"
    Esta documentación no contiene contraseñas ni secretos reales. Donde aparece `<SECRETO_RADIUS>` o `<CONTRASEÑA>`, hay que poner un valor propio.

## Estructura del repositorio

```text
.
├── README.md          # portada del repositorio
├── mkdocs.yml         # configuración de la web de documentación
└── docs/
    ├── README.md      # esta página
    ├── architecture.md
    ├── deployment.md
    └── user_manual.md
```

Para ver la documentación como web en local:

```bash
python -m pip install mkdocs-material
mkdocs serve
```
