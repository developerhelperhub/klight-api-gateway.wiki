## Schema structure
We should create the following schema structure in MongoDB database to run the API Gateway

### 'klight-api-gateway' Database
We are maintaing one database to maintaine all collections which required for API Gateway, currently created the database name is `klight-api-gateway`. 

### 'service' Collection
This collection is used to store all services information, when client request the endpoint of API gateway, the API Gateway search the route path name from this collection. The collecion maintain the document structure is
```json
{
    "_id": "67272fb684ba46d58c943e91",  // MongoDB generated `_id
    "name": "item-service",             // Name of the service name
    "path": "/item-service",            // Route path name 
    "host": "127.0.0.1:8081",           // Hostename of the upstream service
    "protocol": "http"                  // "Http/Https security protocol"
}
```