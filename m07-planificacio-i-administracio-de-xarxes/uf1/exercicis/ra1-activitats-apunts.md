# 1. Activitats del ra1

## 1.1 Elements i classificació de xarxes

### Activitat: elements d'una xarxa

Una empresa disposa de 25 ordinadors, dues impressores, dos punts d’accés, dos *switches*, un router i una connexió de fibra amb l’operador.

1. Classifica cada element com a host, dispositiu d’interconnexió o medi.
2. Indica si la xarxa interior és LAN, MAN o WAN.
3. Proposa una topologia física i justifica-la.
4. Explica quina funció tenen el router, els *switches* i els punts d’accés.

<details><summary><strong>Veure solució</strong></summary>

1. **Classificació dels elements:**

   * Hosts (dispositius finals): els 25 ordinadors i les dues impressores.
   * Dispositius d’interconnexió: els dos punts d’accés, els dos *switches* i el router.
   * Medi de transmissió: la connexió de fibra òptica amb l’operador (i el cablejat intern/ones de ràdio del Wi-Fi per connectar els dispositius).

2. **Tipus de xarxa interior:**

   * És una LAN (*Local Area Network*), ja que tots els equips estan ubicats dins d'un espai geogràfic reduït i pertanyen a la mateixa empresa (una oficina o edifici).

3. **Proposta de topologia física:**

   * La topologia més adequada és la topologia en estrella. Tots els ordinadors, impressores i punts d'accés es connecten de manera centralitzada als dos *switches* (que alhora estan interconnectats entre ells i al router). Si un cable o un equip final falla, la resta de la xarxa continua funcionant sense interrupcions, i facilita molt el manteniment i l'ampliació de nous equips.

4. **Funció dels dispositius d'interconnexió:**

   * Router: Connecta la xarxa local (LAN) de l'empresa amb la xarxa externa (Internet/WAN a través de la fibra de l'operador) i s'encarrega d'encaminar els paquets IP cap a la seva destinació.
   * Switches: Connecten els dispositius cablejats dins de la mateixa xarxa local i commuten les trames Ethernet utilitzant les adreces MAC per enviar les dades únicament al port de destinació.
   * Punts d’accés (AP): Actuen com a pont entre la xarxa cablejada i els dispositius sense fils (Wi-Fi), permetent que portàtils, mòbils o tauletes accedeixin a la LAN.

</details>

## 1.2 Models OSI i TCP/IP

### Activitat: correspondència de capes

Completa la taula indicant la capa del model didàctic, la capa OSI i la capa TCP/IP corresponents:

| Funció | Model didàctic | OSI | TCP/IP |
| :---: | :---: | :---: | :---: |
| Transmissió de senyals |  |  |  |
| Trames i adreces MAC |  |  |  |
| Encaminament IP |  |  |  |
| Ports TCP/UDP |  |  |  |
| Petició HTTP |  |  |  |

<details><summary><strong>Veure solució</strong></summary>

| Funció | Model didàctic | OSI | TCP/IP |
| :---: | :---: | :---: | :---: |
| Transmissió de senyals | Física | Física (Capa 1) | Accés a la xarxa (o Enllaç) |
| Trames i adreces MAC | Enllaç de dades | Enllaç de dades (Capa 2) | Accés a la xarxa (o Enllaç) |
| Encaminament IP | Xarxa | Xarxa (Capa 3) | Internet |
| Ports TCP/UDP | Transport | Transport (Capa 4) | Transport |
| Petició HTTP | Aplicació | Aplicació (Capa 7) | Aplicació |

> (Nota: En el model TCP/IP de 4 capes, les capes Física i d'Enllaç de dades s'agrupen en **Accés a la xarxa**, mentre que en el model TCP/IP híbrid de 5 capes es mantenen separades en Física i Enllaç.)

</details>

## 1.3 Encapsulament

### Activitat: ordre de les PDU

Ordena els elements següents des de l’aplicació fins al medi físic: paquet IPv4, bits, dades HTTP, trama Ethernet i segment TCP. Després indica quina informació principal afegeix cada capa i dibuixa l’encapsulament amb capses niades.

