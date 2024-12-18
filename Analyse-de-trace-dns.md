# Rapport d’analyse DNS : fonctionnement et explication de la trame
# Image de l'échange analysé
![Capture d'écran 2024-12-18 133538](https://github.com/user-attachments/assets/42139f6b-91cf-4b98-a0d6-ba486bd74fe8)

## 1. Explication des étapes de l’échange DNS
- **Requêtes DNS identifiées** : 
   - Une machine cliente (`192.168.0.10`) interroge le résolveur DNS (`192.168.0.2`) pour obtenir l’adresse IP associée au domaine `www.google.com`. 
   - Le client émet une requête **A** (IPv4) et une requête **AAAA** (IPv6) pour ce domaine.
   - Le serveur DNS renvoie des réponses contenant les adresses IP du serveur cible.

## 2. Rôles des machines dans l’échange
- **`192.168.0.10` (Client)** : Envoie les requêtes DNS pour résoudre le nom de domaine.
- **`192.168.0.2` (Résolveur DNS local)** : Reçoit les requêtes et interroge, si nécessaire, d’autres serveurs DNS pour obtenir les réponses.

## 3. Champs d’en-tête DNS illustrés avec la trace
Examinons les champs importants des paquets DNS :
- **Transaction ID** : Identifie de manière unique la requête. Exemple : `0xa4d3` pour `A` et `0x40d1` pour `AAAA`.
- **Opcode** : Standard query (valeur = 0).
- **Flags** : 
    - **QR** (Query/Response) : 0 pour une requête, 1 pour une réponse.
    - **AA** (Authoritative Answer) : Si le serveur répond de façon autoritaire.
- **Questions** : Le nom demandé (`www.google.com`).
- **Answers** : Contiennent les enregistrements (ex : IP `142.250.179.132` pour `A`).
- **Additional Records** : Présence de OPT record pour DNS avec EDNS.

## 4. Protocole transport utilisé et numéros de port
- Le transport utilisé est **UDP** (User Datagram Protocol), identifié dans la trace DNS par l’absence d’acquittements.
   - **Port source** : Aléatoire (dynamique pour le client).
   - **Port destination** : `53` (port standard pour le service DNS).
- **Justification de l’usage de UDP** : 
   - DNS nécessite des échanges rapides et légers. UDP est approprié car il a une faible latence comparé à TCP.
   - Toutefois, si la réponse dépasse 512 octets (comme souvent pour DNSSEC ou EDNS), DNS peut basculer vers TCP.

## 5. Résolution DNS itérative
La trace montre un échange classique DNS. Voici les niveaux hiérarchiques d’un résolveur :
1. **Racine** (`.`) : Renvoie les serveurs TLD pour `com`.
2. **TLD (`.com`)** : Répond avec les serveurs autoritaires pour `google.com`.
3. **Serveur autoritaire** : Renvoie les enregistrements IP associés à `www.google.com`.

## 6. Différence entre Zone et Domaine
- **Domaine** : Ensemble complet de noms sous une hiérarchie DNS (ex : `google.com` inclut `www.google.com`, `mail.google.com`).
- **Zone** : Portion d’un domaine gérée par un serveur DNS particulier.
   - Exemple : Un serveur peut déléguer `mail.google.com` à un autre serveur.
- **Importance** : La délégation permet une gestion distribuée et facilite la scalabilité.
![image](https://github.com/user-attachments/assets/93895166-6139-45fb-9fea-f020f01364b4)


## 7. Resource Records identifiés
1. **A Record** : Associe un nom de domaine à une adresse IPv4.
   - Exemple : `142.250.179.132`.
2. **AAAA Record** : Associe un nom de domaine à une adresse IPv6.
   - Exemple : `2a00:1450:400e:801::2004`.
3. **OPT Record** : Utilisé pour EDNS (Extension Mechanisms for DNS) pour les fonctionnalités avancées.
4. **NS Record (non visible ici mais habituel)** : Indique les serveurs autoritaires pour une zone donnée.

---
