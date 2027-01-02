# Índex

* [RA9](#ra9)
* [ACL](#acl)
  * [9.1 Introducció](#91-introducció)
  * [9.2 Ús de les ACL](#92-ús-de-les-acl)
  * [9.3 Filtratge de paquets](#93-filtratge-de-paquets)
    * [9.3.1 Recordatori de la connexió TCP](#931-recordatori-de-la-connexió-tcp)
    * [9.3.2 Exemple de filtratge de paquets](#932-exemple-de-filtratge-de-paquets)
  * [9.4 Funcionament de les ACL](#94-funcionament-de-les-acl)
    * [9.4.1 ACL d'entrada i ACL de sortida](#941-acl-dentrada-i-acl-de-sortida)
    * [9.4.2 Processament seqüencial de les ACE](#942-processament-seqüencial-de-les-ace)
    * [9.4.3 Denegació implícita](#943-denegació-implícita)
  * [9.5 Tipus i identificació de les ACL](#95-tipus-i-identificació-de-les-acl)
    * [9.5.1 ACL estàndard](#951-acl-estàndard)
    * [9.5.2 ACL esteses](#952-acl-esteses)
    * [9.5.3 ACL numerades i ACL amb nom](#953-acl-numerades-i-acl-amb-nom)
  * [9.6 Planificació de les ACL](#96-planificació-de-les-acl)
    * [9.6.1 Les tres P](#961-les-tres-p)
    * [9.6.2 Col·locació de les ACL](#962-collocació-de-les-acl)
  * [9.7 ACL estàndard](#97-acl-estàndard)
    * [9.7.1 Lògica de processament](#971-lògica-de-processament)
    * [9.7.2 Sintaxi d'una ACL estàndard numerada](#972-sintaxi-duna-acl-estàndard-numerada)
    * [9.7.3 Aplicació de l'ACL a una interfície](#973-aplicació-de-lacl-a-una-interfície)
    * [9.7.4 ACL estàndard amb nom](#974-acl-estàndard-amb-nom)
    * [9.7.5 Modificació d'una ACL estàndard](#975-modificació-duna-acl-estàndard)
  * [9.8 ACL esteses](#98-acl-esteses)
    * [9.8.1 Sintaxi d'una ACL estesa](#981-sintaxi-duna-acl-estesa)
    * [9.8.2 Exemple: permetre trànsit web](#982-exemple-permetre-trànsit-webb)
    * [9.8.3 Exemple: bloquejar FTP entre dues xarxes](#983-exemple-bloquejar-ftp-entre-dues-xarxes)
    * [9.8.4 ACL esteses amb nom](#984-acl-esteses-amb-nom)
    * [9.8.5 Modificació d'una ACL estesa](#985-modificació-duna-acl-estesa)
  * [9.9 Verificació de les ACL](#99-verificació-de-les-acl)
  * [9.10 Seqüència de treball recomanada](#910-seqüència-de-treball-recomanada)

# RA9

## ACL

> **Objectius d'aprenentatge** En acabar aquest capítol, hauries de ser capaç de:
>
> * explicar què és una llista de control d'accés (ACL) i per a què s'utilitza
> * descriure quina informació d'un paquet pot analitzar una ACL
> * diferenciar una ACL d'entrada d'una ACL de sortida
> * explicar el processament seqüencial de les ACE i la denegació implícita
> * diferenciar les ACL estàndard de les ACL esteses
> * identificar ACL numerades i ACL amb nom
> * decidir on convé col·locar una ACL estàndard o estesa
> * configurar ACL estàndard i esteses en Cisco IOS
> * aplicar una ACL a una interfície i modificar-ne les ACE
> * verificar la configuració d'una ACL.

> **Idea clau:** Una ACL és una llista seqüencial d'instruccions *permit* i *deny*. El router les examina en ordre i aplica la primera ACE que coincideix amb el paquet.

### 9.1 Introducció

La seguretat de xarxa és un tema molt ampli, i gran part d'aquest tema es troba més enllà de l'àmbit d'aquest curs. Tot i això, una de les habilitats més importants que necessita un administrador de xarxa és el domini de les llistes de control d'accés (ACL).

Els dissenyadors de xarxa utilitzen tallafocs per protegir les xarxes d'ús no autoritzat. Els tallafocs són solucions de maquinari o de programari que apliquen les polítiques de seguretat de la xarxa. Imagineu un pany a la porta d'una habitació dins d'un edifici. El pany permet que només els usuaris autoritzats que tenen una clau o una targeta d'accés hi puguin entrar. De la mateixa manera, un tallafoc filtra els paquets no autoritzats o potencialment perillosos i impedeix que ingressin a la xarxa.

En un router Cisco, podeu configurar un firewall simple que proporcioni capacitats bàsiques de filtratge de trànsit mitjançant ACL. Els administradors utilitzen les ACL per aturar el trànsit o per permetre només trànsit específic a les seves xarxes.

Una ACL és una llista seqüencial d'instruccions **permit** (permetre) o **deny** (denegar) que s'apliquen als protocols de capa superior o a les adreces. Les ACL són una eina potent per controlar el trànsit cap a i des de la xarxa. Es poden configurar ACL per als protocols de xarxa encaminada.

El motiu més important per configurar ACL és aportar seguretat a una xarxa. Aquest capítol explica com utilitzar les ACL estàndard i esteses com a part d'una solució de seguretat. S'hi inclouen consells, consideracions, recomanacions i pautes generals sobre com utilitzar les ACL.

### 9.2 Ús de les ACL

Quan les configura, les ACL poden realitzar les tasques següents:

* Limitar el trànsit de la xarxa per augmentar-ne el rendiment. Per exemple, si la política corporativa no permet el trànsit de vídeo a la xarxa, es poden configurar i aplicar ACL que bloquegin aquest trànsit.
* Proporcionar control del flux de trànsit. Les ACL poden restringir el lliurament d'actualitzacions d'encaminament i preservar ample de banda quan no són necessàries.
* Proporcionar un nivell bàsic de seguretat per accedir a la xarxa. Per exemple, es pot restringir l'accés a la xarxa de recursos humans als usuaris autoritzats.
* Filtrar el trànsit segons el tipus de trànsit. Per exemple, una ACL pot permetre el trànsit de correu electrònic, però bloquejar el trànsit de Telnet.
* Filtrar els hosts per permetre'ls o denegar-los l'accés als serveis de xarxa, com ara FTP o HTTP.

Els encaminadors no tenen ACL configurades per defecte, per la qual cosa no filtren el trànsit per defecte.

El trànsit s'encamina només en funció de la informació de la taula d'encaminament. No obstant això, quan s'aplica una ACL a una interfície, l'encaminador realitza la tasca addicional d'avaluar els paquets que passen per aquella interfície per determinar si es poden reenviar.

A més de permetre o denegar trànsit, les ACL es poden utilitzar per seleccionar tipus de trànsit per analitzar, reenviar o processar d'altres maneres. Per exemple, es poden utilitzar ACL per classificar trànsit i aplicar-hi posteriorment un processament diferenciat.

A la il·lustració es mostra una topologia d'exemple a la qual es poden aplicar ACL.

![ra9-048](./img/ra9-048.png)

### 9.3 Filtratge de paquets

#### 9.3.1 Recordatori de la connexió TCP

Per entendre algunes ACL esteses, especialment les que filtren ports TCP, convé recordar com funciona l'establiment d'una connexió TCP.

![ra9-049](./img/ra9-049.png)

El filtratge de paquets, de vegades anomenat filtratge de paquets estàtic, controla l'accés a una xarxa mitjançant l'anàlisi dels paquets entrants i sortints i la transferència o el descart d'aquests segons determinats criteris, com l'adreça IP d'origen, l'adreça IP de destinació i el protocol inclòs al paquet.

Quan reenvia o denega els paquets segons les regles de filtratge, un router funciona com a filtre de paquets. Quan arriba un paquet a un router que filtra paquets, el router extreu certa informació de la capçalera. Amb aquesta informació decideix si el paquet pot passar o s'ha de descartar segons les regles configurades.

Un router també pot realitzar filtratge de paquets a la capa de transport. Pot filtrar paquets segons el port d'origen i de destinació del segment TCP o UDP. Aquestes regles es defineixen amb ACL.

Una ACL és una llista seqüencial d'instruccions *permit* o *deny*, conegudes com a entrades de control d'accés o ACE. Les ACE es poden crear per filtrar trànsit segons criteris com l'adreça d'origen, l'adreça de destinació, el protocol i els números de port.

Per avaluar el trànsit de la xarxa, una ACL pot extreure informació de la capçalera de capa 3:

* Adreça IP d'origen.
* Adreça IP de destinació.
* Tipus de missatge ICMP.

Una ACL estesa també pot utilitzar informació de la capa 4:

* Port TCP o UDP d'origen.
* Port TCP o UDP de destinació.

#### 9.3.2 Exemple de filtratge de paquets

Per entendre com utilitza el router el filtratge de paquets, imagineu que es col·loca un guarda en una porta tancada amb clau. Les instruccions del guarda són que només permeti l'accés per aquesta porta a aquelles persones els noms de les quals apareixen en una llista. El guarda filtra les persones segons el criteri que els noms apareguin a la llista autoritzada. Les ACL funcionen de manera similar: prenen decisions sobre la base de criteris establerts.

Per exemple, una ACL es pot configurar per permetre l'accés web als usuaris de la xarxa A, però denegar la resta de serveis als usuaris d'aquesta xarxa. També es pot denegar l'accés HTTP als usuaris de la xarxa B, però permetre que tinguin tots els altres tipus d'accés.

Per a aquesta situació, el filtre de paquets examina cada paquet de la manera següent:

* Si el paquet és un SYN de TCP de la xarxa A que utilitza el port 80, té permís per passar. La resta de tipus d'accés es deneguen a aquests usuaris.
* Si el paquet és un SYN de TCP de la xarxa B que utilitza el port 80, es bloqueja. Tot i això, es permet la resta de tipus d'accés.

Aquest és només un exemple senzill. Es poden configurar diverses regles per permetre o denegar altres serveis a usuaris específics.

![ra9-050](./img/ra9-050.png)

### 9.4 Funcionament de les ACL

Les ACL defineixen el conjunt de regles que proporcionen un control addicional per als paquets que ingressen per les interfícies d'entrada, per als que es retransmeten a través del router i per als que surten per les interfícies de sortida del router. **Les ACL no operen sobre paquets que s'originen al mateix router.**

#### 9.4.1 ACL d'entrada i ACL de sortida

Les ACL es configuren per aplicar-se al trànsit entrant o al trànsit sortint.

* **ACL d'entrada:** els paquets entrants es processen abans d'encaminar-se a la interfície de sortida. Les ACL d'entrada són eficaces perquè estalvien la cerca d'encaminament si el paquet es descarta. Si les proves permeten el paquet, aquest es processa per a l'encaminament.
* **ACL de sortida:** els paquets s'encaminen primer a la interfície de sortida i després es processen mitjançant l'ACL de sortida. Les ACL de sortida són útils quan el mateix filtre s'aplica als paquets que provenen de diverses interfícies d'entrada abans de sortir per la mateixa interfície.

#### 9.4.2 Processament seqüencial de les ACE

Quan el trànsit ingressa al router, es compara amb totes les ACE en l'ordre en què les entrades es troben a l'ACL. El router continua processant les ACE fins que troba una coincidència. Quan troba la primera coincidència, processa el paquet i ja no examina més ACE de la llista.

> **Idea clau:** L'ordre de les ACE és essencial. Una regla general col·locada abans d'una regla específica pot fer que la regla específica no s'arribi a avaluar mai.

#### 9.4.3 Denegació implícita

L'última sentència d'una ACL és sempre una denegació implícita. Aquesta sentència s'insereix automàticament al final de cada ACL, encara que no hi sigui escrita físicament. La denegació implícita bloqueja tot el trànsit que no hagi coincidit amb cap ACE anterior.

> **Atenció:** Una ACL formada únicament per entrades *deny* acabarà bloquejant tot el trànsit. En una ACL cal assegurar-se que existeixin les instruccions *permit* necessàries abans de la denegació implícita.

### 9.5 Tipus i identificació de les ACL

Els dos tipus principals d'ACL IPv4 de Cisco són les ACL estàndard i les ACL esteses.

#### 9.5.1 ACL estàndard

Les ACL estàndard es poden utilitzar per permetre o denegar trànsit únicament segons l'adreça IPv4 d'origen. La destinació del paquet i els ports involucrats no s'avaluen.

Per exemple:

```text
access-list 10 permit 192.168.30.0 0.0.0.255
```

Aquesta ACL permet els paquets provinents de la xarxa *192.168.30.0/24*. A causa del *deny any* implícit al final, la resta del trànsit queda bloquejat si no hi ha més ACE.

#### 9.5.2 ACL esteses

Les ACL esteses filtren paquets IPv4 segons diversos atributs:

* Tipus de protocol.
* Adreça IPv4 d'origen.
* Adreça IPv4 de destinació.
* Ports TCP o UDP d'origen.
* Ports TCP o UDP de destinació.
* Informació optativa de tipus de protocol per a un control més precís.

Per exemple:

```text
access-list 103 permit tcp 192.168.30.0 0.0.0.255 any eq 80
```

Aquesta ACL permet trànsit TCP originat a la xarxa *192.168.30.0/24* cap a qualsevol destinació quan el port de destinació és 80.

#### 9.5.3 ACL numerades i ACL amb nom

Les ACL estàndard i esteses es poden crear amb un número o amb un nom per identificar l'ACL i la llista d'instruccions.

L'ús d'ACL numerades és un mètode eficaç per determinar el tipus d'ACL en xarxes petites. No obstant això, un número no proporciona informació sobre el propòsit de l'ACL. Per això també es pot utilitzar un nom descriptiu.

En relació amb les ACL numerades, s'ometen els números del 200 al 1299 perquè aquests números els utilitzen altres protocols o tipus de llistes.

![ra9-051](./img/ra9-051.png)

### 9.6 Planificació de les ACL

La composició d'una ACL pot ser una tasca complexa. Per a cada interfície poden existir diverses polítiques necessàries per administrar el tipus de trànsit que té permès ingressar o sortir.

Les ACL no s'han de configurar necessàriament en tots dos sentits. La quantitat d'ACL i el sentit aplicat a cada interfície depenen dels requisits que s'implementin.

Algunes pautes generals són:

* Utilitzar ACL als encaminadors de frontera ubicats entre la xarxa interna i una xarxa externa, com ara Internet.
* Utilitzar ACL en un router ubicat entre dues parts de la xarxa per controlar el trànsit que entra o surt d'una zona concreta.
* Configurar ACL en els routers de frontera per proporcionar una separació bàsica entre xarxes.
* Planificar les ACL abans d'introduir les ordres a Cisco IOS.

#### 9.6.1 Les tres P

Per recordar una regla general d'aplicació d'ACL en un router, podem pensar en les **tres P**: protocol, sentit i interfície.

* **Una ACL per protocol:** per controlar el flux de trànsit en una interfície, cal definir una ACL per a cada protocol que es vulgui filtrar.
* **Una ACL per sentit:** les ACL controlen el trànsit en una interfície en un sentit cada vegada. Calen ACL diferents per controlar trànsit entrant i sortint.
* **Una ACL per interfície:** cada ACL s'aplica sobre una interfície concreta.

#### 9.6.2 Col·locació de les ACL

La col·locació correcta de les ACL pot contribuir al fet que la xarxa funcioni de forma més eficaç. El trànsit que serà denegat no s'hauria de transportar innecessàriament per la infraestructura abans de ser descartat.

Les regles bàsiques són:

* **ACL esteses:** col·locar-les tan a prop com sigui possible de l'origen del trànsit que es filtrarà.
* **ACL estàndard:** col·locar-les tan a prop com sigui possible de la destinació, perquè només poden filtrar segons l'adreça d'origen.

**Ubicació d'una ACL estàndard**

Les ACL estàndard només poden filtrar trànsit segons l'adreça d'origen. La regla bàsica és col·locar l'ACL tan a prop com sigui possible de la xarxa de destinació. Això permet que el trànsit arribi a la resta de xarxes, excepte a la xarxa que volem protegir.

A la il·lustració, l'administrador vol impedir que el trànsit originat a la xarxa *192.168.10.0/24* arribi a la xarxa *192.168.30.0/24*.

Si l'ACL estàndard es col·loca a la interfície de sortida de l'R1, s'evitaria que el trànsit de la xarxa *192.168.10.0/24* arribés a qualsevol xarxa accessible per aquella sortida.

En canvi, aplicant-la a la interfície *G0/0* de l'R3 en sentit de sortida es filtren els paquets que van de *192.168.10.0/24* a *192.168.30.0/24*, sense afectar l'accés a altres xarxes.

![ra9-052](./img/ra9-052.png)

**Ubicació d'una ACL estesa**

Les ACL esteses poden filtrar segons adreça d'origen, adreça de destinació, protocol i número de port. La regla bàsica és col·locar-les tan a prop com sigui possible de l'origen.

A l'exemple, l'administrador vol denegar el trànsit Telnet i FTP de la xarxa *192.168.11.0/24* cap a la xarxa *192.168.30.0/24*, però permetre que la resta del trànsit surti sense restriccions.

Una ACL estesa aplicada a l'R1 permet bloquejar aquest trànsit abans que travessi la resta de la infraestructura. Si s'aplica a la interfície *G0/1* de l'R1 en sentit d'entrada, només els paquets provinents de la xarxa *192.168.11.0/24* estan subjectes a aquest filtre.

![ra9-053](./img/ra9-053.png)

### 9.7 ACL estàndard

#### 9.7.1 Lògica de processament

Per exemple, considerem l'ACL següent aplicada a una interfície:

```text
access-list 2 deny 192.168.10.10
access-list 2 permit 192.168.10.0 0.0.0.255
access-list 2 deny 192.168.0.0 0.0.255.255
access-list 2 permit 192.0.0.0 0.255.255.255
```

La lògica de processament de l'ACL serà:

![ra9-054](./img/ra9-054.png)

#### 9.7.2 Sintaxi d'una ACL estàndard numerada

La sintaxi general és:

```text
Router(config)# access-list access-list-number {deny | permit | remark}
  source [source-wildcard] [log]
```

On:

* *access-list-number*: número de l'ACL. Per a ACL estàndard, entre 1 i 99 o entre 1300 i 1999.
* *deny*: denega l'accés si coincideix la condició.
* *permit*: permet l'accés si coincideix la condició.
* *remark*: afegeix un comentari sobre l'ACE per facilitar la comprensió de l'ACL.
* *source*: host o xarxa des de la qual s'envia el paquet.
* *source-wildcard*: màscara wildcard de l'origen.
* *log*: genera un missatge informatiu a la consola quan un paquet coincideix amb l'ACE.

Exemples:

```text
access-list 10 permit host 192.168.10.10
access-list 10 permit 192.168.10.0 0.0.0.255
```

Si volem esborrar una ACL, utilitzarem la paraula *no* davant de l'ordre corresponent.

#### 9.7.3 Aplicació de l'ACL a una interfície

Un cop creada l'ACL, s'ha d'associar a una interfície. Si no ho fem, l'ACL no està actuant sobre el trànsit de cap interfície.

La sintaxi és:

```text
Router(config-if)# ip access-group access-list-number in
Router(config-if)# ip access-group access-list-number out
```

Un exemple complet seria:

```text
R1(config)# access-list 1 permit 192.168.10.0 0.0.0.255
R1(config)# interface fastethernet0/1
R1(config-if)# ip access-group 1 out
```

En aquest cas s'aplica l'ACL 1, que permet el trànsit provinent de la xarxa *192.168.10.0/24*, al trànsit de sortida de la interfície FastEthernet0/1.

Un altre exemple:

```text
R1(config)# no access-list 1
R1(config)# access-list 1 deny host 192.168.10.10
R1(config)# access-list 1 permit 192.168.10.0 0.0.0.255
R1(config)# interface fastethernet0/1
R1(config-if)# ip access-group 1 out
```

En aquest cas:

* La primera línia esborra una ACL amb identificador 1 que ja existia.
* La segona denega el trànsit provinent del host *192.168.10.10*.
* La tercera permet el trànsit de la xarxa *192.168.10.0/24*; per tant, es permet tota la xarxa excepte el host anterior
* Les dues últimes línies apliquen l'ACL sobre el trànsit de sortida de la interfície FastEthernet0/1.

#### 9.7.4 ACL estàndard amb nom

Molt sovint resulta més senzill utilitzar noms a l'hora de crear ACL, ja que d'aquesta manera tenim informació sobre la seva funcionalitat.

El procés de creació és lleugerament diferent. Primer es crea l'ACL amb el nom i després s'entra en el mode de configuració on es van afegint les ACE.

```text
R1(config)# ip access-list standard DENY_HOST_10
R1(config-std-nacl)# deny host 192.168.10.10
R1(config-std-nacl)# permit 192.168.10.0 0.0.0.255
R1(config-std-nacl)# exit
R1(config)# interface fastethernet0/1
R1(config-if)# ip access-group DENY_HOST_10 out
```

#### 9.7.5 Modificació d'una ACL estàndard

Per modificar una ACL amb nom podem entrar al mode de configuració de la llista i utilitzar números de seqüència.

```text
R1(config)# ip access-list standard NO-ACCESS
R1(config-std-nacl)# 15 deny 192.168.10.5
R1(config-std-nacl)# end
R1# show access-lists
Standard IP access list NO-ACCESS
    15 deny 192.168.10.5
    10 deny 192.168.10.10
    20 permit 192.168.10.0, wildcard bits 0.0.0.255
```

### 9.8 ACL esteses

Com ja s'ha comentat, les ACL esteses donen un major control sobre el trànsit. A diferència de les ACL estàndard, poden controlar no només l'origen del trànsit, sinó també la destinació, el port o el protocol.

Les ACL esteses numerades poden utilitzar identificadors compresos entre 100 i 199 i entre 2000 i 2699. També podem crear ACL esteses amb nom.

#### 9.8.1 Sintaxi d'una ACL estesa

La sintaxi general és:

```text
access-list access-list-number {deny | permit | remark} protocol
  source source-wildcard [operator port]
  destination destination-wildcard [operator port] [established] [log]
```

On:

* *access-list-number*: número de l'ACL.
* *deny*: denega l'accés si es compleix la condició.
* *permit*: permet l'accés si es compleix la condició.
* *remark*: permet afegir un comentari.
* *protocol*: protocol sobre el qual s'aplica l'ACL. La paraula *ip* inclou tot el trànsit IP.
* *source*: xarxa o host d'origen.
* *source-wildcard*: màscara wildcard de l'origen.
* *destination*: xarxa o host de destinació.
* *destination-wildcard*: màscara wildcard de la destinació.
* *operator*: operador de comparació de ports, com *lt*, *gt*, *eq* o *neq*.
* *port*: nom o número de port TCP o UDP.
* *established*: només per a TCP; comprova que el segment pertanyi a una connexió ja establerta.
* *log*: genera un missatge informatiu a la consola.

Per aplicar una ACL estesa sobre una interfície s'utilitza la mateixa ordre que amb les ACL estàndard:

```text
Router(config-if)# ip access-group access-list-number in
Router(config-if)# ip access-group access-list-number out
```

#### 9.8.2 Exemple: permetre trànsit web

Tenim el següent mapa lògic:

![ra9-055](./img/ra9-055.png)

Volem permetre únicament el trànsit web entre la xarxa *192.168.10.0/24* i l'ISP.

Com que les ACL esteses s'apliquen el més a prop possible de l'origen, el punt més proper a la xarxa *192.168.10.0/24* és la interfície *G0/0* del router R1.

```text
R1(config)# access-list 103 permit tcp 192.168.10.0 0.0.0.255 any eq 80
R1(config)# access-list 103 permit tcp 192.168.10.0 0.0.0.255 any eq 443
R1(config)# access-list 104 permit tcp any 192.168.10.0 0.0.0.255 established
R1(config)# interface g0/0
R1(config-if)# ip access-group 103 in
R1(config-if)# ip access-group 104 out
```

On:

* La primera ACE permet trànsit TCP originat a la xarxa *192.168.10.0/24* cap al port 80.
* La segona ACE permet trànsit TCP originat a la mateixa xarxa cap al port 443.
* L'ACL 104 permet el trànsit de retorn de connexions TCP ja establertes.
* L'ACL 103 s'aplica d'entrada a *G0/0* i l'ACL 104 s'aplica de sortida a la mateixa interfície.

#### 9.8.3 Exemple: bloquejar FTP entre dues xarxes

Utilitzem de nou el mateix mapa lògic:

![ra9-056](./img/ra9-056.png)

Volem denegar el trànsit FTP que va de la xarxa *192.168.11.0/24* a la xarxa *192.168.10.0/24*, però permetre tota la resta del trànsit.

```text
R1(config)# access-list 101 deny tcp 192.168.11.0 0.0.0.255 192.168.10.0 0.0.0.255 eq ftp
R1(config)# access-list 101 deny tcp 192.168.11.0 0.0.0.255 192.168.10.0 0.0.0.255 eq ftp-data
R1(config)# access-list 101 permit ip any any
R1(config)# interface g0/1
R1(config-if)# ip access-group 101 in
```

On:

* La primera ACE denega el trànsit del port FTP des de *192.168.11.0/24* cap a *192.168.10.0/24*.
* La segona ACE denega el trànsit del port FTP-data entre les mateixes xarxes.
* La tercera ACE permet la resta del trànsit IP.
* L'ACL s'aplica d'entrada a *G0/1* perquè el trànsit es genera a la xarxa *192.168.11.0/24*.

#### 9.8.4 ACL esteses amb nom

De la mateixa manera que les ACL estàndard, les ACL esteses també es poden identificar amb un nom.

La sintaxi per crear-les és:

```text
R1(config)# ip access-list extended NOM_ACL
```

A partir d'aquí s'entra en el mode de configuració de les ACE.

Seguint l'exemple anterior, podem crear ACL amb nom per permetre als usuaris d'una xarxa navegar per Internet.

![ra9-057](./img/ra9-057.png)

```text
R1(config)# ip access-list extended CONN_WEB
R1(config-ext-nacl)# permit tcp 192.168.10.0 0.0.0.255 any eq 80
R1(config-ext-nacl)# permit tcp 192.168.10.0 0.0.0.255 any eq 443
R1(config-ext-nacl)# exit
R1(config)# ip access-list extended NAVEGAR
R1(config-ext-nacl)# permit tcp any 192.168.10.0 0.0.0.255 established
R1(config-ext-nacl)# exit
R1(config)# interface g0/0
R1(config-if)# ip access-group CONN_WEB in
R1(config-if)# ip access-group NAVEGAR out
```

D'aquesta manera permetem a la xarxa *192.168.10.0/24* realitzar connexions als ports 80 i 443 cap a l'ISP i, un cop establertes, permetem el trànsit de retorn corresponent.

#### 9.8.5 Modificació d'una ACL estesa

Una ACL estesa amb nom també es pot modificar entrant al seu mode de configuració i utilitzant números de seqüència.

```text
R1(config)# ip access-list extended NO-ACCESS
R1(config-ext-nacl)# 15 deny ip host 192.168.10.5 any
R1(config-ext-nacl)# end
R1# show access-lists
```

### 9.9 Verificació de les ACL

Després de crear i aplicar una ACL, cal comprovar tant la llista com la interfície on s'ha aplicat.

```text
show access-lists       mostra les ACL i les seves ACE
show ip access-lists    mostra les ACL IPv4
show running-config     permet revisar la configuració aplicada
show ip interface       mostra les ACL aplicades a cada interfície.
```

> **Idea clau:** Una ACL no s'ha de considerar acabada només perquè Cisco IOS accepti les ordres. Cal verificar-la amb ordres *show* i comprovar el trànsit permès i denegat amb proves de connectivitat.

### 9.10 Seqüència de treball recomanada

Per configurar una ACL de manera ordenada:

1. definir exactament quin trànsit s'ha de permetre i quin s'ha de denegar
2. identificar origen, destinació, protocol i ports necessaris
3. decidir si convé una ACL estàndard o estesa
4. decidir la interfície i el sentit *in* o *out*
5. escriure les ACE en l'ordre correcte
6. crear l'ACL
7. aplicar-la a la interfície
8. verificar la configuració i provar el trànsit
9. desar la configuració.

> **Atenció:** Abans d'aplicar una ACL en un entorn real, comprova què passarà amb el trànsit que no coincideixi amb cap ACE. Recorda que al final sempre existeix una denegació implícita.