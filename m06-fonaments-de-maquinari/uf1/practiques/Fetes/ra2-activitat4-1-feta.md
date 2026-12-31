# Manual tècnic d'administració: desplegament i clonació d'imatges amb FOG Project

## 1. Arquitectura de la infraestructura i xarxa
La infraestructura s'executa sobre **Oracle VirtualBox** utilitzant una topologia aïllada basada en túnels UDP (`UDPTunnel`) i un pont de xarxa Linux (`br0`) al servidor central per evitar conflictes amb el servidor DHCP de la xarxa física/anfitrió.

### 1.1 Inventari de màquines virtuals

| Rol | Nom de la MV | Sistema Operatiu | Firmware | IP / Xarxa |
| :---: | :---: | :---: | :---: | :---: |
| **Servidor FOG** | FOG-LU-SER (`MV-FOG`) | AlmaLinux (64-bit) | BIOS | `192.168.23.10/24` (`br0`) + NAT |
| **Client Mestre 1** | FOG-LU-WIN-CL1 (`MV-WIN1`) | Windows 11 (64-bit) | UEFI + TPM 2.0 | DHCP (`192.168.23.11`) |
| **Client Mestre 2** | FOG-LU-DEB-CL2 (`MV-DEB1`) | Debian (64-bit) | BIOS | DHCP (`192.168.23.12`) |
| **Client Destí 3** | FOG-LU-WIN-CLIENT3 (`MV-WIN2`) | Windows 11 (Disc buit) | UEFI + TPM 2.0 | DHCP (`192.168.23.x`, automàtica) |
| **Client Destí 4** | FOG-LU-DEB-CLIENT4 (`MV-DEB2`) | Debian (Disc buit) | BIOS | DHCP (`192.168.23.x` automàtica) |

### 1.2 Mapa de túnels UDP (UDPTunnel)
Els ports d'origen (`sport`) i destinació (`dport`) van creuats entre el servidor FOG i cada client. **Nota crítica:** No es poden tenir dues màquines client enceses simultàniament compartint el mateix parell de ports.

| Adaptador a _FOG-LU-SER_ | Interfície Linux | Client enllaçat | Ports a _FOG-LU-SER_ | Ports al Client |
| :---: | :---: | :---: | :---: | :---: |
| **Adaptador 1** | enp0s3 (br0) | Windows 11 (CLIENT 1 / CLIENT3) | sport=`20005` / dport=`20006` | sport=`20006` / dport=`20005` |
| **Adaptador 2** | enp0s8 (br0) | Debian (CLIENT 2 / CLIENT4) | sport=`20007` / dport=`20008` | sport=`20008` / dport=`20007` |
| **Adaptador 3** | enp0s9 (NAT) | Sortida a Internet | `NAT` | — |

<br>

## 2. Configuració del servidor FOG (FOG-LU-SER)

### 2.1 Configuració del pont de xarxa (br0) i de rendiment

Les dues interfícies dels túnels UDP s'agrupen dins d'un únic pont Linux (`br0`) amb l'adreça estàtica `192.168.23.10/24`. L'adaptador 3 (NAT) queda fora del pont.

```bash
# Creació i configuració del pont br0 amb NetworkManager
nmcli connection add type bridge con-name br0 ifname br0 ipv4.addresses 192.168.23.10/24 ipv4.method manual
nmcli connection add type ethernet con-name br0-port1 ifname enp0s3 master br0
nmcli connection add type ethernet con-name br0-port2 ifname enp0s8 master br0
nmcli connection up br0
```

Verificació de les interfícies enllaçades al pont:

```bash
ip link show master br0
```

### 2.2 Instal·lació de FOG Project i configuració de _Kea DHCP_

Durant la instal·lació de FOG Project (`/opt/fogproject/bin/installfog.sh`), es selecciona:
- **Interfície de xarxa:** `br0`
- **Servidor DHCP integrat:** Sí (gestionat mitjançant `kea-dhcp4`).
- **Tallafoc i SELinux:** Configurats/deshabilitats segons els requisits de l'instal·lador per permetre trànsit TFTP (UDP 69), HTTP/HTTPS (TCP 80/443) i NFS.

