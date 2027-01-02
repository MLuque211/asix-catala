# Activitats del RA11

## 1. Sortida a Internet amb PAT

> **Activitat: sortida a Internet amb PAT**
>
> Configura PAT perquè les xarxes *192.168.10.0/24*, *192.168.20.0/24* i *192.168.30.0/24* comparteixin l'adreça de la interfície exterior. Genera connexions simultànies i interpreta la taula de traduccions.

<details><summary><strong>Veure solució</strong></summary>

1. **Definir les interfícies *inside* i *outside*** (suposant que *GigabitEthernet 0/0* —o les seves subinterfícies— apunta cap a la xarxa interna i *GigabitEthernet 0/1* cap a l'exterior):

```text
R1(config)# interface GigabitEthernet 0/0
R1(config-if)# ip nat inside
R1(config-if)# exit
R1(config)# interface GigabitEthernet 0/1
R1(config-if)# ip nat outside
R1(config-if)# exit
```

*(Nota: si les tres xarxes estan separades per VLANs amb router-on-a-stick, cal aplicar *ip nat inside* a cada subinterfície interna corresponent, per exemple *g0/0.10*, *g0/0.20* i *g0/0.30*.)*

2. **Crear l'ACL estàndard per identificar les tres xarxes internes:**

```text
R1(config)# access-list 1 permit 192.168.10.0 0.0.0.255
R1(config)# access-list 1 permit 192.168.20.0 0.0.0.255
R1(config)# access-list 1 permit 192.168.30.0 0.0.0.255
```

3. **Configurar PAT (NAT overload) utilitzant la interfície exterior:**

```text
R1(config)# ip nat inside source list 1 interface GigabitEthernet 0/1 overload
```

4. **Generar connexions simultànies i verificar la taula:**

Després de generar trànsit (per exemple, peticions HTTP o pings simultanis des d'equips de les diferents xarxes cap a un servidor extern), executem:

```text
R1# show ip nat translations
```

Exemple de sortida esperada (suposant que la interfície *g0/1* té l'IP pública *203.0.113.1*):

```text
Pro Inside global         Inside local          Outside local        Outside global
tcp 203.0.113.1:1024      192.168.10.10:1024    198.51.100.20:80     198.51.100.20:80
tcp 203.0.113.1:1025      192.168.20.15:1024    198.51.100.20:80     198.51.100.20:80
icmp 203.0.113.1:1        192.168.30.5:1        198.51.100.20:1      198.51.100.20:1
```

**Interpretació:**

* Tots els hosts interns (*Inside local*) comparteixen la mateixa adreça IP pública (*Inside global: 203.0.113.1*).
* El router diferencia cada connexió mitjançant el **protocol** (*tcp*, *icmp*, *udp*) i el **número de port** (o identificador ICMP). Si dos hosts utilitzen el mateix port d'origen local (com el *1024* a l'exemple), el router n'assigna un de diferent a la part global (*1025*) per poder encaminar correctament les respostes.

</details>

## 2. Publicació d'un servidor

> **Activitat: publicació d'un servidor**
>
> Publica el servei HTTPS del servidor intern *192.168.30.10* mitjançant l'adreça pública *203.0.113.10*. Verifica que només el port configurat queda traduït.

<details><summary><strong>Veure solució</strong></summary>

1. **Comprovar que les interfícies estan marcades correctament:**

```text
R1(config)# interface GigabitEthernet 0/0
R1(config-if)# ip nat inside
R1(config-if)# exit
R1(config)# interface GigabitEthernet 0/1
R1(config-if)# ip nat outside
R1(config-if)# exit
```

2. **Configurar la traducció estàtica de port (Port Forwarding) per a HTTPS (TCP 443):**

```text
R1(config)# ip nat inside source static tcp 192.168.30.10 443 203.0.113.10 443
```

3. **Verificació:**

Executant *show ip nat translations* abans i després de generar trànsit:

```text
R1# show ip nat translations
Pro Inside global         Inside local          Outside local        Outside global
tcp 203.0.113.10:443      192.168.30.10:443     ---                  ---
```

* Quan un client extern accedeix a *https://203.0.113.10* (port TCP *443*), el router reescriu la destinació cap a *192.168.30.10:443* i la connexió funciona.
* Si un client extern intenta accedir a un altre servei del servidor mitjançant l'adreça pública (per exemple, HTTP al port TCP *80* o SSH al port *22*), el router no troba cap entrada coincident a la taula de traduccions i descarta o rebutja la connexió. Així es verifica que **només** el port *443/tcp* queda traduït.

</details>

## 3. Diagnòstic de NAT

> **Activitat: diagnòstic de NAT**
>
> La xarxa interna té ruta per defecte i arriba al router exterior, però *show ip nat translations* és buit. Proposa comprovacions relacionades amb l'ACL, les interfícies inside/outside i la generació de trànsit.

<details><summary><strong>Veure solució</strong></summary>

Si la taula de traduccions apareix buida, cal seguir aquestes comprovacions de manera ordenada:

1. **Interfícies *inside* i *outside*:**

   * Comprovar amb *show running-config* o *show ip nat statistics* que s'han definit almenys una interfície *ip nat inside* i una *ip nat outside*.
   * Assegurar-se que no estan intercanviades (la que mira cap a la LAN ha de ser *inside* i la que mira cap a Internet/WAN ha de ser *outside*).
   * Si s'utilitzen subinterfícies (VLANs), verificar que *ip nat inside* estigui configurat a cada subinterfície i no només a la interfície física.

2. **ACL de NAT:**

   * Revisar amb *show access-lists* que l'ACL referenciada a l'ordre *ip nat inside source list ...* existeix i conté exactament el número o nom correcte.
   * Comprovar que la màscara *wildcard* és correcta (per exemple, *0.0.0.255* per a una */24*) i que la regla fa *permit* (i no *deny*) sobre les xarxes internes.
   * Revisar el comptador de coincidències (*matches*) de l'ACL: si és *0*, el trànsit no està encaixant amb les regles definides.

3. **Generació de trànsit:**

   * Les traduccions dinàmiques (NAT dinàmic i PAT) **només es creen quan circula trànsit** que travessa el router des d'una interfície *inside* cap a una *outside*.
   * Assegurar-se que les proves (ping, HTTP, etc.) es fan **des d'un host intern** cap a una adreça externa, i no des del propi router (el trànsit generat localment pel router no sol activar *ip nat inside source*).
   * Si es fa un ping, confirmar que hi ha activitat recent i tornar a comprovar la taula immediatament abans que expiri el temporitzador (*timeout*) de l'entrada.

</details>