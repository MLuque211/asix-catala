# Projecte 7.1 – Instal·lacions desateses i personalitzades

## Objectius

L’objectiu principal d’aquesta pràctica és estudiar tot allò que està relacionat amb les instal·lacions desateses i personalitzades de diferents sistemes operatius.

## Requeriments

* VirtualBox
* MV Windows 10

## Enunciat

### Instal·lació desatesa i personalitzada de Windows 10/11

Hem de crear una ISO d’una instal·lació desatesa i personalitzada de Windows 10/11 amb l’eina de personalització [NTLite](http://downloads.ntlite.com/files/NTLite_setup_x64.exe).

Crearem una imatge ISO personalitzada a partir de la ISO que ja tenim de Windows 10:

1. Hem d’extreure tots els arxius de la ISO amb WinRAR.

2. Obrim NTLite i afegim una nova carpeta, que serà la que acabem d’extreure.

3. Farem doble clic sobre l’edició de Windows 10 que volem crear i esperem una bona estona mentre es carrega.

4. **Personalització:**

   #### COMPONENTS

   * Només instal·larem l’idioma **ESPAÑOL** i/o **CATALÀ**.
   * Desactivarem el suport de Windows 10 per a **TABLET PC**.

   #### CARACTERÍSTIQUES

   * No instal·larem el **REPRODUCTOR DE WINDOWS MEDIA**.
   * No instal·larem **WINDOWS POWERSHELL**.

   #### SERVEIS

   * Desactivarem el **Servei de Telefonia**.
   * Deixarem automàtics els **serveis d’escriptori remot**.

   #### EQUIP LOCAL

   * Desactivem **WINDOWS DEFENDER**.
   * Buscarem **ACTUALITZACIONS MANUALMENT** (Windows Update).
   * Els usuaris no podran iniciar sessió amb comptes **MICROSOFT**.
   * Desactivem **ONEDRIVE** de Microsoft.

   #### USUARI

   * Quan l’usuari obri sessió, apareixeran per defecte a l’escriptori les icones de:
     * **MI EQUIPO**
     * **PANEL DE CONTROL**
     * **XARXA**
     * *(La paperera de reciclatge no ha d’aparèixer).*
   * Desactivem **CORTANA**.

   #### ACTUALITZACIONS

   * Afegiu un paquet d’idioma per a Windows 10.

   #### DESATESA

   * Omple totes les opcions necessàries perquè quan s’instal·li Windows sigui de forma desatesa sense demanar dades.
   * Afegeix un compte d’usuari local.

5. Per últim, crearem una nova màquina virtual Windows 10 amb la ISO que acabem de generar i comprovarem les característiques implementades en configurar la ISO.