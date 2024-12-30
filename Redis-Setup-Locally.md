### Run Redis container locally
Run the following command to run the mongo db containe locally
```shell
cd klight-api-gateway
docker run --name klight-api-gateway-redis -p 6379:6379 -d redis:7.4.1-alpine redis-server --save 60 1 --loglevel warning --requirepass "redis-mas-pass"
```

There are several different persistence strategies to choose from. This one will save a snapshot of the DB every 60 seconds if at least 1 write operation was performed (it will also lead to more logs, so the loglevel option may be desirable). If persistence is enabled, data is stored in the VOLUME /data, which can be used with --volumes-from some-volume-container or -v /docker/host/dir:/data




### Referene
* https://hub.docker.com/_/redis
* https://www.docker.com/blog/how-to-use-the-redis-docker-official-image/
* https://redis.io/docs/latest/operate/oss_and_stack/management/security/acl/
