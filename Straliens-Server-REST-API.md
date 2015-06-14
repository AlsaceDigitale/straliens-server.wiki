# Avant de commencer

## Remarques
 - Tous les endpoints sont préfixés par `/api`. AInsi, quand il est noté `/users/:id`, il faut lire `/api/users/:id`.
 - Le format attendu dans les payloads pour les requêtes POST, PUT, etc, est le classique `x-www-form-urlencoded`.

## Sections
Les sections sont des paramètres que vous pourrez ajouter à une URL pour développer le contenu de la réponse.

Par exemple, un utilisateur possède un champ `teamId`. Le corps de l'équipe en elle-même n'est pas incluse dans la réponse par défaut. Pour obtenir en même temps les données de l'utilisateur et celles de l'équipe, il faudra former une URL comme celle-ci : `GET /users/42?sections=team,other_section`. Un champ `team` apparaîtra alors, imbriquant l'équipe dans l'utilisateur. 

Notez que les sections peuvent être également demandés sur des requêtes autres que GET. Par exemple, il est tout à fait possible d'utiliser `?sections=team` sur un `user` en POST, pour obtenir immédiatement les informations sur l'équipe.


# Endpoints

## Users
**Sections :**
 - `team` : l'équipe dont l'utilisateur fait part.

### GET /users
Retourne la liste de tous les utilisateurs, sans pagination.

**Réponse :**
 - OK : `200 OK`
```json
[  
   {  
      "id": 1,
      ...
   },
   {  
      "id": 2,
      ...
   },
   ...
]
```

### POST /users
Crée un utilisateur.

**Réponse :**
 - OK : `201 Created`
 - Header `Location` contenant l'URL de lecture de la ressource.
```json
{  
   "id": 25,
   "nickname": "Test",
   "createdAt": "2015-06-14T14:08:56.000Z",
   "updatedAt": "2015-06-14T14:08:56.000Z",
   "teamId": 1
}
```

### GET /users/:id
Récupère un seul utilisateur, par ID.

**Réponse:**
 - OK : `200 OK`
```json
{  
   "id": 25,
   "nickname": "Test",
   "createdAt": "2015-06-14T14:08:56.000Z",
   "updatedAt": "2015-06-14T14:08:56.000Z",
   "teamId": 1
}
```