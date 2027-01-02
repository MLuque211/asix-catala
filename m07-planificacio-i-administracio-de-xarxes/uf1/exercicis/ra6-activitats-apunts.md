# Activitats del ra6

## 1. Configuració d'un Port-channel

> **Activitat: configuració d'un Port-channel**
>
> Dos commutadors estan units pels ports *GigabitEthernet0/1* i *GigabitEthernet0/2*. Vols crear un EtherChannel amb LACP que transporti les VLAN 10, 20 i 30.
>
> 1. Escriu la configuració del primer commutador en mode *active*.
> 2. Escriu la configuració del segon commutador en mode *passive*.
> 3. Indica quina ordre utilitzaries per comprovar que els ports formen part del canal agregat.
> 4. Explica què podria passar si un extrem permet les VLAN 10, 20 i 30 i l'altre només permet la VLAN 10.

<details><summary><strong>Veure solució</strong></summary>


1. **Configuració del primer commutador (mode *active*):**

```text
switch01(config)# interface range GigabitEthernet0/1-2
switch01(config-if-range)# switchport mode trunk
switch01(config-if-range)# switchport trunk allowed vlan none
switch01(config-if-range)# switchport trunk allowed vlan 10,20,30
switch01(config-if-range)# channel-protocol lacp
switch01(config-if-range)# channel-group 1 mode active
```

2. **Configuració del segon commutador (mode *passive*):**

```text
switch02(config)# interface range GigabitEthernet0/1-2
switch02(config-if-range)# switchport mode trunk
switch02(config-if-range)# switchport trunk allowed vlan none
switch02(config-if-range)# switchport trunk allowed vlan 10,20,30
switch02(config-if-range)# channel-protocol lacp
switch02(config-if-range)# channel-group 1 mode passive
```

3. **Ordre de verificació:**

```text
switch# show etherchannel summary
```

En la sortida, cal comprovar que la interfície lògica *Po1* aparegui com a capa 2 i en ús (*SU*) i que els ports físics mostrin la lletra *P* (*in port-channel*).

4. **Incoherència en les VLAN permeses:** Perquè l'agregació d'enllaços funcioni correctament, els ports d'ambdós extrems han de tenir una configuració coherent i permetre les mateixes VLAN. Si un extrem permet les VLAN 10, 20 i 30 i l'altre només permet la VLAN 10, l'EtherChannel no es configurarà correctament: es poden produir errors o incoherències en la negociació (no formar-se el canal agregat o quedar ports suspesos), es pot perdre la connectivitat de les VLAN 20 i 30 i fins i tot hi ha risc de generar un bucle de capa 2 si els enllaços no queden agregats com un únic enllaç lògic.

</details>

## 2. Triangle de commutadors

> **Activitat: triangle de commutadors**
>
> Connecta SW1, SW2 i SW3 formant un triangle. Configura trunks per a les VLAN 10 i 20. Determina l'arrel inicial, converteix SW1 en arrel principal i SW2 en arrel secundària, identifica el port bloquejat i comprova què passa quan es desconecta un enllaç actiu.

<details><summary><strong>Veure solució</strong></summary>

1. **Configuració dels enllaços troncals (trunks) per a les VLAN 10 i 20:** En cada commutador, als dos ports que connecten amb els altres dos commutadors (per exemple, *GigabitEthernet0/1* i *GigabitEthernet0/2*):

```text
SW1(config)# interface range GigabitEthernet0/1-2
SW1(config-if-range)# switchport mode trunk
SW1(config-if-range)# switchport trunk allowed vlan none
SW1(config-if-range)# switchport trunk allowed vlan 10,20
```

*(Repetir l'operació a *SW2* i *SW3* amb les interfícies corresponents.)*

2. **Determinar l'arrel inicial:** Executa en els tres commutadors:

```text
SW1# show spanning-tree
SW1# show spanning-tree vlan 10
```

El commutador arrel inicial serà el que tingui el **Bridge ID** més baix. Si tots mantenen la prioritat per defecte (*32768* + identificador de sistema estès), guanyarà el que tingui l'adreça MAC més baixa.

3. **Convertir SW1 en arrel principal i SW2 en arrel secundària:**

A *SW1*:

```text
SW1(config)# spanning-tree vlan 10,20 root primary
```

A *SW2*:

```text
SW2(config)# spanning-tree vlan 10,20 root secondary
```

4. **Identificar el port bloquejat:** Torna a executar *show spanning-tree* (o *show spanning-tree vlan 10* / *show spanning-tree vlan 20*) als tres commutadors.

* A *SW1* (arrel), tots els ports actius seran **designats (*Desg*)** en estat **FWD**.
* A *SW2* i *SW3*, el port cap a *SW1* serà el **port arrel (*Root*)** en estat **FWD**.
* En l'enllaç redundant entre *SW2* i *SW3*, el port d'un dels dos quedarà com a **port alternatiu (*Altn*)** en estat **bloquejat** (*BLK*) per evitar el bucle de capa 2.

5. **Comprovar què passa en desconnectar un enllaç actiu:** Si es desconnecta un enllaç actiu (per exemple, el que uneix *SW1* amb *SW3*), STP reconvergirà la topologia: el port que estava en estat alternatiu/bloquejat (*Altn BLK*) passarà a reenviar trànsit (*FWD*) com a nou camí actiu cap a l'arrel per mantenir la connectivitat. Es pot verificar tornant a executar *show spanning-tree* i fent proves de connectivitat (*ping*).

</details>

## 3. Elecció de l'arrel

> **Activitat: elecció de l'arrel**
>
> Les prioritats són SW1 = 32768, SW2 = 24576 i SW3 = 28672. Indica l'arrel, explica el paper del camí redundant i escriu l'ordre per convertir SW1 en arrel principal de la VLAN 10.

<details><summary><strong>Veure solució</strong></summary>

### 1. Quin commutador és l'arrel (*Root Bridge*)?
* L'elecció del *Root Bridge* en STP es basa en el **Bridge ID (BID)** més baix, format per la prioritat (més l'identificador de VLAN en PVST+) i l'adreça MAC.
* En primer lloc es compara la prioritat:
  * **SW2:** *24576* *(la més baixa)*
  * **SW3:** *28672*
  * **SW1:** *32768* *(per defecte)*
* Per tant, el commutador arrel és **SW2**.

### 2. Paper del camí redundant
* Un **camí redundant** ofereix tolerància a fallades i alta disponibilitat a la xarxa de capa 2.
* En condicions normals, STP **bloqueja** un dels ports de l'enllaç redundant (estat *Blocking* / *Alternate*) per evitar **bucles de capa 2**, tempestes de difusió (*broadcast storms*) i inestabilitat a la taula d'adreces MAC.
* Si un dels enllaços actius falla, STP detecta la caiguda, recalcula l'arbre i **desbloqueja** el camí redundant per restablir la connectivitat automàticament.

### 3. Ordre per convertir SW1 en arrel principal de la VLAN 10

```text
SW1> enable
SW1# configure terminal
SW1(config)# spanning-tree vlan 10 root primary
```

*(Aquesta ordre fa que Cisco IOS ajusti automàticament la prioritat de la VLAN 10 per sota de la de l'arrel actual —en aquest cas, a *20480*—. Alternativament, es pot fixar manualment amb un múltiple de 4096 més baix, com per exemple *spanning-tree vlan 10 priority 4096*.)*

</details>



