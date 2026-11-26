# Activitat 2.4 — Procés d'instal·lació documentat pas a pas

## 1. Comprovació dels requisits previs

Abans de començar la instal·lació, he comprovat que el meu ordinador disposa de les eines necessàries per poder executar Odoo mitjançant Docker.

En aquest cas, he utilitzat un ordinador amb Windows i he fet les comprovacions des de Windows PowerShell.

Primer, he consultat la versió de Docker amb la comanda següent:

```powershell
docker --version
```

El resultat mostra que tinc instal·lada la versió **29.9.3 de Docker**.

Després, he comprovat la versió de Docker Compose:

```powershell
docker compose version
```

En aquest cas, he obtingut la versió **5.7.0 de Docker Compose**.

Inicialment, quan he intentat consultar els contenidors amb `docker ps`, he rebut un error perquè Docker Desktop encara no estava en funcionament.
![versions_docker_1](img/a24_1.png)
Per solucionar-ho, he obert Docker Desktop i he esperat que s'iniciés correctament. Després he tornat a executar la comanda i ja he pogut consultar els contenidors sense problemes.

```powershell
docker ps
```
![contingutYML](img/a24_3.png)

En aquell moment no hi havia cap contenidor en execució, de manera que he pogut començar la nova instal·lació sense tenir altres contenidors actius que poguessin provocar conflictes.

![docker_funcionant_2](img/a24_2.png)


## 2. Creació del fitxer docker-compose.yml

Un cop he comprovat que Docker funciona, he creat una carpeta nova per fer aquesta instal·lació de manera independent de la que havia utilitzat anteriorment.

La ruta que he utilitzat és:

```text
C:\Users\Mia\Desktop\SGE\SGE_2627\ODOO\odoo-actividad-2.4
```
![contingutYML](img/a24_4.png)

He separat les dues instal·lacions perquè cadascuna tingui els seus propis fitxers, contenidors i volums. D'aquesta manera, puc treballar amb la nova instal·lació sense modificar les bases de dades que ja tenia a l'altra carpeta.

Dins d'aquesta carpeta he creat el fitxer `docker-compose.yml`, que és l'encarregat de definir els serveis, les imatges, els ports i els volums que necessita la instal·lació.

He configurat dos contenidors:

- **Odoo:** és el contenidor que executa l'aplicació i permet accedir-hi des del navegador.
- **PostgreSQL:** és el contenidor que s'encarrega de guardar i gestionar les bases de dades que utilitza Odoo.

He utilitzat les imatges `odoo:19` i `postgres:15`.
El contingut del fitxer és el següent:
![contingutYML](img/a24_5.png)

A continuació, explico les parts més importants de la configuració:

### Configuració dels contenidors

He assignat els noms `odoo24-web` i `odoo24-db` als contenidors per poder identificar fàcilment aquesta instal·lació i diferenciar-la de l'anterior.

També he utilitzat `depends_on` per indicar que el servei d'Odoo depèn del servei de PostgreSQL. Això estableix l'ordre d'inici dels serveis, de manera que Docker Compose inicia primer el contenidor de la base de dades.

### Configuració del port

He utilitzat aquesta configuració:

```yaml
ports:
  - "8070:8069"
```

El primer port, `8070`, és el que utilitzo al meu ordinador per accedir a Odoo. El segon, `8069`, és el port intern que utilitza Odoo dins del contenidor.

He escollit el port 8070 perquè l'altra instal·lació també utilitzava el port 8069. Així evito que les dues instal·lacions intentin utilitzar el mateix port del meu ordinador.

Per tant, per entrar a aquesta nova instal·lació utilitzo l'adreça `http://localhost:8070`.

### Variables d'entorn

He configurat les variables d'entorn necessàries perquè Odoo pugui connectar-se amb PostgreSQL.

En el contenidor d'Odoo he indicat:

- `HOST=db`: identifica el servei de la base de dades.
- `USER=odoo`: indica l'usuari de PostgreSQL.
- `PASSWORD=odoo`: indica la contrasenya d'aquest usuari.

Al contenidor de PostgreSQL també he configurat l'usuari, la contrasenya i la base de dades inicial que utilitza el servei.

