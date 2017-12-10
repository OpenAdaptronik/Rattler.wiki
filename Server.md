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
### Install MariaDB
### MariaDB Config

## SSL Certs
### Install certbot
### Use certbot
### certbot Config

## Nginx
### Install Nginx
### Nginx Config

## Mail
### Install XYZ
### Configure XYZ