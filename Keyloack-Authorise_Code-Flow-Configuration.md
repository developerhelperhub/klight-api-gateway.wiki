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
  * Select only "Direct access grants" flow, This option helps to more secure when we have public access client instead of introspection flow
  * Click "Next" button
* Configure the following "Login settings"
  * Enter the "Web origins" is "http://localhost:8080"
  * Enter the "Valid redirect URIs" is "http://localhost:8080/klight-api-gateway/auth/callback"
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

#### OpenID configuration API Gateway
Following configuration need to add in the `config.yaml` file
```yaml
openid:
  discovery_url: "http://127.0.0.1:8084/realms/klight-api-gateway/.well-known/openid-configuration"
  client_id: klight-api-gateway-openid-connect-authorize-code
  client_secret: iO2tmN0XvGfG7RpbANewVB78ZTZMPylP
  flow_type: authorization_code
  validate_scope: false
  scope: "openid email profile"
  redirect_uri: "/klight-api-gateway/auth/callback"
  redirect_uri_scheme: http
```
**Note:** We can client credentials in the secure YAML file `config-secuirty.yaml`, in that case, we can avoid credentials information from `config.yaml` file
```yaml
openid:
  client_id: klight-api-gateway-openid-connect-authorize-code
  client_secret: iO2tmN0XvGfG7RpbANewVB78ZTZMPylP
```

#### Test Authorise Code Flow
We are testing the this flow in the browser, this flow redirect to Keycloak site to authenticate the username and password first. 
Open Brower and enter our API Gateway endpoint. 
```shell
http://localhost:8080/item-service/items
```
It will redirect to Keycloak login screen where we have to enter the username and password. Enther username and password which we have created in the user section
```shell
username: "my-user"
password: "test"
```
Keycloak redirect "/callback" API in the API gateway once successfully authenticated. The API geteway validate the request with session information as part of "/callback" URL and call the our Upstream endpoint. Following response we are able to see in the browser
```json
{"items":[{"id":"100001","name":"Item 1"},{"id":"100002","name":"Item 2"}]}
```

#### Retrieve the JWKS:
Use the jwks_uri to get the public keys:
```shell
curl -s http://127.0.0.1:8084/realms/klight-api-gateway/protocol/openid-connect/certs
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