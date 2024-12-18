
# Rapport d’analyse HTTP : fonctionnement et explication de la trame

# Image de l'échange analysé

![Capture d'écran 2024-12-18 155349](https://github.com/user-attachments/assets/e6955618-0cb7-4a13-8c82-afe1c601e787)


## 1. Explication du fonctionnement du web : architectures et protocoles
Le **Web** repose sur une architecture **client-serveur** :
- **Client** : Une machine (souvent un navigateur web) envoie des requêtes HTTP pour obtenir des ressources.
- **Serveur** : Répond aux requêtes en fournissant les ressources demandées (ex. pages HTML, fichiers CSS, images, etc.).

### Protocoles utilisés :
1. **HTTP (HyperText Transfer Protocol)** : Protocole applicatif permettant le transfert des ressources.
2. **TCP (Transmission Control Protocol)** : Protocole de transport fiable sous-jacent qui garantit l'intégrité des données.
3. **IP (Internet Protocol)** : Protocole réseau assurant l'acheminement des paquets entre client et serveur.



## 2. Explication des étapes de l’échange identifié
L’échange observé dans la trace suit les étapes classiques d'une requête HTTP/1.1 :

1. **Requête initiale** : Le client envoie une requête HTTP.  
   Exemple dans la trace :
   ```http
   GET /edgedl/diffgen-puffin/... HTTP/1.1
   Host: example.com
   ```

2. **Réponse du serveur** : Le serveur retourne un code de statut et éventuellement la ressource :  
   - **Code `200 OK`** : La ressource est envoyée intégralement.
   - **Code `206 Partial Content`** : Une portion de la ressource est renvoyée, ce qui permet les téléchargements segmentés.

3. **Transfert des données** : Les données sont transférées via TCP.  
   Exemple :
   ```http
   HTTP/1.1 200 OK
   Content-Type: text/css
   Content-Length: 3456
   ```

4. **Clôture de la connexion** : Une fois les échanges terminés, la session TCP est fermée.


## 3. Rôles respectifs des machines intervenant dans l’échange
- **Client (2a02:a03f:61bc:5101:...)** :  
  Il initie la communication en envoyant des requêtes HTTP (`HEAD` et `GET`) pour récupérer des ressources spécifiques (ex : fichiers CSS, JavaScript ou images).

- **Serveur (2600:1900:4110:86f:...)** :  
  Il reçoit les requêtes, les traite, et envoie des réponses appropriées avec les ressources demandées.



## 4. Analyse des champs d'en-tête HTTP à partir de la trace

### Exemple 1 : Requête `HEAD`
```http
HEAD /edgedl/diffgen-puffin/... HTTP/1.1
Host: example.com
```
- **Méthode** : `HEAD` (demande les métadonnées sans le contenu).
- **Version HTTP** : `HTTP/1.1`.
- **Champ `Host`** : Spécifie le nom de domaine cible.

### Exemple 2 : Requête `GET`
```http
GET /css/style.min.css HTTP/1.1
Host: example.com
```
- **Méthode** : `GET` (demande complète de la ressource).
- **Champ `Host`** : Nom du domaine.
- **Version HTTP** : `HTTP/1.1`.

### Exemple 3 : Réponse `206 Partial Content`
```http
HTTP/1.1 206 Partial Content
Content-Range: bytes 0-1000/4000
Content-Type: application/javascript
Content-Length: 1001
```
- **Code d'état** : `206 Partial Content` (envoi d'une portion de la ressource).  
- **Champ `Content-Range`** : Indique la partie de la ressource envoyée.  
- **Champ `Content-Type`** : Type MIME (ex : `application/javascript`).  
- **Champ `Content-Length`** : Taille des données envoyées.

## 5. Protocole de transport et numéros de port utilisés
- **Protocole de transport** : **TCP** (Transmission Control Protocol).  
- **Port destination** : `80` (port standard pour HTTP).

### Justification de l’usage de TCP :
- **Fiabilité** : TCP garantit un transfert de données sans perte grâce aux mécanismes d'acquittement et de contrôle d’erreur.  
- **Transmission ordonnée** : Les paquets arrivent dans l’ordre correct.  
- **Adapté au protocole HTTP** : Les pages web et fichiers nécessitent une transmission complète et fiable.


## 6. Étapes d’un échange HTTP/1.1 classique

### 1. Requête initiale
Exemple :  
```http
GET /banner.svg HTTP/1.1
Host: example.com
```

### 2. Réponse du serveur
Exemple :  
```http
HTTP/1.1 200 OK
Content-Type: image/svg+xml
Content-Length: 5432
```

### 3. Transfert des données
Le contenu de la ressource est transmis via TCP.

### 4. Fermeture de la connexion
Une fois les données transmises, la connexion TCP est fermée proprement.


