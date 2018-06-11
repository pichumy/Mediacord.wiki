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
| ```private```     | boolean   | optional              |

* Private is for personal conversations 

```Server Membership```

| column name       | data type | details               |
|-------------------|-----------|-----------------------|
| ```id```          | integer   | not null, primary key |
| ```server_id```   | integer   | not null, foreign key |
| ```user_id```     | integer   | not null, foreign key | 

* A server has many users 
* A user belongs to many servers 

``` Channels ```

| column name       | data type | details                |
|-------------------|-----------|------------------------|
| ```id```          | integer   | not null, primary key  |
| ```name```        | string    | not null, indexed      |
| ```server_id```   | integer   | not null, foreign key  |

* Servers have many channels. 


```Messages``` 

| column name       | data type | details                |
|-------------------|-----------|------------------------|
| ```id```          | integer   | not null, primary key  |
| ```text```        | text      | not null               |
| ```channel_id```  | integer   | not null, foreign key  |
| ```user_id```     | integer   | not null, foreign key  |

* If the user_id of the last message is the same as the user_id of the next message, combine them into one message block. 
* Messages belong to one channel. 


