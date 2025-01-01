### Keyloack 26.0 Docker container run locally 
Following docker command used to run the keyloack in locally, this server run the username and password are `admin` and `admin`, the port is `8080`.
```shell
docker run -d --name klight-authentication-server -p 8080:8080 \
  -e KEYCLOAK_ADMIN=admin -e KEYCLOAK_ADMIN_PASSWORD=admin \
  quay.io/keycloak/keycloak:26.0 start-dev
```
Note: This server start dev mode with option is `start-dev`

### Test keyloack
Execute the URL on browser, use the username and password "admin" and "admin" to login into keyloack server
```shell
http://localhost:8080/
```