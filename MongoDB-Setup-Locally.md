

### Run Mongo DB container locally
Run the following command to run the mongo db containe locally
```shell
docker run --name klight-api-gateway-mongo -p 27017:27017 -e MONGO_INITDB_ROOT_USERNAME=klight-api-gateway -e MONGO_INITDB_ROOT_PASSWORD=klight-api-gateway -d amd64/mongo:8.0.3
```


### Referene
* https://hub.docker.com/_/mongo
* https://hub.docker.com/r/amd64/mongo/
* https://github.com/neoxic/lua-mongo
