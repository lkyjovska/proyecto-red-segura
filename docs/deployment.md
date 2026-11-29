# Guía de despliegue desde cero

Guía para reproducir el laboratorio siguiendo el orden en que se construyó. Cada fase termina con una **comprobación**: no se pasa a la siguiente hasta que funciona.

!!! note "Convenciones"
    Cada bloque indica en qué máquina se ejecuta. `<SECRETO_RADIUS>` y `<CONTRASEÑA>` son valores propios que hay que elegir.

## 0. Requisitos previos

| Elemento | Detalle |
|---|---|
| Equipo físico | CPU de 6-8 núcleos, **32 GB de RAM**, SSD de 1 TB |
| ISOs | Proxmox VE, OPNsense, Debian 12 netinst |
| Red | Un cable al router doméstico (bridge `vmbr0`) |
| Cliente | Un PC con navegador y SSH para administrar |

## 1. Proxmox VE y bridges

Se instala Proxmox en el equipo físico. Después se crea un bridge Linux por zona. Los bridges internos no llevan ninguna interfaz física, así que no tienen salida salvo a través de OPNsense.

**En pve1** (`/etc/network/interfaces`), esquema de un bridge interno:

```text
auto vmbr1
iface vmbr1 inet manual
    bridge-ports none
    bridge-stp off
    bridge-fd 0
```

| Bridge | Zona |
|---|---|
| vmbr0 | WAN (conectado a la NIC física) |
| vmbr1 | LAN |
| vmbr2 | DMZ |
| vmbr3 | WLAN |
| vmbr4 | Gestión (planificada) |

**Comprobación (en pve1):** `ip -br a` muestra los cinco bridges.

## 2. Firewall OPNsense (VM 100)

1. Crear la VM con una tarjeta de red por bridge (WAN, LAN, DMZ, WLAN).
2. Instalar OPNsense en disco. Si arranca mal con UEFI, desactivar Secure Boot en la VM.
3. Desde `Cliente-LAN`, abrir `https://10.10.10.1` y completar el asistente: hostname `OPNsense-fw`, dominio `redsegura.local`, y **desmarcar** el bloqueo de redes privadas (RFC1918) en la WAN, porque la WAN es una red doméstica.
4. Renombrar las interfaces (WAN, LAN, DMZ, WLAN) y asignar IPs: LAN 10.10.10.1/24, DMZ 10.10.20.1/24, WLAN 10.10.30.1/24.
5. Activar el servidor DHCP (Kea) en la LAN.

**Comprobación:** el panel web carga desde la LAN y `Cliente-LAN` sale a Internet.

## 3. Plantilla de VM Debian 12

Todas las VM de servicios siguen el mismo patrón. En el instalador, usar el modo texto (el gráfico puede quedarse bloqueado por una tarjeta de sonido) y marcar **servidor SSH** en la selección de programas.

**En cada VM Debian**, tras instalar:

```bash
su -
apt update && apt install -y sudo
usermod -aG sudo <USUARIO>
```

Se fija la IP en `/etc/network/interfaces` y se reinicia la red:

```bash
sudo systemctl restart networking
ip a
ping -c 4 8.8.8.8
```

## 4. Directorio: Samba AD DC (`dc01`)

**En dc01** (10.10.10.10):

```bash
sudo apt update && sudo apt install -y samba krb5-config krb5-user
sudo systemctl stop smbd nmbd winbind
sudo systemctl disable smbd nmbd winbind
sudo mv /etc/samba/smb.conf /etc/samba/smb.conf.orig
sudo samba-tool domain provision --use-rfc2307 --interactive
```

En el asistente: realm `REDSEGURA.LOCAL`, dominio `REDSEGURA`, rol `dc` y DNS `SAMBA_INTERNAL`. Después:

```bash
sudo cp /var/lib/samba/private/krb5.conf /etc/krb5.conf
sudo systemctl unmask samba-ad-dc
sudo systemctl enable samba-ad-dc
sudo systemctl start samba-ad-dc
sudo systemctl status samba-ad-dc
```

Unidades organizativas, grupos y usuarios de prueba:

