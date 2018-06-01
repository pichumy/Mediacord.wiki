# Frontend Routes 

* /login
* /signup
* /server 
* /server/server_id/channel 
(Actual discord only has channels...) 
* /server/new
* /server/server_id/channel/new

# API Endpoints

## User 
* PATCH /api/user/id -> used for editing user information, mostly avatar 
* POST /api/users -> used for creating new user 
## Server 
* GET /api/server/id -> Show server information (channels, userlists ect.)
* POST /api/servers -> make new server 
* PATCH /api/server/id -> Edit server information  
## Channel
* POST /api/server/server_id/channel -> makes a new channel 
* POST /api/server/server_id/channel/channel_id -> Posts a new message to a channel 
* DELETE /api/server/server_id/channel/channel_id

Not sure exactly how to implement private messages yet. 