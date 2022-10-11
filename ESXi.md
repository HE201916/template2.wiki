# Introduction

Ce wiki contient la procédure d'installation de l'hyperviseur VMware ESXi ainsi que trois VMs Linux.
La première VM jouera le rôle d'un serveur web tandis que la seconde sera le client et la dernière assurera le routage entre les deux précédentes. 

Architecture de la solution:

![image](https://user-images.githubusercontent.com/71373221/194968145-0b8699bd-1c61-48a6-bfae-4c271c501fd7.png)


# Installation de VMWare ESXI:

 1- Ouvrir VMWare Desktop

 2- File --> New Virtual Machine:

![image](https://user-images.githubusercontent.com/71373221/194961061-cd9448dc-36d6-49b8-889b-8772e95ee2c9.png)

3- Choisir Installer disk image file (iso) et sélectionner le fichier ISO de ESXI.

![image](https://user-images.githubusercontent.com/71373221/194961210-e3e2451d-1dcd-4acc-8e84-c95dfa48f77f.png)

`! Il faut prévoir un espace disque suffisant pour pouvoir créer 3 VM:170G , ESXI utilise par défaut 130G d'espace disque`

![image](https://user-images.githubusercontent.com/71373221/194962790-e7969434-0ba4-436c-a414-03143e053577.png)


4- Changer le mode de démarrage sur le disque local après la fin de l'installation de VMWare ESXI.

5- Redémarrer ESXI

6- Se connecter sur l'URL de l'interface de gestion de ESXI qui s'affiche après la fin du démarrage:

![image](https://user-images.githubusercontent.com/71373221/194961608-c0e1e2f6-e1b6-40c8-8047-d38fca1dc3fa.png)

# Création des VMs Client et Serveur:

 1- Cliquer sur Créer une nouvelle VM puis suivant:

![image](https://user-images.githubusercontent.com/71373221/194962882-d111f40c-6ee2-4a0b-8687-fc53c954abcc.png)

 2- Sélectionner un nom et le système d'exploitation invité:

(Client Pour la VM client et Serveur pour celle du serveur Web)

![image](https://user-images.githubusercontent.com/71373221/194962900-cf8e805b-1ff8-41f9-a8fe-19a0a3155a7d.png)

 3- Choisir la capacité du disque dur, taille de la mémoire et le nombre de CPU:

![image](https://user-images.githubusercontent.com/71373221/194963299-bd735941-0d62-468b-ae65-2cc437bd16a9.png)


4- Sélectionner le fichier ISO de CentOS 7:

![image](https://user-images.githubusercontent.com/71373221/194963174-df879364-f9a6-4a9a-89e2-961049060259.png)

![image](https://user-images.githubusercontent.com/71373221/194963227-5225cc56-b508-4d16-9cfa-264385681717.png)


5- Terminer:

![image](https://user-images.githubusercontent.com/71373221/194963391-ed3c7e11-ff34-4282-bec8-52ad35f1e541.png)


6- Lors de l'installation de CentOS choisir Basic web server pour le serveur Web et GNOME Desktop pour le client:

![image](https://user-images.githubusercontent.com/71373221/194963461-b48396bd-6ab6-44bb-9927-bdbd98844664.png)

# Mise en réseau

1- Créer deux groupes de ports ClientGroup et ServeurWebGroup avec deux VLAN ID différents, 3 et 2, cliquer sur Ajouter un groupe de ports, sélectionner le numéro du Vlan puis terminer:

![image](https://user-images.githubusercontent.com/71373221/194965849-3d9f2389-9ad6-43e0-933c-9568124d17b6.png)

2- Associer la VM Web server au groupe de port serveur 

![image](https://user-images.githubusercontent.com/71373221/195004887-0306b398-b5c9-45a8-a4ce-de67585a56a9.png)


3- Associer la VM client au groupe de port client

![image](https://user-images.githubusercontent.com/71373221/195005066-ca8d8e0f-9c95-413d-971a-0505b0084e3e.png)


# Création de la VM pour le routage:

1- Créer la VM ayant le nom VMRouteur selon la procédure décrite ci-dessus : Création des VMs Client et Serveur ou en clonant la VM Serveur

2- Exécuter les commandes suivantes pour activer le routage sur cette VM:

![image](https://user-images.githubusercontent.com/71373221/194966896-0bd99e00-77a0-4a2f-b5f0-ebf66473e466.png)






 
# Difficultés rencontrées:

L'utilisation de l'espace disque 142G qui est proposé par défaut lors de l'installation de VMWare ESXI, cet espace n’était pas suffisant pour installer 3 VM. J'ai utilisé 218G pour pouvoir effectuer ce TP.

![image](https://user-images.githubusercontent.com/71373221/195005518-6fa4caa1-8cb0-40fa-8c4c-ae6c0e6e8c88.png)

j'ai également du reset mon mot de passe : https://www.unixmen.com/reset-root-password-centos-7/

# Bibliographie:

1- https://linuxdukes.com/install-centos-7-vm-in-esxi/
2- https://www.unixmen.com/reset-root-password-centos-7/

