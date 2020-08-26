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
  - > you have to follow this scenario
