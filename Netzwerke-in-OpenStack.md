# Netzwerke in OpenStack

## Automatisierung via shell-Scripts

Die Einrichtung des Netzwerkzugriffs wurde von Alexander in drei Shellscripts automatisiert. Voraussetzung dafür, dass die durchlaufen ist, dass wally200 unser Controller-Node ist. __iptables-magic.sh__ muss dann auf wally200 ausgeführt werden und __create-ext-network.sh__ muss von einer Maschine, auf der die OpenStack CLI (evtl also lokal auf dem Deployment-Host mit Zugang zum VPN) ausgeführt werden.

Als Vorbild für Netzwerke anderer Nutzer kann das admin-Netzwerk _admin-net_ genutzt werden, welches durch die Scripte erstellt wird. Die VMs müssen dann immer an das entsprechende Netzwerk des Nutzers gekoppelt sein. Für die ssh-Erreichbarkeit müssen floating-IPs alloziert werden, welche dann den entspechenden VMs zugewiesen werden. Als Vorbild-VM kann _TEST_ im admin-User genutzt werden.

Zusätzlich können in einem neu aufgesetzten OpenStack-Deployment mit __import-images.sh__ Flavors und Images schnell wieder importiert werden.


## Ablauf bei Netzwerkkonfiguration in Horizon

1. __SetUp Network Bridge__: sollte bei uns theroetisch schon durch die OpenStack-Installation geschehen sein. Mit 

> ifconfig -a

kann kontrolliert werden, dass _br-ex_ als Brdge existiert.

2. __Internal Network konfigurieren__: Als Admin auf _Network >> Networks >> Create Network_ gehen und ein internes Netzwerk aufsetzen. Es müssen Netzwerkname(wählbar), State(UP), "Create Subnet", IP-Adresse und -Ranges angegeben werden.

3. __External Network konfigurieren__: Als Admin auf _Project >> System >> Network >> Create Network_ gehen. Hier muss der Netzwerkname, der Netzwerktyp, und "External Network" angegeben werden. Zu diesem externen Netzwerk muss dann ein Subnet erstellt werden (direkt über das externe Netzwerk auswählbar), für welches die externe IP-Adresse und -Ranges angegeben werden müssen.

4. __Router hinzufügren__: Übernimmt die Kommunikation zwischen VMs und Außenwelt. _Network >> Router >> Create Router_ gehen und hier den gewünschten Routername und das vorher erstellte external Network angeben. Den Router erstellen und danach noch dafür ein Interface erstellen, in welchem das Subnetz des internal Network hinzugefügt wird.

Mögliche Tutorials (beide mit vielen hilfreichen Bildern): [[1]](https://www.itzgeek.com/how-tos/linux/centos-how-tos/configure-openstack-networking-enable-access-vm-instances.html)
[[2]](https://www.unixmen.com/setup-openstack-instances-virtual-machines-with-external-connectivity-using-horizon-dashboard/)

## ToDos

* rausfinden, welchen Networktypen wir nutzen müssen, siehe [hier](https://ask.openstack.org/en/question/51388/whats-the-difference-between-flat-gre-and-vlan-neutron-network-types/)

***

* verbundene [User-Story](https://github.com/rassulrakhim/NoNameNeeded/issues/9)