```bash
sudo samba-tool ou create "OU=IT-Admins"
sudo samba-tool ou create "OU=VPN-Users"
sudo samba-tool ou create "OU=WiFi-Users"
sudo samba-tool group add vpn-users --groupou="OU=VPN-Users"
sudo samba-tool group add wifi-users --groupou="OU=WiFi-Users"
sudo samba-tool group add it-admins --groupou="OU=IT-Admins"
sudo samba-tool user create testvpn --userou="OU=VPN-Users"
sudo samba-tool user create testwifi --userou="OU=WiFi-Users"
sudo samba-tool user create testadmin
sudo samba-tool group addmembers vpn-users testvpn
sudo samba-tool group addmembers wifi-users testwifi
sudo samba-tool group addmembers it-admins testadmin
sudo samba-tool group listmembers vpn-users
```

**Comprobación:** `listmembers` muestra a cada usuario en su grupo.

## 5. FreeRADIUS con LDAP (`freeradius01`)

**En freeradius01** (10.10.10.20):

```bash
sudo apt install freeradius freeradius-utils freeradius-ldap
cd /etc/freeradius/3.0/mods-enabled
sudo ln -s ../mods-available/ldap ldap
sudo systemctl stop freeradius
sudo freeradius -X          # modo depuración; salir con Ctrl+C
sudo systemctl start freeradius
sudo systemctl status freeradius
```

