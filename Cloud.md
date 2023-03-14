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




## 3. Synthèse de la solution finale et de son architecture



## 4. Bibliographie

[1] https://blog.hubspot.fr/website/vps

[2] https://www.redhat.com/fr/topics/cloud-computing/what-is-caas

[3] https://www.logiciels.pro/logiciel-saas/amazon-ecs-2/

[4] https://www.youtube.com/watch?v=xLmKQjdO2pg&ab_channel=BoltOps

[5]

* Amazon, Le développement durable chez AWS, https://aws.amazon.com/fr/sustainability/ , 06/03/2023
