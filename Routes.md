# HTML

* ```GET /StaticPagesController#root```

# Frontend Routes 

* ```/#login```
* ```/#signup```
* ```/server/serverId/channelId```
* ```/#home/```
(Actual discord only has channels...) 
(Direct messages will be special servers) 

# Back End 

## Users 
* ```GET /api/user/:id``` -> used for acquiring user information
* ```PATCH /api/user/:id``` -> used for editing user information, mostly avatar 
* ```POST /api/users``` -> used for creating new user 
## Server
* ```GET /api/servers``` -> show servers that a user is participating in 
* ```GET /api/server/:id``` -> Show server information (channels, userlists ect.)
* ```POST /api/servers``` -> make new server 
* ```PATCH /api/server/:id``` -> Edit server information  
* ```DELETE /api/servers/:id``` -> delete server 
## Channel
* ```POST /api/server/serverId/channel``` -> makes a new channel 
* ```DELETE /api/channel/:id``` -> deletes channel
* ```PATCH /api/channel/:id``` -> updates channel information

Private messages will be handled through making a private server. 


