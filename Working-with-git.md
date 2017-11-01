# Git installieren

## Linux
Für Linux distrubutionen ist es sinnvoll git über den jeweiligen Package Manager zu insallieren.
Bsp.: Unter Ubuntu `sudo apt-get install git`
Weitere Hinweise unter [https://git-scm.com/download/linux]

## Mac und Windows
Für Mac und Windows wird empfohlen, git unter [https://git-scm.com/download] runter zu laden und zu installieren.


# Configuration
## Globalen User Name
Setzen des Globalen Usernamen für git mit dem Befehl:
`git config --global user.name "<NAME>"`
## Globale User EMail
Setzen der Globalen E-MAil für git mit dem Befehl:
`git config --global user.email "<EMAIL>"`

# Repositories anlegen
## git init
`git init`
Legt ein leeres git Repository in das aktuelle Verzeichnis an.
`git init <ProjektName>`
Legt ein leeres git Repository in dem Verzeichnis `./<ProjektName>` an.

## git clone
`git clone <URL> (<LOKALPATH>)`
Lädt das git Repository `<URL>` in das Verzeichnis `<LOKALPATH>`.


# Änderungen vornehmen
## git status
`git status`
Zeigt alle aktuelle Änderungen an.

## git add
`git add <FILE>`
Fügt eine Datei/Änderrung dem aktuellen Stand hinzu.

## git rm
`git rm <FILE>`
Löscht die Datei aus dem Dateisystem und aus dem Stand.
`git rm --cached <FILE>`
Löscht die Datei lediglich aus dem Stand.

## git commit
`git commit -m "<MESSAGE>"`
Trägt die Änderungen (Stand) in das Repository ein.

##  git reset
`git reset <FILE>`
Nimmt die Änderung an einer Datei aus dem Stand, ohne die Datei selber zu verändern.
Um die Datei zurück auf ihren Ursprungszustand zu setzen, siehe `git checkout`

# Gruppierung von Commits (branching)
## git branch
`git branch`
Auflistung der lokalen Zweige.
`git branch -a`
Auflistung aller Zweige (Remote und Lokal)
`git branch <NAME>`
Legt einen neuen Zweig mit dem Namen `<NAME>` an.
`git branch -d <NAME>`
Löscht den Zweig mit dem Namen `<NAME>`.

## git checkout
`git checkout <NAME>`
Wechsel zu dem Zweig `<NAME>`
`git checkout <FILE>`
Die Datei wird auf den Zustand, der im aktuellen Zweig eingereicht worden ist, gebracht.

# Änderungen Synchronisieren
## git push
`git push (<REMOTE>) (<BRANCH>)`
Aktualisiert das `<REMOTE>` Repository.

## git pull
`git pull`

## git fetch
`git fetch --prune <REMOTE>`