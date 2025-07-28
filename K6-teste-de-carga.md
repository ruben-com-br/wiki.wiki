```js
import http from 'k6/http';
import { check, sleep } from 'k6';

// ---------------------------------------------------------
// teste smoke = para validar se o endpoint esta funcionando
// export let options = {
//   vus: 1, // usuários virtuais simultâneos
//   duration: '30s', // tempo de execução do teste
// };

// ---------------------------------------------------------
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


// ---------------------------------------------------------
// teste Stress - aumenta gradualmente
export let options = {
  stages: [
    { duration: '2m', target: 100 },
    { duration: '5m', target: 100 },
    { duration: '2m', target: 200 },
    { duration: '5m', target: 200 },
    { duration: '2m', target: 300 },
    { duration: '5m', target: 300 },
    { duration: '2m', target: 400 },
    { duration: '5m', target: 400 },
    { duration: '10m', target: 0 },
  ]
};


// ---------------------------------------------------------
// teste spike - aumenta rapidamente
export let options = {
  stages: [
    { duration: '10s', target: 100 },
    { duration: '1m', target: 100 },
    { duration: '10s', target: 1400 },
    { duration: '3m', target: 1400 },
    { duration: '10s', target: 100 },
    { duration: '3m', target: 300 },
    { duration: '2m', target: 400 },
    { duration: '5m', target: 400 },
    { duration: '10m', target: 0 },
  ]
};


// ---------------------------------------------------------
// Soak Test = longo periodo de tempo
export let options = {
  stages: [
    { duration: '2m', target: 400 },    // inicia de 0 usuarioas até 400 em 2 minutos
    { duration: '3h56m', target: 400 }, // permance com 400 usuarios durante 10 minutos
    { duration: '2m', target: 0 },    // reduz gradativamente até 0 usurios durante 5 minutos
  ]
};


// ---------------------------------------------------------
// Breaking point Test = até falhar
export let options = {
  executor: 'ramping-arrival-rate',
  stages: [
    { duration: '2h', target: 20000}, // 0 a 20k usuarios em 2 horas
  ], 
};
}

}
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
### Ciclo de vida
```js
// inicialização
import sleep from 'k6';

// configuração
export const options = {
	vus: 1,
	duration: 10s
}


// 3 .execução  // codigo vu
export default function (){
	console.log("testando o k6")
	sleep(1);
}


// 4. desmontangem (opcional)
export function teardown(data){
	console.log(data)
}

```
### Modulos HTTP
```js
// inicialização
import http from 'k6/http';

export default funcion(){
	http.get('http://teste.k6.io")
}

```