### 2.3 Configuració de classes PXE a /etc/kea/kea-dhcp4.conf

Cal diferenciar l'arquitectura **Legacy BIOS** (`Arch:00000`, que utilitza `ipxe.pxe`) de les arquitectures **UEFI x64** (`Arch:00007`, `Arch:00008`, `Arch:00009`, que utilitzen `ipxe.efi` o `snponly.efi`):

```json
"client-classes": [
  {
    "name": "FOG-Legacy-BIOS",
    "test": "substring(option[60].hex,0,20) == 'PXEClient:Arch:00000'",
    "boot-file-name": "ipxe.pxe"
  },
  {
    "name": "FOG-UEFI-64-1",
    "test": "substring(option[60].hex,0,20) == 'PXEClient:Arch:00007'",
    "boot-file-name": "ipxe.efi"
  },
  {
    "name": "FOG-UEFI-64-2",
    "test": "substring(option[60].hex,0,20) == 'PXEClient:Arch:00008'",
    "boot-file-name": "ipxe.efi"
  },
  {
    "name": "FOG-UEFI-64-3",
    "test": "substring(option[60].hex,0,20) == 'PXEClient:Arch:00009'",
    "boot-file-name": "ipxe.efi"
  }
]
```

Reinici i validació del servei DHCP:

```bash
kea-dhcp4 -t /etc/kea/kea-dhcp4.conf
systemctl restart kea-dhcp4
systemctl status kea-dhcp4 --no-pager
```

**Captura 2**
![ra2-act4-069](./img/ra2-act4-069.png)

> Interfície web de FOG funcionant

**Captura 3**
![ra2-act4-070](./img/ra2-act4-070.png)

> Configuració de l'arrencada i menú PXE

## 3. Preparació i captura d'imatges mestres

### 3.1. Preparació dels clients originals (xarxa, particions i personalitzacions)

1. **Preparació de Windows 11 (FOG-LU-WIN(-CLIENT1)):**
   - Aplicar les personalitzacions d'usuari/sistema requerides.
   - Revisar la configuració de xarxa i l'estructura de particions del disc.
   - A VirtualBox, configurar **Habilitar EFI**, **Secure Boot desactivat** i **Red paravirtualizada (virtio-net)** a l'Adaptador 1 (sport=`20006`;dport=`20005`).
2. **Preparació de Debian (FOG-LU-DEB(-CLIENT2)):**
   - Aplicar les personalitzacions del sistema.
   - Revisar la configuració de xarxa i l'estructura de particions.
   - Mantenir el firmware en mode **BIOS (EFI desmarcat)** i configurar l'Adaptador 1 (sport=`20008`;dport=`20007`) com a primer dispositiu d'arrencada.


**Captura 0**
![ra2-act4-071](./img/ra2-act4-071.png)

> Configuració de xarxa i estructura de particions dels dos clients

**Captura 1**
![ra2-act4-072](./img/ra2-act4-072.png)

> Personalitzacions dels equips clients

### 3.2. Creació d'imatges a la consola web de FOG

Des de la interfície web (`http://192.168.23.10/fog/management`), a **_Images_ -> _Create New Image_**, es defineixen dues imatges:

1. **Imatge Windows 11 (Imatge_Windows11_Client1):**
   - **Operating System:** Windows 11 - (10)
   - **Image Type:** Multiple Partition Image - Single Disk (Not Resizable) - (2)
   - **Partition:** Everything - (1)
2. **Imatge Debian (Imatge_Debian_Client2):**
   - **Operating System:** Linux - (50)
   - **Image Type:** Multiple Partition Image - Single Disk (Not Resizable) - (2)
   - **Partition:** Everything - (1)

### 3.3. Registre i captura dels clients originals

