# Clonació amb FOG

## Introducció

En aquesta activitat es treballen els següents continguts i competències:

* Identificació dels suports de memòria auxiliar adequats per a l'emmagatzematge i la restauració d'imatges de programari.
* Reconeixement de la diferència entre una instal·lació estàndard i una preinstal·lació o imatge de programari.
* Identificació i prova de les diferents seqüències d'arrencada configurables en un equip.
* Ús d'eines per al particionament de disc.
* Utilització de diferents utilitats i suports per realitzar imatges.
* Restauració d'imatges des de diferents ubicacions.

### Objectiu

Implementar un sistema de clonació i desplegament d'imatges en xarxa mitjançant **FOG Project**, permetent capturar imatges de sistemes operatius Windows i GNU/Linux i desplegar-les en altres equips mitjançant l'arrencada per xarxa (PXE).

## Preparació de l'entorn

Els noms dels equips, els usuaris dels sistemes operatius i els fitxers de la pràctica han d'incloure l'identificador del grup (concatenació de les dues primeres lletres del primer cognom de cada integrant; per exemple, gape per a Garcia i Pérez; en cas de ser individual, el corresponent).

Es preparen tres màquines virtuals base (50 GB de disc, 4 GB de RAM, 2 fils de CPU, EFI activat i instal·lació desatesa desactivada per particionar manualment):

