<img src="https://github.com/bobmin/majo/blob/master/MajoDemo/src/images/Symbol-Stop.png" width="64px" align="middle" hspace="10px"> Aktualisierung auf VirtualBox 4.3.22 war nötig für die Gasterweiterungen vom CentOS 7.

CentOS 7
----
* VirtualBox 4.3.22/Neu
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
* [Download JDK](http://www.oracle.com/technetwork/java/javase/downloads/jdk7-downloads-1880260.html)
* <tt>tar -xzvf jdk-7u75-linux-x64.tar.gz</tt>
* <tt>sudo mv /home/admin/jdk1.7.0_75 /usr/java</tt>
* <tt>sudo ln -s /usr/jdk1.7.0_75 /usr/java</tt>

Hadoop 2.6
----
* [Download HADOOP](https://hadoop.apache.org/releases.html)
* <tt>tar -xzvf hadoop-2.6.0.tar.gz</tt>
* <tt>sudo mv /home/admin/hadoop-2.6.0 /usr/java</tt>
* <tt>sudo ln -s /usr/hadoop-2.6.0 /usr/hadoop</tt>
