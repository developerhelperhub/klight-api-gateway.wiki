Following the software and package need to install for running the Klight API Gateway

### Update the brew 
```shell
brew update
```

### Install the YAML dependencies
```shell
brew install libyaml
luarocks install lyaml
luarocks show lyaml
```

### Install Open SSL 1.1
Open SSL 1.1 is required following package luacrypto, lua-resty-http
```shell
brew fetch openssl@1.1
brew install "$(brew --cache openssl@1.1)"

#Check loction
echo $(brew --prefix openssl@1.1)
```
#### Configure the openssl environment varialble
```shell
export PATH="/usr/local/opt/openssl@1.1/bin:$PATH"
export LDFLAGS="-L/usr/local/opt/openssl@1.1/lib"
export CPPFLAGS="-I/usr/local/opt/openssl@1.1/include"
```
#### Check version
```shell
openssl version

luarocks install openssl OPENSSL_DIR=/usr/local/opt/openssl@1.1
```

### Install Mongo dependencies
```shell
#Install MongoDB C Driver:
brew tap mongodb/brew
brew install mongo-c-driver

luarocks install lua-mongo
luarocks install bcrypt

luarocks show bcrypt
```

### Install HTTP dependencies
```shell
luarocks install lua-resty-http
```

### Install openidc dependencies
```shell
luarocks install lua-resty-openidc
luarocks install lua-resty-session
luarocks install lua-resty-cookie
luarocks install lua-resty-string
luarocks install lua-resty-jwt
luarocks install lua-cjson
```

### find the location lua-resty-session
```shell
luarocks show lua-resty-session
```

### Install luaposix dependencies
```shell
luarocks install luaposix
```

### Install session dependencies
```shell
luarocks install lua-resty-redis
```

* https://github.com/openresty/lua-resty-redis
* https://github.com/bungle/lua-resty-session