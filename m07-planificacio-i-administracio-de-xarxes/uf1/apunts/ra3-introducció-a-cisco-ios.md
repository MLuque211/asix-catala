# Índex

* [RA3](#ra3)
* [Introducció a Cisco IOS](#introducció-a-cisco-ios)
  * [3.1 Del disseny de la xarxa a la configuració](#31-del-disseny-de-la-xarxa-a-la-configuració)
    * [3.1.1 El cicle de treball de l'administrador](#311-el-cicle-de-treball-de-ladministrador)
  * [3.2 Què és Cisco IOS?](#32-què-és-cisco-ios)
    * [3.2.1 Dispositius reals i simulació](#321-dispositius-reals-i-simulació)
  * [3.3 Accés a la CLI de Cisco IOS](#33-accés-a-la-cli-de-cisco-ios)
    * [3.3.1 Accés local per consola](#331-accés-local-per-consola)
    * [3.3.2 Accés remot mitjançant SSH](#332-accés-remot-mitjançant-ssh)
    * [3.3.3 Telnet](#333-telnet)
    * [3.3.4 Port auxiliar](#334-port-auxiliar)
    * [3.3.5 Comparació dels mètodes d'accés](#335-comparació-dels-mètodes-daccés)
  * [3.4 Modes de treball de Cisco IOS](#34-modes-de-treball-de-cisco-ios)
    * [3.4.1 Mode EXEC d'usuari](#341-mode-exec-dusuari)
    * [3.4.2 Mode EXEC privilegiat](#342-mode-exec-privilegiat)
    * [3.4.3 Mode de configuració global](#343-mode-de-configuració-global)
    * [3.4.4 Mode de configuració d'interfície](#344-mode-de-configuració-dinterfície)
    * [3.4.5 Mode de configuració de línia](#345-mode-de-configuració-de-línia)
    * [3.4.6 Desplaçament entre modes](#346-desplaçament-entre-modes)
  * [3.5 Ajuda contextual i edició d'ordres](#35-ajuda-contextual-i-edició-dordres)
    * [3.5.1 Ajuda amb el signe d'interrogació](#351-ajuda-amb-el-signe-dinterrogació)
    * [3.5.2 Autocompleció i abreviacions](#352-autocompleció-i-abreviacions)
    * [3.5.3 Historial d'ordres](#353-historial-dordres)
    * [3.5.4 Interrupció i control de la sortida](#354-interrupció-i-control-de-la-sortida)
    * [3.5.5 Missatges d'error habituals](#355-missatges-derror-habituals)
  * [3.6 Consultar l'estat del dispositiu](#36-consultar-lestat-del-dispositiu)
    * [3.6.1 Ordres de consulta bàsiques](#361-ordres-de-consulta-bàsiques)
    * [3.6.2 Consultar des d'un mode de configuració](#362-consultar-des-dun-mode-de-configuració)
  * [3.7 Configuració activa i configuració d'arrencada](#37-configuració-activa-i-configuració-darrencada)
    * [3.7.1 *running-config*](#371-running-config)
    * [3.7.2 *startup-config*](#372-startup-config)
    * [3.7.3 Desar la configuració](#373-desar-la-configuració)
    * [3.7.4 Reiniciar el dispositiu](#374-reiniciar-el-dispositiu)
    * [3.7.5 Esborrar la configuració d'arrencada](#375-esborrar-la-configuració-darrencada)
    * [3.7.6 Memòries i fitxers principals](#376-memòries-i-fitxers-principals)
  * [3.8 Configuració inicial d'un commutador](#38-configuració-inicial-dun-commutador)
    * [3.8.1 Canviar el nom del dispositiu](#381-canviar-el-nom-del-dispositiu)
    * [3.8.2 Desactivar la resolució DNS provocada per errors](#382-desactivar-la-resolució-dns-provocada-per-errors)
    * [3.8.3 Protegir el mode privilegiat](#383-protegir-el-mode-privilegiat)
    * [3.8.4 Xifrat bàsic de les contrasenyes visibles](#384-xifrat-bàsic-de-les-contrasenyes-visibles)
    * [3.8.5 Configurar un bàner d'avís](#385-configurar-un-bàner-davís)
    * [3.8.6 Protegir l'accés per consola](#386-protegir-laccés-per-consola)
    * [3.8.7 Línies VTY i accés remot](#387-línies-vty-i-accés-remot)
    * [3.8.8 Desfer una configuració amb *no*](#388-desfer-una-configuració-amb-no)
  * [3.9 Exemple complet de posada en marxa](#39-exemple-complet-de-posada-en-marxa)
    * [3.9.1 Verificacions que s'han de fer](#391-verificacions-que-shan-de-fer)
  * [3.10 Activitats del tema](#310-activitats-del-tema)
  * [3.11 Resum del tema](#311-resum-del-tema)

# RA3

## Introducció a Cisco IOS

> **Objectius d'aprenentatge** En acabar aquest capítol, hauries de ser capaç de:
>
> * explicar què és Cisco IOS i quin paper té en un commutador o encaminador Cisco
> * distingir l'accés local per consola de l'accés remot mitjançant SSH
> * interpretar el *prompt* i identificar el mode de treball actiu
> * desplaçar-te entre els modes EXEC d'usuari, EXEC privilegiat, configuració global, configuració d'interfície i configuració de línia
> * utilitzar l'ajuda contextual, l'autocompleció i l'historial d'ordres
> * consultar l'estat bàsic d'un dispositiu amb ordres `show`
> * aplicar una configuració inicial segura a un commutador
> * diferenciar `running-config` de `startup-config` i desar correctament els canvis
> * seguir un procediment de treball basat en planificar, configurar, verificar, corregir i desar.

> **Idea clau:** Cisco IOS és una interfície de línia d'ordres organitzada en modes. El *prompt* informa del dispositiu, del nivell de privilegi i del context de configuració en què s'està treballant.

> **Atenció:** En aquest llibre s'utilitza l'expressió **Cisco IOS**, amb majúscules. No s'ha de confondre amb *iOS*, el sistema operatiu dels dispositius mòbils d'Apple.

### 3.1 Del disseny de la xarxa a la configuració

Fins ara hem treballat principalment sobre paper. Hem analitzat topologies, capes de xarxa, adreces MAC, adreces IPv4, màscares, subnetting i VLSM. A partir d'aquest capítol començarem a aplicar aquests conceptes sobre dispositius de xarxa.

La primera topologia serà deliberadament senzilla:

```text
      PC1           SW1           PC2
       |             |             |
      Fa0       Fa0/1 - Fa0/2     Fa0
```

El primer objectiu és aprendre a comunicar-se amb el dispositiu, interpretar-ne l'estat, aplicar canvis de manera controlada i conservar-los després d'un reinici.

> **Idea clau:** Una configuració no s'ha de valorar perquè «no dona errors», sinó perquè compleix l'objectiu previst i ha estat verificada amb ordres de consulta i proves de connectivitat.

#### 3.1.1 El cicle de treball de l'administrador

En les pràctiques d'aquest llibre seguirem sempre el mateix cicle:

```text
        Planificar -> Configurar -> Verificar
             ^                          |
             |                          v
        Desar <- Corregir i tornar a verificar
```

1. **Planificar:** identificar el dispositiu, les interfícies i el resultat esperat.
2. **Configurar:** introduir només les ordres necessàries i comprovar el mode actiu.
3. **Verificar:** utilitzar ordres *show* i proves funcionals.
4. **Corregir:** comparar l'estat real amb el resultat esperat.
5. **Desar:** copiar la configuració activa a la configuració d'arrencada.

### 3.2 Què és Cisco IOS?

Cisco IOS, sigla de *Cisco Internetwork Operating System*, és el sistema operatiu utilitzat en commutadors i encaminadors de Cisco. Permet controlar el maquinari, executar protocols de xarxa i administrar la configuració del dispositiu.

La interacció es fa principalment mitjançant una *CLI (Command-Line Interface)*, és a dir, una interfície de línia d'ordres. Cada ordre està formada per una paraula principal i, sovint, per opcions o paràmetres addicionals.

Per exemple:

```text
show version - consulta la versió d'IOS i informació del dispositiu

hostname SW1 - assigna el nom SW1 al dispositiu

interface FastEthernet 0/1 - entra a la configuració d'una interfície concreta
```

Les ordres disponibles depenen del mode actiu. Per això, una ordre correcta pot ser rebutjada si s'executa des d'un mode inadequat.

> **Atenció:** Abans d'executar una ordre, comprova sempre dues coses: **a quin dispositiu estàs connectat** i **en quin mode et trobes**. Un canvi correcte aplicat al dispositiu equivocat també és una incidència.

#### 3.2.1 Dispositius reals i simulació

Els exemples del capítol es poden practicar sobre:

* un commutador Cisco físic connectat per consola
* Cisco Packet Tracer
* un laboratori virtual que emuli o virtualitzi dispositius Cisco.

La sintaxi exacta i les interfícies disponibles poden variar segons el model i la versió d'IOS. Per aquest motiu, l'ajuda contextual del mateix dispositiu és una eina essencial.

### 3.3 Accés a la CLI de Cisco IOS

Hi ha tres vies generals d'accés a la CLI:

* accés local per **consola**
* accés remot per **SSH** o, en entorns antics, per Telnet
* accés fora de banda mitjançant un **port auxiliar**, present només en alguns equips.

#### 3.3.1 Accés local per consola

La consola proporciona una connexió directa amb el dispositiu. No requereix que la xarxa estigui configurada i, per tant, és el mètode habitual per a la primera posada en marxa o per recuperar un equip amb problemes de connectivitat.

En un equip físic cal:

1. Connectar el PC al port de consola del dispositiu.
2. Obrir un emulador de terminal.
3. Seleccionar el port sèrie o USB corresponent.
4. Configurar els paràmetres de comunicació requerits pel dispositiu.
5. Encendre l'equip i observar el procés d'arrencada.

Els paràmetres de consola utilitzats habitualment són 9600 bits per segon, 8 bits de dades, sense paritat, 1 bit d'aturada i sense control de flux. Aquesta configuració es sol resumir com **9600 8N1**.

> **Idea clau:** La consola és un accés *fora de banda*: permet administrar el dispositiu encara que les interfícies de xarxa o l'adreçament IP no funcionin.

**Arrencada i prova POST**

Quan s'engega un commutador, el dispositiu executa una prova automàtica del maquinari anomenada **POST** (*Power-On Self-Test*). Durant aquest procés es proven components bàsics i es carrega el sistema operatiu.

En un equip físic, els indicadors lluminosos poden parpellejar durant la prova. Si la POST detecta una incidència, els missatges de consola i els LEDs ajuden a identificar-la.

**Diàleg de configuració inicial**

En alguns dispositius sense configuració prèvia pot aparèixer una pregunta semblant a aquesta:

```text
Would you like to enter the initial configuration dialog? [yes/no]:
```

En les pràctiques del llibre respondrem habitualment **no**, perquè aprendrem a introduir manualment les ordres i a comprendre l'efecte de cadascuna.

#### 3.3.2 Accés remot mitjançant SSH

SSH (*Secure Shell*) permet obrir una sessió remota xifrada. Per utilitzar-lo, el dispositiu ha de disposar prèviament de connectivitat IP i d'una configuració d'autenticació adequada.

La configuració completa de l'adreça de gestió del commutador i del servei SSH es farà al capítol següent (RA següent). En aquest moment només cal retenir que SSH és el mètode recomanat per administrar dispositius a través de la xarxa.

#### 3.3.3 Telnet

Telnet també permet accedir remotament a una CLI, però transmet les credencials i les dades de la sessió sense xifrar. Pot aparèixer en equips antics o en laboratoris molt controlats, però no és una opció adequada per administrar una xarxa real.

> **Atenció:** Utilitza SSH sempre que sigui possible. Telnet no protegeix la contrasenya ni el contingut de la sessió davant d'un observador del trànsit.

#### 3.3.4 Port auxiliar

Alguns encaminadors antics o de gamma professional disposen d'un port auxiliar que permet una connexió fora de banda, tradicionalment mitjançant un mòdem. No és necessari per començar a treballar amb els commutadors del laboratori, però convé saber que és una via d'accés diferent de la xarxa de dades.

#### 3.3.5 Comparació dels mètodes d'accés

**Taula 3.1.** *Comparació dels principals mètodes d'accés a Cisco IOS*

| Mètode | Requereix xarxa configurada? | Protecció de la sessió | Ús principal |
| :---: | :---: | :---: | :---: |
| **Consola** | No | Accés físic directe | Primera configuració i recuperació |
| **SSH** | Sí | Xifrada | Administració remota segura |
| **Telnet** | Sí | Sense xifrar | Compatibilitat o laboratoris controlats |
| **Auxiliar** | No necessàriament | Depèn del sistema d'accés | Administració fora de banda |

### 3.4 Modes de treball de Cisco IOS

La CLI està dividida en modes. Cada mode dona accés a un conjunt concret d'ordres i mostra un *prompt* característic.

**Taula 3.2.** *Modes principals de Cisco IOS*

| Mode | *Prompt* d'exemple | Ordre d'accés | Funció principal |
| :---: | :---: | :---: | :---: |
| **EXEC d'usuari** | Switch> | Connexió inicial | Consultes bàsiques i limitades |
| **EXEC privilegiat** | Switch# | enable | Administració, verificació i accés a configuració |
| **Configuració global** | Switch(config)# | configure terminal | Paràmetres generals del dispositiu |
| **Configuració d'interfície** | Switch(config-if)# | interface ... | Paràmetres d'un port o interfície |
| **Configuració de línia** | Switch(config-line)# | line ... | Accés per consola o línies VTY |

> **Idea clau:** El final del *prompt* permet orientar-se ràpidament: > indica EXEC d'usuari, # indica EXEC privilegiat, i (config)#, amb possibles variants, indica un mode de configuració.

#### 3.4.1 Mode EXEC d'usuari

És el primer mode disponible després d'iniciar una sessió. Permet executar consultes bàsiques, però no modificar la configuració.

```text
Switch>
```

Algunes ordres poden no estar disponibles en aquest mode perquè requereixen un nivell de privilegi superior.

#### 3.4.2 Mode EXEC privilegiat

S'hi accedeix amb l'ordre enable:

```text
Switch> enable
Switch#
```

Aquest mode permet executar ordres d'administració, consultar la configuració completa, copiar fitxers i accedir als modes de configuració. Per tornar al mode d'usuari es pot utilitzar *disable*. L'ordre *exit* pot tancar la sessió, segons el context.

#### 3.4.3 Mode de configuració global

Des del mode privilegiat, l'ordre *configure terminal* permet modificar la configuració activa:

```text
Switch# configure terminal
Switch(config)#
```

Les ordres introduïdes en aquest mode afecten el dispositiu en conjunt o permeten entrar en modes de configuració més específics.

#### 3.4.4 Mode de configuració d'interfície

S'utilitza per configurar un port físic o una interfície lògica concreta:

```text
Switch(config)# interface FastEthernet 0/1
Switch(config-if)#
```

Al capítol següent utilitzarem aquest mode per descriure ports, activar-los o desactivar-los i consultar-ne el funcionament. Més endavant també s'hi configuraran ports d'accés, *trunks* i mesures de seguretat.

#### 3.4.5 Mode de configuració de línia

Les línies representen vies d'accés administratiu. Per exemple, la consola es configura així:

```text
Switch(config)# line console 0
Switch(config-line)#
```

Les línies VTY s'utilitzen per a sessions remotes:

```text
Switch(config)# line vty 0 4
Switch(config-line)#
```

La configuració segura de les línies VTY i d'SSH es completarà quan el commutador disposi d'una adreça IP de gestió.

#### 3.4.6 Desplaçament entre modes

Aquest és un recorregut complet pels modes principals:

```text
Switch> - mode EXEC d'usuari

Switch> enable - entrada al mode privilegiat

Switch# configure terminal - entrada a configuració global

Switch(config)# interface FastEthernet 0/1 - entrada a configuració d'interfície

Switch(config-if)# exit - retorn a configuració global

Switch(config)# line console 0 - entrada a configuració de línia

Switch(config-line)# exit - retorn a configuració global

Switch(config)# end - retorn directe al mode privilegiat

Switch# disable - retorn al mode d'usuari
```

**Ordres per sortir d'un mode**

* *exit*: retrocedeix habitualment un nivell o tanca la sessió si s'executa al nivell superior
* *end*: torna directament al mode EXEC privilegiat
* *Ctrl+Z*: té habitualment el mateix efecte que *end*
* *disable*: passa del mode privilegiat al mode d'usuari.

![ra3-039](./img/ra3-039.png)

> **Atenció:** No memoritzis només una seqüència d'ordres. Observa com canvia el *prompt* després de cada ordre i comprova que has arribat al mode esperat.

### 3.5 Ajuda contextual i edició d'ordres

Cisco IOS incorpora eines que redueixen els errors i eviten haver de memoritzar tota la sintaxi.

#### 3.5.1 Ajuda amb el signe d'interrogació

El caràcter *?* mostra les ordres o paràmetres disponibles en el context actual.

```text
Switch# ? - mostra les ordres disponibles en el mode privilegiat;

Switch# sh? - mostra les ordres que comencen per sh;

Switch# show ? - mostra els paràmetres acceptats per show;

Switch(config)# interface ? - mostra els tipus d'interfície disponibles.
```

No cal prémer Retorn després de *?*. IOS mostra l'ajuda i conserva la part de l'ordre que ja s'havia escrit.

#### 3.5.2 Autocompleció i abreviacions

La tecla de tabulació completa una paraula quan la part escrita identifica una única ordre possible.

Moltes ordres també es poden abreujar mentre l'abreviació no sigui ambigua:

```text
configure terminal          -> conf t
show running-config         -> show run
interface FastEthernet 0/1  -> int fa0/1
```

En el llibre s'escriurà normalment la forma completa durant les primeres pràctiques. Les abreviacions s'introduiran quan l'alumnat ja identifiqui sense dubtes les ordres.

#### 3.5.3 Historial d'ordres

Les fletxes amunt i avall permeten recuperar ordres executades anteriorment. També es pot consultar l'historial amb:

```text
show history
```

Aquesta funció és útil per repetir una ordre de verificació o corregir una ordre llarga sense tornar-la a escriure sencera.

#### 3.5.4 Interrupció i control de la sortida

* *Ctrl+C*: cancel·la habitualment l'ordre que s'està escrivint o un procés en curs
* *Ctrl+Z*: torna al mode EXEC privilegiat des d'un mode de configuració
* *barra espaiadora*: avança una pantalla quan la sortida està paginada
* *Retorn*: avança una línia en una sortida paginada
* *q*: abandona habitualment una sortida paginada.

#### 3.5.5 Missatges d'error habituals

**Taula 3.3.** *Missatges habituals de la CLI*

| Missatge | Interpretació |
| :---: | :--- |
| *% Invalid input detected* | Hi ha una paraula o un caràcter que IOS no reconeix en aquella posició. |
| *% Incomplete command* | L'ordre és correcta, però falta algun paràmetre obligatori. |
| *% Ambiguous command* | L'abreviació pot correspondre a més d'una ordre. |

El símbol *^* que apareix en alguns errors assenyala aproximadament el punt on IOS deixa d'interpretar correctament l'ordre.

> **Exemple: ús de l'ajuda per completar una ordre**
>
> Un alumne vol consultar la configuració activa, però no recorda el nom complet del paràmetre. Pot construir l'ordre progressivament:
>
> ```text
> Switch# show ?
> Switch# show r?
> Switch# show running-config
> ```
>
> L'objectiu no és memoritzar a cegues, sinó utilitzar l'ajuda per arribar a una sintaxi vàlida.

### 3.6 Consultar l'estat del dispositiu

Les ordres de consulta no modifiquen la configuració. La família principal és *show*. Abans de canviar res, és una bona pràctica observar l'estat inicial i guardar evidències del que hi havia configurat.

#### 3.6.1 Ordres de consulta bàsiques

**Taula 3.4.** *Ordres bàsiques de verificació*

| Ordre | Informació principal |
| :--- | :--- |
| *show version* | Model, versió d'IOS, temps d'activitat, memòria i registre de configuració. |
| *show running-config* | Configuració activa que el dispositiu està utilitzant. |
| *show startup-config* | Configuració que es carregarà durant la pròxima arrencada. |
| *show clock* | Data i hora del sistema. |
| *show history* | Ordres recents de la sessió. |
| *show interfaces* | Estat detallat i comptadors de les interfícies. |
| *show interfaces status* | Resum dels ports, estat, VLAN, dúplex, velocitat i tipus. |
| *show ip interface brief* | Resum de les interfícies i de l'adreçament IP configurat. |
| *show mac address-table* | Taula d'adreces MAC, es treballarà al capítol de commutadors. |

No totes les plataformes ofereixen exactament les mateixes variants. Quan una ordre no està disponible, cal utilitzar *?* per consultar les opcions que suporta aquell dispositiu.

#### 3.6.2 Consultar des d'un mode de configuració

Les ordres *show* s'executen normalment des del mode EXEC privilegiat. Des d'un mode de configuració, algunes versions d'IOS permeten anteposar *do*:

```text
SW1(config)# do show running-config
```

També es pot sortir temporalment amb *end*, executar la consulta i tornar a entrar a configuració.

> **Idea clau:** Una ordre *show* no és el final de la pràctica. Cal interpretar-ne la sortida i comparar-la amb el resultat que s'havia planificat.

### 3.7 Configuració activa i configuració d'arrencada

Cisco IOS diferencia entre la configuració que s'està executant i la que es carregarà en reiniciar el dispositiu.

#### 3.7.1 `running-config`

*running-config* és la configuració activa. Es manté a la memòria RAM i canvia immediatament quan s'introdueixen ordres de configuració.

* Els canvis tenen efecte mentre es configuren.
* Es consulta amb *show running-config*.
* **Es perd en apagar o reiniciar l'equip si no s'ha desat.**

> **Atenció:** Cal recordar sempre de guardar la configuració activa (*running-config*) a la configuració d'arrencada (*startup-config*). Veure punt 3.7.3.

#### 3.7.2 *startup-config*

*startup-config* és la configuració d'arrencada. Es guarda habitualment a la NVRAM i es carrega durant l'inici del dispositiu.

* Es consulta amb *show startup-config*.
* No canvia automàticament quan es modifica la configuració activa.
* S'actualitza copiant-hi la configuració en execució.

#### 3.7.3 Desar la configuració

L'ordre recomanada és:

```text
SW1# copy running-config startup-config
```

IOS pot demanar el nom del fitxer de destinació. En aquest cas s'accepta el valor proposat prement Retorn.

```text
Destination filename [startup-config]?
Building configuration...
[OK]
```

> **Atenció:** Desar una configuració incorrecta no la converteix en correcta. Primer verifica el funcionament i, després, copia `running-config` a `startup-config`.

#### 3.7.4 Reiniciar el dispositiu

L'ordre *reload* reinicia el dispositiu. Abans de continuar, IOS pot advertir que hi ha canvis no desats.

```text
SW1# reload
```

Després del reinici, es torna a carregar IOS i s'aplica *startup-config*.

#### 3.7.5 Esborrar la configuració d'arrencada

En un laboratori pot ser necessari retornar un equip a un estat inicial. Una ordre habitual és:

```text
SW1# erase startup-config
```

Després cal reiniciar el dispositiu. Aquesta operació elimina la configuració d'arrencada i no s'ha d'executar en un equip de producció sense autorització i sense una còpia de seguretat.

> **Atenció:** Per tal d'evitar errors és important comprovar el nom del dispositiu abans d'executar *erase* o *reload*.

#### 3.7.6 Memòries i fitxers principals

**Taula 3.5.** *Memòries i informació associada*

| Memòria | Contingut relacionat | Característica principal |
| :--- | :---: | :---: |
| **RAM** | *running-config*, taules i processos actius | Volàtil: es perd en apagar el dispositiu |
| **NVRAM** | *startup-config* | No volàtil: conserva la configuració d'arrencada |
| **Flash** | Imatge d'IOS i altres fitxers | No volàtil i utilitzada durant l'arrencada |
| **ROM** | Codi d'inici i diagnòstic | Permet iniciar les primeres fases de l'arrencada |

### 3.8 Configuració inicial d'un commutador

En aquest apartat configurarem només els paràmetres generals necessaris per identificar i protegir mínimament un commutador. La configuració funcional dels ports, l'adreça IP de gestió, SSH, VLAN, *trunks*, STP i seguretat de ports es desenvoluparan als capítols corresponents.

#### 3.8.1 Canviar el nom del dispositiu

Tots els dispositius nous poden mostrar un *prompt* genèric com *Switch*. Assignar un nom descriptiu redueix el risc de configurar l'equip equivocat.

```text
Switch# configure terminal
Switch(config)# hostname SW-AULA-01
SW-AULA-01(config)#
```

Un nom adequat pot indicar la ubicació, el tipus de dispositiu i un número d'inventari. Per exemple: *SW-AULA-01*, *SW-RACK-B-02* o *R-SEU-NORD-01*.

#### 3.8.2 Desactivar la resolució DNS provocada per errors

Quan IOS no reconeix una paraula, alguns dispositius intenten interpretar-la com un nom de host i iniciar una resolució DNS. Això pot provocar una espera molesta. En un dispositiu es pot desactivar aquest comportament:

```text
SW-AULA-01(config)# no ip domain-lookup
```

Aquesta ordre no configura l'adreçament del commutador, només evita que una ordre mal escrita es tracti com un nom que cal resoldre.

#### 3.8.3 Protegir el mode privilegiat

L'ordre recomanada és *enable secret*:

```text
SW-AULA-01(config)# enable secret ClauPrivilegiada
```

En un entorn real s'ha d'utilitzar una contrasenya robusta i no s'ha de reutilitzar l'exemple del llibre.

> **Atenció:** No escriguis contrasenyes reals en captures, informes o fitxers que s'hagin de compartir. Les claus dels exemples són deliberadament didàctiques i s'han de substituir en una instal·lació real.

#### 3.8.4 Xifrat bàsic de les contrasenyes visibles

L'ordre següent evita que algunes contrasenyes apareguin directament en text clar dins de la configuració:

```text
SW-AULA-01(config)# service password-encryption
```

Aquesta mesura dificulta una lectura casual de les claus, però no substitueix l'ús de secrets robustos ni una administració segura.

#### 3.8.5 Configurar un bàner d'avís

El bàner *motd* mostra un missatge quan algú accedeix al dispositiu. El caràcter delimitador indica on comença i on acaba el text.

```text
SW-AULA-01(config)# banner motd #Acces exclusiu al personal autoritzat#
```

El delimitador no ha d'aparèixer dins del missatge. Es pot utilitzar un altre caràcter si és necessari.

#### 3.8.6 Protegir l'accés per consola

La consola es configura des del mode de línia:

```text
SW-AULA-01(config)# line console 0
SW-AULA-01(config-line)# password ClauConsola
SW-AULA-01(config-line)# login
SW-AULA-01(config-line)# exec-timeout 10 0
SW-AULA-01(config-line)# logging synchronous
SW-AULA-01(config-line)# exit
```

Les ordres tenen aquestes funcions:

* *password*: defineix la contrasenya de la línia
* *login*: obliga a comprovar la contrasenya configurada
* *exec-timeout 10 0*: tanca la sessió després de 10 minuts d'inactivitat
* *logging synchronous*: redibuixa la línia que s'està escrivint després d'un missatge del sistema.

#### 3.8.7 Línies VTY i accés remot

Les línies VTY controlen les sessions remotes. En aquest capítol només identificarem el mode:

```text
SW-AULA-01(config)# line vty 0 4
SW-AULA-01(config-line)#
```

No activarem Telnet com a solució habitual. La configuració d'usuaris, domini, claus criptogràfiques, adreça de gestió i *transport input ssh* es farà quan estudiem l'administració del commutador a través de la xarxa.

#### 3.8.8 Desfer una configuració amb *no*

Moltes ordres es desactiven anteposant la paraula *no*. Per exemple:

```text
hostname SW-AULA-01 -  configura el nom
no hostname - recupera el nom per defecte
shutdown - desactiva una interfície
no shutdown - activa administrativament la interfície.
```

La forma exacta de desfer una ordre es pot consultar amb l'ajuda contextual.

### 3.9 Exemple complet de posada en marxa

> **Exemple: configuració inicial de SW-AULA-01**
>
> L'objectiu és preparar un commutador nou, protegir l'accés local, identificar-lo i conservar la configuració. Les contrasenyes són exemples de laboratori.
>
> ```text
> Switch> enable
> Switch# configure terminal
> Switch(config)# hostname SW-AULA-01
> SW-AULA-01(config)# no ip domain-lookup
> SW-AULA-01(config)# enable secret ClauPrivilegiada
> SW-AULA-01(config)# service password-encryption
> SW-AULA-01(config)# banner motd #Acces exclusiu al personal autoritzat#
> SW-AULA-01(config)# line console 0
> SW-AULA-01(config-line)# password ClauConsola
> SW-AULA-01(config-line)# login
> SW-AULA-01(config-line)# exec-timeout 10 0
> SW-AULA-01(config-line)# logging synchronous
> SW-AULA-01(config-line)# end
> SW-AULA-01# show running-config
> SW-AULA-01# copy running-config startup-config
> ```

#### 3.9.1 Verificacions que s'han de fer

Després de la configuració:

1. Comprova que el *prompt* mostra *SW-AULA-01*.
2. Executa *show running-config* i localitza les ordres introduïdes.
3. Comprova que *show startup-config* conté la configuració després de desar-la.
4. Surt de la sessió i torna a entrar per comprovar el bàner i la contrasenya de consola.
5. Entra al mode privilegiat i comprova que es demana el secret configurat.
6. Reinicia només si el professor ho autoritza i verifica que la configuració es conserva.

> **Idea clau:** L'evidència d'una pràctica correcta és una combinació de configuració, ordres de verificació i proves. Una captura d'ordres sense interpretació no demostra que el dispositiu funcioni com s'havia planificat.

### 3.10 Activitats del tema

Aquí tens [activitats](../exercicis/ra3-activitats-apunts.md) per repassar els apunts.

### 3.11 Resum del tema

> **En acabar aquest capítol has de recordar...**
>
> * Cisco IOS permet administrar commutadors i encaminadors mitjançant una CLI organitzada en modes.
> * La consola és adequada per a la primera configuració i la recuperació, SSH és l'opció recomanada per a l'accés remot.
> * El *prompt* indica el dispositiu, el nivell de privilegi i el context de configuració.
> * *enable*, *configure terminal*, *interface*, *line*, *exit* i *end* permeten desplaçar-se entre els modes principals.
> * L'ajuda contextual amb *?*, la tabulació i l'historial redueixen errors de sintaxi.
> * Les ordres *show* permeten consultar l'estat i verificar els canvis.
> * *running-config* és la configuració activa i es manté a la RAM.
> * *startup-config* és la configuració d'arrencada i es conserva a la NVRAM.
> * *copy running-config startup-config* desa els canvis perquè es mantinguin després d'un reinici.
> * Una pràctica correcta segueix el cicle planificar, configurar, verificar, corregir i desar.