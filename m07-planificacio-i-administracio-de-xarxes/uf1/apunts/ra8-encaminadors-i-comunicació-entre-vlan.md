# Índex

* [RA8](#ra8)
* [Encaminadors i comunicació entre VLAN](#encaminadors-i-comunicació-entre-vlan)
  * [8.1 Commutador i encaminador](#81-commutador-i-encaminador)
  * [8.2 La passarel·la predeterminada](#82-la-passarella-predeterminada)
  * [8.3 Opcions per encaminar entre VLAN](#83-opcions-per-encaminar-entre-vlan)
  * [8.4 Enllaç troncal entre switch i router](#84-enllaç-troncal-entre-switch-i-router)
  * [8.5 Subinterfícies](#85-subinterfícies)
  * [8.6 Configuració del commutador](#86-configuració-del-commutador)
  * [8.7 Configuració del router](#87-configuració-del-router)
  * [8.8 Procés d'una comunicació inter-VLAN](#88-procés-duna-comunicació-inter-vlan)
  * [8.9 Verificació](#89-verificació)
  * [8.10 Errors habituals](#810-errors-habituals)

# RA8

## Encaminadors i comunicació entre VLAN

> **Objectius d'aprenentatge** En acabar aquest capítol, hauries de ser capaç de:
>
> * diferenciar la commutació de capa 2 de l'encaminament de capa 3
> * explicar per què cada VLAN necessita una passarel·la pròpia
> * comparar interfícies físiques separades i subinterfícies
> * configurar router-on-a-stick amb IEEE 802.1Q
> * configurar el trunk del commutador i les subinterfícies del router
> * verificar i diagnosticar la comunicació inter-VLAN.

> **Idea clau:** Les VLAN separen dominis de broadcast. Per comunicar dues VLAN cal un dispositiu de capa 3 amb una interfície o subinterfície dins de cada subxarxa.

### 8.1 Commutador i encaminador

El commutador reenvia trames segons adreces MAC dins d'una VLAN. L'encaminador reenvia paquets entre xarxes IP diferents segons la seva taula d'encaminament. Cada interfície de router separa dominis de broadcast.

### 8.2 La passarel·la predeterminada

Quan un host determina que la destinació no pertany a la seva subxarxa, envia la trama a la MAC de la passarel·la. La IP de destinació continua sent la de l'host remot, però la MAC de destinació del primer salt és la del router.

**Taula 8.1.** *Passarel·les d'un disseny amb tres VLAN*

| VLAN | Xarxa | Passarel·la |
| :---: | :---: | :---: |
| 10 | 192.168.10.0/24 | 192.168.10.1 |
| 20 | 192.168.20.0/24 | 192.168.20.1 |
| 30 | 192.168.30.0/24 | 192.168.30.1 |

### 8.3 Opcions per encaminar entre VLAN

1. un enllaç troncal entre switch i router

2. una interfície física amb diverses subinterfícies: router-on-a-stick

3. un commutador multicapa amb SVI de capa 3.

### 8.4 Enllaç troncal entre switch i router

Una possible solució per connectar el switch amb el router per encaminar les VLAN seria utilitzar un sol switch que controlés les VLAN i que aquest es connectés a dues interfícies del router, una per cada VLAN.

![ra8-046](./img/ra8-046.png)

Aquesta solució ens permetria gestionar VLANs en el switch, però no ens genera un problema amb el nombre d'interfícies de xarxa necessàries en el router. Necessitem una interfície física per cada VLAN/xarxa. Això farà elevar el cost de la configuració i ens limita al nombre d'interfícies de xarxa que pugui allotjar el router.

Per solucionar aquesta problemàtica van aparèixer les subinterfícies que ens permeten crear una configuració **router-on-a-stick** que soluciona el problema anterior.

### 8.5 Subinterfícies

Una subinterfície és una interfície lògica associada a una interfície física. Cada subinterfície s'associa a una VLAN mitjançant *encapsulation dot1Q* i rep una adreça IP de la subxarxa corresponent.

Es creen afegint el número de subinterfície a continuació del nom de la interfície física a la que està associada.

![ra8-047](./img/ra8-047.png)

### 8.6 Configuració del commutador

```text
SW1(config)# interface GigabitEthernet 0/1
SW1(config-if)# switchport mode trunk
SW1(config-if)# switchport trunk allowed vlan 10,20,30
```

### 8.7 Configuració del router

> **Exemple: router-on-a-stick per a tres VLAN**
>
> ```text
> R1(config)# interface GigabitEthernet 0/0
> R1(config-if)# no shutdown
> R1(config-if)# interface GigabitEthernet 0/0.10
> R1(config-subif)# encapsulation dot1Q 10
> R1(config-subif)# ip address 192.168.10.1 255.255.255.0
> R1(config-subif)# interface GigabitEthernet 0/0.20
> R1(config-subif)# encapsulation dot1Q 20
> R1(config-subif)# ip address 192.168.20.1 255.255.255.0
> R1(config-subif)# interface GigabitEthernet 0/0.30
> R1(config-subif)# encapsulation dot1Q 30
> R1(config-subif)# ip address 192.168.30.1 255.255.255.0
> ```

No s'assigna una adreça IP a la interfície física quan totes les xarxes es configuren a les subinterfícies.

### 8.8 Procés d'una comunicació inter-VLAN

Un host de la VLAN 10 envia el paquet a la seva passarel·la. El commutador etiqueta la trama al trunk amb VLAN 10. El router la rep per la subinterfície 10, consulta la taula de rutes i crea una nova trama per la VLAN de destinació. La trama torna pel mateix enllaç físic, ara etiquetada amb la VLAN corresponent.

### 8.9 Verificació

```text
show interfaces trunk - estat del trunk del commutador
show vlan brief - ports d'accés
show ip interface brief - estat de les subinterfícies
show running-config interface G0/0.10 - encapsulament i IP
show ip route - xarxes connectades
ping i traceroute - comprovació funcional.
```

### 8.10 Errors habituals

* la interfície física del router està apagada
* falta *encapsulation dot1Q*
* l'identificador de VLAN no coincideix
* la VLAN no està permesa al trunk
* l'host té una passarel·la incorrecta
* dues VLAN utilitzen la mateixa subxarxa
* el port cap al router està configurat com a port d'accés.

### 8.11 Activitats del tema

Aquí tens [activitats](../exercicis/ra8-activitats-apunts.md) per repassar els apunts.