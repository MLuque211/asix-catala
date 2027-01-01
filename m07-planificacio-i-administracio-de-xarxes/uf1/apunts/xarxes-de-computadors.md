Mòdul professional: Xarxes de computadors

# Xarxes de computadors

Apunts, procediments i activitats per a ASIX

```text
+----------+      +----------+      
|  Switch  | ---> |  Router  | ---> ( IP )
+----+-----+      +----------+      
  |  |  |
  |  |  +-----------+
  |  +-----+        |
  v        v        v
[Host]   [Host]   [Host]
```

Administració de Sistemes Informàtics en Xarxa (ASIX)

Apunts proporcionats per: Jaume Fernandez (versió 1.5)

# Com utilitzar aquests apunts

Aquest llibre combina explicacions, taules, figures, configuracions de terminal i activitats. La jerarquia visual no depèn només del color: els títols, les vores i el contrast també permeten llegir-lo correctament en escala de grisos.

> **Idea clau:** Una **idea clau** concentra el concepte imprescindible abans de continuar.

> **Activitat aplicació** Les activitats serveixen per relacionar la teoria amb una situació de xarxa realista.

> **Atenció:** La caixa d’**atenció** assenyala confusions freqüents, limitacions o comprovacions essencials.

> **Exemple: figures del material** Les figures del document original es carregaran automàticament quan les carpetes `imatges/` i `TeX_files/` siguin al mateix directori que aquest fitxer. Mentre no estiguin disponibles, es mostra un marcador de posició amb el nom de cada recurs, sense interrompre la compilació.

# Índex

