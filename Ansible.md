Ansible is an automation language and engine to describe and run IT application infrastructure in Ansible Playbooks.

It doesn't need an agent or special software on the server, as it can use ssh.

## Inventories

Inventories are lists of hosts. It is possible to use variables in inventory scripts or files. Playbooks are executed against the hosts from inventory. Ansible connects to them (normally and in our case over SSH). Default is `/etc/ansible/hosts`, but you can specify a path with `-i <path>`. The file can be `ini` or `yaml`.

Hosts can be classified in groups. Default groups are `all` and `ungrouped`. `all` contains every host. `ungrouped` contains all hosts that don't have another group aside from `all`.

An example file can look like this.

```yml
all:
    hosts:
        node1:
            ansible_host: wally145.cit.tu-berlin.de
        node2:
            ansible_host: wally198.cit.tu-berlin.de
        node3:
            ansible_host: wally199.cit.tu-berlin.de
        node4:
            ansible_host: wally200.cit.tu-berlin.de
    children:
        test:
            hosts:
                node4:
        prod:
            hosts:
                node1:
                node2:
                node3:
                node4:
```

You can view the parsed inventory list like this (change path as needed):

```bash
ansible-inventory -i kolla-ansible/inventory.yml --list
```

For this example that will produce the output:

```json
{
    "_meta": {
        "hostvars": {
            "node1": {
                "ansible_host": "wally145.cit.tu-berlin.de"
            },
            "node2": {
                "ansible_host": "wally198.cit.tu-berlin.de"
            },
            "node3": {
                "ansible_host": "wally199.cit.tu-berlin.de"
            },
            "node4": {
                "ansible_host": "wally200.cit.tu-berlin.de"
            }
        }
    },
    "all": {
        "children": ["prod", "test", "ungrouped"]
    },
    "prod": {
        "hosts": ["node1", "node2", "node3", "node4"]
    },
    "test": {
        "hosts": ["node4"]
    },
    "ungrouped": {}
}
```

You can run modules of playbooks against the nodes like this. For example, you can test the configuration with the ping module:

```bash
# test node
ansible test -i kolla-ansible/inventory.yml -m ping --user <ssh user>
# all nodes
ansible all -i kolla-ansible/inventory.yml -m ping --user <ssh user>
```

## Playbooks

Commands that describe the desired action. The language is YAML based. They can use variables, that can be sourced in many ways: Other playbooks, files, inventories, command line (and more).

Playbooks contain plays.

### Plays

Plays contain tasks.

### Tasks

Tasks run sequentially and call modules. Tasks also trigger Handlers.

### Modules

There are over 450 Ansible-proviced modules. The standard structure looks like that:

```yml
module: directive1=value directive2=value
```

Modules are the things, that actually do stuff. Ansible copies the modules to the hosts from the inventory and executes them.

### Handlers

Handlers are run once at the end of plays.

### Example Playbook

```yml
---
# The play
- name: install and start apache
    # inventory group
    hosts: web
    # use this user for remote connections
    remote_user: justin
    # use this to escalate privileges
    become_method: sudo
    become_user: root
    vars:
        http_port: 80
        max_clients: 200

    # each task has a name, followed by a module
    tasks:
        - name: install httpd
            # module
            yum: name=httpd state=latest
        - name: write apache config file
            template: src=srv/httpd.j2 dest=/etc/httpd.conf
            # add a handler, restart the server once all plays have completed
            notify:
                - restart apache
        - name: start httpd
            service: name=httpd state=running

    handlers:
        - name: restart apache
            service: name=httpd state=restarted
```

# Kolla-Ansible Setup

Kolla provides Docker Containers and Ansible Playbooks to deploy OpenStack.

Install this on the **your** machine, not on the open stack servers. Also see here: [Kolla-Ansible Doc](https://docs.openstack.org/kolla-ansible/latest/user/quickstart.html). The following is the setup for ubuntu.

The inventory file defines the available nodes. The globals.yml file is the main configuration file for kolla-ansible. Here are the images defined, that will be used for the deployment.

For the virtual pyhton environment I needed:

```bash
# put this in the .bashrc
echo "source ~/.python-venv/bin/activate" >> ~/.bashr
# or execute before each worksession
source ~/.python-venv/bin/activate
```

A possible way to configure our repository would be:

```bash
git clone git@github.com:rassulrakhim/NoNameNeeded.git
cd NoNameNeeded
```

With an inventory file in `NoNameNeeded/kolla-ansible/inventory.yml`.

Then it would be possible to refer to our inventory like this: `-i kolla-ansible/inventory.yml`. With the environment variable `ANSIBLE_CONFIG` it is possible to mange the config with git (normally it would be expected at `/etc/kolla/globals.yml`). The commands from above would become:

```bash
# test node
ansible test -i kolla-ansible/inventory.yml -m ping --user <ssh user>

# all nodes
ansible all -i kolla-ansible/inventory.yml -m ping --user <ssh user>
```

# Deployment

## Initial

Kolla-ansible provides a playbook, that will install the required software on the nodes in the correct versions. With the configuration from above that will be:

```bash
kolla-ansible -i kolla-ansible/inventory.yml -e ansible_user=<ssh user> bootstrap-servers

kolla-ansible -i kolla-ansible/inventory.yml -e ansible_user=<ssh user> prechecks

kolla-ansible -i kolla-ansible/inventory.yml -e ansible_user=<ssh user> deploy
```

After that, OpenStack should be up and running.

# Sources

-   [Ansible Documentation](https://docs.ansible.com/ansible/latest/)
-   [Kolla-Ansible Documentation](https://docs.openstack.org/kolla-ansible/latest/)
