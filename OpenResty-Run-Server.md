
### Start the server on locally for development
Start the openresty server in the current path
```shell
openresty -p $(pwd) -c nginx-{env}.conf -g daemon\ off\;
```

### Confiure the APP environment
Following the environement variable need to configure our bash_profile
```shell
export APP_ENV=dev
```


### Start the server on different enviorment
Start the openresty server in the current path with different 
```shell
openresty;
```


### Start the server production
Disable the development option on Nginx configiraiton
```shell
lua_code_cache off;
```


```shell
brew services info openresty
brew services stop openresty
```