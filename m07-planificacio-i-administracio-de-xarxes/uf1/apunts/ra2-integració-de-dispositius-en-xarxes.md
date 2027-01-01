# Índex

* [RA2](#ra2)
* [Integració de dispositius en xarxes](#integració-de-dispositius-en-xarxes)
  * [2.1 Introducció a l'adreçament](#21-introducció-a-ladreçament)
    * [2.1.1 Per què necessitem adreces?](#211-per-què-necessitem-adreces)
    * [2.1.2 Adreçament local i adreçament entre xarxes](#212-adreçament-local-i-adreçament-entre-xarxes)
    * [2.1.3 Exemple inicial de comunicació](#213-exemple-inicial-de-comunicació)
  * [2.2 Adreçament MAC i IPv4](#22-adreçament-mac-i-ipv4)
    * [2.2.1 Adreçament MAC](#221-adreçament-mac)
    * [2.2.2 Adreçament IPv4](#222-adreçament-ipv4)
    * [2.2.3 Diferències entre adreça MAC i adreça IPv4](#223-diferències-entre-adreça-mac-i-adreça-ipv4)
  * [2.3 Prefix i màscara de xarxa](#23-prefix-i-màscara-de-xarxa)
    * [2.3.1 Què és una màscara?](#231-què-és-una-màscara)
    * [2.3.2 Notació decimal i notació CIDR](#232-notació-decimal-i-notació-cidr)
    * [2.3.3 Operació AND](#233-operació-and)
    * [2.3.4 Com determina un host si la destinació és local?](#234-com-determina-un-host-si-la-destinació-és-local)
  * [2.4 Adreces IPv4 especials](#24-adreces-ipv4-especials)
    * [2.4.1 Adreça de xarxa](#241-adreça-de-xarxa)
    * [2.4.2 Adreça de broadcast](#242-adreça-de-broadcast)
    * [2.4.3 Rang de hosts utilitzables](#243-rang-de-hosts-utilitzables)
    * [2.4.4 Adreces privades](#244-adreces-privades)
    * [2.4.5 Loopback](#245-loopback)
    * [2.4.6 Adreçament automàtic local](#246-adreçament-automàtic-local)
    * [2.4.7 Adreçament per classes: context històric](#247-adreçament-per-classes-context-històric)
  * [2.5 Subnetting](#25-subnetting)
    * [2.5.1 Per què dividim una xarxa?](#251-per-què-dividim-una-xarxa)
    * [2.5.2 Bits de xarxa i bits de host](#252-bits-de-xarxa-i-bits-de-host)
    * [2.5.3 Nombre de subxarxes i hosts](#253-nombre-de-subxarxes-i-hosts)
    * [2.5.4 Mètode de càlcul](#254-mètode-de-càlcul)
  * [2.6 VLSM](#26-vlsm)
    * [2.6.1 Limitacions de les subxarxes de mida fixa](#261-limitacions-de-les-subxarxes-de-mida-fixa)
    * [2.6.2 Procediment de VLSM](#262-procediment-de-vlsm)
  * [2.7 Entrega de paquets i protocol ARP](#27-entrega-de-paquets-i-protocol-arp)
    * [2.7.1 Decisió de destinació local o remota](#271-decisió-de-destinació-local-o-remota)
    * [2.7.2 ARP en una comunicació local](#272-arp-en-una-comunicació-local)
    * [2.7.3 ARP en una comunicació remota](#273-arp-en-una-comunicació-remota)
    * [2.7.4 ARP Request i ARP Reply](#274-arp-request-i-arp-reply)
    * [2.7.5 Memòria cau ARP](#275-memòria-cau-arp)
    * [2.7.6 Exemple complet de lliurament](#276-exemple-complet-de-lliurament)
  * [2.8 Mapes físics i lògics de xarxa](#28-mapes-físics-i-lògics-de-xarxa)
    * [2.8.1 Per què documentem una xarxa?](#281-per-què-documentem-una-xarxa)
    * [2.8.2 Mapa físic](#282-mapa-físic)
    * [2.8.3 Mapa lògic](#283-mapa-lògic)
    * [2.8.4 Pla d'adreçament](#284-pla-dadreçament)
    * [2.8.5 Mapa físic i mapa lògic de la mateixa xarxa](#285-mapa-físic-i-mapa-lògic-de-la-mateixa-xarxa)
  * [2.9 Activitats del tema](#29-activitats-del-tema)
  * [2.10 Resum](#210-resum)


# RA2

## Integració de dispositius en xarxes

> **Objectius d'aprenentatge** En acabar aquest capítol, l'alumnat hauria de ser capaç de:
>
> * diferenciar la funció d'una adreça MAC i d'una adreça IPv4
> * interpretar una adreça IPv4 juntament amb el seu prefix o màscara
> * calcular l'adreça de xarxa, l'adreça de difusió i el rang de hosts
> * decidir si una destinació és local o remota
> * dividir una xarxa mitjançant subnetting i VLSM
> * explicar el paper de la passarel·la predeterminada i del protocol ARP
> * utilitzar Wireshark per observar trànsit ARP i ICMP
> * elaborar i interpretar mapes físics i lògics de xarxa.

### 2.1 Introducció a l'adreçament

#### 2.1.1 Per què necessitem adreces?

Perquè dos dispositius puguin intercanviar informació, han de poder identificar tant l'origen com la destinació de la comunicació. En una xarxa TCP/IP intervenen principalment dos tipus d'adreces:

* l'**adreça MAC**, utilitzada per lliurar trames dins de l'**enllaç local**
* l'**adreça IP**, utilitzada per identificar xarxes i encaminar paquets entre **xarxes diferents**.

Aquests dos identificadors no competeixen entre ells. Resolent problemes diferents, treballen conjuntament durant la mateixa comunicació.

#### 2.1.2 Adreçament local i adreçament entre xarxes

Una interfície connectada a Ethernet necessita una adreça MAC per participar en l'enllaç local. Si també ha de comunicar-se mitjançant TCP/IP, necessita una adreça IP i una màscara o prefix de xarxa.

La màscara permet respondre una pregunta essencial:

> La destinació és dins de la meva xarxa o he d'enviar el paquet a un router?

#### 2.1.3 Exemple inicial de comunicació

Suposem que l'ordinador A té aquesta configuració:

```text
Adreça IPv4:  192.168.10.20/24
Passarel·la:  192.168.10.1
```

Si A vol comunicar-se amb 192.168.10.50, comprova que tots dos pertanyen a la xarxa 192.168.10.0/24. La comunicació és local i A necessita conèixer la MAC de 192.168.10.50.

Si A vol comunicar-se amb 192.168.20.50, comprova que la destinació és en una altra xarxa. En aquest cas, A no necessita la MAC del servidor remot, sinó la MAC de la seva passarel·la predeterminada, 192.168.10.1.

### 2.2 Adreçament MAC i IPv4

#### 2.2.1 Adreçament MAC

Una adreça MAC d'Ethernet està formada per 48 bits, és a dir, 6 bytes. Es representa en hexadecimal mitjançant sis parelles separades per dos punts o guionets.

```text
00:25:96:FE:12:34
```

Això proporciona $2^{48}$ combinacions possibles. Les adreces MAC solen venir assignades pel fabricant, tot i que molts sistemes operatius permeten presentar una adreça diferent de la gravada físicament al dispositiu.

Els 24 primers bits acostumen a contenir l'**OUI** (*Organizationally Unique Identifier*), que identifica l'organització fabricant. La resta identifica la interfície dins de l'espai assignat a aquella organització.

![ra2-032](./img/ra2-032.png)

Segons el destinatari, una trama pot ser:

* **unicast:** dirigida a una única interfície
* **multicast:** dirigida a un grup d'interfícies
* **broadcast:** dirigida a totes les interfícies del domini de difusió. En Ethernet, la MAC de broadcast és FF:FF:FF:FF:FF:FF.

#### 2.2.2 Adreçament IPv4

Una adreça IPv4 està formada per 32 bits, agrupats en quatre octets de 8 bits. Habitualment es representa en decimal amb punts:

```text
192.168.10.20
```

Cada octet pot tenir $2^8 = 256$ valors, compresos entre 0 i 255.

Per fer càlculs d'adreçament és útil representar cada octet en binari:

```text
192.168.10.20
11000000.10101000.00001010.00010100
```

![ra2-033](./img/ra2-033.png)

Una adreça IPv4 es divideix en dues parts:

* **part de xarxa:** identifica la xarxa IP
* **part de host:** identifica la interfície dins d'aquella xarxa.

La separació entre totes dues parts no es pot determinar observant només l'adreça: cal conèixer la màscara o el prefix.

#### 2.2.3 Diferències entre adreça MAC i adreça IPv4

**Taula 2.1.** *Comparació entre adreça MAC i adreça IPv4*

|  | Adreça MAC | Adreça IPv4 |
| :---: | :---: | :---: |
| **Longitud** | 48 bits en Ethernet | 32 bits |
| **Representació habitual** | Hexadecimal | Decimal amb punts |
| **Àmbit principal** | Enllaç local | Xarxes IP interconnectades |
| **Utilitzada per** | Trames Ethernet | Paquets IPv4 |
| **Equip que la consulta** | Switch i interfícies locals | Hosts i routers |
| **Canvis durant el recorregut** | Les MAC de la trama canvien a cada enllaç | Les IP d'origen i destinació normalment es mantenen |

### 2.3 Prefix i màscara de xarxa

#### 2.3.1 Què és una màscara?

Una màscara IPv4 també està formada per 32 bits. Els bits amb valor 1 identifiquen la part de xarxa i els bits amb valor 0 identifiquen la part de host.

Els uns han de ser consecutius començant per l'esquerra. Després del primer zero, la resta de bits també han de ser zero.

```text
11111111.11111111.11111111.00000000
```

Aquesta màscara es pot escriure de dues maneres:

$$
\text{255.255.255.0} = /24
$$

#### 2.3.2 Notació decimal i notació CIDR

La notació CIDR indica directament quants bits consecutius a 1 té la màscara.

**Taula 2.2.** *Algunes màscares IPv4 habituals*

| Prefix | Màscara | Adreces totals de host |
| :---: | :---: | :---: |
| /8 | 255.0.0.0 | $2^{24}$ |
| /16 | 255.255.0.0 | $2^{16}$ |
| /24 | 255.255.255.0 | $2^8$ |
| /25 | 255.255.255.128 | $2^7$ |
| /26 | 255.255.255.192 | $2^6$ |
| /27 | 255.255.255.224 | $2^5$ |
| /28 | 255.255.255.240 | $2^4$ |
| /29 | 255.255.255.248 | $2^3$ |
| /30 | 255.255.255.252 | $2^2$ |

#### 2.3.3 Operació AND

Per obtenir l'adreça de xarxa, el dispositiu aplica una operació AND bit a bit entre l'adreça IPv4 i la màscara.

![ra2-034](./img/ra2-034.png)

**Figura 2.3.** *Relació entre una adreça IPv4, la màscara i l'adreça de xarxa*

Exemple:

```text
Adreça   192.168.10.20   11000000.10101000.00001010.00010100
Màscara  255.255.255.0   11111111.11111111.11111111.00000000
------------------------------------------------------------
Xarxa    192.168.10.0    11000000.10101000.00001010.00000000
```

#### 2.3.4 Com determina un host si la destinació és local?

L'host aplica la seva màscara a l'adreça pròpia i a l'adreça de destinació:

* si el resultat és la mateixa adreça de xarxa, la destinació és local
* si el resultat és diferent, la destinació és remota i cal utilitzar la passarel·la predeterminada.

**Exemple de destinació local**

```text
Origen                   192.168.10.20/24
Destinació               192.168.10.50/24
Xarxa de l'origen        192.168.10.0
Xarxa de la destinació   192.168.10.0
Resultat                 Comunicació local
```

**Exemple de destinació remota**

```text
Origen                   192.168.10.20/24
Destinació               192.168.20.50/24
Xarxa de l'origen        192.168.10.0
Xarxa de la destinació   192.168.20.0
Resultat                 Cal enviar el paquet a la passarel·la
```

### 2.4 Adreces IPv4 especials

#### 2.4.1 Adreça de xarxa

És l'adreça en què tots els bits de **la part de host són zero**. Identifica la subxarxa i no s'assigna a un host convencional.

Exemple per a 192.168.10.20/24:

```text
192.168.10.0  - 11000000.10101000.00001010.00000000
255.255.255.0 - 11111111.11111111.11111111.00000000
```

#### 2.4.2 Adreça de broadcast

És l'adreça en què tots els bits de **la part de host són 1**. Permet dirigir trànsit a tots els hosts de la subxarxa.

Exemple per a 192.168.10.20/24:

```text
192.168.10.255 - 11000000.10101000.00001010.11111111
255.255.255.0  - 11111111.11111111.11111111.00000000
```

#### 2.4.3 Rang de hosts utilitzables

En una subxarxa IPv4 convencional, el primer valor és l'adreça de xarxa i l'últim és l'adreça de broadcast. Per tant, el nombre habitual de hosts utilitzables és:

$$
2^h - 2
$$

on $h$ és el nombre de bits disponibles per a host.

Per a una xarxa /24 hi ha 8 bits de host:

$$
2^8 - 2 = 254 \text{ hosts utilitzables}
$$

#### 2.4.4 Adreces privades

Les adreces privades no s'encaminen directament per Internet pública. Per convenció segons la classe històrica podem tenir diferents adreces privades.

**Taula 2.3.** *Rangs IPv4 privats*

| Prefix | Rang |
| :---: | :---: |
| 10.0.0.0/8 | 10.0.0.0 - 10.255.255.255 |
| 172.16.0.0/16 | 172.16.0.0 - 172.31.255.255 |
| 192.168.0.0/24 | 192.168.0.0 - 192.168.0.255 |

#### 2.4.5 Loopback

El bloc 127.0.0.0/8 està reservat per a proves de bucle local. L'adreça més coneguda és 127.0.0.1, que representa el mateix host.

#### 2.4.6 Adreçament automàtic local

Quan un equip configurat per DHCP no pot obtenir una concessió, alguns sistemes poden assignar-se automàticament una adreça del bloc 169.254.0.0/16. Aquest mecanisme permet comunicació local limitada, però no substitueix una configuració correcta de xarxa.

#### 2.4.7 Adreçament per classes: context històric

Abans de CIDR (Classless InterDomain Routing), les adreces es classificaven en classes A, B i C amb màscares predeterminades. Actualment, la mida d'una xarxa es determina amb el prefix, no amb la classe.

**Taula 2.4.** *Classes IPv4 tradicionals*

| Classe | Primer octet binari | Primer octet decimal | Prefix històric | Ús |
| :---: | :---: | :---: | :---: | :---: |
| A | 0XXXXXXX | 1–127 | /8 | Unicast |
| B | 10XXXXXX | 128–191 | /16 | Unicast |
| C | 110XXXXX | 192–223 | /24 | Unicast |
| D | 1110XXXX | 224–239 | No aplicable | Multicast |
| E | 1111XXXX | 240–255 | No aplicable | Reservat/experimental |

### 2.5 Subnetting

#### 2.5.1 Per què dividim una xarxa?

El subnetting permet dividir un prefix en subxarxes més petites. Aquesta divisió facilita:

* separar departaments o serveis
* reduir la mida dels dominis de broadcast
* aplicar polítiques diferents a cada xarxa
* aprofitar millor l'espai d'adreces.

#### 2.5.2 Bits de xarxa i bits de host

Fer subnetting consisteix a augmentar la longitud del prefix. Els bits que s'afegeixen a la part de xarxa es prenen de la part de host. En el següent exemple s'ha partit de l'adreça 192.168.0.0/24 i s'han creat 4 subxarxes.

Si una xarxa /24 es divideix en /26, s'han pres 2 bits de la part de host:

$$
2^2 = 4 \text{ subxarxes}
$$

Cada subxarxa conserva 6 bits per a host:

$$
2^6 = 64 \text{ adreces totals}, \qquad 64 - 2 = 62 \text{ hosts utilitzables}
$$

#### 2.5.3 Nombre de subxarxes i hosts

* nombre de subxarxes generades: $2^s$, on $s$ és el nombre de bits prestats
* adreces per subxarxa: $2^h$, on $h$ és el nombre de bits de host restants
* hosts utilitzables en una subxarxa convencional: $2^h - 2$.

![ra2-035](./img/ra2-035.png)

#### 2.5.4 Mètode de càlcul

Per resoldre un exercici de subnetting es pot seguir aquest procediment:

1. Determinar quantes subxarxes o quants hosts es necessiten.
2. Calcular els bits necessaris.
3. Obtenir el nou prefix.
4. Calcular el salt o mida de bloc.
5. Enumerar totes les subxarxes.
6. Identificar xarxa, primer host, últim host i broadcast.
7. Comprovar que no hi ha solapaments.

> **Exemple: Càlcul d'una màscara personalitzada**
>
> **Dades de l'exercici**
>
> Es proporciona la xarxa següent:
>
> $$
> 165.100.0.0
> $$
>
> La nova màscara ha de permetre obtenir, com a mínim **1000 subxarxes**.
>
> Cal determinar la classe històrica de l'adreça, la màscara per defecte, la màscara personalitzada, el nombre total de subxarxes, el nombre d'adreces per subxarxa, el nombre d'adreces utilitzables i els bits prestats.
>
> **1. Identificació de la classe de l'adreça**
>
> Per identificar la classe podem passar el primer octet a binari:
>
> $$
> 10100101
> $$
> Com que el primer byte comença per 10 és classe B.
>
> Una altra manera d'identificar la classe és mirant el primer octet decimal de l'adreça. Com que el primer octet és 165, segons l'adreçament per classes, els valors compresos entre 128 i 191 corresponien a la classe B.
>
> $$
> 128 \le 165 \le 191
> $$
>
> Per tant:
>
> **Classe històrica B**
>
> La màscara per defecte d'una adreça de classe B és:
>
> $$
> 255.255.0.0 = /16
> $$
>
> Això deixa inicialment 16 bits per a la part de host.
>
> **2. Càlcul dels bits necessaris per crear les subxarxes**
>
> S'han d'obtenir com a mínim 1000 subxarxes. Si es presten $s$ bits de la part de host, el nombre de subxarxes possibles és:
>
> $$
> 2^s
> $$
>
> Provem els valors més propers:
>
> $$
> 2^9 = 512 < 1000
> $$
>
> $$
> 2^{10} = 1024 \ge 1000
> $$
>
> Per tant, cal prestar:
>
> **10 bits**
>
> Amb aquests 10 bits es generen:
>
> **1024 subxarxes**
>
> **3. Comprovació del nombre de hosts per subxarxa**
>
> La xarxa de classe B disposava inicialment de 16 bits de host. Després de prestar-ne 10 per crear subxarxes, en queden:
>
> $$
> 16 - 10 = 6 \text{ bits de host}
> $$
>
> Amb 6 bits de host, cada subxarxa conté:
>
> $$
> 2^6 = 64 \text{ adreces totals}
> $$
>
> De les 64 adreces, dues no es poden assignar a dispositius:
>
> * la primera és l'adreça de xarxa
> * l'última és l'adreça de broadcast.
>
> Per tant:
>
> $$
> 64 - 2 = \mathbf{62 \text{ adreces utilitzables}}
> $$
>
> **4. Obtenció del prefix i de la màscara personalitzada**
>
> El prefix original és /16. En prestar 10 bits, el nou prefix és:
>
> $$
> 16 + 10 = \mathbf{/26}
> $$
>
> La màscara binària corresponent és:
>
> ```text
> 11111111.11111111.11111111.11000000
>   255   .   255  .   255  .  192
> ```
>
> En l'últim octet, els bits actius tenen els valors 128 i 64:
>
> $$
> 128 + 64 = 192
> $$
>
> La màscara personalitzada és:
>
> $$
> 255.255.255.192 = /26
> $$
>
> La separació dels 32 bits queda així:
>
> $$
> \underbrace{\text{10100101.01100100}}_{\text{16 bits de xarxa}}.\underbrace{\text{00000000.11}}_{\text{10 bits de subxarxa}}\underbrace{\text{000000}}_{\text{6 bits de host}}
> $$
>
> **5. D'on surt l'adreça de xarxa de cada subxarxa?**
>
> Amb la màscara /26, els 32 bits de l'adreça queden repartits de la manera següent:
>
> $$
> \underbrace{\text{10100101}}_{\text{xarxa}}.\underbrace{\text{01100100}}_{\text{xarxa}}.\underbrace{\text{ssssssss}}_{\text{subxarxa}}.\underbrace{\text{sshhhhhh}}_{\text{subxarxa i host}}
> $$
>
> on *s* representa un bit prestat per identificar la subxarxa i *h* representa un bit de host.
>
> Els dos primers octets, 165.100, no canvien perquè formen part de la xarxa original /16. Els 10 bits prestats es reparteixen així:
>
> * els 8 bits del tercer octet
> * els 2 bits més significatius del quart octet.
>
> Per obtenir l'**adreça de xarxa** d'una subxarxa, els 10 bits de subxarxa adopten el valor que identifica aquella subxarxa i els 6 bits de host es posen sempre a zero.
>
> **Taula 2.5.** *Modificació dels bits per obtenir les primeres subxarxes*
>
> | Subx. | 10 bits de subxarxa | 6 bits de host | 3r octet | 4t octet | Adreça de xarxa |
> | :---: | :---: | :---: | :---: | :---: | :---: |
> | 1 | 00000000 \| 00 | 000000 | 0 | 0 | 165.100.0.0/26 |
> | 2 | 00000000 \| 01 | 000000 | 0 | 64 | 165.100.0.64/26 |
> | 3 | 00000000 \| 10 | 000000 | 0 | 128 | 165.100.0.128/26 |
> | 4 | 00000000 \| 11 | 000000 | 0 | 192 | 165.100.0.192/26 |
> | 5 | 00000001 \| 00 | 000000 | 1 | 0 | 165.100.1.0/26 |
> | 6 | 00000001 \| 01 | 000000 | 1 | 64 | 165.100.1.64/26 |
> | 7 | 00000001 \| 10 | 000000 | 1 | 128 | 165.100.1.128/26 |
> | 8 | 00000001 \| 11 | 000000 | 1 | 192 | 165.100.1.192/26 |
> | 9 | 00000010 \| 00 | 000000 | 2 | 0 | 165.100.2.0/26 |
> | 10 | 00000010 \| 01 | 000000 | 2 | 64 | 165.100.2.64/26 |
> | 11 | 00000010 \| 10 | 000000 | 2 | 128 | 165.100.2.128/26 |
> | 12 | 00000010 \| 11 | 000000 | 2 | 192 | 165.100.2.192/26 |
> | 13 | 00000011 \| 00 | 000000 | 3 | 0 | 165.100.3.0/26 |
> | 14 | 00000011 \| 01 | 000000 | 3 | 64 | 165.100.3.64/26 |
> | 15 | 00000011 \| 10 | 000000 | 3 | 128 | 165.100.3.128/26 |
> | 16 | 00000011 \| 11 | 000000 | 3 | 192 | 165.100.3.192/26 |
>
> La barra vertical de la columna de bits només serveix per mostrar la separació entre els 8 bits de subxarxa que ocupen el tercer octet i els 2 bits de subxarxa que ocupen el quart octet. Els sis bits situats a la dreta són els bits de host.
>
> Cada valor del tercer octet genera quatre subxarxes, perquè els dos bits de subxarxa del quart octet poden adoptar aquests valors:
>
> | **Bits** | **Quart octet binari** | **Valor decimal** |
> | :---: | :---: | :---: |
> | 00 | 00000000 | 0 |
> | 01 | 01000000 | 64 |
> | 10 | 10000000 | 128 |
> | 11 | 11000000 | 192 |
>
> Per això, dins de cada valor del tercer octet, les adreces de xarxa avancen amb un salt de 64 en el quart octet:
>
> $$
> 0, \, 64, \, 128, \, 192
> $$
>
> Quan ja s'han utilitzat aquests quatre valors, el tercer octet s'incrementa en una unitat i el quart octet torna a zero.
>
> **6. Exemple d'extracció de l'adreça de subxarxa amb la màscara**
>
> Com a comprovació, suposem que un host té l'adreça `165.100.3.150/26`. Per trobar la seva adreça de xarxa, es fa una operació AND entre l'adreça IP i la màscara.
>
> **Taula 2.6.** *Obtenció de la xarxa de 165.100.3.150/26 mitjançant AND*
>
> |  | **1r octet** | **2n octet** | **3r octet** | **4t octet** |
> | :--- | :---: | :---: | :---: | :---: |
> | **IP** | 10100101 | 01100100 | 00000011 | 10010110 |
> | **Màscara** | 11111111 | 11111111 | 11111111 | 11000000 |
> | **AND** | 10100101 | 01100100 | 00000011 | 10000000 |
>
> La conversió del resultat a decimal és:
>
> $$
> 10100101.01100100.00000011.10000000 = 165.100.3.128
> $$
>
> Per tant, l'host 165.100.3.150/26 pertany a la subxarxa:
>
> 165.100.3.128/26
>
> Aquesta és la quinzena subxarxa de la taula anterior. El seu rang complet és:
>
> ```text
> Adreça de xarxa:  165.100.3.128
> Primer host:      165.100.3.129
> Últim host:       165.100.3.190
> Broadcast:        165.100.3.191
> ```
>
> **7. Resum de la solució**
>
> **Taula 2.7.** *Resultats del Problem 2*
>
> | Concepte | Resultat |
> | :--- | ---: |
> | Subxarxes necessàries | 1000 |
> | Hosts utilitzables necessaris | 60 |
> | Adreça de xarxa | 165.100.0.0 |
> | Classe històrica | B |
> | Màscara per defecte | 255.255.0.0 (/16) |
> | Màscara personalitzada | 255.255.255.192 (/26) |
> | Bits prestats | 10 |
> | Total de subxarxes | 1024 |
> | Adreces totals per subxarxa | 64 |
> | Adreces utilitzables per subxarxa | 62 |
>
> **8. Rangs de les primeres subxarxes**
>
> **Taula 2.8.** *Primeres subxarxes de 165.100.0.0/16 amb prefix /26*
>
> | Núm. | **Xarxa** | **Primer host** | **Últim host** | **Broadcast** |
> | :---: | :---: | :---: | :---: | :---: |
> | 1 | 165.100.0.0/26 | 165.100.0.1 | 165.100.0.62 | 165.100.0.63 |
> | 2 | 165.100.0.64/26 | 165.100.0.65 | 165.100.0.126 | 165.100.0.127 |
> | 3 | 165.100.0.128/26 | 165.100.0.129 | 165.100.0.190 | 165.100.0.191 |
> | 4 | 165.100.0.192/26 | 165.100.0.193 | 165.100.0.254 | 165.100.0.255 |
> | 5 | 165.100.1.0/26 | 165.100.1.1 | 165.100.1.62 | 165.100.1.63 |
> | 6 | 165.100.1.64/26 | 165.100.1.65 | 165.100.1.126 | 165.100.1.127 |
>
> La mateixa seqüència continua fins a la subxarxa número 1024. L'última és 165.100.255.192/26, amb broadcast 165.100.255.255.
>
> > **Idea clau:** La màscara /26 és la més curta que satisfà el requisit de crear almenys 1000 subxarxes.

> **Exemple: Anàlisi d'una màscara personalitzada**
>
> **Dades de l'exercici**
>
> Es proporciona l'adreça de xarxa següent amb el prefix indicat:
>
> $$
> 148.75.0.0/26
> $$
>
> Cal determinar la classe històrica de l'adreça, la màscara per defecte, la màscara personalitzada, el nombre de subxarxes, el nombre d'adreces per subxarxa, el nombre d'adreces utilitzables i els bits prestats.
>
> **1. Identificació de la classe de l'adreça**
>
> El primer octet és 148. Segons l'adreçament per classes, els valors compresos entre 128 i 191 corresponien a la classe B.
>
> $$
> 128 \le 148 \le 191
> $$
>
> Per tant:
>
> **Classe històrica B**
>
> La màscara per defecte d'una adreça de classe B és:
>
> $$
> 255.255.0.0 = /16
> $$
>
> **2. Obtenció de la màscara personalitzada**
>
> El prefix proporcionat és /26, això significa que els primers 26 bits identifiquen la xarxa i la subxarxa, mentre que els 6 bits restants identifiquen els hosts.
>
> ```text
> 11111111.11111111.11111111.11000000
>   255   .   255  .   255  .  192
> ```
>
> En l'últim octet, els bits actius tenen els valors 128 i 64:
>
> $$
> 128 + 64 = 192
> $$
>
> La màscara personalitzada és, per tant:
>
> $$
> 255.255.255.192 = /26
> $$
>
> **3. Càlcul dels bits prestats**
>
> La xarxa de classe B disposava originalment d'un prefix /16. En utilitzar un prefix /26, s'han prestat bits de la part de host per crear subxarxes:
>
> $$
> 26 - 16 = \mathbf{10 \text{ bits prestats}}
> $$
>
> La separació dels 32 bits queda així:
>
> $$
> \underbrace{\text{10010100.01001011}}_{\text{16 bits de xarxa}}.\underbrace{\text{00000000.11}}_{\text{10 bits de subxarxa}}\underbrace{\text{000000}}_{\text{6 bits de host}}
> $$
>
> **4. Nombre total de subxarxes**
>
> Amb 10 bits prestats, el nombre total de combinacions de subxarxa és:
>
> $$
> 2^{10} = \mathbf{1024 \text{ subxarxes}}
> $$
>
> **5. Nombre d'adreces per subxarxa**
>
> Com que el prefix és /26, queden:
>
> $$
> 32 - 26 = 6 \text{ bits de host}
> $$
>
> El nombre total d'adreces de cada subxarxa és:
>
> $$
> 2^6 = \mathbf{64 \text{ adreces}}
> $$
>
> De les 64 adreces, dues no es poden assignar a hosts:
>
> * la primera és l'adreça de xarxa
> * l'última és l'adreça de broadcast.
>
> Per tant, el nombre d'adreces utilitzables és:
>
> $$
> 64 - 2 = \mathbf{62 \text{ adreces utilitzables}}
> $$
>
> **6. Resum de la solució**
>
> **Taula 2.9.** *Resultats del Problem 3*
>
> | Concepte | Resultat |
> | :--- | ---: |
> | Adreça de xarxa | 148.75.0.0/26 |
> | Classe històrica | B |
> | Màscara per defecte | 255.255.0.0 (/16) |
> | Màscara personalitzada | 255.255.255.192 (/26) |
> | Bits prestats | 10 |
> | Total de subxarxes | 1024 |
> | Adreces totals per subxarxa | 64 |
> | Adreces utilitzables per subxarxa | 62 |
>
> **7. Comprovació amb la primera subxarxa**
>
> Amb una màscara /26, l'increment en l'últim octet és:
>
> $$
> 256 - 192 = 64
> $$
>
> Per tant, les primeres subxarxes dins de 148.75.0.0/24 són:
>
> **Taula 2.10.** *Primeres subxarxes amb prefix /26*
>
> | Núm. | Xarxa | Primer host | Últim host | Broadcast |
> | :---: | :---: | :---: | :---: | :---: |
> | 1 | 148.75.0.0/26 | 148.75.0.1 | 148.75.0.62 | 148.75.0.63 |
> | 2 | 148.75.0.64/26 | 148.75.0.65 | 148.75.0.126 | 148.75.0.127 |
> | 3 | 148.75.0.128/26 | 148.75.0.129 | 148.75.0.190 | 148.75.0.191 |
> | 4 | 148.75.0.192/26 | 148.75.0.193 | 148.75.0.254 | 148.75.0.255 |
>
> Després de la quarta subxarxa, el recompte continua al tercer octet: 148.75.1.0/26, 148.75.1.64/26, etc., fins a completar les 1024 subxarxes possibles dins de la xarxa de classe B original.
>
> *Nota sobre el document font:* el full original també mostra el càlcul $1024 - 2 = 1022$, associat a l'antiga convenció que no permetia utilitzar la subxarxa zero ni l'última subxarxa. El resultat principal que apareix al camp "Total number of subnets" és, però, **1024**.

### 2.6 VLSM

#### 2.6.1 Limitacions de les subxarxes de mida fixa

**VLSM (*Variable Length Subnet Mask*)** és una tècnica que permet utilitzar prefixos diferents dins del mateix pla d'adreçament. Així, cada subxarxa rep una mida ajustada a les seves necessitats.

Amb subnetting de mida fixa, totes les subxarxes tenen la mateixa capacitat. Això pot malgastar moltes adreces si els departaments tenen necessitats molt diferents.

> **Exemple: Limitacions del subnetting tradicional**
>
> **Dades de l'exercici**
>
> Es disposa de la xarxa següent:
>
> $$
> 192.168.1.0/24
> $$
>
> A partir d'aquest bloc d'adreces es volen crear quatre xarxes amb les necessitats següents:
>
> | Xarxa | Hosts necessaris |
> | :--- | :---: |
> | Xarxa A | 120 |
> | Xarxa B | 60 |
> | Xarxa C | 30 |
> | Xarxa D | 10 |
>
> En aquest primer intent s'ha d'utilitzar **subnetting tradicional de longitud fixa**, també anomenat **FLSM (*Fixed Length Subnet Mask*)**. Això significa que totes les subxarxes han d'utilitzar la mateixa màscara i, per tant, han de tenir exactament la mateixa mida.
>
> **1. Característiques de la xarxa inicial**
>
> El prefix inicial és /24. Per tant, la xarxa disposa de:
>
> $$
> 32 - 24 = 8 \text{ bits de host}
> $$
>
> El nombre total d'adreces del bloc és:
>
> $$
> 2^8 = \mathbf{256 \text{ adreces}}
> $$
>
> La màscara corresponent és:
>
> $$
> 255.255.255.0
> $$
>
> En binari:
>
> $$
> 11111111.11111111.11111111.00000000
> $$
>
> La xarxa ocupa el rang complet següent:
>
> ```text
> Adreça de xarxa:        192.168.1.0
> Primera adreça de host: 192.168.1.1
> Última adreça de host:  192.168.1.254
> Adreça de broadcast:    192.168.1.255
> ```
>
> La separació binària entre la part de xarxa i la part de host és:
>
> $$
> \underbrace{\text{11000000.10101000.00000001}}_{\text{24 bits de xarxa}} \mid \underbrace{\text{00000000}}_{\text{8 bits de host}}
> $$
>
> **2. Primer criteri: dimensionar totes les subxarxes segons la xarxa més gran**
>
> La xarxa més gran necessita 120 hosts utilitzables. Cal trobar el nombre mínim de bits de host que compleixi:
>
> $$
> 2^h - 2 \ge 120
> $$
>
> Provem els valors més propers:
>
> $$
> 2^6 - 2 = 62 < 120
> $$
>
> $$
> 2^7 - 2 = 126 \ge 120
> $$
>
> Per tant, cada subxarxa hauria de conservar 7 bits de host:
>
> $$
> h = 7
> $$
>
> El prefix necessari seria:
>
> $$
> 32 - 7 = \mathbf{/25}
> $$
>
> A partir de la xarxa original /24, això significa prestar un únic bit per identificar subxarxes:
>
> $$
> 25 - 24 = 1 \text{ bit prestat}
> $$
>
> El nombre de subxarxes que es poden obtenir és:
>
> $$
> 2^1 = \mathbf{2 \text{ subxarxes}}
> $$
>
> Cada subxarxa conté:
>
> $$
> 2^7 = 128 \text{ adreces totals}
> $$
>
> $$
> 128 - 2 = \mathbf{126 \text{ hosts utilitzables}}
> $$
>
> La separació dels bits queda així:
>
> $$
> \underbrace{\text{11000000.10101000.00000001}}_{\text{xarxa inicial /24}} \mid \underbrace{\text{s}}_{\text{1 bit de subxarxa}} \mid \underbrace{\text{hhhhhhh}}_{\text{7 bits de host}}
> $$
>
> Per obtenir l'adreça de xarxa de cada subxarxa, el bit prestat pren els valors 0 i 1, mentre que tots els bits de host es posen a zero.
>
> **Taula 2.11.** *Modificació dels bits per obtenir les subxarxes /25*
>
> | Subx. | Bit prestat | 4t octet binari | Valor decimal | Adreça de xarxa |
> | :---: | :---: | :---: | :---: | :---: |
> | 1 | 0 | 0 0000000 | 0 | 192.168.1.0/25 |
> | 2 | 1 | 1 0000000 | 128 | 192.168.1.128/25 |
>
> El valor decimal del quart octet surt del pes del bit prestat:
>
> | Pes del bit | 128 | 64 | 32 | 16 | 8 | 4 | 2 | 1 | Decimal |
> | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
> | Subxarxa 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
> | Subxarxa 2 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 128 |
>
> Les dues subxarxes obtingudes serien:
>
> **Taula 2.12.** *Subxarxes obtingudes amb el prefix /25*
>
> | Núm. | Xarxa | Rang de hosts | Broadcast | Hosts útils |
> | :---: | :---: | :---: | :---: | :---: |
> | 1 | 192.168.1.0/25 | 192.168.1.1-192.168.1.126 | 192.168.1.127 | 126 |
> | 2 | 192.168.1.128/25 | 192.168.1.129-192.168.1.254 | 192.168.1.255 | 126 |
>
> La capacitat de 126 hosts és suficient per a qualsevol de les quatre xarxes. El problema és que només s'obtenen dues subxarxes:
>
> $$
> 2 < 4
> $$
>
> Per tant, el prefix /25 **no permet crear les quatre xarxes necessàries**.
>
> **3. Segon criteri: crear com a mínim quatre subxarxes**
>
> Ara es calcula la màscara necessària per obtenir, com a mínim, quatre subxarxes de la xarxa original /24.
>
> Si es presten $s$ bits:
>
> $$
> 2^s \ge 4
> $$
>
> Amb un bit només s'obtenen dues subxarxes:
>
> $$
> 2^1 = 2 < 4
> $$
>
> Amb dos bits s'obtenen exactament quatre subxarxes:
>
> $$
> 2^2 = 4
> $$
>
> Per tant, cal prestar:
>
> **2 bits**
>
> El nou prefix seria:
>
> $$
> 24 + 2 = \mathbf{/26}
> $$
>
> La màscara corresponent és:
>
> $$
> 255.255.255.192
> $$
>
> La separació dels bits queda així:
>
> $$
> \underbrace{\text{11000000.10101000.00000001}}_{\text{xarxa inicial /24}} \mid \underbrace{\text{ss}}_{\text{2 bits de subxarxa}} \mid \underbrace{\text{hhhhhh}}_{\text{6 bits de host}}
> $$
>
> Els bits de subxarxa prenen els valors 00, 01, 10 i 11. Els sis bits de host es posen a zero per obtenir l'adreça de xarxa de cada subxarxa.
>
> **Taula 2.13.** *Modificació dels bits per obtenir les subxarxes /26*
>
> | Subx. | Bits prestats | 4t octet binari | Valor decimal | Adreça de xarxa |
> | :---: | :---: | :---: | :---: | :---: |
> | 1 | 00 | 00 000000 | 0 | 192.168.1.0/26 |
> | 2 | 01 | 01 000000 | 64 | 192.168.1.64/26 |
> | 3 | 10 | 10 000000 | 128 | 192.168.1.128/26 |
> | 4 | 11 | 11 000000 | 192 | 192.168.1.192/26 |
>
> La conversió binària del quart octet és:
>
> | Bits de subxarxa | 128 | 64 | 32 | 16 | 8 | 4 | 2 | 1 | Decimal |
> | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
> | 00 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
> | 01 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 64 |
> | 10 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 128 |
> | 11 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 192 |
>
> Les quatre subxarxes obtingudes serien:
>
> **Taula 2.14.** *Subxarxes obtingudes amb el prefix /26*
>
> | Núm. | Xarxa | Rang de hosts | Broadcast | Hosts útils |
> | :---: | :---: | :---: | :---: | :---: |
> | 1 | 192.168.1.0/26 | 192.168.1.1-192.168.1.62 | 192.168.1.63 | 62 |
> | 2 | 192.168.1.64/26 | 192.168.1.65-192.168.1.126 | 192.168.1.127 | 62 |
> | 3 | 192.168.1.128/26 | 192.168.1.129-192.168.1.190 | 192.168.1.191 | 62 |
> | 4 | 192.168.1.192/26 | 192.168.1.193-192.168.1.254 | 192.168.1.255 | 62 |
>
> Amb /26 sí que s'obtenen les quatre subxarxes sol·licitades, però cadascuna només disposa de:
>
> $$
> 2^6 - 2 = \mathbf{62 \text{ hosts utilitzables}}
> $$
>
> Aquesta capacitat és suficient per a les xarxes de 60, 30 i 10 hosts, però no per a la xarxa de 120 hosts:
>
> $$
> 62 < 120
> $$
>
> Per tant, el prefix /26 tampoc és una solució vàlida.
>
> **4. Demostració directa de la contradicció**
>
> Els dos requisits imposen condicions incompatibles sobre el prefix únic que s'hauria d'utilitzar amb FLSM.
>
> * Per allotjar 120 hosts, cal conservar almenys 7 bits de host. Per tant, el prefix no pot ser més llarg que /25.
> * Per obtenir quatre subxarxes a partir d'una xarxa /24, cal prestar 2 bits. Per tant, el prefix ha de ser, com a mínim, /26.
>
> Això es pot resumir així:
>
> $$
> \underbrace{p \le 25}_{\text{requisit de 120 hosts}} \qquad \text{i} \qquad \underbrace{p \ge 26}_{\text{requisit de 4 subxarxes}}
> $$
>
> No existeix cap prefix únic que compleixi simultàniament les dues condicions.
>
> **Conclusió:** la xarxa 192.168.1.0/24 no es pot dividir amb subnetting tradicional de longitud fixa de manera que proporcioni alhora quatre subxarxes i les capacitats de 120, 60, 30 i 10 hosts.
>
> **5. Comparació dels intents amb una única màscara**
>
> **Taula 2.15.** *Resultat dels intents amb subnetting de longitud fixa*
>
> | Prefix | Subxarxes creades | Hosts útils per subxarxa | Problema | Resultat |
> | :---: | :---: | :---: | :---: | :---: |
> | /24 | 1 | 254 | No permet crear 4 subxarxes | No vàlid |
> | /25 | 2 | 126 | Només permet crear 2 subxarxes | No vàlid |
> | /26 | 4 | 62 | No admet la xarxa de 120 hosts | No vàlid |
>
> **6. Comprovació mitjançant el nombre total d'adreces**
>
> Amb subnetting de longitud fixa, totes les subxarxes haurien de tenir la mida exigida per la xarxa més gran. Per allotjar 120 hosts, cadascuna hauria de ser /25, és a dir, de 128 adreces totals.
>
> Per crear quatre subxarxes iguals caldrien:
>
> $$
> 4 \times 128 = 512 \text{ adreces}
> $$
>
> La xarxa inicial només en conté 256:
>
> $$
> 512 > 256
> $$
>
> Aquesta segona comprovació confirma que **FLSM no pot resoldre el problema**.

#### 2.6.2 Procediment de VLSM

1. Ordenar les xarxes necessàries de major a menor nombre de hosts.
2. Triar, per a cada xarxa, el prefix més petit que permeti allotjar-la.
3. Assignar primer la subxarxa més gran.
4. Continuar amb el primer bloc lliure disponible.
5. Calcular xarxa, primer host, últim host i broadcast.
6. Verificar que cap rang se solapa amb un altre.

> **Exemple: Solució: disseny d'un pla d'adreçament amb VLSM**
>
> **Dades de l'exercici**
>
> Es disposa de la xarxa següent:
>
> $$
> 192.168.1.0/24
> $$
>
> A partir d'aquest bloc d'adreces s'han de crear quatre subxarxes amb les necessitats següents:
>
> | Xarxa | Hosts necessaris |
> | :---: | :---: |
> | Xarxa A | 120 |
> | Xarxa B | 60 |
> | Xarxa C | 30 |
> | Xarxa D | 10 |
>
> Com que les quatre xarxes necessiten quantitats diferents de hosts, s'utilitzarà **VLSM** (*Variable Length Subnet Mask*). Aquesta tècnica permet assignar una màscara diferent a cada subxarxa i adaptar-ne la mida a les necessitats reals.
>
> **1. Característiques de la xarxa inicial**
>
> El prefix inicial és /24. Per tant, la xarxa disposa de:
>
> $$
> 32 - 24 = 8 \text{ bits de host}
> $$
>
> El nombre total d'adreces del bloc és:
>
> $$
> 2^8 = \boxed{256 \text{ adreces}}
> $$
>
> La màscara corresponent és:
>
> $$
> \boxed{255.255.255.0}
> $$
>
> En binari:
>
> $$
> 11111111.11111111.11111111.00000000
> $$
>
> La xarxa inicial ocupa el rang complet següent:
>
> |  |  |
> | :--- | :---: |
> | **Adreça de xarxa:** | 192.168.1.0 |
> | **Primera adreça de host:** | 192.168.1.1|
> | **Última adreça de host:** | 192.168.1.254 |
> | **Adreça de broadcast:** | 192.168.1.255 |
>
> La separació binària entre la part de xarxa i la part de host és:
>
> $$
> \underbrace{11000000.10101000.00000001}_{\text{24 bits de xarxa}} \mid \underbrace{00000000}_{\text{8 bits disponibles}}
> $$
>
> **2. Ordenació de les xarxes**
>
> En VLSM sempre s'han d'ordenar les necessitats de més gran a més petita. D'aquesta manera, primer s'assignen els blocs més grans i s'eviten solapaments o espais que després no es puguin aprofitar.
>
> | Ordre | Xarxa | Hosts necessaris |
> | :---: | :---: | :---: |
> | 1 | Xarxa A | 120 |
> | 2 | Xarxa B | 60 |
> | 3 | Xarxa C | 30 |
> | 4 | Xarxa D | 10 |
>
> **3. Càlcul del prefix mínim de cada subxarxa**
>
> Per a cada xarxa s'ha de trobar el nombre mínim de bits de host que compleixi:
>
> $$
> 2^h - 2 \ge \text{hosts necessaris}
> $$
>
> El prefix s'obté amb:
>
> $$
> p = 32 - h
> $$
>
> **Xarxa A: 120 hosts**
>
> $$
> 2^6 - 2 = 62 < 120
> $$
>
> $$
> 2^7 - 2 = 126 \ge 120
> $$
>
> Per tant, calen 7 bits de host:
>
> $$
> 32 - 7 = \boxed{/25}
> $$
>
> La subxarxa tindrà 128 adreces totals i 126 hosts utilitzables.
>
> **Xarxa B: 60 hosts**
>
> $$
> 2^5 - 2 = 30 < 60
> $$
>
> $$
> 2^6 - 2 = 62 \ge 60
> $$
>
> Per tant, calen 6 bits de host:
>
> $$
> 32 - 6 = \boxed{/26}
> $$
>
> La subxarxa tindrà 64 adreces totals i 62 hosts utilitzables.
>
> **Xarxa C: 30 hosts**
>
> $$
> 2^5 - 2 = 30
> $$
>
> Per tant, calen 5 bits de host:
>
> $$
> 32 - 5 = \boxed{/27}
> $$
>
> La subxarxa tindrà 32 adreces totals i 30 hosts utilitzables.
>
> **Xarxa D: 10 hosts**
>
> $$
> 2^3 - 2 = 6 < 10
> $$
>
> $$
> 2^4 - 2 = 14 \ge 10
> $$
>
> Per tant, calen 4 bits de host:
>
> $$
> 32 - 4 = \boxed{/28}
> $$
>
> La subxarxa tindrà 16 adreces totals i 14 hosts utilitzables.
>
> **Taula 2.16.** *Prefix mínim necessari per a cada xarxa*
>
> | Xarxa | Hosts | Bits de host | Prefix | Adreces totals | Hosts útils |
> | :---: | :---: | :---: | :---: | :---: | :---: |
> | A | 120 | 7 | /25 | 128 | 126 |
> | B | 60 | 6 | /26 | 64 | 62 |
> | C | 30 | 5 | /27 | 32 | 30 |
> | D | 10 | 4 | /28 | 16 | 14 |
>
> **4. Comprovació que totes les subxarxes caben dins del bloc inicial**
>
> El nombre total d'adreces que ocuparan les quatre subxarxes és:
>
> $$
> 128 + 64 + 32 + 16 = \boxed{240 \text{ adreces}}
> $$
>
> Com que la xarxa 192.168.1.0/24 conté 256 adreces:
>
> $$
> 240 \le 256
> $$
>
> Per tant, el disseny és possible i quedaran lliures:
>
> $$
> 256 - 240 = \boxed{16 \text{ adreces}}
> $$
>
> Aquestes 16 adreces formen un últim bloc /28 que es podrà reservar per a una ampliació futura.
>
> **5. Assignació de la Xarxa A: 120 hosts**
>
> La primera adreça disponible és 192.168.1.0. La Xarxa A necessita un prefix /25.
>
> La màscara és:
>
> $$
> \boxed{255.255.255.128}
> $$
>
> En binari, el quart octet de la màscara és:
>
> $$
> 10000000
> $$
>
> La separació dels bits és:
>
> $$
> \underbrace{0}_{\text{bit de xarxa dins del 4t octet}} \mid \underbrace{0000000}_{\text{7 bits de host}}
> $$
>
> Per obtenir l'adreça de xarxa, tots els bits de host es posen a zero:
>
> $$
> 00000000 = 0
> $$
>
> Per obtenir el broadcast, tots els bits de host es posen a u:
>
> $$
> 01111111 = 127
> $$
>
> |  |  |
> | :--- | :---: |
> | **Adreça de xarxa:** | 192.168.1.0/25 |
> | **Primera adreça de host:** | 192.168.1.1 |
> | **Última adreça de host:** | 192.168.1.126 |
> | **Broadcast:** | 192.168.1.127 |
> | **Hosts utilitzables:** | 126 |
>
> La primera adreça lliure després d'aquesta assignació és:
>
> $$
> \boxed{192.168.1.128}
> $$
>
> **6. Assignació de la Xarxa B: 60 hosts**
>
> La Xarxa B necessita un prefix /26 i s'assigna a partir de la primera adreça lliure: 192.168.1.128.
>
> La màscara és:
>
> $$
> \boxed{255.255.255.192}
> $$
>
> En binari, el quart octet de la màscara és:
>
> $$
> 11000000
> $$
>
> La separació dels bits és:
>
> $$
> \underbrace{10}_{\text{bits que identifiquen el bloc}} \mid \underbrace{000000}_{\text{6 bits de host}}
> $$
>
> L'adreça de xarxa surt de posar els sis bits de host a zero:
>
> $$
> 10000000 = 128
> $$
>
> El broadcast surt de posar els sis bits de host a u:
>
> $$
> 10111111 = 191
> $$
>
> |  |  |
> | :--- | :--- |
> | **Adreça de xarxa:** | 192.168.1.128/26 |
> | **Primera adreça de host:** | 192.168.1.129 |
> | **Última adreça de host:** | 192.168.1.190 |
> | **Broadcast:** | 192.168.1.191 |
> | **Hosts utilitzables:** | 62 |
>
> La primera adreça lliure després d'aquesta assignació és:
>
> $$
> \boxed{192.168.1.192}
> $$
>
> **7. Assignació de la Xarxa C: 30 hosts**
>
> La Xarxa C necessita un prefix /27 i s'assigna a partir de 192.168.1.192.
>
> La màscara és:
>
> $$
> \boxed{255.255.255.224}
> $$
>
> En binari, el quart octet de la màscara és:
>
> $$
> 11100000
> $$
>
> La separació dels bits és:
>
> $$
> \underbrace{110}_{\text{bits que identifiquen el bloc}} \mid \underbrace{00000}_{\text{5 bits de host}}
> $$
>
> L'adreça de xarxa surt de posar els cinc bits de host a zero:
>
> $$
> 11000000 = 192
> $$
>
> El broadcast surt de posar els cinc bits de host a u:
>
> $$
> 11011111 = 223
> $$
>
> |  |  |
> | :--- | :---: |
> | **Adreça de xarxa:** | 192.168.1.192/27 |
> | **Primera adreça de host:** | 192.168.1.193 |
> | **Última adreça de host:** | 192.168.1.222 |
> | **Broadcast:** | 192.168.1.223 |
> | **Hosts utilitzables:** | 30 |
>
> La primera adreça lliure després d'aquesta assignació és:
>
> $$
> \boxed{192.168.1.224}
> $$
>
> **8. Assignació de la Xarxa D: 10 hosts**
>
> La Xarxa D necessita un prefix /28 i s'assigna a partir de 192.168.1.224.
>
> La màscara és:
>
> $$
> \boxed{255.255.255.240}
> $$
>
> En binari, el quart octet de la màscara és:
>
> $$
> 11110000
> $$
>
> La separació dels bits és:
>
> $$
> \underbrace{1110}_{\text{bits que identifiquen el bloc}} \mid \underbrace{0000}_{\text{4 bits de host}}
> $$
>
> L'adreça de xarxa surt de posar els quatre bits de host a zero:
>
> $$
> 1110 0000 = 224
> $$
>
> El broadcast surt de posar els quatre bits de host a u:
>
> $$
> 1110 1111 = 239
> $$
>
> |  |  |
> | :--- | :---: |
> | **Adreça de xarxa:** | 192.168.1.224/28 |
> | **Primera adreça de host:** | 192.168.1.225 |
> | **Última adreça de host:** | 192.168.1.238 |
> | **Broadcast:** | 192.168.1.239 |
> | **Hosts utilitzables:** | 14 |
>
> La primera adreça lliure després d'aquesta assignació és:
>
> $$
> \boxed{192.168.1.240}
> $$
>
> **9. Taula de bits de les adreces de xarxa**
>
> La taula següent mostra com s'obté el quart octet de l'adreça de xarxa de cada subxarxa. Els bits marcats amb h són bits de host. Per obtenir l'adreça de xarxa, tots aquests bits es substitueixen per zero.
>
> **Taula 2.17.** *Obtenció binària de les adreces de xarxa VLSM*
>
> | Xarxa | Prefix | Patró del 4t octet | Bits de host a 0 | Valor decimal | Adreça de xarxa |
> | :---: | :---: | :---: | :---: | :---: | :---: |
> | A | /25 | 0 hhhhhhh | 00000000 | 0 | 192.168.1.0/25 |
> | B | /26 | 10 hhhhhh | 10000000 | 128 | 192.168.1.128/26 |
> | C | /27 | 110 hhhhh | 11000000 | 192 | 192.168.1.192/27 |
> | D | /28 | 1110 hhhh | 11100000 | 224 | 192.168.1.224/28 |
> | Lliure | /28 | 1111 hhhh | 11110000 | 240 | 192.168.1.240/28 |
>
> També es pot veure el càlcul decimal a partir del pes de cada bit:
>
> | Bloc | 128 | 64 | 32 | 16 | 8 | 4 | 2 | 1 | Decimal |
> | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
> | A | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
> | B | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 128 |
> | C | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 192 |
> | D | 1 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 224 |
> | Lliure | 1 | 1 | 1 | 1 | 0 | 0 | 0 | 0 | 240 |
>
> **10. Pla d'adreçament final**
>
> **Taula 2.18.** *Pla d'adreçament VLSM resultant*
>
> | Xarxa | Hosts | Xarxa/prefix | Rang de hosts utilitzables | Broadcast | Capacitat |
> | :---: | :---: | :---: | :---: | :---: | :---: |
> | A | 120 | 192.168.1.0/25 | 192.168.1.1-192.168.1.126 | 192.168.1.127 | 126 |
> | B | 60 | 192.168.1.128/26 | 192.168.1.129-192.168.1.190 | 192.168.1.191 | 62 |
> | C | 30 | 192.168.1.192/27 | 192.168.1.193-192.168.1.222 | 192.168.1.223 | 30 |
> | D | 10 | 192.168.1.224/28 | 192.168.1.225-192.168.1.238 | 192.168.1.239 | 14 |
> | Lliure | — | 192.168.1.240/28 | 192.168.1.241-192.168.1.254 | 192.168.1.255 | 14 |
>
> **11. Comprovació final**
>
> * La Xarxa A necessita 120 hosts i en pot allotjar 126.
> * La Xarxa B necessita 60 hosts i en pot allotjar 62.
> * La Xarxa C necessita 30 hosts i en pot allotjar exactament 30.
> * La Xarxa D necessita 10 hosts i en pot allotjar 14.
> * Les quatre subxarxes caben dins de 192.168.1.0/24.
> * No hi ha cap solapament entre els blocs assignats.
> * Queda lliure el bloc 192.168.1.240/28.
>
> > **Conclusió:** mitjançant VLSM és possible crear les quatre xarxes sol·licitades dins de 192.168.1.0/24. Cada xarxa rep el prefix mínim que necessita, s'aprofita millor l'espai d'adreçament i encara queda disponible un bloc /28 per a futures ampliacions.

### 2.7 Entrega de paquets i protocol ARP

#### 2.7.1 Decisió de destinació local o remota

Abans de construir la trama Ethernet, l'host determina si la destinació és local o remota:

* **destinació local:** la trama es dirigeix a la MAC del destinatari final
* **destinació remota:** la trama es dirigeix a la MAC de la passarel·la predeterminada.

El paquet IP continua indicant la IP final de destinació. El que canvia és el destinatari de la trama local.

#### 2.7.2 ARP en una comunicació local

ARP (*Address Resolution Protocol*) permet resoldre una adreça IPv4 coneguda en l'adreça MAC corresponent dins del mateix enllaç local.

Quan A vol comunicar-se amb B dins de la mateixa xarxa:

1. A comprova la seva memòria cau ARP
2. si no hi troba la MAC de B, envia un ARP Request en broadcast
3. B respon amb un ARP Reply indicant la seva MAC
4. A desa temporalment l'associació i construeix la trama Ethernet.

#### 2.7.3 ARP en una comunicació remota

Quan la IP de destinació és remota, l'host no intenta descobrir la MAC del servidor remot. Resol mitjançant ARP la IP de la passarel·la predeterminada.

$$
\text{IP remota} \rightarrow \text{passarel}\cdot\text{la} \rightarrow \text{MAC del router}
$$

#### 2.7.4 ARP Request i ARP Reply

L'ARP Request es transmet a la MAC de broadcast FF:FF:FF:FF:FF:FF. El missatge pregunta quina interfície té una determinada adreça IPv4.

L'ARP Reply normalment és unicast i conté la correspondència entre la IPv4 consultada i l'adreça MAC del propietari.

![ra2-036](./img/ra2-036.png)

#### 2.7.5 Memòria cau ARP

Per evitar una consulta per cada paquet, els sistemes guarden temporalment les correspondències IPv4–MAC. A Linux es poden consultar amb:

```text
ip neigh
arp -n
```

Les entrades poden ser dinàmiques, apreses automàticament, o estàtiques, configurades manualment.

#### 2.7.6 Exemple complet de lliurament

L'ordinador 192.168.10.20/24 vol enviar un paquet a 8.8.8.8. La seva passarel·la és 192.168.10.1.

1. aplica /24 a la IP pròpia i a la destinació
2. determina que 8.8.8.8 és remota
3. cerca la MAC de 192.168.10.1 a la memòria ARP
4. si no la coneix, envia una consulta ARP
5. construeix una trama amb MAC destí igual a la MAC del router
6. dins de la trama, el paquet IP conserva 8.8.8.8 com a IP de destinació.

### 2.8 Mapes físics i lògics de xarxa

#### 2.8.1 Per què documentem una xarxa?

Una documentació actualitzada facilita el manteniment, la resolució d'incidències, l'ampliació de la infraestructura i la transferència de coneixement entre administradors.

![ra2-037](./img/ra2-037.png)

#### 2.8.2 Mapa físic

Un mapa físic representa la ubicació i la connexió real dels equips:

* sales, plantes i armaris de comunicacions
* switchos, routers, punts d'accés i servidors
* ports utilitzats
* recorregut i tipus de cable
* preses, panells de connexions i enllaços troncals.

#### 2.8.3 Mapa lògic

Un mapa lògic representa l'organització funcional de la xarxa:

* subxarxes i prefixos
* VLAN
* adreces de les interfícies
* passarel·les
* enllaços entre routers
* serveis i fluxos principals.

#### 2.8.4 Pla d'adreçament

El mapa lògic s'ha de complementar amb una taula d'adreçament.

**Taula 2.19.** *Exemple de pla d'adreçament*

| Dispositiu | Interfície | IPv4/prefix | Passarel·la | MAC |
| :---: | :---: | :---: | :---: | :---: |
| Router-A | G0/0 | 192.168.10.1/24 | — | — |
| PC-A | eth0 | 192.168.10.20/24 | 192.168.10.1 | — |
| Servidor | eth0 | 192.168.10.10/24 | 192.168.10.1 | — |

#### 2.8.5 Mapa físic i mapa lògic de la mateixa xarxa

Una mateixa xarxa pot tenir una única disposició física i diverses interpretacions lògiques. Per exemple, tots els equips poden estar connectats al mateix switch, però pertànyer a subxarxes o VLAN diferents. Els dos diagrames s'han de complementar, no substituir.

### 2.9 Activitats del tema

Aquí tens [activitats](../exercicis/ra2-activitats-apunts.md) per repassar els apunts.

### 2.10 Resum

* La MAC identifica una interfície dins de l'enllaç local, IPv4 identifica xarxes i hosts.
* La màscara o prefix separa la part de xarxa de la part de host.
* Un host determina si la destinació és local abans de construir la trama.
* El subnetting crea subxarxes iguals, VLSM permet adaptar-ne la mida.
* ARP resol una adreça IPv4 local en la MAC corresponent.
* Per a una destinació remota, la trama s'envia a la MAC de la passarel·la.
* Wireshark permet comprovar l'encapsulament i el funcionament d'ARP i ICMP.
* Els mapes físics i lògics, juntament amb el pla d'adreçament, documenten la infraestructura.

> **Exemple: Subnetting pràctic**
>
> **Dades de l'exercici**
>
> La xarxa disponible és 172.16.0.0 i s'ha de dissenyar un esquema d'adreçament amb una única màscara per a totes les subxarxes. Cal preveure un creixement del **25 %** tant en el nombre de subxarxes com en el nombre de hosts.
>
> **Taula 2.20.** *Necessitats inicials de la xarxa*
>
> | Segment | Hosts actuals |
> | :---: | :---: |
> | Vendes | 185 |
> | Màrqueting | 50 |
> | Administració | 30 |
> | Enllaç sèrie entre el router A i el router B | 2 interfícies |
>
> ![ra2-038](./img/ra2-038.png)
>
> **1. Càlcul del nombre de subxarxes**
>
> La topologia necessita tres xarxes locals i una xarxa per a l'enllaç sèrie:
>
> $$
> 3\text{ LAN} + 1\text{ enllaç sèrie} = 4\text{ subxarxes}
> $$
>
> Cal reservar un 25 % addicional per al creixement:
>
> $$
> \lceil 4 \cdot 0,25 \rceil = \lceil 1 \rceil = 1\text{ subxarxa addicional}
> $$
>
> Per tant, el nombre total mínim de subxarxes que ha de permetre el disseny és:
>
> $$
> 4 + 1 = \boxed{5\text{ subxarxes}}
> $$
>
> **2. Càlcul de la capacitat necessària per subxarxa**
>
> La xarxa amb més equips és la de Vendes, amb 185 hosts. El creixement previst és:
>
> $$
> 185 \cdot 0,25 = 46,25
> $$
>
> Com que no es poden reservar fraccions d'una adreça, s'arrodoneix al nombre enter superior:
>
> $$
> \lceil 46,25 \rceil = 47
> $$
>
> La subxarxa més gran haurà de permetre, com a mínim:
>
> $$
> 185 + 47 = \boxed{232\text{ hosts}}
> $$
>
> **3. Elecció de la màscara**
>
> Cal trobar el nombre de bits de host $h$ que compleixi:
>
> $$
> 2^h - 2 \ge 232
> $$
>
> | Bits de host | Hosts utilitzables | Resultat |
> | :---: | :---: | :---: |
> | 7 | $2^7 - 2 = 126$ | Insuficient |
> | 8 | $2^8 - 2 = 254$ | Suficient |
>
> Per tant, s'han de conservar 8 bits per als hosts:
>
> $$
> 32 - 8 = 24\text{ bits de prefix}
> $$
>
> La màscara escollida és:
>
> $$
> \boxed{/24 = 255.255.255.0}
> $$
>
> L'adreça 172.16.0.0 pertany històricament a la classe B, que tenia una màscara per defecte /16. En passar de /16 a /24, es prenen 8 bits de la part de host per identificar subxarxes:
>
> $$
> 24 - 16 = 8\text{ bits prestats}
> $$
>
> Això genera:
>
> $$
> 2^8 = 256\text{ subxarxes}
> $$
>
> Cada subxarxa té 256 adreces totals i 254 adreces de host utilitzables:
>
> $$
> 2^8 = 256, \qquad 256 - 2 = 254
> $$
>
> **Taula 2.21.** *Resum dels càlculs de l'exercici*
>
> | Concepte | Resultat |
> | :---: | :---: |
> | Classe històrica de l'adreça | B |
> | Màscara per defecte | 255.255.0.0 (/16) |
> | Màscara nova | 255.255.255.0 (/24) |
> | Bits prestats | 8 |
> | Subxarxes generades | 256 |
> | Adreces totals per subxarxa | 256 |
> | Hosts utilitzables per subxarxa | 254 |
> | Subxarxes necessàries amb creixement | 5 |
> | Hosts necessaris a la subxarxa més gran | 232 |
>
> **4. Assignació de les subxarxes**
>
> Com que l'exercici utilitza una màscara fixa /24, totes les subxarxes tenen la mateixa mida. S'assignen començant pel grup més gran.
>
> **Taula 2.22.** *Pla d'adreçament proposat*
>
> | Segment | Xarxa | Primer host | Últim host | Broadcast |
> | :---: | :---: | :---: | :---: | :---: |
> | Vendes | 172.16.0.0/24 | 172.16.0.1 | 172.16.0.254 | 172.16.0.255 |
> | Màrqueting | 172.16.1.0/24 | 172.16.1.1 | 172.16.1.254 | 172.16.1.255 |
> | Administració | 172.16.2.0/24 | 172.16.2.1 | 172.16.2.254 | 172.16.2.255 |
> | Enllaç sèrie A–B | 172.16.3.0/24 | 172.16.3.1 | 172.16.3.254 | 172.16.3.255 |
> | Reserva de creixement | 172.16.4.0/24 | 172.16.4.1 | 172.16.4.254 | 172.16.4.255 |
>
> Per tant, els rangs complets que demana l'exercici són:
>
> * **Vendes:** 172.16.0.0 - 172.16.0.255.
> * **Màrqueting:** 172.16.1.0 - 172.16.1.255.
> * **Administració:** 172.16.2.0 - 172.16.2.255.
> * **Enllaç sèrie entre els routers A i B:** 172.16.3.0 - 172.16.3.255.
>
> **5. Primeres subxarxes generades**
>
> Amb una màscara /24, l'increment és d'una unitat al tercer octet. Les primeres setze subxarxes són:
>
> **Taula 2.23.** *Primeres setze subxarxes de 172.16.0.0/16 dividida en /24*
>
> | Núm. | Rang complet | Núm. | Rang complet |
> | :---: | :--- | :---: | :--- |
> | 1 | 172.16.0.0 - 172.16.0.255 | 9 | 172.16.8.0 - 172.16.8.255 |
> | 2 | 172.16.1.0 - 172.16.1.255 | 10 | 172.16.9.0 - 172.16.9.255 |
> | 3 | 172.16.2.0 - 172.16.2.255 | 11 | 172.16.10.0 - 172.16.10.255 |
> | 4 | 172.16.3.0 - 172.16.3.255 | 12 | 172.16.11.0 - 172.16.11.255 |
> | 5 | 172.16.4.0 - 172.16.4.255 | 13 | 172.16.12.0 - 172.16.12.255 |
> | 6 | 172.16.5.0 - 172.16.5.255 | 14 | 172.16.13.0 - 172.16.13.255 |
> | 7 | 172.16.6.0 - 172.16.6.255 | 15 | 172.16.14.0 - 172.16.14.255 |
> | 8 | 172.16.7.0 - 172.16.7.255 | 16 | 172.16.15.0 - 172.16.15.255 |