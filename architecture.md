# Schéma réseau

![schéma-reseau](https://github.com/daviddieuHE/ADMIN2023/assets/92298816/c9435877-b69a-4a8b-887e-5fd385172768)


Pour ce schéma réseau de l'entreprise Woodytoys, nous pouvons observer une structure organisée en différentes zones. Voici une description détaillée de cette configuration : 
* **Firewall :** Dans le schéma réseau de l'entreprise Woodytoys, deux pare-feux ont été mis en place pour protéger les services internes et la zone Woodytoys de l'extérieur. Le premier pare-feu gère le trafic entrant provenant d'Internet, tandis que le second s'occupe de la partie locale de l'entreprise. Cette configuration permet d'éviter de faire passer les requêtes internes par le pare-feu exposé à Internet, renforçant ainsi la sécurité du réseau.
* **D.M.Z. :** zone démilitarisée, qui est un sous-réseau distinct et isolé du réseau local ainsi que d'Internet par un pare-feu. L'objectif de cette zone intermédiaire est de sécuriser le réseau interne de Woodytoys tout en étant exposée à Internet. Ce sous-réseau abrite les machines qui peuvent être accessibles depuis Internet mais qui n'ont pas besoin d'accéder au réseau local de l'entreprise. Ainsi, la zone DMZ permet de renforcer la sécurité en séparant les ressources exposées de celles du réseau local.
* **Trusted Zone :** Zone dédiée aux serveurs internes de l'entreprise, elle est conçue pour abriter les ressources sensibles et importantes qui nécessitent un niveau élevé de confiance et de sécurité.
* **Zone DB :** Cette zone abrite la base de données. En plaçant celle-ci dans une zone séparée, cela permet de renforcer la sécurité en isolant les données sensibles et de mettre en place des contrôles d'accès stricts.
* **L'ensemble des VLANs pour les employés :** Ce sont les différents sous-réseaux composant l'entreprise Woodytoys.

# Schéma de conteneurisation

![sxhema-conteneur](https://github.com/daviddieuHE/ADMIN2023/assets/92298816/061b5557-8e95-49e4-bac2-7cac54299062)


Ce schéma comprend 12 conteneurs dockers réparti comme ceci : 

**3 conteneurs en DMZ :** 
* SOA externe
* serveur web
* serveur mail