# Projecte 10.4 - Shell Script complementària

## Objectiu

Practicar programació **Shell Script** a Linux amb exercicis d’entrada i sortida, fitxers, directoris i eines bàsiques del sistema.

## Requisits

* MV Ubuntu / Bash.

> **Important:**
>
> * Cal crear els scripts `1.sh`, `2.sh`, `3.sh`, …, `15.sh`.
> * Cal entregar captures de pantalla on es vegi l’execució de cada script.

## Exercicis

 1. Script que llegeixi 4 valors i n’imprimeixi el valor màxim i mínim.
 2. Script que rebi per paràmetre un sol número i mostri si és positiu, negatiu o zero.
 3. Script que demani un directori i mostri el nombre total de fitxers i el nombre total de subdirectoris que conté.
 4. Script que comprovi si un arxiu existeix.
    * Si existeix, mostra la seva mida en bytes.
    * Si no existeix, crea un arxiu buit amb aquell nom.
 5. Script que llegeixi el contingut del directori `/var/log` i el guardi en un fitxer dins `/home/user/logs_<data>.txt`.
 6. Script que mostri només els noms dels usuaris humans ($UID \ge 1000$) del sistema.
 7. Script que mostri tots els processos que pertanyen a l’usuari actual.
 8. Script que llisti tots els dispositius muntats i indiqui l’espai lliure de cadascun.
 9. Script que mostri un menú amb les opcions següents i, segons el número seleccionat, mostri la informació:
    * Data actual
    * Ús de disc
    * Memòria RAM
    * Sortir
10. Script que demani dos valors i implementi funcions per elevar al quadrat, elevar al cub i calcular l’arrel quadrada del primer valor.
11. Script que demani una cadena de text i digui quants caràcters i quantes paraules té.
12. Script que demani un número i escrigui si és primer o no.
13. Script que demani un nom de fitxer i en mostri només les últimes 10 línies.
    * Si no existeix $\rightarrow$ `ERROR`.
14. Script que rebi 3 paràmetres: dia, mes i any, i comprovi si formen una data vàlida (simplificat).
15. Script que demani un nom d’usuari i comprovi si existeix al sistema.
    * Si existeix $\rightarrow$ mostrar informació del seu directori `HOME` i la seva shell.
    * Si no existeix $\rightarrow$ mostrar missatge d’error.