# Activitats del ra4

## 1. Taula MAC i configuració de ports

> **Activitat: taula MAC i configuració de ports**
>
> Connecta dos ordinadors a Fa0/1 i Fa0/2. Configura descripcions, genera trànsit amb ping, consulta la taula MAC i explica per què cada adreça apareix associada a un port concret. Després esborra les entrades dinàmiques i observa com es tornen a aprendre.

<details><summary><strong>Veure solució</strong></summary>

La taula MAC s'ha de verificar amb *show mac address-table dynamic*. Després d'esborrar-la, el primer trànsit desconegut pot provocar inundació i les respostes permeten reconstruir-la.

</details>

## 2. Gestió remota

> **Activitat: gestió remota**
>
> Configura la SVI VLAN 99 amb l'adreça 192.168.99.2/24, la passarel·la 192.168.99.1 i accés SSH amb un usuari local. Verifica la configuració des d'un ordinador de la mateixa xarxa.

<details><summary><strong>Veure solució</strong></summary>

Per a SSH, cal comprovar l'estat de la SVI (interfície virtual de switch), la connectivitat IP, les claus RSA i la configuració de les línies VTY.

</details>