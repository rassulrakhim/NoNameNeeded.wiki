# Deployment

* Folge diesen Schritten: [Quick-Start-Guide] (https://docs.openstack.org/kolla-ansible/latest/user/quickstart.html)
* Aber gib eine Version an: ```pip install "kolla-ansible==11.0.0"```
* Und installiere außerdem: ```pip install python-openstackclient```
* Benutze die Konfigurationsdateien aus dem Repository unter KollaAnsible_SetUp
* führe keine ```kolla-ansible``` Kommandos selbst aus
* Um das Deployment durchzuführen, ist nicht mehr notwendig, als im Ordner Bootstrap ```./bootstrap.sh <username>``` auszuführen

# Network - SetUp

Für OpenStack ist es nötig, dass das zweite Netzwerk-Interface der Server konfiguriert wird.
Für die Konfiguration müssen folgende Dateien aktualisiert werden:
1. __/etc/netplan/01-netcfg.yaml__ sollte bereits auf allen Nodes existieren und beinhaltet das Netzwerkinterface _enp2s0_ für die Verbindung zum Internet. Das Interface bezieht seine IP via DHCP.

>     #This file describes the network interfaces available on your system
>     #For more information, see netplan(5).
>     network:
>       version: 2
>       renderer: networkd
>       ethernets:
>         enp2s0:
>           dhcp4: yes

2. __/etc/netplan/02-netplan.yaml__ muss neu erstellt werden und beinhaltet das Netzwerkinterface _eno1_ für die interne Kommunikation der Server-Nodes. Das Interface hat eine static IP, welche dem Muster _10.0.42.<Wally-Nummer>_ entspricht.

>     #BSP-Netzwerkkonfigartion für Wally199
>     #This file describes the network interfaces available on your system
>     #For more information, see netplan(5).
>     network:
>       version: 2
>       renderer: networkd
>       ethernets:
>         eno1:
>           dhcp4: no
>           addresses:
>             - 10.0.42.199/24

3. __/etc/network/interfaces__ beinhaltet Spezifikationen für alle Netzwerkinterfaces. Die Datei existiert bereits und es muss lediglich das neue Interface hinzugefügt werden.

>     #loopback
>     auto lo
>     iface lo inet loopback
>     
>     #enp2s0
>     auto enp2s0
>     allow-hotplug enp2s0
>     iface enp2s0 inet dhcp
>     
>     #eno1
>     auto eno1
>     iface eno1 inet static
>     address 10.0.42.199
>     netmask 255.255.255.0
>     #network 10.0.42.0
>     #broadcast 10.0.42.255
>     #gateway 10.0.42.1              

Zusätzlich müssen bei allen Servern ssh-keys ausgetauscht werden. OpenStack verlässt sich dabei darauf, dass der ssh-key **~/.ssh/id\_rsa** für die Kommunikation mit den anderen Servern existiert.

*Beispieldateien sind unter NetworkInterface\_Configuration zu finden.*


# Vorbereitung der Server

Auf allen genutzten Servern müssen zu deren Vorbereitung folgende Schritte durchgeführt werden:

    $ sudo apt install python3
    $ sudo apt install python3-pip
    $ sudo apt install python3-dev libffi-dev gcc libssl-dev
    $ pip install docker
    $ pip uninstall docker-py

Auf Grund des [Bugs] (https://bugs.launchpad.net/kolla-ansible/+bug/1907436) muss außerdem kontrolliert werden, dass die installierte Docker-Version kleiner als 20.10 ist. Dies kann herausgefunden werden durch:

    $ docker --version

Falls es sich um eine 20er Docker-Version handelt, muss diese deinstalliert werden und stattdessen eine ältere installiert werden. Dies kann durch die folgenden Befehle getan werden:

    $ sudo apt-get purge docker-ce docker-ce-cli containerd.io
    $ sudo rm -rf /var/lib/docker
    $ sudo apt-get install 'docker-ce=5:19.03.14~3-0~ubuntu-bionic' 'docker-ce-cli=5:19.03.14~3-0~ubuntu-bionic' containerd.io

# OpenStack-Deployment mit Kolla-Ansible

OpenStack kann mit Kolla-Ansible vergleichsweise einfach deployed werden. Der offizielle [Quick-Start-Guide] (https://docs.openstack.org/kolla-ansible/latest/user/quickstart.html) listet alle nötigen Schritte auf.
Das Deployment aus einem virtuellen Environment heraus ist zu empfehlen.
Damit das Deployment funktioniert, müssen sowohl bootstrap-servers als auch precheck ohne Fehler durchlaufen.

_Die nötigen Dateien multinode und globals.yaml und ansible.cfg sind in KollaAnsible\_SetUp hinterlegt.
In multinode müssen <USER_NAME> und <SSH_FILE_NAME> angepasst werden._

Allgemein ist zu empfehlen während des Deployments mindestens auf dem Controller-Node, wenn nicht auf allen eingeloggt zu sein und regelmäßig den Status der deployten Docker-Conatiner zu prüfen, damit eventuelle Fehler direkt behoben werden können. Da das Deployment in einem Task meist mehrere Versuche durchführt, einen bestimmten Container zu erreichen/starten, kann man teilweise den Fehler beheben ohne, dass das Deployment sich komplett aufhängt. Drei regelmäßig auftauchende Fehler seien hier erklärt:

__TASK [mariadb : Running MariaDB bootstrap container]__: Falls ein Manifest für den MariaDB-Bootstrap-Container nicht gefunden werden kann, dann konnte dies bis jetzt behoben werden durch:

1. Deployment aufräumen: 

>     $ kolla-ansible destroy -i ./multinode --yes-i-really-really-mean-it

2. Auf allen Hosts Docker stoppen
3. Auf allen Hosts Docker neu installieren:

>     $ sudo apt-get purge docker-ce docker-ce-cli containerd.io
>     $ sudo rm -rf /var/lib/docker
>     $ sudo apt-get install 'docker-ce=5:19.03.14~3-0~ubuntu-bionic' 'docker-ce-cli=5:19.03.14~3-0~ubuntu-bionic' containerd.io
>     $ sudo pip install docker==2.7.0

4. Auf allen Hosts Docker wieder starten
5. Deployment nochmal von vorne starten (inkl. neu aufgesetzem Venv, also wirklich alle Schrtte nochmal durchgehen).


__TASK [neutron : Running Neutron bootstrap container]__: Falls es in diesem Task zu dem Fehler "FileNotFoundError: [Errno 2] No such file or directory: '/var/lib/kolla/config_files/config.json'" kommt, dann scheint das daran zu liegen, dass kurz davor der Container openvswitch_db nicht richtig gestartet ist. In dem Fall kann man:

1. Deployment aufräumen: 

>     $ kolla-ansible destroy -i ./multinode --yes-i-really-really-mean-it

2. Deployment neu ausführen (hier muss nicht nochmal komplett von vorne mit einem neuen Venv gestartet werden)

>     $ kolla-ansible -i ./multinode deploy -vvvv

3. Während das Deployment läuft, ein Auge darauf haben, wann die OVS-Container gestartet werden. Sobald diese dran sind via  
   
>     $ docker ps

checken, ob alle Container healthy sind. Sobald einer nicht healthy/restarting ist:

>     $ docker logs <CONT_ID>

Hier wird wahrscheinlich am Ende der Logs stehen, dass es ein Problem mit einer PID-File gibt. In dem Fall einfach:

>     $ docker container stop <CONT_ID>
>     $ sudo mv <PID_FILE_PATH> something.txt
>     $ sudo mv something.txt <PID_FILE_PATH>
>     $ docker container start <CONT_NAME>

Der neu gestartete Container sollte die PID-File jetzt finden und relativ bald als healthy angezeigt werden. Wenn man direkt am Anfang des Tasks mitbekommt, dass der Contaienr ständig neu startet und nicht richtig läuft und das direkt so behandelt, dann ist der bis zu dem letzten Versuch des Tasks ihn zu erreichen healthy und man muss das Deployment nicht mal neu starten, sondern kann es einfach weiter durchlaufen lassen. Jetzt sollte die config-File in Neutron-Bootstrap auch gefunden werden können.

__TASK [mariadb : Check MariaDB service port liveness]__: Der Tasks ist bis jetzt nie richtig durchgelaufen. Dies scheint jedoch bis jetzt kein Problem für den Rest des Deployments darzustellen, ein paar Tasks später wird die port liveness von MariaDB nochmals gecheckt und da funktioniert dann alles. 