### Configuració dels volums

Un altre aspecte important són els dos volums que he creat:

- **`odoo-db-data`**: serveix per guardar les dades de PostgreSQL, és a dir, la informació de les bases de dades que utilitza Odoo. D'aquesta manera, les dades es conserven encara que s'aturi o s'elimini el contenidor.
- **`odoo-web-data`**: serveix per guardar els fitxers que utilitza Odoo, com ara imatges, documents adjunts i altres dades del seu directori de dades, incloses les sessions.

Aquests volums permeten mantenir la informació separada dels contenidors. Així, si en algun moment he de tornar a crear un contenidor, no perdo automàticament les dades que s'han guardat als volums.

Finalment, he utilitzat `restart: always` perquè Docker intenti tornar a iniciar els contenidors automàticament si s'aturen.


## 3. Creació del fitxer odoo.conf i muntatge al docker-compose.yml

Després de crear el fitxer `docker-compose.yml`, he creat un segon fitxer anomenat `odoo.conf`.

Aquest fitxer serveix per definir diferents opcions de funcionament d'Odoo, especialment les dades necessàries per connectar-se amb PostgreSQL i la configuració del servidor.

He creat el fitxer dins de la mateixa carpeta que `docker-compose.yml`, de manera que tots dos quedin al mateix nivell.

El contingut que he utilitzat és el següent:
![contingutYML](img/a24_6.png)

### Explicació de la configuració

- **`db_host = db`**: indica a Odoo que el servidor de PostgreSQL es troba al servei anomenat `db`, que és el nom que he definit al fitxer Docker Compose.
- **`db_port = 5432`**: indica el port que utilitza PostgreSQL per acceptar connexions.
- **`db_user = odoo`**: indica l'usuari que utilitzarà Odoo per connectar-se a la base de dades.
- **`db_password = odoo`**: és la contrasenya d'aquest usuari.
- **`http_port = 8069`**: indica el port intern on funciona el servidor web d'Odoo.
- **`admin_passwd = admin`**: estableix la contrasenya mestra que s'utilitza per gestionar les bases de dades des del gestor d'Odoo, per exemple, quan se'n crea una de nova.

Cal tenir en compte que aquesta contrasenya mestra és diferent de la contrasenya que he introduït més tard per iniciar sessió amb l'usuari admin d'Odoo.

### Muntatge del fitxer al contenidor

Un cop creat el fitxer, l'he connectat amb el contenidor d'Odoo mitjançant aquesta línia del `docker-compose.yml`:

```yaml
- ./odoo.conf:/etc/odoo/odoo.conf
```

Això és un muntatge entre el meu fitxer local i la ruta de configuració que utilitza Odoo dins del contenidor.

D'aquesta manera, Odoo pot llegir les opcions que he definit al fitxer `odoo.conf` quan s'inicia.


## 4. Aixecar els contenidors

Quan ja he tingut preparats els dos fitxers de configuració, he procedit a iniciar la instal·lació.

Primer, he obert PowerShell des de la carpeta del projecte:

```powershell
cd "C:\Users\Mia\Desktop\SGE\SGE_2627\ODOO\odoo-actividad-2.4"
```

Des d'aquesta ubicació he executat la comanda següent:

```powershell
docker compose up -d
```

Aquesta comanda llegeix el fitxer `docker-compose.yml` i s'encarrega de crear i iniciar els serveis que hi he definit.

L'opció `-d` serveix perquè els contenidors s'executin en segon pla, sense haver de mantenir la terminal ocupada.

Durant aquest procés, Docker Compose ha creat els elements necessaris per a la nova instal·lació:

- El contenidor `odoo24-db`, amb la imatge de PostgreSQL 15.
- El contenidor `odoo24-web`, amb la imatge d'Odoo 19.
- La xarxa pròpia de Docker Compose per permetre la comunicació entre els dos serveis.
- El volum `odoo-db-data`.
- El volum `odoo-web-data`.

Un cop acabat el procés, he comprovat que els dos contenidors estiguessin en funcionament amb la comanda:

```powershell
docker ps
```

