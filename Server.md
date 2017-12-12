## Firewall
Eine Firewall um lediglich die Benötigten Ports nach außen freizugeben.

### Install firewalld
```bash
sudo apt-get update
sudo apt-get install firewalld
```

### firewalld Config
Web Zone erstellen und Konfigurieren
```bash
sudo firewall-cmd --permanent --new-zone=web
sudo firewall-cmd --permanent --zone=web --add-service=ssh
sudo firewall-cmd --permanent --zone=web --add-service=http
sudo firewall-cmd --permanent --zone=web --add-service=https
sudo firewall-cmd --reload
````

### Interfaces den Zonen zuweisen
```bash
sudo firewall-cmd --permanent --zone=trusted --change-interface=lo
sudo firewall-cmd --permanent --zone=web --change-interface=venet0
sudo firewall-cmd --permanent --zone=web --change-interface=venet0:0
sudo firewall-cmd --reload
```


#### Änderungen
Änderungen an der Firewall werden generell der aktuell laufenden Instanz hinzugefügt, jedoch werden diese bei einem Neustart nicht wieder hergestellt. Somit können Änderungen in der Aktuell laufenden Instanz getestet werden und bei Fehlern reicht ein Neustart des Servers aus. 
Damit die Änderungen persistent geschrieben werden muss man den Befehl `firewall-cmd --permanent`ausführen.

## Database
Als Datenbank soll MariaDB verwendet werden.

### Install MariaDB
```bash
sudo apt-get install software-properties-common
sudo apt-key adv --recv-keys --keyserver hkp://keyserver.ubuntu.com:80 0xF1656F24C74CD1D8
sudo add-apt-repository 'deb [arch=amd64,i386,ppc64el] http://ftp.hosteurope.de/mirror/mariadb.org/repo/10.2/ubuntu xenial main'
sudo apt-get update
sudo apt-get install mariadb-server
```
### MariaDB Config
MariaDB absichern mit dem Script
```bash
mysql_secure_installation
```
- Datenbankuser root ein neues Passwort geben
- Anonyme Dantenbankuser entfernen
- Remote Login entfernen
- Test Datenbank löschen
- Privilegien neu laden

### Datenbank anlegen
```mysql
CREATE DATABASE rattler CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
CREATE USER 'rattler'@'localhost' IDENTIFIED BY '<PASSWORT>';
GRANT ALL PRIVILEGES ON rattler.* TO 'rattler'@'localhost';
FLUSH PRIVILEGES;
```
## Memcached
### Installieren
```bash
sudo apt-get install memcached
```
## SSL Certs

### Install certbot

### Use certbot
### certbot Config

## Nginx
Nginx dient als ReverseProxy, damit nicht jede anfrage an das Django-Projekt weitergegeben werden.

### Install Nginx
[Anleitung](http://nginx.org/en/linux_packages.html#stable)

### Nginx Config

## Mail
### Install XYZ
### Configure XYZ