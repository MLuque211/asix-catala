# Activitats del RA8

## 1. Encaminament inter-VLAN

> **Activitat: encaminament inter-VLAN**
>
> Configura les VLAN 10, 20 i 30 en SW1, assigna dos hosts a cada VLAN i connecta R1 per G0/0. Implementa router-on-a-stick, configura les passarel·les als hosts i verifica comunicació entre totes les VLAN.

<details><summary><strong>Veure solució</strong></summary>

### 1. Pla d'adreçament

| VLAN | Xarxa | Passarel·la (R1) | Host 1 | Host 2 |
| :---: | :---: | :---: | :---: | :---: |
| 10 | 192.168.10.0/24 | 192.168.10.1 | 192.168.10.10 | 192.168.10.11 |
| 20 | 192.168.20.0/24 | 192.168.20.1 | 192.168.20.10 | 192.168.20.11 |
| 30 | 192.168.30.0/24 | 192.168.30.1 | 192.168.30.10 | 192.168.30.11 |

### 2. Configuració del commutador (SW1)

```text
SW1> enable
SW1# configure terminal

! Creació de les VLAN
SW1(config)# vlan 10
SW1(config-vlan)# vlan 20
SW1(config-vlan)# vlan 30
SW1(config-vlan)# exit

! Assignació de dos hosts (ports d'accés) a cada VLAN
SW1(config)# interface range FastEthernet 0/1 - 2
SW1(config-if-range)# switchport mode access
SW1(config-if-range)# switchport access vlan 10
SW1(config-if-range)# exit

SW1(config)# interface range FastEthernet 0/3 - 4
SW1(config-if-range)# switchport mode access
SW1(config-if-range)# switchport access vlan 20
SW1(config-if-range)# exit

SW1(config)# interface range FastEthernet 0/5 - 6
SW1(config-if-range)# switchport mode access
SW1(config-if-range)# switchport access vlan 30
SW1(config-if-range)# exit

! Configuració de l'enllaç troncal cap a R1 (per exemple, G0/1)
SW1(config)# interface GigabitEthernet 0/1
SW1(config-if)# switchport mode trunk
SW1(config-if)# switchport trunk allowed vlan 10,20,30
SW1(config-if)# end
SW1# copy running-config startup-config
```

### 3. Configuració del router (R1) — Router-on-a-stick

```text
R1> enable
R1# configure terminal

R1(config)# interface GigabitEthernet 0/0
R1(config-if)# no shutdown

R1(config-if)# interface GigabitEthernet 0/0.10
R1(config-subif)# encapsulation dot1Q 10
R1(config-subif)# ip address 192.168.10.1 255.255.255.0

R1(config-subif)# interface GigabitEthernet 0/0.20
R1(config-subif)# encapsulation dot1Q 20
R1(config-subif)# ip address 192.168.20.1 255.255.255.0

R1(config-subif)# interface GigabitEthernet 0/0.30
R1(config-subif)# encapsulation dot1Q 30
R1(config-subif)# ip address 192.168.30.1 255.255.255.0
R1(config-subif)# end
R1# copy running-config startup-config
```

*(Recorda que no s'assigna adreça IP a la interfície física *G0/0* quan totes les xarxes es configuren a les subinterfícies.)*

### 4. Configuració dels hosts

Assigna a cada host la seva adreça IP, la màscara *255.255.255.0* i la passarel·la predeterminada corresponent a la seva VLAN (*192.168.10.1*, *192.168.20.1* o *192.168.30.1*).

### 5. Verificació

* A **SW1**:
  * *show vlan brief* (comprovar que les VLAN 10, 20 i 30 existeixen i tenen els ports d'accés correctes).
  * *show interfaces trunk* (comprovar que el port cap a R1 està en mode *trunk* i permet les VLAN 10, 20 i 30).
* A **R1**:
  * *show ip interface brief* (comprovar que *G0/0*, *G0/0.10*, *G0/0.20* i *G0/0.30* estan actives *up/up*).
  * *show running-config interface G0/0.10* (i igual per a *.20* i *.30* per verificar *encapsulation dot1Q* i la IP).
  * *show ip route* (comprovar que les tres xarxes apareixen com a connectades).
* Als **hosts**:
  * Fer *ping* des d'un host de la VLAN 10 cap a la seva passarel·la (*192.168.10.1*), cap a hosts de la VLAN 20 (*192.168.20.10*) i cap a hosts de la VLAN 30 (*192.168.30.10*). Repetir amb *traceroute* si cal.

</details>

## 2. Diagnòstic

> **Activitat: diagnòstic**
>
> Un host de la VLAN 10 arriba a la seva passarel·la, però no a un host de la VLAN 30. El router mostra les dues xarxes com a connectades. Proposa un procediment de diagnòstic que inclogui comprovacions al commutador, al router i als hosts.

<details><summary><strong>Veure solució</strong></summary>

Si el host de la VLAN 10 arriba a la seva passarel·la, la comunicació d'anada dins de la VLAN 10 i la subinterfície 10 funcionen correctament. Com que el router ja mostra les dues xarxes com a connectades, cal seguir un procediment de diagnòstic ordenat:

### 1. Comprovacions al commutador (capa 2)
* **Estat del trunk (*show interfaces trunk*):** verificar que el port que connecta amb el router està en mode *trunk* i que la **VLAN 30 està permesa** al *trunk* (*allowed vlan*).
* **Ports d'accés (*show vlan brief*):** comprovar que el port on està connectat el host de destinació està realment assignat a la **VLAN 30** i no a una altra VLAN (com la VLAN 1 per defecte).

### 2. Comprovacions al router (capa 3)
* **Estat de les subinterfícies (*show ip interface brief*):** confirmar que la subinterfície de la VLAN 30 està operativa (*up/up*).
* **Encapsulament i IP (*show running-config interface G0/0.30*):** verificar que l'identificador de *encapsulation dot1Q 30* coincideix exactament amb la VLAN 30 del commutador i que l'adreça IP i la màscara de la subinterfície són correctes.
* **Taula d'encaminament (*show ip route*):** confirmar que no hi ha solapament de subxarxes (dues VLAN amb la mateixa subxarxa).

### 3. Comprovacions als hosts
* **Host de la VLAN 30 (destinació):**
  * Verificar que té configurada la **passarel·la predeterminada** correcta (la IP de la subinterfície 30 del router). Sense passarel·la o amb una passarel·la incorrecta, el paquet arriba però no pot tornar (*retorn*).
  * Comprovar que l'adreça IP i la **màscara de subxarxa** són correctes.
  * Revisar que no tingui un tallafoc local bloquejant les respostes ICMP (*ping*).
* **Host de la VLAN 10 (origen):**
  * Confirmar que la màscara de subxarxa és correcta per garantir que detecta la VLAN 30 com una xarxa remota i envia el trànsit a la passarel·la.
* **Prova funcional:** executar un *ping* des del router cap al host de la VLAN 30 i un *traceroute* des del host de la VLAN 10 cap al host de la VLAN 30 per confirmar exactament en quin salt s'atura el trànsit.

</details>