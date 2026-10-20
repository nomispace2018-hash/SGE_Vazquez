# Activitat 1.5 — Documentació d'operacions i incidències
MÒDUL: Desenvolupament d'aplicacions multiplataforma

## 1. Informe d'operacions realitzades

Redacteu un informe amb com a mínim **3 operacions** (les comprovacions fetes a l'activitat 1.4), seguint aquesta plantilla per a cadascuna:

### Operació 1: Verificació de la versió del sistema operatiu
* **Operació:** He comprovat el sistema operatiu i la versió instal·lada a la meva màquina local.
* **Comanda/acció executada:** He executat la utilitat `winver` amb "Win + R".
* **Resultat obtingut:** Windows 10 Pro (Versió 22H2, Compilació de SO 19045.2006).
* **Data:** 13/10/2026

### Operació 2: Comprovació de la disponibilitat dels ports xarxa (5432 i 8069)
* **Operació:** he inspeccionat els ports necessaris per a PostgreSQL (5432) i Odoo (8069) per assegurar que estan lliures.
* **Comanda/acció executada:** `netstat -ano | findstr 5432` i `netstat -ano | findstr 8069` a la PowerShell.
* **Resultat obtingut:** La comanda no va retornar cap procés que estiguès actiu, el que em va confirmar que els dos ports estan completament lliures i es poden utilitzar.
* **Data:** 13/10/2026
![Python error](/SGE_2627/ACTIVITATS/img/RA1%20Ac1.5/ports.png)

### Operació 3: Verificació de l'espai lliure en disc
* **Operació:** He comprovat la capacitat d'emmagatzematge disponible a la unitat principal (que es C:).
* **Comanda/acció executada:** `Get-PSDrive C` a la consola de PowerShell.
* **Resultat obtingut:** 80,44 GB lliures de capacitat al Disc C: (suficient per a la instal·lació).
* **Data:** 13/10/2026
![Python error](/SGE_2627/ACTIVITATS/img/RA1%20Ac1.5/getdrive.png)

## 2. Documentació d'una incidència

Documenteu **almenys una incidència** trobada durant les comprovacions de l'activitat 1.4 (p. ex. una versió de Python massa antiga, PostgreSQL no instal·lat, el port 5432 ocupat per un altre servei, espai en disc insuficient...).

### Incidència 1: Absència de Python i redirecció a Microsoft Store
* **Data i hora:** 20/10/2026 - 09:40h
* **Descripció del problema:** En intentar comprovar la versió de Python mitjançant la comanda `python --version`, el sistema no executa cap intèrpret sinó que obrir la drecera del sistema per redirigir-me a la Microsoft Store (el que indica que no està instal·lat).
* **Passos per reproduir-lo:**
  1. Obrim la consola de Windows PowerShell.
  2. Escrivim la comanda `python --version` i li donem a "Enter".
* **Missatge d'error obtingut:** 
  _Python s'ha trobat; executa sense arguments per instal·lar-la des del Microsoft Store o inhabilita aquesta drecera..._
* **Causa detectada:** El paquet oficial de Python no està instal·lat al sistema operatiu o no s'ha configurat correctament l'entorn d'execució.
* **Solució aplicada (o proposada):** 
  1. Descarreguem l'instal·lador oficial des de la web de Python.
  2. Executem l'instal·lador marcant obligatòriament la casella "Add python.exe to PATH" (afegir Python a les variables d'entorn automàticament) perquè Windows sàpiga on trobar-lo des de qualsevol terminal.
![Python error](/SGE_2627/ACTIVITATS/img/RA1%20Ac1.5/python.png)

---

### Incidència 2: Gestor de bases de dades (PostgreSQL) no instal·lat
Durant les comprovacions prèvies de l'activitat 1.4 es van detectar dos requisits no complets. A continuació es documenta la incidència relacionada amb l'absència del gestor de bases de dades PostgreSQL.

* **Data i hora:** 20/10/2026 - 09:59h
* **Descripció del problema:** Mentre verificaba el SGBD, el sistema no va reconéixer la comanda `psql`, indicant que PostgreSQL no està instal·lat o no s'ha afegit a les variables d'entorn (PATH) del meu Windows.
* **Passos per reproduir-lo:**
  1. Obrim la consola de Windows PowerShell.
  2. Executem la comanda `psql --version`.
* **Missatge d'error obtingut:** 
  _psql : El término 'psql' no se reconoce como nombre de un cmdlet, función, archivo de script o programa ejecutable._
* **Causa detectada:** El software de la base de dades PostgreSQL no està instal·lat en el sistema operatiu local.
* **Solució aplicada (o proposada):** 
  1. Descarreguem l'instal·lador oficial de PostgreSQL (versió 15 o superior) des de la seva pàgina web oficial.
  2. Executem l'instal·lador a Windows 10 configurant el port per defecte (`5432`).
  3. Creem l'usuari administrador (`postgres`) i li establim una contrasenya.
  4. Finalment, verifiquem que la ruta dels binaris de PostgreSQL (és a dir, la carpeta exacta on Windows té guardats els arxius principals que fan funcionar la base de dades, perquè així l'ordinador sàpiga on buscar-los i puguem fer servir el programa des de qualsevol finestra de comandes sense haver de buscar la ruta a mà) s'afegeix a les variables d'entorn del sistema per poder executar `psql` des de qualsevol terminal.
![Python error](/SGE_2627/ACTIVITATS/img/RA1%20Ac1.5/psql.png)

