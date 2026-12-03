# Activitat 2.7 - Entorns de desenvolupament, proves i explotació
## 1. Crear els tres entorns
Per començar l'activitat, he utilitzat la base de dades d'Odoo que ja tenia creada anteriorment, anomenada `miadb`.

He entrat al gestor de bases de dades d'Odoo des de l'opció **Gestionar bases de datos**. Un cop dins, he utilitzat l'opció **Duplicate** per fer dues còpies més de la base de dades original i crear els tres entorns que demana l'activitat.
![miadb](img/a27_1.png)

He creat les bases de dades següents:

- **empresa_PROD:** és l'entorn de producció, on es troba la versió que s'utilitzaria de manera real.
- **empresa_PRE:** és l'entorn de preproducció, on puc comprovar els canvis abans d'aplicar-los a producció.
- **empresa_DEV:** és l'entorn de desenvolupament, on puc provar mòduls i configuracions noves sense afectar els altres entorns.

Per fer les còpies, he seleccionat `miadb` com a base de dades original i he introduït el nom corresponent a cada nova base de dades.
![miadb](img/a27_2.png)
![empresa_prod](img/a27_4.png)
![empresa_pre](img/a27_5.png)
![empresa_dev](img/a27_7.png)


## 2. Provar un canvi a l'entorn de desenvolupament

Un cop creades les tres bases de dades, he començat a treballar a l'entorn de desenvolupament, `empresa_DEV`.

He entrat a Odoo amb el meu usuari administrador i he accedit a l'apartat Aplicacions. Allà he buscat el mòdul Projecte i l'he instal·lat.

Quan ha acabat la instal·lació, he entrat al mòdul i he comprovat que funcionava correctament. He pogut accedir a la pantalla principal de Projecte, on es poden organitzar i gestionar projectes i tasques.
![proyecto](img/a27_8.png)
![proyecto](img/a27_9.png)

## 3. Passar el canvi a preproducció i, finalment, a producció

Després de comprovar que el mòdul funcionava a **empresa_DEV**, he repetit el mateix procés a l'entorn de preproducció, **empresa_PRE**.
![proyecto](img/a27_10.png)
![proyecto](img/a27_11.png)

Finalment, he entrat a l'entorn de producció, `empresa_PROD`, i he tornat a instal·lar el mateix mòdul. 
![proyecto](img/a27_12.png)
![proyecto](img/a27_13.png)

Amb aquest ordre he pogut comprovar que el mateix canvi es pot provar primer en un entorn de desenvolupament, després en un de preproducció i, finalment, aplicar-lo a producció.

## 4. Reflexió

Treballar amb tres entorns diferents permet provar els canvis abans d'aplicar-los a la base de dades que s'utilitza realment. D'aquesta manera, puc detectar possibles errors sense afectar les dades ni el funcionament de l'empresa. Per exemple, si instal·lo un mòdul que provoca un error, el puc detectar primer a DEV i evitar que arribi a producció. A més, amb PRE puc fer una última comprovació abans d'aplicar el canvi definitiu. Per això, considero que seguir l'ordre DEV → PRE → PROD és una manera més segura i organitzada de treballar.