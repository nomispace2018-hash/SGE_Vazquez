# Activitat 2.6 — Serveis d'accés al sistema ERP-CRM
## 1. Accés per xarxa local

En aquesta part he comprovat que es pot accedir a la meva instal·lació d'Odoo des d'un altre dispositiu connectat a la mateixa xarxa local.

Primer he comprovat que els contenidors de Docker estiguessin en funcionament amb la comanda `docker ps`. He vist que tant el contenidor d'Odoo com el de PostgreSQL estaven actius.
![docker ps](img/a26_1.png)

La meva instal·lació d'Odoo utilitza el port **8070**, que està connectat al port 8069 del contenidor. Per això, des del meu ordinador puc accedir-hi mitjançant aquesta adreça:
`http://localhost:8070`
![comprovacio](img/a26_2.png)

Després he consultat la meva adreça IP amb la comanda `ipconfig`. La IP que he utilitzat ha estat `192.168.19.168`.
![ipconfig](img/a26_3.png)

Per permetre l'accés des d'altres dispositius, cal que tots dos estiguin connectats a la mateixa xarxa i que el tallafoc de Windows permeti les connexions entrants al port 8070. També cal tenir el perfil de xarxa configurat com a privat.

Finalment, he provat d'accedir a Odoo des d'un altre ordinador utilitzant l'adreça:
`http://192.168.19.168:8070`
![altre_dispositiu](img/a26_5.png)
on he pogut arribar a la pantalla d'inici de sessió d'Odoo 

## 2. Usuari de tipus Portal
### 2.1. Creació del contacte

Primer he entrat al mòdul de Contactes i he creat un contacte nou amb el nom **Cliente Portal**.

He afegit una adreça de correu electrònic (`portal@example.com`) i un número de telèfon. Aquest correu és important perquè serà el nom d'usuari que utilitzaré per iniciar sessió al portal.
![altre_dispositiu](img/a26_6.png)

### 2.2. Concedir accés al portal

Després he obert la fitxa del contacte i he entrat al menú d'accions, on he seleccionat l'opció **Otorgar acceso al portal**.
![acces_portal](img/a26_7.png)

Odoo m'ha mostrat una finestra d'administració de l'accés al portal, on he pogut comprovar que el contacte tenia el correu electrònic correcte i concedir-li l'accés, i d'aquesta manera, Odoo ha creat un usuari de tipus Portal vinculat al contacte.
![altre_dispositiu](img/a26_8.png)

### 2.3. Configuració de la contrasenya
Com que no tinc cap servidor de correu configurat a Odoo, el contacte no pot rebre el correu d'invitació per establir la seva contrasenya.
Per solucionar-ho, he anat a **Ajustes → Usuarios y compañías → Usuarios**. Allà he buscat el nou usuari, anomenat Cliente Portal, i l'he seleccionat.

Des del menú d'accions he utilitzat l'opció **«Cambiar contraseña»** i he establert una contrasenya manualment.
![altre_dispositiu](img/a26_9.png)
![altre_dispositiu](img/a26_10.png)
![altre_dispositiu](img/a26_11.png)

### 2.4. Accés amb l'usuari Portal

Per comprovar que funcionava correctament, he obert una finestra d'incògnit del navegador i he accedit a Odoo amb aquestes dades:
![altre_dispositiu](img/a26_12.png)

Després d'iniciar sessió, he arribat a la pàgina de **Mi cuenta** del portal.

Allà es troben les dades del contacte, podem consultar les adreces i accedir a l'apartat de connexió i seguretat. També he comprovat que el menú de l'usuari només mostra les opcions de compte personal i tancar sessió.
![altre_dispositiu](img/a26_13.png)

A diferència d'un usuari intern, l'usuari Portal no pot accedir al panell d'administració ni gestionar els mòduls interns d'Odoo.

### 2.5. Per a què serveix un usuari de tipus Portal?

Els usuaris de tipus Portal serveixen perquè clients o proveïdors externs puguin accedir a una part de la informació de l'empresa sense tenir accés complet a Odoo. Per exemple, un client pot consultar les seves comandes, factures o altres documents que l'empresa li comparteixi. Això permet mantenir els clients informats sense donar-los permisos per gestionar les aplicacions internes del sistema.

## 3. Accés extern segur (HTTPS)

### 3.1. Per què no és recomanable exposar directament el port 8069 a Internet?

No és recomanable exposar directament el port 8069 d'Odoo a Internet perquè, per defecte, utilitza HTTP, que no xifra la informació que s'envia entre el navegador i el servidor. Això podria permetre que terceres persones interceptessin dades, com ara credencials d'accés o informació de l'empresa.

### 3.2. Quins elements caldria afegir per utilitzar HTTPS?

Per exposar Odoo de manera segura, caldria afegir un servidor web com Nginx o Apache davant d'Odoo, configurat com a proxy invers. Aquest servidor rebria les peticions dels usuaris i les enviaria a Odoo.

També caldria instal·lar un certificat SSL/TLS, que permet xifrar la connexió mitjançant HTTPS i protegir les dades que s'intercanvien. D'aquesta manera, els usuaris podrien accedir al sistema de forma més segura.

### 3.3. Quina alternativa hi ha si no es vol exposar el servidor directament a Internet?

Una alternativa és utilitzar una VPN (bàsciament una xarxa privada virtual). Aquesta permet que els usuaris es connectin de manera segura a la xarxa de l'empresa des de fora, com si estiguessin connectats a la xarxa local.

Així, no cal exposar directament el servidor d'Odoo a Internet, ja que només hi poden accedir els usuaris que tenen permís per connectar-se a la VPN.