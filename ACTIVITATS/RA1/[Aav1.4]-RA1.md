# Activitat 1.4 — Verificació dels requisits previs a la instal·lació

## ENUNCIAT

Al vostre ordinador (o a una màquina virtual / contenidor que tingueu preparat), comproveu i anoteu la informació següent:

S'ha dut a terme la verificació dels pré-requisits sobre el meu ordinador amb **Windows 10** utilitzant la consola de PowerShell per comprovar l'estat del sistema abans d'una possible implantació d'Odoo.

1. **Sistema operatiu i versió**
   `cat /etc/os-release` (Linux) o l'equivalent al vostre sistema.

2. **Versió de Python instal·lada**
   `python3 --version`

3. **PostgreSQL instal·lat i versió** (si no hi és, indiqueu-ho)
   `psql --version`

4. **Espai lliure en disc**
   `df -h`

5. **Disponibilitat dels ports que farà servir Odoo**
   * Port `5432` (PostgreSQL): `sudo lsof -i :5432` (o `netstat -ano | findstr 5432` a Windows)
   * Port `8069` (Odoo): `sudo lsof -i :8069` (o equivalent)

### Checklist

Ompliu aquesta taula amb els 5 punts anteriors:

| Requisit | Valor obtingut | Compleix (Sí/No) |
| :---- | :---- | :---- |
| Sistema operatiu | Windows 10 Pro (Versió 22H2 Compilació de SO 19045.2006) | Sí |
| Versió de Python | Redirigeix a Microsoft Store (requereix instal·lació) | No |
| PostgreSQL instal·lat/versió | No detectat (el sistema no reconeix "psql") | No |
| Espai lliure en disc | 80.44gb lliures al Disc C: (de 142.56 GB totals més o menys) | Sí |
| Port 5432 lliure | Lliure| Sí |
| Port 8069 lliure | LLiure | Sí |

Si algun requisit **no** es compleix, indiqueu quina acció caldria fer per solucionar-ho (sense necessitat d'arribar a instal·lar-ho encara).
<<<<<<< HEAD
* **Python:** Tot i que el sistema detecta la drecera, cal descarregar-lo i instal·lar-ho, afegint-lo a les variables d'entorn durant la instal·lació.
=======
* **Python:** Tot i que el sistema detecta la drecera, cal descarregar-lo i instal·lar-ho, afegint-lo a les variables d'entorn durant la instal·lació.
>>>>>>> ra1
* **Instal·lació de PostgreSQL** Com que no està al sistema, cal descarregar l'instal·lador oficial de PostgreSQL, instal·lar-lo i crear un usuari amb la seva respectiva contrasenya per gestionar les BD de l'ERP.
