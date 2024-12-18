
# Rapport d’analyse HTTP : fonctionnement et explication de la trame 

# Image de l'échange analysé
![Capture d'écran 2024-12-18 155349](https://github.com/user-attachments/assets/e6955618-0cb7-4a13-8c82-afe1c601e787)


## 1. Explication du fonctionnement du web : architectures et protocoles
Le **Web** repose sur une architecture **client-serveur** :
- **Client** : La machine qui envoie des requêtes HTTP pour récupérer des ressources.
- **Serveur** : Machine qui répond aux requêtes HTTP et fournit les ressources demandées.

### Protocoles impliqués :
- **HTTP (HyperText Transfer Protocol)** : Protocole applicatif pour l'échange de données.
- **TCP (Transmission Control Protocol)** : Protocole de transport assurant fiabilité et ordre des données.
- **IP (Internet Protocol)** : Acheminement des paquets.


## 2. Explication des étapes de l’échange identifié
La capture montre plusieurs requêtes HTTP envoyées depuis une **source** vers une **destination**, avec des réponses adaptées :

1. **Requête `HEAD`** :
   ```http
   HEAD /edgedl/diffgen-puffin/hfnkpimlhgieaddgfemjhofmblmnlb/4e326f32feda3ae... HTTP/1.1
   ```
   - Le client vérifie la ressource sans en demander le contenu complet.

2. **Réponses `200 OK`** :
   Exemple :
   ```http
   HTTP/1.1 200 OK
   Content-Type: application/javascript
   ```
   - Indique que la ressource demandée est disponible.

3. **Requête `GET` avec réponse partielle `206 Partial Content`** :
   Exemple :
   ```http
   GET /edgedl/diffgen-puffin/... HTTP/1.1
   HTTP/1.1 206 Partial Content
   Content-Range: bytes 0-1059/...
   ```
   - Cette réponse montre un téléchargement fragmenté.


## 3. Rôles respectifs des machines intervenant dans l’échange
- **Client** : `2a02:a03f:61bc:5101:...`  
  Il envoie des requêtes HTTP (`HEAD` et `GET`) pour récupérer des ressources web.

- **Serveur** : `2600:1900:4110:86f:...`  
  Il répond aux requêtes avec les ressources et les codes d'état HTTP appropriés.


## 4. Analyse des champs d'en-tête HTTP à partir de la trace

### Exemple 1 : Requête `HEAD`
```http
HEAD /edgedl/diffgen-puffin/hfnkpimlhgieaddgfemjhofmblmnlb/4e326f32feda... HTTP/1.1
```
- **Méthode** : `HEAD`  
  Vérifie l’existence de la ressource sans renvoyer le contenu.
- **Version** : `HTTP/1.1`  
- **Chemin** : `/edgedl/diffgen-puffin/...`

### Exemple 2 : Requête `GET`
```http
GET /css/style.min.css HTTP/1.1
```
- **Méthode** : `GET`  
  Demande le fichier `style.min.css`.
- **Version** : `HTTP/1.1`

### Exemple 3 : Réponse `206 Partial Content`
```http
HTTP/1.1 206 Partial Content
Content-Range: bytes 0-1059/123456
Content-Type: application/javascript
```
- **Code d'état** : `206 Partial Content`  
  Réponse partielle pour un téléchargement fragmenté.
- **Champ `Content-Range`** : Spécifie les octets renvoyés (ex : `0-1059`).
- **Content-Type** : `application/javascript`.


## 5. Protocole de transport et numéros de port utilisés
- **Protocole de transport** : **TCP**  
- **Port destination** : `80` (standard HTTP).  

### Justification de l’usage de TCP :
- **Fiabilité** : Garantit un transfert sans erreur grâce aux mécanismes d'acquittement.  
- **Transmission ordonnée** : Les paquets arrivent dans l’ordre attendu.  
- **Adapté à HTTP** : HTTP nécessite un transfert complet et fiable pour afficher les ressources.


## 6. Étapes d’un échange HTTP/1.1 classique à partir de la trace
1. **Requête `HEAD`** : Le client interroge l'existence d'une ressource.  
2. **Réponse `200 OK`** : Le serveur confirme que la ressource est disponible.  
3. **Requête `GET`** : Le client demande une ressource spécifique (`style.min.css`).  
4. **Réponse `206 Partial Content`** : Le serveur renvoie une partie de la ressource pour permettre un téléchargement segmenté.  
5. **Clôture** : La connexion TCP est fermée après transfert.

