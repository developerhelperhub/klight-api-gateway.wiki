#### Connecting via `redis-cli`
```shell
docker run --network host -it --rm redis:7.4.1-alpine redis-cli -h localhost
```
The --network host option allows the container to share the host's network stack, enabling 127.0.0.1 to refer to the host.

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

### Referene
* https://redis.io/docs/latest/develop/tools/cli/
