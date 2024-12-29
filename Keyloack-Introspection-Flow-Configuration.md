### Introspection Flow Configuration
We have to follow the below configurations for setuping the introspection flow in the Keycloak.

#### Create the client
Create client is `klight-api-gateway-openid-connect` this is support OpenID connection where API Gateway can connect the Keycloak server through this client

* Click "Client" in the left sidebar menu
* Click "Create Client" button
* Configure the following "General Setting"
  * Select the client type is "OpenID Connect"
  * Enter the Clent Id: "klight-api-gateway-openid-connect"
  * Enter the Client name: "Klight API Gateway OpenID Connect"
  * Click "Next" button
* Configure the following "Capability config"
  * Enable the "Client authentiction" is On
  * Select only "Direct access grants" flow, This option helps to generate the token with "username" and "password" flow, this flow can be used for trusted client such as our application client like Mobile, Backend
  * Click "Next" button
* Configure the following "Login settings"
  * No need to enter any option here for now
* Click "Save" button
* Select "Credentials" tab once created the client
  * Select the "Client Authenticator" is "Client Id and Secret"
  * Click "Generate" new "Client Secret"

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


#### Generate the token
Execute the following comand to generate the token based on above configuration
```shell
curl --location 'http://127.0.0.1:8084/realms/klight-api-gateway/protocol/openid-connect/token' \
--header 'Content-Type: application/x-www-form-urlencoded' \
--data-urlencode 'grant_type=password' \
--data-urlencode 'client_id=klight-api-gateway-openid-connect' \
--data-urlencode 'client_secret=TYxTbrLzFagelYymONmgmSVfueiJnckT' \
--data-urlencode 'scope=openid' \
--data-urlencode 'username=my-user' \
--data-urlencode 'password=test'
```

Example of out
```json
{
    "access_token":"eyJhbGciOiJSUzI1NiIsI",
    "expires_in":300,
    "refresh_expires_in":1800,
    "refresh_token":"eyJhbGciOiJIUzUxMiIsIn",
    "token_type":"Bearer",
    "id_token":"eyJhbGciOiJSUzI1NiIsInR5cCIgOiAiSldA",
    "not-before-policy":0,
    "session_state":"aefd900e-924f-41fb-839c-27477dba66bf",
    "scope":"openid profile email"
}
```

#### OpenID configuration API Gateway
Following configuration need to add in the `config.yaml` file
```yaml
openid:
  discovery_url: "http://127.0.0.1:8084/realms/klight-api-gateway/.well-known/openid-configuration"
  client_id: klight-api-gateway-openid-connect-authorize-code
  client_secret: iO2tmN0XvGfG7RpbANewVB78ZTZMPylP
  flow_type: authorization_code
  ssl_verify: "no"
  session_secret: "jjjjOjjl*nnnPPPPP767"
  token_validation: 
    type: introspection
    endpoint: http://127.0.0.1:8084/realms/klight-api-gateway/protocol/openid-connect/token/introspect
```
**Note:** We can client credentials in the secure YAML file `config-secuirty.yaml`, in that case, we can avoid credentials information from `config.yaml` file
```yaml
openid:
  client_id: klight-api-gateway-openid-connect-authorize-code
  client_secret: iO2tmN0XvGfG7RpbANewVB78ZTZMPylP
  session_secret: "jjjjOjjl*nnnPPPPP767"
```

#### Test Introspection Flow
Execute the following comand to generate the token based on above configuration
```shell
curl --location 'http://127.0.0.1:8084/realms/klight-api-gateway/protocol/openid-connect/token' \
--header 'Content-Type: application/x-www-form-urlencoded' \
--data-urlencode 'grant_type=password' \
--data-urlencode 'client_id=klight-api-gateway-openid-connect' \
--data-urlencode 'client_secret=TYxTbrLzFagelYymONmgmSVfueiJnckT' \
--data-urlencode 'scope=openid' \
--data-urlencode 'username=my-user' \
--data-urlencode 'password=test'
```
Response 
```json
{
    "access_token":"eyJhbGciOiJSUzI1NiIsI",
    "expires_in":300,
    "refresh_expires_in":1800,
    "refresh_token":"eyJhbGciOiJIUzUxMiIsIn",
    "token_type":"Bearer",
    "id_token":"eyJhbGciOiJSUzI1NiIsInR5cCIgOiAiSldA",
    "not-before-policy":0,
    "session_state":"aefd900e-924f-41fb-839c-27477dba66bf",
    "scope":"openid profile email"
}
```

Execute the following command of endpoint of API Gateway
```shell
curl --location 'http://localhost:8080/item-service/items' \
--header 'Authorization: Bearer eyJhbGciOiJSUzI1NiIsInR5cCIgOiAiSldUIiwia2lk' \
--header 'Cookie: session=AQAA3i2F8rdRN242agZWLFrq9ROpvsLNxR'
```
Response 
```json
{"items":[{"id":"100001","name":"Item 1"},{"id":"100002","name":"Item 2"}]}
```

Note: We have build the postman collection for testing this flow
