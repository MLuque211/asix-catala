# Activitats del RA7

## 1. Protecció dels ports d'una aula

> **Activitat: protecció dels ports d'una aula**
>
> Configura *Fa0/1-12* com a ports d'accés de la VLAN 30, amb un màxim d'una MAC sticky i mode *restrict*. Desactiva *Fa0/13-24* i assigna'ls a la VLAN 999. Verifica la configuració i provoca una violació controlada en un port.

<details><summary><strong>Veure solució</strong></summary>

1. **Configuració dels ports actius (*Fa0/1-12*):**

```text
SW1(config)# vlan 30
SW1(config-vlan)# name AULA
SW1(config-vlan)# exit

SW1(config)# interface range Fa0/1-12
SW1(config-if-range)# switchport mode access
SW1(config-if-range)# switchport access vlan 30
SW1(config-if-range)# switchport port-security
SW1(config-if-range)# switchport port-security maximum 1
SW1(config-if-range)# switchport port-security mac-address sticky
SW1(config-if-range)# switchport port-security violation restrict
SW1(config-if-range)# exit
```

2. **Desactivació i aïllament dels ports no utilitzats (*Fa0/13-24*):**

```text
SW1(config)# vlan 999
SW1(config-vlan)# name NO-UTILITZADA
SW1(config-vlan)# exit

SW1(config)# interface range Fa0/13-24
SW1(config-if-range)# switchport mode access
SW1(config-if-range)# switchport access vlan 999
SW1(config-if-range)# shutdown
SW1(config-if-range)# end
```

3. **Verificació de la configuració:**

```text
SW1# show port-security
SW1# show port-security interface Fa0/1
SW1# show port-security address
SW1# show interfaces status
```

4. **Provocar una violació controlada:**

Connecta un primer equip a *Fa0/1* perquè el commutador n'aprengui la MAC (comprova-ho amb *show port-security address+). Després desconnecta'l i connecta un segon equip diferent al mateix port. Amb *show port-security interface Fa0/1* veuràs que el comptador *Security Violation Count* s'incrementa i que les trames del segon equip es descarten, però el port continua actiu (*up/up*) perquè està en mode *restrict*.

</details>

## 2. Comparació de modes

> **Activitat: comparació de modes**
>
> Explica què observarà l'administrador quan es connecta un segon equip en modes *protect*, *restrict* i *shutdown*. Indica quin mode utilitzaries si cal registrar la incidència sense apagar el port.

<details><summary><strong>Veure solució</strong></summary>

Quan es connecta un segon equip en un port configurat amb un màxim d'una MAC, l'administrador observarà un comportament diferent segons el mode:

* **Mode *protect*:** descarta les trames del segon equip, però no genera cap missatge de registre ni incrementa el comptador de violacions, i el port continua actiu.
* **Mode *restrict*:** descarta les trames del segon equip, registra la violació (incrementa el comptador i genera un missatge *syslog*/SNMP), i manté el port actiu.
* **Mode *shutdown*:** descarta les trames, registra la violació i desactiva el port, deixant-lo en estat *err-disabled* (visible amb *show interfaces status err-disabled*). Per recuperar-lo, cal retirar la causa i aplicar *shutdown* i *no shutdown* a la interfície.

**Mode recomanat:** El mode que registra la incidència sense apagar el port és ***restrict***.

</details>