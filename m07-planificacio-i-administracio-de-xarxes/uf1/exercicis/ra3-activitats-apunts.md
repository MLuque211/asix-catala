# Activitats del ra3

## 1. Primera pràctica guiada (posada en marxa d'un commutador)

> **Activitat: posada en marxa d'un commutador**
>
> Has de preparar un commutador de laboratori amb el nom *SW-LAB-01*.
>
> **Topologia:**
>
> | PC d'administració | SW-LAB-01 |
> | :---: | :---: |
> | Emulador de terminal | Port de consola |
>
> Realitza les tasques següents:
>
>  1. connecta't al dispositiu per consola i identifica el *prompt* inicial
>  2. accedeix al mode EXEC privilegiat
>  3. entra al mode de configuració global
>  4. assigna el nom *SW-LAB-01*
>  5. desactiva la resolució DNS provocada per ordres incorrectes
>  6. configura un *enable secret*
>  7. activa *service password-encryption*
>  8. configura un bàner que indiqui que l'accés està restringit
>  9. protegeix la línia de consola i configura un temps d'inactivitat de 10 minuts
> 10. torna al mode privilegiat i verifica la configuració
> 11. desa els canvis a *startup-config*
> 12. explica com comprovaries que els canvis es conserven després d'un reinici.
>
> **Evidències que cal lliurar:**
>
> * captura del *prompt* amb el nom nou
> * fragment rellevant de *show running-config*
> * resultat de l'operació de desament
> * breu justificació de les comprovacions realitzades.
>
> **Espai per a observacions:**

<details><summary><strong>Veure solució</strong></summary>

1. Connectar el PC d'administració al port de consola del commutador amb un emulador de terminal (9600 8N1). El *prompt* inicial acostuma a ser *Switch>*.

2. Seqüència d'ordres (punts 2 a 11):

```text
Switch> enable
Switch# configure terminal
Switch(config)# hostname SW-LAB-01
SW-LAB-01(config)# no ip domain-lookup
SW-LAB-01(config)# enable secret ClauPrivilegiada
SW-LAB-01(config)# service password-encryption
SW-LAB-01(config)# banner motd #Acces restringit al personal autoritzat#
SW-LAB-01(config)# line console 0
SW-LAB-01(config-line)# password ClauConsola
SW-LAB-01(config-line)# login
SW-LAB-01(config-line)# exec-timeout 10 0
SW-LAB-01(config-line)# logging synchronous
SW-LAB-01(config-line)# end
SW-LAB-01# show running-config
SW-LAB-01# copy running-config startup-config
```

12. Comprovació després d'un reinici:
* Executar show startup-config per verificar que els canvis s'han desat a la NVRAM.
* Reiniciar el commutador amb reload (només si el professor ho autoritza) i comprovar que en arrencar apareix el bàner, es demana la contrasenya de consola, el prompt continua sent SW-LAB-01> i es demana l'enable secret en passar al mode privilegiat.
* (Les contrasenyes són exemples de laboratori; en un entorn real han de ser robustes.)

</details>

## 2. Activitats de consolidació

### 2.1 Interpretació dels modes

> **Activitat: identificació del prompt**
>
> Indica el mode representat per cada *prompt* i escriu una ordre que es pugui executar en aquell context.
>
> 1. Switch>
> 2. SW1#
> 3. SW1(config)#
> 4. SW1(config-if)#
> 5. SW1(config-line)#

<details><summary><strong>Veure solució</strong></summary>

1. *Switch>*: mode EXEC d'usuari. Exemple: *show clock*.
2. *SW1#*: mode EXEC privilegiat. Exemple: *show running-config*.
3. *SW1(config)#*: configuració global. Exemple: *hostname SW1*.
4. *SW1(config-if)#*: configuració d'interfície. Exemple: *description PC-PROFESSOR*.
5. *SW1(config-line)#*: configuració de línia. Exemple: *exec-timeout 10 0*.

</details>

### 2.2 Recorregut entre modes

> **Activitat: navegació per la CLI**
>
> Escriu les ordres necessàries per completar aquest recorregut:
>
> *Switch>* $\rightarrow$ *Switch#* $\rightarrow$ *Switch(config)#* $\rightarrow$ *Switch(config-if)#* $\rightarrow$ *Switch#*
>
> Utilitza la interfície *FastEthernet 0/5*.

<details><summary><strong>Veure solució</strong></summary>

```text
Switch> enable
Switch# configure terminal
Switch(config)# interface FastEthernet 0/5
Switch(config-if)# end
Switch#
```

</details>


### 2.3 Selecció del mètode d'accés

> **Activitat: consola o SSH**
>
> Indica quin mètode d'accés utilitzaries i justifica la resposta:
>
> 1. un commutador nou sense adreça IP ni configuració
> 2. un commutador situat en un armari d'una altra planta i accessible per xarxa
> 3. un dispositiu que ha perdut la connectivitat IP
> 4. una administració remota en què les credencials no poden circular en text clar
> 5. un equip antic que només admet Telnet i que s'ha de migrar.

<details><summary><strong>Veure solució</strong></summary>

