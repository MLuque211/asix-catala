# Índex

* [RA4](#ra4)
* [Funcionament i configuració bàsica dels commutadors](#funcionament-i-configuració-bàsica-dels-commutadors)
  * [4.1 Funció d'un commutador](#41-funció-dun-commutador)
  * [4.2 Ports i interfícies](#42-ports-i-interfícies)
    * [4.2.1 Estat, velocitat i dúplex](#421-estat-velocitat-i-dúplex)
  * [4.3 Dominis de col·lisió i de broadcast](#43-dominis-de-collisió-i-de-broadcast)
  * [4.4 Aprenentatge de la taula MAC](#44-aprenentatge-de-la-taula-mac)
    * [4.4.1 Ordres de verificació](#441-ordres-de-verificació)
  * [4.5 Configuració bàsica dels ports](#45-configuració-bàsica-dels-ports)
  * [4.6 Adreça IP de gestió](#46-adreça-ip-de-gestió)
  * [4.7 Accés remot mitjançant SSH](#47-accés-remot-mitjançant-ssh)
  * [4.8 Procediment de diagnòstic](#48-procediment-de-diagnòstic)
  * [4.9 Activitats del tema](#49-activitats-del-tema)

# RA4

## Funcionament i configuració bàsica dels commutadors

> **Objectius d'aprenentatge** En acabar aquest capítol, hauries de ser capaç de:
>
> * explicar com un commutador de capa 2 aprèn adreces MAC i reenvia trames
> * diferenciar inundació, reenviament selectiu i filtratge
> * identificar dominis de col·lisió i de broadcast
> * consultar l'estat dels ports i la taula MAC amb Cisco IOS
> * configurar ports, descripcions, velocitat i dúplex
> * configurar una interfície virtual de gestió i una passarel·la predeterminada
> * preparar un accés remot segur mitjançant SSH
> * verificar i diagnosticar una configuració bàsica de commutació.

> **Idea clau:** Un commutador pren decisions de capa 2 a partir de l'adreça MAC de destinació, però aprèn la taula MAC observant l'adreça MAC d'origen de les trames que rep.

### 4.1 Funció d'un commutador

Un commutador connecta dispositius dins d'una xarxa local i reenvia trames Ethernet entre els seus ports. Els commutadors tradicionals treballen principalment a la capa d'enllaç i utilitzen adreces MAC per decidir per quin port han d'enviar cada trama.

A diferència d'un hub, el commutador no repeteix sempre el senyal per tots els ports. Manté una taula que relaciona adreces MAC, VLAN i interfícies físiques.

**Taula 4.1.** *Comparació bàsica entre hub, commutador i encaminador*

| Dispositiu | Capa principal | Decisió de reenviament | Dominis que separa |
| :---: | :---: | :---: | :---: |
| **Hub** | Física | No interpreta les trames | No separa col·lisions ni broadcasts |
| **Commutador** | Enllaç | Adreça MAC | Un domini de col·lisió per port |
| **Encaminador** | Xarxa | Adreça IP i taula de rutes | Dominis de broadcast |

### 4.2 Ports i interfícies

Els noms de les interfícies depenen del model. En Cisco és habitual trobar *FastEthernet 0/1*, *GigabitEthernet 0/1* o formes abreujades com *Fa0/1* i *Gi0/1*.

#### 4.2.1 Estat, velocitat i dúplex

Un enllaç Ethernet modern acostuma a negociar automàticament la velocitat i el mode dúplex. En full-duplex, els dos extrems poden transmetre simultàniament i no s'utilitza CSMA/CD.

```text
show interfaces status - resum dels ports
show interfaces Fa0/1 - informació detallada d'un port
show ip interface brief - resum de les interfícies i del seu estat.
```

> **Atenció:** Una discrepància de dúplex pot provocar pèrdues, col·lisions tardanes i un rendiment molt baix. En general, mantén l'autonegociació als dos extrems o configura manualment els mateixos valors.

### 4.3 Dominis de col·lisió i de broadcast

Cada port d'un commutador constitueix un segment Ethernet independent. Per això, cada port és un domini de col·lisió diferent. En canvi, tots els ports d'una mateixa VLAN formen part del mateix domini de broadcast.

![ra4-040](./img/ra4-040.png)

> **Idea clau:** Un commutador divideix els dominis de col·lisió. Les VLAN i els encaminadors divideixen els dominis de broadcast.

### 4.4 Aprenentatge de la taula MAC

Quan arriba una trama, el commutador executa aquest procés:

1. llegeix l'adreça MAC d'origen i l'associa al port d'entrada
2. consulta l'adreça MAC de destinació
3. si la coneix, reenvia la trama només pel port corresponent
4. si no la coneix, inunda la trama pels altres ports de la mateixa VLAN
5. si la destinació és al mateix port d'entrada, filtra la trama.

Les entrades dinàmiques tenen un temps d'envelliment. Si una MAC deixa d'aparèixer, l'entrada s'elimina i el commutador tornarà a inundar fins que la reaprengui.

> **Exemple: aprenentatge de dues adreces MAC**
>
> PC1 està connectat a *Fa0/1* i PC2 a *Fa0/2*. La primera trama de PC1 permet aprendre la MAC de PC1. Si la MAC de PC2 encara és desconeguda, el commutador inunda la trama. Quan PC2 respon, aprèn la seva MAC i els enviaments posteriors ja són selectius.
>
> | VLAN | Adreça MAC | Port |
> | :---: | :---: | :---: |
> | 1 | 00D0.BA11.0101 | Fa0/1 |
> | 1 | 00D0.BA11.0202 | Fa0/2 |

#### 4.4.1 Ordres de verificació

```text
show mac address-table          mostra la taula MAC
show mac address-table dynamic  mostra només entrades apreses
clear mac address-table dynamic esborra entrades dinàmiques.
```

### 4.5 Configuració bàsica dels ports

> **Exemple: configuració d'un port d'usuari**
>
> ```text
> SW1(config)# interface FastEthernet 0/1
> SW1(config-if)# description PC-ADMIN-01
> SW1(config-if)# no shutdown
> ```

Per configurar diversos ports consecutius es pot utilitzar *interface range*:

```text
SW1(config)# interface range FastEthernet 0/1-8
SW1(config-if-range)# description AULA-ASIX
SW1(config-if-range)# no shutdown
```

### 4.6 Adreça IP de gestió

Un commutador de capa 2 no necessita una adreça IP per commutar trames, però sí per ser administrat remotament. L'adreça s'assigna a una interfície virtual de commutador, o SVI.

> **Exemple: SVI de gestió**
>
> ```text
> SW1(config)# interface vlan 99
> SW1(config-if)# ip address 192.168.99.2 255.255.255.0
> SW1(config-if)# no shutdown
> SW1(config-if)# exit
> SW1(config)# ip default-gateway 192.168.99.1
> ```

La passarel·la només és necessària per administrar el commutador des d'una altra xarxa. La VLAN de gestió s'haurà de crear i transportar correctament, aquest procés s'explica al capítol de VLAN.

### 4.7 Accés remot mitjançant SSH

Una configuració mínima requereix nom de dispositiu, domini, usuari local, claus RSA i línies VTY.

```text
SW1(config)# hostname SW1
SW1(config)# ip domain-name aula.local
SW1(config)# username admin privilege 15 secret ContrasenyaSegura
SW1(config)# crypto key generate rsa modulus 2048
SW1(config)# ip ssh version 2
SW1(config)# line vty 0 15
SW1(config-line)# login local
SW1(config-line)# transport input ssh
```

### 4.8 Procediment de diagnòstic

Davant d'un port que no funciona, comprova en aquest ordre:

1. cablejat i LEDs
2. estat administratiu del port
3. velocitat i dúplex
4. VLAN del port
5. aprenentatge de la MAC
6. adreçament IP de l'host
7. proves amb ping i ordres *show*.

### 4.9 Activitats del tema

Aquí tens [activitats](../exercicis/ra4-activitats-apunts.md) per repassar els apunts.