# Índex

* [RA7](#ra7)
* [Seguretat dels commutadors](#seguretat-dels-commutadors)
  * [7.1 Seguretat física i administrativa](#71-seguretat-física-i-administrativa)
  * [7.2 Ports no utilitzats](#72-ports-no-utilitzats)
  * [7.3 Inundació de la taula MAC](#73-inundació-de-la-taula-mac)
  * [7.4 Activació de port security](#74-activació-de-port-security)
    * [7.4.1 MAC segura estàtica](#741-mac-segura-estàtica)
    * [7.4.2 Aprenentatge dinàmic](#742-aprenentatge-dinàmic)
    * [7.4.3 Aprenentatge sticky](#743-aprenentatge-sticky)
  * [7.5 Modes de violació](#75-modes-de-violació)
  * [7.6 Verificació](#76-verificació)
  * [7.7 Recuperació d'un port](#77-recuperació-dun-port)
  * [7.8 Configuració completa d'exemple](#78-configuració-completa-dexemple)
  * [7.9 Activitats del tema](#79-activitats-del-tema)

# RA7

## Seguretat dels commutadors

> **Objectius d'aprenentatge** En acabar aquest capítol, hauries de ser capaç de:
>
> * identificar riscos físics, administratius i de capa 2;
> * protegir l'accés al dispositiu i desactivar ports no utilitzats;
> * explicar un atac d'inundació de la taula MAC;
> * configurar port security amb MAC estàtiques, dinàmiques i sticky;
> * diferenciar els modes protect, restrict i shutdown;
> * verificar una violació i recuperar un port desactivat.

> **Idea clau:** La seguretat del commutador combina protecció física, administració segura i controls sobre els ports d'accés.

### 7.1 Seguretat física i administrativa

Els commutadors s'han de situar en sales o armaris de comunicacions amb accés restringit. Un atacant amb accés físic pot desconnectar cables, reiniciar equips o utilitzar la consola.

La configuració administrativa ha d'incloure *enable secret*, usuaris locals, SSH, bàner d'accés, desament segur de la configuració i, quan sigui possible, una VLAN de gestió separada.

### 7.2 Ports no utilitzats

Els ports sense ús s'han d'apagar i es poden assignar a una VLAN no operativa.

```text
SW1(config)# vlan 999
SW1(config-vlan)# name NO-UTILITZADA
SW1(config)# interface range Fa0/10-24
SW1(config-if-range)# switchport mode access
SW1(config-if-range)# switchport access vlan 999
SW1(config-if-range)# shutdown
```

### 7.3 Inundació de la taula MAC

En un atac d'inundació, un host envia moltes trames amb adreces MAC d'origen falses. L'objectiu és omplir la taula MAC i forçar un comportament d'inundació més ampli. Port security limita quantes MAC i quines MAC poden aparèixer en un port.

### 7.4 Activació de port security

Port security s'aplica a ports d'accés.

```text
SW1(config)# interface Fa0/1
SW1(config-if)# switchport mode access
SW1(config-if)# switchport port-security
SW1(config-if)# switchport port-security maximum 1
```

#### 7.4.1 MAC segura estàtica

```text
SW1(config-if)# switchport port-security mac-address 00D0.BA11.0101
```

#### 7.4.2 Aprenentatge dinàmic

El commutador aprèn automàticament les MAC fins al màxim configurat, però les entrades no es conserven necessàriament després d'un reinici.

#### 7.4.3 Aprenentatge sticky

```text
SW1(config-if)# switchport port-security mac-address sticky
```

Les MAC apreses s'incorporen a *running-config*. Cal desar la configuració perquè es conservin després d'un reinici.

### 7.5 Modes de violació

Quan un switch detecta una violació de seguretat, ja sigui que es connecta una adreça MAC no permesa o un nombre superior al permès de MACs, es poden executar tres tipus d'accions: protegir (protect), restringir (restrict) o apagar (shutdown) el port que ha detectat la violació.

En la següent taula teniu un resum de les repercussions que té cada acció sobre el port del switch:

| Mode | Descarta trames | Registra la violació | Desactiva el port |
| :---: | :---: | :---: | :---: |
| **protect** | Sí | No | No |
| **restrict** | Sí | Sí | No |
| **shutdown** | Sí | Sí | Sí |

**Taula 7.1.** *Resposta davant una violació de port security*

```text
SW1(config-if)# switchport port-security violation restrict
```

> **Atenció:** El mode per defecte acostuma a ser **shutdown**. Una violació pot deixar el port en estat *err-disabled* i interrompre el servei fins que s'intervingui.

### 7.6 Verificació

```text
show port-security                   resum global;
show port-security interface Fa0/1   detall del port;
show port-security address           MAC segures;
show interfaces status err-disabled  ports desactivats per error.
```

### 7.7 Recuperació d'un port

Després de corregir la causa, es pot reiniciar administrativament la interfície:

```text
SW1(config)# interface Fa0/1
SW1(config-if)# shutdown
SW1(config-if)# no shutdown
```

### 7.8 Configuració completa d'exemple

> **Exemple: un ordinador amb sticky i registre de violacions**
>
> ```text
> interface FastEthernet 0/10
> description PC-SECRETARIA
> switchport mode access
> switchport access vlan 10
> switchport port-security
> switchport port-security maximum 1
> switchport port-security mac-address sticky
> switchport port-security violation restrict
> ```

### 7.9 Activitats del tema

Aquí tens [activitats](../exercicis/ra7-activitats-apunts.md) per repassar els apunts.