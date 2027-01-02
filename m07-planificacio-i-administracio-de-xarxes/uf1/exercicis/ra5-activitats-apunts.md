# Activitats del ra5

## 1. Segmentació d'una oficina

> **Activitat: segmentació d’una oficina**
>
> Crea les VLAN 10, 20, 30 i 99 en dos commutadors. Assigna Fa0/1-4 a la VLAN 10, Fa0/5-12 a la VLAN 20 i Fa0/13-23 a la VLAN 30. Configura Gi0/1 com a trunk amb VLAN nativa 99 i permet només les quatre VLAN planificades. Verifica la connectivitat dins de cada VLAN.

<details><summary><strong>Veure solució</strong></summary>

### 1. Configuració a SW1 i SW2

Cal aplicar exactament la mateixa estructura de VLAN, ports d'accés i enllaç troncal als dos commutadors (*SW1* i *SW2*):

```text
SW1> enable
SW1# configure terminal

! Creació de les VLAN
SW1(config)# vlan 10
SW1(config-vlan)# name VLAN10
SW1(config-vlan)# vlan 20
SW1(config-vlan)# name VLAN20
SW1(config-vlan)# vlan 30
SW1(config-vlan)# name VLAN30
SW1(config-vlan)# vlan 99
SW1(config-vlan)# name NATIVA
SW1(config-vlan)# exit

! Assignació dels ports d'accés
SW1(config)# interface range FastEthernet 0/1 - 4
SW1(config-if-range)# switchport mode access
SW1(config-if-range)# switchport access vlan 10
SW1(config-if-range)# exit

SW1(config)# interface range FastEthernet 0/5 - 12
SW1(config-if-range)# switchport mode access
SW1(config-if-range)# switchport access vlan 20
SW1(config-if-range)# exit

SW1(config)# interface range FastEthernet 0/13 - 23
SW1(config-if-range)# switchport mode access
SW1(config-if-range)# switchport access vlan 30
SW1(config-if-range)# exit

! Configuració de l'enllaç troncal (trunk) amb VLAN nativa 99
SW1(config)# interface GigabitEthernet 0/1
SW1(config-if)# switchport mode trunk
SW1(config-if)# switchport trunk native vlan 99
SW1(config-if)# switchport trunk allowed vlan 10,20,30,99
SW1(config-if)# end

SW1# copy running-config startup-config
```

*(Repeteix les mateixes ordres a *SW2* canviant el nom del dispositiu.)*

### 2. Verificació als commutadors

* ***show vlan brief:*** comprovar que les VLAN *10*, *20*, *30* i *99* existeixen i que els rangs *Fa0/1-4*, *Fa0/5-12* i *Fa0/13-23* estan assignats a les VLAN correctes.
* ***show interfaces trunk:*** confirmar que *Gi0/1* està en mode *trunking*, que la **VLAN nativa** és la *99* i que a la columna de VLAN permeses només hi apareixen *10,20,30,99*.

### 3. Verificació de la connectivitat

* Assigna adreces IP dins d'una mateixa subxarxa per a cada VLAN (per exemple, *192.168.10.0/24* per a la VLAN 10, *192.168.20.0/24* per a la VLAN 20 i *192.168.30.0/24* per a la VLAN 30).
* Fes ***ping*** entre un host de *SW1* i un host de *SW2* que pertanyin a la **mateixa VLAN**: la comunicació ha de funcionar correctament a través del *trunk* *Gi0/1*.
* Opcionalment, comprova que el *ping* entre hosts de **VLAN diferents** falla, ja que no hi ha cap dispositiu de capa 3 (router) fent encaminament inter-VLAN.

</details>


## 2. Diagnòstic d'un trunk

> **Activitat: diagnòstic d’un trunk**
>
> En una topologia de dos commutadors, els hosts de la VLAN 20 no es comuniquen entre commutadors, però els de la VLAN 10 sí. Escriu les ordres de verificació i proposa tres causes compatibles amb aquest símptoma.

<details><summary><strong>Veure solució</strong></summary>

### 1. Ordres de verificació

Cal executar aquestes ordres als **dos commutadors** (*SW1* i *SW2*):

* ***show interfaces trunk***: comprova que l'enllaç entre commutadors està en mode *trunking* i revisa la llista de VLAN permeses (*Vlans allowed on trunk*) i actives (*Vlans in spanning tree forwarding state and not pruned*).
* ***show vlan brief***: verifica que la **VLAN 20 existeix** i està activa als dos commutadors, i que els ports d'accés dels hosts afectats estan assignats realment a la VLAN 20.
* ***show interfaces <interfície> switchport***: confirma el mode administratiu i operatiu del port troncal i dels ports d'accés.
* ***show mac address-table vlan 20***: comprova si els commutadors estan aprenent les adreces MAC dels hosts de la VLAN 20 a través del *trunk*.
* ***how spanning-tree vlan 20***: descarta que el port troncal o els ports d'accés estiguin bloquejats per STP per a la VLAN 20.

### 2. Tres causes compatibles amb aquest símptoma

Com que la VLAN 10 sí que funciona entre els dos commutadors, el cable físic i el funcionament bàsic del *trunk* són correctes. Les causes més probables són:

1. **La VLAN 20 no està permesa al *trunk*:** en un o en tots dos commutadors s'ha configurat *switchport trunk allowed vlan* i s'ha omès la VLAN 20 (per exemple, només hi consta la VLAN 10).
2. **La VLAN 20 no existeix en un dels commutadors:** s'ha creat la VLAN 20 a *SW1*, però no a *SW2* (o el seu estat no és actiu), de manera que les trames etiquetades amb VLAN 20 es descarten en arribar.
3. **Assignació incorrecta dels ports d'accés o error d'adreçament IP als hosts:** algun dels ports on es connecten els hosts de la VLAN 20 està assignat a una altra VLAN (com la VLAN 1 per defecte), o bé els hosts de la VLAN 20 tenen una IP o màscara de subxarxa incompatible entre ells.

</details>
