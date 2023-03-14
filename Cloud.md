# Analyse Cloud

Responsable : CYBERS Thomas

Groupe : 2TL1-8

Statut de l'étape : Pas commencée / **en cours de réalisation** / **en cours d'évaluation** / validée


## 1. Identification des besoins pour l'infrastructure d'hébergement

* L'entreprise a besoin d'une infrastructure basée sur des containers, afin de pouvoir héberger celle-ci dans le cloud.

* La sécurisation de la nouvelle infrastructure d’hébergement des services informatiques.

* La facilité de prise en main, c'est la première fois que l'entreprise va utiliser des containers.

* L’intégration de critères "Développement Durable".

## 2. Choix des solutions d'hébergement

### Alternatives possibles

* VPS : C'est défini comme une machine virtuelle utilisant les ressources d'un serveur physique afin d'héberger plusieurs serveurs virtuels indépendants. Ce système offre des fonctionnalités équivalentes à celles d'un serveur dédié classique. L'utilisateur dispose d'un haut niveau de contrôle et de personnalisation tout en ayant la garantie de l'indépendance d'accès à son serveur privé. [1]

* CAAS : C'est un service cloud qui permet la gestion et le déploiement des applications basée sur des conteneurs. Les fournisseurs de CaaS mettent à disposition une plateforme d'orchestration qui permet de déployer et de gérer les conteneurs. Le CaaS aide les développeurs à créer des applications conteneurisées plus sécurisées et évolutives, tout en permettant aux utilisateurs d'acheter uniquement les ressources nécessaires et de réaliser des économies tout en gagnant en efficacité. [2]

Nous pensons nous diriger vers un service CaaS comme solution, du a sa facilité de déploiement, sa sécurité et son évolutivité.

### Détermination des critères de choix en regard des besoins

* Prise en charge de la technologie de container : Il faut que le logiciel choisis prenne en charge la technologie de container Docker.

* Sécurité : La sécurisation des services délocalisés dans le Cloud. La gestion de l'accès à internet et aux services internes et externes par les employés.

* Facilité d'utilisation : Le logiciel est-il facile à utiliser et à gérer, notamment en fournissant une interface utilisateur conviviale et des outils pour la gestion des versions.

* Développement durable : Le service utilisé est-il en phase avec les valeurs du développement durable ?

* Coût : Quelle est la tarification du service utilisé ?

### Identification des solutions possibles

| critère  | Amazon Elastic Cloud Kubernetes (EKS) | Google Kubernetes Engine (GKE) | Microsoft Azure Kubernetes Service (AKS) |
|---|---|---|---|
| **utilisation des containers**  | oui | oui | oui |
| **sécurité**  | Haut niveau d'isolation et de sécurité [3] | | |
| **facilité d'utilisation** [4] | Plus d'étapes que ses concurrents | Facile a mettre en place | Aussi facile à mettre en place |
| **Développement durable** | | | |
| **prix** | tarification complexe mais flexible  | tarification simple mais fixe| |

### Présentation du choix et justification de la solution sélectionnée

### AWS : 
Ce service cloud reste le plus utilisé actuellement dans le monde, malgré ça légère complexité par rapport à d'autre service, il reste quand même simple d'utilisation.

AWS permet de sélectionner le système d'exploitation, le langage de programmation, la plate-forme d'application Web, la base de données et les autres services dont on a besoin. 

Au niveau développement durable, AWS permet aux clients de créer des solutions de développement durable allant du suivi du carbone à la conservation de l'énergie, en passant par la réduction des déchets.

Pour la rentabilité, on ne paye que la puissance de calcul, le stockage et les autres ressources qu'on utilise.


## 3. Synthèse de la solution finale et de son architecture

Pour l'instant, AWS répond à tous les critères et est le service le plus complet pour répondre aux besoins du projet.

## 4. Bibliographie

[1] https://blog.hubspot.fr/website/vps

[2] https://www.redhat.com/fr/topics/cloud-computing/what-is-caas

[3] https://www.logiciels.pro/logiciel-saas/amazon-ecs-2/

[4] https://www.youtube.com/watch?v=xLmKQjdO2pg&ab_channel=BoltOps

[5]

* Gloryittechnologies, Comparaison du cloud: AWS vs Azure vs Google Cloud, https://fre.gloryittechnologies.com/ , 06/03/2023
* Amazon, Le développement durable chez AWS, https://aws.amazon.com/fr/sustainability/ , 06/03/2023
* Mohd Monish, AWS vs. AZURE vs. Google Cloud | Top 3 Cloud Platform Comparison, 12/08/2022, https://www.cloudthat.com/resources/blog/aws-vs-azure-vs-google-cloud-top-3-cloud-platform-comparison-2 , 06/03/2023
* alfa-safety, Conteneur, Docker, fonctionnement et avantages pour héberger ses applications ?, 02/11/2021, https://www.alfa-safety.fr/blog/conteneur-docker-fonctionnement-et-avantages-pour-heberger-ses-applications , 06/03/2023