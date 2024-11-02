Following the software and package need to install for running the Klight API Gateway
### Search the dependencies
```shell
luarocks list
```


### Remove the dependencies
```shell
luarocks remove lyaml
luarocks remove --force luasocket
luarocks remove --force luasec
luarocks remove --force luaossl
luarocks remove --force lua-resty-openssl
luarocks remove --force lua-resty-session
luarocks remove --force lua-resty-openidc
luarocks remove --force lua-resty-jwt
luarocks remove --force lua-resty-http
luarocks remove --force lua-ffi-zlib
```



```shell
brew list
brew uninstall openresty-openssl3
brew uninstall libyaml
brew uninstall lua@5.1
brew uninstall openresty-openssl111
brew uninstall luajit
brew uninstall geoip
brew uninstall openresty/brew/openresty
brew cleanup
```

### Uninstall Tools
```shell
rm -rf ~/Library/Caches/Homebrew/
rm -rf /usr/local/etc/luarocks
```