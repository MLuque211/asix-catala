# Projecte 10.2 - Linux server administration toolkit

**Introducció**

Una empresa disposa d'un servidor Ubuntu que utilitzen diferents treballadors i serveis interns. L'administrador necessita una eina que li permeti comprovar periòdicament l'estat del servidor, detectar possibles problemes de seguretat i generar informes per documentar-ne l'estat.

Us han encarregat desenvolupar una eina anomenada Linux Server Administration Toolkit, que permetrà automatitzar aquestes comprovacions. No haureu de programar-ho tot manualment. Podeu utilitzar IA per generar els scripts, però haureu de provar-los, detectar errors, adaptar-los i comprendre'n el funcionament.

**Objectiu**

- Administrar i consultar usuaris i grups.
- Analitzar permisos i detectar configuracions insegures.
- Consultar els registres del sistema.
- Comprovar l'estat dels serveis Linux.
- Utilitzar variables, condicionals, bucles i funcions Bash.
- Automatitzar comprovacions i generar informes.
- Integrar diferents scripts en una única eina.

**Requeriments**

- VirtualBox
- 1 MV Ubuntu 26.04.1
- Editor de text (nano)
- Accès a IA

**Organització del projecte**

- Creeu el directori:
- mkdir linux-server-toolkit
- cd linux-server-toolkit
- Organitzareu tots els scripts i informes dins d'aquest directori.


## Tasca 1. Auditoria d'usuaris i grups

**Situació professional**

L'empresa vol conèixer quins usuaris tenen accés al servidor i quins permisos generals tenen associats.

**Objectiu**

Crear un script que generi un inventari d'usuaris i grups. El script **01_auditoria_usuaris.sh** haurà de mostrar:
1. Mostrar el nom de l'equip i la data de l'auditoria.
2. Mostrar l'usuari que està executant l'script.
3. Mostrar els usuaris humans registrats al sistema (no els comptes de serveis).
4. Mostrar els grups de l'usuari actual.
5. Mostrar els usuaris que tenen permisos d'administració mitjançant el grup sudo.
6. Guardar tota la informació en informe_usuaris.txt.

**Comandes que pudeu investigar**
- whoami
- hostname
- date
- id
- getent passwd
- getent group

**Prompt**

Podeu utilitzar el prompt següent:

"Crea un script Bash per a Ubuntu que faci una auditoria d'usuaris i grups. Ha de mostrar el nom de l'equip, la data, l'usuari actual, els usuaris humans registrats i els membres del grup sudo. Ha de guardar els resultats en un fitxer. Explica les comandes utilitzades. Fes-lo senzill i explica'm què fa cada comanda."

### Resolució
L'script que s'ha creat amb IA i que s'ha retocat manualment és:

```bash
#!/bin/bash

INFORME="informe_usuaris.txt"

{
    echo ""
    echo "Auditoria d'usuaris i grups"
    echo ""

    echo "Nom de l'equip:"
    echo "$(hostname)"
    echo ""

    echo "Data de l'auditoria:"
    echo "$(date)"
    echo ""

    echo "Usuari actual:"
    echo "$(whoami)"
    echo ""

    echo "Usuaris humans registrats (UID >= 1000):"
    getent passwd | awk -F: '$3 >= 1000 && $3 < 65534 {print $1}'
    echo ""

    echo "Grups de l'usuari actual:"
    id -nG "$(whoami)"
    echo ""

    echo "Membres del grup sudo:"
    getent group sudo | awk -F: '{print $4}'
    echo ""
} | tee "$INFORME"
```
I aquí el resultat en la terminal:

![ra3-a1-bloc3-301-projecte10-2](./img/ra3-a1-bloc3-301-projecte10-2.png)


## Tasca 2. Auditoria de permisos i detecció de riscos

**Situació professional**

Un administrador ha detectat que alguns fitxers del servidor podrien tenir permisos inadequats.

**Preparació**

```text
Creeu aquesta estructura:
documents/
├── public/
│   ├── document1.txt
│   └── document2.txt
├── privats/
│   ├── usuaris.txt
│   └── dades.txt
└── scripts/
    └── manteniment.sh

Afegiu contingut als fitxers.
Modifiqueu els permisos d'alguns fitxers per crear situacions diferents:

chmod 644 documents/public/document1.txt
chmod 600 documents/privats/usuaris.txt
chmod 777 documents/public/document2.txt
chmod 755 documents/scripts/manteniment.sh
```

