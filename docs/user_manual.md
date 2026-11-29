# Manual de uso y resolución de problemas

## 1. Acceso a los servicios

| Qué | Dónde | Desde |
|---|---|---|
| Panel de OPNsense | `https://10.10.10.1` | `Cliente-LAN` (el aviso de certificado es esperado: es autofirmado) |
| Servicio web publicado | `https://10.10.20.10` | `Cliente-LAN` |
| Proxmox VE | Interfaz web de `pve1` | Red doméstica o túnel SSH |
| SSH a las VM | `ssh usuario@IP` | `Cliente-LAN` |

## 2. Comprobaciones rápidas de salud

**En freeradius01:**

```bash
sudo systemctl status freeradius      # debe estar "active (running)"
sudo wbinfo -t                        # confianza con el dominio: "succeeded"
sudo net ads testjoin                 # "Join is OK"
```

**En dc01:**

```bash
sudo systemctl status samba-ad-dc
sudo samba-tool group listmembers wifi-users
```

**En pve1:**

```bash
cat /sys/class/net/vmbr3/bridge/group_fwd_mask   # debe devolver 8
sudo ebtables -L --Lc                            # reglas de la WLAN y contadores
```

**En hostapd01:**

```bash
hostapd_cli -i ens18 all_sta          # clientes autenticados
```

## 3. Pruebas de aceptación

| Prueba | Resultado esperado |
|---|---|
| `testvpn` por VPN | Conecta y llega por SSH a `dc01` |
| `testwifi` por VPN | **Rechazado** (no está en `vpn-users`) |
| `testwifi` por 802.1X | `EAPOL authentication completed - result=SUCCESS` y red en la LAN |
| `testvpn` por WLAN | Se autentica, pero **sin red**: lo bloquea ebtables |
| `web01` → ping a la LAN | 100 % de pérdida (aislamiento de la DMZ) |
| `web01` → Internet | Funciona (80, 443 y DNS) |
| Reinicio completo de `pve1` | Todo sigue funcionando sin tocar nada |

## Problemas resueltos

Cada fila es una incidencia real del proyecto, con su causa y la solución aplicada.

### Instalación y red

| Síntoma | Causa | Solución |
|---|---|---|
| El instalador gráfico de Debian se queda bloqueado | Detecta una tarjeta de sonido y se cuelga | Usar el instalador en **modo texto** |
| Falla el DNS al instalar paquetes en `web01` | El DNS (`10.10.10.10`) está en la LAN y la regla DMZ → LAN lo bloquea | Usar `1.1.1.1` como DNS. Es una comprobación involuntaria de que el aislamiento funciona |
| Tras arrancar `web01`, vuelve el fallo de DNS | La corrección hecha en el instalador no persiste en el sistema instalado | `echo "nameserver 1.1.1.1" > /etc/resolv.conf` tras el primer arranque |
| `Cliente-LAN` pierde toda la red tras reiniciar | El perfil "Wired connection 1" de NetworkManager quedó asociado a `ens19` en vez de `ens18` | `nmcli connection modify` para devolverlo a `ens18` |
| Un ping desde la DMZ no responde | ICMP está bloqueado a propósito | No es un fallo: forma parte de la matriz de aislamiento |

### FreeRADIUS y LDAP

| Síntoma | Causa | Solución |
|---|---|---|
| Error TLS al consultar el AD | El certificado de `dc01` no se verifica | `TLS_REQCERT never` en `/etc/ldap/ldap.conf` y `require_cert = 'allow'` |
| LDAP no encuentra a los usuarios | El filtro buscaba por `uid` | Cambiarlo a `sAMAccountName` |
| La autenticación LDAP no se activa | `Auth-Type` con minúsculas | Escribir `Auth-Type := LDAP` en mayúsculas |
| No se reconocen los grupos | Se usaba `posixGroup` | Filtro `objectClass=group` (Active Directory) |
| Tras depurar, nadie se autentica | Se dejó FreeRADIUS en modo `-X` | Parar el modo debug y `systemctl start freeradius` |
| El módulo LDAP intenta escribir y falla | La cuenta `svc-radius` no tiene permisos de escritura | Comentar la línea de escritura en el módulo |
| Respuestas muy lentas del módulo LDAP | `chase_referrals = yes` | Ponerlo en `no` |

### VPN

| Síntoma | Causa | Solución |
|---|---|---|
| La CA llega corrupta al cliente | Se copió a mano | Transferir con `termbin` y comparar `sha256sum` en ambos extremos |
| La VPN conecta pero no se llega a la LAN | Faltaba la regla OpenVPN → LAN | Permitir `10.10.40.0/24` hacia `10.10.10.0/24` en OPNsense |

### WLAN 802.1X

| Síntoma | Causa | Solución |
|---|---|---|
| `hostapd` no arranca | Parámetro `auth_sever_port` mal escrito | Corregir a `auth_server_port=1812` |
| `hostapd01` no consigue DNS ni paquetes | No había regla de salida en la WLAN | Regla temporal en OPNsense para la instalación |
| No llegan las tramas EAPOL al autenticador | El bridge cumple IEEE 802.1D y descarta la dirección reservada `01:80:C2:00:00:03` | `echo 8 > /sys/class/net/vmbr3/bridge/group_fwd_mask` |
| Tras reiniciar `pve1` vuelve el fallo | `group_fwd_mask` no persiste | Añadirlo al script de arranque |
| EAP-MD5 siempre rechazado | FreeRADIUS necesita la contraseña en claro y AD no la expone | Migrar a **PEAP-MSCHAPv2** |
| `wpa_supplicant` rechaza el servidor | Faltaba el certificado de la CA en el cliente | Copiar `ca.pem` y verificar con `sha256sum` |
| `Access-Reject` en la fase 2 de MSCHAPv2 | FreeRADIUS autenticaba internamente | Unir `freeradius01` al dominio y delegar en `ntlm_auth` |
| `net ads join` falla | `resolv.conf` apuntaba a OPNsense, no a `dc01` | Poner `10.10.10.10` como DNS |
| No hay respuesta de RADIUS desde la WLAN | Faltaba la regla UDP 1812 entre `hostapd01` y `freeradius01` | Añadirla en OPNsense (se diagnosticó con `tcpdump` y *Live View*) |
| MSCHAPv2 rechazado por el dominio | Política NTLM por defecto de Samba | `ntlm auth = mschapv2-and-ntlmv2-only` en `smb.conf` de `dc01` |
| `testvpn` sigue teniendo red por la WLAN | FreeRADIUS no filtra por grupo en 802.1X | Filtro real en la capa 2 con ebtables |
| Se cae toda la red tras activar ebtables | `-P FORWARD DROP` es global, no solo de `vmbr3` | Poner el `DROP` dentro de la cadena `WLAN_CLIENTS` |
| Una MAC autorizada sigue bloqueada | La regla `ACCEPT` quedó detrás del `DROP` | Insertar con `-I WLAN_CLIENTS 1`, no con `-A` |
| Error al borrar reglas con el script | El nombre de la cadena estaba mal escrito (`WLAN-CLIENTS`) | Corregir a `WLAN_CLIENTS` |

## Pendiente

- Enganchar `hostapd_cli -a` para automatizar por completo el alta y baja de MAC.
- Segunda interfaz en `hostapd01` para llegar a la red de gestión de `pve1`.
- Zabbix, Wazuh y Proxmox Backup Server.
