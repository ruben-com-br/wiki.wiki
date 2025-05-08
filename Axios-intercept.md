```js
import axios from 'axios'
import store from '@/store/store'

// Configuração do Axios
const instanceAxios = axios.create()
const baseURL = process.env.VUE_APP_ROOT_API // Defina a URL base da sua API

// Interceptador de requisições
instanceAxios.interceptors.request.use(
  config => {
    store.commit('setLoading', true)
    const token = localStorage.getItem('token')
    if (token) {
      config.headers['Authorization'] = `Bearer ${token}`
    }
    corrigeHeader(config.headers)
    return config
  },
  error => {
    store.commit('setLoading', false)
    return Promise.reject(error)
  }
)

// Interceptador de respostas
instanceAxios.interceptors.response.use(
  response => {
    store.commit('setLoading', false)
    return response
  },
  error => {
    store.commit('setLoading', false)
    let erroMensage = {
      response: {
        status: error.response ? error.response.status : error.response,
        data: { message: '' }
      }
    }
    if (error.response) {
      console.log(error)

      // O servidor respondeu com um status de erro
      const status = error.response.status
      if (status === 400) {
        erroMensage.response.data.message = error.response.data.message ? error.response.data.message : 'Erro de validação de dados.'
      } else if (status === 401) {
        erroMensage.response.data.message = 'Sem acesso a alguns recursos desta funcionalidade ou Sessão expirada. Por favor, inicie a Operação novamente.'
        store.dispatch('authLogout')
      } else if (status === 404) {
        erroMensage.response = error.response
      } else if (status === 403) {
        erroMensage.response.data.message = 'Sem acesso a alguns recursos desta funcionalidade ou Sessão expirada. Por favor, inicie a Operação novamente.'
        store.dispatch('authLogout')
      } else if (status === 500) {
        erroMensage.response.data.message = 'Algum recurso necessário para execução desta funcionalidade encontra-se indisponível ou em manutenção. Aguarde alguns minutos.'
      } else {
        // Trata outros erros
        erroMensage.response = error.response.data
        console.error('Erro desconhecido:', error.response.data)
      }
    } else if (error.message === 'Network Error') {
      erroMensage.response.data.message = 'Falha de conexão com o servidor, verifique seu acesso a internet ou contate o administrador.'
    } else if (error.request) {
      // A requisição foi feita, mas não houve resposta do servidor
      console.error('Erro de requisição:', error.request)
      erroMensage.response.data.message = error.request
    } else {
      // Ocorreu um erro durante a configuração da requisição
      erroMensage.response.data.message = error.message
      console.error('Erro durante a configuração da requisição:', error.message)
    }

    return Promise.reject(erroMensage)
  }
)
```