# Analyse Cloud

Responsable : CYBERS Thomas

Groupe : 2TL1-8

Statut de l'étape : Pas commencée / **en cours de réalisation** / **en cours d'évaluation** / validée


## 1. Identification des besoins pour l'hébergement des containers

* Support de la virtualisation : Le service cloud doit être capable de prendre en charge la virtualisation pour permettre l'exécution des containers.

* Gestion des ressources : Allocation des ressources nécessaires pour chaque container (RAM, CPU, accès réseaux et lecture / écriture disques etc)[1].

* Sécurité : Le service cloud doit fournir des mécanismes de sécurité pour les containers, tels que l'isolation de l'espace utilisateur, l'isolation du réseau et la sécurité des données. Il doit également fournir des outils pour la gestion des accès et des autorisations.

* Mise en réseau : Le service cloud doit fournir une infrastructure réseau pour permettre la communication entre les containers et d'autres services.

* Surveillance et journalisation : Le service cloud doit fournir des outils pour surveiller et journaliser les performances et l'utilisation des containers.


## 2. Choix des solutions d'hébergement
### Détermination des critères de choix en regard des besoins

* Prise en charge de la technologie de container : Il faut que le logiciel choisis prenne en charge la technologie de container Docker.

* Évolutivité et performance : Il faut que le logiciel soit capable de gérer l'évolutivité et les performances des containers, notamment en permettant la création et la suppression automatique de containers en fonction de la demande, en équilibrant la charge sur les nœuds hôtes, et en fournissant des outils pour surveiller et optimiser les performances.

* Sécurité : Le logiciel peut-il fournir des mécanismes de sécurité pour les containers, tels que l'isolation de l'espace utilisateur, l'isolation du réseau et la sécurité des données. Il doit également fournir des outils pour la gestion des accès et des autorisations.

* Facilité d'utilisation et de gestion : Le logiciel est-il facile à utiliser et à gérer, notamment en fournissant une interface utilisateur conviviale et des outils pour la gestion des versions, la surveillance et la journalisation.

* Coût : Comment le logiciel est-il disponible, sous forme de licence, d'abonnement ou d'option gratuite. Il faut aussi prendre en compte les frais de support et de maintenance.

### Alternatives possibles

* VPS : 
* CAAS : C'est un service cloud qui permet la gestion et le déploiement des applications basée sur des conteneurs. Les fournisseurs de CaaS mettent à disposition une plateforme d'orchestration qui permet de déployer et de gérer les conteneurs. Le CaaS aide les développeurs à créer des applications conteneurisées plus sécurisées et évolutives, tout en permettant aux utilisateurs d'acheter uniquement les ressources nécessaires et de réaliser des économies tout en gagnant en efficacité. [3]

### Identification des solutions possibles

| critère  | AWS| Google Cloud Platform|
|---|---|---|
| **prise en charge de la technologie de container**  | oui, prend bien en charge Docker| oui, prend bien en charge Docker   | 
| **évolutivité**  | très élevée| très élevée|
| **performance**  | excellente   | excellente |
| **facilité d'utilisation** | moyenne, plus compliquée pour des débutants | excellente|
| **sécurité** | très haute  | très haute|
| **prix** | tarification complexe mais flexible  | tarification simple mais fixe|

### Présentation du choix et justification de la solution sélectionnée

### AWS : 
Ce service cloud reste le plus utilisé actuellement dans le monde, malgré ça légère complexité par rapport à d'autre service, il reste quand même simple d'utilisation.

AWS permet de sélectionner le système d'exploitation, le langage de programmation, la plate-forme d'application Web, la base de données et les autres services dont on a besoin. 

Au niveau développement durable, AWS permet aux clients de créer des solutions de développement durable allant du suivi du carbone à la conservation de l'énergie, en passant par la réduction des déchets.

Pour la rentabilité, on ne paye que la puissance de calcul, le stockage et les autres ressources qu'on utilise.


## 3. Synthèse de la solution finale et de son architecture

Pour l'instant, AWS répond à tous les critères et est le service le plus complet pour répondre aux besoins du projet.

## 4. Sources

[1] https://blog.dyma.fr/docker-et-ses-conteneurs/#:~:text=Docker%20utilise%20%C3%A9galement%20les%20control,lecture%20%2F%20%C3%A9criture%20disques%20etc).
[2]
[3] https://www.redhat.com/fr/topics/cloud-computing/what-is-caas
[4]
[5]

* Gloryittechnologies, Comparaison du cloud: AWS vs Azure vs Google Cloud, https://fre.gloryittechnologies.com/ , 06/03/2023
* Amazon, Le développement durable chez AWS, https://aws.amazon.com/fr/sustainability/ , 06/03/2023
* Mohd Monish, AWS vs. AZURE vs. Google Cloud | Top 3 Cloud Platform Comparison, 12/08/2022, https://www.cloudthat.com/resources/blog/aws-vs-azure-vs-google-cloud-top-3-cloud-platform-comparison-2 , 06/03/2023
* alfa-safety, Conteneur, Docker, fonctionnement et avantages pour héberger ses applications ?, 02/11/2021, https://www.alfa-safety.fr/blog/conteneur-docker-fonctionnement-et-avantages-pour-heberger-ses-applications , 06/03/2023