Ajustes que hicieron falta para que funcionara contra Samba AD (detalle en el [manual](user_manual.md#problemas-resueltos)):

- `TLS_REQCERT never` en `/etc/ldap/ldap.conf` y `require_cert = 'allow'` en el módulo `ldap`.
- Filtro de usuario por `sAMAccountName` (no `uid`).
- `Auth-Type := LDAP` con la `L`, `D`, `A`, `P` en mayúsculas.
- Filtro de grupos con `objectClass=group` (no `posixGroup`).
- Cuenta de servicio `svc-radius` en el AD para las consultas LDAP.

!!! warning "Depuración y servicio"
    `freeradius -X` es solo para depurar. Al terminar hay que volver a arrancar el servicio con `systemctl start freeradius`, o la autenticación deja de funcionar.

**Comprobación:** `radtest` con un usuario de prueba devuelve `Access-Accept`.

## 6. VPN OpenVPN en OPNsense

Todo se hace en la interfaz web de OPNsense (`https://10.10.10.1`):

1. Crear una autoridad de certificación interna: **RedSegura-CA**.
2. Emitir un certificado de servidor para OPNsense.
3. Añadir `freeradius01` (10.10.10.20, puerto 1812) como servidor de autenticación.
4. Crear el servidor OpenVPN: **UDP 1194**, túnel `10.10.40.0/24`, autenticación contra el servidor RADIUS.
5. Dar de alta OPNsense como cliente en `clients.conf` de FreeRADIUS con su secreto `<SECRETO_RADIUS>`.
6. Crear la regla que permita `10.10.40.0/24` hacia `10.10.10.0/24`.
7. Exportar el perfil `.ovpn` del cliente.

**Comprobación:** `testvpn` conecta desde un equipo externo y llega por SSH a `dc01`; `testwifi` es rechazado.

!!! tip "Copiar certificados sin errores"
    Si hay que pasar un certificado entre máquinas, mejor `termbin` que copiar a mano, y comparar el hash en ambos lados: `sha256sum ca.pem`.

## 7. DMZ: servidor web y proxy inverso

1. Crear `web01` (VM 104, 2 vCPU, 2 GB, 25 GB) y `proxy01` (VM 105, 1 vCPU, 1 GB, 15 GB) en el bridge `vmbr2`.
2. En OPNsense, crear primero las **8 reglas de aislamiento** de la DMZ: bloquear con registro hacia LAN, WLAN, Gestión y VPN, y permitir hacia Internet solo TCP 80, TCP 443 y DNS (UDP y TCP 53).
3. Como DNS de las VM de la DMZ se usa `1.1.1.1`, porque `dc01` está en la LAN y la DMZ no puede alcanzarla.

**En web01 y proxy01:**

```bash
sudo apt install -y nginx
sudo systemctl status nginx
```

Certificado autofirmado para `proxy01` (RSA 2048, 825 días):

```bash
sudo mkdir -p /etc/nginx/ssl
sudo openssl req -x509 -nodes -newkey rsa:2048 -days 825 \
  -keyout /etc/nginx/ssl/proxy01.key -out /etc/nginx/ssl/proxy01.crt \
  -subj "/CN=proxy01.redsegura.local"
```

En Nginx de `proxy01` hay dos bloques `server`: uno en el puerto 80 que redirige con `301` a HTTPS, y otro en el 443 con `proxy_pass` hacia `http://10.10.20.20`.

Publicación: en OPNsense, `Cortafuegos → NAT → Destination NAT`, WAN, puertos 80 y 443 → `10.10.20.10`.

**Comprobación:** desde `Cliente-LAN` el navegador muestra la página de `web01` a través de `proxy01`, y `ping` desde `web01` hacia la LAN falla (100 % de pérdida).

## 8. WLAN con 802.1X

Como no hay hardware wifi compatible con WPA2-Enterprise, el punto de acceso es una VM con **hostapd en modo cableado**.

### 8.1 Autenticador `hostapd01`

VM 106 (Debian 12, 10.10.30.20) en `vmbr3`. En `/etc/hostapd/hostapd.conf`:

```text
interface=ens18
driver=wired
ieee8021x=1
auth_server_addr=10.10.10.20
auth_server_port=1812
auth_server_shared_secret=<SECRETO_RADIUS>
```

Se da de alta `hostapd01` como cliente `wifi-nas` en `clients.conf` de FreeRADIUS.

### 8.2 Que el bridge deje pasar EAPOL

Linux descarta por defecto las tramas EAPOL en un bridge. Hay que permitirlas.

**En pve1** (no persiste tras reiniciar, hay que añadirlo a un script de arranque):

```bash
echo 8 > /sys/class/net/vmbr3/bridge/group_fwd_mask
```

### 8.3 PEAP-MSCHAPv2 y dominio

**En freeradius01**, certificado propio para el túnel PEAP:

```bash
cd /etc/freeradius/3.0/certs
chmod +x bootstrap          # si da "Permiso denegado"
make clean && ./bootstrap
```

En `eap.conf`: método por defecto `peap`, `tls-config tls-common` apuntando a los certificados nuevos y `mschapv2` en la fase 2.

Para que MSCHAPv2 valide contra el AD, `freeradius01` se une al dominio:

```bash
sudo apt install winbind samba krb5-user
sudo net ads join -U Administrator
sudo net ads testjoin       # debe responder "Join is OK"
sudo wbinfo -u              # lista los usuarios del AD
```

En el módulo `mschap` se indica `ntlm_auth` con la ruta correcta y el dominio. En `dc01`, en `smb.conf`, hay que permitir el reto-respuesta:

```text
ntlm auth = mschapv2-and-ntlmv2-only
```

En el módulo `ldap` se pone `chase_referrals = no`, o aparecen tiempos de espera.

### 8.4 Cliente de prueba

**En Cliente-LAN**, interfaz `ens19` en `vmbr3`, con `wpa_supplicant`:

```text
network={
    key_mgmt=IEEE8021X
    eap=PEAP
    identity="testwifi"
    phase1="peaplabel=0"
    phase2="autheap=MSCHAPV2"
    ca_cert="/etc/wpa_supplicant/ca.pem"
}
```

**Comprobación:** el registro de `wpa_supplicant` termina en `EAPOL authentication completed - result=SUCCESS`.

### 8.5 Filtro real por MAC (ebtables)

En `pve1`, sobre el bridge `vmbr3`: política de denegación por defecto, una excepción para `hostapd01`, y una cadena `WLAN_CLIENTS` que contiene solo las reglas `ACCEPT` de las MAC autorizadas y, al final, el `DROP`.

```bash
sudo ebtables -I WLAN_CLIENTS 1 -s <MAC_CLIENTE> -j ACCEPT   # origen
sudo ebtables -I WLAN_CLIENTS 1 -d <MAC_CLIENTE> -j ACCEPT   # destino
sudo ebtables -L --Lc                                        # verificar
```

Se usa `-I … 1` y no `-A`, para que cada `ACCEPT` quede **antes** del `DROP`. Las reglas se reconstruyen en cada arranque con un servicio systemd propio, porque en Debian no existe `ebtables-persistent`. Un script `wlan-enforce.sh` en `pve1` añade o quita MAC, y `hostapd01` lo invoca por SSH con una clave restringida (`command="…"`, sin shell, sin reenvíos).

**Comprobación:** `testwifi` consigue red con 0 % de pérdida; `testvpn`, aunque se autentique, queda bloqueado en capa 2.

## 9. Fases planificadas

Pendientes de despliegue: Zabbix y agentes, Wazuh (SIEM/HIDS) y Proxmox Backup Server con pruebas de restauración. En la WLAN falta enganchar `hostapd_cli -i ens18 -a <script>` para que el alta y baja de MAC sea automática en cada evento `AP-STA-CONNECTED` y `AP-STA-DISCONNECTED`.
