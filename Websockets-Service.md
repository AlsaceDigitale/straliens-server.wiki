Vous trouverez un service WebSockets basé sur Socket.io qui simplifie l'envoi de messages aux clients. Il regroupe les connexions WebSocket par utilisateur (par ex. si l'utilisateur a plusieurs onglets ouverts avec l'application), ou encore propose des méthodes pour envoyer un message à un utilisateurs (tous les onglets), ou encore à une équipe.

## Usage

```coffee
ws = require '../websockets/websockets' # adapter le path au besoin
```

## API

##### **`.io`**
Propriété contenant l'objet Socket.IO. Normalement, vous n'avez aucune raison de l'utiliser.

```coffee
ws.io.emit 'subject:verb', 'my', ['datas'] # broadcast. Une méthode de raccourci est aussi proposée ci-dessous.
```

##### **`.broadcast action, datas...`**
Envoie un message à tous les clients.

```coffee
ws.broadcast 'subject:verb', 'my', ['datas']
```

##### **`.sendToUser user, action, datas...`**
Envoie un message à un utilisateur, sur toutes ses connexions (onglets, périphériques...).

```coffee
# avec un object sequelize
User = require '../models/user'
User.findById 1
    .then (user) ->
        return unless user
        ws.sendToUser user, 'subject:verb', 'my', ['datas']
# par ID d'utilisateur directement
ws.sendToUser id: userId, 'subject:verb', 'my', ['datas']
```

##### **`.sendToUsers sender, action, datas...`**
Envoie un message à tout les utilisateurs, sur toutes ses connexions (onglets, périphériques...) excepté l'envoyeur.

```coffee
# avec un object sequelize
User = require '../models/user'
User.findById 1
    .then (user) ->
        return unless user
        ws.sendToUsers user, 'subject:verb', 'my', ['datas']
# par ID d'utilisateur directement
ws.sendToUsers id: userId, 'subject:verb', 'my', ['datas']
```

##### **`.sendToUserTeam user, action, datas...`**
Envoie un message à toutes les connexions des membres d'une équipe, en spécifiant un utilisateur.

```coffee
# avec un object sequelize
User = require '../models/user'
User.findById userId
    .then (user) ->
        return unless user
        ws.sendToUserTeam user, 'subject:verb', 'my', ['datas']
# par ID de team directement
ws.sendToUserTeam teamId: teamId, 'subject:verb', 'my', ['datas']
```

##### **`.sendToTeam team, action, datas...`**
Envoie un message à toutes les connexions des membres d'une équipe.

```coffee
# avec un object sequelize
Team = require '../models/team'
Team.findById teamId
    .then (team) ->
        return unless team
        ws.sendToTeam team, 'subject:verb', 'my', ['datas']
# par ID de team directement
ws.sendToTeam id: teamId, 'subject:verb', 'my', ['datas']
```

## Événements

##### **`ws.on 'connection', (socket) ->`**
C'est l'événement `connection` de Socket.IO, fourni tel quel. Le callback prend un argument `socket` qui est une connexion Socket.IO classique où l'on peut utiliser `.on` ou `.emit`.

##### **`ws.on 'connection.authenticated', (socket) ->`**
C'est l'événement que vous devriez utiliser quand vous voulez communiquer avec des connexions de clients normaux et authentifiés. Le callback prend un argument `socket` qui est une connexion Socket.IO classique où l'on peut utiliser `.on` ou `.emit`.

## Recevoir des ordres

Jusque là, nous avons vu comment envoyer des messages au client. Mais comment écouter des événements pour que le client puisse vous envoyer des "ordres" ? Avec la documentation ci-dessus, vous savez déjà le faire.

```coffee
ws.on 'connection.authenticated', (socket) ->
    socket.on 'client:action', (some, client, data) ->
        socket.emit 'server:answer', 'Hello, thank you for sending us your datas'
```