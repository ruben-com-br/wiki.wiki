# Adiciona a extensão no VSCode
![image](https://github.com/rubengyn/wiki/assets/17937736/f788a9f7-3b7b-4296-9a6a-ea2bdf5de7fa)

# criar settings
em bash
```
mkdir .vscode && touch .vscode/settings.json
```

conteudo
```
ver conteudo na descricao da extensão
```
```
{
    "cucumberautocomplete.steps": [
        "test/features/step_definitions/*.js",
        "node_modules/qa-lib/src/step_definitions/*.js"
    ],
    "cucumberautocomplete.strictGherkinCompletion": true
}
```