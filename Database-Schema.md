```Users```

| column name           | data type | details                   |
|-----------------------|-----------|---------------------------|
| ```id```              | integer   | not null, primary key     |
| ```username```        | string    | not null, indexed, unique |
| ```password_digest``` | string    | not null                  |
| ```session_token```   | string    | not null, indexed, unique |
| ```avatar_url```      | string    | optional, indexed         |
| ```offline```         | boolean   | not null                  | 

```Servers``` 

| column name       | data type | details               |
|-------------------|-----------|-----------------------|
| ```id```          | integer   | not null, primary key |
| ```name```        | string    | not null, indexed     |
| ```avatar_url```  | string    | optional, indexed     |

# User-Server Connection

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| server_id   | integer   | not null, foreign key |
| user_id     | integer   | not null, foreign key | 

A server has many users, a user belongs to many servers 

# Groups 

| column name | data type | details                |
|-------------|-----------|------------------------|
| id          | integer   | not null, primary key  |
| name        | string    | not null, indexed      |
| server_id   | integer   | not null, foreign key  |

A server has many groups 

# Channels 

| column name | data type | details                |
|-------------|-----------|------------------------|
| id          | integer   | not null, primary key  |
| name        | string    | not null, indexed      |
| group_id    | integer   | not null, foreign key  |
| user_id     | integer   | optional, foreign key  | 

This user_id is for private conversations! 

# Log 

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| channel_id  | string    | not null              |

# Messages 

| column name | data type | details                |
|-------------|-----------|------------------------|
| id          | integer   | not null, primary key  |
| text        | text      | not null               |
| log_id      | integer   | not null, foreign key  |
| user_id     | integer   | not null, foreign key  |

If the user_id of the last message is the same as the user_id of the next message, combine them into one message block. 

# User List 

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| server_id   | integer   | not null              |

# User Groups / Roles (online / offline, any other roles) 

| column name  | data type | details                   |
|--------------|-----------|---------------------------|
| id           | integer   | not null, primary key     |
| name         | string    | not null                  |
| user_list_id | integer   | not null, foreign key     |
| color        | string    | not null, default: black  |  


