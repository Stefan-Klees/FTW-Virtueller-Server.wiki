
## Fly the world - virtueller Server

Download und Installiere [Oracle VirtualBox](https://www.virtualbox.org/) 

[Donwload FTW Virtueller Server](https://drive.google.com/file/d/1lUtcd2y1CuA1XCPweC3izmLGG2SC-Fo2/view?usp=sharing)

### Passwörter für den Betrieb

MySql User: **ftw** Passwort: **geheim**

Linux (Mint) login User: **ftw** Passwort: **geheim**

Glassfish Admin login User: **admin** Passwort: **geheim**

## Vorbereitungen zum Betrieb

### Einträge in der Hosts Datei

#### Windows
**/Windows/System32/drivers/etc/hosts**

Beim Client folgenden Eintrag am Ende der Datei hinzufügen, ansonsten ist keine Verbindung zum virtuellen Server möglich.

IP Adresse des Virtuellen Servers ftw-virtualbox ftw-VirtualBox ftw-sim.de wwww.ftw-sim.de

**Beispiel:**

`192.168.0.65 ftw-virtualbox ftw-VirtualBox ftw-sim.de wwww.ftw-sim.de`

#### Linux

**/etc/hosts**

gleiches Verfahren wie unter Windows.


**Die Einträge für ftw-sim.de sind nur notwendig, wenn der Tracking-Client YAACARS zum Einsatz kommen sollte. Zum Ändern der Hosts Datei sind Administrator Berechtigungen notwendig.**


Nachdem der Server läuft und der Client eingerichtet ist, kann über den Browser auf die Portalseite des Virtuellen Servers zugegriffen werden. Link ist http://ftw-virtualbox oder http://ftw-VirtualBox.

![FTW-Portalseite](http://street68.de/dev/ftw-portal.png)