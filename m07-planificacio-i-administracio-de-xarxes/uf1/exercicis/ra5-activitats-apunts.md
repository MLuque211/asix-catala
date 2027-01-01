# Activitats del ra5

## 1. Segmentació d'una oficina

> **Activitat: segmentació d’una oficina**
>
> Crea les VLAN 10, 20, 30 i 99 en dos commutadors. Assigna Fa0/1-4 a la VLAN 10, Fa0/5-12 a la VLAN 20 i Fa0/13-23 a la VLAN 30. Configura Gi0/1 com a trunk amb VLAN nativa 99 i permet només les quatre VLAN planificades. Verifica la connectivitat dins de cada VLAN.

<details><summary><strong>Veure solució</strong></summary>

Requereix crear les VLAN als dos commutadors, assignar els ports d’accés i configurar el trunk als dos extrems.

</details>

## 2. Diagn`òstic d'un trunk

> **Activitat: diagnòstic d’un trunk**
>
> En una topologia de dos commutadors, els hosts de la VLAN 20 no es comuniquen entre commutadors, però els de la VLAN 10 sí. Escriu les ordres de verificació i proposa tres causes compatibles amb aquest símptoma.

<details><summary><strong>Veure solució</strong></summary>

Cal revisar especialment la llista de VLAN permeses, l’existència de la VLAN 20 i l’assignació dels ports dels hosts.

</details>