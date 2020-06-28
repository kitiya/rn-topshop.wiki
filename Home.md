# SECTION 8: TIME TO PRACTICE - THE SHOP APP

## 160. Planning the App
![wire frame](https://i.imgur.com/IjMraBI.png)


## 161. Creating the Basic Project Setup
### Creating a new app
```
$ expo init rn-topshop-app
$ cd rn-testy-recipes
$ yarn start
```


### Installing `redux` and `react-redux` dependencies
```
$ yarn add redux react-redux
```

### Installing `react-navigation` dependencies | [Link](https://reactnavigation.org/docs/4.x/getting-started)
```
$ yarn add react-navigation 
$ yarn add react-navigation-header-buttons
```

### Installing dependencies into an Expo managed project

* react-native-gesture-handler
* react-native-reanimated
* react-native-screens
* react-native-safe-area-context
* @react-native-community/masked-view

```
$ expo install react-native-gesture-handler react-native-reanimated react-native-screens react-native-safe-area-context @react-native-community/masked-view
```


### Installing different navigators
If you're using [`React Navigation v4`](https://reactnavigation.org/docs/4.x/getting-started/) or higher, you need to install the different navigators which we'll use in this tutorial (`StackNavigator`, `DrawerNavigator`, `TabsNavigator`) separately with `v3` and lower, it was part of `react-navigation` itself).

```
yarn add react-navigation-stack
yarn add react-navigation-tabs
yarn add react-navigation-drawer
```


### Creating files & folders
* components
* constants
* data
  * dummy-data.js
* models
  * product.js
* navigations
* screens
  * shop
    * CartScreen.js
    * OrdersScreen.js
    * ProductDetailScreen.js
    * ProductsOverviewScreen.js
  * user
    * EditProductScreen.js
    * UserProductsScreen.js
* store
  * actions
  * reducers



## 162. The products overview screen (Setting up the Redux store)

### <u>Project Code</u>
#### `models/products.js`
``` js
class Product {
  constructor(id, ownerId, title, imageUrl, description, price) {
    this.id = id;
    this.ownerId = ownerId;
    this.title = title;
    this.imageUrl = imageUrl;
    this.description = description;
    this.price = price;
  }
}

export default Product;
```

#### `data/dummy-data.js`
``` js
import Product from "../models/product";

const PRODUCTS = [
  new Product(
    "p1",
    "u1",
    "Red Shirt",
    "https://cdn.pixabay.com/photo/2016/10/02/22/17/red-t-shirt-1710578_1280.jpg",
    "A red t-shirt, perfect for days with non-red weather.",
    29.99
  ),

  // more new Product()
];

export default PRODUCTS;
```


#### `screen/shop/ProductsOverviewScreen.js`
``` js
import React from "react";
import { View, FlatList, StyleSheet } from "react-native";

const ProductsOverviewScreen = (props) => {
  return (
    <View>
      <FlatList />
    </View>
  );
};

const styles = StyleSheet.create({});

export default ProductsOverviewScreen;
```


#### `store/reducers/products.js`
``` js
import PRODUCTS from "../../data/dummy-data";

const initialState = {
  availableProducts: PRODUCTS,
  userProducts: PRODUCTS.filter((product) => product.owerId === "u1"),
};

export default (state = initialState, action) => {
  return state;
};
```


### `app.js`
``` js
import { createStore, combineReducers } from "redux";
import { Provider } from "react-redux";
import productsReducer from "./store/reducers/products";

const rootReducer = combineReducers({
  products: productsReducer,
});

const store = createStore(rootReducer);

export default function App() {
  return (
    <Provider store={store}>
      <View style={styles.container}>
        <Text>Redux store setup!</Text>
      </View>
    </Provider>
  );
}
```