# Web Socket Documention
> all web socket required **`auth bearer`** token at the {path}

# WS Endpoints

- `/ws/{bearer_token}/{id}`
  - > to connect specific game, you should join the game before

- `/ws/worldchat/{bearer_token}/{id}`
  - > to connect the world wide chat
> send this object: **Content-Type: JSON**
 ```   
      {
        UserId: user_id,
        Type: "text",
        Message: "message context string",
        Fullname: "full name of user"
      }


type should be "text" or {"voice" > coming soon}
```

- `/ws/{bearer_token}`
  - > this will allow you to know if their a new game or if any new join occurred

> send this object: **Content-Type: JSON**
 ```   
      {
        UserId: user_id,
        Type: "text",
        GameId: game_id
      }

type should be "newgame" if you create new game
type should be "newjoin" if you join the game
please insure you send it after successfully hit the apis this will allow others to know what the event happend
```