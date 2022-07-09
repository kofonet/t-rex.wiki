# API - HTTP

## Lobby

### Create

In
```
{
  "playerName": string
}
```

Out
```
{
  "lobbyId": string
}
```

Creates new lobby, sets you as a master.

Username should be "\w{3,15}"

Returns lobby id.

### Join

In
```
{
  "playerName": string,
  "lobbyId": string
}
```

Out
```
```

Join to existing lobby.