- Arrencar cada client mestre per xarxa PXE, seleccionar **_Perform Full Host Registration and Inventory_**, assignar-li nom i imatge associada, i acceptar l'inici de la tasca de captura.
- El client reinicia, carrega `bzImage` i `init.xz`, i **_Partclone_** puja les particions comprimides al servidor.

**Captura 4**
![ra2-act4-073](./img/ra2-act4-073.png)

> Equips registrats i imatges creades a FOG

**Captura 5**
![ra2-act4-074](./img/ra2-act4-074.png)

> Procés de captura de les imatges a clients 1 i 2


## 4. Desplegament en nous clients (màquines amb disc buit)

Per desplegar les imatges en equips nous (_CLIENT3_ i _CLIENT4_) sense necessitat de registrar-los prèviament a l'inventari de FOG, s'utilitza l'opció **Deploy Image** directa des del menú PXE.

### 4.1. Desplegament de Windows 11 (FOG-LU-WIN-CLIENT3)

1. **Creació de la MV:**
   - Sistema: **Windows 11 (64-bit)** sense sistema operatiu (iso), 4096 MB RAM, disc dur virtual buit de mida igual o superior a l'original.
   - **Placa base:** **Habilitar EFI** marcat, **Secure Boot desmarcat**.
   - **Xarxa:** Només **Adaptador 1** actiu (Controlador genèric -> UDPTunnel, dest=`127.0.0.1`, dport=`20005`, sport=`20006`). Si `virtio-net` talla la descàrrega HTTP, fer servir **Intel PRO/1000 MT Desktop (82540EM)** arrencant amb `ipxe.iso` muntada a la unitat òptica.
   - Assegurar que FOG-LU-WIN(-CLIENT1), la màquina original, estigui **Apagada**.
