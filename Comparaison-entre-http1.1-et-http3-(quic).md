
# Rapport comparaison entre http1.1 et http3 (quic) 


## 1. Présentation des protocoles

### HTTP/1.1 (avec TCP)
- Utilise **TCP** comme protocole de transport.
- Nécessite une **connexion en trois étapes** (3-way handshake) pour établir la connexion TCP.  
- En cas de perte de paquets, TCP **bloque l'ensemble du flux** jusqu'à la récupération des paquets manquants (Head-of-Line Blocking).  
- Le chiffrement (TLS) est ajouté en surcouche.

### HTTP/3 (avec QUIC)
- Utilise **QUIC**, un protocole de transport basé sur **UDP**.
- Intègre **TLS** nativement, évitant un handshake séparé.  
- Permet des connexions rapides avec un **aller-retour unique** (0-RTT pour les connexions réutilisées).
- **Flux indépendants** : Une perte de paquet sur un flux ne bloque pas les autres flux.


## 2. Comparaison théorique entre HTTP/1.1 et HTTP/3

| Critère                       | HTTP/1.1 (TCP)                       | HTTP/3 (QUIC)                       |
|-------------------------------|-------------------------------------|-------------------------------------|
| **Protocole de transport**    | TCP (orienté connexion)             | QUIC (sur UDP, avec fiabilité intégrée) |
| **Établissement de connexion**| 3-way handshake + TLS               | Intégré avec QUIC (1 RTT, parfois 0 RTT) |
| **Gestion des paquets perdus**| Bloque tout le flux (Head-of-Line)  | Flux indépendants                   |
| **Chiffrement**               | TLS en surcouche                   | Chiffrement natif intégré           |
| **Ports utilisés**            | TCP port 80 / 443                   | UDP port 443                        |
| **Performance**               | Plus lent en cas de latence réseau  | Plus rapide grâce à moins d'allers-retours |
| **Cas de mobilité**           | Problèmes lors de changement IP     | Gestion plus simple grâce aux IDs de connexion |


## 3. Comparaison pratique sur les traces

### 3.1 Établissement de connexion

**HTTP/1.1** (trace précédente) :  
- Connexion TCP établie avec des paquets **SYN**, **ACK** et **SYN-ACK** (3-way handshake).  
- Puis, début des échanges HTTP.

**HTTP/3** (trace QUIC) :  
- Pas de handshake TCP visible.  
- Paquet **Initial** avec des messages **CRYPTO** pour démarrer TLS directement dans le protocole QUIC.  
- Exemple :
   ```
   1292 Initial, DCID=063283dcf1b2e9e, PKN: 1, CRYPTO, PADDING
   ```

### 3.2 Gestion des paquets et flux

**HTTP/1.1** :  
- Les paquets sont envoyés en séquence. Si un paquet est perdu, tous les autres paquets sont bloqués jusqu’à la récupération (Head-of-Line Blocking).  
- Exemple d'échange fragmenté avec `206 Partial Content` dans la trace.

**HTTP/3** :  
- Les flux sont indépendants. Les paquets perdus n’affectent pas les autres flux.  
- Exemple de **Protected Payload** :
   ```
   Protected Payload (KP0)
   ```

### 3.3 Ports utilisés

- **HTTP/1.1** : Utilise **TCP** sur le port **80** ou **443**.
- **HTTP/3** : Utilise **UDP** sur le port **443**.


## 4. Points forts et limites pratiques

### **HTTP/3 (QUIC)** : Avantages observés
1. **Moins d’allers-retours** pour établir la connexion (grâce à 0-RTT).
2. **Flux indépendants** améliorant les performances en cas de pertes de paquets.
3. **Réduction de la latence** due à l’intégration de TLS dans QUIC.

### **HTTP/1.1** : Limitations pratiques
1. **Blocage des flux** (Head-of-Line Blocking) en cas de pertes de paquets.
2. **Établissement de connexion plus lent** (3-way handshake + TLS).

HTTP/3 représente une évolution significative en termes de latence, de mobilité et de performance globale.
