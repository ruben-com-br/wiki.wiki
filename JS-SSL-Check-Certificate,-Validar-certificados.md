# Valide URL - Vadidar URL 

Instalar libs
```js
npm init -y #package.json
npm i axios
npm i https
```

index.js
```js
import axios from 'axios';
import https from 'https';

const url = 'https://localhost:8080/'; // Substitua pelo seu URL

const agent = new https.Agent({
  rejectUnauthorized: false, // Ignora erros de certificado SSL
});

axios.get(url, { httpsAgent: agent })
  .then((response) => {
    console.log(`Status do Certificado SSL para ${url}: Válido`);
  })
  .catch((error) => {
    console.error(`Status do Certificado SSL para ${url}: Inválido`);
    console.error(error.message);
  });

```
# valid cert - Vadidar Arquivo Certificado 

instal libs
```js
npm init -y #package.json
npm i fs
npm i https
```

index.js
```js
import fs from 'fs';
import https from 'https';

// Caminho para o arquivo do certificado SSL
const certFilePath = 'certificado.crt';

// Caminho para o arquivo da chave privada
const keyFilePath = 'chave.key';

// Função para verificar se o certificado é válido
function isCertificateValid(certPath, keyPath) {
  try {
    const cert = fs.readFileSync(certPath);
    const key = fs.readFileSync(keyPath);
    const context = https.createSecureContext({ cert, key });
    return true;
  } catch (error) {
    console.error('Erro ao verificar o certificado SSL:', error.message);
    return false;
  }
}

```