**Objectiu**

Crear un script que analitzi els permisos d'un directori i detecti possibles riscos. El script **02_auditoria_permisos.sh** haurà de:
1. Demanar un directori per analitzar.
2. Comprovar que el directori existeix.
3. Analitzar tots els fitxers i subdirectoris.
4. Mostrar els permisos de cada element.
5. Detectar fitxers amb permisos d'escriptura per a tothom.
6. Detectar fitxers executables.
7. Comptabilitzar quants elements s'han analitzat.
8. Generar un informe anomenat informe_permisos.txt.

**Comandes que pudeu investigar**
- find
- ls -l
- stat
- wc

**Prompt**

Podeu utilitzar el prompt següent:

"Genera un script Bash que analitzi recursivament els permisos d'un directori. Ha de detectar els fitxers que permeten escriure a qualsevol usuari, identificar els executables i comptabilitzar els elements analitzats. Ha de generar un informe. Inclou comprovacions d'errors i explica el funcionament. Fes-lo senzill i explica'm què fa cada comanda."

### Resolució
L'script que s'ha creat amb IA i que s'ha retocat manualment és:

```bash

```
I aquí el resultat en la terminal:

![ra3-a1-bloc3-302-projecte10-2](./img/ra3-a1-bloc3-302-projecte10-2.png)

![ra3-a1-bloc3-303-projecte10-2](./img/ra3-a1-bloc3-303-projecte10-2.png)

![ra3-a1-bloc3-304-projecte10-2](./img/ra3-a1-bloc3-304-projecte10-2.png)

## Tasca 3. Monitorització de serveis i processos

**Situació professional**

L'empresa necessita comprovar que els serveis principals del servidor funcionen correctament.

**Objectiu**

Crear un script que comprovi l'estat dels serveis i identifiqui processos amb un consum elevat de recursos. El script **03_monitoritzacio.sh** haurà de:
1. Mostrar l'estat dels serveis següents:
  - cron
  - ssh
  - NetworkManager
2. Indicar si cada servei està actiu, aturat o no instal·lat.
3. Mostrar els cinc processos que més CPU consumeixen.
4. Mostrar el percentatge de memòria RAM utilitzada.
5. Mostrar l'espai disponible a la partició principal.
6. Mostrar un resum final amb els resultats de la comprovació.
7. El programa haurà de mostrar avisos quan (els valors dels percentatges hauran de ser variables que es puguin modificar fàcilment):
  - La memòria RAM utilitzada superi el 80%.
  - L'ocupació del disc principal superi el 80%.
  - Un dels serveis comprovats no estigui actiu.

**Comandes que pudeu investigar**
- systemctl
- ps
- free
- df
- awk

**Prompt**

Podeu utilitzar el prompt següent:

"Crea un script Bash per a Ubuntu que comprovi l'estat de tres serveis mitjançant systemctl, mostri els cinc processos amb més consum de CPU i consulti l'ús de RAM i disc. Ha de mostrar avisos si la RAM o el disc superen el 80% o si algun servei no està actiu. Utilitza variables per als llindars i explica el codi. Fes-lo senzill i explica'm què fa cada comanda."

### Resolució
L'escript que s'ha creat amb IA i que s'ha retocat manualment és:

```bash
#!/bin/bash

# Variables de llindar (fàcils de modificar)
LLINDAR_RAM=80
LLINDAR_DISC=80

# Llista de serveis a comprovar
SERVEIS=("cron" "ssh" "NetworkManager")

# Comptadors i llista d'avisos per al resum final
SERVEIS_ACTIUS=0
SERVEIS_PROBLEMA=0
AVISOS=()

echo ""
echo "=== Monitorització del sistema ==="
echo ""

# 1 i 2. Estat dels serveis
echo "--- Estat dels serveis ---"
for servei in "${SERVEIS[@]}"; do
    # Comprovem si el servei existeix / està instal·lat
    if ! systemctl status "$servei" --no-pager >/dev/null 2>&1; then
        # Codi 4 a systemctl indica que la unitat no existeix (no instal·lat)
        estat_exit=$?
        if [ "$estat_exit" -eq 4 ] || ! systemctl list-unit-files "${servei}.service" >/dev/null 2>&1; then
            echo "$servei: no instal·lat"
            SERVEIS_PROBLEMA=$((SERVEIS_PROBLEMA + 1))
            AVISOS+=("El servei $servei no està instal·lat.")
            continue
        fi
    fi

    if systemctl is-active --quiet "$servei"; then
        echo "$servei: actiu"
        SERVEIS_ACTIUS=$((SERVEIS_ACTIUS + 1))
    else
        echo "$servei: aturat"
        SERVEIS_PROBLEMA=$((SERVEIS_PROBLEMA + 1))
        AVISOS+=("El servei $servei no està actiu (aturat).")
    fi
done
echo ""

# 3. Cinc processos amb més consum de CPU
echo "--- Top 5 processos per consum de CPU ---"
ps -eo pid,comm,%cpu --sort=-%cpu | head -n 6
echo ""

# 4. Percentatge de memòria RAM utilitzada
# Calculem (Memòria usada / Memòria total) * 100
RAM_USADA_PCT=$(free | awk '/^Mem:/ {printf "%.0f", ($3/$2)*100}')
echo "--- Memòria RAM ---"
echo "RAM utilitzada: ${RAM_USADA_PCT}% (llindar: ${LLINDAR_RAM}%)"
if [ "$RAM_USADA_PCT" -gt "$LLINDAR_RAM" ]; then
    echo "AVÍS: La memòria RAM utilitzada (${RAM_USADA_PCT}%) supera el ${LLINDAR_RAM}%."
    AVISOS+=("Memòria RAM al ${RAM_USADA_PCT}% (supera el ${LLINDAR_RAM}%).")
fi
echo ""

# 5. Espai disponible i ocupació de la partició principal (/)
DISC_LLIURE=$(df -h / | awk 'NR==2 {print $4}')
DISC_USAT_PCT=$(df / | awk 'NR==2 {gsub("%",""); print $5}')
echo "--- Disc principal (/) ---"
echo "Espai disponible: $DISC_LLIURE"
echo "Ocupació del disc principal: ${DISC_USAT_PCT}% (llindar: ${LLINDAR_DISC}%)"
if [ "$DISC_USAT_PCT" -gt "$LLINDAR_DISC" ]; then
    echo "AVÍS: L'ocupació del disc principal (${DISC_USAT_PCT}%) supera el ${LLINDAR_DISC}%."
    AVISOS+=("Disc principal al ${DISC_USAT_PCT}% (supera el ${LLINDAR_DISC}%).")
fi
echo ""

# 6. Resum final
echo "=== Resum final ==="
echo "Serveis actius: $SERVEIS_ACTIUS / ${#SERVEIS[@]}"
echo "Serveis no actius o no instal·lats: $SERVEIS_PROBLEMA"
echo "RAM utilitzada: ${RAM_USADA_PCT}%"
echo "Espai lliure a /: $DISC_LLIURE (ocupació: ${DISC_USAT_PCT}%)"

if [ "${#AVISOS[@]}" -eq 0 ]; then
    echo "Estat general: OK (cap avís actiu)."
else
    echo "Avisos detectats:"
    for avis in "${AVISOS[@]}"; do
        echo "  - $avis"
    done
fi
echo ""
```
I aquí el resultat en la terminal:

![ra3-a1-bloc3-305-projecte10-2](./img/ra3-a1-bloc3-305-projecte10-2.png)

![ra3-a1-bloc3-306-projecte10-2](./img/ra3-a1-bloc3-306-projecte10-2.png)

## Tasca 4. Anàlisi dels registres del sistema

**Situació professional**

L'administrador vol detectar possibles problemes d'autenticació i errors del sistema.

**Objectiu**

Crear un script que analitzi els registres i generi un resum. El script **04_analisi_logs.sh** haurà de:
1. Consultar els registres del sistema de les últimes 24 hores.
2. Mostrar els últims 20 missatges d'error o advertència.
3. Buscar missatges relacionats amb intents d'autenticació fallits.
4. Comptabilitzar els resultats trobats.
5. Mostrar un resum amb el nombre d'errors, advertències i intents d'autenticació fallits.
6. Guardar els resultats en informe_logs.txt.

**Comandes que pudeu investigar**
- journalctl
- grep
- tail
- wc

**Prompt**

Podeu utilitzar el prompt següent:

"Genera un script Bash que demani el nom d'un directori, comprovi que existeix i, si existeix, creï una còpia comprimida tar.gz amb la data actual al nom. La còpia s'ha de guardar dins d'un directori backups. Si el directori no existeix, ha de mostrar un error. Explica'm les instruccions principals."

