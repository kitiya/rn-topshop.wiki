# Project Setup
## Initial Setup
### Clone from GitHub repo
```
$ git clone <repo>
```

#### Install all dependencies
```
$ yarn install
```

## React Navigation | [Link](https://reactnavigation.org/docs/getting-started)
Install the required packages in your React Native project:
```
$ yarn add @react-navigation/native
```

#### Installing dependencies into an Expo managed project
* react-native-gesture-handler
* react-native-reanimated
* react-native-screens
* react-native-safe-area-context
* @react-native-community/masked-view

```
$ expo install react-native-gesture-handler react-native-reanimated react-native-screens react-native-safe-area-context @react-native-community/masked-view
```
To finalize installation of `react-native-gesture-handler`, add the following at the top (make sure it's at the top and there's nothing else before it) of your entry file, such as `index.js` or `App.js`:

``` js
import 'react-native-gesture-handler';
```

#### Installing the [stack navigator](https://reactnavigation.org/docs/hello-react-navigation#installing-the-stack-navigator-library) library
```
$ yarn add @react-navigation/stack
```