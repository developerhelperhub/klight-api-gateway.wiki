This section explain the Open Resty framework in docker container

### Version
Following software need to install in our local machine
* Lua 5.1: Programing Language
* Luarocks 3.9.2: Lua Package Manager
* Open Resty 1.21.4.1-0-alpine: Web Framework

### Test application inside openresty container

Temporary run the container locally 
```shell
docker run -it --rm --net host --entrypoint /bin/sh --workdir /app openresty/openresty:1.21.4.1-0-alpine
```

Install relevent tools and service for running the api gateway service, eg: lua, openssl, curl, etc.
```shell
apk add --no-cache \
        build-base \
        curl \
        cmake \
        gcc \
        g++ \
        make \
        git \
        wget \
        readline-dev \
        lua5.1 lua5.1-dev \
        yaml-dev \
        openssl openssl-dev
```

Verify the versions of openssl
```shell
openssl version
```

Install luarocks
```shell
wget https://luarocks.org/releases/luarocks-3.9.2.tar.gz && \
    tar zxpf luarocks-3.9.2.tar.gz  && \
    cd luarocks-3.9.2 && \
    ./configure --lua-version=5.1 --with-lua-include=/usr/include && \
    make build && \
    make install && \
    luarocks --version && \
    cd /app && \
    rm -rf luarocks-3.9.2 luarocks-3.9.2.tar.gz
```

Install mongo-c-driver
```shell
git clone --depth 1 https://github.com/mongodb/mongo-c-driver.git && \
    cd mongo-c-driver && \
    mkdir cmake-build && cd cmake-build && \
    cmake -DENABLE_AUTOMATIC_INIT_AND_CLEANUP=OFF -DCMAKE_BUILD_TYPE=Release .. && \
    make -j$(nproc) && make install && \
    cd ../.. && rm -rf mongo-c-driver
```

Verify the versions of libmongoc
```shell
pkg-config --modversion libmongoc-1.0
```

Install the lua libraries 
```shell
luarocks install lyaml \
    && luarocks install openssl \
    && luarocks install lua-mongo \
    && luarocks install bcrypt \
    && luarocks install lua-resty-http \
    && luarocks install lua-resty-openidc \
    && luarocks install lua-resty-session \
    && luarocks install lua-resty-cookie \
    && luarocks install lua-resty-string \
    && luarocks install lua-resty-jwt \
    && luarocks install lua-cjson \
    && luarocks install lua-resty-redis
```

This installs OpenResty typically into /usr/local/openresty.
```shell
/usr/local/openresty
```
