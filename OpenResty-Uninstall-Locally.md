Execute brew update and doctor 
```shell
brew update
brew doctor
```

Unistall Open resty and clean folders and files
```shell
brew uninstall openresty/brew/openresty
rm -rf /usr/local/etc/openresty
```

Uninstall Openssl and clean folders and files

brew uninstall openssl@1.1
```shell
rm -rf /usr/local/etc/openssl@1.1.1
rm -rf /usr/local/etc/openssl@3

sudo rm -rf /usr/local/include/openssl
sudo rm -rf /usr/local/lib/libssl*
sudo rm -rf /usr/local/lib/libcrypto*
sudo rm -rf /usr/local/opt/openssl*
```

Clean brew
```shell
brew cleanup
```