2. **Execució del desplegament:**
   - Encendre la MV, prémer `F12` per obrir el **Boot Manager** UEFI i triar `UEFI PXEv4` (o `ipxe.iso`).
   - Al menú de FOG Project, seleccionar **Deploy Image**, introduir les credencials (són les que venen per defecte, llavors s'haurien de canviar) d'administrador de FOG (fog / password) i triar **`Imatge_Windows11_Client1 (1)`**.
   - Esperar que `bzImage` i `init.xz` arribin al 100% i que **Partclone** finalitzi la restauració de totes les particions.

### 4.2. Desplegament de Debian (FOG-LU-DEB-CLIENT4)

1. **Creació de la MV:**
   - Sistema: **Linux -> Debian (64-bit)** sense sistema operatiu (iso), 2048 MB RAM, disc dur virtual buit.
   - **Placa base:** **UEFI desmarcat**. Pujar **Red** a la primera posició de l'ordre d'arrencada.
   - **Xarxa:** Adaptador 1 en mode Controlador genèric -> UDPTunnel (dest=`127.0.0.1`, dport=`20007`, sport=`20008`). Assegurar que FOG-LU-DEB-CL2 estigui **Apagada**.
2. **Execució del desplegament:**
   - Encendre la MV; arrencarà automàticament per PXE carregant `ipxe.pxe`.
   - Al menú de FOG, triar **Deploy Image**, introduir les credencials (són les que venen per defecte, llavors s'haurien de canviar) d'administrador de FOG (fog / password) i triar **`Imatge_Debian_Client2 (2)`**.

**Captura 6**
![ra2-act4-075](./img/ra2-act4-075.png)

> Procés de desplegament de les imatges a clients 3 i 4

### 4.3. Verificació final dels equips clonats

- Desmuntar `ipxe.iso` (si s'ha usat) i verificar que el disc dur queda primer a l'ordre d'arrencada.
- Comprovar que tant `CLIENT3` (Windows 11) com `CLIENT4` (Debian) arrenquen correctament, conserven les personalitzacions originals i mantenen l'estructura de particions esperada.

**Captura 7**
![ra2-act4-076](./img/ra2-act4-076.png)

> Equips clonats (clients 3 i 4) funcionant amb les personalitzacions originals i l'estructura de particions conservada

## 5. Solució de problemes (Troubleshooting)

Resum de les incidències crítiques trobades durant el desplegament sobre VirtualBox + `UDPTunnel` + UEFI i la seva resolució definitiva:

| # | Incidència / Símptoma | Causa Arrel | Solució Aplicada |
| :--- | :--- | :--- | :--- |
| **1** | En activar **EFI** a VirtualBox, no apareix cap opció d'arrencada per xarxa (`UEFI PXEv4`) al *Boot Manager*. | Sense l'*Oracle VM VirtualBox Extension Pack*, el firmware UEFI de VirtualBox no inclou controlador PXE per a targetes Intel (`82540EM`/`82545EM`). | Canviar el tipus d'adaptador a **Red paravirtualizada (`virtio-net`)** o muntar la ISO oficial **`ipxe.iso`** al lector òptic virtual mantenint la targeta Intel. |
| **2** | Error `Start PXE over IPv4` seguit de retorn immediat al *Boot Manager* o bloqueig amb **Secure Boot**. | El binari `ipxe.efi` o `snponly.efi` de FOG no està signat per a la clau Secure Boot per defecte de VirtualBox, o el fitxer configurat a Kea no existeix a `/tftpboot`. | Desmarcar **Habilitar arranque seguro (Secure Boot)** a la configuració EFI de la MV i verificar amb `ls -l /tftpboot/` el nom exacte del binari configurat a `kea-dhcp4.conf`. |
| **3** | La descàrrega de **`bzImage`** es congela al **4%–6%** i acaba amb `Connection timed out (https://ipxe.org/4c0c6035)`. | Pèrdua/fragmentació de paquets TCP grans a través del túnel UDP + pont `br0`, interferència amb un segon adaptador NAT actiu o fallada del driver UEFI `virtio-net` en transferències HTTP. | 1) Desconnectar l'**Adaptador 2 (NAT)** del client durant el desplegament.<br>2) Reduir MTU i desactivar *offloading* a `br0` (`ip link set dev br0 mtu 1400`).<br>3) Usar **`ipxe.iso`** amb **Intel PRO/1000 MT Desktop** per transferir `bzImage` sense talls. |
| **4** | El client BIOS (Debian) deixa d'arrencar per xarxa després d'editar `kea-dhcp4.conf`. | S'havia substituït el fitxer d'arrencada dins de la classe `FOG-Legacy-BIOS` (`Arch:00000`) per un binari `.efi`. | Mantenir `"boot-file-name": "ipxe.pxe"` a `FOG-Legacy-BIOS` (`Arch:00000`) i aplicar els canvis `.efi` exclusivament a les classes `FOG-UEFI-64-*` (`Arch:00007`/`00008`/`00009`). |
| **5** | Windows 11 clonat no arrenca després de finalitzar `Partclone` (`No bootable option`). | El desplegament es va fer amb **EFI desmarcat** (mode BIOS), però la imatge original de Windows 11 té taula de particions GPT i carregador EFI (`bootmgfw.efi`). | Apagar la MV, marcar **Habilitar EFI** (i **TPM 2.0**) a **Sistema -> Placa base** i situar `UEFI VBOX HARDDISK` primer a l'ordre d'arrencada. |
| **6** | Conflicte de xarxa o pèrdua de connexió PXE en tenir dues MV del mateix SO enceses. | Dues màquines virtuals comparteixen el mateix parell de ports locals `UDPTunnel` (`20005/20006` o `20007/20008`), provocant col·lisió al socket UDP. | Mantenir sempre apagat el client mestre (`CL1` / `CL2`) mentre s'engega el client clonat (`CLIENT3` / `CLIENT4`), o assignar un nou adaptador i parell de ports únic a `br0`. |
| **7** | El botó **Terminar** de l'assistent de creació de MV de VirtualBox no respon en crear `CLIENT4`. | Existència d'una carpeta residual amb el mateix nom de MV al directori `VirtualBox VMs` o validació fallida d'una ISO buida. | Assignar un nom nou i únic a la MV i assegurar que el desplegable **Imagen ISO** estigui en **`<no seleccionado>`**. |