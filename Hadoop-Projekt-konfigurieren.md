Grundlagen
----
* http://hadoop.apache.org/docs/r2.6.0/
* http://glebche.appspot.com/static/hadoop-ecosystem/mapreduce-job-java.html
* http://www.programering.com/a/MjMxQDNwATE.html
* http://hortonworks.com/blog/install-hadoop-windows-hortonworks-data-platform-2-0/
* https://www.youtube.com/watch?v=VhxWig96dME&list=PLlGrh3fvMCMdihBMYL5_jIX2QsepUzDu2
* http://java.dzone.com/articles/how-setup-development

SSH-Login ohne Kennwort
----
Als "admin" am CentOS 7 anmelden.

* Anwendungen/Hilfsprogramme/Terminal
* <tt>ssh-keygen -t dsa -P '' -f ~/.ssh/id_dsa</tt>
* <tt>cat ~/.ssh/id_dsa.pub >> ~/.ssh/authorized_keys</tt>
* <tt>chmod 700 ~/.ssh</tt>
* <tt>chmod 600 ~/.ssh/authorized_keys</tt>
* ([weitere Details: SecuringSSH](http://wiki.centos.org/HowTos/Network/SecuringSSH))

Hadoop starten
----
* <tt>cd /usr/hadoop</tt>
* <tt>./sbin/start-dfs.sh</tt> (später mit <tt>./sbin/stop-dfs.sh</tt> beenden)
* einmal <tt>./bin/hdfs namenode -format</tt> ausführen
* <tt>./bin/hdfs dfs -mkdir /user</tt>
* <tt>./bin/hdfs dfs -mkdir /user/majo</tt>
* mit <tt>./bin/hdfs dfs -ls /</tt> die Verzeichnisanlage kontrollieren

Eclipse vorbereiten
----
* unter `/usr/hadoop` folgende Dateien suchen und in gemeinsamen Ordner kopieren: `hadoop-common-2.6.0.jar`, `hadoop-common-2.6.0-sources.jar`, `hadoop-mapreduce-client-core-2.6.0.jar`, `hadoop-mapreduce-client-core-2.6.0-sources.jar`
* im Eclipse: Window/Preferences/Java/Build Path/User Libraries/New...
* User library name: Hadoop
* Add External JARs...
* hadoop-common + hadoop-mapreduce-client-core hinzufügen (ohne "sources")
* neue Einträge öffnen + "Source attachment" wählen + Edit...
* External location + External File... 

Projekt anlegen
----
* Window/Open Perspective/Other...
* Git Repository Exploring + OK
* `majo` in Git Repositories wählen + Import Projects... (über Kontextmenü)
* Import existing Projects + Next
* [MajoMapReduce](https://github.com/bobmin/majo) auswählen + Finish