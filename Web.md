# Analyse Web

Responsable : DIEU David

Statut de l'étape : Pas commencée / en cours de réalisation / **en cours d'évaluation** / validée

## 1. Identification dans le cahier des charges des fonctionnalités et demandes liée au service

* Un site vitrine, un site b2b et un intranet
* Le site b2b et l'intranet nécessitent une base de donnée
* Un serveur Web afin d'héberger les 3 sites ainsi que la base de donnée

## 2. Identification des besoins techniques découlant de l'étape précédente

Etant donné que les langages utilisés par les 3 sites ainsi que celui de la DB sont imposé par le cahier des charges, il ne reste donc plus qu'à identifier quel type de serveur web utiliser afin d'héberger les fonctionnalités susmentionnées.  

Le serveur web devra donc être capable de supporter PHP qui est un langage imposé pour les sites b2b et intranet.  

A noter également que les 3 sites internet n'auront pas un énorme trafic, en effet l'entreprise ne vend qu'en B2B.  

Il est également mentionné dans le cahier des charges d'être en accord avec des valeurs de développement durable.

Afin de peser les pour et les contres des différents logiciel de serveur web, voici un tableau pour les comparer de manière efficace.

| critère  | Apache2| NGINX|
|---|---|---|
| **open source**  | oui, et maintenu par la fondation Apache [1]| oui [5]   | 
| **compatible PHP**  | oui, installation en 7 étapes [2]| oui, mais nécessite la manipulation de fichier à la source pour la configuration [6]|
| **supporte un trafic modéré**  | oui, et peut être optimisé  [3]   | oui|
| **difficulté de configuration** | peu d'étapes [4]  | peu d'étapes [7]|


## 3. Identification des choix architecturaux à poser


### Discussion des alternatives possibles  

Positionnement et communication serveurs web / DB, utilisation éventuelle de proxy, ...  

### Justification du choix posé
### Traduction du choix d'architecture en schéma réseau
## 4. Choix des solutions logicielles
### Détermination des critères de choix en regard de la demande du client
### Identification des solutions possibles
### Classification des solutions identifiées en regard des critères, sur base d'éléments factuels référencés
### Présentation du choix et justification de la solution sélectionnée
## 5. Synthèse de la solution finale et de son architecture
Description de l'ensemble et identification des éléments importants de la configuration.  

## 6. Sources
