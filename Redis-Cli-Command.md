#### Connecting via `redis-cli`
```shell
docker run --network host -it --rm redis:7.4.1-alpine redis-cli -h localhost
```
The --network host option allows the container to share the host's network stack, enabling 127.0.0.1 to refer to the host.

### Login
```shell
localhost:6379> ping
(error) NOAUTH Authentication required.
localhost:6379> AUTH password
(error) WRONGPASS invalid username-password pair or user is disabled.
localhost:6379> AUTH redis-mas-pass
OK
localhost:6379> ping
PONG
localhost:6379> KEYS *
(empty array)
```

#### List keys
```shell
KEYS *
```
Output
```shell
localhost:6379> KEYS *
1) "openid_authorisation_code::session:R_QcQEZw7fws2eWPADkwW6r7MovJ-1x3KyuLjTNchDc"
2) "openid_authorisation_code::session:mjEWICiPJTKzAvidXBMvArzmPJ7ZBKHELUztcvNPCHA"
3) "openid_authorisation_code::session:WCWX65nOZ5JaPeZ741qNG5Uj2J_2-LHar2FMBC5aJOk"
```

#### Get key value
```shell
GET openid_authorisation_code::session:WCWX65nOZ5JaPeZ741qNG5Uj2J_2-LHar2FMBC5aJOk
```

#### Get key type
```shell
TYPE openid_authorisation_code::session:WCWX65nOZ5JaPeZ741qNG5Uj2J_2-LHar2FMBC5aJOk
```

#### Delete key
```shell
 DEL key openid_authorisation_code::session:R_QcQEZw7fws2eWPADkwW6r7MovJ-1x3KyuLjTNchDc
 ```
 
 #### Delete all keys from database
```shell
 FLUSHDB
 ```

 #### Delete all keys from all database
```shell
 FLUSHALL
 ```

 ### Set username and password
In Redis ACL (Access Control List) configuration, the ~* and +@all are used to define access rules for users. Here's a breakdown of what they mean:
`~*`
* This pattern is used to define key access permissions.
* The * symbol acts as a wildcard, so ~* means the user has access to all keys.
* If you wanted to limit the user to specific keys or key patterns, you could replace * with a more specific pattern. For example, ~user:* would restrict access to keys that start with user:.
`+@all`
* This defines command access permissions. The + sign grants the user permission to execute the specified commands, and @all is a built-in group that includes all available Redis commands.
* So, +@all means that the user has permission to run all Redis commands without restriction.

Full Example:
```shell
user customuser on >custompassword ~* +@all
```
* user customuser: This defines a user named customuser.
* on: This means the user is enabled.
* >custompassword: The > symbol sets the user's password to custompassword.
* ~*: The user has access to all keys.
* +@all: The user has permission to execute all Redis commands.

#### List of ACL
```shell
ACL LIST
```

#### Set user
```shell
ACL SETUSER klight-redis-user
```

#### Set password
```shell
ACL SETUSER klight-redis-user on >klight-redis-pass ~kag_openid_session:* &* +get +set +del
```

##### Common Command Categories
* Data Access Commands: `+get, +set, +del, +mget, +mset, etc.`
* Data Structure Commands: `+hget, +hset, +lpush, +lpop, etc.`
* Administrative Commands: `+flushall, +shutdown, +config, etc.`

#### test authentication
```shell
AUTH klight-redis-user klight-redis-pass
```

#### get and set key
```shell
SET kag_openid_session:mykey "myvalue"
GET kag_openid_session:mykey
```

#### delete user
```shell
ACL DELUSER klight-redis-user
```

### Referene
* https://redis.io/docs/latest/develop/tools/cli/