1. Consola, perquè el dispositiu encara no té connectivitat IP.
2. SSH, perquè permet una administració remota xifrada.
3. Consola o un altre accés fora de banda, perquè la xarxa de dades no funciona.
4. SSH, perquè xifra credencials i contingut de la sessió.
5. Telnet només com a mesura temporal i en un entorn controlat, cal planificar la substitució o actualització de l'equip.

</details>

### 2.4 Ajuda contextual

> **Activitat: construcció d'ordres**
>
> Explica com utilitzaries *?* per resoldre les situacions següents sense consultar una llista externa d'ordres:
>
> 1. no recordes quines ordres comencen per *sh*
> 2. vols saber quins paràmetres accepta *show*
> 3. vols saber quins tipus d'interfície es poden seleccionar
> 4. IOS indica que una ordre és incompleta
> 5. l'abreviació que has escrit és ambigua.

<details><summary><strong>Veure solució</strong></summary>

1. Escriure *sh?*.
2. Escriure *show ?*.
3. Des de configuració global, escriure *interface ?*.
4. Afegir un espai i *?* després de la part correcta de l'ordre per veure què falta.
5. Escriure més caràcters fins que l'ordre sigui inequívoca o consultar les coincidències amb *?*.

</details>

### 2.5 *running-config* i *startup-config*

> **Activitat: persistència de la configuració**
>
> Un alumne canvia el nom del commutador a *SW-BIBLIOTECA*, comprova que el *prompt* ha canviat i reinicia immediatament l'equip. Després del reinici torna a aparèixer el nom anterior.
>
> 1. Explica què ha succeït.
> 2. Indica a quin fitxer s'havia aplicat el canvi.
> 3. Escriu l'ordre que faltava.
> 4. Indica dues ordres que permetin comparar la configuració activa i la d'arrencada.

<details><summary><strong>Veure solució</strong></summary>

El canvi s'ha aplicat a *running-config*, però no s'ha copiat a *startup-config*. En reiniciar, el dispositiu ha carregat la configuració d'arrencada anterior.

L'ordre que faltava és:

```text
copy running-config startup-config
```

Les ordres de comparació són *show running-config* i *show startup-config*.

</details>

### 2.6 Diagnòstic d'una configuració

> **Activitat: correcció d'errors**
>
> Analitza aquesta sessió:
>
> ```text
> Switch> hostname SW1
> % Invalid input detected at '^' marker.
> Switch> configure terminal
> % Invalid input detected at '^' marker.
> Switch> enable
> Switch# configure terminal
> Switch(config)# hostname SW1
> SW1(config)# copy running-config startup-config
> % Invalid input detected at '^' marker.
> ```
>
> 1. Per què fallen les dues primeres ordres?
> 2. Per què *hostname SW1* funciona després?
> 3. Com es pot executar correctament l'ordre de còpia?
> 4. Escriu la seqüència corregida completa.

<details><summary><strong>Veure solució</strong></summary>

Les dues primeres ordres fallen perquè el dispositiu encara es troba en mode EXEC d'usuari. *hostname* requereix configuració global i *configure terminal* requereix el mode EXEC privilegiat.

L'ordre de còpia és una ordre del mode privilegiat. Es pot tornar-hi amb *end* i executar-la, o utilitzar *do copy running-config startup-config* si la versió d'IOS ho admet.

```text
Switch> enable
Switch# configure terminal
Switch(config)# hostname SW1
SW1(config)# end
SW1# copy running-config startup-config
```

</details>

### 2.7 Configuració inicial acumulativa

> **Activitat: configuració de SW-ADMIN-01**
>
> Escriu una configuració que compleixi aquests requisits:
>
> * nom del dispositiu: *SW-ADMIN-01*
> * desactivació de la resolució DNS per ordres incorrectes
> * secret del mode privilegiat
> * xifrat bàsic de les contrasenyes visibles
> * bàner d'accés restringit
> * contrasenya de consola
> * desconnexió després de cinc minuts d'inactivitat
> * sincronització dels missatges de consola
> * verificació i desament final.
>
> Anota al costat de cada ordre el mode des del qual s'ha d'executar.

<details><summary><strong>Veure solució</strong></summary>

Una possible solució és:

```text
Switch> enable
Switch# configure terminal
Switch(config)# hostname SW-ADMIN-01
SW-ADMIN-01(config)# no ip domain-lookup
SW-ADMIN-01(config)# enable secret ClauPrivilegiada
SW-ADMIN-01(config)# service password-encryption
SW-ADMIN-01(config)# banner motd #Acces restringit#
SW-ADMIN-01(config)# line console 0
SW-ADMIN-01(config-line)# password ClauConsola
SW-ADMIN-01(config-line)# login
SW-ADMIN-01(config-line)# exec-timeout 5 0
SW-ADMIN-01(config-line)# logging synchronous
SW-ADMIN-01(config-line)# end
SW-ADMIN-01# show running-config
SW-ADMIN-01# copy running-config startup-config
```

La contrasenya concreta pot variar, però en un entorn real ha de ser robusta i diferent dels exemples del llibre.

</details>