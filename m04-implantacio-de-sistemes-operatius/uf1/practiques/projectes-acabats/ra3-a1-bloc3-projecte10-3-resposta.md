# Projecte 10.3 - Shell Script

**Objectiu**

L’objectiu principal d’aquesta activitat és posar en pràctica conceptes de programació Shell Script en Linux.

**Requeriments**
- VirtualBox
- 1 MV Ubuntu 26.04.1

## Scripts
S'han de fer els següents exercicis amb el format "1.sh, 2.sh, 3.sh,..." i les captures de pantalla pertinents conforme es demostra la seva execució.

### 1. Crea un script que llegeixi per teclat tres valors i mostri la seva suma i multiplicació.

Després de les proves inicials, el resultat ha estat el següent:

```bash
#! /bin/bash

echo "Llegirem tres valors i ensenyarem la seva suma i multiplicació"
echo ""

read -p "Introdueix un primer valor: " num1
echo ""

read -p "Introdueix un segon valor: " num2
echo ""

read -p "Introduexi un tercer valor: " num3
echo ""

echo "Calculant..."
echo ""

resultat_suma=$((num1 + num2 + num3))
resultat_multiplicacio=$((num1 * num2 * num3))


echo "La suma dels números triats és: $resultat_suma"
echo "La multiplicació dels nùmeros triats és: $resultat_multiplicacio"
```

I aquí el resultat en la terminal:

![ra3-a1-bloc3-310-projecte10-3](./img/ra3-a1-bloc3-310-projecte10-3.png)

### 2. Script que rep per paràmetre dos valors i mostra la seva suma.
Després de les proves inicials, el resultat ha estat el següent:

```bash
#! /bin/bash

echo "Llegirem dos valors seguits i ensenyarem la seva suma"
echo ""

read -p "Introdueix dos valors separats per un espai: " num1 num2
echo ""

echo "Resultat:"
echo ""

resultat_suma=$((num1 + num2))

echo "La suma dels números triats és: $resultat_suma"
```

I aquí el resultat en la terminal:

![ra3-a1-bloc3-311-projecte10-3](./img/ra3-a1-bloc3-311-projecte10-3.png)

### 3. Feu un script que demani per teclat el nom d’un directori i mostri el contingut del directori amb el permisos de cada element, ordenat pel tamany d’arxiu de major a menor.
Després de les proves inicials, el resultat ha estat el següent: "-l" mostra el llistat detallat, "-h" mostra les mides més visuals i "-S" els ordena de major a menor (tot i que en el llistat resultant tots pessen el mateix).

S'ha de posar la ruta de l'arxiu o directori que vols mostrar.

```bash
#! /bin/bash

echo "Necessitem que ens indiquis el nom d'un directori per poder-te ensenyar el seu contingut: "
echo ""

read -p "Introdueix el nom: " nom_dir
echo ""

echo "Resultat:"
echo ""

ls -lhS "$nom_dir"

echo ""
```

I aquí el resultat en la terminal:
![ra3-a1-bloc3-312-projecte10-3](./img/ra3-a1-bloc3-312-projecte10-3.png)

### 4. Crea un script que demani per teclat el nom d’un directori. Si ja existeix que digui missatge DIRECTORI JA EXISTEIX i que el mostri. Si no existeix que digui DIRECTORI NO EXISTEIX i el crei de nou.
Després de les proves inicials, el resultat ha estat el següent:

```bash
#! /bin/bash

echo "Necessitem comprovar si existeix o no un directori."
echo ""

read -p "Introduexi el nom: " nom_dir
echo ""

if [ -d "$nom_dir" ]; then
  echo "El directori reclamat existeix:"
  echo""
  ls -ld "$nom_dir"
else
  echo "El directori reclamat no existeix, per tant el crearem"
  echo ""
  mkdir -p "$nom_dir"
fi

```

I aquí el resultat en la terminal:
![ra3-a1-bloc3-313-projecte10-3](./img/ra3-a1-bloc3-313-projecte10-3.png)

### 5. Crea un script que miri el contingut del directori /etc i el guardi a un arxiu a /home/user/contingutETC.
Després de les proves inicials, el resultat ha estat el següent:

