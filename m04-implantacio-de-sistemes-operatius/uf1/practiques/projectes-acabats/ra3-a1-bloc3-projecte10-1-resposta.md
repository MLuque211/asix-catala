# Projecte 10.2 - Linux admin toolkit

**Introducció**

Un administrador de sistemes Linux realitza habitualment tasques com consultar informació del servidor, comprovar l'espai disponible, monitoritzar processos i gestionar fitxers. Moltes d'aquestes tasques es poden automatitzar mitjançant petits scripts.

En aquesta activitat creareu una petita caixa d'eines anomenada Linux Admin Toolkit, formada per diversos scripts que permetran automatitzar tasques habituals d'administració. No cal tenir coneixements previs de programació. Utilitzareu la intel·ligència artificial (IA) per generar i comprendre els scripts, però haureu de ser capaços d'explicar-ne el funcionament i comprovar que funcionen correctament.

**Objectiu**

- Conèixer la utilitat dels scripts Shell en Linux.
- Crear i executar fitxers .sh.
- Utilitzar comandes Linux per obtenir informació del sistema.
- Introduir variables i condicionals.
- Crear menús senzills.
- Automatitzar tasques habituals.
- Utilitzar la IA per generar i entendre scripts.

**Requeriments**

- VirtualBox
- 1 MV Ubuntu 26.04.1
- Editor de text (nano)
- Accès a IA

**Organització del projecte**

- Creeu un directori anomenat linux-admin-toolkit.
- mkdir linux-admin-toolkit
- cd linux-admin-toolkit
- Dins d'aquest directori guardareu els scripts i els informes generats.


## Tasca 1. Inventari del sistema

**Situació professional**

Un administrador necessita conèixer ràpidament les característiques d'un servidor Linux.

**Objectiu**

Crear un script que mostri informació bàsica del sistema. El script **01_inventari.sh** haurà de mostrar:
1. Nom de l'equip.
2. Distribució i versió de Linux.
3. Versió del kernel.
4. Data i hora actual.
5. Temps que porta encès el sistema.
La informació haurà d'estar organitzada i identificada amb títols.

**Prompt**

Podeu utilitzar el prompt següent:

"Genera un script Bash per a UbuntuG que mostri el nom de l'equip, la distribució i versió de Linux, la versió del kernel, la data actual i el temps que porta encès el sistema. Fes-lo senzill i explica'm què fa cada comanda."

### Resolució
L'escript que s'ha creat amb IA i que s'ha retocat manualment és:

```bash
#!/bin/bash

echo ""
echo "Informació del sistema"

echo "Nom de l'equip:"
echo "$(hostname)"
echo ""

echo "Distribució i versió:"
echo "$(lsb_release -ds)"
echo ""

echo "Versió del kernel:"
echo "$(uname -r)"
echo ""

echo "Data actual:"
echo "$(date)"
echo ""

echo "Temps encès:"
echo "$(uptime -p)"
echo ""
```
I aquí el resultat en la terminal:

![ra3-a1-bloc3-295-projecte10-1](./img/ra3-a1-bloc3-295-projecte10-1.png)


## Tasca 2. Auditoria de discos 

**Situació professional**

Un servidor pot tenir problemes si es queda sense espai disponible al disc.

**Objectiu**

Crear un script que consulti l'espai ocupat dels discos i generi un informe. El script 02_discos.sh haurà de:
1. Mostrar les particions i l'espai disponible.
2. Mostrar el percentatge d'ocupació.
3. Guardar la informació en un fitxer anomenat informe_discos.txt.
4. Mostrar un avís si alguna partició supera el 80% d'ocupació.

**Comandes que pudeu investigar**
- df -h
- grep
- sort

**Prompt**

Podeu utilitzar el prompt següent:

"Genera un script Bash per consultar l'espai ocupat dels discos d'Ubuntu. Ha de mostrar les particions, el percentatge d'ocupació i guardar el resultat en un fitxer informe_discos.txt. També ha de mostrar un avís si alguna partició supera el 80% d'ocupació. Explica'm el funcionament del codi."

### Resolució
L'escript que s'ha creat amb IA i que s'ha retocat manualment és:

```bash
#!/bin/bash

INFORME="informe_discos.txt"

echo ""
echo "Estat dels discos i particions"
echo ""

# Obtenim particions reals (/dev/), ordenem per % d'ocupació de major a menor i desem el resultat al fitxer informe_discos.txt
df -h | grep "^/dev/" | sort -k5 -hr > "$INFORME"

# Mostrem el contingut de l'informe per pantalla
cat "$INFORME"
echo ""

# Revisem cada línia per detectar si l'ocupació supera el 80%
while read -r _ _ _ _ us punt_muntatge; do
    percentatge=${us%\%}
    if [ "$percentatge" -gt 80 ]; then
        echo "AVÍS: La partició $punt_muntatge supera el 80% d'ocupació ($us)."
    fi
done < "$INFORME"

echo ""
echo "Informe desat a: $INFORME"
echo ""
```
I aquí el resultat en la terminal:

![ra3-a1-bloc3-296-projecte10-1](./img/ra3-a1-bloc3-296-projecte10-1.png)


## Tasca 3. Menú de monitorització

**Situació professional**

Un administrador necessita consultar ràpidament diferents aspectes del servidor sense haver de recordar totes les comandes.

**Objectiu**

Crear un menú interactiu per executar diferents eines de monitorització. El script 03_monitoritzacio.sh haurà de mostrar el menú següent:

```text
==================================
      MONITORITZACIO LINUX
==================================

1. Consultar processos actius
2. Consultar memoria RAM
3. Consultar carrega del sistema
4. Consultar espai dels discos
5. Sortir

Selecciona una opcio:
```

Cada opció haurà d'executar una comanda:

| Opció	| Comanda |
| :---: | :---: |
| 1	| ps aux |
| 2	| free -h |
| 3	| uptime |
| 4	| df -h |
| 5	| Sortir |

El menú haurà de tornar a aparèixer després de cada consulta fins que se seleccioni l'opció de sortir.

**Comandes que pudeu investigar**
- df -h
- grep
- sort

**Prompt**

Podeu utilitzar el prompt següent:

"Genera un script Bash per consultar l'espai ocupat dels discos d'Ubuntu. Ha de mostrar les particions, el percentatge d'ocupació i guardar el resultat en un fitxer informe_discos.txt. També ha de mostrar un avís si alguna partició supera el 80% d'ocupació. Explica'm el funcionament del codi."

### Resolució
L'escript que s'ha creat amb IA i que s'ha retocat manualment perquè apareguin només les primeres línies per no ocupar tota la pantalla és:

```bash
#!/bin/bash

echo ""
while true; do
    echo "=================================="
    echo "      MONITORITZACIO LINUX"
    echo "=================================="
    echo ""
    echo "1. Consultar processos actius"
    echo "2. Consultar memoria RAM"
    echo "3. Consultar carrega del sistema"
    echo "4. Consultar espai dels discos"
    echo "5. Sortir"
    echo ""
    read -p "Selecciona una opcio: " opcio
    echo ""

    case "$opcio" in
        1)
            ps aux | head -n 6
            ;;
        2)
            free -h | head -n 5
            ;;
        3)
            uptime | head -n 5
            ;;
        4)
            df -h | head -n 6
            ;;
        5)
            echo "Sortint del programa..."
            break
            ;;
        *)
            echo "Opcio no valida. Torna-ho a provar."
            ;;
    esac

    echo ""
done
```
I aquí el resultat en la terminal:

![ra3-a1-bloc3-297-projecte10-1](./img/ra3-a1-bloc3-297-projecte10-1.png)

![ra3-a1-bloc3-298-projecte10-1](./img/ra3-a1-bloc3-298-projecte10-1.png)

![ra3-a1-bloc3-299-projecte10-1](./img/ra3-a1-bloc3-299-projecte10-1.png)

## Tasca 4. Còpies de seguretat 

**Situació professional**

Un administrador necessita fer còpies de seguretat dels directoris importants del servidor.

**Objectiu**

Crear un script que generi una còpia de seguretat comprimida. El script 04_backup.sh haurà de:
1. Demanar el nom del directori que es vol copiar.
2. Comprovar que el directori existeix.
3. Si no existeix, mostrar un missatge d'error.
4. Si existeix, crear una còpia comprimida .tar.gz.
5. Incorporar la data actual al nom de la còpia.
6. Guardar la còpia dins d'un directori anomenat backups.

**Prompt**

Podeu utilitzar el prompt següent:

"Genera un script Bash que demani el nom d'un directori, comprovi que existeix i, si existeix, creï una còpia comprimida tar.gz amb la data actual al nom. La còpia s'ha de guardar dins d'un directori backups. Si el directori no existeix, ha de mostrar un error. Explica'm les instruccions principals."

### Resolució
L'escript que s'ha creat amb IA i que s'ha retocat manualment és:

```bash
#!/bin/bash

echo ""
read -p "Introdueix el nom del directori a copiar: " directori
echo ""

# Comprovem si existeix i és un directori
if [ ! -d "$directori" ]; then
    echo "Error: El directori '$directori' no existeix o no és un directori."
    echo ""
    exit 1
fi

# Creem el directori backups si encara no existeix
mkdir -p backups

# Obtenim el nom base (sense barra final si n'hi ha) i la data actual
nom_base=$(basename "$directori")
data=$(date +%Y-%m-%d)
fitxer_sortida="backups/${nom_base}_${data}.tar.gz"

# Creem la còpia comprimida
tar -czf "$fitxer_sortida" "$directori"

echo "Còpia creada correctament a: $fitxer_sortida"
echo ""
```
I aquí el resultat en la terminal:

![ra3-a1-bloc3-300-projecte10-1](./img/ra3-a1-bloc3-300-projecte10-1.png)







