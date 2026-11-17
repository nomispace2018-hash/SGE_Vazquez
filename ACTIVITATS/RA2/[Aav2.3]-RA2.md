# Activitat 2.3 — Tipus d'instal·lació d'un ERP-CRM

## MÒDUL: Desenvolupament d'aplicacions multiplataforma

RA2: Implanta sistemes ERP-CRM interpretant la documentació tècnica i identificant les diferents opcions i mòduls.

## RECURSOS

 - Teoria RA2

## CONDICIONS DE TREBALL

 - Treball individual.
 - Entregar al Moodle l'enllaç del github.
 - Github:
   - Treballar en el mateix repositori de la **RA1**.
   - Treballar en la branca **ra2**.
   - En acabar l'activitat, fusionar la branca **ra2** a la branca **main** del github.    

## AVALUACIÓ

 - Activitat avaluable amb **A** (Apte) o **NA** (No Apte).
 - Condicions per a **Apte**:
   - 100% de l'activitat demanada.
   - Entregar l'activitat a la data indicada.
   - Treballar amb branca i l'ús de commits.
 - Entregar en format **.md** (markdown) amb la mateixa nomenclatura que el de l'activitat actual.

## ENUNCIAT

### 1. Comparativa teòrica

Ompliu una taula comparant els tres tipus d'instal·lació:

| Tipus | Descripció breu | Avantatges | Inconvenients | Exemple d'ús típic |
| :---- | :---- | :---- | :---- | :---- |
| Monolloc | Tot el sistema (aplicació i base de dades) està instal·lat en un mateix ordinador.|Fàcil d'instal·lar i configurar. No depèn d'una xarxa.|Només es pot utilitzar des d'aquell ordinador i té menys possibilitats de creixement.|Un autònom que utilitza un ERP des del seu ordinador personal.|
| Client-servidor |El sistema està instal·lat en un servidor central i diferents ordinadors hi poden accedir a través de la xarxa.|Permet treballar a diversos usuaris alhora i tenir tota la informació en un mateix lloc.|Necessita un servidor i una configuració de xarxa.|Una empresa on diversos treballadors utilitzen el mateix ERP des dels seus ordinadors.|
| Al núvol |El sistema està allotjat en servidors externs i s'hi accedeix a través d'internet.|Permet accedir-hi des de qualsevol lloc i no cal tenir un servidor propi.|Depèn de la connexió a internet i pot tenir un cost mensual.|Una empresa que utilitza Odoo Online per gestionar les seves vendes i clients.|

### 2. Identificació de la vostra instal·lació actual

La instal·lació d'Odoo amb Docker que heu fet servir durant el curs (contenidor `odoo` + contenidor `db`, accessible des del vostre navegador):

**1. A quin dels tres tipus s'assembla més? Justifiqueu-ho.**
La instal·lació que he utilitzat s'assembla més a una instal·lació de tipus monolloc, perquè l'Odoo està executant-se al meu propi ordinador mitjançant Docker. Tot i que està separat en dos contenidors (odoo i db), tots dos funcionen a la mateixa màquina i s'hi accedeix des del navegador del mateix ordinador.

**2. Quins elements farien que fos "al núvol" de veritat (en lloc de local)?**
Perquè fos una instal·lació al núvol Odoo hauria d'estar allotjat en un servidor extern, en lloc del nostre ordinador. Aquest servidor hauria d'estar disponible a través d'Internet, amb un domini o una adreça pública i una connexió segura HTTPS.

### 3. Passar de Monolloc a Client-servidor
**Suposeu que un company vostre, a la mateixa xarxa local, vol accedir també al vostre Odoo des del seu ordinador.**

1. **Seguiu els passos ja vistos a la teoria (RA2) per compartir l'accés a l'Odoo a través de la xarxa local (regles de firewall, IP i port).**
2. **Comproveu, des d'un altre dispositiu de la mateixa xarxa (mòbil, un altre PC), que podeu accedir-hi.**

   **IMPORTANT!! Si a la xarxa del centre els dispositius no es veuen entre ells, feu la prova connectant els dos dispositius a la xarxa de dades mòbils d’un mòbil (punt d’accés) o feu-la a casa.**

3. **Expliqueu per què, un cop fet això, la vostra instal·lació ha passat de comportar-se com un monolloc a comportar-se com un client-servidor.**

---
Per comprovar que un altre ordinador connectat a la mateixa xarxa local pugui accedir a la instal·lació d'Odoo que tinc al meu ordinador, he seguit els passos explicats a la teoria.

#### 3.1. Comprovació de la connexió i de la IP local

Primer, he comprovat que el meu ordinador està connectat a una xarxa Wi-Fi amb el perfil privat activat. Aquest tipus de perfil permet que els dispositius de la mateixa xarxa es puguin comunicar entre ells, sempre que les altres configuracions de seguretat ho permetin.
![ ](img/a23_0.png)

Després, he obert el símbol del sistema i he executat la comanda `ipconfig` per consultar la configuració de xarxa del meu ordinador. D'aquesta manera, he pogut identificar la seva adreça IPv4, que és `192.168.19.168`. Aquesta adreça és necessària perquè l'altre dispositiu pugui localitzar el meu ordinador dins de la xarxa.

![ ](img/a23_1.png)

#### 3.2. Configuració del tallafoc de Windows

A continuació, he creat una regla d'entrada al tallafoc de Windows per permetre les connexions al port `8069`, que és el port que utilitza Odoo per acceptar connexions.
![ ](img/a23_2.png)

El tallafoc és una eina de seguretat que controla les connexions que entren i surten de l'ordinador. Per defecte, pot bloquejar determinades connexions entrants, per això és necessari crear aquesta regla. He indicat que permeti les connexions mitjançant el protocol TCP i que només s'apliqui al perfil de xarxa privat.

Per crear-la, he obert PowerShell com a administrador i he executat la següent comanda:

![ ](img/a23_3.png)

Amb aquesta configuració, el tallafoc permet que altres dispositius de la xarxa privada es connectin al servei d'Odoo a través del port 8069.

#### 3.3. Prova d'accés des d'un altre dispositiu

Un cop configurada la xarxa i el tallafoc, he fet la prova des d'un altre dispositiu connectat a la mateixa xarxa Wi-Fi.

Per accedir a Odoo, he obert el navegador del dispositiu de la meva companya Ariadna i he escrit la següent adreça:

`http://192.168.19.168:8069`

En aquesta adreça, la IP identifica el meu ordinador dins de la xarxa local, mentre que el port `8069` indica el servei al qual es vol accedir, en aquest cas Odoo.

La connexió ha funcionat correctament i s'han mostrat les bases de dades disponibles a Odoo. Això confirma que l'altre dispositiu pot comunicar-se amb el meu ordinador i accedir al servei.

![ ](img/a23_4.png)
![ ](img/a23_5.png)
![ ](img/a23_6.png)

#### 3.4. Per què ara es comporta com un sistema client-servidor?

Abans, la instal·lació es comportava com un monolloc perquè accedia a Odoo únicament des del navegador del meu propi ordinador. Després de compartir l'accés a través de la xarxa local, el meu ordinador continua executant Odoo i gestionant la base de dades, però ara també pot rebre connexions d'altres dispositius.

Per tant, el meu ordinador fa la funció de servidor, ja que ofereix el servei d'Odoo, mentre que l'altre dispositiu actua com a client, perquè es connecta al servidor mitjançant el navegador per utilitzar l'aplicació.