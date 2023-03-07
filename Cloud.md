# Analyse Cloud

Responsable : CYBERS Thomas
Groupe : 2TL1-8
Statut de l'étape : Pas commencée / en cours de réalisation / **en cours d'évaluation** / validée

## 1. Identification des besoins fonctionnels pour l'hébergement des containers

* Un support pour la containerisation.
* L'allocation de ressources nécessaires aux containers.
* L'isolation et la sécurité des containers.
* La mise en réseau des containers, pour leurs permettre de communiquer entre eux et avec d'autres services.
* La surveillance des containers, pour permettre la détection et la résolution rapide des problèmes.

## 2. Identification des besoins techniques découlant de l'étape précédente

* Support de la virtualisation : Le service cloud doit être capable de prendre en charge la virtualisation pour permettre l'exécution des containers. Il doit fournir un hyperviseur pour permettre l'isolation des containers.

* Gestion des ressources : Le service cloud doit être capable de gérer les ressources de manière efficace, notamment en allouant les ressources nécessaires pour chaque container.

* Sécurité : Le service cloud doit fournir des mécanismes de sécurité pour les containers, tels que l'isolation de l'espace utilisateur, l'isolation du réseau et la sécurité des données. Il doit également fournir des outils pour la gestion des accès et des autorisations.

* Mise en réseau : Le service cloud doit fournir une infrastructure réseau pour permettre la communication entre les containers et d'autres services.

* Surveillance et journalisation : Le service cloud doit fournir des outils pour surveiller et journaliser les performances et l'utilisation des containers.

* Intégration avec les autres services : Le service cloud doit pouvoir s'intégrer avec d'autres services cloud pour permettre l'utilisation de fonctions avancées telles que le stockage de données, la gestion des bases de données.

## 3. Identification des choix architecturaux à poser :
### Discussion des alternatives possibles
### Justification du choix posé
### Traduction du choix d'architecture en schéma réseau
## 4. Choix des solutions d'hébergement
### Détermination des critères de choix en regard des besoins

* Prise en charge de la technologie de container : Il faut que le logiciel choisis prenne en charge la technologie de container Docker.

* Évolutivité et performance : Il faut que le logiciel soit capable de gérer l'évolutivité et les performances des containers, notamment en permettant la création et la suppression automatique de containers en fonction de la demande, en équilibrant la charge sur les nœuds hôtes, et en fournissant des outils pour surveiller et optimiser les performances.

* Sécurité : Le logiciel peut-il fournir des mécanismes de sécurité pour les containers, tels que l'isolation de l'espace utilisateur, l'isolation du réseau et la sécurité des données. Il doit également fournir des outils pour la gestion des accès et des autorisations.

* Facilité d'utilisation et de gestion : Le logiciel est-il facile à utiliser et à gérer, notamment en fournissant une interface utilisateur conviviale et des outils pour la gestion des versions, la surveillance et la journalisation.

* Coût : Comment le logiciel est-il disponible, sous forme de licence, d'abonnement ou d'option gratuite. Il faut aussi prendre en compte les frais de support et de maintenance.

### Identification des solutions possibles

| critère  | AWS| Google Cloud Platform|
|---|---|---|
| **prise en charge de la technologie de container**  | oui, prend bien en charge Docker| oui, prend bien en charge Docker   | 
| **évolutivité**  | oui, installation en 7 étapes [2]| oui, mais nécessite la manipulation de fichier à la source pour la configuration [6]|
| **performance**  | oui, et peut être optimisé  [3]   | oui|
| **facilité d'utilisation** | peu d'étapes [4]  | peu d'étapes [7]|
| **sécurité** | peu d'étapes [4]  | peu d'étapes [7]|
| **prix** | peu d'étapes [4]  | peu d'étapes [7]|

### Classification des solutions identifiées en regard des critères, sur base d'éléments factuels référencés
### Présentation du choix et justification de la solution sélectionnée
## 5. Synthèse de la solution finale et de son architecture
Description de l'ensemble et identification des éléments importants de l'infrastructure.  


## 6. Sources
