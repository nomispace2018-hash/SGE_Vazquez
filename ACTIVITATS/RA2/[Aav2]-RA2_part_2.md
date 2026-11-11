# Activitat 2.2 - Implantació d’Odoo a Technova

## Mòdul: Desenvolupament d'aplicacions multiplataforma

**RA2:** Implanta sistemes ERP-CRM interpretant la documentació tècnica i identificant les diferents opcions i mòduls.

He preparat aquest document a partir de les instruccions de l’activitat i de les captures del procediment fet a Odoo. Quan un valor no apareixia a l’enunciat, l’he identificat com a **dada inventada**.

## 3.1 Configuració inicial
Primerament, he creat una base de dades independent per a TechNova Solutions per mantenir la informació d'aquesta empresa separada d'altres possibles projectes o configuracions d'Odoo. D'aquesta manera, puc gestionar les seves dades, usuaris, contactes i operacions sense barrejar-les amb altres entorns de treball.
![ ](img/a22_1.png)

He configurat l’empresa amb les dades que dona l’enunciat: **TechNova Solutions**, del sector de desenvolupament de programari i serveis IT, amb seu al **C/ Aragó 155, Barcelona**, CIF **B12345678**, correu **info@technova.com** i telèfon **931234567**. També he deixat la moneda en euros. A Odoo hi consta el web **www.technova.com (dada inventada)**, perquè no apareixia a les instruccions.

La captura mostra el nom, l’adreça, el CIF, el correu i el telèfon de l’empresa:

![ ](img/a22_2.png)
![ ](img/a22_3.png)

## 3.2 Configuració del sistema

### Mòduls

He seleccionat aquests mòduls perquè cobreixen les necessitats principals de l'empresa. Per exemple, Vendes i Compres permeten gestionar les operacions comercials, mentre que Facturació serveix per registrar els cobraments i pagaments. El mòdul de Projecte permet organitzar els treballs interns i les tasques dels empleats. A més, Contactes centralitza la informació dels clients i proveïdors. D'aquesta manera, puc treballar amb les diferents àrees de l'empresa des d'un mateix sistema. 

- **Vendes**, per crear pressupostos i comandes de venda.
- **Facturació**, per registrar factures de client i de proveïdor i controlar-ne els pagaments.
- **Compres**, per fer la comanda de renovació a CloudWare.
- **Projecte**, per crear el projecte i les seves tasques.
- **Parts d’hores**, per gestionar serveis que es cobren per hores.
- **Contactes**, per tenir les fitxes de clients i proveïdors.
- **Empleats**, per consultar la plantilla i els perfils de treball.

A la captura general es veuen aquestes aplicacions a la pantalla d’Odoo. No he activat el mòdul CRM, per a aquesta activitat n’hi ha prou amb les fitxes de Contactes i el mòdul de Vendes.

![ ](img/a22_4.png)

### Quatre usuaris i permisos

L’enunciat diu que només quatre treballadors necessiten accés. En l'apartat d'empleats he creat tots els que es mencionen a les instruccions. 

![ ](img/a22_5.png)
![ ](img/a22_6.png)
![ ](img/a22_7.png)
![ ](img/a22_8.png)
![ ](img/a22_9.png)
![ ](img/a22_10.png)
![ ](img/a22_11.png)
![ ](img/a22_12.png)
![ ](img/a22_13.png)
![ ](img/a22_14.png)
![ ](img/a22_15.png)

PEr altra banda, he creat aquests quatre **comptes d'usuari** i no n’he afegit cap altre. Les adreces de correu que apareixen a Odoo per als comptes personals són **dades inventades.**

| Usuari | Càrrec indicat a l’enunciat | Permisos que es veuen a Odoo | Per què els he triat |
|---|---|---|---|
| Laura Martínez | Directora | Gestió d’empleats; usuària de Projecte; consulta de productes. No té permisos de Vendes, Compres ni Comptabilitat. | Pot consultar i gestionar la informació de la plantilla i seguir els projectes, sense accés innecessari a vendes o comptabilitat. |
| Marc Vidal | CTO | Usuari de Projecte i consulta de productes. No té permisos de Vendes, Compres ni Comptabilitat. | Pot coordinar la part tècnica i les tasques del projecte. |
| Júlia Serra | Comercial | Usuària de Vendes, limitada als documents propis; pot crear contactes i consultar productes. No té permisos de Projecte, Compres ni Comptabilitat. | Pot preparar i consultar les seves operacions comercials, però no accedir a compres o a la comptabilitat. |
| Jordi Riera | Administrador de sistemes | Usuari de Projecte i consulta de productes. No té permisos de Vendes, Compres ni Comptabilitat ni el rol general d’administrador d’Odoo. | Pot participar en les tasques del projecte i consultar els productes. Els permisos mostrats no li donen control general del sistema. |

