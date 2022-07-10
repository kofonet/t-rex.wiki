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

## JoinGame

direction: player -> server

data:
```
{
  playerId: string
}
```

## PlayerJoined

direction: server -> player

data:
```
{
  nickname: string
}
```

## StartGame

direction: player -> server

data: empty

## GameStarted

direction: server -> player

data: empty

## KeyPressed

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

## Tick

direction: server -> player

data:
```
{
  playerPositions: {
    string: {
      x: int,
      y: int,
      alive: bool
    }
  },
  obstaclePositions: [{
    type: string,
    x: int,
    y: int,
  }],
  speed: int
}
```
