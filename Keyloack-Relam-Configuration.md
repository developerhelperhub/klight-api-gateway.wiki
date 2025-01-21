### Relam Configuration
Keycloak supports multi-tenancy, enabling us to create application-specific configurations through realm setup. For the `Klight API Gateway`, we maintain a dedicated realm.

* Login into Keyloak server `http://localhost:8080`
* Click on the "Keycloak master" realm in the left corner.
* Click the "Create realm" button.
* Enter the realm name as "klight-api-gateway."
* Enable the realm by toggling the "Enabled" option.
* Click the "Create" button.

**Note**: Ensure that the "klight-api-gateway" realm is selected before configuring anything, as the default realm is set to "master."