![ ](img/a22_20.png)
![ ](img/a22_16.png)
![ ](img/a22_17.png)
![ ](img/a22_18.png)
![ ](img/a22_19.png)

He configurat els permisos tenint en compte les funcions de cada treballador dins de l'empresa. Les captures mostren els accessos de cada compte i permeten comprovar que cap dels quatre usuaris té el rol d'administrador general d'Odoo. Per exemple, he limitat l'accés de Júlia Serra a les operacions comercials, mentre que Marc Vidal i Jordi Riera tenen accés al mòdul de Projecte per les seves responsabilitats tècniques. Considero que aquesta separació ajuda a protegir la informació de l'empresa i evita possibles modificacions accidentals.

![ ](img/a22_21.png)
![ ](img/a22_22.png)
![ ](img/a22_23.png)
![ ](img/a22_24.png)

### Serveis configurats

He creat les fitxes dels quatre serveis que indica l’enunciat. Els preus són **dades inventades**, perquè l’activitat no en dona cap. He configurat "Suport tècnic per hores" com un servei amb facturació basada en la quantitat lliurada, de manera que es puguin indicar les hores a la venda.

| Servei | Preu configurat |
|---|---:|
| Llicència Software Pro | 49,90 € **(dada inventada)** |
| Pack de manteniment anual | 299,00 € **(dada inventada)** |
| Suport tècnic per hores | 35,00 €/hora **(dada inventada)** |
| Desenvolupament de software a mida | 50,00 € **(dada inventada)** |

![ ](img/a22_25.png)
![ ](img/a22_26.png)
![ ](img/a22_27.png)
![ ](img/a22_28.png)

He creat també "Hosting anual premium" com a servei de compra. El seu cost de 240,00 € és **(dada inventada)**. A les fitxes s’hi veu un IVA del 21%, aquest percentatge no el dona l’enunciat i, per tant, és **una dada inventada** per a l’exercici.

![ ](img/a22_29.png)

## 3.3 Operació de venda a Escola Digital BCN

