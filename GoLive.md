```shell
# Zum root User wechseln
sudo -s
# In das Projekt Verzeichnis wechseln
cd /usr/share/nginx/rattler/
# Die virtuelle Umgebung aktivieren
source venv/bin/activate
# Die aktuellste Version laden
git pull
# Datenbank auf das neuste Schema wechseln
python manage.py migrate --settings rattler.settings.production
# Übersetzungen builden
python manage.py compilemessages --settings rattler.settings.production
# Statische Dateien sammeln
python manage.py collectstatic --settings rattler.settings.production
# Gunicorn neu starten
systemctl restart gunicorn
```