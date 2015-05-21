### Installation Ansible

```sh
semm@podvm:$ apt-get install sudo
semm@podvm:$ sudo apt-get install python-software-properties 
semm@podvm:$ sudo apt-add-repository ppa:ansible/ansible
```
Remplacer le nom "wheezy" par "trusty" dans le fichier source.list.d
```sh
semm@podvm:$ sudo vim /etc/apt/source.list.d
semm@podvm:$ sudo apt-get update
semm@podvm:$ sudo apt-get install ansible
```
_Configuration en local_

Création et ajout de la ligne "localhost ansible_connection=local" dans le fichier /etc/ansible/hosts
```sh
semm@podvm:$ sudo vim /etc/ansible/hosts
```
### Lancement des playbooks

Création au préalable  d'un compte utilisateur pod
```sh
semm@podvm:$ adduser pod
semm@podvm:$ adduser pod sudo
```
En tant qu'utilisateur pod, récuperer les playbooks https://github.com/SemmLille/playbook-ansible-pod
```sh
pod@podvm:$ sudo apt-get install git
pod@podvm:$ git clone https://github.com/SemmLille/playbook-ansible-pod.git
```
Exécution des playbooks
```sh
pod@podvm:~/playbook-ansible-pod$ ansible-playbook installation.yml --ask-sudo-pass
pod@podvm:~/playbook-ansible-pod/django_projects/pod/pod_project$ python manage.py createsuperuser --username=root
pod@podvm:~/playbook-ansible-pod$ ansible-playbook mise_en_production.yml --ask-sudo-pass
```
### Mise à jour de l'installation
_lancer le playbook mise_a_jour_
```sh
pod@podvm:~/playbook-ansible-pod$ ansible-playbook mise_a_jour_pod.yml --ask-sudo-pass
```
### Réinitialisation l'installation de la configuration du projet en cas de problème
_lancer le playbook reinitialisation_installation_
```sh
pod@podvm:~/playbook-ansible-pod$ ansible-playbook reinitialisation_installation.yml --ask-sudo-pass
```