```bash
#! /bin/bash

echo ""

echo "Llegirem el contingut de /etc i el guardarem dins un arxiu."
echo ""

echo "Processat:"
echo ""

ls -la /etc > /home/miquel/Escritorio/duplicat_etc

echo "El contingut s'ha guardat dins de /home/user/escritorio amb el nom de 'duplicat_etc'."
echo ""
```

I aquí el resultat en la terminal:
![ra3-a1-bloc3-314-projecte10-3](./img/ra3-a1-bloc3-314-projecte10-3.png)

### 6. Crea un script que mostri per pantalla el contingut del fitxer /etc/passwd i /etc/shadow.
Després de les proves inicials, el resultat ha estat el següent:

```bash
#! /bin/bash

echo "Llegirem el contingut de /etc/passwd i /etc/shadow (només si el nostre user té permissos de root"
echo ""

echo "Contingut de /etc/passwd"
echo ""
cat /etc/passwd
echo ""

echo "Contingut de /etc/shadow"
echo ""
cat /etc/shadow
echo ""
```

I després de més proves s'ha canviat, perquè apareguin els dos per pantalla, a:

```bash
#! /bin/bash

echo "Llegirem el contingut de /etc/passwd i /etc/shadow (només si el nostre user té permissos de root"
echo ""

echo "Contingut de /etc/passwd"
echo ""
head -n 5 /etc/passwd
echo ""

echo "Contingut de /etc/shadow"
echo ""
head -n 5 /etc/shadow
echo ""
```
I aquí el resultat en la terminal. En la primera es mostra el passwd però no el shadow. En la segona s'afegeix "sudo" davant de "./6.sh" i mostra els dos:
![ra3-a1-bloc3-315-projecte10-3](./img/ra3-a1-bloc3-315-projecte10-3.png)

![ra3-a1-bloc3-316-projecte10-3](./img/ra3-a1-bloc3-316-projecte10-3.png)

### 7. Crea un script que mostri tots els usuaris del sistema.
Després de les proves inicials, el resultat ha estat el següent: la "-d" indica que el separador dels diferents camps són els ":", i la "-f1" mostra només el primer camp de cada línia, que en aquest cas, correspon a l'usuari.

```bash
#! /bin/bash

echo "Mostrarem tots els usuaris del sistema"
echo ""

echo "Obtenint la llista d'usuaris..."
echo ""

cut -d: -f1 /etc/passwd

echo ""
echo "Llista mostrada correctament."
```

I aquí el resultat en la terminal:
![ra3-a1-bloc3-317-projecte10-3](./img/ra3-a1-bloc3-317-projecte10-3.png)

### 8. Crea un script que mostri tots els grups d’usuaris del sistema.
Després de les proves inicials, el resultat ha estat el següent: es fa servir la mateixa comanda però redireccionat a "/etc/group" en comptes de "passwd".

```bash
#! /bin/bash

echo "Mostrarem tots els grups d'usuaris del sistema"
echo ""

echo "Aquests són:"
echo ""

cut -d: -f1 /etc/group
echo ""
```

I aquí el resultat en la terminal:
![ra3-a1-bloc3-318-projecte10-3](./img/ra3-a1-bloc3-318-projecte10-3.png)

### 9. Crea un script que mostri un menú amb diferents eines de monitorització del sistema (ps,free, top …) i executi l’eina seleccionada per pantalla.
Després de les proves inicials, el resultat ha estat el següent: es fa servir un llistat en el que només són valits les opciones esmentades. En la imatge apareixen les opcions 0 i 1, però també s'han validat les altres dues.