### Resolució
L'escript que s'ha creat amb IA i que s'ha retocat manualment és:

```bash
#!/bin/bash

INFORME="informe_logs.txt"

# Obtenim els registres de les últimes 24 hores en un fitxer temporal
LOGS_TEMP=$(mktemp)
trap 'rm -f "$LOGS_TEMP"' EXIT

if ! journalctl --since "24 hours ago" --no-pager > "$LOGS_TEMP" 2>/dev/null; then
    echo "Avís: No s'ha pogut llegir el diari del sistema (prova d'executar amb sudo o revisa permisos)."
fi

# 1. Errors (prioritats 0..3: emerg, alert, crit, err) i advertències (prioritat 4: warning)
ERRORS_I_AVISOS=$(journalctl --since "24 hours ago" -p 0..4 --no-pager 2>/dev/null | tail -n 20)
NUM_ERRORS=$(journalctl --since "24 hours ago" -p 0..3 --no-pager 2>/dev/null | wc -l)
NUM_AVISOS=$(journalctl --since "24 hours ago" -p 4 --no-pager 2>/dev/null | wc -l)

# Si journalctl -p no retorna res per permisos, fem una cerca alternativa sobre el text capturat
if [ -z "$ERRORS_I_AVISOS" ] && [ -s "$LOGS_TEMP" ]; then
    ERRORS_I_AVISOS=$(grep -iE "error|err|warn|warning|crit|alert|emerg" "$LOGS_TEMP" | tail -n 20)
    NUM_ERRORS=$(grep -iE "error|err|crit|alert|emerg" "$LOGS_TEMP" | wc -l)
    NUM_AVISOS=$(grep -iE "warn|warning" "$LOGS_TEMP" | wc -l)
fi

# 2. Intents d'autenticació fallits
AUT_FALLITS=$(grep -iE "failed password|authentication failure|invalid user|pam_unix.*auth.*failure|failed publickey" "$LOGS_TEMP" 2>/dev/null)
if [ -n "$AUT_FALLITS" ]; then
    NUM_AUT_FALLITS=$(printf "%s\n" "$AUT_FALLITS" | wc -l)
else
    NUM_AUT_FALLITS=0
fi

# 3. Generem l'informe per pantalla i a informe_logs.txt
{
    echo ""
    echo "Auditoria de registres del sistema (últimes 24 hores)"
    echo ""

    echo "Últims 20 errors o advertències:"
    if [ -n "$ERRORS_I_AVISOS" ]; then
        printf "%s\n" "$ERRORS_I_AVISOS"
    else
        echo "No s'han trobat errors ni advertències en les últimes 24 hores."
    fi
    echo ""

    echo "Intents d'autenticació fallits:"
    if [ -n "$AUT_FALLITS" ]; then
        printf "%s\n" "$AUT_FALLITS"
    else
        echo "No s'han trobat intents d'autenticació fallits en les últimes 24 hores."
    fi
    echo ""

    echo "Resum de resultats:"
    echo "Errors: $NUM_ERRORS"
    echo "Advertències: $NUM_AVISOS"
    echo "Intents d'autenticació fallits: $NUM_AUT_FALLITS"
    echo ""
} | tee "$INFORME"

echo "Informe desat a: $INFORME"
echo ""
```
I aquí el resultat en la terminal:

![ra3-a1-bloc3-307-projecte10-2](./img/ra3-a1-bloc3-307-projecte10-2.png)

![ra3-a1-bloc3-308-projecte10-2](./img/ra3-a1-bloc3-308-projecte10-2.png)

## Tasca 5. Integració: panell d'administració

**Situació professional**

L'administrador no vol executar quatre scripts diferents. Necessita una única eina que permeti accedir a totes les funcionalitats.

**Objectiu**

Crear un menú principal que integri les quatre eines desenvolupades. El script **05_toolkit.sh** haurà de mostrar el menú següent:

```text
========================================
       LINUX SERVER ADMIN TOOLKIT
========================================

1. Auditoria d'usuaris
2. Auditoria de permisos
3. Monitorització de serveis
4. Anàlisi de registres
5. Executar auditoria completa
6. Consultar informes generats
7. Sortir

Selecciona una opció:
```

