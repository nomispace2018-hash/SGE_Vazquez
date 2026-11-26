# Activitat 2.5 — Actualització del sistema ERP-CRM

## 1. Backup previ

Abans de fer cap canvi a Odoo, he realitzat una còpia de seguretat de la base de dades `miadb`, seguint el procediment explicat a la teoria del RA2.

Primer, he comprovat que la base de dades existia dins del contenidor de PostgreSQL amb la comanda següent:

```powershell
docker exec -it odoo24-db psql -U odoo -l
```

Després, he accedit al contenidor de PostgreSQL i un cop dins, he utilitzat `pg_dump` per generar la còpia de seguretat en format personalitzat.
![copiaSeguretat](img/a25_1.png)

Aquesta comanda exporta la base de dades `miadb` i guarda el resultat al fitxer `backup.dump`, dins del directori temporal del contenidor.

Quan ha acabat, he sortit del contenidor amb `exit` i he copiat el fitxer al meu ordinador mitjançant:

![copiarFitxer](img/a25_2.png)

Finalment, he comprovat que el fitxer s'havia copiat correctament.

He pogut verificar que el backup ocupava aproximadament **2,38 MB**, de manera que la còpia de seguretat s'ha generat correctament.


## 2. Actualitzar un mòdul ja instal·lat

Per realitzar aquesta part, he escollit el mòdul **Contactes**, ja que ja el tenia instal·lat de l'activitat anterior.

### 2.1. Crear dades abans de l'actualització

Abans d'actualitzar el mòdul, he creat dos contactes d'empresa per poder comprovar posteriorment que les dades es conservaven.

He introduït aquestes dades:
![dadesContactes](img/a25_4.png)
![dadesContactes](img/a25_5.png)
Un cop guardats, he comprovat que els dos contactes apareixien correctament al llistat de l'aplicació.

### 2.2. Actualitzar el mòdul Contactes

A continuació, he anat a l'apartat **Aplicacions** d'Odoo i he buscat el mòdul Contactes, he obert el menú dels tres punts que apareix a la fitxa del mòdul i he seleccionat l'opció **Actualitzar**.
![actualitzacio](img/a25_6.png)


### 2.3. Comprovar que les dades es conserven

Quan ha acabat l'actualització, he tornat a entrar a Contactes per comprovar que continuava funcionant correctament i he verificat que els dos registres creats anteriorment, Empresa Test 1 i Empresa Test 2, continuaven apareixent al llistat.
![comprovacio](img/a25_7.png)


## 3. Instal·lar un mòdul nou

Per comprovar que podia ampliar les funcionalitats d'Odoo sense afectar les que ja tenia instal·lades, he decidit instal·lar un mòdul nou, el de **Calendari**, que encara no tenia instal·lat.

Dins l'apartat Aplicacions l'he localitzat i després, he seleccionat l'opció **Activar**.

![nouModul](img/a25_8.png)

Quan ha finalitzat, he pogut accedir a l'aplicació des del menú principal d'Odoo.

![dadesContactes](img/a25_9.png)
He comprovat que Calendari s'obre correctament i mostra la vista setmanal.

### Comprovació de les funcionalitats anteriors
Després d'instal·lar Calendari, he tornat a entrar al mòdul Contactes per comprovar que continuava funcionant.

He verificat que el llistat encara contenia els cinc registres que tenia guardats: Administrator, Empresa Test 1, Empresa Test 2, Empresa de prova i My Company.
![comprovacioFinal](img/a25_10.png)

## 4. Reflexió

Actualitzar un mòdul consisteix a incorporar millores o correccions en una part concreta d'Odoo, sense canviar necessàriament la versió general del programa. En canvi, actualitzar la versió d'Odoo significa passar a una versió major, per exemple, de la 17 a la 18, i això pot comportar canvis en tot el sistema. Aquest procés pot provocar incompatibilitats amb alguns mòduls, errors o pèrdua de dades si no es fa be. Per evitar aquests problemes, abans de començar faria una còpia de seguretat de la base de dades i comprovaria la compatibilitat dels mòduls instal·lats. També seria recomanable provar l'actualització en un entorn de proves abans d'aplicar-la al sistema principal.