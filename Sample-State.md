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
        groups: {
          general: {
            name: 'General',
            channels : {
              wizards: {
                name: 'wizards',
                log: [{message}, {message2}, {message3}]
              }
            }
          }
        }
        
      }
    }
    ui: {
      loading: false 
    }
  } 
}