# API - HTTP

## Lobby

### Create

In
```
{
  "nickname": string
}
```

Out
```
{
  "lobbyId": string,
  "playerId": string
}
```

Creates new lobby, sets you as a master.

Username should be "\w{3,15}"

Returns lobbyId, your playerId

### Join

In
```
{
  "nickname": string,
  "lobbyId": string
}
```

Out
```
{
  "playerId": string,
  "players": {
    [playerId]: {
      "nickname": string,
      "isMaster": bool
    }
  }
}
```

Join to existing lobby.

## Hall of Fame

### GetTop

In
```
count: number (default 5)
```
Out
```
[{
  "id": string,
  "nickname": string,
  "score": number,
  "createdAt": string
}]
```

Get top score of all time!
