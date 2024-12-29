# Generate an SSL Certificate and Key
Use OpenSSL to create a self-signed certificate or a certificate signing request (CSR). Below is the process for both.

## Self-Signed Certificate
```shell
openssl req -x509 -nodes -days 365 -newkey rsa:2048 -keyout server.key -out server.crt
```
* -x509: Creates a self-signed certificate.
* -nodes: No password on the private key.
* -days 365: Valid for 365 days.
* -newkey rsa:2048: Generate a 2048-bit RSA key.
* -keyout: Save the private key to server.key.
* -out: Save the certificate to server.crt.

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
```

### Certificate Signing Request (CSR)
If you need a certificate signed by a CA:
```shell
openssl req -new -newkey rsa:2048 -nodes -keyout server.key -out server.csr
```

## Move Certificates to a Secure Location
Copy the generated files to a secure directory accessible by OpenResty, e.g., klight-api-gateway/certs/
```shell
sudo mkdir -p certs/
sudo mv server.crt server.key certs/
```
Ensure the permissions are restricted:
```shell
sudo chmod 600 klight-api-gateway/certs//server.*
```
## Enable SSL in OpenResty
Update your OpenResty configuration (nginx.conf or a specific server block) to enable SSL.

Example Configuration:
```shell
server {
    listen 443 ssl;
    server_name your-domain.com;

    ssl_certificate     certs/server.crt;
    ssl_certificate_key certs/server.key;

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