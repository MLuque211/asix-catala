# Projecte 9.2 - Automatització Windows i Linux

## Objectius

* Configurar automatitzacions avançades tant a Windows com a Linux.
* Investigar eines de sistema i comprendre com reaccionen a esdeveniments.
* Entendre les diferències entre Windows i Linux en mecanismes d’automatització.

## Requeriments

* VirtualBox
* 1 MV Windows 10
* 1 MV Ubuntu Desktop 18+

## 1a PART – Automatització en Windows (eines avançades)

### Acció 1 — Configuració d’un esdeveniment d’alt ús de CPU

1. Obre el **Visor d’esdeveniments**.
2. Ves a: `Microsoft → Windows → Diagnostics-Performance → Operational`.
3. Investiga quins esdeveniments registren problemes de rendiment:
   * Arrencada lenta.
   * Temps de resposta elevat.
   * Problemes de disc o CPU.
4. Identifica almenys **dos ID d’esdeveniment** relacionats amb el rendiment.
5. Anota’ls per usar-los a la tasca.

### Acció 2 — Creació d’una tasca basada en aquests esdeveniments

Crea una tasca al **Programador de Tasques** amb:

* **Activador (*Trigger*):**
  * Basada en un dels esdeveniments trobats.
  * Aplica un **filtratge XML manual** per assegurar que només es detecten esdeveniments específics (`Obrir Filtre → XML → Editar → Habilitar consulta manual`).

### Acció 3 — Acció i comportament de la tasca

La tasca ha de:

* Mostrar una notificació a l’usuari mitjançant una ordre com:

  ```cmd
  msg * "Alerta: alta càrrega de CPU"
  ```
* Estar configurada perquè:
  * S’aturi si dura més d’**1 minut**.
  * S’executi amb **privilegis elevats**.
  * Només funcioni si l’ordinador està **connectat a la corrent**.
  * **NO** s’executi si l’usuari està inactiu més de **15 minuts**.

### Acció 4 — Validacions

Realitza totes aquestes comprovacions:

* Provoca un escenari de càrrega alta (diverses aplicacions obertes).
* Confirma que l’esdeveniment apareix al Visor.
* Verifica que la tasca s’executa automàticament.
* Consulta l’historial de la tasca.
* Revisa les execucions fallides i explica el motiu d’una de les fallades trobades.

### Reflexió Windows

Explica per què rebre alertes automàtiques de rendiment pot evitar incidències greus en:

* Servidors
* Ordinadors corporatius
* Entorns educatius
* Ordinadors compartits

*(Proporciona exemples reals.)*

## 2a PART – Automatització en Linux (`cron`, `systemd` i `at`)

### Acció 1 — Exploració inicial

* Comprova l’estat del servei `cron`.
* Verifica si arrenca automàticament amb el sistema.
* Analitza els elements següents i explica breument la funció de cadascun:
  * `/etc/crontab`
  * `/etc/cron.hourly/`
  * `/etc/cron.daily/`
  * `/etc/cron.weekly/`

### Acció 2 — Tasca `cron`

Programa una tasca `cron` que:

* Executi una ordre nativa (per exemple, escriure un text o la data en un fitxer del teu `home`).
* S’executi **cada 10 minuts**.
* Inclogui **dues ordres a la mateixa línia**.

Comprova:

* L’entrada a `crontab -l`.
* Que el fitxer generat es va omplint.
* Que les hores coincideixen amb l’interval programat.

### Acció 3 — Automatització amb `systemd timers`

Crea un servei personalitzat que executi una ordre nativa del sistema, com:

```bash
/usr/bin/uptime >> /var/log/uptime_registre.txt
```

**Requisits:**

* Crea la unitat del servei.
* Crea el *timer* perquè s’executi **cada 30 minuts**.
* Activa el *timer*.

**Comprova:**

* `systemctl list-timers`
* `journalctl -u <nom_servei>.service`

**Tasques addicionals:**

* Executa el servei manualment.
* Desactiva el *timer*, espera i comprova que no hi hagi noves execucions.
* Torna a activar-lo i verifica que torna a funcionar.

### Acció 4 — Automatització puntual amb `at`

1. Programa `date` perquè s’executi d’aquí a **20 minuts**.
2. Comprova:
   * `atq`
   * El resultat un cop executat.
3. Programa una segona comanda per a **demà a les 9:00**.
4. Elimina **només una** de les dues tasques.
5. Verifica que l’altra es manté.

### Reflexió Linux

Explica quan és millor utilitzar:

* `cron`
* `systemd timers`
* `at`

*(Inclou un exemple real per a cada opció.)*