```bash
#! /bin/bash

echo "Mostrarem un llistat de monitorització del sistema, a seleccionar per l'usuari:"
echo ""
echo "0. Sortir"
echo "1. Processos actius (ps -ef)"
echo "2. Ús de memòria RAM i SWAP (free -h)"
echo "3. Monitoratge en temps real (top)"
echo ""

read -p "Tria una de les opcions [0-3]: " mostrar_llista
echo ""

case $mostrar_llista in
0)
  echo "Sortint de l'script..."
  echo ""
  ;;
1)
  echo "Executant ps -ef..."
  echo ""
  ps -ef
  ;;
2)
  echo "Executant free -h..."
  echo ""
  free -h
  ;;
3)
  echo "Executant top (premsa 'q' per sortir)..."
  echo ""
  top
  ;;
*)
  echo "Opció no vàlida... Triar un número entre 0-3."
  ;;
esac
```

I aquí el resultat en la terminal:
![ra3-a1-bloc3-319-projecte10-3](./img/ra3-a1-bloc3-319-projecte10-3.png)

### 10. Fes un script que realitzi les operacions aritmètiques (Suma, Resta, Multiplicar i Dividir) demanant dos valors per pantalla. Totes les operacions han d’estar implementades com a funcions.
Després de les proves inicials, el resultat ha estat el següent: donaria error si només es possa un enter però si no es fa aquest error voluntari l'script funciona. Com que Bash només treballa amb enters, la divisió també dona enter aproximat.

```bash
#! /bin/bash

echo "Llegirem dos valors seguits i ensenyarem diferents operacions aritmètiques."
echo ""

read -p "Introdueix dos valors separats per un espai: " num1 num2
echo ""

echo "Resultat:"
echo ""

sum() {
  local local_sum=$((num1 + num2))
  echo "La suma dels números triats és: $local_sum"
}

res() {
  local local_res=$((num1 - num2))
  echo "La resta dels números triats és: $local_res"
}

mul() {
  local local_mul=$((num1 * num2))
  echo "La multiplicació dels números triats és: $local_mul"
}

div() {
  if [ "$num2" -eq 0 ]; then
    echo "La divisió no es pot fer entre zero."
  else
    local local_div=$((num1 / num2))
    echo "La divisió dels números triats és: $local_div"
  fi
}

sum
res
mul
div
echo ""
```

I aquí el resultat en la terminal:
![ra3-a1-bloc3-320-projecte10-3](./img/ra3-a1-bloc3-320-projecte10-3.png)

### 11. Script que demani un caràcter per teclat i et digui si és una lletra, un número o un caràcter especial.
Després de les proves inicials, el resultat ha estat el següent: la "-n" llegeix només un caràcter. 

```bash
#! /bin/bash

echo "Demanarem un caràcter i indicarem si és una lletra, un número o un caràcter especial"
echo ""

read -n 1 -p "Introdueix qualsevol caràcter: " carac_user
echo ""
echo ""

echo "Analitzant..."
echo ""

if [[ "$carac_user" =~ [a-zA-ZàèéíòóúÀÈÉÍÒÓÚçÇ] ]]; then
    echo "El caràcter '$carac_user' és una lletra."
elif [[ "$carac_user" =~ [0-9] ]]; then
    echo "El caràcter '$carac_user' és un número."
else
    echo "El caràcter '$carac_user' és un caràcter especial."
fi
echo ""
```

I aquí el resultat en la terminal:
![ra3-a1-bloc3-321-projecte10-3](./img/ra3-a1-bloc3-321-projecte10-3.png)

### 12. Script que demani per teclat un número i mostri per pantalla la seva taula de multiplicar.
Després de les proves inicials, el resultat ha estat el següent:

```bash
#! /bin/bash

echo "Llegirem un número i ensenyarem la seva taula de multiplicar"
echo ""

read -p "Introdueix un número: " num
echo ""

echo "Resultat:"
echo ""

for i in {1..10}
do
    taula_mul=$((num * i))
    echo "$num x $i = $taula_mul"
done
echo ""
```

I aquí el resultat en la terminal:
![ra3-a1-bloc3-322-projecte10-3](./img/ra3-a1-bloc3-322-projecte10-3.png)

### 13. Crea un script que ensenyi el contingut d’un arxiu demanat per teclat. Si el fitxer existeix i està buit ha de dir FITXER BUIT i si no existeix ha de dir FITXER NO EXISTENT.
Després de les proves inicials, el resultat ha estat el següent:

```bash
#! /bin/bash

echo "Demanarem el nom d'un arxiu amb tres opcions possibles"
echo ""

read -p "Introdueix el camí o nom de l'arxiu: " arxiu_user
echo ""

echo "Comprovant l'arxiu..."
echo ""

if [ ! -e "$arxiu_user" ]; then
  echo "FITXER NO EXISTENT"
elif [ ! -s "$arxiu_user" ]; then
  echo "FITXER BUIT"
else
  cat "$arxiu_user"
fi

echo ""
```

I aquí el resultat en la terminal:
![ra3-a1-bloc3-323-projecte10-3](./img/ra3-a1-bloc3-323-projecte10-3.png)

![ra3-a1-bloc3-324-projecte10-3](./img/ra3-a1-bloc3-324-projecte10-3.png)

### 14. Feu un script que renombri un arxiu. Es passa per paràmetre el nom de l’arxiu que volem canviar de nom i el nou nom que volem posar.
S’ha de validar:
    • Que passem dos paràmetres
    • Existeixi l’arxiu que volem renombrar.
    • Que no existeixi l’arxiu amb el nou nom.

Després de les proves inicials, el resultat ha estat el següent:

```bash
#! /bin/bash

echo ""
echo "Renombrarem un arxiu a partir dels paràmetres indicats"
echo ""

if [ $# -ne 2 ]; then
  echo "Error: has d'indicar exactament dos paràmetres: <arxiu_escollit> <nou_nom>"
  echo ""
  exit 1
fi

arxiu_escollit="$1"
nou_nom="$2"

echo "Arxiu escollit (1r paràmetre): $arxiu_escollit"
echo "Nou nom per canviar-lo (2n paràmetre): $nou_nom"
echo ""

if [ ! -e "$arxiu_escollit" ]; then
  echo "Error: l'arxiu '$arxiu_escollit' no existeix."
  echo ""
  exit 1
fi

if [ -e "$nou_nom" ]; then
  echo "Error: ja existeix un arxiu amb el nom '$nou_nom'."
  echo ""
  exit 1
fi

mv "$arxiu_escollit" "$nou_nom"

echo "L'arxiu '$arxiu_escollit' s'ha renombrat correctament a '$nou_nom'."
echo ""
```

I aquí el resultat en la terminal:
![ra3-a1-bloc3-325-projecte10-3](./img/ra3-a1-bloc3-325-projecte10-3.png)

### 15. Crea un script que et demani un nom d’usuari i dues vegades un password i que comprovi que els dos passwords són iguals.
S'ha de validar:
    • Si no coincideixen ha de tornar a demanar dues vegades més els dos passwords.
    • La segona vegada que s’equivoquin missatge d’error i no torna a preguntar.
    • Si els passwords coincideixen missatge de “Hola USUARI benvingut a ….”

Després de les proves inicials, el resultat ha estat el següent: la diferència entre els dues contrasenyes ha de ser = 0, i el "-s" no mostra els caràcters de la contrasenya per pantalla.

```bash
#! /bin/bash

echo ""
echo "Demanarem un nom d'usuari i dues vegades una contrasenya per validar-la"
echo ""

read -p "Introdueix el nom d'usuari: " user_nom
echo ""

coincidencia=0

for intent in 1 2
do
  read -s -p "Introdueix el password: " user_pass1
  echo ""
  read -s -p "Torna a introduir el password: " user_pass2
  echo ""

  if [ "$user_pass1" = "$user_pass2" ]; then
    coincidencia=1
    break
  else
    if [ "$intent" -eq 1 ]; then
      echo "Les contrasenyes no coincideixen. Torna-ho a provar..."
      echo ""
    fi
  fi
done

echo "Validant..."
echo ""

if [ "$coincidencia" -eq 1 ]; then
  echo "Hola $user_nom benvingut a la màquina virtual"
  echo ""
else
  echo "Error: els passwords no coincideixen després de dos intents."
  echo ""
fi
```

I aquí el resultat en la terminal:
![ra3-a1-bloc3-326-projecte10-3](./img/ra3-a1-bloc3-326-projecte10-3.png)