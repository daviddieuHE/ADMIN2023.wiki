# 1. Configuration du réseau interne 

## 1.1 Informations générales

Les différents services et leur containeur docker sont configuré grâce à Docker-compose. 

A ce niveau du développement, tous les conteneur tournent sur le bridge (à savoir le même réseau) grâce au docker-compose.

Le réseau est fonctionnel, il est en effet possible de ping, dig et il est également possible d'accéder au réseau et au site en interne via l'url www.woodytoys.lab.

Le service mail est également fonctionnel.
 

![image](https://github.com/daviddieuHE/ADMIN2023/assets/92298816/6f556a42-b9ce-4287-80bc-936e44e4c660)

## 1.2 Base de données

![image](https://github.com/daviddieuHE/ADMIN2023/assets/92298816/c1d49f1d-33fc-47d0-9de2-d2e8ab606f93)

![image](https://github.com/daviddieuHE/ADMIN2023/assets/92298816/fb6749d6-e9af-4d20-8639-e37205c645a4)

IP : 172.16.0.6

Commentaire : On a une DB MySql qui est composée d'un tableau avec 4 produits. On peut l'afficher et la modifier grâce à des requêtes php.


## 1.3 Mail interne

![image](https://github.com/daviddieuHE/ADMIN2023/assets/92298816/a679d624-9355-4e4a-8d1b-dfcdb91020dd)

<img width="946" alt="Capture d’écran 2023-05-27 à 14 22 29" src="https://github.com/daviddieuHE/ADMIN2023/assets/92298816/c223f221-de28-4f6d-990d-dc417cb407c7">


IP : 172.16.0.9

Commentaire : Le serveur Mail fonctionne avec Dovecot et Postfix. L'utilisation de Mutt est opérationnelle, comme l'envoi et la réception d'e-mails.

## 1.4 Web

### Vitrine

Docker-compose : 

![image](https://github.com/daviddieuHE/ADMIN2023/assets/92298816/0698334e-8bad-4dfb-a201-678c61b144a6)


Configuration :

<img width="693" alt="Capture d’écran 2023-05-27 à 14 24 18" src="https://github.com/daviddieuHE/ADMIN2023/assets/92298816/bf53dafc-5a44-4d19-b233-421ddf16b743">

IP : 172.16.0.11

Commentaire : Création d'une image Docker basée sur PHP 7.4 avec Apache, installation des dépendances nécessaires, activation des modules requis et copie des fichiers dans le répertoire HTML du serveur web.

### B2B

Docker-compose :

<img width="238" alt="Capture d’écran 2023-05-27 à 14 28 10" src="https://github.com/daviddieuHE/ADMIN2023/assets/92298816/745bcc25-7b37-4dc3-a185-adb742506851">


Configuration : 

<img width="693" alt="Capture d’écran 2023-05-27 à 14 24 18" src="https://github.com/daviddieuHE/ADMIN2023/assets/92298816/dd599374-1e55-45e3-bddf-d3fc96523541">

IP : 172.16.0.5

Commentaire : Idem que la configuration du site vitrine.

## 1.5 Soa

Docker-compose : 

![image](https://github.com/daviddieuHE/ADMIN2023/assets/92298816/ddf55a67-69a3-4d67-a8d8-2edbf2632574)

Configuration : 

<img width="507" alt="Capture d’écran 2023-05-27 à 14 43 59" src="https://github.com/daviddieuHE/ADMIN2023/assets/92298816/f9aa9312-9bee-4b57-bed9-a4967bf6bbed">


IP : 172.16.0.8

Commentaire : Configuration du SOA. On expose les ports 53 TCP et UDP pour la communication DNS.

## 1.6 Résolveur

Docker-compose : 

![image](https://github.com/daviddieuHE/ADMIN2023/assets/92298816/6efce603-0d5d-499e-849d-7e266743b626)

Configuration : 

<img width="246" alt="Capture d’écran 2023-05-27 à 14 45 15" src="https://github.com/daviddieuHE/ADMIN2023/assets/92298816/066c401e-2cc6-4c9f-8f43-59e3d18251ea">


IP : 172.16.0.7

Commentaire : Création d'une image Ubuntu, installation de Bind9, copie du fichier de configuration named.conf et exposition des ports 53 TCP et UDP. Ensuite, on exécute le service named en mode démon.

# 2. Guide de maintenance

## 2.1 Mettre à jour un service spécifique

sudo apt list --upgradable ==> voir les packets nécessitant des mises à jours

sudo apt-get upgrade mysql-server ==> upgade un packet spécifique, en l'occurrence ici mysql


## 2.2 Mail 

### 2.2.1 Ajouter un user

On peut ajouter un user en entrant dans notre conteneur mail puis en exécutant les commandes ci-dessous.

![ajoutuser1](https://github.com/daviddieuHE/ADMIN2023/blob/main/Images/mailajoutuser1.png)

Une fois fait, on peut aller dans notre conteneur user, où il faut exécuter un "adduser [nom de l'utilisateur]" et entrer les mêmes infos que précédemment. 

![ajoutuser2](https://github.com/daviddieuHE/ADMIN2023/blob/main/Images/mailajoutuser2.png)

![ajoutuser3](https://github.com/daviddieuHE/ADMIN2023/blob/main/Images/mailajoutuser3.png)

![ajoutuser4](https://github.com/daviddieuHE/ADMIN2023/blob/main/Images/mailajoutuser4.png)

### 2.2.2 Mise à jour
sudo apt upgrade postfix dovecot ==> pour mettre à jours postfix et dovcot

### 2.2.3 Problèmes fréquents
* Il peut se produire un problème d'accès a certains ports. On le résout en indiquant la ligne suivante dans le dockerfile :
EXPOSE 25 143 587 993
* Problème de configuration: il faut vérifier l'orthographe et la syntaxe du code.

### 2.2.4 Troubleshooting
* Examiner les journaux : vérifier les fichiers journaux dans /var/log/ pour obtenir des informations sur les erreurs et les problèmes potentiels.

* Vérifier la configuration : s'assurer que les fichiers de configuration dans /etc/postfix/ et /etc/dovecot/ sont correctement configurés.

* Vérifier les ports : s'assurer que les ports nécessaires pour la messagerie sont ouverts.

* Tester l'envoi et la réception des e-mails : envoyer des e-mails à partir du serveur et vérifier si les messages sont correctement envoyés et reçus.

## 2.3 Base de donnée

### 2.3.1 Ajouter d'un produit dans la table product 

![image](https://github.com/daviddieuHE/ADMIN2023/assets/92298816/14f9dba4-bf4b-4cc6-8c97-abd0cfb33369)

![image](https://github.com/daviddieuHE/ADMIN2023/assets/92298816/806326d4-4cc4-4162-8acf-c1d9f64d7e2f)

![image](https://github.com/daviddieuHE/ADMIN2023/assets/92298816/ad1ccdd4-87c6-44da-87a0-7d8511bec5f2)

![image](https://github.com/daviddieuHE/ADMIN2023/assets/92298816/6b096926-509d-476a-87fa-2776a93e6521)

## 2.4 DNS



