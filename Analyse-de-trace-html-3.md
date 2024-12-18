
# Rapport d’analyse HTTP/3 : fonctionnement et explication de la trame QUIC  

# Image de l'échange analysé

![image](https://github.com/user-attachments/assets/ae20e52a-2c34-4c53-b894-b14169ac6a96)


## 1. Explication du fonctionnement du web avec HTTP/3 et QUIC

### **Architecture** :
HTTP/3 repose sur un modèle **client-serveur** similaire à HTTP/1.1 et HTTP/2, mais utilise **QUIC** au lieu de TCP.

### **Protocole QUIC** :
- **QUIC (Quick UDP Internet Connections)** : Protocole de transport basé sur **UDP** conçu pour remplacer TCP. Il intègre des fonctionnalités comme la gestion de flux et le chiffrement TLS dans la couche transport.
- **HTTP/3** : Protocole applicatif qui utilise QUIC comme couche de transport pour une latence réduite et une meilleure performance.


## 2. Explication des étapes de l’échange identifié

### Aperçu des trames analysées :
1. **Initial** :  
   Exemple dans la trace :  
   ```
   DCID=063283dcf1b2e9e, PKN: 1, CRYPTO, PADDING, PING
   ```
   - **Initial Packet** : Débute la connexion QUIC et contient des **messages cryptographiques** pour établir TLS.

2. **Handshake** :  
   Exemple :  
   ```
   Handshake, SCID=e63283dcf1b2e9e
   ```
   - L’étape d’établissement de connexion continue avec les **paquets Handshake** qui échangent les clés cryptographiques nécessaires.

3. **Protected Payload** :  
   Exemple :  
   ```
   Protected Payload (KP0)
   ```
   - **Paquets protégés** : Une fois la connexion sécurisée établie, les échanges sont chiffrés.


## 3. Rôles respectifs des machines intervenant dans l’échange
- **Client (2a02:a03f:61bc:5101:...)** :  
  Envoie des paquets **Initial** et **Handshake** pour établir la connexion QUIC et commence l’échange HTTP/3.

- **Serveur (2a00:1450:400e:801:...)** :  
  Répond avec les paquets **Handshake** et **Protected Payload**, établissant la connexion sécurisée et transférant les données.


## 4. Analyse des champs QUIC à partir de la trace

### Exemple 1 : Paquet **Initial**
```plaintext
1292 Initial, DCID=063283dcf1b2e9e, PKN: 1, CRYPTO, PADDING
```
- **DCID** : Destination Connection ID (identifie la connexion cible).
- **PKN** : Packet Number (numéro de paquet unique pour éviter les doublons).
- **CRYPTO** : Contient des messages TLS pour l’établissement sécurisé de la connexion.
- **PADDING** : Ajoute des données de remplissage pour uniformiser la taille des paquets.

### Exemple 2 : Paquet **Handshake**
```plaintext
Handshake, SCID=e63283dcf1b2e9e
```
- **SCID** : Source Connection ID (identifie l’origine de la connexion).

### Exemple 3 : Paquet **Protected Payload**
```plaintext
Protected Payload (KP0)
```
- **Protected Payload** : Paquet contenant des données chiffrées après l’établissement de TLS.


## 5. Protocole transport utilisé et justification

- **Protocole** : **QUIC** basé sur **UDP**.  
- **Ports** :  
   - Source/Destination : Non visibles ici, mais généralement **UDP port 443** pour HTTP/3.

### **Justification de l’usage de QUIC** :
- **Réduction de la latence** : QUIC permet d’établir une connexion en un aller-retour grâce à l’intégration de TLS.
- **Résistance à la perte de paquets** : Contrairement à TCP, QUIC ne bloque pas les flux indépendants en cas de perte.
- **Chiffrement natif** : Toutes les connexions QUIC sont chiffrées par défaut.


## 6. Étapes d’un échange HTTP/3 (QUIC)

1. **Initial Packet** :  
   Le client envoie un paquet `Initial` avec les premiers messages **CRYPTO** pour démarrer TLS.

2. **Handshake** :  
   Le serveur répond avec un paquet `Handshake` contenant des messages TLS.

3. **Protection de la connexion** :  
   Une fois la session sécurisée, les paquets **Protected Payload** contiennent les données chiffrées.

4. **Transfert de données HTTP/3** :  
   Les échanges de requêtes et réponses HTTP sont transportés dans les paquets QUIC.


