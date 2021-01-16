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

<del>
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
</del>

Um das Verbindungsproblem zu beheben kann man in /etc/network/interfaces __br-ex__ ergänzen und enp2s0 daran anpassen (angelehnt an [hier](https://docs.openstack.org/newton/admin-guide/networking-config-agents.html))

    #loopback
    auto lo
    iface lo inet loopback
    
    ## External bridge
    auto br-ex
    iface br-ex inet dhcp
     
    #External network interface: enp2s0
    auto enp2s0
    #allow-hotplug enp2s0
    iface enp2s0 inet manual
    up ifconfig $IFACE 0.0.0.0 up
    up ip link set $IFACE promisc on
    down ip link set $IFACE promisc off
    down ifconfig $IFACE down
    
    #eno1
    auto eno1
    iface eno1 inet static
    address 10.0.42.200
    netmask 255.255.255.0


Dadurch die Änderungen kommt es nach der Konfiguration von OVS nicht mehr zu Verbindungsprobleme.

<del>
Jetzt bricht das Deployment jedoch leider bei dem Task:

    TASK [neutron : Running Neutron bootstrap container] ************************************************
    task path: /home/lyd/Dokumente/Studium/VSPrak/OS_DEPLOYMENT/OSdeployment/share/kolla-ansible/ansible/roles/neutron/tasks/bootstrap_service.yml:2
    <wally200.cit.tu-berlin.de> ESTABLISH SSH CONNECTION FOR USER: lisa
    <wally200.cit.tu-berlin.de> SSH: EXEC ssh -vvv -C -o ControlMaster=auto -o ControlPersist=60s -o StrictHostKeyChecking=no -o 'IdentityFile="/home/lyd/.ssh/lyd"' -o KbdInteractiveAuthentication=no -o PreferredAuthentications=gssapi-with-mic,gssapi-keyex,hostbased,publickey -o PasswordAuthentication=no -o 'User="lisa"' -o ConnectTimeout=10 -o ControlPath=/home/lyd/.ansible/cp/7f39d11025 wally200.cit.tu-berlin.de '/bin/sh -c '"'"'echo ~lisa && sleep 0'"'"''
    <wally200.cit.tu-berlin.de> (0, b'/home/lisa\n', b'OpenSSH_8.2p1 Ubuntu-4ubuntu0.1, OpenSSL 1.1.1f  31 Mar 2020\r\ndebug1: Reading configuration data /etc/ssh/ssh_config\r\ndebug1: /etc/ssh/ssh_config line 19: include /etc/ssh/ssh_config.d/*.conf matched no files\r\ndebug1: /etc/ssh/ssh_config line 21: Applying options for *\r\ndebug1: auto-mux: Trying existing master\r\ndebug2: fd 3 setting O_NONBLOCK\r\ndebug2: mux_client_hello_exchange: master version 4\r\ndebug3: mux_client_forwards: request forwardings: 0 local, 0 remote\r\ndebug3: mux_client_request_session: entering\r\ndebug3: mux_client_request_alive: entering\r\ndebug3: mux_client_request_alive: done pid = 45857\r\ndebug3: mux_client_request_session: session request sent\r\ndebug3: mux_client_read_packet: read header failed: Broken pipe\r\ndebug2: Received exit status from master 0\r\n')
    <wally200.cit.tu-berlin.de> ESTABLISH SSH CONNECTION FOR USER: lisa
    <wally200.cit.tu-berlin.de> SSH: EXEC ssh -vvv -C -o ControlMaster=auto -o ControlPersist=60s -o StrictHostKeyChecking=no -o 'IdentityFile="/home/lyd/.ssh/lyd"' -o KbdInteractiveAuthentication=no -o PreferredAuthentications=gssapi-with-mic,gssapi-keyex,hostbased,publickey -o PasswordAuthentication=no -o 'User="lisa"' -o ConnectTimeout=10 -o ControlPath=/home/lyd/.ansible/cp/7f39d11025 wally200.cit.tu-berlin.de '/bin/sh -c '"'"'( umask 77 && mkdir -p "` echo /home/lisa/.ansible/tmp `"&& mkdir "` echo /home/lisa/.ansible/tmp/ansible-tmp-1610636526.917934-45879-49576481350084 `" && echo ansible-tmp-1610636526.917934-45879-49576481350084="` echo /home/lisa/.ansible/tmp/ansible-tmp-1610636526.917934-45879-49576481350084 `" ) && sleep 0'"'"''
    <wally200.cit.tu-berlin.de> (0, b'ansible-tmp-1610636526.917934-45879-49576481350084=/home/lisa/.ansible/tmp/ansible-tmp-1610636526.917934-45879-49576481350084\n', b'OpenSSH_8.2p1 Ubuntu-4ubuntu0.1, OpenSSL 1.1.1f  31 Mar 2020\r\ndebug1: Reading configuration data /etc/ssh/ssh_config\r\ndebug1: /etc/ssh/ssh_config line 19: include /etc/ssh/ssh_config.d/*.conf matched no files\r\ndebug1: /etc/ssh/ssh_config line 21: Applying options for *\r\ndebug1: auto-mux: Trying existing master\r\ndebug2: fd 3 setting O_NONBLOCK\r\ndebug2: mux_client_hello_exchange: master version 4\r\ndebug3: mux_client_forwards: request forwardings: 0 local, 0 remote\r\ndebug3: mux_client_request_session: entering\r\ndebug3: mux_client_request_alive: entering\r\ndebug3: mux_client_request_alive: done pid = 45857\r\ndebug3: mux_client_request_session: session request sent\r\ndebug3: mux_client_read_packet: read header failed: Broken pipe\r\ndebug2: Received exit status from master 0\r\n')
    Using module file /home/lyd/Dokumente/Studium/VSPrak/OS_DEPLOYMENT/OSdeployment/share/kolla-ansible/ansible/library/kolla_docker.py
    <wally200.cit.tu-berlin.de> PUT /home/lyd/.ansible/tmp/ansible-local-39140mbirxp7h/tmp8nfu9ydc TO /home/lisa/.ansible/tmp/ansible-tmp-1610636526.917934-45879-49576481350084/AnsiballZ_kolla_docker.py
    <wally200.cit.tu-berlin.de> SSH: EXEC sftp -b - -vvv -C -o ControlMaster=auto -o ControlPersist=60s -o StrictHostKeyChecking=no -o 'IdentityFile="/home/lyd/.ssh/lyd"' -o KbdInteractiveAuthentication=no -o PreferredAuthentications=gssapi-with-mic,gssapi-keyex,hostbased,publickey -o PasswordAuthentication=no -o 'User="lisa"' -o ConnectTimeout=10 -o ControlPath=/home/lyd/.ansible/cp/7f39d11025 '[wally200.cit.tu-berlin.de]'
    <wally200.cit.tu-berlin.de> (0, b'sftp> put /home/lyd/.ansible/tmp/ansible-local-39140mbirxp7h/tmp8nfu9ydc /home/lisa/.ansible/tmp/ansible-tmp-1610636526.917934-45879-49576481350084/AnsiballZ_kolla_docker.py\n', b'OpenSSH_8.2p1 Ubuntu-4ubuntu0.1, OpenSSL 1.1.1f  31 Mar 2020\r\ndebug1: Reading configuration data /etc/ssh/ssh_config\r\ndebug1: /etc/ssh/ssh_config line 19: include /etc/ssh/ssh_config.d/*.conf matched no files\r\ndebug1: /etc/ssh/ssh_config line 21: Applying options for *\r\ndebug1: auto-mux: Trying existing master\r\ndebug2: fd 3 setting O_NONBLOCK\r\ndebug2: mux_client_hello_exchange: master version 4\r\ndebug3: mux_client_forwards: request forwardings: 0 local, 0 remote\r\ndebug3: mux_client_request_session: entering\r\ndebug3: mux_client_request_alive: entering\r\ndebug3: mux_client_request_alive: done pid = 45857\r\ndebug3: mux_client_request_session: session request sent\r\ndebug2: Remote version: 3\r\ndebug2: Server supports extension "posix-rename@openssh.com" revision 1\r\ndebug2: Server supports extension "statvfs@openssh.com" revision 2\r\ndebug2: Server supports extension "fstatvfs@openssh.com" revision 2\r\ndebug2: Server supports extension "hardlink@openssh.com" revision 1\r\ndebug2: Server supports extension "fsync@openssh.com" revision 1\r\ndebug3: Sent message fd 3 T:16 I:1\r\ndebug3: SSH_FXP_REALPATH . -> /home/lisa size 0\r\ndebug3: Looking up /home/lyd/.ansible/tmp/ansible-local-39140mbirxp7h/tmp8nfu9ydc\r\ndebug3: Sent message fd 3 T:17 I:2\r\ndebug3: Received stat reply T:101 I:2\r\ndebug1: Couldn\'t stat remote file: No such file or directory\r\ndebug3: Sent message SSH2_FXP_OPEN I:3 P:/home/lisa/.ansible/tmp/ansible-tmp-1610636526.917934-45879-49576481350084/AnsiballZ_kolla_docker.py\r\ndebug3: Sent message SSH2_FXP_WRITE I:4 O:0 S:32768\r\ndebug3: SSH2_FXP_STATUS 0\r\ndebug3: In write loop, ack for 4 32768 bytes at 0\r\ndebug3: Sent message SSH2_FXP_WRITE I:5 O:32768 S:32768\r\ndebug3: Sent message SSH2_FXP_WRITE I:6 O:65536 S:32768\r\ndebug3: Sent message SSH2_FXP_WRITE I:7 O:98304 S:26643\r\ndebug3: SSH2_FXP_STATUS 0\r\ndebug3: In write loop, ack for 5 32768 bytes at 32768\r\ndebug3: SSH2_FXP_STATUS 0\r\ndebug3: In write loop, ack for 6 32768 bytes at 65536\r\ndebug3: SSH2_FXP_STATUS 0\r\ndebug3: In write loop, ack for 7 26643 bytes at 98304\r\ndebug3: Sent message SSH2_FXP_CLOSE I:4\r\ndebug3: SSH2_FXP_STATUS 0\r\ndebug3: mux_client_read_packet: read header failed: Broken pipe\r\ndebug2: Received exit status from master 0\r\n')
    <wally200.cit.tu-berlin.de> ESTABLISH SSH CONNECTION FOR USER: lisa
    <wally200.cit.tu-berlin.de> SSH: EXEC ssh -vvv -C -o ControlMaster=auto -o ControlPersist=60s -o StrictHostKeyChecking=no -o 'IdentityFile="/home/lyd/.ssh/lyd"' -o KbdInteractiveAuthentication=no -o PreferredAuthentications=gssapi-with-mic,gssapi-keyex,hostbased,publickey -o PasswordAuthentication=no -o 'User="lisa"' -o ConnectTimeout=10 -o ControlPath=/home/lyd/.ansible/cp/7f39d11025 wally200.cit.tu-berlin.de '/bin/sh -c '"'"'chmod u+x /home/lisa/.ansible/tmp/ansible-tmp-1610636526.917934-45879-49576481350084/ /home/lisa/.ansible/tmp/ansible-tmp-1610636526.917934-45879-49576481350084/AnsiballZ_kolla_docker.py && sleep 0'"'"''
    <wally200.cit.tu-berlin.de> (0, b'', b'OpenSSH_8.2p1 Ubuntu-4ubuntu0.1, OpenSSL 1.1.1f  31 Mar 2020\r\ndebug1: Reading configuration data /etc/ssh/ssh_config\r\ndebug1: /etc/ssh/ssh_config line 19: include /etc/ssh/ssh_config.d/*.conf matched no files\r\ndebug1: /etc/ssh/ssh_config line 21: Applying options for *\r\ndebug1: auto-mux: Trying existing master\r\ndebug2: fd 3 setting O_NONBLOCK\r\ndebug2: mux_client_hello_exchange: master version 4\r\ndebug3: mux_client_forwards: request forwardings: 0 local, 0 remote\r\ndebug3: mux_client_request_session: entering\r\ndebug3: mux_client_request_alive: entering\r\ndebug3: mux_client_request_alive: done pid = 45857\r\ndebug3: mux_client_request_session: session request sent\r\ndebug3: mux_client_read_packet: read header failed: Broken pipe\r\ndebug2: Received exit status from master 0\r\n')
    <wally200.cit.tu-berlin.de> ESTABLISH SSH CONNECTION FOR USER: lisa
    <wally200.cit.tu-berlin.de> SSH: EXEC ssh -vvv -C -o ControlMaster=auto -o ControlPersist=60s -o StrictHostKeyChecking=no -o 'IdentityFile="/home/lyd/.ssh/lyd"' -o KbdInteractiveAuthentication=no -o PreferredAuthentications=gssapi-with-mic,gssapi-keyex,hostbased,publickey -o PasswordAuthentication=no -o 'User="lisa"' -o ConnectTimeout=10 -o ControlPath=/home/lyd/.ansible/cp/7f39d11025 -tt wally200.cit.tu-berlin.de '/bin/sh -c '"'"'sudo -H -S -n  -u root /bin/sh -c '"'"'"'"'"'"'"'"'echo BECOME-SUCCESS-ecpgafoklnicicyikdrtpwekcqubbmaq ; /usr/bin/python3 /home/lisa/.ansible/tmp/ansible-tmp-1610636526.917934-45879-49576481350084/AnsiballZ_kolla_docker.py'"'"'"'"'"'"'"'"' && sleep 0'"'"''
    Escalation succeeded
    <wally200.cit.tu-berlin.de> (1, b'\r\n{"changed": true, "msg": "Container exited with non-zero return code 2", "rc": 2, "stdout": "", "stderr": "+ sudo -E kolla_set_configs\\nINFO:__main__:Loading config file at /var/lib/kolla/config_files/config.json\\nERROR:__main__:Unexpected error:\\nTraceback (most recent call last):\\n  File \\"/usr/local/bin/kolla_set_configs\\", line 421, in main\\n    config = load_config()\\n  File \\"/usr/local/bin/kolla_set_configs\\", line 303, in load_config\\n    config = load_from_file()\\n  File \\"/usr/local/bin/kolla_set_configs\\", line 291, in load_from_file\\n    with open(config_file) as f:\\nFileNotFoundError: [Errno 2] No such file or directory: \'/var/lib/kolla/config_files/config.json\'\\n", "failed": true, "invocation": {"module_args": {"auth_email": null, "auth_password": null, "auth_registry": null, "auth_username": null, "environment": {"KOLLA_CONFIG_STRATEGY": "COPY_ALWAYS", "KOLLA_BOOTSTRAP": null, "NEUTRON_BOOTSTRAP_SERVICES": "", "KOLLA_SERVICE_NAME": "bootstrap-neutron"}, "restart_policy": "no", "restart_retries": 10, "graceful_timeout": 10, "client_timeout": 120, "action": "start_container", "detach": false, "image": "kolla/ubuntu-binary-neutron-server:victoria", "labels": {"BOOTSTRAP": null}, "name": "bootstrap_neutron", "volumes": ["/etc/kolla/neutron-server/:/var/lib/kolla/config_files/:ro", "/etc/localtime:/etc/localtime:ro", "/etc/timezone:/etc/timezone:ro", "kolla_logs:/var/log/kolla/", ""], "api_version": "auto", "cap_add": [], "security_opt": [], "privileged": false, "remove_on_exit": true, "state": "running", "tls_verify": false, "dimensions": {}, "tty": false, "ignore_missing": false, "command": null, "healthcheck": null, "tls_cert": null, "tls_key": null, "tls_cacert": null, "volumes_from": null}}, "warnings": ["The value False (type bool) in a string field was converted to \'False\' (type string). If this does not look like what you expect, quote the entire value to ensure it does not change."]}\r\n', b'OpenSSH_8.2p1 Ubuntu-4ubuntu0.1, OpenSSL 1.1.1f  31 Mar 2020\r\ndebug1: Reading configuration data /etc/ssh/ssh_config\r\ndebug1: /etc/ssh/ssh_config line 19: include /etc/ssh/ssh_config.d/*.conf matched no files\r\ndebug1: /etc/ssh/ssh_config line 21: Applying options for *\r\ndebug1: auto-mux: Trying existing master\r\ndebug2: fd 3 setting O_NONBLOCK\r\ndebug2: mux_client_hello_exchange: master version 4\r\ndebug3: mux_client_forwards: request forwardings: 0 local, 0 remote\r\ndebug3: mux_client_request_session: entering\r\ndebug3: mux_client_request_alive: entering\r\ndebug3: mux_client_request_alive: done pid = 45857\r\ndebug3: mux_client_request_session: session request sent\r\ndebug3: mux_client_read_packet: read header failed: Broken pipe\r\ndebug2: Received exit status from master 1\r\nShared connection to wally200.cit.tu-berlin.de closed.\r\n')
    <wally200.cit.tu-berlin.de> Failed to connect to the host via ssh: OpenSSH_8.2p1 Ubuntu-4ubuntu0.1, OpenSSL 1.1.1f  31 Mar 2020
    debug1: Reading configuration data /etc/ssh/ssh_config
    debug1: /etc/ssh/ssh_config line 19: include /etc/ssh/ssh_config.d/*.conf matched no files
    debug1: /etc/ssh/ssh_config line 21: Applying options for *
    debug1: auto-mux: Trying existing master
    debug2: fd 3 setting O_NONBLOCK
    debug2: mux_client_hello_exchange: master version 4
    debug3: mux_client_forwards: request forwardings: 0 local, 0 remote
    debug3: mux_client_request_session: entering
    debug3: mux_client_request_alive: entering
    debug3: mux_client_request_alive: done pid = 45857
    debug3: mux_client_request_session: session request sent
    debug3: mux_client_read_packet: read header failed: Broken pipe
    debug2: Received exit status from master 1
    Shared connection to wally200.cit.tu-berlin.de closed.
    <wally200.cit.tu-berlin.de> ESTABLISH SSH CONNECTION FOR USER: lisa
    <wally200.cit.tu-berlin.de> SSH: EXEC ssh -vvv -C -o ControlMaster=auto -o ControlPersist=60s -o StrictHostKeyChecking=no -o 'IdentityFile="/home/lyd/.ssh/lyd"' -o KbdInteractiveAuthentication=no -o PreferredAuthentications=gssapi-with-mic,gssapi-keyex,hostbased,publickey -o PasswordAuthentication=no -o 'User="lisa"' -o ConnectTimeout=10 -o ControlPath=/home/lyd/.ansible/cp/7f39d11025 wally200.cit.tu-berlin.de '/bin/sh -c '"'"'rm -f -r /home/lisa/.ansible/tmp/ansible-tmp-1610636526.917934-45879-49576481350084/ > /dev/null 2>&1 && sleep 0'"'"''
    <wally200.cit.tu-berlin.de> (0, b'', b'OpenSSH_8.2p1 Ubuntu-4ubuntu0.1, OpenSSL 1.1.1f  31 Mar 2020\r\ndebug1: Reading configuration data /etc/ssh/ssh_config\r\ndebug1: /etc/ssh/ssh_config line 19: include /etc/ssh/ssh_config.d/*.conf matched no files\r\ndebug1: /etc/ssh/ssh_config line 21: Applying options for *\r\ndebug1: auto-mux: Trying existing master\r\ndebug2: fd 3 setting O_NONBLOCK\r\ndebug2: mux_client_hello_exchange: master version 4\r\ndebug3: mux_client_forwards: request forwardings: 0 local, 0 remote\r\ndebug3: mux_client_request_session: entering\r\ndebug3: mux_client_request_alive: entering\r\ndebug3: mux_client_request_alive: done pid = 45857\r\ndebug3: mux_client_request_session: session request sent\r\ndebug3: mux_client_read_packet: read header failed: Broken pipe\r\ndebug2: Received exit status from master 0\r\n')
    fatal: [wally198.cit.tu-berlin.de -> wally200.cit.tu-berlin.de]: FAILED! => {
        "changed": true,
        "invocation": {
    	"module_args": {
    	    "action": "start_container",
    	    "api_version": "auto",
    	    "auth_email": null,
    	    "auth_password": null,
    	    "auth_registry": null,
    	    "auth_username": null,
    	    "cap_add": [],
    	    "client_timeout": 120,
    	    "command": null,
    	    "detach": false,
    	    "dimensions": {},
    	    "environment": {
    		"KOLLA_BOOTSTRAP": null,
    		"KOLLA_CONFIG_STRATEGY": "COPY_ALWAYS",
    		"KOLLA_SERVICE_NAME": "bootstrap-neutron",
    		"NEUTRON_BOOTSTRAP_SERVICES": ""
    	    },
    	    "graceful_timeout": 10,
    	    "healthcheck": null,
    	    "ignore_missing": false,
    	    "image": "kolla/ubuntu-binary-neutron-server:victoria",
    	    "labels": {
    		"BOOTSTRAP": null
    	    },
    	    "name": "bootstrap_neutron",
    	    "privileged": false,
    	    "remove_on_exit": true,
    	    "restart_policy": "no",
    	    "restart_retries": 10,
    	    "security_opt": [],
    	    "state": "running",
    	    "tls_cacert": null,
    	    "tls_cert": null,
    	    "tls_key": null,
    	    "tls_verify": false,
    	    "tty": false,
    	    "volumes": [
    		"/etc/kolla/neutron-server/:/var/lib/kolla/config_files/:ro",
    		"/etc/localtime:/etc/localtime:ro",
    		"/etc/timezone:/etc/timezone:ro",
    		"kolla_logs:/var/log/kolla/",
    		""
    	    ],
    	    "volumes_from": null
    	}
        },
        "msg": "Container exited with non-zero return code 2",
        "rc": 2,
        "stderr": "+ sudo -E kolla_set_configs\nINFO:__main__:Loading config file at /var/lib/kolla/config_files/config.json\nERROR:__main__:Unexpected error:\nTraceback (most recent call last):\n  File \"/usr/local/bin/kolla_set_configs\", line 421, in main\n    config = load_config()\n  File \"/usr/local/bin/kolla_set_configs\", line 303, in load_config\n    config = load_from_file()\n  File \"/usr/local/bin/kolla_set_configs\", line 291, in load_from_file\n    with open(config_file) as f:\nFileNotFoundError: [Errno 2] No such file or directory: '/var/lib/kolla/config_files/config.json'\n",
        "stderr_lines": [
    	"+ sudo -E kolla_set_configs",
    	"INFO:__main__:Loading config file at /var/lib/kolla/config_files/config.json",
    	"ERROR:__main__:Unexpected error:",
    	"Traceback (most recent call last):",
    	"  File \"/usr/local/bin/kolla_set_configs\", line 421, in main",
    	"    config = load_config()",
    	"  File \"/usr/local/bin/kolla_set_configs\", line 303, in load_config",
    	"    config = load_from_file()",
    	"  File \"/usr/local/bin/kolla_set_configs\", line 291, in load_from_file",
    	"    with open(config_file) as f:",
    	"FileNotFoundError: [Errno 2] No such file or directory: '/var/lib/kolla/config_files/config.json'"
        ],
        "stdout": "",
        "stdout_lines": []
    }
   
Nach diesem Fehler können die Änderungen ganz einfach rückgängig gemacht werden durch

    $ kolla-ansible destroy -i ./multinode --yes-i-really-really-mean-it

Ein nächster Deploymentversuch ist dann direkt wieder möglich.

__Lösungsansätze:__

* Andere Kolla-Version nutzen
    * 10.2.0 läuft bei mir nicht (keine Kompatibilität mit focal fossa) und hängt sich am Anfang des Deployments auf
    * 9.3 wirft einen anderen Fehler vorher, der den Deploymentprozess jedoch nicht zum Abbruch bringt und bricht dann mit dem selben Fehler ab
* neutron-Role kontrollieren --> noch nichts gefunden, was den Fehler hätte auslösen können
* inventory kontrollieren --> dito

</del>

__Lösung:__
In global.yml muss explizit

> config_strategy: "COPY_ALWAYS"

angegeben werden, dann funktioniert das Deployment und läuft bis zum Ende durch.