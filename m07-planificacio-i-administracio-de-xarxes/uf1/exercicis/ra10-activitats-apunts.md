# Activitats del RA10

## 1. ACL estàndard

> **Activitat: ACL estàndard**
>
> Impedeix que l’host 192.168.10.50 accedeixi a la xarxa 192.168.30.0/24, però permet la resta de la xarxa d’origen. Justifica la interfície i direcció escollides.

<details><summary><strong>Veure solució</strong></summary>

```text
Router(config)# ip access-list standard BLOQUEIG-HOST-50
Router(config-std-nacl)# deny host 192.168.10.50
Router(config-std-nacl)# permit any
Router(config-std-nacl)# exit

Router(config)# interface GigabitEthernet 0/1
Router(config-if)# ip access-group BLOQUEIG-HOST-50 out
```

**Justificació de la ubicació i direcció:**

* **Ubicació:** Com que es tracta d'una **ACL estàndard**, només pot filtrar per l'adreça IPv4 d'origen. Per aquest motiu, s'ha de col·locar **a prop de la xarxa de destinació** (*192.168.30.0/24*). Si es col·loqués a prop de l'origen, es bloquejaria tot el trànsit de l'host *192.168.10.50* cap a qualsevol altra xarxa.
* **Direcció (*out*):** S'aplica en sentit de sortida (*out*) a la interfície del router que connecta directament amb la xarxa *192.168.30.0/24* (en l'exemple, *GigabitEthernet 0/1*). Així només es filtra el trànsit que ja ha estat encaminat cap a aquesta xarxa.

</details>

## 2. ACL estesa

> **Activitat: ACL estesa**
>
> Permet que la VLAN 20 accedeixi al servidor 192.168.30.10 només per HTTP, HTTPS i DNS. Denega la resta de trànsit cap al servidor, però no bloquegis altres destinacions.

<details><summary><strong>Veure solució</strong></summary>

*(Suposem que l'adreçament de la VLAN 20 és *192.168.20.0/24* i que la subinterfície del router que li dona servei és *GigabitEthernet 0/0.20*)*

```text
Router(config)# ip access-list extended PERMETRE-SERVEIS-WEB
Router(config-ext-nacl)# permit tcp 192.168.20.0 0.0.0.255 host 192.168.30.10 eq 80
Router(config-ext-nacl)# permit tcp 192.168.20.0 0.0.0.255 host 192.168.30.10 eq 443
Router(config-ext-nacl)# permit udp 192.168.20.0 0.0.0.255 host 192.168.30.10 eq 53
Router(config-ext-nacl)# permit tcp 192.168.20.0 0.0.0.255 host 192.168.30.10 eq 53
Router(config-ext-nacl)# deny ip 192.168.20.0 0.0.0.255 host 192.168.30.10
Router(config-ext-nacl)# permit ip any any
Router(config-ext-nacl)# exit

Router(config)# interface GigabitEthernet 0/0.20
Router(config-if)# ip access-group PERMETRE-SERVEIS-WEB in
```

**Explicació:**

* Les regles *permit* autoritzen HTTP (TCP 80), HTTPS (TCP 443) i DNS (UDP 53 i TCP 53) cap al servidor *192.168.30.10*.
* La regla *deny ip* bloqueja qualsevol altre trànsit procedent de la VLAN 20 dirigit específicament al servidor.
* La regla final *permit ip any any* evita que el *deny any* implícit bloquegi el trànsit cap a altres destinacions.
* Al ser una **ACL estesa**, s'aplica **a prop de l'origen** (en direcció *in* a la interfície o subinterfície de la VLAN 20) per descartar el trànsit no permès tan aviat com sigui possible.

</details>

## 3. Diagnòstic d'ordre

> **Activitat: diagnòstic d’ordre**
>
> Una ACL conté primer *permit ip any any* i després diverses denegacions. Explica per què les denegacions no tenen efecte i proposa l’ordre correcte.

<details><summary><strong>Veure solució</strong></summary>

**Per què no tenen efecte les denegacions?** Les ACL s'avaluen de manera **seqüencial (de dalt a baix)** i el router aplica la **primera regla que coincideix** amb el paquet, aturant immediatament la comprovació de la resta de la llista. Com que *permit ip any any* coincideix amb absolutament qualsevol paquet IPv4, tots els paquets són permesos a la primera línia i mai no s'arriba a avaluar les regles *deny* posteriors.

**Ordre correcte:** Les regles sempre s'han d'ordenar **de més específica a més general**:

1. Primer les regles **específiques** (tant *permit* com *deny* per a hosts, xarxes o ports concrets).
2. Al final, la regla **general** (*permit ip any any*), si es vol permetre la resta del trànsit i evitar el *deny any* implícit.

</details>