# Índex

* [RA10](#ra10)
* [Llistes de control d’accés](#llistes-de-control-daccés)
  * [10.1 Funcions de les ACL](#101-funcions-de-les-acl)
  * [10.2 Funcionament](#102-funcionament)
  * [10.3 Màscara wildcard](#103-màscara-wildcard)
  * [10.4 ACL estàndard](#104-acl-estàndard)
  * [10.5 ACL esteses](#105-acl-esteses)
  * [10.6 Direcció d’aplicació](#106-direcció-daplicació)
  * [10.7 Ordre de les regles](#107-ordre-de-les-regles)
  * [10.8 Verificació](#108-verificació)
  * [10.9 Procediment de disseny](#109-procediment-de-disseny)
  * [10.10 Activitats del tema](#1010-activitats-del-tema)

# RA10

## Llistes de control d’accés

> **Objectius d’aprenentatge** En acabar aquest capítol, hauries de ser capaç de:
>
> * explicar com una ACL filtra paquets en una interfície
> * interpretar l’avaluació seqüencial i la denegació implícita
> * calcular màscares wildcard
> * diferenciar ACL estàndard i esteses, numerades i amb nom
> * decidir la ubicació i la direcció d’una ACL
> * configurar, aplicar i verificar ACL IPv4
> * diagnosticar errors d’ordre, sintaxi i col·locació.

> **Idea clau:** Una ACL és una llista ordenada de regles. El router aplica la primera coincidència i, si cap regla coincideix, denega el paquet implícitament.

### 10.1 Funcions de les ACL

Les ACL poden limitar l’accés entre xarxes, protegir serveis, classificar trànsit i definir quins paquets utilitzen altres funcions, com NAT. No substitueixen un tallafoc complet, però són una eina fonamental de filtratge als routers.

![ra10-058](./img/ra10-058.png)

### 10.2 Funcionament

Cada paquet es compara amb les entrades de l’ACL de dalt a baix. Quan coincideix amb una regla, s’aplica *permit* o *deny* i s’atura l’avaluació.

![ra10-059](./img/ra10-059.png)

![ra10-060](./img/ra10-060.png)

> **Atenció:** Al final de tota ACL hi ha un *deny any* implícit. Una ACL incompleta pot bloquejar trànsit que no s’havia previst.

### 10.3 Màscara wildcard

La wildcard indica quins bits s’han de comprovar. Un bit 0 obliga a coincidir, un bit 1 s’ignora. Per obtenir-la a partir d’una màscara IPv4 es resta cada octet de 255.

| Màscara | Wildcard | Significat |
| :---: | :---: | :---: |
| 255.255.255.0 | 0.0.0.255 | qualsevol host d’una /24 |
| 255.255.255.255 | 0.0.0.0 | un host concret |
| 0.0.0.0 | 255.255.255.255 | qualsevol adreça |

Les paraules *host* i *any* simplifiquen els casos habituals.

![ra10-061](./img/ra10-061.png)

### 10.4 ACL estàndard

Les ACL estàndard filtren principalment per adreça IPv4 d’origen. S’acostumen a situar a prop de la destinació perquè no poden diferenciar serveis ni destinacions concretes. Per evitar bloquejar trànsit que no caldria.

![ra10-062](./img/ra10-062.png)

> **Exemple: ACL estàndard amb nom**
>
> ```text
> R1(config)# ip access-list standard BLOQUEIG-AULA
> 
> R1(config-std-nacl)# deny host 192.168.10.50
> 
> R1(config-std-nacl)# permit 192.168.10.0 0.0.0.255
> 
> R1(config)# interface GigabitEthernet 0/1
> R1(config-if)# ip access-group BLOQUEIG-AULA out
> ```

### 10.5 ACL esteses

Les ACL esteses poden filtrar per protocol, origen, destinació i ports TCP o UDP. S’acostumen a situar a prop de l’origen per descartar aviat el trànsit no permès.

![ra10-063](./img/ra10-063.png)

> **Exemple: permetre HTTP i HTTPS cap a un servidor**
>
> ```text
> R1(config)# ip access-list extended WEB-SERVIDOR
> 
> R1(config-ext-nacl)# permit tcp 192.168.10.0 0.0.0.255 host 192.168.30.10 eq 80
> 
> R1(config-ext-nacl)# permit tcp 192.168.10.0 0.0.0.255 host 192.168.30.10 eq 443
> 
> R1(config-ext-nacl)# deny ip 192.168.10.0 0.0.0.255 host 192.168.30.10
> 
> R1(config-ext-nacl)# permit ip any any
> ```

### 10.6 Direcció d’aplicació

* **in:** el paquet es filtra quan entra a la interfície, abans de la decisió de ruta.
* **out:** el paquet es filtra quan surt, després de la decisió de ruta.

Una interfície pot tenir com a màxim una ACL IPv4 per protocol, direcció i família d’adreces.

### 10.7 Ordre de les regles

Les regles més específiques han d’aparèixer abans que les generals. Un *permit ip any any* al principi anul·laria totes les denegacions posteriors.

![ra10-064](./img/ra10-064.png)

### 10.8 Verificació

```text
show access-lists       regles i comptadors
show ip access-lists    ACL IPv4
show ip interface       ACL aplicada i direcció
show running-config     configuració completa.
```
![ra10-065](./img/ra10-065.png)

### 10.9 Procediment de disseny

1. descriure el trànsit que s’ha de permetre i denegar
2. identificar origen, destinació, protocol i ports
3. calcular les wildcard
4. ordenar les regles de més específica a més general
5. decidir interfície i direcció
6. aplicar, provar i revisar comptadors.

### 10.10 Activitats del tema

Aquí tens [activitats](../exercicis/ra10-activitats-apunts.md) per repassar els apunts.