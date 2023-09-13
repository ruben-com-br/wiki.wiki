Acesse o site

https://regery.com/en/security/ssl-tools/self-signed-certificate-generator

Digite o endereço, ex:

localhost:8080/

baixar openssl

$env:OPENSSL_CONF = "C:\OpenSSL\openssl.cnf"
PS C:\openssl\bin> .\openssl req -x509 -sha256 -nodes -days 365 -newkey rsa:2048 -keyout development.key -out development.crt

Teste 2 - Sucesso

choco install mkcert

mkcert -install

mkcert localhost