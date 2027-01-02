# Índex

* [RA11](#ra11)
* [NAT i PAT](#nat-i-pat)
  * [11.1 Adreces privades i públiques](#111-adreces-privades-i-públiques)
  * [11.2 Terminologia](#112-terminologia)
  * [11.3 Interfícies inside i outside](#113-interfícies-inside-i-outside)
  * [11.4 NAT estàtic](#114-nat-estàtic)
  * [11.5 Reenviament de ports](#115-reenviament-de-ports)
  * [11.6 NAT dinàmic](#116-nat-dinàmic)
  * [11.7 PAT o NAT overload](#117-pat-o-nat-overload)
  * [11.8 Taula de traduccions](#118-taula-de-traduccions)
  * [11.9 Procés d'un paquet amb PAT](#119-procés-dun-paquet-amb-pat)
  * [11.10 Diagnòstic](#1110-diagnòstic)
  * [11.11](#1111-activitats-del-tema)

# RA11

## NAT i PAT

> **Objectius d'aprenentatge** En acabar aquest capítol, hauries de ser capaç de:
>
> * explicar per què es tradueixen adreces privades a adreces públiques
> * interpretar els conceptes inside local, inside global, outside local i outside global
> * configurar NAT estàtic
> * configurar reenviament de ports
> * configurar PAT amb sobrecàrrega
> * consultar la taula de traduccions i els comptadors
> * diagnosticar errors d'interfícies inside/outside i ACL de NAT.

> **Idea clau:** NAT modifica adreces IP entre dos espais d'adreçament. PAT permet que molts hosts comparteixin una adreça pública diferenciant les connexions pels ports de transport.

### 11.1 Adreces privades i públiques

Les xarxes internes utilitzen habitualment adreces privades que no s'encaminen a Internet. El router de frontera tradueix aquestes adreces a una o més adreces públiques.

![ra11-066](./img/ra11-066.png)

### 11.2 Terminologia

**Taula 11.1.** *Terminologia de NAT*

| Terme | Significat |
| :---: | :--- |
| **Inside local** | adreça de l'host intern vista dins de la xarxa privada |
| **Inside global** | adreça pública que representa l'host intern |
| **Outside local** | adreça de l'host extern tal com es veu des de la xarxa interna |
| **Outside global** | adreça real de l'host extern |

### 11.3 Interfícies inside i outside

Abans de crear traduccions cal marcar els costats de la frontera NAT.

```text
R1(config)# interface GigabitEthernet 0/0
R1(config-if)# ip nat inside
R1(config)# interface GigabitEthernet 0/1
R1(config-if)# ip nat outside
```

### 11.4 NAT estàtic

NAT estàtic crea una correspondència permanent d'una adreça privada amb una pública.

![ra11-067](./img/ra11-067.png)

```text
R1(config)# ip nat inside source static 192.168.10.10 203.0.113.10
```

És útil per publicar un servidor que ha de tenir una adreça externa estable.

### 11.5 Reenviament de ports

Es pot publicar només un servei concret d'un host intern.

![ra11-068](./img/ra11-068.png)

```text
R1(config)# ip nat inside source static tcp 192.168.10.10 443 203.0.113.10 443
```

Aquesta traducció envia les connexions TCP al port 443 de l'adreça pública cap al port 443 del servidor intern.

### 11.6 NAT dinàmic

NAT dinàmic selecciona temporalment una adreça d'un conjunt públic. Requereix definir una ACL per identificar els hosts interns i un pool d'adreces.

### 11.7 PAT o NAT overload

PAT permet que diversos hosts comparteixin una mateixa adreça pública. El router manté una taula que inclou protocol, adreces i ports.

![ra11-069](./img/ra11-069.png)

> **Exemple: PAT utilitzant l'adreça de la interfície exterior**
>
> ```text
> R1(config)# access-list 1 permit 192.168.10.0 0.0.0.255
> R1(config)# access-list 1 permit 192.168.20.0 0.0.0.255
> R1(config)# ip nat inside source list 1 interface GigabitEthernet 0/1 overload
> ```

> **Atenció:** L'ACL utilitzada per NAT identifica quines adreces s'han de traduir. No s'aplica necessàriament a una interfície com una ACL de filtratge.

### 11.8 Taula de traduccions

```text
show ip nat translations       traduccions actives
show ip nat statistics         comptadors i configuració
clear ip nat translation *     esborra traduccions dinàmiques.
```

Una entrada PAT pot mostrar dues connexions amb la mateixa inside global però ports diferents.

![ra11-070](./img/ra11-070.png)

### 11.9 Procés d'un paquet amb PAT

1. el paquet entra per una interfície `ip nat inside`
2. l'ACL de NAT determina que l'origen s'ha de traduir
3. el router substitueix l'adreça privada i, si cal, el port d'origen
4. registra la traducció
5. quan arriba la resposta, consulta la taula i restaura l'adreça i el port interns.

### 11.10 Diagnòstic

1. comprovar adreçament i rutes
2. verificar quina interfície és inside i quina outside
3. revisar l'ACL de NAT
4. generar trànsit des d'un host intern
5. consultar traduccions i estadístiques
6. comprovar ACL de filtratge que puguin bloquejar el trànsit.

### 11.11 Activitats del tema

Aquí tens [activitats](../exercicis/ra11-activitats-apunts.md) per repassar els apunts.