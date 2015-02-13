CentOS 7
----
* VirtualBox 4.2.18/Neu
* Name: CentOS 7 + Typ: Linux + Version: Red Hat (64-Bit) + Weiter
* 4096 MB + Weiter
* Festplatte erzeugen + Erzeugen
* VDI + Weiter
* feste Größe + Weiter
* D:\VirtualBox VMs\CentOS 7\CentOS_HDD.vdi + 8 GB + Erzeugen

Festplatte wird erzeugt. Installationsmedium (DVD) einlegen. Virtuelle Maschine über VirtualBox-Oberfläche starten und optisches Laufwerk über erscheinenden Dialog zuordnen. Installation mit <tt>I</tt> auswählen und bestätigen. Installtion startet. 

* Deutsch German + Weiter
* Installationsziel + Fertig
* Software-Auswahl + Server mit GUI + Fertig
* Netzwerk & Hostname + Hostname: vboxmini01 + Fertig
* Installation starten
* Root-Passwort + (2x Kennwort eingeben) + Fertig
* Benutzer erstellen + admin + (2x Kennwort eingeben) + Fertig
* Konfiguration fertigstellen
* Neustart (DVD wird aufgeworfen)
* Lizenz Information + Lesen + Ich akzeptiere... + Fertig
* Konfiguration fertigstellen

Anmeldung als "admin" und Assistent zur Desktop-Einrichtung durchlaufen. Über VirtualBox-Oberfläche die Installation der Gasterweiterung anstoßen/durchführen (siehe [hier](https://www.virtualbox.org/manual/ch04.html#idp54932560)). Netzerk über Desktop (oben rechts) aktivieren.

* Anwendungen/Hilfsprogramme/Terminal
* <tt>su -</tt> + <tt>vim /etc/sodoers.d/admin
* <tt>yum update</tt>

/etc/sodoers.d/admin
----
    admin    ALL=(ALL)    ALL

Java 7
----

Hadoop 2.6
----