* **Servidor FOG (`FOG-LU-SER`)**: ISO d'AlmaLinux 10.3 minimal ([descàrrega oficial](https://almalinux.org/get-almalinux/)).
* **Client 1 (`FOG-LU-WIN`)**: ISO de Windows 11 ([descàrrega oficial](https://www.microsoft.com/es-es/software-download/windows11)).
* **Client 2 (`FOG-LU-DEB`)**: ISO de Debian 13.8.0 amb entorn gràfic ([descàrrega oficial](https://www.debian.org/download)).

### Creació de la MV AlmaLinux 10.3

1. Assignació de paràmetres inicials i 50 GB de disc.
2. Configuració d'idioma, particionament total i creació de l'usuari `root` (per conveniència interna de la pràctica es va fer servir `user` com a referència).
3. Verificació de l'accés com a `root` i apagada de la màquina virtual.

![ra2-act4-078](./img/ra2-act4-078.png)

![ra2-act4-079](./img/ra2-act4-079.png)

![ra2-act4-080](./img/ra2-act4-080.png)

### Creació de la MV Windows 11

1. Assignació de paràmetres inicials i 50 GB de disc.
2. Selecció d'especificacions d'instal·lació (idioma, Windows 11 Pro i particions).
3. Per ometre el requisit de compte en l'entorn de proves, s'ha obert `cmd` (`Shift + F10`) i s'ha executat:

```text
oobe\bypassnro
```

Després del reinici, s'ha procedit sense connexió a internet per evitar actualitzacions innecessàries durant la instal·lació.

![ra2-act4-081](./img/ra2-act4-081.png)

![ra2-act4-082](./img/ra2-act4-082.png)

![ra2-act4-083](./img/ra2-act4-083.png)

![ra2-act4-084](./img/ra2-act4-084.png)

### Creació de la MV Debian 13.8.0

1. Assignació de paràmetres inicials i 50 GB de disc.
2. Instal·lació amb idioma, particionament i entorn gràfic.
3. Instal·lació i activació de l'extensió **Desktop Icons NG (DING)** per poder disposar d'icones a l'escriptori.

![ra2-act4-085](./img/ra2-act4-085.png)

![ra2-act4-086](./img/ra2-act4-086.png)

![ra2-act4-087](./img/ra2-act4-087.png)

### Personalització final dels clients

S'ha aplicat un fons d'escriptori comú (el far de Neist Point, illes Skye) i s'ha afegit el fitxer identificador corresponent a cada màquina client.

![ra2-act4-088](./img/ra2-act4-088.png)

## Configuració de la xarxa i túnels UDP

Es configuren adaptadors amb controlador genèric **UDPTunnel** (`127.0.0.1`) i adaptadors **NAT** per a sortida a internet.

### Clients 1 i 2 (fase inicial)

| Màquina virtual | Adaptador | Mode / Controlador | `sport` | `dport` | Observacions |
| :--- | :--- | :--- | :---: | :---: | :--- |
| **MV-FOG** | Adaptador 1 | UDPTunnel (`127.0.0.1`) | `20001` | `20002` | Enllaç Client 1 |
| **MV-FOG** | Adaptador 2 | UDPTunnel (`127.0.0.1`) | `20003` | `20004` | Enllaç Client 2 |
| **MV-FOG** | Adaptador 3 | NAT | — | — | Accés a internet |
| **MV-WIN (Client 1)** | Adaptador 1 | UDPTunnel (`127.0.0.1`) | `20002` | `20001` | Enllaç servidor |
| **MV-WIN (Client 1)** | Adaptador 2 | NAT | — | — | Accés a internet |
| **MV-DEB (Client 2)** | Adaptador 1 | UDPTunnel (`127.0.0.1`) | `20004` | `20003` | Enllaç servidor |
| **MV-DEB (Client 2)** | Adaptador 2 | NAT | — | — | Accés a internet |

### Clients 3 i 4 (previsió per al desplegament)

Segons la [documentació oficial de firewalld](https://firewalld.org/documentation/) (i la [documentació de xarxa de VirtualBox](https://www.virtualbox.org/manual/ch06.html#network_udp_tunnel)), el tallafoc permet per defecte el trànsit de sortida; tot i això, s'obre explícitament el rang UDP `20001-20008` per deixar preparats tant els clients 1 i 2 com els 3 i 4.

| Màquina virtual | Adaptador | Mode / Controlador | `sport` | `dport` | Observacions |
| :--- | :--- | :--- | :---: | :---: | :--- |
| **MV-FOG** | Adaptador 1 | UDPTunnel (`127.0.0.1`) | `20005` | `20006` | Enllaç Client 3 |
| **MV-FOG** | Adaptador 2 | UDPTunnel (`127.0.0.1`) | `20007` | `20008` | Enllaç Client 4 |
| **MV-FOG** | Adaptador 3 | NAT | — | — | Accés a internet |
| **MV-WIN2 (Client 3)** | Adaptador 1 | UDPTunnel (`127.0.0.1`) | `20006` | `20005` | Enllaç servidor |
| **MV-WIN2 (Client 3)** | Adaptador 2 | NAT | — | — | Accés a internet |
| **MV-DEB2 (Client 4)** | Adaptador 1 | UDPTunnel (`127.0.0.1`) | `20008` | `20007` | Enllaç servidor |
| **MV-DEB2 (Client 4)** | Adaptador 2 | NAT | — | — | Accés a internet |

### Tallafoc (`firewalld`)

```bash
sudo firewall-cmd --permanent --add-port=20001-20008/udp
sudo firewall-cmd --reload
```

![ra2-act4-089](./img/ra2-act4-089.png)

### Configuració d'adreces IP

#### AlmaLinux (`FOG-LU-SER`)

Identificació orientativa de dispositius: `enp0s3` (Client 1), `enp0s8` (Client 2) i `enp0s9` (NAT).

```bash
nmcli connection modify enp0s3 ipv4.addresses 192.168.23.10/24 ipv4.method manual
nmcli connection up enp0s3
ip -4 addr show enp0s3
```

![ra2-act4-090](./img/ra2-act4-090.png)

#### Windows 11 (`FOG-LU-WIN`)

Assignació d'IP estàtica a la mateixa xarxa des de *Conexiones de red* → *Protocolo de Internet versión 4 (TCP/IPv4)* i comprovació amb `ipconfig`.

![ra2-act4-091](./img/ra2-act4-091.png)

![ra2-act4-092](./img/ra2-act4-092.png)

#### Debian (`FOG-LU-DEB`)

Inicialment es va intentar configurar des de l'entorn gràfic i finalment es va resoldre per terminal (vegeu [Resolució de problemes](#resoluci%C3%B3-de-problemes)).

```bash
nmcli -t -f NAME,DEVICE connection show
sudo nmcli connection delete "Perfil 2"
nmcli device status
sudo ip link set enp0s3 up
sudo ip addr flush dev enp0s3
sudo ip addr add 192.168.23.12/24 dev enp0s3
ip a
```

![ra2-act4-093](./img/ra2-act4-093.png)

![ra2-act4-094](./img/ra2-act4-094.png)

![ra2-act4-095](./img/ra2-act4-095.png)

Pont (`bridge`) configurat a AlmaLinux per unificar adaptadors:

```bash
sudo nmcli connection add type bridge ifname br0 con-name br0 ipv4.addresses 192.168.23.10/24 ipv4.method manual
sudo nmcli connection add type bridge-slave ifname enp0s3 master br0 con-name br0-enp0s3
sudo nmcli connection add type bridge-slave ifname enp0s8 master br0 con-name br0-enp0s8
sudo nmcli connection down enp0s3
sudo nmcli connection up br0-enp0s3
sudo nmcli connection up br0
```

![ra2-act4-096](./img/ra2-act4-096.png)

![ra2-act4-097](./img/ra2-act4-097.png)

![ra2-act4-098](./img/ra2-act4-098.png)

## Configuració de particions

### Windows 11

Habilitació i formatat del volum addicional des de *Crear y formatear particiones del disco duro* (assignat a la lletra `E:` en la captura del procés).

![ra2-act4-099](./img/ra2-act4-099.png)

![ra2-act4-084](./img/ra2-act4-084.png)

![ra2-act4-100](./img/ra2-act4-100.png)

### Debian

Particionament realitzat durant la instal·lació del sistema.

![ra2-act4-101](./img/ra2-act4-101.png)

![ra2-act4-102](./img/ra2-act4-102.png)

## Instal·lació del servidor FOG

Descàrrega des de la [pàgina oficial de FOG Project](https://fogproject.org/download.php) i consulta de la [documentació oficial](https://docs.fogproject.org/en/latest/).

```bash
dnf -y install wget tar
tar -xzvf FOGProject-fogproject-1.6.1-0-g52351a6.tar.gz
cd fogproject-*/bin
sudo ./installfog.sh
```

Opcions principals seleccionades durant l'instal·lador:

* Família: *Redhat Based Linux* (AlmaLinux).
* Tipus de servidor: *Normal Server* (`N`).
* Interfície de xarxa: `br0`.
* Servei DHCP: activat amb `192.168.23.10`.
* Hostname: `FOG-LU-SER`.
* Esquema de base de dades: `YES`.

![ra2-act4-103](./img/ra2-act4-103.png)

![ra2-act4-104](./img/ra2-act4-104.png)

![ra2-act4-105](./img/ra2-act4-105.png)

![ra2-act4-106](./img/ra2-act4-106.png)

![ra2-act4-107](./img/ra2-act4-107.png)

![ra2-act4-108](./img/ra2-act4-108.png)

![ra2-act4-109](./img/ra2-act4-109.png)

![ra2-act4-110](./img/ra2-act4-110.png)

![ra2-act4-111](./img/ra2-act4-111.png)

![ra2-act4-112](./img/ra2-act4-112.png)

![ra2-act4-113](./img/ra2-act4-113.png)

![ra2-act4-114](./img/ra2-act4-114.png)

![ra2-act4-115](./img/ra2-act4-115.png)

![ra2-act4-116](./img/ra2-act4-116.png)

## Ús de FOG: captura i desplegament

Accés a la consola web: **https://192.168.23.10/fog/management** (credencials per defecte: `fog` / `password`).

### Captura d'imatges

1. **Debian**: registre de l'equip (`FOG-LU-DEBIAN-CLIE`), apagada i programació de la tasca de captura des de FOG.

![ra2-act4-117](./img/ra2-act4-117.png)

![ra2-act4-118](./img/ra2-act4-118.png)

![ra2-act4-119](./img/ra2-act4-119.png)

![ra2-act4-120](./img/ra2-act4-120.png)

2. **Windows 11**: registre, programació de captura i desxifrat previ de BitLocker (`manage-bde -off C:`) abans de completar la captura.

![ra2-act4-121](./img/ra2-act4-121.png)

![ra2-act4-122](./img/ra2-act4-122.png)

![ra2-act4-123](./img/ra2-act4-123.png)

![ra2-act4-124](./img/ra2-act4-124.png)

![ra2-act4-125](./img/ra2-act4-125.png)

![ra2-act4-126](./img/ra2-act4-126.png)

![ra2-act4-127](./img/ra2-act4-127.png)

### Desplegament d'imatges

* **Windows 11 (`FOG-LU-WIN-CLIENT3`)**: creació de MV buida amb capacitat equivalent, reajustament de ports/túnels, modificació d'arrencada UEFI/Kea i llançament de *Deploy image*.
* **Debian (Client 3)**: registre complet (*Full Host Registration*) i execució de *Deploy image*.

![ra2-act4-128](./img/ra2-act4-128.png)

![ra2-act4-129](./img/ra2-act4-129.png)

![ra2-act4-130](./img/ra2-act4-130.png)

![ra2-act4-131](./img/ra2-act4-131.png)

## Resolució de problemes

* **ISO de Windows 11 no detectada**: una ISO antiga d'un altre curs no es detectava; es va descarregar de nou des del lloc oficial i la instal·lació va funcionar.
* **Conflicte de rang DHCP a Kea (`PXE-E11: ARP timeout`)**: el *pool* inicial començava a `192.168.23.10`, coincidint amb la IP de `br0` al servidor FOG. Es va editar `/etc/kea/kea-dhcp4.conf` per moure l'interval a `192.168.23.50 - 192.168.23.254` i reiniciar el servei:

```bash
nano /etc/kea/kea-dhcp4.conf
systemctl restart kea-dhcp4
systemctl status kea-dhcp4 --no-pager
```

![ra2-act4-132](./img/ra2-act4-132.png)

![ra2-act4-133](./img/ra2-act4-133.png)

* **IP i connectivitat a Debian / pont `br0`**: s'havia aplicat la IP a l'adaptador equivocat (`enp0s8`) i hi havia perfils duplicats/`sin gestión` a `enp0s3`. Es va netejar la configuració, es va assignar la IP a `enp0s3` i es va crear el pont `br0`.
* **BitLocker actiu durant la captura de Windows**: error `Found bitlocker signature in partition /dev/sda3 header`. Es va desxifrar `C:` amb `manage-bde -off C:` i es va comprovar l'estat amb `manage-bde -status C:` fins al `0,0%` abans de tornar a capturar.
* **Desplegament UEFI/PXE a Windows 11**: en els blocs UEFI de 64 bits de Kea (`FOG-UEFI-64-1`, `FOG-UEFI-64-2`, `FOG-UEFI-64-3`), es va plantejar canviar `secureboot/snponly-shimx64.efi` per `snponly.efi`. **Nota**: la resolució final del desplegament va implicar reajustar ports i paràmetres d'arrencada, i la causa exacta de l'últim canvi que va desbloquejar la còpia no va quedar verificada del tot.

## Respostes a les preguntes teòriques

1. **Com funciona FOG?** És un sistema de gestió i clonació d'equips en xarxa basat en servidor/client. Combina serveis estàndard com **DHCP**, **TFTP**, **PXE/iPXE**, **NFS** i una interfície web (**HTTP/HTTPS** + base de dades **MariaDB**) per arrencar els equips per xarxa, carregar un nucli Linux lleuger (FOS) i capturar o desplegar imatges de disc mitjançant **Partclone**.

2. **Com s'instal·la i es configura FOG?** Es parteix d'un servidor Linux (en aquesta pràctica, **AlmaLinux 10.3**) amb una IP estàtica. Es descarrega el paquet oficial de FOG, es descomprimeix i s'executa l'script `installfog.sh`, que guia la configuració de la interfície de xarxa, el servei DHCP/PXE, la base de dades i el tallafoc. Finalment, s'accedeix a la consola web (`https://<IP>/fog/management`) per actualitzar l'esquema de la base de dades i gestionar hosts i imatges.

3. **Quina funció té el protocol TFTP?** El **Trivial File Transfer Protocol (TFTP)** és un protocol senzill sobre UDP (port `69`) que s'utilitza durant l'arrencada per xarxa per transferir els fitxers inicials d'arrencada (com `snponly.efi` o `undionly.kpxe`) des del servidor FOG cap al client PXE, ja que ocupa molt poc i no requereix autenticació.

4. **Què és PXE i quina funció té?** **Preboot Execution Environment (PXE)** és un estàndard integrat a la targeta de xarxa i al firmware (BIOS/UEFI) que permet arrencar un ordinador directament des de la xarxa sense necessitar un sistema operatiu instal·lat al disc local ni un USB d'arrencada. Demana una IP per DHCP, descarrega el carregador per TFTP i mostra el menú de FOG.

5. **Com es capturen i despleguen les imatges amb FOG?** Primer es registra el client (*Host*) a FOG (des del menú PXE o la web) i se li associa una definició d'imatge. Per **capturar**, es crea una tasca de *Capture* a la web, s'arrenca el client d'origen per PXE i FOS copia les particions al servidor per NFS. Per **desplegar**, es crea una tasca de *Deploy* sobre un equip nou (o es fa directament des del menú *Deploy Image* en PXE) i FOS restaura la imatge al disc de destinació.

6. **Quines diferències hi ha entre una instal·lació convencional i el desplegament d'una imatge amb FOG? Avantatges i inconvenients.** Una instal·lació convencional construeix el sistema des de zero a partir d'un medi d'instal·lació (ISO/USB), instal·lant paquets, controladors i configuracions pas a pas. El desplegament amb FOG clona un equip ja preparat (preinstal·lació/imatge) directament a nivell de particions i blocs.

   * **Avantatges de FOG:** molt més ràpid, permet desplegar desenes d'equips alhora (unicast/multicast), garanteix configuracions idèntiques i estalvia feina repetitiva.
   * **Inconvenients de FOG:** requereix infraestructura de xarxa i servidor dedicat, pot tenir incompatibilitats amb maquinari molt diferent (drivers) i cal tenir cura amb identificadors únics (SID a Windows, hostnames, IPs estàtiques) o xifrat com BitLocker.

7. **Quins suports de memòria auxiliar són adequats per emmagatzemar i restaurar imatges? Quin utilitzaríeu per al servidor FOG i per què?** Es poden utilitzar **SSD/NVMe**, **HDD**, **NAS/SAN** en xarxa, discs externs USB 3.x o unitats òptiques (poco pràctiques avui dia per la mida de les imatges actuals). Per al servidor FOG utilitzaria **SSD/NVMe en configuració RAID** (o un NAS ràpid amb enllaç Gigabit/10GbE), perquè ofereixen gran velocitat de lectura/escriptura concurrent quan diversos clients descarreguen imatges simultàniament i redundància davant fallades de disc.