A la sortida he pogut veure que tant `odoo24-web` com `odoo24-db` apareixien amb l'estat `Up`, que indica que estaven en execució.

També he pogut comprovar que el port 8070 del meu ordinador estava connectat amb el port intern 8069 d'Odoo:

```text
0.0.0.0:8070->8069/tcp
```

Això confirma que el servei d'Odoo està publicat correctament i que puc accedir-hi des del navegador utilitzant el port 8070.
![contingutYML](img/a24_7.png)


## 5. Primer accés des del navegador i creació de la base de dades

Després d'iniciar els contenidors, he obert el navegador i he accedit a la nova instal·lació d'Odoo mitjançant l'adreça següent:

```text
http://localhost:8070
```


He utilitzat aquesta adreça perquè, tal com he configurat al fitxer `docker-compose.yml`, el port extern del meu ordinador és el 8070, que està connectat amb el port intern 8069 d'Odoo.

En accedir-hi per primera vegada, Odoo m'ha mostrat el formulari per crear una nova base de dades.

He omplert els camps necessaris amb aquestes dades:

| Camp | Valor utilitzat |
|---|---|
| Master Password | admin |
| Database Name | miadb |
| Email | El meu correu electrònic |
| Password | Una contrasenya per a l'usuari administrador |
| Phone Number | Ho he deixat buit |
| Language | Spanish / Español |
| Country | Spain |
| Demo Data | Desmarcat |

![contingutYML](img/a24_8.png)

Finalment, he premut el botó **Create database** i he esperat que Odoo acabés de crear la base de dades.

Quan ha acabat el procés, Odoo m'ha redirigit a l'aplicació i he pogut veure la pantalla principal amb les aplicacions disponibles.

![contingutYML](img/a24_9.png)


## 6. Instal·lació del primer mòdul: Contactes

Un cop he accedit a Odoo, he instalat el primer mòdul que demana l'activitat.

En aquest cas, he escollit el mòdul **Contactes**, que permet gestionar la informació de les persones i empreses amb les quals es treballa.
![contingutYML](img/a24_10.png)

Aquest mòdul és útil perquè permet guardar dades com ara el nom dels contactes, el correu electrònic, el telèfon, l'adreça i el país. També permet tenir centralitzada la informació de clients, proveïdors i altres contactes.

Per instal·lar-lo, he entrat a l'apartat **Aplicaciones** d'Odoo, he buscat el mòdul `Contactos` i He seleccionat l'opció d'activar el mòdul.

![contingutYML](img/a24_11.png)

Després de la instal·lació, he pogut accedir a l'aplicació Contactes i veure el llistat de contactes que hi havia inicialment, com ara l'usuari administrador i la pròpia empresa.

## 7. Comprovació del funcionament: creació d'un contacte de prova

Per comprovar que el mòdul Contactes funcionava correctament, he creat un nou registre de prova a través del botó **Nuevo** per obrir el formulari de creació d'un contacte.

He introduït les dades següents:
![contingutYML](img/a24_12.png)

Aquestes dades són fictícies i només les he utilitzat per comprovar el funcionament del mòdul.

Un cop he omplert els camps, he guardat el registre.
Després he tornat al llistat general de contactes i he comprovat que el nou registre també hi apareixia.
![contingutYML](img/a24_13.png)

## Conclusió final

Amb aquesta activitat he muntat una nova instal·lació d'Odoo des de zero utilitzant Docker i Docker Compose, sense modificar la instal·lació anterior que ja tenia preparada.

He configurat els dos contenidors necessaris, un per executar Odoo i un altre per gestionar PostgreSQL, i he creat els volums corresponents per conservar les dades i els fitxers de l'aplicació.

També he après a utilitzar el fitxer "odoo.conf" per configurar la connexió amb la base de dades i altres opcions del servidor, i a connectar-lo amb el contenidor mitjançant Docker Compose, encara que teniem la plantilla proporcionada pel professor de les activitats anteriors.

Finalment, he creat la base de dades "miadb", he instal·lat el mòdul Contactes i he creat un contacte de prova. Amb això he pogut comprovar que la instal·lació funciona correctament i que puc guardar informació a Odoo.