# Projecte 10.4 - Shell script complementària

**Objectiu**

L’objectiu principal és practicar programació Shell Script a Linux amb exercicis d’entrada i sortida, fitxers, directoris i eines bàsiques del sistema.

**Requeriments**
- VirtualBox
- 1 MV Ubuntu 26.04.1

## Scripts
S'han de fer els següents exercicis amb el format "1.sh, 2.sh, 3.sh,..." i les captures de pantalla pertinents conforme es demostra la seva execució.

### 1. Script que llegeixi 4 valors i n’imprimeixi el valor màxim i mínim.
Després de les proves inicials, el resultat ha estat el següent:

```bash
#!/bin/bash

echo ""
echo "Llegirem quatre valors i mostrarem el màxim i el mínim."
echo ""

read -p "Introdueix el primer valor: " num1
echo ""

read -p "Introdueix el segon valor: " num2
echo ""

read -p "Introdueix el tercer valor: " num3
echo ""

read -p "Introdueix el quart valor: " num4
echo ""

num_max="$num1"
num_min="$num1"

for n in "$num2" "$num3" "$num4"
do
  if [ "$n" -gt "$num_max" ]; then
    num_max="$n"
  fi
  if [ "$n" -lt "$num_min" ]; then
    num_min="$n"
  fi
done

echo "Resultat:"
echo ""
echo "El valor màxim és: $num_max"
echo "El valor mínim és: $num_min"
echo ""
```

I aquí el resultat en la terminal:

![ra3-a1-bloc3-327-projecte10-4](./img/ra3-a1-bloc3-327-projecte10-4.png)

### 2. Script que rebi per paràmetre un sol número i mostri si és positiu, negatiu o zero.
Després de les proves inicials, el resultat ha estat el següent:

```bash
#!/bin/bash

echo ""
echo "Comprovarem si el número passat per paràmetre és positiu, negatiu o zero."
echo ""

if [ $# -ne 1 ]; then
  echo "Error: has d'indicar exactament un paràmetre: <numero>"
  echo ""
  exit 1
fi

num="$1"

if ! [[ "$num" =~ ^-?[0-9]+$ ]]; then
  echo "Error: el paràmetre '$num' no és un número enter vàlid."
  echo ""
  exit 1
fi

echo "Analitzant el número $num..."
echo ""

if [ "$num" -gt 0 ]; then
  echo "El número $num és positiu."
elif [ "$num" -lt 0 ]; then
  echo "El número $num és negatiu."
else
  echo "El número és zero."
fi
echo ""
```

I aquí el resultat en la terminal:

![ra3-a1-bloc3-328-projecte10-4](./img/ra3-a1-bloc3-328-projecte10-4.png)

### 3. Script que demani un directori i mostri el nombre total de fitxers i el nombre total de subdirectoris que conté.
Després de les proves inicials, el resultat ha estat el següent:

```bash
#!/bin/bash

echo "Comptarem el nombre de fitxers i de subdirectoris d'un directori."
echo ""

read -p "Introdueix la ruta del directori: " user_dir
echo ""

if [ ! -d "$user_dir" ]; then
  echo "Error: el directori '$user_dir' no existeix."
  echo ""
  exit 1
fi

num_fitxers=$(find "$user_dir" -maxdepth 1 -type f | wc -l)
num_directoris=$(find "$user_dir" -mindepth 1 -maxdepth 1 -type d | wc -l)

echo "Resultats:"
echo ""
echo "Nombre total de fitxers: $num_fitxers"
echo "Nombre total de subdirectoris: $num_directoris"
echo ""
```

I aquí el resultat en la terminal:
![ra3-a1-bloc3-329-projecte10-4](./img/ra3-a1-bloc3-329-projecte10-4.png)

### 4. Script que comprovi si un arxiu existeix.
S'ha de validar:
- Si existeix, mostra la seva mida en bytes; si no, crea un arxiu buit amb aquell nom.

