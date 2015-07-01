# Envoi de messages
L'envoi de message se fait au travers d'un èvenement sur les Websocket.

### Évenements Websocket:
Ce message doit etre envoyé par Websocket par un des èvenements qui suivent.

A tout les joueurs: `chat:global:post`

A son coté (Terrien, Stralien): `chat:side:post` _(non implémenté)_

A son équipe/escouade: `chat:team:post`

Au Support: `chat:support:post` _(non implémenté)_

### Format
Tout message envoyé par ce biais doit respecter le Format ci-dessous.

```coffee
monMessage:
    type: 'msg',
    time: date,
    content: 'Hello world'
```

# Réception de Messages
Les èvenements suivants seront appelés lorsque vous recevez un message.

D'un joueur sur le chat global `chat:global:in`

Sur le chat de faction (Terrien, Stralien) `chat:side:in` _(non implémenté)_

Sur le chat d'équipe `chat:team:in`

Sur le chat du Support `chat:support:in` _(non implémenté)_

### Format
Tout message recu par ce biais respecte le format ci-dessous.

```coffee
monMessage:
    sender: 'example'
    type: 'msg',
    time: date,
    content: 'Hello world'
```

