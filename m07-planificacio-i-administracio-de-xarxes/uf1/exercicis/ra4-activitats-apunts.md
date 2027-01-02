# Activitats del ra4

## 1. Taula MAC i configuració de ports

> **Activitat: taula MAC i configuració de ports**
>
> Connecta dos ordinadors a Fa0/1 i Fa0/2. Configura descripcions, genera trànsit amb ping, consulta la taula MAC i explica per què cada adreça apareix associada a un port concret. Després esborra les entrades dinàmiques i observa com es tornen a aprendre.

<details><summary><strong>Veure solució</strong></summary>

### 1. Configuració de descripcions als ports

```text
SW1> enable
SW1# configure terminal
SW1(config)# interface FastEthernet 0/1
SW1(config-if)# description PC1
SW1(config-if)# interface FastEthernet 0/2
SW1(config-if)# description PC2
SW1(config-if)# end
```

### 2. Generació de trànsit i consulta de la taula MAC

Des de *PC1*, executa un *ping* cap a *PC2* (per exemple, *ping 192.168.1.2*). Després, al commutador:

```text
SW1# show mac address-table
```

### 3. Explicació de l'associació adreça MAC–port

* El commutador aprèn de manera dinàmica (**aprenentatge per adreça d'origen**): quan rep una trama per un port, registra a la taula MAC l'adreça MAC d'origen associada al port d'entrada.
* En fer *ping* de *PC1* a *PC2*, *SW1* associa la MAC de *PC1* a *Fa0/1* i, quan arriba la resposta *echo reply* de *PC2*, associa la MAC de *PC2* a *Fa0/2*.

### 4. Esborrar entrades dinàmiques i observar el reaprenentatge

```text
SW1# clear mac address-table dynamic
SW1# show mac address-table
```

* Immediatament després d'esborrar-les, la taula queda buida (o sense les entrades dinàmiques de *PC1* i *PC2*).
* En tornar a generar trànsit (un nou *ping* o *ARP*), les entrades tornen a aparèixer de forma dinàmica a mesura que el commutador rep trames per *Fa0/1* i *Fa0/2*.

</details>


## 2. Gestió remota

> **Activitat: gestió remota**
>
> Configura la SVI VLAN 99 amb l'adreça 192.168.99.2/24, la passarel·la 192.168.99.1 i accés SSH amb un usuari local. Verifica la configuració des d'un ordinador de la mateixa xarxa.

<details><summary><strong>Veure solució</strong></summary>

### 1. Configuració del commutador (SW1)

```text
SW1> enable
SW1# configure terminal

! Creació de la VLAN 99 (si no existeix) i SVI de gestió
SW1(config)# vlan 99
SW1(config-vlan)# name GESTIO
SW1(config-vlan)# exit
SW1(config)# interface vlan 99
SW1(config-if)# ip address 192.168.99.2 255.255.255.0
SW1(config-if)# no shutdown
SW1(config-if)# exit

! Passarel·la predeterminada per a la gestió remota
SW1(config)# ip default-gateway 192.168.99.1

! Paràmetres necessaris per a SSH
SW1(config)# ip domain-name xarxa.local
SW1(config)# username admin privilege 15 secret ClauSegura123
SW1(config)# crypto key generate rsa modulus 2048
SW1(config)# ip ssh version 2

! Línies VTY només amb SSH i autenticació local
SW1(config)# line vty 0 4
SW1(config-line)# login local
SW1(config-line)# transport input ssh
SW1(config-line)# end

SW1# copy running-config startup-config
```

### 2. Verificació des d'un ordinador de la mateixa xarxa

* Assigna a l'ordinador una adreça dins de la mateixa subxarxa (per exemple, *192.168.99.10/24* i passarel·la *192.168.99.1*), i assegura't que el seu port al commutador pertany a la *VLAN 99* (o hi arriba a través d'un *trunk* que la permet).
* Comprova la connectivitat bàsica:

```text
ping 192.168.99.2
```

* Connecta't per *SSH* amb l'usuari local:

```text
ssh admin@192.168.99.2
```

* Al commutador, pots confirmar l'estat de la *SVI* i del servei *SSH* amb *show ip interface brief*, *show ip ssh* i *show users*.

</details>
