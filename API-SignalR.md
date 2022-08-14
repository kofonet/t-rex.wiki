# SignalR API

## Error

direction: server -> player

data:
```
{
  code: string
  message: string
}
```

## Lobby

### JoinGame

direction: player -> server

data:
```
{
  playerId: string
}
```

Linking playerId with signalR connection. Should be called right after opening connection.

### PlayerJoined

direction: server -> player

data:
```
{
  playerId: string,
  nickname: string
}
``` 

### KickPlayer

direction: player -> server

data:
```
{
  playerId: string
}
```

Only master is allowed.

### LeaveGame

direction: player -> server

data: empty

### PlayerLeft

direction: server -> player

data:
```
{
  playerId: string
}
```

### StartGame

direction: player -> server

data: empty

### GameStarted

direction: server -> player

data: empty

## Game

### KeyPressed

direction: player -> server

data:
```
{
  up: bool,
  down: bool,
  left: bool,
  right: bool
}
```

### Tick

direction: server -> player

data:
```
{
  playerPositions: {
    [playerId]: {
      x: int,
      y: int,
      score: number
    }
  },
  obstaclePositions: [{
    type: string,
    x: int,
    y: int,
  }],
  speed: number
}
```

### GameEnded

direction: server -> player

data: empty
