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
Damit das Deployment funktioniert, müssen sowohl bootstrap-servers als auch precheck ohne Fehler durchlaufen.

_Die nötigen Dateien multinode und globals.yaml und ansible.cfg sind in KollaAnsible\_SetUp hinterlegt._

__AKTUELLER STAND:__ 
bootstrap-servers und precheck laufen ohne Fehler durch. 
Das Deployment sich stellt aktuell noch einen Fehler in __TASK [mariadb _ Check MariaDB service port liveness]__

>     TASK [mariadb : Check MariaDB service port liveness] ************************************************************************************************************************************
>     task path: /home/claas/openstack-install/share/kolla-ansible/ansible/roles/mariadb/tasks/lookup_cluster.yml:19
>     <localhost> ESTABLISH LOCAL CONNECTION FOR USER: lisa
>     localhost> EXEC /bin/sh -c 'echo ~lisa && sleep 0'
>     localhost> EXEC /bin/sh -c '( umask 77 && mkdir -p "` echo /home/lisa/.ansible/tmp `"&& mkdir "` echo /home/lisa/.ansible/tmp/ansible-tmp-1609973541.8822558-15159-23207200666847 `" && echo ansible-tmp-1609973541.8822558-15159-23207200666847="` echo /home/lisa/.ansible/tmp/ansible-tmp-1609973541.8822558-15159-23207200666847 `" ) && sleep 0'
>     sing module file /home/claas/openstack-install/lib/python3.6/site-packages/ansible/modules/utilities/logic/wait_for.py
>     localhost> PUT /home/lisa/.ansible/tmp/ansible-local-79673orj1i3x/tmpr1ixc9fr TO /home/lisa/.ansible/tmp/ansible-tmp-1609973541.8822558-15159-23207200666847/AnsiballZ_wait_for.py
>     localhost> EXEC /bin/sh -c 'chmod u+x /home/lisa/.ansible/tmp/ansible-tmp-1609973541.8822558-15159-23207200666847/ /home/lisa/.ansible/tmp/ansible-tmp-1609973541.8822558-15159-23207200666847/AnsiballZ_wait_for.py && sleep 0'
>     localhost> EXEC /bin/sh -c 'sudo -H -S -n  -u root /bin/sh -c '"'"'echo BECOME-SUCCESS-mcuhiwruieuwimyfwgcbjnzykronxicb ; /usr/bin/python3 /home/lisa/.ansible/tmp/ansible-tmp-1609973541.8822558-15159-23207200666847/AnsiballZ_wait_for.py'"'"' && sleep 0'
>     localhost> EXEC /bin/sh -c 'rm -f -r /home/lisa/.ansible/tmp/ansible-tmp-1609973541.8822558-15159-23207200666847/ > /dev/null 2>&1 && sleep 0'
>     atal: [localhost]: FAILED! => {
>        "changed": false,
>        "elapsed": 10,
>        "invocation": {
>            "module_args": {
>                "active_connection_states": [
>                    "ESTABLISHED",
>                    "FIN_WAIT1",
>                    "FIN_WAIT2",
>                    "SYN_RECV",
>                    "SYN_SENT",
>                    "TIME_WAIT"
>                ],
>                "connect_timeout": 1,
>                "delay": 0,
>                "exclude_hosts": null,
>                "host": "10.0.42.200",
>                "msg": null,
>                "path": null,
>                "port": 3306,
>                "search_regex": "MariaDB",
>                "sleep": 1,
>                "state": "started",
>                "timeout": 10
>            }
>        },
>        "msg": "Timeout when waiting for search string MariaDB in 10.0.42.200:3306"
>     
>     ..ignoring


Deployment hängt aktuell noch auf bei __ASK [service-ks-register : neutron | Creating services]__

>     ASK [service-ks-register : neutron | Creating services] ********************************************************************************************************************************
>     ask path: /home/claas/openstack-install/share/kolla-ansible/ansible/roles/service-ks-register/tasks/main.yml:3
>     localhost> ESTABLISH LOCAL CONNECTION FOR USER: lisa
>     localhost> EXEC /bin/sh -c 'echo ~lisa && sleep 0'
>     localhost> EXEC /bin/sh -c '( umask 77 && mkdir -p "` echo /home/lisa/.ansible/tmp `"&& mkdir "` echo /home/lisa/.ansible/tmp/ansible-tmp-1609974531.8202903-3842-58001495779842 `" && echo ansible-tmp-1609974531.8202903-3842-58001495779842="` echo /home/lisa/.ansible/tmp/ansible-tmp-1609974531.8202903-3842-58001495779842 `" ) && sleep 0'
>     sing module file /home/claas/openstack-install/share/kolla-ansible/ansible/library/kolla_toolbox.py
>     localhost> PUT /home/lisa/.ansible/tmp/ansible-local-79673orj1i3x/tmppxqjfels TO /home/lisa/.ansible/tmp/ansible-tmp-1609974531.8202903-3842-58001495779842/AnsiballZ_kolla_toolbox.py
>     localhost> EXEC /bin/sh -c 'chmod u+x /home/lisa/.ansible/tmp/ansible-tmp-1609974531.8202903-3842-58001495779842/ /home/lisa/.ansible/tmp/ansible-tmp-1609974531.8202903-3842-58001495779842/AnsiballZ_kolla_toolbox.py && sleep 0'


Wenn das Deployment hängen bleibt und der Server nicht mehr reagiert, wird durch das nicht komplett ausgeführte Deployment auch die Internetverbindung abgebrochen. Dies kann durch folgendes Vorgehen behoben werden:

In eine andere (NICHT CONTROLLER!)-Node ssh-en und ssh-Verbindung zum Deployment-Node aufbauen.
Auf dem Deployment-Nodei Docker neu installieren (dies führt dazu, dass alle laufenden Container geschlossen werden):

    $ sudo apt-get purge docker-ce docker-ce-cli containerd.io
    $ sudo rm -rf /var/lib/docker
    $ sudo apt-get install 'docker-ce=5:19.03.14~3-0~ubuntu-bionic' 'docker-ce-cli=5:19.03.14~3-0~ubuntu-bionic' containerd.io
    $ sudo reboot

Wie gewohnt in Deployment-Node ssh-en und altes Deployment entfernen:

    $ kolla-ansible destroy -i ./multinode --yes-i-really-really-mean-it

-> nächster Deployment-Versuch möglich