Després de les proves inicials, el resultat ha estat el següent:

```bash
#!/bin/bash

echo "Comprovarem si l'arxiu existeix per mostrar-ne la mida o crear-lo buit."
echo ""

read -p "Introdueix la ruta o el nom l'arxiu: " user_arxiu
echo ""

if [ -e "$user_arxiu" ]; then
  mida_bytes=$(stat -c%s "$user_arxiu")
  echo "L'arxiu '$user_arxiu' existeix."
  echo "La seva mida és de $mida_bytes bytes."
else
  echo "L'arxiu '$user_arxiu' no existeix. Creant arxiu buit..."
  touch "$user_arxiu"
  echo "L'arxiu '$user_arxiu' s'ha creat correctament."
fi
echo ""
```

I aquí el resultat en la terminal:
![ra3-a1-bloc3-330-projecte10-4](./img/ra3-a1-bloc3-330-projecte10-4.png)

### 5. Script que llegeixi el contingut del directori /var/log i el guardi en un fitxer dins /home/user/logs_<data>.txt.
Després de les proves inicials, el resultat ha estat el següent:

```bash
#!/bin/bash

echo ""
echo "Llegirem el contingut de /var/log i el guardarem en un fitxer amb la data actual."
echo ""

data_avui=$(date +%Y-%m-%d)
fitxer_sortida="/home/miquel/RA3-Complementaria/${data_avui}.txt"

echo "Resultat:"
echo ""

ls -la /var/log > "$fitxer_sortida"

echo "El contingut de /var/log s'ha guardat a: $fitxer_sortida"
echo ""
```

I aquí el resultat en la terminal:
![ra3-a1-bloc3-331-projecte10-4](./img/ra3-a1-bloc3-331-projecte10-4.png)

### 6. Script que mostri només els noms dels usuaris humans (UID ≥ 1000) del sistema.
Després de les proves inicials, el resultat ha estat el següent:

```bash
#!/bin/bash

echo "Mostrarem els noms dels usuaris humans (UID >= 1000) del sistema."
echo ""

echo "Resultats:"
echo ""

awk -F: '$3 >= 1000 && $3 < 65534 { print $1 }' /etc/passwd

echo ""
```

![ra3-a1-bloc3-332-projecte10-4](./img/ra3-a1-bloc3-332-projecte10-4.png)

### 7. Script que mostri tots els processos que pertanyen a l’usuari actual.
Després de les proves inicials, el resultat ha estat el següent:

```bash
#!/bin/bash

echo "Mostrarem tots els processos de l'usuari actual: $USER"
echo ""

echo "Resultat:"
echo ""

ps -u "$USER" -f

echo ""
```

I aquí el resultat en la terminal:
![ra3-a1-bloc3-333-projecte10-4](./img/ra3-a1-bloc3-333-projecte10-4.png)

### 8. Script que llisti tots els dispositius muntats i indiqui l’espai lliure de cadascun.
Després de les proves inicials, el resultat ha estat el següent:

```bash
#!/bin/bash

echo "Llistarem els dispositius muntats i el seu espai lliure."
echo ""

echo "Resultat:"
echo ""

df -hT

echo ""
```

I aquí el resultat en la terminal:
![ra3-a1-bloc3-334-projecte10-4](./img/ra3-a1-bloc3-334-projecte10-4.png)

### 9. Script que mostri un menú amb opcions.
S'ha de validar (Segons el número seleccionat, mostrar la informació):
1. data actual
2. ús de disc
3. memòria RAM
4. sortir

Després de les proves inicials, el resultat ha estat el següent:

```bash
#!/bin/bash

echo "Menú d'informació del sistema:"
echo ""
echo "0. Sortir"
echo "1. Data actual"
echo "2. Ús de disc"
echo "3. Memòria RAM"
echo ""

read -p "Tria una opció [0-3]: " opcio
echo ""

case "$opcio" in
0)
  echo "Sortint de l'script..."
  ;;
1)
  echo "Data actual:"
  echo ""
  date
  ;;
2)
  echo "Ús de disc:"
  echo ""
  df -h
  ;;
3)
  echo "Memòria RAM:"
  echo ""
  free -h
  ;;
*)
  echo "Error: opció no vàlida. Tria un número entre 1 i 4."
  ;;
esac
echo ""
```

I aquí el resultat en la terminal:
![ra3-a1-bloc3-335-projecte10-4](./img/ra3-a1-bloc3-335-projecte10-4.png)

### 10. Script que demani dos valors i implementi funcions per elevar al quadrat, elevar al cub i calcular l’arrel quadrada del primer valor.
Després de les proves inicials, el resultat ha estat el següent:

```bash
#!/bin/bash

echo "Llegirem dos valors i calcularem operacions aritmètiques."
echo ""

read -p "Introdueix el primer valor: " num1
echo ""

read -p "Introdueix el segon valor: " num2
echo ""

quadrat() {
  local base="$1"
  local res=$((base * base))
  echo "El quadrat de $base és: $res"
}

cub() {
  local base="$1"
  local res=$((base * base * base))
  echo "El cub de $base és: $res"
}

arrel_quadrada() {
  local base="$1"
  if [ "$base" -lt 0 ]; then
    echo "No es pot calcular l'arrel quadrada real d'un número negatiu ($base)."
  else
    local res
    res=$(echo "scale=2; sqrt($base)" | bc -l)
    echo "L'arrel quadrada del primer valor ($base) és: $res"
  fi
}

echo "Resultats:"
echo ""

quadrat "$num1"
quadrat "$num2"
cub "$num1"
cub "$num2"
arrel_quadrada "$num1"
echo ""
```

I aquí el resultat en la terminal:
![ra3-a1-bloc3-336-projecte10-4](./img/ra3-a1-bloc3-336-projecte10-4.png)

### 11. Script que demani una cadena de text i digui quants caràcters i quantes paraules té.
Després de les proves inicials, el resultat ha estat el següent: la "-n" llegeix només un caràcter. 

```bash
#!/bin/bash

echo "Comptarem quants caràcters i paraules té una cadena de text."
echo ""

read -p "Introdueix una cadena de text: " text
echo ""

num_caracters=${#text}
num_paraules=$(printf "%s" "$text" | wc -w)

echo "Resultats:"
echo ""
echo "Nombre de caràcters: $num_caracters"
echo "Nombre de paraules: $num_paraules"
echo ""
```

I aquí el resultat en la terminal:
![ra3-a1-bloc3-337-projecte10-4](./img/ra3-a1-bloc3-337-projecte10-4.png)

### 12. Script que demani un número i escrigui si és primer o no.
Després de les proves inicials, el resultat ha estat el següent:

```bash
#!/bin/bash

echo "Comprovarem si el nombre introduit és primer o no."
echo ""

read -p "Introdueix un número enter: " num
echo ""

if ! [[ "$num" =~ ^[0-9]+$ ]]; then
  echo "Error: has d'introduir un número enter positiu."
  echo ""
  exit 1
fi

if [ "$num" -le 1 ]; then
  echo "El número $num NO és primer."
  echo ""
  exit 0
fi

es_primer=1
limit=$(echo "sqrt($num)" | bc)

for (( i=2; i<=limit; i++ ))
do
  if [ $((num % i)) -eq 0 ]; then
    es_primer=0
    break
  fi
done

echo "Resultat:"
echo ""

if [ "$es_primer" -eq 1 ]; then
  echo "El número $num és primer."
else
  echo "El número $num NO és primer."
fi
echo ""
```

I aquí el resultat en la terminal:
![ra3-a1-bloc3-338-projecte10-4](./img/ra3-a1-bloc3-338-projecte10-4.png)

### 13. Script que demani un nom de fitxer i en mostri només les últimes 10 línies.
S'ha de validar:
- Si no existeix → ERROR.

