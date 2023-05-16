# Analyse sécurité du web
Responsable :

Groupe : 2TL1-8

Statut de l'étape : Pas commencée / en cours de réalisation / **en cours d'évaluation** / validée

## 1. Quels sont les biens à protéger? 

* **Les informations de l'entreprise et des clients** : Ces informations se trouvent dans différentes bases de données.

* **Les sites internet** : Les différents sites doivent rester accessible et intègres.

## 2. Quelles sont les menaces et les risques associés ?

**Ransomwares :** La prise en otage des données de l'entreprise et l'impossibilité pour celle ci de répondre aux besoins de ses clients.

**Injection SQL :** Les attaquants peuvent injecter du code malveillant dans la base de données via les formulaires de saisie d'informations sur le site vitrine ou B2B, ce qui peut entraîner la violation de données.

**Attaque DDos :**  Ces attaques saturent les sites avec un trafic massif dans le but de le rendre indisponible pour les utilisateurs.

**Vulnérabilité zero-day :** Une faiblesse inconnue par l'entreprise et exploitée par des personnes malveillantes pourrait compromettre les activités de l'entreprise. 

**Attaque par ingénierie sociale :** Parfois, les menaces peuvent provenir de l'intérieur de l'entreprise. Un employé mécontent ou négligent peut causer des dommages significatifs.

**Vol de données de l'entreprise ou problème de confidentialité :** Il faut veiller à sécuriser l'échange d'information entre la base de données et les sites afin qu'une personne non autorisée ne puisse pas accéder à ces informations en les capturant.

**Prise de contrôle du VPS par une personne non autorisée :** Ce problème mettrai en péril l'ensemble des configurations mise en place pour l'entreprise. D'un point de vue fonctionnel comme confidentiel, il faut absolument éviter ce soucis.

## 3. Classifications des menaces en fonction du risque 

| **Menace** | **Probabilité d'impact** | **Estimation du risque** | 
|------------|--------------------------|--------------------------|
| Ransomwares | Fort | Elevé| 
| Injection SQL| Fort | Elevé| 
| Attaque DDos | Moyen (en fonction du service touché) | Elevé| 
| Vulnérabilité zero-day| Fort | Elevé| 
| Attaque par ingénierie sociale| Faible | Elevé| 
| Intrusion physique à une machine de l'entreprise | Faible | Elevé | 
| Vol de données de l'entreprise ou problème de confidentialité | Moyenne | Elevé |
| Prise de contrôle du VPS par une personne non autorisée | Faible | Elevé |

## 4. Identification des contre-mesures

| **Menace** | **Contre-mesure** |
|------------|-------------------|
| Ransomwares | Backup des informations essentiels de fonctionnement de l'entreprise hors site |
| | Éduquer les employés aux menaces éventuels afin d'être vigilant aux pieces jointes ou aux périphériques dont la provenance est inconnue |
| Injection SQL| valider les entrées avant de les traiter |
| | limiter les privilèges d'écriture au moins d'utilisateurs possibles |
| Attaque DDos | Utiliser des services de mitigation DDoS pour filtrer le trafic |
| | Utiliser un réseau de distribution de contenu, en ayant plusieurs serveurs situés à plusieurs endroits, cela permet d'absorber une attaque DDoS |
| Vulnérabilité zero-day| Utiliser des logiciels de monitoring de comportement suspect |
| | Mettre à jour régulièrement les différents systèmes et logiciels afin de profiter des derniers correctifs de sécurités |
| Attaque par ingénierie sociale| Former les employés à être averti de se genre d'attaque |
| | Avoir des politiques de gestions d'informations sensibles |
| Intrusion physique à une machine de l'entreprise | Accès sécurisés par badge d'identification personnel |
| | mettre en place un systeme d'alarme et de vidéosurveillance |
| Vol de données de l'entreprise ou problème de confidentialité | Connexion https et sécurisation de la db |
| | Mettre en place des solutions de cryptage des données | 
| Prise de contrôle du VPS par une personne non autorisée | Utilisation de mot de passe robuste |
| | authentification à deux facteurs pour se connecter au vps |

## 5. Mise en place des contre-mesures

| **Menace** | **Contre-mesure mise en place** |
|------------|---------------------------------|
| Ransomwares |  |
| Vulnérabilité zero-day|  |
| Attaque par ingénierie sociale|  |
| Intrusion physique à une machine de l'entreprise | |
| Vol de données de l'entreprise ou problème de confidentialité |  |
| Prise de contrôle du VPS par une personne non autorisée |  |

## 6. Documentation des risques résiduels

| **Menace** | **Contre-mesure non mise en place** |
|------------|-------------------------------------|
| Injection SQL|  |
| Attaque DDos |  |

## 7. Plan de maintenance

* Mise à jours réguliers 

* Plan d'urgence 

* Monitoring de l'activité : vérification des requêtes  