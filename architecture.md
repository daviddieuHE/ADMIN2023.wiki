# Schéma réseau

![schéma-reseau](https://github.com/daviddieuHE/ADMIN2023/assets/92298816/1cac6310-4bb6-4220-ae89-f2ea60a2715d)

| zone | serveur | IP | Port | Protocole | explication |
|------|---------|----|------|-----------|-------------|
| DMZ|SOA externe|10.3.0.2/24|443|TCP/UDP| relie le nom de domaine de notre groupe au site de woodytoys|

# Schéma de conteneurisation

![schema conteneur](https://github.com/daviddieuHE/ADMIN2023/blob/main/Images/schema_c_V1.png?raw=true)

Ce schéma comprend 12 conteneurs dockers réparti comme ceci : 

**3 conteneurs en DMZ :** 
* SOA externe
* serveur web
* serveur mail