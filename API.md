# Error

direction: server -> player

data:
```
{
  code: string
  message: string
}
```

# Lobby

## Create Game

### createGame

direction: player -> server

data:
```
{
  nickname: string
}
```

Create new game lobby. Set player as lobby master. Send creator _gameCreated_ message or error.

posible error codes:

* nicknameMissing
* nicknameTooLong
* nicknameInvalid
* nicknameIsTaken

### gameCreated

direction: server -> player

data:
```
{
  gameId: string,
  playerId: string
}
```

Show created lobby.

## Join Game

### joinGame

direction: player -> server

data:
```
{
  gameId: string,
  nickname: string
}
```

Join player to given lobby. Send _joined_ message to player, send _playerJoined_ message to others.

### joined

direction: server -> player

data:
```
{
  playerId: string,
  players: {
    [playerId: string]: {
      nickname: string
    }
  }
}
```

Show game lobby.

### playerJoined

direction: server -> player

data:
```
{
  id: string,
  nickname: string
}
```

Add received player to playerList.

## Leave Game

### leaveGame

direction: player -> server

data: empty

Remove player from game lobby. Send all _playerLeft_ message.

### playerLeft

direction: server -> player

data: `string (playerId)`

If it is me, leave lobby and switch to main menu; else remove player from playerList.

# Game

# Hall of Fame