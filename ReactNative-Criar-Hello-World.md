### Faça a instalacao
```shell
npx react-native init HelloWorldApp
cd HelloWorldApp
```

### Edite App.js
```js
import React from 'react';
import { Text, View } from 'react-native';

const HelloWorldApp = () => {
  return (
    <View style={{ flex: 1, justifyContent: 'center', alignItems: 'center' }}>
      <Text>Hello, World!</Text>
    </View>
  );
}

export default HelloWorldApp;
```

# Rode a aplicacao
### baixe expo no playstore
### instalar expo
```
npm install -g expo-cli  # instalar expo global
npm install expo --save  # instalar expo no projeto
npx expo start
```

### wsl erro
### Unable to find expo in this project - have you run yarn / npm install yet?
### vamos roda com tunel

```
npm i -g @expo/ngrok
```
```
npx expo start --tunnel
```
