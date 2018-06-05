```javascript
{ 
  entities:{
    users: {
        1: {
          id: 1, 
          username: Gandalf, 
          avatar_url: 'wizards/gandalf.jpg',
          offline: true 
        }
        2: {
          ...
        }
    }
    servers: {
      1: {
        id: 1, 
        name: Mordor, 
        avatar_url: 'evil/landscape.jpg'
        user_list: {
          user_ids... 
          }
      }
    }
    channels : {
      1: {
        id: 1
        name: 'wizards',
      }
    }
    messages : {
      1: {
        id: 1, 
        text: "blah blah blah"
        user_id: 1
      }
    }
  ui: {
    loading: false 
  }
  session: {
    id: 1 
  }
}
```
