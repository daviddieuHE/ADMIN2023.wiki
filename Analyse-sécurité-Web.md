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

| **Menace** | **Probabilité d'impact** | **Estimation du risque** | **Contre-mesure** |
|------------|--------------------------|--------------------------|-------------------|
| Ransomwares | fort | élevé| backup des informations essentiels de fonctionnement de l'entreprise hors site |
| Injection SQL| fort | Elevé| empêché la saisie sur le site vitrine et filtrer les  |
| Attaque DDos | moyen (en fonction du service touché) | Elevé| avoir plusieurs serveurs |
| Vulnérabilité zero-day| fort | Elevé| Mise à jour régulières |
| Attaque par ingénierie sociale| faible | Elevé| former les employés à être averti de se genre d'attaque |
| Intrusion physique à une machine de l'entreprise | faible | Elevé | Accès sécurisés par badge d'identification personnel |
| Vol de données de l'entreprise ou problème de confidentialité | | |
| Prise de contrôle du VPS par une personne non autorisée | | |

## 4. Identification des contre-mesures



## 5. Mise en place des contre-mesures


## 6. Documentation des risques résiduels


## 7. Plan de maintenance

* Mise à jours réguliers 

* Plan d'urgence 

* Monitoring de l'activité : vérification des requêtes  