La seva funcionalitat ha de tenir present:
- Les opcions 1 a 4 executaran els scripts corresponents.
- L'opció 5 executarà totes les auditories consecutivament.
- L'opció 6 mostrarà els informes disponibles.
- L'opció 7 finalitzarà el programa.
- El menú haurà de tornar a aparèixer després de cada operació.
- Abans d'executar una auditoria completa, el programa haurà de mostrar un missatge de confirmació.


**Comandes que pudeu investigar**


**Prompt**

Podeu utilitzar el prompt següent:

"Crea un script Bash que integri quatre scripts d'administració en un menú interactiu. Ha de permetre executar cada script individualment, executar-los tots consecutivament, consultar els informes generats i sortir. Utilitza un bucle i condicionals. Abans de l'auditoria completa, demana confirmació a l'usuari. Explica'm les instruccions principals."

### Resolució
L'escript que s'ha creat amb IA i que s'ha retocat manualment és:

```bash
#!/bin/bash

SCRIPT_USUARIS="./01_auditoria_usuaris.sh"
SCRIPT_PERMISOS="./05_auditoria_permisos.sh"
SCRIPT_SERVEIS="./03_monitoritzacio.sh"
SCRIPT_LOGS="./analitza_logs.sh"

INFormes=("informe_usuaris.txt" "informe_permisos.txt" "informe_logs.txt")

executar_script() {
    local ruta_script="$1"
    if [ -f "$ruta_script" ]; then
        if [ ! -x "$ruta_script" ]; then
            chmod +x "$ruta_script"
        fi
        bash "$ruta_script"
    else
        echo "Error: No s'ha trobat l'script '$ruta_script' al directori actual."
        echo ""
    fi
}

mostrar_informes() {
    echo ""
    echo "=== Informes generats disponibles ==="
    local trobats=0
    for fitxer in "${INFormes[@]}"; do
        if [ -f "$fitxer" ]; then
            trobats=$((trobats + 1))
            echo ""
            echo "--- Contingut de $fitxer ---"
            cat "$fitxer"
        fi
    done

    # També comprovem si existeix informe_discos.txt d'exercicis anteriors
    if [ -f "informe_discos.txt" ]; then
        trobats=$((trobats + 1))
        echo ""
        echo "--- Contingut de informe_discos.txt ---"
        cat "informe_discos.txt"
    fi

    if [ "$trobats" -eq 0 ]; then
        echo "Encara no s'ha generat cap informe."
    fi
    echo ""
}

while true; do
    echo "========================================"
    echo "       LINUX SERVER ADMIN TOOLKIT"
    echo "========================================"
    echo "1. Auditoria d'usuaris"
    echo "2. Auditoria de permisos"
    echo "3. Monitorització de serveis"
    echo "4. Anàlisi de registres"
    echo "5. Executar auditoria completa"
    echo "6. Consultar informes generats"
    echo "7. Sortir"
    echo ""
    read -p "Selecciona una opció: " opcio
    echo ""

    if [ "$opcio" = "1" ]; then
        executar_script "$SCRIPT_USUARIS"
    elif [ "$opcio" = "2" ]; then
        executar_script "$SCRIPT_PERMISOS"
    elif [ "$opcio" = "3" ]; then
        executar_script "$SCRIPT_SERVEIS"
    elif [ "$opcio" = "4" ]; then
        executar_script "$SCRIPT_LOGS"
    elif [ "$opcio" = "5" ]; then
        read -p "Segur que vols executar l'auditoria completa? (s/n): " confirmacio
        if [ "$confirmacio" = "s" ] || [ "$confirmacio" = "S" ]; then
            echo ""
            echo "Iniciant auditoria completa..."
            echo ""
            executar_script "$SCRIPT_USUARIS"
            executar_script "$SCRIPT_PERMISOS"
            executar_script "$SCRIPT_SERVEIS"
            executar_script "$SCRIPT_LOGS"
            echo "Auditoria completa finalitzada."
            echo ""
        else
            echo "Auditoria completa cancel·lada."
            echo ""
        fi
    elif [ "$opcio" = "6" ]; then
        mostrar_informes
    elif [ "$opcio" = "7" ]; then
        echo "Sortint de Linux Server Admin Toolkit..."
        echo ""
        break
    else
        echo "Opció no vàlida. Introdueix un número del 1 al 7."
        echo ""
    fi
done
```
I aquí el resultat en la terminal:

![ra3-a1-bloc3-309-projecte10-2](./img/ra3-a1-bloc3-309-projecte10-2.png)




