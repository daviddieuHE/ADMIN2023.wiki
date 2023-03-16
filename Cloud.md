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

Nous pensons nous diriger vers un service VPS comme solution, du a sa forte flexibilité et a son contrôle complet sur à la fois l'environnement d'hébergement et la sécurité de l'environnement.

### Détermination des critères de choix en regard des besoins

* Prise en charge de la technologie de container : Il faut que le logiciel choisis prenne en charge la technologie de container Docker.

* Sécurité : La sécurisation des services délocalisés dans le Cloud. La gestion de l'accès à internet et aux services internes et externes par les employés.

* Accessibilité : Le logiciel est-il facile à utiliser et à gérer, notamment en fournissant une interface utilisateur conviviale et des outils pour la gestion des versions.

* Développement durable : Le service utilisé est-il en phase avec les valeurs du développement durable ?

* Coût : Quelle est la tarification du service utilisé ?

### Identification des solutions possibles

| **Caractéristiques**| **DigitalOcean** | **Amazon EC2** | **Azure VPS** | **Google CE** |
|:---:|:---:|:---:|:---:|:---:|
| **utilisation des containers** | oui | oui | oui | oui |
| **accessibilité** | DigitalOcean offre une interface utilisateur aussi conviviale que fonctionnelle et assure une fluidité.[3] | EC2 est réputé pour être facilement accessible et relativement facile à apprendre.[5] |  |  |
| **sécurité** | Haut niveau de sécurité, entre autre grâce à Cloud Firewall.[4] | Très au niveau de sécurité.[6] | Très au niveau de sécurité.[] |  |
| **Développement durable** | / |  |  |  |
| **prix** | La [tarification de DigitalOcean](https://www.digitalocean.com/pricing/) est fixe. | La [tarification de Amazon EC2](https://aws.amazon.com/fr/ec2/pricing/on-demand/) est flexible mais plus complexe. | La [tarification de Azure VPS](https://spot.io/resources/azure-pricing/azure-vm-pricing-vm-types-pricing-models-and-examples/) est flexible. | La [tarification de GCE](https://cloud.google.com/compute/all-pricing?hl=fr) est flexible. |


### Présentation du choix et justification de la solution sélectionnée




## 3. Synthèse de la solution finale et de son architecture



## 4. Bibliographie

[1] https://blog.hubspot.fr/website/vps

[2] https://www.redhat.com/fr/topics/cloud-computing/what-is-caas

[3] https://www.lebigdata.fr/digitalocean-tout-savoir#Quels_avantages_DigitalOcean_procure-t-il_aux_developpeurs

[4] https://blog.back4app.com/fr/quest-ce-que-digital-ocean/

[5] https://www.lebigdata.fr/amazon-cloud-amazon-web-services#Amazon_Web_Services_quels_sont_les_principaux_services_AWS

[6] https://pages.awscloud.com/rs/112-TZM-766/images/aws-ebook-la-securite-dans-le-Cloud-d-AWS.pdf

* Amazon, Le développement durable chez AWS, https://aws.amazon.com/fr/sustainability/ , 06/03/2023
