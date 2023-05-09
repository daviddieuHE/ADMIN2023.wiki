# Analyse sécurité du service DNS
Responsable : CYBERS Thomas

Groupe : 2TL1-8

Statut de l'étape : Pas commencée / **en cours de réalisation** / **en cours d'évaluation** / validée
## 1. Quels sont les biens à protéger?

* Le serveur soa externe
* Les données DNS
* Les informations d'authentification

## 2. Quelles sont les menaces et les risques associés ?

### 2.1. Déni de service distribué (DDoS) : 
Les attaques DDoS visent à submerger les serveurs DNS avec un grand nombre de requêtes DNS illégitimes, ce qui peut entraîner la saturation du serveur et rendre le service DNS inaccessible pour les utilisateurs légitimes.
### 2.2. Empoisonnement du cache DNS (DNS cache poisoning) :
Les attaques de cache empoisonné visent à falsifier les enregistrements DNS du cache d'un serveur DNS pour rediriger les utilisateurs vers des sites Web malveillants. Les attaquants peuvent utiliser cette méthode pour tromper les utilisateurs en leur faisant croire qu'ils sont sur un site Web légitime alors qu'ils sont en fait sur un site Web malveillant.
### 2.3. Détournement de trafic (DNS hijacking) : 
Les attaques de détournement de trafic visent à modifier les enregistrements DNS d'un nom de domaine pour rediriger le trafic vers des serveurs malveillants contrôlés par des cybercriminels. Cela peut conduire à des attaques de phishing, d'usurpation d'identité ou de malwares.
### 2.4. Les attaques de reconnaissance DNS (DNS reconnaissance) : 
Les attaques de reconnaissance DNS sont des attaques utilisées pour collecter des informations sur un réseau, notamment des noms d'hôtes, des adresses IP et des enregistrements DNS. Les attaquants peuvent utiliser ces informations pour préparer des attaques plus sophistiquées, telles que des attaques de déni de service ou des attaques de détournement de trafic.

## 3. Classifications des menaces en fonction du risque 
## 4. Identification des contre-mesures
## 5. Mise en place des contre-mesures
## 6. Documentation des risques résiduels
## 7. Plan de maintenance