### Introspection Flow Configuration
We have to follow the below configurations for setuping the introspection flow in the Keycloak.

#### Create the client
Create client is `klight-api-gateway-openid-connect-authorize-code` this is support OpenID connection where API Gateway can connect the Keycloak server through this client

* Click "Client" in the left sidebar menu
* Click "Create Client" button
* Configure the following "General Setting"
  * Select the client type is "OpenID Connect"
  * Enter the Clent Id: "klight-api-gateway-openid-connect-authorize-code"
  * Enter the Client name: "Klight API Gateway OpenID Connect"
  * Click "Next" button
* Configure the following "Capability config"
  * Enable the "Client authentiction" is On
  * Enable the "Authorization" is On
  * Select only "Standard Flow grants" flow, This option helps to more secure when we have public access client instead of introspection flow
  * Click "Next" button
* Configure the following "Login settings"
  * Enter the "Web origins" is "https://localhost"
  * Enter the "Valid redirect URIs" is "https://localhost/oauth2/callback"
* Click "Save" button
* Select "Credentials" tab once created the client
  * Select the "Client Authenticator" is "Client Id and Secret"
  * Click "Generate" new "Client Secret"

<!-- **Note**: Docker configuration
* Configure the following "Login settings"
  * Enter the "Web origins" is "https://localhost"
  * Enter the "Valid redirect URIs" is "https://localhost/oauth2/callback" -->

#### Create the user
In this flow, we have to create a new user authenticate the server
* Click "Users" in the left sidebar menu
* Click "Create new user" button
* Enabled the "Email verfied" is "On"
* Enter the "General" information
  * Username : "my-user"
  * Email : "my-user@test.com"
  * Firstname : "my"
  * Lastname : "user"
* Click the "Create" button
* Click the "Credentials" tab
  * Click the "Set password" button
  * Entered the "Password and "Password confirmation" is "test"
  * Disabled the "Temporary" is Off
  * Click "Save" button
  * Click the "Save password"

Note: if we are not set the email, first name and last name, while get token, we will get error "Account is not fully set up [invalid_grant]

#### OpenID configuration API Gateway (For localhost or Docker Compose)
Following configuration need to add in the `config-local.yaml` file
```yaml
openid:
  discovery_url: "http://127.0.0.1:8080/realms/klight-api-gateway/.well-known/openid-configuration"
  client_id: klight-api-gateway-openid-connect-authorize-code
  client_secret: iO2tmN0XvGfG7RpbANewVB78ZTZMPylP
  flow_type: authorization_code
  ssl_verify: "yes"
  session_secret: "jjjjOjjl*nnnPPPPP767"
  token_validation: 
    type: introspection
    endpoint: http://127.0.0.1:8080/realms/klight-api-gateway/protocol/openid-connect/token/introspect
  authentication:
    flow_type: authorization_code
    validate_scope: true
    scope: "openid email profile"
    redirect_uri: "/oauth2/callback"
    redirect_uri_scheme: https
```

**Note**: Internal keycloak service connection through 8080 port and accessing through 8080 in browser 


**Note:** We can client credentials in the secure YAML file `config-secuirty.yaml`, in that case, we can avoid credentials information from `config.yaml` file
```yaml
openid:
  client_id: klight-api-gateway-openid-connect-authorize-code
  client_secret: iO2tmN0XvGfG7RpbANewVB78ZTZMPylP
  session_secret: "jjjjOjjl*nnnPPPPP767"
```

#### Get the token from the Keycloack server
We are testing the this flow in the browser, this flow redirect to Keycloak site to authenticate the username and password first. 
Open Brower and enter our API Gateway endpoint. 
```shell
http://localhost:8081/oauth2/authoirse
```
It will redirect to Keycloak login screen where we have to enter the username and password. Enther username and password which we have created in the user section
```shell
username: "my-user"
password: "test"
```
Keycloak redirect "/callback" API in the API gateway once successfully authenticated. The API geteway validate the request with session information as part of "/callback" URL and return the token information. Following response we are able to see in the browser
```json
{
  "access_token": "eyJhbGciOiJSUzI1NiIsInR5cCIgOiAiSldUIiwia2lkIi",
  "refresh_token": "eyJhbGciOiJIUzUxMiIsInR5cCIgOiAiSldUIiwia2lkIiA6I",
  "id_token": "eyJhbGciOiJSUzI1NiIsInR5cCIgOiAiSldUIiwia2lkIiA6ICJP",
  "access_token_expiration": 1735469972
}
```

Execute the following command of endpoint of API Gateway
```shell
curl --location 'http://localhost:8081/item-service/items' \
--header 'Authorization: Bearer eyJhbGciOiJSUzI1NiIsInR5cCIgOiAiSldUIiwia2lkIiA6ICJP'
```
Response 
```json
{"items":[{"id":"100001","name":"Item 1"},{"id":"100002","name":"Item 2"}]}
```

#### Retrieve the JWKS:
Use the jwks_uri to get the public keys:
```shell
curl -s http://127.0.0.1:8080/realms/klight-api-gateway/protocol/openid-connect/certs
```
example
```json
{
    "keys": [
        {
            "kid": "abc123",
            "kty": "RSA",
            "alg": "RS256",
            "use": "sig",
            "n": "base64url-encoded-modulus",
            "e": "AQAB"
        }
    ]
}
```