## 214. Implementing a Basic Login Screen

### Expo Linear Gradient
[`expo-linear-gradient`](https://docs.expo.io/versions/latest/sdk/linear-gradient/) provides a React component that renders a gradient view.
```
$ expo install expo-linear-gradient
```
## 215. Adding User Signup
### Firebase Auth REST API
You can query the [Firebase Auth](https://firebase.google.com/docs/reference/rest/auth) backend through a REST API. This can be used for various operations such as creating new users, signing in existing ones, and editing or deleting these users.

#### Using Environment Variables (API KEY)
* How to Gracefully Use [Environment Variables](https://levelup.gitconnected.com/how-to-gracefully-use-environment-variables-in-a-react-native-app-7f1600446116) in a React Native App
* Install `react-native-dotenv`
```
yarn add react-native-dotenv
```

* The module `react-native-dotenv` lets you import environment variables from a `.env` file. To make it work, open the `babel.config.js` file and modify presets like below.

``` js
module.exports = function (api) {
  api.cache(true);
  return {
    // presets: ['babel-preset-expo'],
    presets: ["module:babel-preset-expo", "module:react-native-dotenv"],
  };
};

```

* `.env` file
```
SOME_KEY = "this_is_an_api_key_12345"
```

* `.gitignore`
``` gitignore
#adding .env into the gitignore file
.env
```

* Usage
``` js
import { SOME_KEY } from 'react-native-dotenv'
```


## 218. Using the Token
### Editing Firebase realtime database [security rules](https://console.firebase.google.com/u/0/project/rn-topshop/database/rn-topshop/rules)

``` js
{
  "rules": {
    ".read": true,

    // ".write": true
    ".write": "auth != null"
  }
}
```