<details><summary><strong>Veure solució</strong></summary>

1. **Ordre correcte de les PDU (de l'aplicació fins al medi físic):**

   1. Dades HTTP (Capa d'Aplicació)
   2. Segment TCP (Capa de Transport)
   3. Paquet IPv4 (Capa de Xarxa)
   4. Trama Ethernet (Capa d'Enllaç de dades)
   5. Bits (Capa Física)

2. **Informació principal que afegeix cada capa:**

   * Aplicació: Genera les dades de l'usuari/protocol (ex. la petició HTTP).
   * Transport (TCP): Afegeix la capçalera TCP amb el port d'origen i el port de destinació, números de seqüència/ACK i control d'errors/flux.
   * Xarxa (IPv4): Afegeix la capçalera IP amb l'adreça IP d'origen i l'adreça IP de destinació, el TTL, el protocol superior, etc.
   * Enllaç de dades (Ethernet): Afegeix la capçalera Ethernet amb l'adreça MAC d'origen, la MAC de destinació i l'EtherType, i al final la cua FCS (per comprovar errors).
   * Física: Converteix la trama en una seqüència de **bits** (senyals elèctrics, òptics o de ràdio) per enviar-los pel medi.

3. **Diagrama d'encapsulament amb capses niades:**

![ra1-028](../apunts/img/ra1-028.png)

</details>

## 1.4 Part MAC d'Ethernet

### Activitat: capçalera Ethernet

Interpreta els primers 14 bytes de la trama següent:

```text
FF FF FF FF FF FF 3C 52 82 AA 10 09 08 06
```

1. Indica la MAC de destinació i el tipus de destinació.
2. Indica la MAC d’origen.
3. Identifica el protocol encapsulat.
4. Explica quin camp comprovaria errors al final de la trama.

<details><summary><strong>Veure solució</strong></summary>

Els primers 14 bytes d'una capçalera Ethernet II es distribueixen així:

* Bytes 1–6 (6 bytes): MAC de destinació.
* Bytes 7–12 (6 bytes): MAC d'origen.
* Bytes 13–14 (2 bytes): EtherType (protocol encapsulat).

1. **MAC de destinació i tipus:**

   * Adreça MAC: FF:FF:FF:FF:FF:FF
   * Tipus de destinació: Broadcast (difusió). S'envia a tots els equips de la mateixa xarxa local.

2. **MAC d'origen:**

   * Adreça MAC: 3C:52:82:AA:10:09

3. **Protocol encapsulat (EtherType):**

   * Valor en hexadecimal: 0x0806
   * Protocol: ARP (*Address Resolution Protocol*).

4. **Camp per comprovar errors al final de la trama:**

   * El camp **FCS** (*Frame Check Sequence*), que utilitza un algorisme **CRC-32** (*Cyclic Redundancy Check*). Permet al receptor detectar si la trama s'ha corromput durant la transmissió; si no coincideix, la trama es descarta.

</details>

## 1.5 Part PHY d'Ethernet

### Activitat: variants Ethernet

Relaciona cada variant amb el medi i la tècnica principal:

| Variant | Medi | Codificació/senyalització |
| :---: | :---: | :---: |
| 10BASE-T |  |  |
| 100BASE-TX |  |  |
| 1000BASE-X |  |  |
| 1000BASE-T |  |  |

Utilitza aquests conceptes: parell trenat, fibra, Manchester, 4B/5B, MLT-3, 8b/10b i PAM.

<details><summary><strong>Veure solució</strong></summary>

| Variant | Medi | Codificació/senyalització |
| :---: | :---: | :---: |
| 10BASE-T | Parell trenat | Manchester |
| 100BASE-TX | Parell trenat | 4B/5B + MLT-3 |
| 1000BASE-X | Fibra | 8b/10b |
| 1000BASE-T | Parell trenat | PAM (PAM-5) |

</details>

## 1.6 Codificacions i senyalitzacions

### Activitat

**Donada la seqüència de bits 0100110, genera el cronograma de la seqüència codificada amb Manchester.** Per crear la codificació de la seqüència de bits 0100110 hem de tenir en compte que Manchester especifica flanc de baixada pels valors 0 i de pujada pels valors 1. Per tant, en el nostre exemple tindrem:

* Primer bit (0): Comença a la part alta i fa la transició obligatòria cap a la part baixa: \[Alt → Baix\] ($\downarrow$).
* Segon bit (1): Per fer una transició de pujada, el senyal es manté a la part baixa fins a la meitat, on puja: \[Baix → Alt\] ($\uparrow$).
* Tercer bit (0): Com que venia d’estar a la part alta, es pot mantenir directament a dalt fins a la meitat, on baixa: \[Alt → Baix\] ($\downarrow$).
* Quart bit (0): El bit anterior ha acabat a la part baixa. Com que aquest 0 necessita començar des de la part alta, es produeix un salt vertical d’ajust a l’inici del bit cap a la part alta. Després, a la meitat, baixa: \[Alt → Baix\] ($\downarrow$).
* Cinquè bit (1): Com que venia d’estar a la part baixa, es manté a baix fins a la meitat, on puja: \[Baix → Alt\] ($\uparrow$).
* Sisè bit (1): El bit anterior ha acabat a la part alta. Com que aquest 1 necessita començar des de la part baixa, es produeix un salt vertical d’ajust a l’inici del bit cap a la part baixa. Després, a la meitat, puja: \[Baix → Alt\] ($\uparrow$).
* Setè bit (0): Com que venia d’estar a la part alta, es manté a dalt fins a la meitat, on baixa: \[Alt → Baix\] ($\downarrow$).



<details><summary><strong>Veure solució</strong></summary>

I el cronograma seria el següent:

![ra1-029](../apunts/img/ra1-029.png)

</details>

### Activitat

**Donada la seqüència de bits 0100110, genera el cronograma de la seqüència codificada amb Manchester diferencial, tenint en compte que la senyal comença amb valor baix (0)** Per crear la codificació de la seqüència de bits 0100110 hem de tenir en compte que Manchester diferencial especifica doble transició en cas que el bit sigui 0 i una transició a meitat del tic en cas de que el valor sigui 1. Per tant, en el nostre exemple tindrem:

* Bit 0 (1r bit): Veníem de BAIX, hi ha canvi a l’inici → Salta a ALT. A la meitat fa el flanc cap avall → baixa a BAIX.
* Bit 1 (2n bit): NO hi ha canvi a l’inici → Es queda a BAIX. A la meitat fa el flanc cap amunt → puja a ALT.
* Bit 0 (3r bit): Hi ha canvi a l’inici → Com que venia d’ALT, fa un salt cap a BAIX. A la meitat fa el flanc cap amunt → puja a ALT.
* Bit 0 (4t bit): Hi ha canvi a l’inici → Com que venia d’ALT, fa un salt cap a BAIX. A la meitat fa el flanc cap amunt → puja a ALT.
* Bit 1 (5è bit): NO hi ha canvi a l’inici → Es manté a ALT. A la meitat fa el flanc cap avall → baixa a BAIX.
* Bit 1 (6è bit): NO hi ha canvi a l’inici → Es manté a BAIX. A la meitat fa el flanc cap amunt → puja a ALT.
* Bit 0 (7è bit): Hi ha canvi a l’inici → Com que venia d’ALT, fa un salt cap a BAIX. A la meitat fa el flanc cap amunt → puja a ALT.

<details><summary><strong>Veure solució</strong></summary>

I el cronograma seria el següent:

![ra1-030](../apunts/img/ra1-030.png)

</details>

## 1.7 CSMA/CD i CSMA/CA

### Activitat: accés al medi

Respon les següents preguntes:

1. Quin mecanisme està associat a IEEE 802.3 compartit i quin a IEEE 802.11?
2. Què fa CSMA/CD quan detecta una col·lisió?
3. Per què CSMA/CA utilitza *backoff* i ACK?
4. Per què una xarxa Ethernet commutada *full-duplex* no necessita CSMA/CD?
5. Quin problema intenta reduir RTS/CTS?

<details><summary><strong>Veure solució</strong></summary>

1. **Mecanismes associats:**

   * IEEE 802.3 compartit (Ethernet amb *hub* / *half-duplex*): utilitza CSMA/CD (*Carrier Sense Multiple Access with Collision Detection*).
   * IEEE 802.11 (Wi-Fi): utilitza CSMA/CA (*Carrier Sense Multiple Access with Collision Avoidance*).

2. **Què fa CSMA/CD quan detecta una col·lisió:**

   * Deixa de transmetre immediatament, envia un senyal de congestió (*jam signal*) perquè totes les estacions s'assabentin de la col·lisió, i espera un temps aleatori (*backoff* exponencial binari) abans de tornar a escoltar el medi i reintentar la transmissió.

3. **Per què CSMA/CA utilitza *backoff* i ACK:**

   * En xarxes sense fils (Wi-Fi) no es pot detectar una col·lisió mentre s'està transmetent. Per això s'utilitza el *backoff* aleatori per reduir la probabilitat que dues estacions transmetin alhora just quan el medi queda lliure (evitar col·lisions), i s'utilitza l'ACK (*Acknowledgment*) perquè l'emissor sàpiga amb seguretat que la trama ha arribat correctament al receptor sense col·lisions.

4. **Per què una xarxa Ethernet commutada *full-duplex* no necessita CSMA/CD:**

   * Perquè en una xarxa amb *switches* en mode *full-duplex*, cada equip té un enllaç dedicat punt a punt amb el *switch* i canals separats per enviar i rebre dades simultàniament. Això elimina el domini de col·lisió compartit, de manera que és impossible que es produeixin col·lisions.

5. **Quin problema intenta reduir RTS/CTS:**

   * Intenta reduir el problema del node ocult (*hidden node problem*), que passa quan dues estacions Wi-Fi es poden comunicar amb el mateix punt d'accés però no es senten entre elles, provocant col·lisions a l'AP.

</details>

## 1.8 Capçalera IPv4

### Activitat: capçalera IPv4

Donats els primers 20 bytes d’una capçalera IPv4:

```text
45 00 00 3C 1A 2B 40 00 40 06 00 00 C0 A8 01 0A C0 A8 01 14
```

1. Indica la versió i la longitud de la capçalera.
2. Calcula la longitud total en decimal.
3. Indica si el bit DF està activat.
4. Indica el TTL i el protocol superior.
5. Escriu les IP d’origen i de destinació en decimal.

<details><summary><strong>Veure solució</strong></summary>

Desglossem els 20 bytes de la capçalera IPv4:

* Byte 0: 45 (Versió + IHL)
* Byte 1: 00 (DSCP / ECN)
* Bytes 2–3: 00 3C (Longitud total)
* Bytes 4–5: 1A 2B (Identificació)
* Bytes 6–7: 40 00 (Flags + Fragment Offset)
* Byte 8: 40 (TTL)
* Byte 9: 06 (Protocol)
* Bytes 10–11: 00 00 (Checksum de la capçalera)
* Bytes 12–15: C0 A8 01 0A (IP d'origen)
* Bytes 16–19: C0 A8 01 14 (IP de destinació)

1. **Versió i longitud de la capçalera (Byte 45):**

   * Versió: primer dígit hexadecimal = 4 → IPv4.
   * IHL (Longitud de capçalera): segon dígit hexadecimal = 5. Com que s'expressa en paraules de 32 bits (4 bytes): $5 \times 4 = 20\text{ bytes}$.

2. **Longitud total en decimal (Bytes 00 3C):**

   * $003C_{16} = (3 \times 16^1) + (12 \times 16^0) = 48 + 12 = 60\text{ bytes}$.

3. **Estat del bit DF (*Don't Fragment*) (Bytes 40 00):**

   * El byte 40 en binari és 0100 0000.
   * Els 3 primers bits són els flags: \[Reservat = 0\] \[DF = 1\] \[MF = 0\].
   * Per tant, el bit DF **SÍ que està activat (1)**, cosa que indica que el paquet no es pot fragmentar.

4. **TTL i protocol superior:**

   * TTL (Byte 40): $40_{16} = 4 \times 16 = 64$.
   * Protocol (Byte 06): $06_{16} = 6_{10}$, que correspon a **TCP**.

5. **IP d'origen i de destinació en decimal:**

   * IP d'origen (C0 A8 01 0A):
     * C0 = $12 \times 16 = 192$
     * A8 = $10 \times 16 + 8 = 168$
     * 01 = $1$
     * 0A = $10$
     * Resultat: **192.168.1.10**
   * IP de destinació (C0 A8 01 14):
     * C0 = $192$
     * A8 = $168$
     * 01 = $1$
     * 14 = $1 \times 16 + 4 = 20$
     * Resultat: **192.168.1.20**

</details>

## 1.9 Capçalera UDP

### Activitat: capçalera UDP

Interpreta la capçalera i indica:

```text
C0 00 00 35 00 14 A1 B2
```

1. port d’origen
2. port de destinació
3. longitud total del datagrama
4. quantitat de dades transportades
5. checksum.

<details><summary><strong>Veure solució</strong></summary>

La capçalera UDP té sempre 8 bytes dividits en 4 camps de 2 bytes cadascun:

* Bytes 0–1: C0 00 (Port d'origen)
* Bytes 2–3: 00 35 (Port de destinació)
* Bytes 4–5: 00 14 (Longitud total)
* Bytes 6–7: A1 B2 (Checksum)

1. **Port d'origen (C0 00):**

   * $C000_{16} = 12 \times 16^3 = 12 \times 4096 = 49152$.

2. **Port de destinació (00 35):**

   * $0035_{16} = (3 \times 16) + 5 = 48 + 5 = 53$ (correspon al servei **DNS**).

3. **Longitud total del datagrama (00 14):**

   * $0014_{16} = (1 \times 16) + 4 = 20\text{ bytes}$.

4. **Quantitat de dades transportades:**

   * Restem els 8 bytes fixos de la capçalera UDP a la longitud total:
   * $20 - 8 = 12\text{ bytes}$ de dades.

5. **Checksum:**

   * 0xA1B2 (o A1 B2).

</details>

## 1.10 Capçalera TCP

### Activitat: capçalera TCP

Interpreta els bytes i indica:

```text
C0 00 01 BB 00 00 03 E8 00 00 07 D0 50 18 10 00 AB CD 00 00
```

1. Indica els ports d’origen i de destinació.
2. Converteix els números de seqüència i d’ACK a decimal.
3. Calcula la longitud de la capçalera.
4. Indica les flags activades.
5. Indica la mida de la finestra.

<details><summary><strong>Veure solució</strong></summary>

Desglossem els 20 bytes de la capçalera TCP:

* Bytes 0–1: C0 00 (Port d'origen)
* Bytes 2–3: 01 BB (Port de destinació)
* Bytes 4–7: 00 00 03 E8 (Número de seqüència)
* Bytes 8–11: 00 00 07 D0 (Número d'ACK)
* Byte 12: 50 (Data offset / Longitud + reservats)
* Byte 13: 18 (Flags)
* Bytes 14–15: 10 00 (Mida de la finestra / Window Size)
* Bytes 16–17: AB CD (Checksum)
* Bytes 18–19: 00 00 (Punter urgent)

1. **Ports d'origen i de destinació:**

   * Port d'origen (C0 00): $C000_{16} = 49152$.
   * Port de destinació (01 BB): $01BB_{16} = (1 \times 256) + (11 \times 16) + 11 = 256 + 176 + 11 = 443$ (correspon al servei **HTTPS**).

2. **Números de seqüència i d'ACK en decimal:**

   * Seqüència (00 00 03 E8): $3E8_{16} = (3 \times 256) + (14 \times 16) + 8 = 768 + 224 + 8 = 1000$.
   * ACK (00 00 07 D0): $7D0_{16} = (7 \times 256) + (13 \times 16) + 0 = 1792 + 208 = 2000$.

3. **Longitud de la capçalera (Byte 50):**

   * El primer dígit hexadecimal és 5. Es multiplica per 4 bytes (paraules de 32 bits):
   * $5 \times 4 = 20\text{ bytes}$ (capçalera estàndard sense opcions).

4. **Flags activades (Byte 18):**

   * Convertim 18 a binari de 8 bits: 0001 1000.
   * Segons l'ordre dels bits de flags TCP (CWR | ECE | URG | ACK | PSH | RST | SYN | FIN): 0 0 0 1 1 0 0 0.
   * Les flags activades (a 1) són **ACK** i **PSH** (Push).

5. **Mida de la finestra (10 00):**

   * $1000_{16} = 1 \times 16^3 = 4096\text{ bytes}$.

</details>

## 1.11 Exercicis hexadecimals integrats

### Activitat: integració de conceptes

Una empresa petita disposa d’una oficina principal i un magatzem situat en un altre municipi. A l’oficina hi ha ordinadors, impressores de xarxa, punts d’accés Wi-Fi, un *switch* i un *router*. Els dos centres s’han de comunicar per Internet.

1. Classifica la xarxa local de cada centre segons el seu abast geogràfic i indica quin tipus de xarxa connectarà els dos centres.
2. Dibuixa una topologia en estrella per a l’oficina i identifica el paper del *switch*, del *router* i del punt d’accés.
3. Relaciona les situacions següents amb una capa OSI: transmissió de bits per cable, adreces MAC, encaminament IP, ports TCP/UDP i accés a una aplicació web.
4. Explica per què una videotrucada pot preferir UDP, mentre que una transferència de fitxers acostuma a requerir TCP.
5. Ordena les unitats de dades quan un missatge d’una aplicació viatja per Ethernet: dades, segment, datagrama i trama.

Espai per a la resposta:

<details><summary><strong>Veure solució</strong></summary>

1. **Classificació de les xarxes:**

   * La xarxa interna de l'oficina principal i la xarxa interna del magatzem són dues xarxes LAN (*Local Area Network*), cadascuna situada dins del seu propi edifici.
   * La xarxa que connecta els dos centres a través d'Internet (en municipis diferents) és una xarxa WAN (*Wide Area Network*).

2. **Topologia en estrella per a l'oficina:**

![ra1-031](../apunts/img/ra1-031.png)

* Paper del *switch*: És el node central de la xarxa cablejada; interconnecta ordinadors, impressores, el punt d'accés i el router dins de la LAN.
* Paper del *router*: Fa de porta d'enllaç (*gateway*) entre la LAN de l'oficina i Internet (WAN) per poder arribar al magatzem.
* Paper del punt d'accés (AP): Proporciona connectivitat sense fils (Wi-Fi) integrant els dispositius mòbils a la xarxa local.

3. **Relació amb les capes del model OSI:**

   * Transmissió de bits per cable → Capa 1: Física
   * Adreces MAC → Capa 2: Enllaç de dades
   * Encaminament IP → Capa 3: Xarxa
   * Ports TCP/UDP → Capa 4: Transport
   * Accés a una aplicació web → Capa 7: Aplicació

4. **UDP vs TCP:**

   * Una videotrucada prefereix **UDP** perquè prioritza la baixa latència i la fluïdesa en temps real; és preferible perdre un petit fragment de vídeo o àudio que esperar retransmissions que congelin la conversa.
   * Una transferència de fitxers requereix **TCP** perquè prioritza la fiabilitat i la integritat de les dades; cal garantir que tots els bytes arribin complets, sense errors i en l'ordre exacte.

5. **Ordre de les unitats de dades (de l'aplicació cap al medi físic):**

   1. Dades (Capa d'Aplicació)
   2. Segment (Capa de Transport)
   3. Datagrama / Paquet (Capa de Xarxa)
   4. Trama (Capa d'Enllaç de dades)

</details>