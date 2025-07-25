```js
import http from 'k6/http';
import { check, sleep } from 'k6';

// teste smoke = para validar se o endpoint esta funcionando
// export let options = {
//   vus: 1, // usuários virtuais simultâneos
//   duration: '30s', // tempo de execução do teste
// };

// teste load = performance
// teste load - carga constante - varios usuarios
// export let options = {
//   vus: 100, // usuários virtuais simultâneos
//   duration: '30s', // tempo de execução do teste
// };

// teste load = performance
// teste load - carga variavel - varios usuarios
export let options = {
  stages: [
    { duration: '5m', target: 100 },  // inicia de 0 usuarioas até 100 em 5 minutos
    { duration: '10m', target: 100 }, // permance com 100 usuarios durante 10 minutos
    { duration: '5m', target: 0 },    // reduz gradativamente até 0 usurios durante 5 minutos
  ]
};

export default function () {
  
  const BASE_URL= `https://site.com`
  
  const _00_02_GET_DADOS = `${BASE_URL}/api/v1/mod00/${id}`;
  const _00_03_GET_VALORES_AUSENTES = `${BASE_URL}/api/v1/mod00/${id}/valores_ausentes`;
  
  // let res = http.get(_00_02_GET_DADOS );
  let res = http.put(_00_02_GET_DADOS, null, null);

  check(res, { 'status is 200': (r) => r.status === 200 });
  sleep(1);

}
```