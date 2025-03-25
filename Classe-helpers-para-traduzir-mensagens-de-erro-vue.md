Classe helpersUtils.js
```js
import {helpers} from "@vuelidate/validators";

export const _required = () => {
  return helpers.withMessage("Este campo é obrigatório", (value) => !ehNullOuVazio(value));
};

function ehNullOuVazio (valor) {
  return valor === undefined || valor === null || valor.toString().trim() === ''
}

export const _minLength = (min) => {
  return helpers.withMessage(`Este campo deve ter pelo menos ${min} caracteres`, (value) => {
    return value != null && value.length >= min;
  });
};

export const _maxLength = (max) => {
  return helpers.withMessage(`Este campo pode ter no máximo ${max} caracteres`, (value) => {
    return value != null && value.length <= max;
  });
};

export const _exactLength = (x) => {
  return helpers.withMessage(`Este campo deve ter exatamente ${x} caracteres`, (value) => {
    return value != null && value.length === x;
  });
};

export const _between = (min, max) => {
  return helpers.withMessage(`Este campo deve ter entre ${min} e ${max} caracteres`, (value) => {
    return value != null && value.length >= min && value.length <= max;
  });
};
```

Exemplo
```js
          <b-col sm="6" md="5">
            <b-form-group v-if="acao === 'cadastrar'" label="Nome Servidor:" label-for="nome">
              <b-form-input id="nome" :state="v$.nome.$errors.length > 0 ? false : null" v-model="formulario.nome" list="servidoresDtList" />
              <datalist id="servidoresDtList">
                <option v-for="servidor in servidoresEncontrados" :key="servidor.value">{{ servidor.value }}</option>
              </datalist>
              <span :key="error.$uid" v-for="error in v$.nome.$errors" class="invalid-feedback">{{ error.$message }}</span>
            </b-form-group>
            <b-form-group v-else label="Nome:" label-for="nome">
              <b-form-input :state="v$.nome.$errors.length > 0 ? false : null" :disabled="disabled || disabledAlterar" id="nome" v-model="formulario.nome" />
              <span :key="error.$uid" v-for="error in v$.nome.$errors" class="invalid-feedback">{{ error.$message }}</span>
            </b-form-group>
          </b-col>
          <b-col sm="6" md="4">
            <b-form-group label="Nome Social:" label-for="nomeSocial">
              <b-form-input :state="v$.nomeSocial.$errors.length > 0 ? false : null" :disabled="disabled" id="nomeSocial" v-model="formulario.nomeSocial" />
              <span :key="error.$uid" v-for="error in v$.nomeSocial.$errors" class="invalid-feedback">{{ error.$message }}</span>
            </b-form-group>
          </b-col>

const v$ = useVuelidate(rules, formulario);

const formulario = ref({
  nome: '',
  nomeSocial: '',
});

const validarFormularioDadosPessoais = async () => {
  v$.value.$touch();
  const isValid = await v$.value.$validate();
  formularioStore.setDadosPessoaisIsValid(isValid);
};


const rules = {
  nome: { required: _required(), maxLength: _maxLength(100) },
  nomeSocial: { maxLength: _maxLength(100) },
};

```