# Índex

* [RA5](#ra5)
* [Xarxes locals virtuals: VLAN i enllaços troncals](#xarxes-locals-virtuals-vlan-i-enllaços-troncals)
  * [5.1 El problema de la xarxa plana](#51-el-problema-de-la-xarxa-plana)
  * [5.2 Què és una VLAN?](#52-què-és-una-vlan)
  * [5.3 Tipus de VLAN](#53-tipus-de-vlan)
  * [5.4 Creació de VLAN](#54-creació-de-vlan)
  * [5.5 Ports d’accés](#55-ports-daccés)
  * [5.6 VLAN en diversos commutadors](#56-vlan-en-diversos-commutadors)
  * [5.7 IEEE 802.1Q](#57-ieee-8021q)
  * [5.8 Configuració d’un trunk](#58-configuració-dun-trunk)
    * [5.8.1 Verificació](#581-verificació)
  * [5.9 Comprovació de la connectivitat](#59-comprovació-de-la-connectivitat)
  * [5.10 Errors habituals](#510-errors-habituals)
  * [5.11 Activitats del tema](#511-activitats-del-tema)

# RA5

## Xarxes locals virtuals: VLAN i enllaços troncals

> **Objectius d'aprenentatge** En acabar aquest capítol, hauries de ser capaç de:
>
> * explicar per què una VLAN crea un domini de broadcast independent
> * relacionar cada VLAN amb una subxarxa IP
> * crear VLAN i assignar-hi ports d’accés
> * diferenciar ports d’accés, ports troncals i VLAN nativa
> * explicar l’etiquetatge IEEE 802.1Q
> * configurar i verificar trunks entre commutadors
> * diagnosticar errors habituals de VLAN i de trunks.

> **Idea clau:** Una VLAN segmenta lògicament una infraestructura commutada: dispositius connectats al mateix commutador físic poden pertànyer a dominis de broadcast diferents.

### 5.1 El problema de la xarxa plana

En la configuració inicial d’un commutador, tots els ports pertanyen habitualment a la VLAN 1. Això implica que tots els equips comparteixen el mateix domini de broadcast. En una organització amb Administració, Professorat i Alumnat, aquesta xarxa plana dificulta l’organització, augmenta el trànsit de difusió i no ofereix separació lògica.

### 5.2 Què és una VLAN?

Una VLAN (*Virtual Local Area Network*) és una xarxa local lògica definida dins d’un o més commutadors. Els ports assignats a la mateixa VLAN poden intercanviar trames de capa 2. Els ports de VLAN diferents no es comuniquen directament sense un dispositiu de capa 3.

**Taula 5.1.** *Exemple de correspondència entre VLAN i subxarxes*

| VLAN | Nom | Xarxa IPv4 |
| :---: | :---: | :---: |
| 10 | ADMINISTRACIO | 192.168.10.0/24 |
| 20 | PROFESSORAT | 192.168.20.0/24 |
| 30 | ALUMNAT | 192.168.30.0/24 |
| 99 | GESTIO | 192.168.99.0/24 |

> **Atenció:** Una VLAN i una subxarxa no són exactament el mateix concepte: la VLAN segmenta la capa 2 i la subxarxa segmenta la capa 3. En un disseny normal s’associa una subxarxa diferent a cada VLAN.

### 5.3 Tipus de VLAN

* **VLAN de dades:** transporta el trànsit dels usuaris.
* **VLAN de veu:** separa el trànsit de telefonia IP.
* **VLAN de gestió:** conté les SVI i els dispositius d’administració.
* **VLAN nativa:** rep les trames sense etiqueta en un trunk 802.1Q.

La VLAN 1 existeix per defecte, però no és una bona elecció per a la gestió ni per a la VLAN nativa en una xarxa planificada.

### 5.4 Creació de VLAN

> **Exemple: creació i verificació**
>
> ```text
> SW1(config)# vlan 10
> SW1(config-vlan)# name ADMINISTRACIO
> SW1(config)# vlan 20
> SW1(config-vlan)# name PROFESSORAT
> SW1(config)# vlan 30
> SW1(config-vlan)# name ALUMNAT
> SW1# show vlan brief
> ```

### 5.5 Ports d’accés

Un port d’accés transporta una única VLAN i s’utilitza normalment per connectar un host final. Les trames que circulen entre l’host i el commutador no porten etiqueta 802.1Q.

```text
SW1(config)# interface range Fa0/1-4
SW1(config-if-range)# switchport mode access
SW1(config-if-range)# switchport access vlan 10
```

### 5.6 VLAN en diversos commutadors

Quan una mateixa VLAN ha d’arribar a més d’un commutador, l’enllaç entre els commutadors ha de poder transportar diverses VLAN. Aquest enllaç s’anomena **trunk**.

### 5.7 IEEE 802.1Q

IEEE 802.1Q insereix una etiqueta de quatre bytes dins de la trama Ethernet. L’etiqueta inclou l’identificador de VLAN i informació de prioritat. El commutador emissor etiqueta la trama quan entra al trunk, i el commutador receptor utilitza l’etiqueta per mantenir-la dins de la VLAN correcta.

![ra5-041](./img/ra5-041.png)

> **Idea clau:** Els hosts connectats a ports d’accés no necessiten entendre 802.1Q. Són els commutadors els que afegeixen i eliminen l’etiqueta als límits del trunk.

### 5.8 Configuració d’un trunk

```text
SW1(config)# interface GigabitEthernet 0/1
SW1(config-if)# switchport mode trunk
SW1(config-if)# switchport trunk native vlan 99
SW1(config-if)# switchport trunk allowed vlan 10,20,30,99
```

La configuració equivalent s’ha d’aplicar a l’altre extrem. La VLAN nativa i la llista de VLAN permeses han de ser coherents.

#### 5.8.1 Verificació

```text
show vlan brief                    VLAN existents i ports d’accés
show interfaces trunk              trunks, VLAN nativa i VLAN permeses
show interfaces Gi0/1 switchport   mode administratiu i operatiu
show mac address-table vlan 10     MAC apreses dins de la VLAN 10.
```

### 5.9 Comprovació de la connectivitat

1. Dos hosts de la mateixa VLAN i de la mateixa subxarxa han de comunicar-se.
2. Dos hosts de VLAN diferents no es poden comunicar sense encaminament inter-VLAN.
3. Dos hosts de la mateixa VLAN situats en commutadors diferents necessiten que la VLAN estigui permesa al trunk.

### 5.10 Errors habituals

* la VLAN no ha estat creada
* el port està assignat a una VLAN equivocada
* un extrem és trunk i l’altre no
* la VLAN no està permesa al trunk
* la VLAN nativa no coincideix
* les adreces IP pertanyen a subxarxes incorrectes
* s’intenta comunicar VLAN diferents sense passarel·la de capa 3.

### 5.11 Activitats del tema

Aquí tens [activitats](../exercicis/ra5-activitats-apunts.md) per repassar els apunts.