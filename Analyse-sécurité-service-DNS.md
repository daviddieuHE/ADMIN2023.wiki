# Analyse sécurité du service DNS
Responsable : CYBERS Thomas

Groupe : 2TL1-8

Statut de l'étape : Pas commencée / **en cours de réalisation** / **en cours d'évaluation** / validée
## 1. Quels sont les biens à protéger?

* Le serveur soa externe
* Le serveur soa interne
* Les données DNS
* Les informations d'authentification
* Le résolveur de l'entreprise

## 2. Quelles sont les menaces et les risques associés ?

### 2.1. Déni de service distribué (DDoS) : 
Les attaques DDoS visent à submerger les serveurs DNS avec un grand nombre de requêtes DNS illégitimes.
* Risques : Saturation du serveur et indisponibilité du service DNS pour les utilisateurs légitimes.
### 2.2. Empoisonnement du cache DNS (DNS cache poisoning) :
Les attaques de cache empoisonné visent à falsifier les enregistrements DNS du cache d'un serveur DNS pour rediriger les utilisateurs vers des sites Web malveillants.
* Risques : Les attaquants peuvent utiliser cette méthode pour tromper les utilisateurs en leur faisant croire qu'ils sont sur un site Web légitime alors qu'ils sont en fait sur un site Web malveillant.
### 2.3. Détournement de trafic (DNS hijacking) : 
Les attaques de détournement de trafic visent à modifier les enregistrements DNS d'un nom de domaine pour rediriger le trafic vers des serveurs malveillants contrôlés par des cybercriminels. Cela peut conduire à des attaques de phishing, d'usurpation d'identité ou de malwares.
* Risques : Attaques de phishing, d'usurpation d'identité ou de malwares.
### 2.4. Les attaques de reconnaissance DNS (DNS reconnaissance) : 
Les attaques de reconnaissance DNS sont des attaques utilisées pour collecter des informations sur un réseau, notamment des noms d'hôtes, des adresses IP et des enregistrements DNS. Les attaquants peuvent utiliser ces informations pour préparer des attaques plus sophistiquées, telles que des attaques de déni de service ou des attaques de détournement de trafic.
* Risques : Les attaquants peuvent utiliser ces informations pour préparer des attaques plus sophistiquées, telles que des attaques de déni de service ou des attaques de détournement de trafic.

## 3. Classifications des menaces en fonction du risque 
| Menace de sécurité         |Probabilité d'occurrence | Impact                                                       |
|----------------------------|--------------------------|--------------------------------------------------------------|
| Attaques DDoS              | Élevée                   | Élevé : indisponibilité du service DNS pour les utilisateurs légitimes |
| Attaques de détournement de trafic | Moyenne à élevée         | Élevé : risque d'attaques de phishing, d'usurpation d'identité ou de malwares       |
| Attaques de cache empoisonné | Faible à moyenne         | Moyen : risque d'attaques de phishing, d'usurpation d'identité ou de malwares       |
| Attaques de reconnaissance DNS | Faible à moyenne         | Moyen à élevé : risque d'attaques plus sophistiquées, telles que des attaques de déni de service ou des attaques de détournement de trafic |

## 4. Identification des contre-mesures
## 5. Mise en place des contre-mesures
## 6. Documentation des risques résiduels
## 7. Plan de maintenance