# Generate an SSL Certificate and Key
Use OpenSSL to create a self-signed certificate or a certificate signing request (CSR). Below is the process for both.

## Openssl version 1.1
```shell
openssl version
$ OpenSSL 1.1.1w  11 Sep 2023
```

## Generate a Private Key:
```shell
openssl genrsa -out localhost.key 2048
```

## Create a Certificate Signing Request (CSR):
```shell
openssl req -new -key localhost.key -out localhost.csr
```
Fill in the details as follows:
* Common Name (CN): Use localhost.
* Other fields (Organization, Country, etc.) can be left empty or filled as desired.


Enter the following information
```shell
If you enter '.', the field will be left blank.
-----
Country Name (2 letter code) [AU]:IN
State or Province Name (full name) [Some-State]:KA
Locality Name (eg, city) []:Bangalore
Organization Name (eg, company) [Internet Widgits Pty Ltd]: localhost
Organizational Unit Name (eg, section) []: localhost
Common Name (e.g. server FQDN or YOUR name) []: localhost
Email Address []: test@localhost

Please enter the following 'extra' attributes
to be sent with your certificate request
A challenge password []:
An optional company name []:localhost
```

## Generate the Self-Signed Certificate:
```shell
openssl x509 -req -days 365 -in localhost.csr -signkey localhost.key -out localhost.crt
```
You now have two files:
* localhost.key: The private key.
* localhost.crt: The certificate.


## Move Certificates to a Secure Location
Copy the generated files to a secure directory accessible by OpenResty, e.g., klight-api-gateway/certs/
```shell
sudo mkdir -p certs/
sudo mv localhost.crt localhost.key certs/
```
Ensure the permissions are restricted:
```shell
sudo chmod 600 localhost.key
sudo chmod 644 localhost.crt
```

## Enable SSL in OpenResty
Update your OpenResty configuration (nginx.conf or a specific server block) to enable SSL.

Example Configuration:
```shell
server {
    listen 443 ssl;
    server_name your-domain.com;

    ssl_certificate     certs/localhost.crt;
    ssl_certificate_key certs/localhost.key;

    ssl_protocols       TLSv1.2 TLSv1.3;
    ssl_ciphers         HIGH:!aNULL:!MD5;

    location / {
        root /var/www/html;
        index index.html;
    }
}

server {
    listen 80;
    server_name your-domain.com;

    return 301 https://$host$request_uri;
}
```
**Breakdown:**
* listen 443 ssl;: Enables SSL on port 443.
* ssl_certificate and ssl_certificate_key: Path to the certificate and key files.
* ssl_protocols: Specifies allowed SSL/TLS versions.
* ssl_ciphers: Defines the ciphers for secure communication.
* HTTP to HTTPS Redirect: Redirects all HTTP traffic to HTTPS.

## Ensure that the certificate (localhost.crt) and private key (localhost.key) are valid and correctly match.
Test the certificate using OpenSSL:
```shell
openssl x509 -in localhost.crt -text -noout
```

Test URL
```shell
curl -v https://localhost --insecure
```