He creat els contactes **Escola Digital BCN**, **FinanCorp**, **CloudWare** i **HardTech**, d’acord amb les empreses que apareixen a l’enunciat. Les adreces, correus i telèfons que he introduït per als contactes no detallats són **dades inventades**. Per exemple, a la fitxa de HardTech hi consta **C/ Sepúlveda 90, 08015 Barcelona**, **ventas@hardtech.example** i **+34 931 23 45 04 (dada inventada)**. He creat el contacte **Escola Digital BCN** i he preparat una comanda amb una llicència Software Pro i cinc hores de suport tècnic. Les dades de contacte no proporcionades per l’enunciat (com l'adreça **C/ Mallorca 120, 08036 Barcelona**, correu **contacte@escoladigitalbcn.example** i telèfon **+34 931 23 45 01**) són **dades inventades**. També són inventats els preus dels serveis i el percentatge d’IVA indicats a l’apartat anterior. He utilitzat la condició de pagament immediat **(dada inventada)**.

He escollit aquesta condició perquè, en aquesta simulació, he volgut representar una operació en què el client paga l'import total de la factura en el mateix moment. D'aquesta manera, he pogut registrar el cobrament i comprovar que la factura queda marcada com a pagada, sense cap import pendent.

![ ](img/a22_30.png)
![ ](img/a22_31.png)
![ ](img/a22_32.png)
![ ](img/a22_33.png)

Primerament he creat un pressupost amb els serveis que "Escola Digital BCN" volia i, després l'he confirmat per poder procedir amb la factura, **INV/2026/00001**, que inclou 49,90 € per la llicència i 175,00 € per les cinc hores de suport. La base és de 224,90 €, l’IVA aplicat és de 47,23 € i el total és de **272,13 €**. La captura mostra la factura marcada com a pagada i un import pendent de 0,00 €.

Aquest procés m'ha permès seguir tota l'operació comercial des del principi fins al final. Primer he preparat el pressupost amb els productes i les quantitats sol·licitades pel client. Després l'he confirmat per convertir-lo en una comanda de venda i he generat la factura corresponent. Finalment, he registrat el cobrament. Així, tota la informació de la venda queda registrada a Odoo i puc consultar l'estat de l'operació en qualsevol moment.

![ ](img/a22_34.png)
![ ](img/a22_35.png)
![ ](img/a22_36.png)
![ ](img/a22_37.png)
![ ](img/a22_38.png)
![ ](img/a22_39.png)
![ ](img/a22_40.png)

## 3.4 Operació de compra a CloudWare

He utilitzat el mòdul de Compres perquè l'empresa pugui registrar les seves necessitats de proveïment i tenir controlades les operacions amb els proveïdors. 

He creat el servei **Hosting anual premium** i una sol·licitud de pressupost per renovar l’hosting anual amb **CloudWare** i l'he confirmat per generar la comanda de compra. El cost d’una unitat és de 240,00 € **(dada inventada)**. L’adreça del proveïdor, **C/ Balmes 80, 08007 Barcelona**, el correu **comercial@cloudware.example**, el telèfon **+34 931 23 45 03** són **(dada inventada)**. També són inventats l’IVA del 21% i l’ús del diari "Banc" amb pagament manual.
Posteriorment, he registrat la factura del proveïdor i n'he fet el pagament. Això permet mantenir un seguiment de la compra i comprovar que el deute ha quedat saldat.

![ ](img/a22_42.png)
![ ](img/a22_43.png)
![ ](img/a22_44.png)

He confirmat la compra i he registrat la factura de proveïdor **FACTU/2026/11/0001**. L’import base és de 240,00 €, l’IVA és de 50,40 € i el total pagat és de **290,40 €**. A la captura final es veu l’estat "Pagado" i un import pendent de 0,00 €.

He registrat el pagament de la factura per deixar constància que la compra ja està liquidada. Això em permet comprovar que el deute amb el proveïdor ha quedat saldat i que no hi ha cap import pendent. D'aquesta manera, he completat el procés de compra, des de la creació de la sol·licitud de pressupost fins al registre i pagament de la factura.

![ ](img/a22_45.png)
![ ](img/a22_46.png)

## 3.5 Projecte per a FinanCorp

He creat el projecte **Implementació Software per FinanCorp** i hi he afegit les tasques **Anàlisi inicial** i **Desenvolupament del mòdul principal**. He assignat la tasca "Anàlisi inicial" a Marc Vidal, ja que com a CTO és el responsable de coordinar la part tecnològica del projecte i pot ajudar a definir les necessitats d'aquest. Per a la tasca "Desenvolupament del mòdul principal" he assignat Jordi Riera, tenint en compte el seu perfil d'administrador de sistemes i les seves responsabilitats tècniques.

D'aquesta manera, he repartit les tasques entre els treballadors disponibles segons les seves funcions dins de TechNova Solutions. No he creat cap usuari addicional, ja que l'activitat estableix que només quatre treballadors han de tenir accés al sistema.

![ ](img/a22_47.png)
![ ](img/a22_48.png)
![ ](img/a22_50.png)

Per tal que el client també pugui consultar l'estat del projecte, he afegit FinanCorp com a col·laborador del projecte Implementació Software per FinanCorp.

He configurat el mode d'accés com a Llegir, ja que considero que és el més adequat per a un client extern.

He escollit aquesta opció perquè la gestió i el control de les tasques han de continuar sent responsabilitat dels treballadors de TechNova Solutions. Aquesta configuració permet que FinanCorp pugui consultar l'estat del projecte i seguir-ne l'evolució sense intervenir directament en la gestió interna de les tasques. Així, mantinc el control del treball dins de TechNova Solutions i, al mateix temps, ofereixo al client una manera de fer-ne el seguiment.
![ ](img/a22_51.png)

## 3.6 Pregunta final

Configurar correctament els permisos i els rols dels usuaris en un ERP és important perquè cada treballador només pugui accedir a la informació que necessita per fer la seva feina. Això ajuda a protegir les dades de l'empresa i evita accessos no autoritzats. També redueix el risc de modificar o eliminar informació per error. A més, permet repartir millor les responsabilitats i mantenir un control sobre les accions que realitza cada usuari. D'aquesta manera, l'empresa pot treballar de manera més segura, ordenada i eficient.