* [RA1](#ra1)
* [Fonaments i arquitectura de les xarxes](#fonaments-i-arquitectura-de-les-xarxes)
  * [1.1 Introducció a les xarxes](#11-introducció-a-les-xarxes)
    * [1.1.1 Què és una xarxa de computadors?](#111-què-és-una-xarxa-de-computadors)
    * [1.1.2 Elements d'una comunicació](#112-elements-duna-comunicació)
    * [1.1.3 Breu evolució de les xarxes](#113-breu-evolució-de-les-xarxes)
  * [1.2 Elements d'una xarxa](#12-elements-duna-xarxa)
    * [1.2.1 Dispositius finals o hosts](#121-dispositius-finals-o-hosts)
    * [1.2.2 Dispositius d'interconnexió](#122-dispositius-dinterconnexió)
    * [1.2.3 Medis de transmissió](#123-medis-de-transmissió)
  * [1.3 Classificació de les xarxes](#13-classificació-de-les-xarxes)
    * [1.3.1 Segons l'abast geogràfic](#131-segons-labast-geogràfic)
    * [1.3.2 Segons la propietat o el tipus d'accés](#132-segons-la-propietat-o-el-tipus-daccés)
    * [1.3.3 Segons la topologia](#133-segons-la-topologia)
    * [1.3.4 Topologia física i topologia lògica](#134-topologia-física-i-topologia-lògica)
  * [1.4 Arquitectures de xarxa per capes](#14-arquitectures-de-xarxa-per-capes)
    * [1.4.1 Per què es divideix la comunicació en capes?](#141-per-què-es-divideix-la-comunicació-en-capes)
    * [1.4.2 Conceptes bàsics](#142-conceptes-bàsics)
    * [1.4.3 Comunicació vertical entre capes](#143-comunicació-vertical-entre-capes)
    * [1.4.4 Comunicació horitzontal entre entitats homòlogues](#144-comunicació-horitzontal-entre-entitats-homòlogues)
    * [1.4.5 Encapsulament i desencapsulament](#145-encapsulament-i-desencapsulament)
    * [1.4.6 Unitats de dades de protocol](#146-unitats-de-dades-de-protocol)
  * [1.5 Models de referència](#15-models-de-referència)
    * [1.5.1 El model OSI](#151-el-model-osi)
    * [1.5.2 Funcions dels nivells OSI](#152-funcions-dels-nivells-osi)
    * [1.5.3 El model TCP/IP](#153-el-model-tcpip)
    * [1.5.4 Correspondència entre OSI i TCP/IP](#154-correspondència-entre-osi-i-tcpip)
    * [1.5.5 Model didàctic de cinc capes](#155-model-didàctic-de-cinc-capes)
    * [1.5.6 Unitats de dades i identificadors](#156-unitats-de-dades-i-identificadors)
  * [1.6 Funcions de la capa d'accés a la xarxa](#16-funcions-de-la-capa-daccés-a-la-xarxa)
    * [1.6.1 Correspondència amb OSI i TCP/IP](#161-correspondència-amb-osi-i-tcpip)
    * [1.6.2 Separació entre MAC i PHY](#162-separació-entre-mac-i-phy)
    * [1.6.3 Funcions de la part MAC](#163-funcions-de-la-part-mac)
    * [1.6.4 Funcions de la part PHY](#164-funcions-de-la-part-phy)
    * [1.6.5 Medi compartit i medi dedicat](#165-medi-compartit-i-medi-dedicat)
    * [1.6.6 Mecanismes generals d'accés al medi](#166-mecanismes-generals-daccés-al-medi)
  * [1.7 Ethernet i IEEE 802.3](#17-ethernet-i-ieee-8023)
    * [1.7.1 Introducció a Ethernet](#171-introducció-a-ethernet)
    * [1.7.2 Part MAC d'Ethernet](#172-part-mac-dethernet)
    * [1.7.3 Part física o PHY d'Ethernet](#173-part-física-o-phy-dethernet)
    * [1.7.4 Funcionament conjunt de MAC i PHY](#174-funcionament-conjunt-de-mac-i-phy)
  * [1.8 Wi-Fi i IEEE 802.11](#18-wi-fi-i-ieee-80211)
    * [1.8.1 Introducció a les xarxes sense fil](#181-introducció-a-les-xarxes-sense-fil)
    * [1.8.2 Relació amb OSI i TCP/IP](#182-relació-amb-osi-i-tcpip)
    * [1.8.3 Arquitectura MAC–PHY de Wi-Fi](#183-arquitectura-macphy-de-wi-fi)
    * [1.8.4 Part MAC de Wi-Fi](#184-part-mac-de-wi-fi)
    * [1.8.5 Part física de Wi-Fi](#185-part-física-de-wi-fi)
    * [1.8.6 Comparació entre Ethernet i Wi-Fi](#186-comparació-entre-ethernet-i-wi-fi)
    * [1.8.7 Comparació entre CSMA/CD i CSMA/CA](#187-comparació-entre-csmacd-i-csmaca)
  * [1.9 Introducció a la capa de xarxa](#19-introducció-a-la-capa-de-xarxa)
    * [1.9.1 Funció de la capa de xarxa](#191-funció-de-la-capa-de-xarxa)
    * [1.9.2 Comunicació entre xarxes](#192-comunicació-entre-xarxes)
    * [1.9.3 Adreçament lògic](#193-adreçament-lògic)
    * [1.9.4 Encaminament](#194-encaminament)
    * [1.9.5 Paquet o datagrama](#195-paquet-o-datagrama)
  * [1.10 Protocol IPv4](#110-protocol-ipv4)
    * [1.10.1 Característiques d'IPv4](#1101-característiques-dipv4)
    * [1.10.2 Estructura de la capçalera IPv4](#1102-estructura-de-la-capçalera-ipv4)
    * [1.10.3 Camps de la capçalera](#1103-camps-de-la-capçalera)
    * [1.10.4 Fragmentació IPv4](#1104-fragmentació-ipv4)
  * [1.11 Introducció a la capa de transport](#111-introducció-a-la-capa-de-transport)
    * [1.11.1 Comunicació entre processos](#1111-comunicació-entre-processos)
    * [1.11.2 Concepte de port](#1112-concepte-de-port)
    * [1.11.3 Ports coneguts i ports efímers](#1113-ports-coneguts-i-ports-efímers)
    * [1.11.4 Concepte de socket](#1114-concepte-de-socket)
    * [1.11.5 Diferències entre TCP i UDP](#1115-diferències-entre-tcp-i-udp)
  * [1.12 Protocol UDP](#112-protocol-udp)
    * [1.12.1 Característiques d'UDP](#1121-característiques-dudp)
    * [1.12.2 Servei no orientat a connexió](#1122-servei-no-orientat-a-connexió)
    * [1.12.3 Estructura del datagrama UDP](#1123-estructura-del-datagrama-udp)
    * [1.12.4 Camps de la capçalera UDP](#1124-camps-de-la-capçalera-udp)
    * [1.12.5 Aplicacions habituals](#1125-aplicacions-habituals)
    * [1.12.6 Interpretació hexadecimal d'un datagrama UDP](#1126-interpretació-hexadecimal-dun-datagrama-udp)
  * [1.13 Protocol TCP](#113-protocol-tcp)
    * [1.13.1 Característiques de TCP](#1131-característiques-de-tcp)
    * [1.13.2 Servei orientat a connexió](#1132-servei-orientat-a-connexió)
    * [1.13.3 Establiment d'una connexió](#1133-establiment-duna-connexió)
    * [1.13.4 Números de seqüència i d'ACK](#1134-números-de-seqüència-i-dack)
    * [1.13.5 Transmissió fiable](#1135-transmissió-fiable)
    * [1.13.6 Detecció de pèrdues](#1136-detecció-de-pèrdues)
    * [1.13.7 Temporitzadors i retransmissions](#1137-temporitzadors-i-retransmissions)
    * [1.13.8 Control de flux](#1138-control-de-flux)
    * [1.13.9 Finestra lliscant](#1139-finestra-lliscant)
    * [1.13.10 Tancament d'una connexió](#11310-tancament-duna-connexió)
    * [1.13.11 Estructura de la capçalera TCP](#11311-estructura-de-la-capçalera-tcp)
    * [1.13.12 Flags TCP](#11312-flags-tcp)
    * [1.13.13 Interpretació hexadecimal d'un segment TCP](#11313-interpretació-hexadecimal-dun-segment-tcp)
  * [1.14 Encapsulament complet de les dades](#114-encapsulament-complet-de-les-dades)
    * [1.14.1 Encapsulament a l'emissor](#1141-encapsulament-a-lemissor)
    * [1.14.2 Desencapsulament al receptor](#1142-desencapsulament-al-receptor)
    * [1.14.3 Informació afegida per cada capa](#1143-informació-afegida-per-cada-capa)
    * [1.14.4 Què canvia quan el paquet travessa un router?](#1144-què-canvia-quan-el-paquet-travessa-un-router)
    * [1.14.5 Exemple complet d'una comunicació](#1145-exemple-complet-duna-comunicació)
  * [1.15 Activitats del tema](#115-activitats-del-tema)
  * [1.16 Resum](#116-resum)
    * [1.16.1 Idees que cal recordar](#1161-idees-que-cal-recordar)
    * [1.16.2 Taula d’equivalències OSI–TCP/IP](#1162-taula-dequivalències-ositcpip)
    * [1.16.3 Mapa de protocols, estàndards i codificacions](#1163-mapa-de-protocols-estàndards-i-codificacions)
    * [1.16.4 Vocabulari essencial](#1164-vocabulari-essencial)


# RA1

## Fonaments i arquitectura de les xarxes

> **Objectius d'aprenentatge** En acabar aquest capítol, hauries de ser capaç de:
>
> * identificar els elements fonamentals d'una xarxa de computadors i la funció dels principals dispositius d'interconnexió
> * classificar xarxes segons l'abast geogràfic, el tipus d'accés i la topologia
> * explicar com es comparteix un medi de transmissió i relacionar els mecanismes d'accés amb Ethernet
> * descriure les capes dels models OSI i TCP/IP, i situar-hi IP, UDP i TCP
> * interpretar, de manera bàsica, l'encapsulament de dades i les capçaleres IP, UDP i TCP.

### 1.1 Introducció a les xarxes

#### 1.1.1 Què és una xarxa de computadors?

Una xarxa és un conjunt de dispositius connectats entre ells a través d'un medi, que intercanvien informació, comparteixen recursos i poden brindar serveis si és necessari. Aquesta xarxa està formada per un element emissor, un element receptor i un medi de transmissió a través del qual circula la informació. Avui dia no es pot concebre que una empresa pugui treballar de forma normal si hi ha una fallada en les seves comunicacions de xarxa. Les infraestructures de xarxa s'han convertit en un punt neuràlgic per la gran quantitat de dades que absorbeixen.

La idea de les xarxes i dels seus protocols és la de comunicar. El seu objectiu és aconseguir que la xarxa sigui funcional.

#### 1.1.2 Elements d'una comunicació

> **Idea clau:** Una xarxa només funciona correctament quan coincideixen tres elements: dispositius capaços d'emetre i rebre, un medi de transmissió i un conjunt de protocols que estableixen com s'intercanvia la informació.

#### 1.1.3 Breu evolució de les xarxes

L'origen de les xarxes d'ordinadors és quasi tant antic com el dels propis ordinadors. Una de les primeres grans xarxes va ser ARPANET. Teoritzada els anys 60 tenia com a objectiu la unió de diferents sistemes informàtics d'organitzacions nord-americanes. Les bases de la seva funcionalitat era:

* Implementar un sistema de comunicacions descentralitzat on poguessin existir múltiples camins entre dos punts.
* La segmentació dels missatges en fraccions que poguessin seguir camins diferents

La xarxa hauria de ser capaç de mantenir la comunicació encara que un segment fallés. Alhora que es dissenyava ARPANET, la Universitat de Hawai va idear un mecanisme per mantenir connectades diferents persones i centres disseminats entre el gran nombre d'illes de l'arxipèleg sense necessitat d'utilitzar un medi tipus punt a punt com ho feia ARPANET. La van anomenar ALOHANET.

### 1.2 Elements d'una xarxa

Per a que dos ordinadors puguin intercanviar informació, és necessari que existeixin uns elements que la transportin des de l'equip origen al destí. Si desitgem permetre la comunicació entre varis ordinadors, necessitem connectar-los a una xarxa de transmissió de dades, com es mostra en la figura 1.

![ra1-001](./img/ra1-001.png)

> **Idea clau:** En una comunicació hi intervenen dispositius finals o *hosts*, elements d'interconnexió i un medi que transporta el senyal. Cada component resol una part diferent del recorregut de les dades.

#### 1.2.1 Dispositius finals o hosts

També anomenats terminals o dispositius finals. Son aquells dispositius amb els que l'usuari final interactua. Un terminal és l'origen i el destí d'un missatge transmès per la xarxa.

#### 1.2.2 Dispositius d'interconnexió

Es correspon amb el conjunt d'elements físics que fan possible la comunicació entre el terminal emissor i el receptor. Aquests dispositius són:

* **Router** Dispositiu encarregat d'interconnectar diferents xarxes.

* **Switch** Dispositiu encarregat d'interconnectar dispositius dins una mateixa xarxa de manera que el transit viatja únicament d'emissor a receptor.

* **Hub** Dispositiu encarregat d'interconnectar dispositius dins una mateixa xarxa de manera que el transit viatja des de l'emissor a tota la resta d'equips de la xarxa.

* *Bridge* Dispositiu que interconnecta **dos segments** de xarxa.

* *Punt d'accés inalàmbric* Dispositiu que d'encarrega de transformar la senyal elèctrica que li arriba a través d'un cable de xarxa en senyals electromagnètiques o ones de ràdio per tal de poder aconseguir una senyal inalàmbrica.

* *Firewall* Dispositiu encarregat de filtrar el transit de xarxa per tal d'aconseguir que certa comunicació es pugui produïr.

* *Modem* Dispositiu capaç de transformar senyal de comunicació digital a senyal analògic i viceversa per tal que es puguin transmetre en un canal analògic de comunicació.

#### 1.2.3 Medis de transmissió

La comunicació a través d'una xarxa és transportada per un medi. El medi proporciona el canal pel qual viatja el missatge des de l'origen fins al destí.

Els medis els podem dividir en els **medis guiats**, com ara els cables de coure o la fibra, i els **medis no guiats**, com ara les ones de ràdio.

### 1.3 Classificació de les xarxes

#### 1.3.1 Segons l'abast geogràfic

Les xarxes en funció de l'àmbit de cobertura geogràfic que cobreixen es poden classificar en LAN, MAN o WAN.

* **LAN:** Una **LAN** o *Local Area Network* és un sistema de comunicacions constituït per un hardware (cablejat, terminals, servidors) i un software que (accés al medi, gestió de recursos, intercomunicació,...) que es distribueixen per una extensió limitada (planta d'un edifici, grup d'edificis,...) en el que existeixen una sèrie de recursos compatibles (discos, impressores, bases de dades, ...) als que tenen accés els usuaris per compartir informació de treball.

* **MAN:** Una xarxa **MAN** (*Metropolitan Area Network*) és una xarxa intermitja entre una LAN i una WAN, cobreix l'entorn d'una gran ciutat i utilitza tècniques mixtes. Les tecnologies més utilitzades són **SMDS** (*Switched Multi-Megabit Data Service*) i **FDDI** (*Fiber Distribute Data Interface*). La que es fa servir a Europa és la segona.

  **FDDI** en el seu estàndard **IEEE 802.8** que defineix que la xarxa ha d'estar formada per un doble anell de fibra òptica, cada un amb un sentit diferent per la transmissió, La velocitat de transmissió és de 100 Mbps.

  Cada anell pot incloure fins a 500 nodes. Els nodes poden estar separats fins a 2 km, cada anell pot tenir fins a 100km de diàmetre (200 km en total).

  Equips crítics poden estar connectats als dos anells, aconseguint una velocitat de comunicació de 200Mbps.

* **WAN:** Les xarxes **WAN** (*Wide Area Network*) son xarxes que no tenen una cobertura amb un límit definit.

  Aquestes xarxes no tenen una tecnologia específica i estan formades per moltes xarxes amb tecnologies diferents interconnectades entre elles.

  Per aprofitar millor els recursos aquestes xarxes acostumen a ser de tipus commutació de paquets. Per exemple, internet és una xarxa WAN, amb cobertura mundial, que utilitza el protocol IP.

#### 1.3.2 Segons la propietat o el tipus d'accés

Les xarxes corporatives sovint tenen casos en el que coexisteixen dins la mateixa diferents sistemes informàtics que sovint poden ser incompatibles entre ells.

Aquests sistemes requereixen d'una xarxa per la seva interconnexió, una LAN o una WAN, de manera que es doni accés a tots els usuaris als diferents serveis proporcionats.

Sorgeix la necessitat de crear una xarxa corporativa i es plantegen almenys tres alternatives:

* **Xarxa pública:** Un element essencial en qualsevol xarxa de comunicacions és el medi de transmissió, que serveix per enllaçar els diversos sistemes a comunicar. Aquests medis habitualment son proporcionats pels operadors amb llicència de cada país. A Espanya podiem trobar la xarxa Iberpac, que posteriorment amb l'auge de les connexions a internet va evolucionar a InfoVia, ja que aquesta última a l'operar amb TCP/IP possibilitava l'accés a internet.

  Aquesta solució consisteix en oferir a tothom les mateixes opcions, cosa que en un principi no és aconsellable ja que les necessitats de cada usuari son diferents. En funció de les tarifes aquesta pot ser una opció interessant des del punt de vista econòmic, però res més. L'usuari només ha de pagar però estarà obligat a adaptar-se als serveis que li ofereix l'operador. La gestió de la xarxa la fa el propi operador i l'usuari no tindrà cap control sobre la mateixa. És una situació de dependència absoluta, afectant qualsevol caiguda de la xarxa a tots els usuaris.

* **Xarxa privada:** Per xarxa privada entenem aquella que, si bé es poden fer ús de certs elements proporcionats pels operadors, la gran part dels seus elements son privats i, sobretot, la gestió i control es realitza pel propi usuari.

  A diferència d'una xarxa pública és l'usuari qui en tot moment disposa dels recursos de la xarxa per al seu ús exclusiu i és l'encarregat dels aspectes relacionats amb la gestió i administració de la mateixa.

  La solució de xarxa privada per a implantar una xarxa corporativa basada en la utilització de la tècnica de paquets/trames/cel·les(X.25,IP,FR o ATM) de manera individual.

  Aquesta solució té com avantatge principal el fet que és una solució feta a mida i escollida per a complir tots els requisits necessaris.

* **Xarxa privada virtual:** La solució de **VPN** consisteix bàsicament en compartir els recursos de transmissió i commutació (enllaços i nodes) per tal que d'aquesta manera l'usuari es pugui beneficiar d'un cost inferior.

  En definitiva, part dels recursos de la xarxa pública es reserven per l'ús exclusiu d'un determinat usuari tenint el control de la xarxa l'operador.

#### 1.3.3 Segons la topologia

Aquesta classificació té en compte l'arquitectura de la xarxa, és a dir, la forma en la que s'interconnecten els diferents nodes o usuaris de la xarxa:

* **Bus:** Utilitza un únic cable per a connectar els equips. Aquesta configuració és la que requereix menys cable, però té l'inconvenient de que, si falla algun enllaç, tots els nodes queden aïllats.

* **Estrella:** Els equips es connectaran a un node central amb funcions de distribució,commutació i control. Si el node falla, quedarà inutilitzada tota la xarxa; si és un node dels extrems, només aquest node quedarà aïllat. Normalment, el node central no funciona com a estació, sinó que més bé sol tractar-se de dispositius específics.

* **Anell:** Tots els nodes estan connectats a una única via amb els seus extrems units. DE la mateixa manera que passa amb la topologia en bus, si hi ha una fallada en algun enllaç, la xarxa deixa de funcionar completament.

* **Doble anell:** Similar a la topologia d'anell però en aquest cas afegeix un segon anell que pot fer les funcions de línia de backup o treballar en direcció contrària al primer anell.

* **Arbre:** És una forma de connectar nodes com una estructura jerarquitzada. Aquesta topologia és la menys utilitzada, i es prefereix la topologia irregular, ja que la fallada d'un node o un enllaç deixa a conjunts de nodes incomunicats entre sí.

* **Malla:** És una interconnexió total de tots els nodes, amb l'avantatge de que , si una ruta falla, es pot seleccionar una altra alternativa. Aquest tipus de xarxa és més costosa de construir, ja que fa falta més cable.

* **Connexió total:** Tots els nodes estan connectats directament amb tots els altre nodes. És la xarxa més ràpida, ja que el medi no és compartit, però alhora és la més costosa de totes ja que calen molts més dispositius de xarxa i cablatge.

* **Intersecció d'anell:** Varis anells connectats per nodes comuns. L'inconvenient d'aquesta topologia és que, si fallen els nodes comuns dels anells, tota la xarxa deixarà de funcionar.

* **Mixte:** Cada node ha d'estar connectar, com a mínim, per un enllaç, però no existeixen més restriccions. Aquesta topologia és la més utilitzada en xarxes que ocupen zones geogràfiques amplies. Aquesta topologia permet la recerca de rutes alternatives quan hi ha alguna fallada en els enllaços.

![ra1-002](./img/ra1-002.png)

**Figura 1.2.** *Exemples de topologies de xarxa*

> **Exemple: decisió de topologia** Una aula d'informàtica moderna acostuma a utilitzar una topologia en estrella: cada equip es connecta a un *switch*. Això facilita l'ampliació de la xarxa i limita l'efecte d'una avaria de cable a l'equip afectat.

#### 1.3.4 Topologia física i topologia lògica

La topologia d'una xarxa de comunicació té a veure amb la manera en la qual estan connectats els equips, la qual cosa també determina la forma en la qual la informació s'hi envia. Per exemple, en una topologia en bus o anell, la informació s'envia a tots els equips, mentre que en altres topologies la informació es pot enviar només al destinatari, potser travessant equips intermedis. En una topologia en estrella, per exemple, l'equip que funciona en el centre de l'estrella ha de saber on estan connectats la resta d'ordinadors, ja que ha de decidir per on enviar la informació per a que arribi al destinatari correcte. No obstant això, per a simplificar els mecanismes de comunicació, aquest equip simplement pot enviar els missatges que li arriben a tots els equips, per la qual cosa la topologia de la xarxa segueix sent en estrella, encara que l'envio dels missatges es realitza com si fos en bus.

### 1.4 Arquitectures de xarxa per capes

#### 1.4.1 Per què es divideix la comunicació en capes?

Hem vist fins ara la necessitat de les xarxes telemàtiques i els requisits elementals que han d'oferir als usuaris. Ara veurem els nivells, les funcions i els serveis d'una arquitectura estructurada.

Aquesta arquitectura sorgeix per la necessitat, en un entorn de diverses xarxes, fabricants d'equips i operadors, d'una estandardització que posés tot en comú. Neix així el model per a la *Interconnexió de Sistemes Oberts (Open Systems Interconnection)* o **model OSI**.

Una arquitectura estructurada té la funció de dividir el complex procés de la comunicació digital en diferents capes independents i ordenades.

Cada capa té una missió específica i només es comunica amb la capa immediatament superior i la inferior. Això permet que qualsevol fabricant de programari o maquinari pugui dissenyar una tecnologia (com un cable, un navegador web o un router) sabent que serà compatible amb la resta del món.

#### 1.4.2 Conceptes bàsics

Per entendre la filosofia d'un arquitectura per nivells com és l'OSI, haurem de veure diferents termes:

* **Model:** Marc o entorn d'actuació en el qual es defineixen una estructura i unes funcions aplicables al procés lògic d'un sistema de comunicacions.

  En el model OSI les tasques es divideixen en set parts, mòduls, nivells o capes, amb les següents premises:

  1. Cada nivell realitza unes tasques úniques i específiques, i ha de ser creat quan es necessiti un grau diferents d'abstracció
  2. Tot nivell té coneixement dels nivells immediatament adjacents, i únicament d'aquests.
  3. Tot nivell fa ús dels serveis del nivell immediatament anterior, i dóna serveis al nivell immediatament posterior.
  4. Els serveis d'un nivell determinat son independents de la seva implementació pràctica.

* **Sistema:** Conjunt d'un o més ordinadors, perifèrics, software, etc...que conformen un tot capaç de realitzar el processament i/o transferència d'informació.

* **Nivell:** Un nivell està constituït per un entitat que agrupa un conjunt de funcions que proporcionen serveis específics que faciliten la comunicació. Cada nivell (N) rep els serveis del nivell inferior (N-1) i en proporciona al nivell superior (N+1). Les interaccions entre nivells s'anomenen **primitives**, i es fan servir sota la forma de: peticions (*request*), indicacions (*indications*), respostes (*response*) i confirmacions (*confirm*).

#### 1.4.3 Comunicació vertical entre capes

Hi ha d'haver un acord sobre com passar les dades entre els diferents nivells, ja que tots ells intervenen en l'enviament de les dades des de l'aplicació fins a l'equip remot. Per això, els nivells superiors confien en els inferiors per a transmetre les dades a través de la xarxa. Les dades són passades de forma descendent des dels nivells superiors als inferiors, fins a arribar al mes abaix, nivell físic , que és l'encarregat d'enviar-los a través de la xarxa. A l'arribar a l'altre extrem es segueix el camí contrari passant des del nivell més baix, fins al nivell més alt.

#### 1.4.4 Comunicació horitzontal entre entitats homòlogues

Cada protocol es comunica amb el seu homòleg *(peer)*, entenent per *peer* una implementació del mateix protocol en el nivell equivalent sobre el sistema remot. Per exemple, el protocol de transferència de fitxers és el *peer* d'un protocol de transferència de fitxers del sistema remot.En definitiva, a cada protocol només li interessa la comunicació amb el seu *peer* de l'equip remot i és aliè a tot el que succeeix en la resta de nivells.

#### 1.4.5 Encapsulament i desencapsulament

Quan una aplicació vol enviar informació, les dades baixen per la pila de protocols. Cada capa rep la unitat de dades de la capa superior, hi afegeix la informació de control que necessita i la lliura a la capa inferior. Aquest procés s'anomena **encapsulament**.

De manera simplificada, el procés és el següent:

$$
\text{Dades d'aplicació} \rightarrow \text{segment o datagrama} \rightarrow \text{paquet} \rightarrow \text{trama} \rightarrow \text{bits o símbols}
$$

Per exemple, TCP afegeix ports i números de seqüència; IP afegeix les adreces IP d'origen i de destinació; i Ethernet afegeix les adreces MAC i un camp de comprovació d'errors.

Al dispositiu receptor es produeix el procés contrari, anomenat **desencapsulament**. Cada capa interpreta i elimina la seva capçalera, comprova la informació de control corresponent i entrega les dades a la capa superior fins que arriben a l'aplicació destinatària.

> **Idea clau:** L'encapsulament no modifica la finalitat de les dades: hi afegeix informació perquè cada capa pugui transportar-les, identificar-ne el destinatari i comprovar-les.

#### 1.4.6 Unitats de dades de protocol

La informació que tracta cada capa rep el nom genèric de **PDU (*Protocol Data Unit*)**. El nom concret depèn de la capa i del protocol utilitzat.

**Taula 1.1.** *Unitats de dades de protocol*

| Capa | PDU habitual | Exemple |
| :---: | :---: | :---: |
| **Aplicació** | Dades o missatge | Petició HTTP, consulta DNS o missatge de correu. |
| **Transport** | Segment o datagrama | Segment TCP o datagrama UDP. |
| **Xarxa** | Paquet o datagrama | Paquet IPv4 o IPv6. |
| **Enllaç de dades** | Trama | Trama Ethernet o trama Wi-Fi. |
| **Física** | Bits o símbols | Senyals elèctrics, òptics o radioelèctrics. |

Una PDU d'una capa es converteix en les dades de la capa immediatament inferior. Així, un segment TCP és transportat dins del camp de dades d'un paquet IP, i aquest paquet IP és transportat dins del camp de dades d'una trama Ethernet.

### 1.5 Models de referència

#### 1.5.1 El model OSI

El model OSI de ISO (*International Standardization Organization*) apareix l'any 1984 com a necessitat d'interconnectar xarxes de diversa procedència i fabricants cada un amb els seus protocols.

Es tracta d'un model teòric i no s'ha arribat a implementar a nivell productiu, però ha estat la base per la definició d'altres models de comunicació.

El model OSI està compost per 7 nivells o capes, cada un d'ells amb una funcionalitat, per permetre la interconnexió de sistemes heterogenis.

> **Idea clau:** El model OSI és un model de referència: separa la comunicació en capes perquè cada funció es pugui estudiar, implementar i substituir amb més independència.

Aquest model no és en si mateix una arquitectura de xarxa ja que no especifica de forma exacta els serveis i protocols que es faran servir a cada nivell, sinó que indica la funcionalitat de cada un d'ells. La ISO però sí que ha generat normes per la majoria de nivells.

#### 1.5.2 Funcions dels nivells OSI

Els 7 nivells que trobem en el model OSI són:

**Taula 1.2.** *Nivells del model OSI i funció principal*

| Nivell | Funció principal |
| :---: | :--- |
| **7 - Aplicació** | Serveis de xarxa accessibles per a les aplicacions. |
| **6 - Presentació** | Representació, codificació i interpretació de les dades. |
| **5 - Sessió** | Gestió dels diàlegs entre aplicacions. |
| **4 - Transport** | Comunicació d'extrem a extrem i integritat dels missatges. |
| **3 - Xarxa** | Adreçament lògic i encaminament. |
| **2 - Enllaç de dades** | Accés al medi, trames i detecció d'errors locals. |
| **1 - Físic** | Senyals, connectors i transmissió de bits. |

Els tres primers nivells estan orientats a la comunicació de dades (accés de l'usuari). El quart al transport extrem a extrem de la informació i els tres superiors a l'aplicació.

El model OSI consta de set nivells i defineix cada un d'ells, però no normalitza cap protocol; els protocols utilitzats son posteriors. Cada nivell agrupa una sèrie de funcions requerides per comunicar sistemes i s'estructuren de forma jeràrquica, on cada capa es recolza en l'anterior, realitza la seva funció i ofereix un servei a la capa superior.

Cada nivell no defineix un únic protocol, defineix una funció de comunicació de dades que pot ser implementada per varis protocols.

**Nivell 1 — Físic**

El nivell més baix de la pila OSI. Aquest nivell defineix el format elèctric, lògic i temporal de la unitat d'informació i assegura la independència del nivell d'enllaç de la tecnologia del medi de transmissió.

A nivell físic la unitat d'informació és el bit. El format ha de definir-se de manera que es pugui transferir informació (bit) entre dos terminals físics de la xarxa.

A nivell lògic es definirà la codificació de la informació binària. Exemple de codificació: Manchester

A nivell temporal s'estableix durada de la codificació d'aquests bits dins la transmissió de la informació

A nivell elèctric defineix el nivell elèctric de les senyals a utilitzar en la transmissió de les dades.

**Nivell 2 — Enllaç de dades**

El nivell d'enllaç realitza el servei d'enllaç de dades, generant un canal lògic, independent del medi físic, per la transmissió de missatges. És tasca d'aquesta capa formatar el missatge (delimitadors, camps de control i direccionament, bits de redundància, camps d'informació) i determinar les accions a realitzar en cas de rebre un missatge erroni.

A nivell de LAN és també feina d'aquest nivell el control d'accés al medi i la capacitat de direccionament. En les LAN el medi de transmissió és compartit i per tant cal establir un mètode de control que asseguri que mentre un equip està comunicant la resta no ho farà. El fet que hagi de tenir control d'accés al medi fa que aquest nivell es divideixi en dos subnivells:

* **Subnivell d'accés al medi (MAC)** (control d'accés al medi)
* **Subnivell de control d'enllaç lògic (LLC)** (control de la connexió)

**Subnivell MAC** El subnivell MAC es troba just per sobre el nivell físic, i dóna al subnivell LLC un medi aparentment únic per tal de crear una connexió lògica amb l'equip receptor.

**Subnivell LLC** Aquesta subcapa s'encarrega de garantir la comunicació entre emissor i receptor sense errors de les trames construïdes amb la informació rebuda des de la capa de xarxa. Proporciona tres tipus de serveis:

* Servei sense connexió i sense confirmació
* Servei amb connexió i sense confirmació
* Servei amb connexió

En els dos primers s'envien les dades sense haver establert una connexió entre emissor i receptor, de manera que si es produeix un error seran les capes superior les que demanaran una retransmissió per corregir-lo. Aquest servei es diu **servei no orientat a connexió**.

**Nivell 3 — Xarxa**

La funció d'aquest nivell és donar eines per establir, mantenir i tancar connexions a través d'una xarxa on existeixi una malla de composta d'enllaços i nodes.

És el responsable de les funcions de conmutació i encaminament de la informació. Proporciona els procediments precisos i necessaris per l'intercanvi de dades entre origen i destí, per tant és necessari que conegui la topologia de la xarxa, amb l'objectiu de donar la ruta més adequada.

**Nivell 4 — Transport**

Efectua la transferència de dades entre entitats de sessió.

La seva missió bàsica és la d'optimitzar els serveis a nivell de xarxa i corregir les possibles deficiències en la qualitat del servei. Proporciona els procediments de transport, independentment de la xarxa o el suport físic utilitzat.

**Nivells OSI orientats a l'aplicació:** Són els tres últims nivells de la pila OSI. Fins al nivell 4, transport, s'ha garantit el de dades d'extrem a extrem. En funció de l'aplicació que estigui corrent l'equip emissor, s'encarregarà de sol·licitar els serveis als nivell inferiors.

**Nivell 5 — Sessió**

Aquest nivell és l'encarregat de fer un mapeig entre l'adreça de sessió cap a l'usuari amb les adreces de transport orientades a la xarxa. Gestiona i sincronitza les dades intercanviades entre els usuaris d'una sessió.

**Nivell 6 — Presentació** 

És el responsable de que la informació s'entregui al procés d'aplicació de manera que pugui ser entesa i utilitzada.

A través d'aquest nivell el processos d'aplicació adquireixen independència de la representació de les dades, incloent en el seu entorn les possibles transformacions de codis i la selecció de sintaxis.

**Nivell 7 — Aplicació** 

Al ser el nivell més alt de model aquest nivell és el d'accés a l'entorn OSI i per tant no interactua amb un nivell superior

La seva funció és proporcionar procediments que permetin als usuaris executar comandes relatives a les seves pròpies aplicacions. El processos de les aplicacions es comuniquen entre ells a través d'aquest nivell. La transferència de fitxers és una de les aplicacions més comuns d'aquest nivell.

#### 1.5.3 El model TCP/IP

El model TCP/IP és la traducció pràctica i real del model teòric OSI. Mentre que el model OSI es va dissenyar com un marc conceptual de 7 capes per descriure idealment el funcionament de qualsevol xarxa, el model TCP/IP va néixer de la pràctica directa durant la creació d'ARPANET i s'ha convertit en l'arquitectura de l'Internet actual. La diferència principal rau en la simplicitat: TCP/IP redueix l'estructura a només 4 capes, fusionant les funcions d'aplicació, presentació i sessió de l'OSI en una única capa d'Aplicació, i unint l'enllaç de dades i el medi físic en la capa d'Accés a la Xarxa. D'aquesta manera, el model TCP/IP optimitza el procés d'encapsulació, sacrificant el detall teòric a canvi d'una eficiència total que fa possible la comunicació global d'avui en dia.

El conjunt de protocols TCP/IP, és un estàndard *de facto* per a la interconnexió de xarxes de dades basades en la conmutació de paquets. La raó és la seva flexibilitat i experiència, avalada per la seva aplicació a Internet i en les seves xarxes predecessores.

Alguns dels protocols que s'utilitzen en el model TCP/IP són:

* **TCP:** lliurament de segments, o paquets, amb control de flux, detecció d'errors i orientat a connexió.
* **IP:** encaminament i adreçament de paquets a través de diferents xarxes de forma no fiable.
* **UDP:** entrega de datagrames en xarxes no orientades a connexió
* **ICMP:** supervisa enllaços i hosts. Indica que un extrem és accessible i està viu.
* **ARP:** associa adreces físiques (MAC) i adreces IP
* **DHCP:** assigna de manera dinàmica adreces IP a hosts
* **TELNET:** connexió a una aplicació remota des d'un procés o terminal
* **FTP:** transferència de fitxers
* **SMTP:** aplicació de correu electrònic
* **RPC:** permet la crida a procediments remots com si fóssin locals
* **NFS:** arxius distribuits
* **X-WINDOWS:** ús de finestes i interfícies d'usuari des d'una estació de treball
* **SNMP:** gestió de xarxa

El protocol bàsic a nivell 3, xarxa, és l'IP. A nivell de transport, nivell 4, el protocol més important és TCP, tot i que UDP és molt utilitzat.

![ra1-003](./img/ra1-003.png)

La pila TCP/IP es divideix en 4 capes organitzades de manera jeràrquica. Cadascuna té una missió específica per garantir que les dades arribin correctament des de l'aplicació d'un dispositiu fins a un altre a través de la xarxa.

A continuació veurem les quatre capes del model TCP/IP des de la superior, la més propera a l'aplicació, fins a la inferior, la més propera al món físic.

* **Capa d'Aplicació:** És la capa superior on es creen les dades i la interfície amb la qual interactuen els programes de l'usuari. Agrupa les funcions de les capes d'Aplicació, Presentació i Sessió del model OSI. Defineix els protocols que utilitzen les aplicacions per intercanviar dades a través de la xarxa.

* **Capa de Transport:** Gestiona la comunicació d'extrem a extrem entre els dos dispositius. Rep les dades de la capa d'aplicació, les divideix en fragments més petits i s'assegura que arribin a l'aplicació correcta del destí utilitzant números de ports.

  Controla el flux de dades, gestiona els errors de transmissió i decideix el tipus de connexió a utilitzar.

* **Capa d'Internet (o xarxa):** S'encarrega d'estructurar els segments de transport en paquets i de buscar la millor ruta lògica perquè viatgin a través de diferents xarxes interconnectades fins a arribar al seu destí.

  La seva principal funció és l'adreçament lògic i l'encaminament (*routing*). És independent de la tecnologia utilitzada, és a dir no li importa el tipus de medi físic que s'utilitzi.

* **Capa d'accés a la xarxa:** Defineix com s'han de transmetre físicament les dades a través del medi utilitzat. Enllaça el programari del protocol amb el maquinari real del dispositiu. Agrupa les capes d'Enllaç de dades i Física del model OSI.

  Converteix els paquets IP en trames de bits (0s i 1s) i els transmet mitjançant senyals elèctrics, lumínics o d'ones segons el cable o targeta de xarxa.

#### 1.5.4 Correspondència entre OSI i TCP/IP

![ra1-004](./img/ra1-004.png)

Els models OSI i TCP/IP descriuen el mateix procés de comunicació, però agrupen les funcions de manera diferent. OSI divideix la comunicació en set capes i és especialment útil com a model de referència. TCP/IP utilitza una estructura més compacta i està relacionat directament amb els protocols d'Internet.

**Taula 1.3.** *Correspondència entre els models OSI i TCP/IP*

| Model OSI | Model TCP/IP | Funció principal |
| :---: | :---: | :--- |
| **7 Aplicació, 6 Presentació i 5 Sessió** | Aplicació | Serveis de xarxa, representació de dades i gestió del diàleg entre aplicacions. |
| **4 Transport** | Transport | Comunicació entre processos, ports, fiabilitat i control de flux. |
| **3 Xarxa** | Internet | Adreçament lògic i encaminament entre xarxes. |
| **2 Enllaç i 1 Física** | Accés a la xarxa | Trames, adreces MAC, accés al medi i transmissió del senyal. |

> **Atenció:** Un protocol no "pertany" exclusivament a un model. Per exemple, IPv4 es pot situar a la capa 3 d'OSI i a la capa d'Internet de TCP/IP. Ethernet correspon a les capes 1 i 2 d'OSI i a la capa d'accés a la xarxa de TCP/IP.

#### 1.5.5 Model didàctic de cinc capes

Per estudiar les xarxes en aquest llibre utilitzarem una pila didàctica de cinc capes. Manté les capes d'aplicació, transport i xarxa, però separa la capa d'accés a la xarxa de TCP/IP en dues parts: enllaç de dades i física.

1. **Aplicació:** proporciona serveis de xarxa als programes de l'usuari.
2. **Transport:** comunica processos mitjançant ports i, segons el protocol, aporta fiabilitat.
3. **Xarxa:** identifica els dispositius amb adreces IP i encamina paquets entre xarxes.
4. **Enllaç de dades:** crea trames, utilitza adreces MAC i controla l'accés al medi.
5. **Física:** representa la informació amb senyals i la transmet pel medi.

Aquesta divisió facilita l'estudi d'Ethernet i Wi-Fi, perquè permet distingir clarament la part **MAC**, relacionada amb les trames i l'accés al medi, de la part **PHY**, relacionada amb el senyal i el medi físic.

#### 1.5.6 Unitats de dades i identificadors

Cada capa utilitza un tipus d'identificador diferent perquè resol una pregunta diferent de la comunicació.

**Taula 1.4.** *Unitats de dades i identificadors principals*

| Capa | PDU | Identificador | Pregunta que resol |
| :---: | :---: | :---: | :--- |
| **Aplicació** | Dades | Nom, recurs o servei | Quin servei o recurs es vol utilitzar? |
| **Transport** | Segment/datagrama | Port | A quin procés s'han d'entregar les dades? |
| **Xarxa** | Paquet | Adreça IP | A quin dispositiu o xarxa remota han d'arribar? |
| **Enllaç** | Trama | Adreça MAC | A quina interfície del següent enllaç s'ha d'entregar? |
| **Física** | Bits/símbols | Senyal i canal | Com es representa i es transmet físicament la informació? |

### 1.6 Funcions de la capa d'accés a la xarxa

#### 1.6.1 Correspondència amb OSI i TCP/IP

En el model TCP/IP, la capa d'accés a la xarxa agrupa les funcions de les capes d'Enllaç de dades i Física del model OSI.

#### 1.6.2 Separació entre MAC i PHY

La capa d'accés a la xarxa es pot entendre com la combinació de dues parts complementàries:

* **MAC (*Media Access Control*):** decideix com es forma una trama, quines adreces utilitza, com es detecten errors i quan es pot accedir al medi.
* **PHY (*Physical Layer*):** converteix la seqüència de dades en símbols i senyals que es poden transmetre per coure, fibra òptica o ràdio.

$$
\text{Paquet IP} \rightarrow \text{MAC: trama i accés al medi} \rightarrow \text{PHY: símbols i senyal} \rightarrow \text{medi}
$$

> **Idea clau:** La MAC determina **què s'envia, a qui i quan**; la PHY determina **com es transmet físicament**.

#### 1.6.3 Funcions de la part MAC

* Estructura de la trama Ethernet.
* Ús d'adreces MAC.
* Detecció d'errors.
* Accés al medi compartit.

#### 1.6.4 Funcions de la part PHY

* Tipus de cable i connectors.
* Velocitat de transmissió.
* Codificació del senyal.
* Distància màxima.
* Transmissió elèctrica o òptica.

#### 1.6.5 Medi compartit i medi dedicat

En les xarxes locals el medi de comunicació és compartit per tots els usuaris de la xarxa i per tant cada equip haurà d'aconseguir obtenir el control del mateix de manera exclusiva per tal de poder transmetre la informació.

En un **medi dedicat**, l'enllaç és utilitzat exclusivament pels dos extrems que hi estan connectats. És el cas habitual d'un ordinador connectat a un port d'un *switch*: cada enllaç constitueix un canal independent i pot funcionar en *full-duplex*, és a dir, transmetre i rebre simultàniament.

En un medi compartit, diversos equips competeixen pel mateix canal i cal un mecanisme d'accés al medi. En un medi dedicat no hi ha aquesta competició entre els dispositius de l'enllaç, de manera que s'eviten les col·lisions pròpies de l'Ethernet compartit.

#### 1.6.6 Mecanismes generals d'accés al medi

Existeixen tres procediments bàsics per gestionar aquest accés al medi per part del equips i que la comunicació pugui ser efectiva. Aquests procediments són:

* **Procediment de selecció**
* **Procediment de reserva**
* **Procediment de disputa**

Anem a veure cada un d'ells amb més detall:

* **Procediment de selecció:** En aquest procediment un usuari és seleccionat per transmetre i pren el control del medi fins que acaba la transmissió. Aquesta assignació no es fa per temps sinó per torn. Sovint hi ha un mòdul que centralitza el procés de selecció de l'equip que ha de transmetre (control d'accés centralitzat), i quan el medi queda lliure en selecciona un altre per a que comenci a transmetre.

  El control d'accés centralitzat per seleccionar l'equip que transmetrà pot fer servir les tècniques de sondeig, *daisy chaining* i peticions independents. Ens centrarem en l'estudi de la tècnica del sondeig.

  En la tècnica del **sondeig** es selecciona un usuari enviant-li la seva adreça a ell i a tots els demés usuaris de la xarxa. Aquest pren el control del canal fins que acaba de transmetre, moment en el qual avisa al controlador per a que seleccioni a algú altre.

  La selecció es pot fer segons aquests mètodes:

  * **Llista:** En aquest mètode el controlador té una llista de tots els usuaris de la xarxa i els va seleccionant per ordre de la llista fins que arriba al final, moment en el qual torna a començar pel principi de la llista. Es poden repetir adreces d'usuaris per tal de jugar amb prioritats d'accés.
  * ***Hub-polling:*** El controlador només inicia i reinicia el procés de selecció un cop ha finalitzat. Cada equip té l'adreça de l'equip següent al que haurà de passar la selecció del medi. Quan el primer acaba de transmetre, el control passa al següent usuari. L'últim usuari avisa al controlador que el procés de selecció ha finalitzat i el controlador reiniciarà el procés.
  * **Pas de testimoni:** Utilitzat principalment en xarxes d'anell (token-ring). Aquest mètode és similar al *hub-polling*.

  Aquestes tècniques són de control centralitzat. En el cas del *hub-polling* i el pas de testimoni existeix la versió distribuïda en la que un dels usuaris de la xarxa pren la tasca d'inici i reinici del procés.

* **Procediment de disputa:** En aquest procediment quan un usuari necessita transmetre el que fa és intentar agafar el control del canal, obrint així una disputa pel mateix.

  Així, pot passar que un equip intenti transmetre mentre un altre equip està transmetent. En aquest cas es produeix una col·lisió, les dades es corrompen i no arriben correctament al destinatari.

  Les tècniques de disputa es poden classificar com **amb escolta** o **sense escolta** segons si tenen informació de si el canal està lliure per transmetre o no.

  La transmissió sense escolta o sorda va ser l'original utilitzada en la xarxa ALOHA, i per aquest motiu se'n diu ALOHA-pura. Quan un usuari té un paquet a transmetre l'envia, si hi ha col·lisió es detecta i es da una retransmissió.

  La transmissió amb escolta el que fa és comprovar l'activitat recent del canal per saber si aquest es troba lliure o no.

  En aquest cas el temps de propagació del paquet ha de ser molt menor al temps de transmissió, de manera que es pugui detectar l'enviament mentre s'està emetent. L'escolta permet evitar col·lisions quan el canal es troba ocupat amb força antel·lació.

* **Procediment de reserva:** En aquest cas l'usuari coneix quan podrà utilitzar el medi, ja sigui per tenir una reserva permanent del mateix o per que abans d'agafar el recurs n'ha fet una reserva i n'espera la confirmació. Durant el temps que té el medi reservat no es produiran col·lisions en la seva transmissió.

  Aquest mètode no es fa servir actualment en sistemes comercials.

  [Animation of CSMA/CD](https://www.youtube.com/watch?v=nyYr3cR5BTw)

### 1.7 Ethernet i IEEE 802.3

#### 1.7.1 Introducció a Ethernet

**Què és Ethernet?**

IEEE 802.3 és la família d'estàndards que defineix el funcionament de les xarxes Ethernet cablejades.

L'organisme que el manté és l'IEEE, Institute of Electrical and Electronics Engineers. L'estàndard especifica com es transmeten les dades per medis físics com ara:

* cable de parell trenat
* fibra òptica
* cable coaxial

Per exemple, quan connectes un ordinador a un commutador mitjançant un cable Ethernet, normalment estàs utilitzant alguna tecnologia definida dins d'IEEE 802.3.

**Què defineix IEEE 802.3?**

IEEE 802.3 treballa sobre la capa 1 i la capa 2 del model OSI i defineix tant aspectes de la subcapa MAC com aspectes físics de la transmissió.

IEEE 802.3 no defineix un únic tipus d'Ethernet, sinó una família molt extensa de tecnologies que comparteixen el mateix format general de trama i la subcapa MAC, però utilitzen velocitats, medis físics i sistemes de senyalització diferents. Inclou connexions sobre coaxial, parell trenat, fibra òptica, cables twinax i plaques de circuit o backplanes.

**Relació amb els models OSI i TCP/IP**

IEEE802.3 treballa sobre la capa 1 i la capa 2 del model OSI. En la capa 1 defineix aspectes com:

* el tipus de cable els connectors la velocitat de transmissió la codificació del senyal la distància màxima la transmissió elèctrica o òptica.

En la capa 2 defineix aspectes com:

* Estructura de la trama Ethernet
* Ús d'adreces MAC
* La detecció d'errors
* Accés al medi compartit

La part d'IEEE 802.3 correspon sobretot a la subcapa MAC.

En el model TCP/IP treballa en el nivell d'accés a la xarxa.

**Arquitectura MAC–PHY d'Ethernet**

IEEE 802.3 separa les funcions comunes d'Ethernet de les característiques de cada medi físic. La subcapa MAC presenta una interfície uniforme a la capa de xarxa, mentre que la PHY canvia segons la variant utilitzada.

$$
\text{Paquet IP} \rightarrow \text{MAC Ethernet} \rightarrow \text{trama Ethernet} \rightarrow \text{PHY concreta} \rightarrow \text{senyal}
$$

Per això, una trama pot conservar la mateixa estructura general tant si es transmet amb 10BASE-T com amb 1000BASE-T o mitjançant fibra. El que varia principalment és la PHY: codificació, nombre de parells o fibres, velocitat, connector i distància màxima.

#### 1.7.2 Part MAC d'Ethernet

**Funcions de la subcapa MAC**

* Estructura de la trama Ethernet.
* Ús d'adreces MAC.
* Detecció d'errors.
* Accés al medi compartit.

**Adreçament MAC**

Una adreça MAC Ethernet té habitualment **48 bits**, representats com sis bytes hexadecimals separats per dos punts o guionets. Per exemple:

3C:52:82:AA:10:09

Els primers 24 bits acostumen a correspondre a un identificador del fabricant, anomenat **OUI**, i els 24 bits restants identifiquen la interfície dins del bloc assignat. L'adreça MAC s'utilitza per entregar trames dins de l'enllaç local; no permet, per si sola, encaminar dades a través de diverses xarxes.

Una interfície pot disposar d'una adreça assignada pel fabricant o d'una adreça administrada localment. Per tant, no s'ha d'interpretar la MAC com una identitat immutable de l'usuari o de l'equip.

**Tipus de destinació**

Segons l'adreça de destinació, una trama Ethernet pot ser:

* **Unicast:** dirigida a una única interfície.
* **Multicast:** dirigida a un grup d'interfícies que han manifestat interès en aquella adreça de grup.
* **Broadcast:** dirigida a totes les interfícies del domini de difusió. L'adreça de broadcast Ethernet és FF:FF:FF:FF:FF:FF.

Els *switches* utilitzen la MAC de destinació per decidir per quin port han de reenviar la trama.

**La trama Ethernet**

**Estructura general**

Com s'ha comentat anteriorment el conjunt d'estàndards IEEE802.3 especifica:

* Estructura de la trama Ethernet
* Ús d'adreces MAC

Una trama Ethernet és la unitat de dades que Ethernet utilitza per transportar informació dins d'una xarxa local.

Treballa principalment a la capa 2 del model OSI, la capa d'enllaç de dades, i forma part de la capa d'accés a la xarxa del model TCP/IP.

La trama encapsula normalment un paquet de capa superior, com ara IPv4, IPv6 o ARP.

La trama està formada per una capçalera i les dades que la trama transporta.

L'estructura de la capçalera és la següent:

| Destination Hardware Address | Source Hardware Address | Frame Type | Frame Data |
| :---: | :---: | :---: | :---: |
| **6 Bytes** | **6 Bytes** | **2 Bytes** | **46 - 1500 Bytes** |

**Figura 1.5.** *Capçalera Ethernet*

On els camps representen:

**Preàmbul i SFD:** Abans de la trama es transmeten **7 bytes de preàmbul**, formats per un patró alternat que permet al receptor sincronitzar-se amb el senyal. A continuació es transmet un byte **SFD (*Start Frame Delimiter*)**, que marca l'inici dels camps de la trama.

Habitualment el preàmbul es representa com set bytes 55 i l'SFD com D5. Aquests 8 bytes formen part de la transmissió física, però normalment no es compten dins dels 64–1518 bytes de la trama Ethernet.

**Adreça MAC de destinació:** Destination Hardware Address: adreça MAC destí.

**Adreça MAC d'origen:** Source Hardware Address: adreça MAC origen.

**EtherType o longitud:** Frame Type: tipus de trama.

**Dades i farciment:** Frame Data: dades de la trama.

El camp de dades transporta la PDU de la capa superior. En una trama Ethernet convencional pot contenir habitualment entre **46 i 1500 bytes**.

Quan la informació transportada ocupa menys de 46 bytes, la MAC afegeix bytes de **farciment** o *padding*. El farciment garanteix que la trama arribi a la mida mínima necessària. El protocol superior coneix la longitud real de la seva informació i ignora els bytes afegits.

**FCS** El camp **FCS (*Frame Check Sequence*)** ocupa 4 bytes i conté un valor CRC de 32 bits calculat per l'emissor. El receptor torna a calcular aquest valor a partir de la trama rebuda:

* si el resultat coincideix, la trama supera la comprovació (ex: www.debian.org/CD/verify)
* si no coincideix, es considera que la trama s'ha alterat i es descarta.

L'FCS permet detectar errors, però Ethernet no corregeix la trama ni en demana directament la retransmissió. Si cal recuperar la informació, ho farà un protocol superior.

**Mida mínima i màxima:** Comptant des de la MAC de destinació fins a l'FCS, una trama Ethernet convencional té:

* **64 bytes com a mínim**
* **1518 bytes com a màxim** sense etiqueta VLAN
* **1522 bytes** quan incorpora una etiqueta IEEE 802.1Q de 4 bytes.

El preàmbul, l'SFD i l'interval entre trames no formen part d'aquest recompte. Algunes xarxes admeten *jumbo frames*, però la seva mida no forma part del format Ethernet convencional i ha de ser compatible amb tots els dispositius del trajecte.

**Protocols encapsulats**

La trama encapsula normalment un paquet de capa superior, com ara IPv4, IPv6 o ARP.

En el format Ethernet II, el camp EtherType indica quin protocol està encapsulat. Alguns valors habituals són:

| EtherType | Contingut |
| :---: | :---: |
| 0800 | IPv4 |
| 0806 | ARP |
| 86DD | IPv6 |
| 8100 | Etiqueta VLAN IEEE 802.1Q |

Quan apareix 8100, la trama incorpora una etiqueta IEEE 802.1Q de 4 bytes entre la MAC d'origen i l'EtherType del protocol transportat. Aquesta etiqueta inclou, entre altres camps, l'identificador de VLAN.

**Detecció d'errors amb CRC i FCS**

El **CRC** és l'algoritme utilitzat per obtenir el valor que s'emmagatzema a l'**FCS**. L'emissor tracta els bits de la trama com una seqüència binària, aplica una divisió polinòmica i incorpora el residu al final de la trama.

El receptor rep la trama completa i realitza la mateixa comprovació. Una diferència entre el valor calculat i el rebut indica que almenys un bit ha canviat durant la transmissió. El CRC és molt eficaç detectant errors aïllats i ràfegues d'errors, però no és un mecanisme de xifratge ni d'autenticació.

**Accés al medi en Ethernet compartit**

Les variants clàssiques d'Ethernet podien utilitzar un medi compartit i treballar amb CSMA/CD.

**CSMA/CD**

**Escolta del medi**

Les estacions, abans de transmetre, escolten el medi cercant una comunicació d'un altre equip.

**Transmissió**

Si no troben cap comunicació i el medi està lliure, l'equip transmet la informació i la resta d'equips esperen que finalitzi.

**Detecció de col·lisions**

Si es produeix una col·lisió, els equips implicats aturen la transmissió.

**Senyal de jamming**

Els equips generen un senyal de col·lisió suficientment llarg perquè arribi a la resta d'equips de la xarxa i quedin informats de la col·lisió.

**Backoff exponencial binari**

Quan el medi està ocupat o s'ha produït una col·lisió, els equips esperen un temps aleatori abans de tornar a escoltar el medi i intentar transmetre.

**Ethernet commutada i full-duplex**

En una xarxa Ethernet moderna, cada dispositiu acostuma a estar connectat a un port propi del *switch*. L'enllaç és punt a punt i pot treballar en **full-duplex**: les dues interfícies poden transmetre simultàniament per canals independents.

En aquestes condicions no es produeixen col·lisions i no cal utilitzar CSMA/CD. El *switch* rep una trama, consulta la seva taula MAC i la reenvia únicament pel port adequat, excepte en els casos de broadcast, multicast o destinació desconeguda.

> **Atenció:** CSMA/CD forma part de la història i de les especificacions d'Ethernet compartit o *half-duplex*; no descriu el funcionament habitual d'una LAN commutada actual.

**Resum de la part MAC**

> **Idea clau:** La part MAC d'Ethernet defineix com es forma una trama, quines adreces utilitza, quin protocol transporta, com detecta errors i, en medis compartits, quan pot transmetre.

La MAC és independent del medi concret. Per això, la mateixa informació de capa d'enllaç pot ser lliurada a diferents variants PHY d'Ethernet.

#### 1.7.3 Part física o PHY d'Ethernet

**Funcions de la PHY**

El nivell més baix de la pila OSI. Aquest nivell defineix el format elèctric, lògic i temporal de la unitat d'informació i assegura la independència del nivell d'enllaç de la tecnologia del medi de transmissió.

A nivell físic la unitat d'informació és el bit. El format ha de definir-se de manera que es pugui transferir informació (bit) entre dos terminals físics de la xarxa.

A nivell lògic es definirà la codificació de la informació binària. Exemple de codificació: **Manchester**

A nivell temporal s'estableix durada de la codificació d'aquests bits dins la transmissió de la informació

A nivell elèctric defineix el nivell elèctric de les senyals a utilitzar en la transmissió de les dades.

**Medis físics d'Ethernet**

**Cable coaxial**

El cablatge de coure és el medi més comú d'unió entre dispositius en xarxes locals. S'usen dos tipus de cables: el cable coaxial i el cable de parells trenats. Dins d'aquests dos tipus, teniu la classificació següent:

![ra1-005](./img/ra1-005.png)

**Cable de parell trenat**

Aquest tipus de **cable disposa de quatre parells** de cables de coure en el seu interior. Cada un d'aquest parell de cables es troba trenat ja que d'aquesta manera es contrarresten possibles interferències externes.

De cablatge de parells trenats en podem trobar de varis tipus:

**Fibra òptica**

La fibra òptica transmet polsos de llum i és immune a les interferències electromagnètiques. Pot ser **multimode**, habitual en distàncies curtes dins d'edificis o centres de dades, o **monomode**, adequada per a distàncies més llargues.

Les interfícies Ethernet sobre fibra utilitzen transceptors òptics i connectors com l'LC. La distància màxima depèn de la variant concreta, del tipus de fibra i del transceptor emprat.

**Cable twinax**

El cable *twinax* conté dos conductors principals apantallats i s'utilitza en connexions de coure de curta distància i gran velocitat. És habitual en cables DAC (*Direct Attach Copper*) que connecten servidors i commutadors dins d'un mateix armari de comunicacions.

Variants com 10GBASE-CR, 25GBASE-CR o 100GBASE-CR utilitzen aquest tipus de medi, amb una distància molt més limitada que la fibra però amb un cost i un consum reduïts en enllaços curts.

**Connexions sobre backplane**

Un *backplane* és el conjunt de pistes i connectors interns que comuniquen mòduls dins d'un xassís, servidor o equip de xarxa. No és un cable d'usuari, sinó un medi de transmissió integrat a la placa o al bastidor.

Les variants Ethernet amb sufix K, com 10GBASE-KR, estan pensades per funcionar sobre aquests canals interns i incorporen mecanismes específics d'adaptació i entrenament de l'enllaç.

**Cablejat de parell trenat**

**U/UTP**

És un cable que no té cap tipus de blindatge. Els parells de fils estan nus a l'interior de la coberta de plàstic exterior del cable.

És el més comú, flexible i econòmic. Ideal per a instal·lacions domèstiques senzilles d'interior.

El seu nom oficial és **U/UTP**

![ra1-006](./img/ra1-006.png)

**F/UTP**

Aquest tipus de cable té una làmina global de paper d'alumini que envolta tots els parells de fils junts, però els parells individuals no estan blindats.

Ofereix una bona protecció contra interferències externes a un preu moderat.

El seu nom oficial és **F/UTP**.

![ra1-007](./img/ra1-007.png)

**U/FTP**

És un tipus de cable on cada parell de fils està envoltat per una làmina de metall protectora, però el cable no té un blindatge exterior global.

Molt eficient per evitar la "paradofonia" (interferències entre els propis cables del mateix conducte).

El seu nom oficial és **U/FTP**

![ra1-008](./img/ra1-008.png)

**SF/UTP**

Aquest tipus de cable disposa de blindatge exterior global. Combina una malla de fils de coure trenats amb una malla d'alumini que envolten tots els parells. Els parells individuals no tenen protecció.

És un cable que ofereix una excel·lent protecció mecànica i contra interferències en entorns sorollosos.

El seu nom oficial és **SF/UTP**

> **Atenció:** Quan parlem d'entorn sorollosos no ens referim a entorns amb un volum elevat de so ambiental, sinó en un entorn amb moltes senyals electromagnètiques que poden arribar a generar soroll electromagnètic, és a dir, interferències en la senyal.

![ra1-009](./img/ra1-009.png)

**S/FTP**

Aquest cable té totes els parells de fils blindats de forma individual amb alumini, i a més, tot el conjunt està embolicat per una malla metàl·lica global. És el nivell de protecció més alt.

És obligatori en categories altes com Cat7, Cat7a i Cat8. Es fa servir en indústries, prop de línies d'alta tensió o en centres de dades.

El seu nom oficial és **S/FTP**

![ra1-010](./img/ra1-010.png)

**F/FTP**

És un tipus de cable que disposa de blindatge exterior global com blindatge individual en cada parell amb làmines d'alumini.

Ofereix un rendiment similar al S/FTP però és una mica més lleuger i manejable.

El seu nom oficial és **F/FTP**

![ra1-011](./img/ra1-011.png)

**Categories del cablejat**

De tots tipus de cables de parell trenats podem trobar diferents categories. Aquestes permeten diferents freqüències de treball i, per tant, diferents velocitats de transmissió. En funció d'això son necessaris per implementar un estàndard o un altre de xarxa ethernet.

> **Idea clau:** Per recordar de forma ràpida i senzilla heu de tenir en compte aquest resum de les sigles oficials:
> * **U:** *Unshielded* (sense blindatge)
> * **F:** *Foiled* (laminat de paper d'alumini)
> * **S:** *Shielded* (malla trenada de metall)
> * **TP:** *Twisted Pair* (parell trenat)

**Taula 1.5.** *Categories del cablejat de parell trenat*

| Categoria | Ample de banda | Ús | Característiques |
| :---: | :---: | :---: | :---: |
| **Categoria 1** | <1Mbps | Telefonia i mòdem | Cable UTP |
| **Categoria 2** | 4 Mbps | LocalTalk / Token Ring antic | Cable UTP |
| **Categoria 3** | 10 Mbps | 10BASE-T | Cable UTP |
| **Categoria 4** | 16 Mbps | Token Ring | Cable UTP |
| **Categoria 5** | 100 Mbps | 10BASE-T / 100BASE-TX Ethernet | Cable UTP |
| **Categoria 5e** | 1 Gbps | 10BASE-T, 100BASE-TX, 1000BASE-T Ethernet | Cable UTP/FTP |
| **Categoria 6** | 1 Gbps (o 10Gbps a <55m) | 1000BASE-T, 10GBASE-T | Cable UTP/FTP/STP |
| **Categoria 6a** | 10 Gbps | 10GBASE-T | Cable UTP / F/UTP / STP |
| **Categoria 7** | 10Gbps | 10GBASE-T | Cable S/FTP / F/FTP (SSTP) |
| **Categoria 7a** | 10Gbps | 10GBASE-T | Cable S/FTP / F/FTP (SSTP) |
| **Categoria 8.1** | 25 Gbps / 40 Gbps (Fins a 30m) | 25GBASE-T, 40GBASE-T | Cable F/UTP / U/FTP |
| **Categoria 8.2** | 40 Gbps (Fins a 30m) | 40GBASE-T | Cable S/FTP / F/FTP |

**Connectors i distàncies**

En Ethernet sobre parell trenat s'utilitza habitualment el **connector modular 8P8C**, conegut de manera informal com a **RJ-45**. En fibra són habituals connectors com LC i, en instal·lacions més antigues, SC.

**Taula 1.6.** *Exemples de medis, connectors i distàncies*

| Medi | Connector habitual | Consideració de distància |
| :---: | :---: | :---: |
| **Parell trenat** | 8P8C | Moltes variants BASE-T estan dissenyades per a canals de fins a 100 m; la categoria i la velocitat poden imposar límits menors. |
| **Fibra multimode** | LC | Distàncies curtes o mitjanes, segons la variant i el tipus de fibra. |
| **Fibra monomode** | LC | Distàncies llargues, determinades per l'òptica i la variant Ethernet. |
| **Twinax/DAC** | Connectors integrats al cable | Enllaços molt curts dins d'armaris o centres de dades. |

No es pot associar una única distància a "Ethernet": cal consultar sempre la variant física concreta.

**Nomenclatura de les variants Ethernet**

> **Idea clau:** **Com s'interpreten els noms?**
> Per exemple:
>
> **1000BASE-T**
>
> 1000: velocitat de 1000 Mb/s
>
> BASE: transmissió en banda base
>
> T: cable de parell trenat
>
> Altres sufixos habituals són:

| Sufix | Significat |
| :---: | :---: |
| **T** | Parell trenat |
| **T1** | Un únic parell trenat |
| **SX/SR** | Fibra de distància curta |
| **LX/LR** | Fibra de distància llarga |
| **ER** | Fibra de distància estesa |
| **CR** | Cable de coure twinax |
| **KR** | Connexió sobre backplane |
| **PX** | Xarxes òptiques passives Ethernet |

**Famílies d'Ethernet segons la velocitat**

**Ethernet clàssic**

Funcionen principalment a 10 Mb/s:

10BASE5: cable coaxial gruixut

10BASE2: cable coaxial prim

10BASE-T: cable de parell trenat

10BASE-FL: fibra òptica

10BASE-FB i 10BASE-FP: altres variants antigues sobre fibra

Aquestes tecnologies utilitzaven habitualment Ethernet compartit i podien treballar amb CSMA/CD.

**Fast Ethernet**

Funcionen a 100 Mb/s:

100BASE-TX: parell trenat; és la variant més coneguda

100BASE-T4: quatre parells de cable de categoria antiga

100BASE-T2: dos parells de cable

100BASE-FX: fibra òptica

100BASE-T1: un únic parell, utilitzat especialment en entorns industrials i d'automoció

**Gigabit Ethernet**

Funcionen a 1 Gb/s:

1000BASE-T: quatre parells de cable de coure

1000BASE-SX: fibra multimode, distàncies curtes

1000BASE-LX: fibra, normalment per a distàncies més llargues

1000BASE-CX: cable de coure apantallat de curta distància

1000BASE-T1: un únic parell de coure

**Ethernet multigigabit**

S'utilitza quan es vol superar 1 Gb/s aprofitant cablejat de coure:

2.5GBASE-T: 2,5 Gb/s

5GBASE-T: 5 Gb/s

10GBASE-T: 10 Gb/s

25GBASE-T: 25 Gb/s

40GBASE-T: 40 Gb/s

**Ethernet de molt alta velocitat**

Entre les variants més habituals hi ha:

10GBASE-SR: fibra multimode i distància curta

10GBASE-LR: fibra monomode i distància llarga

10GBASE-ER: fibra monomode i distància estesa

10GBASE-CR: cable de coure twinax

10GBASE-KR: connexions internes sobre backplane

10GBASE-T: cable de parell trenat

10GBASE-KR, per exemple, està pensat per a connexions internes entre components d'equips de xarxa o servidors

IEEE 802.3 també defineix Ethernet a:

25 Gb/s

40 Gb/s

50 Gb/s

100 Gb/s

200 Gb/s

400 Gb/s

800 Gb/s

En aquestes velocitats hi ha moltes variants sobre fibra, coure i backplane, amb noms com 25GBASE-SR, 40GBASE-LR4, 100GBASE-SR4, 200GBASE-FR4, 400GBASE-LR8 o diferents variants de 800GBASE. IEEE 802.3df-2024 va incorporar especificacions per a Ethernet de 800 Gb/s.

**Single-Pair Ethernet**

Utilitza un sol parell de conductors i està orientat sobretot a automoció, indústria, sensors i IoT:

10BASE-T1S: distància curta i possibilitat de medi compartit

10BASE-T1L: llarga distància, fins a entorns industrials

100BASE-T1

1000BASE-T1

2.5GBASE-T1

5GBASE-T1

10GBASE-T1

IEEE 802.3cg va definir 10BASE-T1S i 10BASE-T1L, mentre que IEEE 802.3ch va afegir variants de 2,5, 5 i 10 Gb/s sobre un sol parell per a automoció.

**Codificació i senyalització**

**Diferència entre bit, símbol i senyal**

Un **bit** és una unitat lògica d'informació amb valor 0 o 1. Un **símbol** és un estat o canvi del senyal que es transmet durant un interval determinat. Un símbol pot representar un bit o diversos bits.

El **senyal** és la magnitud física que circula pel medi: tensió elèctrica, intensitat lluminosa o ona electromagnètica. La velocitat en bits per segon no sempre coincideix amb la velocitat de símbols o bauds, perquè una modulació amb diversos nivells pot transportar més d'un bit per símbol.

**Codificació de blocs i codificació de línia**

La **codificació de blocs** transforma grups de bits en grups més grans per garantir propietats útils, com prou transicions, paraules de control o equilibri entre uns i zeros. En són exemples 4B/5B, 8b/10b i 64b/66b.

La **codificació de línia o senyalització** determina quins nivells o transicions del senyal representen els símbols al medi. Manchester, MLT-3 i PAM són exemples de tècniques de senyalització.

Una mateixa PHY pot combinar les dues etapes. Per exemple, 100BASE-TX utilitza 4B/5B per codificar blocs i MLT-3 per representar-los elèctricament.

**NRZ**

La codificació **NRZ (Non-Return-to-Zero)** és un dels mètodes més simples de codificació de línia en la capa física per transmetre bits digitals a través d'un cable.

En el codi NRZ, els nivells de tensió elèctrica (o de llum) representen directament els valors dels bits 0 i 1. El terme "Non-Return-to-Zero" significa que el senyal mai no torna a un valor de repòs o nivell de zero volts a la meitat de l'interval del bit; manté el seu estat de tensió constant durant tot el temps que dura la transmissió d'aquest bit.

El gran inconvenient de la codificació NRZ apareix quan s'ha d'enviar una llarga seqüència de bits idèntics seguits (per exemple, molts 0 seguits o molts 1 seguits).

Com que el senyal elèctric es manté completament pla i constant durant tot aquest temps, no hi ha canvis de flanc (transicions de pujada o baixada de voltatge). Això fa que es perdi la sincronització entre emissor i receptor.

**Manchester**

Per solucionar la pèrdua de sincronització de NRZ la codificació Manchester utilitza dos tics de rellotge per transmetre un valor de bit, de manera que aprofitant la transició entre els dos tics identifica el bit a 1 i el bit a 0. Concretament podem definir:

* **Bit 0:** es defineix amb una transició d'alt a baix (flanc de baixada, 1 → 0)
* **Bit 1:** es defineix amb una transició de baix a alt (flanc de pujada, 0 → 1)

> **Atenció:** Existeixen dues definicions de codificació Manchester, la que s'utilitza en l'estàndard IEEE802.3 (Ethernet) i la definició de Thomas.
>
> Ambdues son contràries, IEEE802.3 especifica el 0 amb un flanc de baixada i la de Thomas amb un flanc de pujada.
>
> **Nosaltres utilitzarem la IEEE802.3**

**Manchester diferencial**

Aquesta codificació es basa en la Manchester i és la que s'utilitza en les xarxes ethernet de baixa velocitat. La diferència respecte la Manchester resideix en que en aquest cas el que defineix el bit és si es fa una transició o no en el primer dels tics de rellotge.

* **Bit 0:** realitza una transició en el primer tic i una transició en el segon
* **Bit 1:** no realitza transició en el primer tic i sí la realitza en el segon

![ra1-012](./img/ra1-012.png)

**4B/5B**

La codificació **4B/5B** substitueix cada grup de 4 bits de dades per una paraula de 5 bits. Les paraules es trien per evitar seqüències excessivament llargues sense transicions i per reservar alguns patrons com a símbols de control.

L'augment de 4 a 5 bits introdueix una sobrecàrrega del 25%, però facilita la recuperació del rellotge. 100BASE-TX combina 4B/5B amb la senyalització MLT-3.

**MLT-3**

**MLT-3 (*Multi-Level Transit, 3 levels*)** utilitza tres nivells de senyal. Un bit codificat amb valor 1 provoca el pas al següent nivell de la seqüència, mentre que un 0 manté el nivell actual.

Aquesta tècnica redueix la freqüència màxima del senyal respecte d'una codificació binària directa. En 100BASE-TX rep la seqüència prèviament codificada amb 4B/5B.

**8b/10b**

És la codificació utilitzada en les xarxes ethernet d'alta velocitat. En aquest cas mitjançant unes taules, es codifiquen 8 bits a enviar de forma que queden en 10 bits, i intentant que quedi el mateix nombre de 0 que de 1. Per fer-ho es divideixen els 8 bits en dos grups, de 5 i de 3 bits, i es codifica 5b/6b i 3b/4b.

Un cop codificats en cas que no es puguin mantenir el mateix nombre de 0 que de 1, s'utilitza l'anomenat *running disparity* que pot valer 1 o -1, per tal de que quedi el mateix nombre de 0 que de 1.

![ra1-013](./img/ra1-013.png)

**PAM**

**PAM (*Pulse-Amplitude Modulation*)** representa els símbols mitjançant diversos nivells d'amplitud. Com que hi ha més de dos nivells possibles, cada símbol pot transportar més informació que un únic bit.

Les variants BASE-T de gran velocitat utilitzen tècniques basades en PAM combinades amb processament digital del senyal, transmissió simultània pels parells i cancel·lació d'eco i diafonia. En 1000BASE-T és habitual descriure la senyalització com 4D-PAM5.

**64b/66b**

La codificació **64b/66b** transforma 64 bits d'informació en un bloc de 66 bits. Els dos bits inicials permeten distingir blocs de dades i de control, mentre que la resta es tracta per obtenir una distribució adequada de transicions.

La sobrecàrrega és molt menor que en 8b/10b: s'afegeixen 2 bits per cada 64. Aquesta codificació s'utilitza en diverses variants Ethernet de 10 Gb/s i velocitats superiors.

**Relació entre variants Ethernet i codificacions**

**Taula 1.7.** *Exemples de variants Ethernet i tècniques de codificació*

| Variant | Medi | Codificació o senyalització principal |
| :---: | :---: | :---: |
| **10BASE-T** | Parell trenat | Manchester. |
| **100BASE-TX** | Parell trenat | 4B/5B i MLT-3. |
| **1000BASE-X** | Fibra o coure especial | 8b/10b. |
| **1000BASE-T** | Quatre parells trenats | Processament en quatre dimensions i PAM5. |
| **10GBASE-R** | Principalment fibra | 64b/66b i una PHY específica segons el medi. |

La taula no implica que una codificació sigui comuna a tota la família Ethernet. Cada denominació BASE defineix una PHY concreta.

**Resum de la part PHY**

> **Idea clau:** La PHY d'Ethernet determina el medi, el connector, la velocitat, la distància, la codificació i la forma del senyal. La denominació 10BASE-T, 100BASE-TX o 1000BASE-T identifica una implementació física concreta.

#### 1.7.4 Funcionament conjunt de MAC i PHY

**Procés d'enviament**

1. La capa de xarxa entrega un paquet a la interfície Ethernet.
2. La MAC obté o rep la MAC del següent salt i construeix la trama.
3. La MAC afegeix EtherType, farciment si cal i FCS.
4. La trama passa a la PHY corresponent.
5. La PHY codifica les dades, genera els símbols i els converteix en un senyal.
6. El senyal es transmet pel medi físic.

**Procés de recepció**

1. La PHY detecta el senyal i recupera el rellotge i els símbols.
2. Descodifica els símbols i reconstrueix la seqüència de bits.
3. La MAC delimita la trama i comprova l'FCS.
4. Comprova si la MAC de destinació correspon a la interfície, a un grup acceptat o a broadcast.
5. Interpreta l'EtherType i entrega les dades al protocol superior corresponent.

**Exemple amb 10BASE-T**

En 10BASE-T la MAC crea una trama Ethernet convencional. La PHY transmet a 10 Mb/s sobre parell trenat i utilitza codificació Manchester. Cada bit queda representat per una transició al centre del seu interval, cosa que facilita la sincronització però requereix una amplada de banda elevada.

**Exemple amb 100BASE-TX**

En 100BASE-TX la trama MAC continua tenint el format Ethernet. La PHY codifica els grups de dades amb 4B/5B i després utilitza MLT-3 sobre dos parells: un per transmetre i un per rebre. Aquesta combinació permet assolir 100 Mb/s amb una freqüència del senyal més reduïda.

**Exemple amb 1000BASE-T**

1000BASE-T utilitza els quatre parells del cable i transmet simultàniament en tots dos sentits. La PHY aplica tècniques PAM, cancel·lació d'eco i processament digital per transportar 1 Gb/s. La MAC continua lliurant i rebent trames Ethernet amb la mateixa estructura general.

### 1.8 Wi-Fi i IEEE 802.11

#### 1.8.1 Introducció a les xarxes sense fil

En xarxes wifi el subnivell **MAC** implementa el protocol **CSMA/CA** de control d'accés al medi.

CSMA/CA significa *Carrier Sense Multiple Access Collision Avoidance*. És a dir Accés Multiple amb detecció de senyal i evitació de col·lisió.

El seu funcionament és senzill, suposem que un portàtil vol enviar una trama al punt d'accés Wi-Fi.

#### 1.8.2 Relació amb OSI i TCP/IP

En xarxes Wi-Fi, CSMA/CA s'implementa al subnivell MAC de la capa d'enllaç de dades. IEEE 802.11 defineix funcions de les capes física i d'enllaç de dades del model OSI. La part MAC regula les trames i l'accés al canal; la part PHY defineix la transmissió per ràdio.

En el model TCP/IP, totes dues parts s'inclouen dins de la capa d'accés a la xarxa. Per tant, CSMA/CA és un mecanisme de la subcapa MAC, no una codificació física.

#### 1.8.3 Arquitectura MAC–PHY de Wi-Fi

La part **MAC** de Wi-Fi construeix les trames 802.11, gestiona l'accés compartit al canal, les confirmacions ACK, el *backoff* i, opcionalment, RTS/CTS.

La part **PHY** selecciona el canal, modula els símbols sobre una portadora de ràdio i adapta la velocitat a les condicions del senyal. Diferents generacions de Wi-Fi poden compartir principis MAC, però utilitzar tècniques PHY diferents.

$$
\text{Paquet IP} \rightarrow \text{MAC 802.11} \rightarrow \text{trama Wi-Fi} \rightarrow \text{PHY radioelèctrica} \rightarrow \text{ones de ràdio}
$$

#### 1.8.4 Part MAC de Wi-Fi

**Accés compartit al canal**

Els dispositius comparteixen el canal de ràdio i han de coordinar l'accés al medi abans de transmetre.

**CSMA/CA**

**Escolta del canal**

El dispositiu comprova si algú està transmetent.

Si el canal està ocupat, espera. Si està lliure, encara no transmet immediatament.

Aquesta comprovació s'anomena Carrier Sense.

**IFS i DIFS**

Quan el canal queda lliure, el dispositiu espera un petit interval anomenat **IFS**, *Interframe Space*.

Aquest temps serveix per donar prioritat a determinades trames, per exemple les confirmacions.

Els intervals **IFS (*Interframe Space*)** introdueixen pauses de durada diferent entre transmissions. Aquestes pauses permeten establir prioritats sense necessitat d'un controlador central.

**SIFS** és un interval curt utilitzat per respostes immediates, com ACK o CTS. **DIFS** és l'interval que una estació de dades espera després que el canal quedi lliure abans de començar o reprendre el procés de contenció. Com que SIFS és més curt que DIFS, una confirmació pot enviar-se abans que altres estacions tornin a competir pel canal.

**Finestra de contenció**

Després, el dispositiu tria un nombre aleatori dins d'un interval anomenat finestra de contenció.

Per exemple:

Tenim dos dispositius que estan esperant ja que quan han volgut transmetre el medi estava ocupat. De forma aleatòria s'han de terminats quants intervals esperarà cada un.

Dispositiu A: backoff de 3 intervals

Dispositiu B: backoff de 7 intervals

Veiem doncs, que ara el dispositiu A transmetrà abans.

Aquest mecanisme redueix la probabilitat que diversos dispositius comencin a transmetre al mateix moment.

**Backoff aleatori**

El dispositiu tria un nombre aleatori dins d'un interval anomenat finestra de contenció.

**Congelació del comptador**

El comptador de backoff disminueix mentre el canal està lliure.

Quan arriba a zero, el dispositiu transmet.

Si durant el compte enrere un altre equip comença a transmetre, el comptador es congela. Quan el canal torna a quedar lliure, el compte enrere continua.

**Transmissió**

Quan el backoff arriba a zero, el dispositiu envia la trama.

**Confirmació ACK**

El receptor envia una trama ACK, Acknowledgement, per confirmar que les dades han arribat correctament. Si arriba l'ACK, la transmissió es considera correcta.

Si no arriba, l'emissor suposa que hi ha hagut una col·lisió, una interferència o una pèrdua de la trama.

**Retransmissió**

Si no rep l'ACK, el dispositiu incrementa la finestra de contenció i torna a calcular un backoff aleatori.

Això s'anomena backoff exponencial.

Per exemple:

Primer intent: valor aleatori entre 0 i 15 Segon intent: valor aleatori entre 0 i 31 Tercer intent: valor aleatori entre 0 i 63

Com més errors hi ha, més gran és el temps possible d'espera. Això evita que els dispositius tornin a col·lidir contínuament.

El següent diagrama de flux representa el funcionament de l'algoritme CSMA/CA de forma gràfica:

![ra1-014](./img/ra1-014.png)

**Problema del node ocult**

En Wi-Fi pot passar que dos dispositius no es detectin entre ells, però tots dos arribin al mateix punt d'accés.

Suposem que tenim dos PC , el PC A i el PC b. El PC A i el PC B poden estar massa lluny per escoltar-se. Tots dos creuen que el canal està lliure i transmeten alhora.

Això es coneix com a problema del node ocult.

**RTS/CTS**

Per reduir-lo, CSMA/CA pot utilitzar les trames RTS/CTS.

L'emissor enviarà una petició, RTS (*Request To Send*), al punt d'accés demanant permís per poder transmetre. El punt d'accés respondrà amb un CTS (*Clear to Send*). Els altres dispositius que escoltin el CTS enviat cap el PC A sabran que han d'esperar per enviar.

RTS/CTS afegeix trànsit extra, per això normalment s'utilitza sobretot quan les trames són grans o hi ha molts problemes de col·lisions.

#### 1.8.5 Part física de Wi-Fi

**Ones de ràdio**

Wi-Fi transmet informació mitjançant ones electromagnètiques. El senyal es propaga per l'espai, es reflecteix en superfícies i s'atenua amb la distància i els obstacles. A diferència d'un cable, el canal no queda confinat físicament i pot ser escoltat o interferit per altres dispositius dins de la zona de cobertura.

**Bandes de freqüència**

Les xarxes Wi-Fi utilitzen principalment les bandes de **2,4 GHz, 5 GHz** i, en generacions compatibles, **6 GHz**. La banda de 2,4 GHz acostuma a oferir més abast però disposa de menys espectre i rep més interferències. Les bandes de 5 i 6 GHz ofereixen més canals i amplades de canal més grans, però el senyal s'atenua més amb la distància i els obstacles.

Les freqüències, potències i canals disponibles depenen de la normativa del país i de la configuració del domini regulador.

**Canals**

Cada banda es divideix en **canals**. Un punt d'accés selecciona una freqüència central i una amplada de canal. Dos canals que se superposen poden interferir-se, mentre que punts d'accés propers configurats en canals adequats poden compartir millor l'espectre.

Una amplada de canal més gran pot augmentar la velocitat màxima, però també ocupa més espectre i pot incrementar la probabilitat d'interferència. El disseny d'una WLAN ha de considerar cobertura, reutilització de canals i densitat d'usuaris.

**Interferències**

Les interferències poden provenir d'altres xarxes Wi-Fi, dispositius que utilitzen la mateixa banda, equips elèctrics o reflexions del mateix senyal. Els efectes habituals són retransmissions, reducció de la modulació utilitzada, més latència i menor rendiment.

Per reduir-les es poden planificar els canals, ajustar la potència, situar correctament els punts d'accés, evitar obstacles i utilitzar bandes menys congestionades.

**Modulació i codificació**

La PHY de Wi-Fi transforma els bits en símbols mitjançant tècniques de modulació i codificació. Les generacions modernes utilitzen OFDM o OFDMA per dividir el canal en moltes subportadores i modulacions com BPSK, QPSK o QAM per representar diferents quantitats de bits per símbol.

La combinació de modulació, taxa de codificació, nombre de fluxos espacials i amplada de canal es resumeix en un índex MCS. Quan la qualitat del senyal empitjora, els dispositius seleccionen un MCS més robust però menys ràpid.

#### 1.8.6 Comparació entre Ethernet i Wi-Fi

**Taula 1.8.** *Comparació entre Ethernet i Wi-Fi*

| Aspecte | Ethernet | Wi-Fi |
| :---: | :---: | :---: |
| **Estàndard** | IEEE 802.3 | IEEE 802.11 |
| **Medi habitual** | Coure o fibra | Ones de ràdio |
| **Accés al medi** | Enllaç dedicat en xarxes commutades; CSMA/CD només en entorns compartits antics | Medi compartit amb CSMA/CA |
| **Confirmació MAC** | No utilitza ACK per cada trama unicast Ethernet | Utilitza ACK per confirmar moltes trames unicast |
| **Mobilitat** | Limitada pel cable | Permet mobilitat dins de la cobertura |
| **Interferències** | Principalment electromagnètiques o defectes del medi | Altres xarxes, obstacles, distància i dispositius radioelèctrics |

#### 1.8.7 Comparació entre CSMA/CD i CSMA/CA

**Taula 1.9.** *CSMA/CD i CSMA/CA*

| Aspecte | CSMA/CD | CSMA/CA |
| :---: | :---: | :---: |
| **Tecnologia** | Ethernet compartit IEEE 802.3 | Wi-Fi IEEE 802.11 |
| **Objectiu** | Detectar una col·lisió durant la transmissió | Reduir la probabilitat de col·lisió abans de transmetre |
| **Mecanismes** | Escolta, detecció, *jamming* i *backoff* | Escolta, IFS, *backoff*, ACK i opcionalment RTS/CTS |
| **Ús actual** | No és necessari en Ethernet commutada *full-duplex* | Continua essent bàsic en l'accés Wi-Fi |

### 1.9 Introducció a la capa de xarxa

#### 1.9.1 Funció de la capa de xarxa

El protocol que s'utilitza a nivell de xarxes locals i Internet en el nivell 3, és el protocol IP. Aquest nivell s'ocupa del control de la subxarxa i la seva principal missió és la d'encaminar els paquets (datagrames), seguint la ruta més adequada per tal que el bloc de dades (PDU) arribi a destí.

#### 1.9.2 Comunicació entre xarxes

La capa de xarxa permet que els paquets viatgin des de l'origen fins al destí a través de xarxes interconnectades.

#### 1.9.3 Adreçament lògic

La capa de xarxa utilitza **adreces lògiques** per identificar interfícies i xarxes de manera independent de la tecnologia d'enllaç. En IPv4 una adreça ocupa **32 bits** i se sol representar amb quatre nombres decimals separats per punts.

Una adreça IP es divideix en una part de xarxa i una part de host mitjançant una màscara o prefix. L'emissor compara la seva xarxa amb la de la destinació:

* si pertanyen a la mateixa xarxa, envia la trama directament al destinatari
* si pertanyen a xarxes diferents, envia la trama a la passarel·la predeterminada.

L'adreçament, les màscares, el *subnetting* i VLSM es desenvolupen amb detall al tema següent.

#### 1.9.4 Encaminament

La seva principal missió és encaminar els paquets o datagrames seguint la ruta més adequada perquè la PDU arribi a destí.

#### 1.9.5 Paquet o datagrama

El bloc de dades utilitzat pel protocol IP s'anomena paquet o datagrama.

### 1.10 Protocol IPv4

#### 1.10.1 Característiques d'IPv4

El protocol que s'utilitza a nivell de xarxes locals i Internet en el nivell 3 OSI, nivell 2 de TCP/IP, és el protocol IP. Aquest nivell s'ocupa del control de la subxarxa i la seva principal missió és la d'encaminar els paquets (datagrames), seguint la ruta més adequada per tal que el bloc de dades (PDU) arribi a destí.

#### 1.10.2 Estructura de la capçalera IPv4

Cada datagrama IP conté una capçalera amb diferents camps d'informació, relativa a l'adreça i encaminament per a la distribució dels paquets de dades des del seu origen al seu destí. Aquests camps i la seva funció estan enumerats a continuació:

![ra1-015](./img/ra1-015.png)

**Figura 1.16.** *Capçalera d'un datagrama IPv4*

#### 1.10.3 Camps de la capçalera

* **Versió:** (4 bits) conté la versió del protocol IP que s'està utilitzant
* **Longitud de capçalera (HLEN):** (4bits) especifica la longitud de la capçalera mesurada en paraules de 4 bytes. El valor mínim és 5 i el màxim és 15.
* **Tipus de servei:** (8 bits) informació sobre la qualitat del servei ofert
* **Longitud Total:** (16 bits) especifica la longitud total del datagrama transportat en bytes (capçalera+dades). Com a mínim poden ser 20 bytes i com a màxim poden ser 65535 bytes
* **Identificació:** (16 bits) proporciona informació per a poder recomposar el datagrama quan hagi estat fragmentat en el seu transport.
* **Banderes(flags):** (3 bits) en una capçalera IP hi ha tres bits reservats a flags. El primer és reservat i el seu valor sempre serà 0. Els dos bits següents son:
  * **DF** *Do not fragment*: indica que no està permès fragmentar el datagrama en el seu transport. Haurà, per tant, de conservar la seva mida al passar per la xarxa.
  * **MF** *More fragments*: indica si aquest datagrama és l'últim d'un paquet. Si no està activat és que el datagrama és el darrer del paquet.
* **Desplaçament del fragment:** (13 bits) en datagrames fragmentats ens serveix per saber la posició que ocupa quan s'ha de regenerar el paquet IP. Es defineix en unitats de 8 bytes (el valor màxim representable és 8191, que equival a 65528 bytes).
* **Temps de vida (TTL):** (8 bits) evita que el datagrama entri en bucle per la xarxa restringint el nombre de salts que pot fer abans no arribi a la destinació.
* **Protocol:** (8 bits) nom del protocol al que es passaran les dades.
* **Codi de paritat (CHECKSUM):** (16 bits)proporciona un valor per a comprovar els errors i per tant la integritat del paquet.
* **Adreça origen:** (32 bits) indica l'adreça IP origen del datagrama
* **Adreça destí:** (32 bits)indica l'adreça IP destí del datagrama
* **Opcions + farciment:** (32 bits) informació de control que permet especificar aspectes com la seguretat, encaminament d'origen, gravació de la ruta. Aquestes opcions ajuden als administradors de xarxa a saber si el paquet arriba a destí. S'utilitza conjuntament amb el **farciment** per tal d'arribar a 32 bits.
* **Informació:** (màxim 65535 bytes comptant la capçalera; amb una capçalera mínima de 20 bytes, fins a 65515 bytes de dades) conté les dades que es volen intercanviar els usuaris.

#### 1.10.4 Fragmentació IPv4

Cada tecnologia d'enllaç imposa una MTU, és a dir, la mida màxima del paquet que pot transportar sense fragmentar. Si un paquet IPv4 és més gran que la MTU del següent enllaç i el bit DF no està activat, es pot dividir en fragments.

Tots els fragments comparteixen el mateix camp **Identificació**. El bit **MF** indica que encara queden fragments i el **desplaçament de fragment** indica la posició de les dades dins del paquet original, en unitats de 8 bytes. El darrer fragment porta MF a 0.

La destinació utilitza aquests camps per reconstruir el paquet original. Si falta un fragment, no es pot completar el reassemblatge i el paquet acaba descartant-se.

> **Atenció:** El valor del desplaçament no s'expressa directament en bytes: cal multiplicar-lo per 8 per obtenir la posició real de les dades.

> **Exemple:** **Donada la següent captura de xarxa en format hexadecimal, indica el valor dels camps que es demanen a continuació.**
>
|  |  |  |  |  |  |  |  |  |  |  |  |  |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| 00 | 25 | 96 | FF | FE | 12 | 3C | 52 | 82 | AA | 10 | 09 | 08 |
| 00 | 45 | 00 | 00 | 74 | 4A | 3C | 20 | 12 | 40 | 06 | 25 | 07 |
| 0A | 14 | 1E | 28 | C0 | A8 | 02 | 4B | DE | AD | BE | EF | 01 |
| 85 | 45 | 04 | 97 | ED | 80 | 55 | 40 | 1E | 9F | 1F | 62 | F0 |
| 71 | C4 | 23 | 88 | 83 | DC | A4 | 01 | D9 | 40 | 8F | 02 | D8 |
| D3 | 94 | 43 | 2B | 48 | E3 | 01 | 4A | 7F | 95 | 59 | 41 | 15 |
| DA | EC | 22 | 74 | 0E | 4C | E1 | F0 | 55 | 48 | A3 | 8F | 64 |
| 92 | 26 | D9 | 29 | FC | A5 | 5E | AF | 20 | 9E | 9E | C4 | 83 |
| F2 | EE | 1E | E7 | 30 | ED | A4 | DF | DC | E5 | FE | F3 | 1E |
| 31 | 36 | 3D | A1 | 31 | E3 | 5C | 6E | E2 | F6 | 9F | 0A | 29 |
>
> La taula mostra la representació en hexadecimal d'un paquet transmès per la xarxa. El fet que estigui en hexadecimal ens indica que cada dígit son 4 bits, i per tant el conjunt de dos dígits son 8 bits, un byte. Per tant, cada cel·la de la taula és un byte. Segons l'encapsulament de les trames, estem davant la captura d'una trama ethernet, per tant el primer que trobarem serà la capçalera ethernet, a continuació vindran les dades que transporta la trama. Els primers bytes de les dades que transporta la trama serà la capçalera del paquet IP que transporta. Per tant, tindrem els primers bytes corresponents a la capçalera ethernet, i just acabar tindrem els bytes de la capçalera IP. A partir d'aquí i tenint en compte els camps de les capçaleres Ethernet i IP podem anar deduint els valors de cada camp.
>
> | Destination Hardware Address | Source Hardware Address | Frame Type | Frame Data |
> | :---: | :---: | :---: | :---: |
> | **6 Bytes** | **6 Bytes** | **2 Bytes** | **46 - 1500 Bytes** |
>
> ![ra1-015](./img/ra1-015.png)
>
>  1. Troba l'adreça física origen: 3C:52:82:AA:10:09
>  2. Troba l'adreça física destí: 00:25:96:FF:FE:12
>  3. Quin tipus de trama és? 08:00 - IPv4
>  4. Quins flags estan activats? Camp 20:12. Està activat el flag MF (More Fragments).
>  5. Quin és el desplaçament del fragment? 0x0012 = 18 unitats de 8 bytes; desplaçament real: 144 bytes.
>  6. Quin és el TTL? 40 en hexadecimal, és a dir, 64 en decimal.
>  7. Quin és el checksum de la capçalera? 25:07
>  8. Si la capçalera no inclou opcions ni farciment, quins són els primers 5 bytes de les dades del datagrama? DE:AD:BE:EF:01
>  9. Troba l'adreça IP destí: C0:A8:02:4B
> 10. De quina classe és l'adreça IP destí? Classe C
> 11. Quin és l'identificador de xarxa en l'adreça destí? C0:A8:02
> 12. Quin és l'identificador de host en l'adreça destí? 4B
> 13. Escriu l'adreça destí en format decimal: 192.168.2.75
> 14. Troba l'adreça IP origen: 0A:14:1E:28
> 15. De quina classe és l'adreça IP origen? Classe A
> 16. Quin és l'identificador de xarxa en l'adreça origen? 0A
> 17. Quin és l'identificador de host en l'adreça origen? 14:1E:28
> 18. Escriu l'adreça origen en format decimal: 10.20.30.40
> 19. Aquest missatge podrà ser entregat directament a la destinació o farà falta passar per routers que dirigeixin el paquet? Justifica la resposta: Haurà de passar com a mínim per un router, perquè l'origen pertany a la xarxa de classe A 10.0.0.0 i la destinació a la xarxa de classe C 192.168.2.0.

### 1.11 Introducció a la capa de transport

#### 1.11.1 Comunicació entre processos

La capa de transport es situa entre la capa de xarxa i la capa d'aplicació. La seva missió és recollir les dades de la capa d'aplicació, segmentar-la de forma adequada i assegurar-se de que arriben correctament a l'adreça destí, estigui o no en la mateixa xarxa.

Els dos protocols principals de la capa de transport són UDP i TCP. El primer ofereix un servei no orientat a connexió i sense garanties d'entrega; el segon ofereix una transferència fiable i orientada a connexió.

#### 1.11.2 Concepte de port

La capa de xarxa transfereix datagrames entre dos ordinadors utilitzant com identificadors les adreces IP de les màquines. Això no és suficient ja que cal diferenciar entre les diferents aplicacions que poden estar corrents en una màquina per tal de poder dur a terme la comunicació. En aquest punt és on entra en joc el **port**, que ens identifica cada una de les aplicacions que estan realitzant una comunicació dins una màquina. Així doncs, per dur a terme una connexió caldrà especificar l'adreça IP de la màquina i el port de l'aplicació amb la que ens volem comunicar.

![ra1-016](./img/ra1-016.png)

#### 1.11.3 Ports coneguts i ports efímers

Els números de port TCP i UDP ocupen 16 bits i poden tenir valors entre 0 i 65535. Habitualment es classifiquen així:

* **0–1023:** ports de sistema o ben coneguts, associats a serveis habituals.
* **1024–49151:** ports registrats per aplicacions i serveis.
* **49152–65535:** ports dinàmics o privats, utilitzats sovint com a ports efímers dels clients.

Un servidor acostuma a escoltar en un port conegut, mentre que el sistema operatiu assigna temporalment un port efímer al client. La selecció concreta del rang efímer pot variar segons el sistema operatiu.

#### 1.11.4 Concepte de socket

Una connexió és un parell *adreça IP:port*. No hi poden haver dues connexions iguals en un mateix instant en tota la xarxa. El que sí que és possible és que un dispositiu tingui dues connexions d'adreces diferents sobre el mateix port. El protocol TCP utilitza el concepte de connexió per a identificar les transmissions.

Per a que es pugui crear una connexió, un dels extrems ha de fer un obertura passiva d'un port. Això és posar-se a escoltar sobre un port a l'espera de connexions. A continuació el client és qui haurà de fer una connexió activa, i connectar-se al port obert per part del servidor.

La comanda *netstat* ens permet veure les connexions obertes en un ordinador.

![ra1-017](./img/ra1-017.png)

**Figura 1.18.** *Exemple de connexions TCP actives*

#### 1.11.5 Diferències entre TCP i UDP

Els dos protocols principals de la capa de transport són **UDP** i **TCP**. El primer ofereix un servei no orientat a connexió i sense garanties d'entrega; el segon ofereix una transferència fiable i orientada a connexió.

> **Atenció:** «Fiable» no vol dir que TCP faci que una aplicació sigui segura: **TCP tracta l'entrega ordenada de bytes**. L'autenticació, el xifratge i el control d'accés corresponen a altres mecanismes i capes.

### 1.12 Protocol UDP

#### 1.12.1 Característiques d'UDP

El protocol UDP proporciona una manera per tal que les aplicacions s'enviïn datagrames IP sense haver d'establir una connexió.

El protocol **UDP** (*User Datagram Protocol*) proporciona una manera senzilla perquè les aplicacions enviïn datagrames IP sense establir connexió prèvia ni incorporar mecanismes propis de recuperació d'errors, retransmissió o reordenació.

El protocol UDP proporciona una comunicació molt senzilla entre les aplicacions de dos ordinadors. De la mateixa manera que el protocol IP, l'UDP és:

* **No orientat a connexió:** no s'estableix una connexió prèvia amb l'altre extrem per transmetre un missatge UDP. Els missatges s'envien i aquest poden arribar duplicat o arribar desordenats al destí.
* **No fiable:** els missatges UDP es poden perdre o arribar corruptes a destí.

#### 1.12.2 Servei no orientat a connexió

UDP no estableix una connexió prèvia amb l'altre extrem abans de transmetre un missatge.

#### 1.12.3 Estructura del datagrama UDP

![ra1-018](./img/ra1-018.png)

![ra1-019](./img/ra1-019.png)

#### 1.12.4 Camps de la capçalera UDP

* **Port UDP origen:** (16 bits, opcional) numero de port de la màquina origen
* **Port UDP destí:** (16 bits) número de port de la màquina destí
* **Longitud del missatge UDP** (16 bits) Especifica la longitud en bytes del missatge UDP incloent la capçalera. La longitud mínima és de 8 bytes.
* **Suma de verificació UDP:** (16 bits, opcional): suma de comprovació d'errors del missatge
* **Dades:** dades que envien les aplicacions.

#### 1.12.5 Aplicacions habituals

UDP és adequat quan es prioritzen la simplicitat, la baixa latència o el control de la transmissió per part de l'aplicació. Alguns usos habituals són:

* consultes DNS senzilles
* DHCP per obtenir configuració de xarxa
* NTP per sincronitzar l'hora
* veu, vídeo en temps real i videojocs, quan és preferible continuar que esperar una retransmissió
* protocols moderns com QUIC, que implementen les seves garanties sobre UDP.

L'ús d'UDP no implica necessàriament que l'aplicació sigui poc fiable: l'aplicació pot incorporar els seus propis ACK, retransmissions o control de congestió.

#### 1.12.6 Interpretació hexadecimal d'un datagrama UDP

La capçalera UDP sempre ocupa 8 bytes. Per interpretar-la cal separar els bytes en quatre camps de 16 bits i convertir-los de base hexadecimal a decimal.

Suposem la capçalera següent:

C0 00 00 35 00 14 A1 B2

* Port origen: C000 = 49152.
* Port destí: 0035 = 53, habitualment DNS.
* Longitud: 0014 = 20 bytes, per tant, hi ha 12 bytes de dades.
* Checksum: A1B2.

Quan UDP està encapsulat dins d'IPv4, el primer byte UDP es troba després de la capçalera IP, la longitud de la qual s'obté del camp IHL.

> **Exemple:** **Donada la següent captura de xarxa en format hexadecimal, indica el valor dels camps que es demanen a continuació:**
>
> |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
> | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
> | 3C | 52 | 82 | AB | 71 | 09 | 00 | 25 | 96 | FE | 12 | 34 | 08 | 00 | 45 | 00 |
> | 00 | 48 | A1 | B2 | 40 | 00 | 40 | 11 | D7 | E8 | AC | 10 | 22 | 38 | C0 | A8 |
> | 32 | 19 | C3 | 50 | 00 | 35 | 00 | 34 | 61 | F1 | 12 | 34 | 01 | 00 | 00 | 01 |
> | 00 | 00 | 00 | 00 | 00 | 00 | 07 | 6D | 6F | 6F | 64 | 6C | 65 | 31 | 0E | 63 |
> | 61 | 72 | 6C | 65 | 73 | 76 | 61 | 6C | 6C | 62 | 6F | 6E | 61 | 03 | 63 | 61 |
> | 74 | 00 | 00 | 01 | 00 | 01 |  |  |  |  |  |  |  |  |  |  |
>
> * **Quina és l'adreça física de destinació?** 3C:52:82:AB:71:09
>
> * **Quina és l'adreça física d'origen?** 00:25:96:FE:12:34
>
> * **Quin tipus de trama és?** El camp EtherType és 08:00, per tant, la trama transporta un paquet IPv4.
>
> * **Quins flags IP estan activats?** 
>
>   El camp format pels flags i el desplaçament és 40:00.
>
>   En binari:
>
>   $$
>   40:00 = 0100\,0000\,0000\,0000
>   $$
>
>   Està activat el flag **DF** (*Don't Fragment*), que indica que el paquet no es pot fragmentar.
>
> * **Quin és el desplaçament del fragment IP?** El desplaçament és 0, perquè els 13 bits del camp *Fragment Offset* tenen valor zero.
>
> * **Quin és el TTL?**
>
>   El TTL és 40 hexadecimal:
>
>   $$
>   \text{0x40} = 64
>   $$
>
>   Per tant, el TTL és de **64 salts**.
>
> * **Quin protocol de transport conté el paquet IPv4?**
>
>   El camp Protocol de la capçalera IPv4 té el valor 11 hexadecimal:
>
>   $$
>   \text{0x11} = 17
>   $$
>
>   El número de protocol IP 17 correspon a **UDP**.
>
> * **Quina és l'adreça IP d'origen en hexadecimal?** AC:10:22:38
>
> * **Quina és l'adreça IP de destinació en hexadecimal?** C0:A8:32:19
>
> * **Quina és l'adreça IP d'origen en decimal?**
>
>   $$
>   \text{AC} = 172
>   $$
>
>   $$
>   \text{10} = 16
>   $$
>
>   $$
>   \text{22} = 34
>   $$
>
>   $$
>   \text{38} = 56
>   $$
>
>   Per tant: 172.16.34.56
>
> * **Quina és l'adreça IP de destinació en decimal?**
>
>   $$
>   \text{C0} = 192
>   $$
>
>   $$
>   \text{A8} = 168
>   $$
>
>   $$
>   \text{32} = 50
>   $$
>
>   $$
>   \text{19} = 25
>   $$
>
>   Per tant: 192.168.50.25
>
> * **Quin és el port UDP d'origen?**
>
>   Els dos primers bytes de la capçalera UDP són C3:50.
>
>   $$
>   \text{0xC350} = 50000
>   $$
>
>   Per tant, el port UDP d'origen és el **50000**.
>
> * **Quin és el port UDP de destinació?**
>
>   Els bytes del port de destinació són 00:35.
>
>   $$
>   \text{0x0035} = 53
>   $$
>
>   Per tant, el port UDP de destinació és el **53**, utilitzat habitualment pel protocol DNS.
>
> * **Quina és la longitud del datagrama UDP?**
>
>   El camp de longitud UDP té el valor 00:34.
>
>   $$
>   \text{0x0034} = 52
>   $$
>
>   Per tant, el datagrama UDP ocupa **52 bytes**, incloent:
>
>   $$
>   \text{8 bytes de capçalera} + \text{44 bytes de dades}
>   $$
>
> * **Quin és el checksum UDP?**
>
>   El checksum del datagrama UDP és: 61:F1
>
> * **Quins són els cinc primers bytes de les dades UDP?**
>
>   La capçalera UDP ocupa 8 bytes:
>
>   $$
>   \underbrace{\text{C3 50 00 35 00 34 61 F1}}_{\text{capçalera UDP}}
>   $$
>
>   Per tant, els cinc primers bytes de les dades són: 12:34:01:00:00
>
>   Aquests bytes formen l'inici d'un missatge DNS. Els bytes 12:34 corresponen a l'identificador de la consulta DNS i els bytes següents contenen els flags i els comptadors del missatge.

### 1.13 Protocol TCP

#### 1.13.1 Característiques de TCP

El protocol **TCP**(Transmission Control Protocol) és un protocol basat en IP i que:

* **Orientat a connexió:** és necessari establir una connexió entre les dues màquines per tal de poder transmetre informació. Aquestes dades arribaran, a través de la connexió, de forma íntegra i sense duplicats al destí. Finalment, serà necessari tancar la connexió.
* **Fiable:** la informació enviada arribarà de forma correcta al receptor.

Per aquests dos motius anteriors, una aplicació que es comuniqui amb una altra a través de TCP pot donar per fer que allò que rep és correcte.

El protocol TCP envia un flux de dades no estructurat. Això vol dir que les dades que s'envien són bytes que han d'entendre les aplicacions que estan realitzant la comunicació. El protocol no estructura aquestes dades, únicament envia bytes entre una aplicació i una altra.

#### 1.13.2 Servei orientat a connexió

És necessari establir una connexió entre les dues màquines abans de transmetre informació i tancar-la quan la comunicació ha finalitzat.

#### 1.13.3 Establiment d'una connexió

Abans de poder transmetre cap informació a través del protocol TCP cal obrir una connexió. Per fer-ho cal que una màquina obri de forma passiva un port i una altra s'hi connecti fent una obertura de forma activa. El mecanisme per realitzar aquesta connexió consta de tres passos:

![ra1-020](./img/ra1-020.png)

**El procediment és el següent:**

1. La màquina que vol iniciar la connexió fa una obertura activa enviant a l'altre extrem un paquet amb el flag SYN activat. En el mateix segment informa del número de seqüència que utilitzarà per enviar els seus missatges, en aquest cas x.
2. La màquina receptora, habitualment un servidor, rep el segment amb el bit SYN activat i respon amb una confirmació ACK, indicant el número de segment que hauria d'arribar-li en la propera transmissió per part del client, en aquest cas x+1. A més, si vol obrir una connexió amb el client enviarà el paquet amb el flag SYN activat i informarà del número de seqüència del primer paquet que enviarà, y.
3. La màquina client rep el segment des del servidor confirmant la connexió. Com que el servidor també ha enviat una sol·licitud de connexió, procedirà a obrir-la enviant l'ACK amb el nombre de segment que espera rebre per part del servidor (y+1), i comença a enviar les dades amb el segment x+1.

#### 1.13.4 Números de seqüència i d'ACK

El número de seqüència indica el primer byte transportat pel segment. El número d'ACK indica el següent byte que el receptor espera rebre.

#### 1.13.5 Transmissió fiable

TCP ofereix una transferència fiable, ordenada i sense duplicats mitjançant confirmacions i retransmissions.

#### 1.13.6 Detecció de pèrdues

En ocasions els paquets poden perdre's durant la comunicació, en tal cas com que TCP és un protocol fiable cal disposar d'un mecanisme de reenviament de la informació.

El funcionament és el següent:

![ra1-021](./img/ra1-021.png)

#### 1.13.7 Temporitzadors i retransmissions

L'emissor envia un paquet, aquest a mitja comunicació es perd i per tant no arriba al destí. L'emissor en el moment de l'enviament posa en marxa un temporitzador per aquest enviament. Si passat un cert temps no es rep la confirmació d'arribada del paquet, aquest es considerarà perdut i es farà un reenviament de la informació.

És per aquest motiu que és important mesurar bé la latència de la xarxa i el temps de reenviament dels paquets, ja que si no està ben calculat es poden fer reenviament no necessaris o trigar massa temps en realitzar els reenviaments de paquets perduts.

#### 1.13.8 Control de flux

El camp finestra indica el nombre de bytes que es poden enviar abans de rebre una confirmació.

![ra1-022](./img/ra1-022.png)

#### 1.13.9 Finestra lliscant

Segons el que hem vist fins ara quan enviem un paquet, esperem a rebre la confirmació de la recepció del mateix abans d'enviar el següent. Aquest mètode no és molt òptim pel que fa a eficiència d'enviament, sobretot si la latència de la xarxa és elevada, en tal cas la confirmació arribarà després d'un temps elevat i haurem d'esperar molt de temps a poder enviar el següent paquet.

Per solucionar-ho existeix l'anomenat *protocol de finestra lliscant* el qual permet l'enviament d'un nombre determinat de paquets a la vegada i anar enviant un paquet nou per cada una de les confirmacions que arribin.

![ra1-023](./img/ra1-023.png)

#### 1.13.10 Tancament d'una connexió

Quan una aplicació ja no té més dades a enviar, ha de tancar la connexió amb la màquina destí.

![ra1-024](./img/ra1-024.png)

El tancament de les connexions és quelcom més complicat ja que les connexions son *full-duplex* i cal tancar-les cada una d'elles de forma independent.

1. La màquina que ja no té més dades a transmetre envia un segment (x) amb el flag FIN activat, i tanca la connexió en aquest sentit d'enviament. Però la connexió en sentit contrari segueix oberta.
2. La màquina receptora rep la petició de finalitzar la connexió. Enlloc de tancar ella també la connexió el que fa és passar a l'aplicació la petició de tancament de connexió. Es produeix un lapse de temps fins que l'aplicació decideix tancar la connexió. A la vegada envia un ACK del segment de petició de tancament de connexió.
3. La primera màquina rep l'ACK amb valor x+1.
4. Quan l'aplicació de la màquina receptora decideix tancar la connexió, la màquina envia un segment amb el flag FIN activat a la primera màquina amb num de segment y, i tanca la connexió.
5. La primera màquina rep el segment amb el flag FIN activat i respon amb el corresponent ACK amb número de segment y+1
6. La màquina receptora rep l'ACK.

#### 1.13.11 Estructura de la capçalera TCP

A l'hora de realitzar la comunicació el flux de dades que una aplicació vol enviar es divideix en un o més segments TCP. Aquests segments seran incorporats en el camp de dades dels datagrames IP. Per facilitar el control de flux de la informació els bytes de l'aplicació s'enumeren. D'aquesta manera, cada segment indica en la seva capçalera el primer byte que transporta. Les confirmacions o ACK representen el següent byte que s'espera rebre.

![ra1-025](./img/ra1-025.png)

* **Port origen:** (16 bits) port de la màquina origen. Necessari per identificar la connexió actual.
* **Port destí:** (16 bits) port de la màquina destí.
* **Número de seqüència:** (32 bits) indica el número de seqüència del primer byte que transporta el segment
* **Número d'ACK:** (32 bits) indica el número de seqüència del següent byte que s'espera rebre. Amb aquest camp s'indica que els bytes anteriors s'han rebut correctament.
* **HLEN:** (4 bits) longitud de la capçalera mesurada en paraules de 4 bytes (32 bits). El valor mínim és 5, que correspon a un segment sense dades (20 bytes)
* **Reservat:** (6 bits) bits reservats per a un possible ús futur
* **Bits de codi** (6 bits) Aquests bits indiquen el propòsit i el contingut del paquet. A continuació veiem el significat de cada un d'ells:
* **Finestra**(16 bits) nombre de bytes que s'enviaran abans no s'enviï un ACK. El nombre d'ACK serà el següent al byte previst.
* **Suma de verificació:**(16 bits) suma de comprovació d'errors del segment actual.
* **Punter d'urgència:** (16 bits) s'utilitza quan es transmeten dades d'urgència que tenen preferència sobre les altres dades. En aquest cas s'envia la posició del següent byte després de les dades urgents. És a dir, s'indica on acaben les dades urgents. Per tant, en un segment es poden estar enviant dades urgents i normals.
* **Opcions:** (variable) si està present indica la mida màxima del segment que serà acceptat.
* **Farciment:** juntament amb les opcions fa que el camp ocupi 32 bits.
* **Dades:** informació que envia l'aplicació.

#### 1.13.12 Flags TCP

* **URG:** Indica que el camp *punter d'urgència* té un valor vàlid.
* **ACK:** indica que el camp *número d'ACK* té un valor vàlid, és a dir el segment actual conté un ACK. En un mateix paquet es pot portar dades cap a un sentit, i confirmacions en l'altre.
* **PSH:** l'aplicació ha demanat una operació *push*. Envia les dades del buffer sense esperar a tenir el segment ple.
* **RST:** interrupció de la connexió actual, es tancarà i es tornarà a obrir de nou.
* **SYN:** sincronització dels números de seqüència. Quan es crea una connexió es fa servir per indicar a l'altre extrem quin serà el primer nombre de seqüència que es farà servir en la connexió. No té per què ser el 0.
* **FIN:** indica a l'altre extrem de la connexió que ja no hi ha més dades a transmetre. S'utilitza per demanar el tancament de la connexió actual.

#### 1.13.13 Interpretació hexadecimal d'un segment TCP

La capçalera TCP té una longitud mínima de 20 bytes. Suposem els bytes següents:

C0 00 01 BB 00 00 03 E8 00 00 07 D0 50 18 10 00 AB CD 00 00

* Port origen: C000 = 49152.
* Port destí: 01BB = 443.
* Número de seqüència: 000003E8 = 1000.
* Número d'ACK: 000007D0 = 2000.
* *Data Offset*: el primer nibble de 50 és 5, la capçalera ocupa $5 \times 4 = 20\text{ bytes}$.
* Flags: 18 activa ACK i PSH.
* Finestra: 1000 = 4096 bytes.
* Checksum: ABCD.
* Punter d'urgència: 0000.

Per trobar les dades cal sumar la longitud de la capçalera Ethernet, la longitud indicada per l'IHL d'IPv4 i la longitud indicada pel *Data Offset* de TCP.

> **Exemple:** **Donada la següent captura de xarxa en format hexadecimal, indica el valor dels camps que es demanen a continuació:**
>
> |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
> | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
> | 3C | 52 | 82 | AB | 71 | 09 | 00 | 25 | 96 | FE | 12 | 34 | 08 | 00 | 45 | 00 |
> | 00 | 48 | A1 | B2 | 40 | 00 | 40 | 06 | D7 | F3 | AC | 10 | 22 | 38 | C0 | A8 |
> | 32 | 19 | C3 | 50 | 01 | BB | 12 | 34 | 56 | 78 | 9A | BC | DE | F0 | 50 | 18 |
> | 72 | 10 | 8E | E9 | 00 | 00 | 47 | 45 | 54 | 20 | 2F | 69 | 6E | 64 | 65 | 78 |
> | 2E | 68 | 74 | 6D | 6C | 20 | 48 | 54 | 54 | 50 | 2F | 31 | 2E | 31 | 0D | 0A |
> | 0D | 0A | 41 | 42 | 43 | 44 |  |  |  |  |  |  |  |  |  |  |
>
> * **Quina és l'adreça física destí?** 3C:52:82:AB:71:09
>
> * **Quina és l'adreça física origen?** 00:25:96:FE:12:34
>
> * **Quin tipus de trama és?** 08:00, per tant transporta un paquet IPv4.
>
> * **Quins flags IP estan activats?** El camp és 40:00. Està activat el flag DF (*Do Not Fragment*)
>
> * **Quin és el desplaçament del fragment IP?** 0. Els 13 bits del desplaçament tenen valor zero.
>
> * **Quin és el TTL?** 40 hexadecimal, és a dir, 64 decimal.
>
> * **Quina és l'adreça IP origen en hexadecimal?** AC:10:22:38
>
> * **Quina és l'adreça IP destí en hexadecimal?** C0:A8:32:19
>
> * **Quina és l'adreça IP origen en decimal?** 172.16.34.56
>
> * **Quina és l'adreça IP destí en decimal?** 192.168.50.25
>
> * **Quin és el port TCP origen?** C3:50 = 50000
>
> * **Quin és el port TCP destí?** 01:BB = 443 (HTTPS).
>
> * **Quin és el número de seqüència TCP?** 12:34:56:78 = 305419896.
>
> * **Quin és el número d'ACK?** 9A:BC:DE:F0 = 2596069104.
>
> * **Quina és la mida de la finestra?** 72:10 = 29200 bytes.
>
> * **Quins són els 5 primers bytes del segment de dades TCP?** 47:45:54:20:2F, que en ASCII correspon a GET /.

### 1.14 Encapsulament complet de les dades

#### 1.14.1 Encapsulament a l'emissor

Finalment veurem com s'encapsula la informació per viatjar des de l'aplicació a la xarxa:

![ra1-026](./img/ra1-026.png)

#### 1.14.2 Desencapsulament al receptor

Quan el senyal arriba al receptor, la PHY recupera els bits i la MAC reconstrueix la trama. Si l'FCS és correcte i la destinació és acceptable, Ethernet elimina la seva capçalera i entrega el paquet al protocol indicat per EtherType.

IP comprova la seva capçalera i entrega la càrrega al protocol de transport indicat. TCP o UDP utilitza el port de destinació per lliurar les dades al procés adequat. Finalment, l'aplicació interpreta el missatge segons el seu protocol.

$$
\text{Bits} \rightarrow \text{trama} \rightarrow \text{paquet} \rightarrow \text{segment o datagrama} \rightarrow \text{dades d'aplicació}
$$

#### 1.14.3 Informació afegida per cada capa

**Taula 1.10.** *Informació de control afegida durant l'encapsulament*

| Capa | Informació afegida | Finalitat |
| :---: | :---: | :---: |
| **Aplicació** | Capçalera del protocol d'aplicació | Expressar una petició, resposta o operació del servei. |
| **Transport** | Ports, seqüència, ACK o longitud | Identificar processos i gestionar la comunicació d'extrem a extrem. |
| **Xarxa** | IP origen/destí, TTL i protocol | Encaminament entre xarxes i identificació del protocol superior. |
| **Enllaç** | MAC origen/destí, EtherType i FCS | Entrega al següent salt i detecció d'errors locals. |
| **Física** | Codificació, sincronització i senyal | Transmissió real dels bits o símbols pel medi. |

#### 1.14.4 Què canvia quan el paquet travessa un router?

Un router rep una trama, n'extreu el paquet IP i decideix el següent salt. Després crea una **nova trama** adequada al següent enllaç. Per tant, les adreces MAC i l'FCS canvien a cada salt.

En IPv4 el router redueix el TTL i recalcula el checksum de la capçalera. Les adreces IP d'origen i de destinació es mantenen habitualment d'extrem a extrem, excepte si intervé un mecanisme com NAT. Els ports TCP o UDP també es mantenen, excepte en traduccions que els modifiquin.

> **Idea clau:** Les adreces MAC identifiquen el salt local actual, les adreces IP identifiquen els extrems lògics i permeten encaminar el paquet entre xarxes.

#### 1.14.5 Exemple complet d'una comunicació

Suposem que un ordinador de l'aula obre una pàgina HTTPS allotjada fora de la xarxa local:

1. L'aplicació obté l'adreça IP del servidor mitjançant DNS.
2. El client obre una connexió TCP des d'un port efímer cap al port 443 del servidor.
3. TCP crea segments i IP hi afegeix les adreces IP d'origen i de destinació.
4. L'ordinador comprova la màscara i detecta que el servidor és remot.
5. La trama Ethernet utilitza com a MAC de destinació la MAC de la passarel·la, no la del servidor remot.
6. El *switch* entrega la trama al router. Cada router elimina la trama rebuda i crea una altra per al següent enllaç.
7. El servidor desencapsula les dades, respon i el procés es repeteix en sentit contrari.

### 1.15 Activitats del tema

Aquí tens [activitats](../exercicis/ra1-activitats-apunts.md) per repassar els apunts.

### 1.16 Resum

#### 1.16.1 Idees que cal recordar

**En acabar aquest capítol has de recordar...**

* Una xarxa combina dispositius finals, equips d’interconnexió, medis de transmissió i protocols.
* Les xarxes es poden classificar segons l’abast, el control d’accés i la topologia. En xarxes locals modernes, l’estrella amb *switch* és una opció habitual.
* El model OSI separa la comunicació en set capes, TCP/IP és la pila de protocols que sustenta Internet.
* IP treballa a la capa de xarxa, UDP i TCP ofereixen serveis de transport amb característiques diferents.
* L’encapsulament afegeix informació de control a cada capa perquè les dades puguin circular i ser interpretades correctament.

#### 1.16.2 Taula d’equivalències OSI–TCP/IP

**Taula 1.11.** *Equivalència final entre capes i exemples*

| Didàctic | OSI | TCP/IP | Exemples |
| :---: | :---: | :---: | :---: |
| **Aplicació** | 7, 6 i 5 | Aplicació | HTTP, DNS, DHCP, SSH. |
| **Transport** | 4 | Transport | TCP, UDP, ports. |
| **Xarxa** | 3 | Internet | IPv4, IPv6, ICMP, routers. |
| **Enllaç** | 2 | Accés a la xarxa | Ethernet MAC, Wi-Fi MAC, trames, adreces MAC. |
| **Física** | 1 | Accés a la xarxa | Cables, fibra, ràdio, codificació i senyalització. |

#### 1.16.3 Mapa de protocols, estàndards i codificacions

**Taula 1.12.** *Protocols, estàndards i codificacions del tema*

| Tipus | Exemples | Funció |
| :---: | :---: | :---: |
| **Protocol** | IPv4, TCP, UDP | Regles de comunicació entre entitats de la mateixa capa. |
| **Estàndard de xarxa** | IEEE 802.3, IEEE 802.11 | Defineix una família tecnològica amb funcions MAC i PHY. |
| **Mecanisme MAC** | CSMA/CD, CSMA/CA | Regula l’accés a un medi compartit. |
| **Codificació de blocs** | 4B/5B, 8b/10b, 64b/66b | Transforma grups de bits i incorpora propietats de sincronització o control. |
| **Senyalització** | Manchester, MLT-3, PAM | Representa els símbols mitjançant transicions o nivells físics. |

#### 1.16.4 Vocabulari essencial

* **Encapsulament** Procés d’afegir informació de control a les dades mentre baixen per la pila.
* **PDU** Unitat de dades tractada per una capa o protocol.
* **MAC** Part de l’enllaç que gestiona trames, adreces i accés al medi.
* **PHY** Part física que converteix dades en símbols i senyals.
* **Trama** PDU de la capa d’enllaç.
* **Paquet** PDU de la capa de xarxa.
* **Segment** PDU habitual de TCP.
* **Datagrama** PDU habitual d’UDP i terme també utilitzat per IP.
* **EtherType** Camp Ethernet que identifica el protocol encapsulat.
* **FCS** Camp final d’una trama que conté el CRC de comprovació.
* **MTU** Mida màxima del paquet que un enllaç pot transportar sense fragmentar.
* **Port** Identificador lògic d’un procés de transport.
* **Backoff** Temps d’espera, habitualment aleatori, abans d’un nou intent de transmissió.