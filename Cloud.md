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

| **Caractéristiques**| **DigitalOcean** | **Amazon EC2** | **Azure Virtual Machines** | **Google CE** |
|:---:|:---:|:---:|:---:|:---:|
| **utilisation des containers** | oui | oui | oui | oui |
| **accessibilité** | DigitalOcean offre une interface utilisateur aussi conviviale que fonctionnelle et assure une fluidité.[3] | EC2 est réputé pour être facilement accessible et relativement facile à apprendre.[5] | Interface utilisateur conviviale et une grande documentation comme EC2. Relativement facile à apprendre.[7] | GCE est aussi assez simple s'utilisation.[11][12] |
| **sécurité** | Haut niveau de sécurité, entre autre grâce à Cloud Firewall.[4] | Très haut niveau de sécurité.[6] | Très haut niveau de sécurité.[8][15] | GCE offre aussi un haut niveau de sécurité.[13] |
| **Développement durable** | / | AWS aide les clients de tous les secteurs à mettre en œuvre des mesures de développement durable dans leurs opérations.[9] | Azure est actif au niveau développement durable.[10] | Google est très actif au niveau développement durable.[14] |
| **prix** | La [tarification de DigitalOcean](https://www.digitalocean.com/pricing/) est flexible. | La [tarification de Amazon EC2](https://aws.amazon.com/fr/ec2/pricing/on-demand/) est flexible mais plus complexe. | La [tarification de Azure VPS](https://spot.io/resources/azure-pricing/azure-vm-pricing-vm-types-pricing-models-and-examples/) est flexible. | La [tarification de GCE](https://cloud.google.com/compute/all-pricing?hl=fr) est flexible. |


## 3.Présentation du choix et justification de la solution sélectionnée

Nous avons choisis Azure Virtual Machines comme solution finale pour la réalisation de ce projet. Bien que fortement équivalent aux autres services, il répond tout aussi bien aux besoins du projet que nous avons déterminé. Azure est surtout engagé dans le développement durable.

Au niveau prise en main, Azure VM offre une interface utilisateur graphique conviviale et intuitive. Il propose également une documentation complète et une communauté d'utilisateurs active pour obtenir de l'aide en cas de besoin.

Pour la sécurité, Azure a une très bonne réputation. Il offre une sécurité renforcée grâce à des fonctionnalités telles que la surveillance et la gestion de l'identité et des accès, la gestion des clés, la protection contre les menaces et la conformité avec les normes de sécurité.

De ce qui est de la tarifications, elle est flexible et basée sur la consommation, permettant aux clients de ne payer que pour les ressources qu'ils utilisent.

Et enfin, pour le développement durable, qui est un point important pour notre client : Azure Virtual Machines est un service de cloud computing qui contribue à la réduction de l'empreinte carbone des entreprises en évitant les investissements dans des infrastructures coûteuses et énergivores.

## 4. Bibliographie

Auteur, titre, date de publication, URL, date de consultation

[1] Bénédicte Brossault, VPS : définition, intérêt et solutions existantes, 20/01/2023, https://blog.hubspot.fr/website/vps , 06/03/23

[2] Red Hat, Le CaaS, qu'est-ce que c'est ?, 22/01/2022, https://www.redhat.com/fr/topics/cloud-computing/what-is-caas , 06/03/23

[3] Annick , DigitalOcean : tout savoir sur le fournisseur d’architecture cloud, 25/03/2022, https://www.lebigdata.fr/digitalocean-tout-savoir#Quels_avantages_DigitalOcean_procure-t-il_aux_developpeurs , 16/03/2023

[4] Mariana Clark, Qu’est-ce que Digital Ocean ?, https://blog.back4app.com/fr/quest-ce-que-digital-ocean/ , 16/03/2023

[5] Bastien L., Cloud AWS – Tout savoir sur le cloud Amazon Web Services, 25/06/2022, https://www.lebigdata.fr/amazon-cloud-amazon-web-services#Amazon_Web_Services_quels_sont_les_principaux_services_AWS , 16/03/2023

[6] AWS, La sécurité dans le cloud d’AWS, Mai 2016, https://pages.awscloud.com/rs/112-TZM-766/images/aws-ebook-la-securite-dans-le-Cloud-d-AWS.pdf , 16/03/2023

[7] ITAF, Les 6 avantages de Microsoft Azure, 5/05/2020, https://www.itaf.eu/fr/les-6-avantages-de-microsoft-azure/ , 16/03/2023

[8] Acronis, Microsoft Azure, c'est quoi ? Présentation détaillée, 31/03/2020, https://www.acronis.com/fr-fr/blog/posts/what-is-microsoft-azure/ , 16/03/2023

[9] Amazon, Le développement durable chez AWS, https://aws.amazon.com/fr/sustainability/ , 06/03/2023

[10] Azure, Durabilité Azure, https://azure.microsoft.com/fr-fr/explore/global-infrastructure/sustainability/#overview , 16/03/2023

[11] DataScientest, Google Compute Engine : Usages, fonctionnalités et avantages 20/02/2023, https://datascientest.com/google-compute-engine-tout-savoir , 16/03/2023

[12] G2, Compare Google Compute Engine and Azure Virtual Machines, https://www.g2.com/compare/google-compute-engine-vs-azure-virtual-machines , 16/03/2023

[13] Edward Jones, Google Cloud vs Azure en 2023 (comparaison des géants), 22 novembre 2022, https://kinsta.com/fr/blog/google-cloud-vs-azure/#scurit , 16/03/2023

[14] Google, Google Cloud et développement durable, https://cloud.google.com/sustainability?hl=fr , 19/03/2023

[15] mobiskill, AWS vs Azure: Quelle plateforme cloud choisir?,  https://mobiskill.fr/blog/conseils-emploi-tech/aws-vs-azure-quelle-plateforme-cloud-choisir/ , 16/03/2023
