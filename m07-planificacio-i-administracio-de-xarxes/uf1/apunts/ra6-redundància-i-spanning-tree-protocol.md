# Índex

* [RA6](#ra6)
* [Redundància i Spanning Tree Protocol](#redundància-i-spanning-tree-protocol)
  * [6.1 Redundància d'enllaços](#61-redundància-denllaços)
  * [6.2 Problemes dels bucles de capa 2](#62-problemes-dels-bucles-de-capa-2)
  * [6.3 Funcionament general de STP](#63-funcionament-general-de-stp)
  * [6.4 Elecció del commutador arrel](#64-elecció-del-commutador-arrel)
  * [6.5 Cost del camí](#65-cost-del-camí)
  * [6.6 Funcions dels ports](#66-funcions-dels-ports)
  * [6.7 Verificació amb Cisco IOS](#67-verificació-amb-cisco-ios)
  * [6.8 Influència sobre l'elecció de l'arrel](#68-influència-sobre-lelecció-de-larrel)
  * [6.9 Modificació del cost d'un port](#69-modificació-del-cost-dun-port)
  * [6.10 Procediment de diagnòstic](#610-procediment-de-diagnòstic)
  * [6.11 Agregació d'enllaços](#611-agregació-denllaços)
    * [6.11.1 LACP i EtherChannel](#6111-lacp-i-etherchannel)
    * [6.11.2 Configuració del primer commutador](#6112-configuració-del-primer-commutador)
    * [6.11.3 Configuració del segon commutador](#6113-configuració-del-segon-commutador)
    * [6.11.4 Comprovació de l'agregació](#6114-comprovació-de-lagregació)
    * [6.11.5 Relació amb STP](#6115-relació-amb-stp)
  * [6.12 Activitats del tema](#612-activitats-del-tema)

# RA6

## Redundància i Spanning Tree Protocol

> **Objectius d'aprenentatge** En acabar aquest capítol, hauries de ser capaç de:
>
> * explicar els avantatges i els riscos de la redundància de capa 2
> * identificar tempestes de broadcast, trames duplicades i inestabilitat de la taula MAC
> * descriure el paper de les BPDU i del commutador arrel
> * interpretar el Bridge ID, el cost de camí i les funcions dels ports
> * configurar un commutador arrel principal i un d'alternatiu
> * verificar l'estat de STP i diagnosticar una topologia redundant.

> **Idea clau:** STP manté els enllaços redundants disponibles, però bloqueja lògicament els camins necessaris perquè la topologia activa no contingui bucles.

### 6.1 Redundància d'enllaços

![ra6-042](./img/ra6-042.png)

### 6.2 Problemes dels bucles de capa 2

* **Tempesta de broadcast:** cada commutador replica trames que tornen a entrar per altres ports.
* **Trames duplicades:** un host pot rebre diverses còpies de la mateixa trama.
* **Inestabilitat de la taula MAC:** una mateixa MAC s'aprèn alternativament per ports diferents.

> **Atenció:** Afegir un segon cable entre commutadors sense entendre STP pot deixar tota la LAN inoperativa. La redundància ha de ser planificada i verificada.

### 6.3 Funcionament general de STP

Els commutadors intercanvien BPDU (*Bridge Protocol Data Units*) per descobrir la topologia. L'algorisme selecciona un commutador arrel, calcula el millor camí cap a l'arrel i bloqueja els ports redundants que podrien formar un bucle.

![ra6-043](./img/ra6-043.png)

### 6.4 Elecció del commutador arrel

Cada commutador anuncia un Bridge ID format per la prioritat, l'identificador de sistema estès i l'adreça MAC. Guanya el valor més baix. Primer es compara la prioritat i, en cas d'empat, la MAC.

**Taula 6.1.** *Exemple d'elecció del commutador arrel*

| Commutador | Prioritat | Resultat |
| :---: | :---: | :---: |
| SW1 | 32768 | No és arrel |
| SW2 | 24576 | Arrel, perquè té la prioritat menor |
| SW3 | 28672 | No és arrel |

### 6.5 Cost del camí

Cada port té un cost relacionat amb la velocitat. El cost d'un camí és la suma dels costos dels enllaços fins al commutador arrel. El commutador prefereix el camí amb cost total més baix.

### 6.6 Funcions dels ports

* **Port arrel:** millor port d'un commutador no arrel per arribar a l'arrel.
* **Port designat:** port que reenvia trànsit en un segment.
* **Port alternatiu:** camí redundant que queda bloquejat.
* **Port desactivat:** port apagat administrativament.

Tots els ports operatius del commutador arrel són designats. Cada commutador no arrel té un únic port arrel per instància de STP.

### 6.7 Verificació amb Cisco IOS

```text
SW1# show spanning-tree
SW1# show spanning-tree vlan 10
SW1# show spanning-tree detail
```

La sortida permet identificar l'arrel, el Bridge ID local, el cost, la funció i l'estat de cada port.

### 6.8 Influència sobre l'elecció de l'arrel

```text
SW1(config)# spanning-tree vlan 10 root primary
SW2(config)# spanning-tree vlan 10 root secondary
```

![ra6-044](./img/ra6-044.png)

També es pot establir una prioritat explícita, en múltiples de 4096:

```text
SW1(config)# spanning-tree vlan 10 priority 24576
```

### 6.9 Modificació del cost d'un port

```text
SW1(config)# interface GigabitEthernet 0/2
SW1(config-if)# spanning-tree cost 10
SW1(config-if)# no spanning-tree cost
```

La modificació manual del cost s'ha de documentar, perquè altera el camí preferit i pot dificultar el diagnòstic posterior.

### 6.10 Procediment de diagnòstic

1. dibuixar la topologia física
2. identificar el commutador arrel real
3. comprovar ports arrel, designats i alternatius
4. comparar costos i prioritats
5. simular una fallada i observar la reconvergència
6. verificar la connectivitat després del canvi.

### 6.11 Agregació d'enllaços

Quan connectem diversos commutadors entre ells, és habitual que l'enllaç entre commutadors es converteixi en un **coll d'ampolla**. Per exemple, si diversos equips treballen a 1 Gb/s dins d'un commutador, però tots han de sortir cap a un altre commutador per un únic enllaç de 1 Gb/s, aquest enllaç queda compartit per tots els dispositius.

Una manera de reduir aquest problema és utilitzar ports físics de més velocitat. Una altra opció és aplicar **agregació d'enllaços**, que consisteix a agrupar diversos ports físics perquè funcionin com una única interfície lògica.

> **Idea clau:** L'agregació d'enllaços permet sumar diversos enllaços físics entre commutadors i presentar-los al sistema com un únic enllaç lògic. En equips Cisco, aquesta interfície lògica acostuma a aparèixer com a *Port-channel* o, de forma abreujada, *Po*.

> **Atenció:** No n'hi ha prou amb connectar diversos cables entre dos commutadors. Si els enllaços no es configuren correctament, es pot generar un bucle de capa 2. L'agregació s'ha de configurar als dos extrems i ha d'utilitzar el mateix criteri de negociació i les mateixes VLAN permeses.

![ra6-045](./img/ra6-045.png)

#### 6.11.1 LACP i EtherChannel

En entorns Cisco, l'agregació d'enllaços es coneix habitualment com a **EtherChannel**. El protocol que s'utilitzarà en aquest apartat és **LACP** (*Link Aggregation Control Protocol*), que permet que els dos commutadors negociïn i sincronitzin quins ports formaran part del grup agregat.

Perquè l'agregació funcioni, els ports que formen el grup han de tenir una configuració coherent:

* Han de treballar amb la mateixa velocitat i dúplex.
* Han de tenir el mateix mode de port, per exemple *trunk*.
* Han de permetre les mateixes VLAN.
* Han d'estar dins del mateix grup de canal, per exemple *channel-group 1*.
* Com a mínim un dels dos extrems ha d'estar en mode *active* si s'utilitza LACP.

| Mode LACP | Comportament |
| :---: | :--- |
| *active* | El commutador intenta negociar activament la formació del canal agregat. |
| *passive* | El commutador espera rebre negociació LACP de l'altre extrem. Pot formar el canal si l'altre commutador està en mode *active*. |

> **Atenció:** Una configuració *passive/passive* no iniciarà la negociació LACP. Per aquest motiu, en una pràctica bàsica és recomanable configurar un commutador en mode *active* i l'altre en mode *passive*.

#### 6.11.2 Configuració del primer commutador

En aquest exemple agregarem els ports *GigabitEthernet1/0/25* i *GigabitEthernet1/0/26*. Aquests ports treballaran com un enllaç troncal i només permetran les VLAN 1 i 2.

> **Procediment: configuració del Switch 1**
>
> ```text
> switch01(config)# interface range GigabitEthernet1/0/25-26
> switch01(config-if-range)# switchport mode trunk
> switch01(config-if-range)# switchport trunk allowed none
> switch01(config-if-range)# switchport trunk allowed vlan 1,2
> switch01(config-if-range)# channel-protocol lacp
> switch01(config-if-range)# channel-group 1 mode passive
> ```

En aquest primer commutador, el grup es configura en mode *passive*. Això significa que no iniciarà la negociació LACP per si sol, però sí que podrà formar el canal si l'altre extrem la inicia.

#### 6.11.3 Configuració del segon commutador

El segon commutador ha d'utilitzar els mateixos ports equivalents i la mateixa configuració de trunk i VLAN permeses. En aquest cas, el grup es posa en mode *active* perquè iniciï la negociació LACP.

> **Procediment: configuració del Switch 2**
>
> ```text
> switch02(config)# interface range GigabitEthernet1/0/25-26
> switch02(config-if-range)# switchport mode trunk
> switch02(config-if-range)# switchport trunk allowed none
> switch02(config-if-range)# switchport trunk allowed vlan 1,2
> switch02(config-if-range)# channel-protocol lacp
> switch02(config-if-range)# channel-group 1 mode active
> ```

Un cop acabada la configuració, el commutador crearà una interfície lògica anomenada *Port-channel1*. De forma abreujada, aquesta interfície apareix sovint com a *Po1*. El número correspon al grup configurat amb l'ordre *channel-group 1*.

> **Idea clau:** Des del punt de vista de la configuració del commutador, *Po1* es pot tractar com una interfície més. Això permet aplicar-hi configuracions de capa 2 igual que es faria amb un port físic.

#### 6.11.4 Comprovació de l'agregació

Per comprovar l'estat de l'enllaç agregat es pot utilitzar l'ordre següent des del mode privilegiat:

```text
switch# show etherchannel summary
```

Una sortida esperada podria ser semblant a aquesta:

```text
Flags: D - down  P - in port-channel
       I - stand-alone  s - suspended
       H - Hot-standby (LACP only)
       R - Layer3  S - Layer2
       U - in use  f - failed to allocate aggregator
       u - unsuitable for bundling
       w - waiting to be aggregated
       d - default port

Number of channel-groups in use: 1
Number of aggregators: 1

Group  Port-channel  Protocol    Ports
------+-------------+-----------+-------------------
1      Po1(SU)       LACP        Fa0/1(P)  Fa0/2(P)
```

> **Exemple: interpretació de la sortida** En la sortida anterior, *Po1(SU)* indica que el *Port-channel 1* és de capa 2 i està en ús. La lletra *P* al costat dels ports físics indica que aquests ports formen part correctament del canal agregat.

#### 6.11.5 Relació amb STP

L'agregació d'enllaços és especialment important en el mateix context en què estudiem STP: les connexions redundants entre commutadors. La diferència és que, amb STP, alguns ports poden quedar bloquejats per evitar bucles, mentre que amb un *Port-channel* diversos cables físics es presenten com un sol enllaç lògic.

Això permet aprofitar més d'un enllaç físic entre commutadors sense que STP interpreti aquests cables com camins independents que podrien generar un bucle.

### 6.12 Activitats del tema

Aquí tens [activitats](../exercicis/ra6-activitats-apunts.md) per repassar els apunts.