Després de les proves inicials, el resultat ha estat el següent:

```bash
#!/bin/bash

echo "Mostrarem les últimes 10 línies d'un fitxer."
echo ""

read -p "Introdueix la ruta o el nom del fitxer: " nom_fitxer
echo ""

if [ ! -f "$nom_fitxer" ]; then
  echo "ERROR: el fitxer '$nom_fitxer' no existeix."
  echo ""
  exit 1
fi

echo "Últimes 10 línies de '$nom_fitxer':"
echo ""

tail -n 10 "$nom_fitxer"
echo ""
```

I aquí el resultat en la terminal:
![ra3-a1-bloc3-339-projecte10-4](./img/ra3-a1-bloc3-339-projecte10-4.png)

### 14. Script que rebi 3 paràmetres: dia, mes i any, i comprovi si formen una data vàlida (simplificat).
Després de les proves inicials, el resultat ha estat el següent:

```bash
#!/bin/bash

echo ""
echo "Comprovarem si tres paràmetres (dia, mes, any) formen una data vàlida."
echo ""

if [ $# -ne 3 ]; then
  echo "Error: has d'indicar tres paràmetres: dia mes any"
  echo ""
  exit 1
fi

dia="$1"
mes="$2"
any="$3"

if ! [[ "$dia" =~ ^[0-9]+$ ]] || ! [[ "$mes" =~ ^[0-9]+$ ]] || ! [[ "$any" =~ ^[0-9]+$ ]]; then
  echo "Error: el dia, el mes i l'any han de ser números enters positius."
  echo ""
  exit 1
fi

if [ "$any" -lt 1 ] || [ "$mes" -lt 1 ] || [ "$mes" -gt 12 ]; then
  echo "La data $dia/$mes/$any NO és vàlida."
  echo ""
  exit 0
fi

es_traspas=0
if [ $((any % 4)) -eq 0 ] && { [ $((any % 100)) -ne 0 ] || [ $((any % 400)) -eq 0 ]; }; then
  es_traspas=1
fi

case "$mes" in
1|3|5|7|8|10|12)
  max_dies=31
  ;;
4|6|9|11)
  max_dies=30
  ;;
2)
  if [ "$es_traspas" -eq 1 ]; then
    max_dies=29
  else
    max_dies=28
  fi
  ;;
esac

if [ "$dia" -ge 1 ] && [ "$dia" -le "$max_dies" ]; then
  echo "La data $dia/$mes/$any ÉS vàlida."
else
  echo "La data $dia/$mes/$any NO és vàlida."
fi
echo ""
```

I aquí el resultat en la terminal:
![ra3-a1-bloc3-340-projecte10-4](./img/ra3-a1-bloc3-340-projecte10-4.png)

### 15. Script que demani un nom d’usuari i comprovi si existeix al sistema.
S'ha de validar:
- Si existeix → mostrar informació del seu directori HOME i la seva shell.
- Si no existeix → mostrar missatge d’error.

Després de les proves inicials, el resultat ha estat el següent:

```bash
#! /bin/bash

echo "Comprovarem si l'usuari existeix o no al sistema."
echo ""

read -p "Introdueix el nom d'usuari: " user
echo ""

linia_passwd=$(getent passwd "$user")

if [ -z "$linia_passwd" ]; then
  echo "Error: l'usuari '$user' no existeix al sistema."
  echo ""
  exit 1
fi

dir_home=$(echo "$linia_passwd" | cut -d: -f6)
shell_user=$(echo "$linia_passwd" | cut -d: -f7)


echo "Resultats:"
echo "Nom d'usuari: '$usuari':"
echo "Directori HOME: $dir_home"
echo "Shell: $shell_user"
echo ""
```

I aquí el resultat en la terminal:
![ra3-a1-bloc3-341-projecte10-4](./img/ra3-a1-bloc3-341-projecte10-4.png)