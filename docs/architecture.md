# Arquitectura

Todo el tráfico entre zonas pasa por **OPNsense**, que tiene una interfaz en cada zona. Cada zona es un *bridge* Linux de Proxmox sin salida física propia, de modo que solo se comunican a través del firewall.

## Diagrama de red

```mermaid
flowchart TB
    INET(("Internet / router doméstico")) --- WAN
    subgraph PVE["pve1 · Proxmox VE"]
        direction TB
        FW["OPNsense-fw · VM100"]
        WAN["vmbr0 · WAN"] --- FW
        FW --- LAN["vmbr1 · LAN 10.10.10.0/24"]
        FW --- DMZ["vmbr2 · DMZ 10.10.20.0/24"]
        FW --- WLAN["vmbr3 · WLAN 10.10.30.0/24"]
        FW --- VPN["OpenVPN · 10.10.40.0/24"]
        LAN --- DC["dc01 · VM102 · Samba AD DC"]
        LAN --- RAD["freeradius01 · VM103"]
        LAN --- CL["Cliente-LAN · VM101"]
        DMZ --- PX["proxy01 · VM105"]
        DMZ --- WEB["web01 · VM104"]
        WLAN --- AP["hostapd01 · VM106"]
    end
```

## Zonas de seguridad

| Zona | Red | Gateway | Qué aloja | Confianza |
|---|---|---|---|---|
| WAN | Red del router doméstico | Router ISP | Salida a Internet | Ninguna |
| LAN | 10.10.10.0/24 | 10.10.10.1 | AD DC, FreeRADIUS, cliente | Alta |
| DMZ | 10.10.20.0/24 | 10.10.20.1 | Proxy inverso y servidor web | Baja |
| WLAN | 10.10.30.0/24 | 10.10.30.1 | Punto de acceso y clientes wifi | Media |
| VPN | 10.10.40.0/24 | OpenVPN | Clientes remotos | Media |

## Inventario de máquinas virtuales

| VM | ID | Nombre | Zona | IP | SO |
|---|---|---|---|---|---|
| Firewall | 100 | OPNsense-fw | Todas | 10.10.10.1 / 10.10.20.1 / 10.10.30.1 | OPNsense |
| Cliente de pruebas | 101 | Cliente-LAN | LAN (+WLAN) | 10.10.10.50 | Debian + Xfce |
| Controlador de dominio | 102 | dc01 | LAN | 10.10.10.10 | Debian 12 |
| RADIUS | 103 | freeradius01 | LAN | 10.10.10.20 | Debian 12 |
| Servidor web | 104 | web01 | DMZ | 10.10.20.20 | Debian 12 |
| Proxy inverso | 105 | proxy01 | DMZ | 10.10.20.10 | Debian 12 |
| Punto de acceso | 106 | hostapd01 | WLAN | 10.10.30.20 | Debian 12 |

Dominio: `REDSEGURA.LOCAL`. Usuarios de prueba: `testvpn` (grupo `vpn-users`), `testwifi` (`wifi-users`) y `testadmin` (`it-admins`).

## Política de filtrado entre zonas

| Origen → Destino | Política | Motivo |
|---|---|---|
| DMZ → LAN, WLAN, VPN | **Bloqueado y registrado** | Si se compromete un servicio público, no debe llegar a la red interna |
| DMZ → Internet | Solo TCP 80, TCP 443, TCP/UDP 53 | Actualizaciones y DNS |
| WAN → DMZ | Solo 80/443, redirigidos a `proxy01` | Única publicación hacia fuera |
| LAN → DMZ | Permitido | Administración y pruebas |
| VPN → LAN | Permitido (tras autenticar) | Acceso remoto |
| WLAN → LAN | Solo lo imprescindible | Zona intermedia |

## Flujo de la VPN

```mermaid
sequenceDiagram
    participant U as Cliente VPN
    participant O as OPNsense (OpenVPN)
    participant R as FreeRADIUS
    participant D as Samba AD (LDAP)
    U->>O: Conexión UDP 1194 + certificado
    O->>R: Access-Request (usuario y contraseña)
    R->>D: Búsqueda LDAP y pertenencia a vpn-users
    D-->>R: Usuario válido y grupo correcto
    R-->>O: Access-Accept
    O-->>U: Túnel establecido (10.10.40.0/24)
```

## Flujo de la WLAN con 802.1X

```mermaid
sequenceDiagram
    participant C as Cliente (wpa_supplicant)
    participant A as hostapd01 (autenticador)
    participant R as FreeRADIUS
    participant D as dc01 (AD)
    C->>A: EAPOL-Start
    A->>R: Access-Request (RADIUS UDP 1812)
    R-->>C: Túnel PEAP (certificado del servidor)
    C->>R: MSCHAPv2 dentro del túnel
    R->>D: ntlm_auth contra el dominio (winbind)
    D-->>R: Credenciales válidas
    R-->>A: Access-Accept
    A-->>C: Puerto autorizado
```

!!! note "Quién bloquea de verdad"
    FreeRADIUS **autentica** pero no filtra por grupo en la WLAN: `testvpn` también puede autenticarse por 802.1X. El control real de acceso lo hace **ebtables** en el bridge `vmbr3`, con una lista blanca de direcciones MAC (cadena `WLAN_CLIENTS`).

## Decisiones de diseño

1. **Un bridge por zona** en lugar de VLAN: aislamiento simple y comprobable.
2. **Identidad única:** el mismo AD valida VPN y WLAN a través de FreeRADIUS.
3. **PEAP-MSCHAPv2** en vez de EAP-MD5: MD5 necesita la contraseña en claro y AD no la expone.
4. **AP simulado** con hostapd en modo cableado: no se dispone de hardware wifi compatible con WPA2-Enterprise.
5. **Aislamiento verificado:** la DMZ bloquea hacia la LAN y se ha comprobado con pruebas reales.
6. **Filtro en la capa 2** (ebtables en el bridge): garantiza que un cliente rechazado no obtiene red aunque sepa la IP.
