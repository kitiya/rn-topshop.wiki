# SECTION 8: TIME TO PRACTICE - THE SHOP APP

## 160. Planning the App
![wire frame](https://i.imgur.com/IjMraBI.png)

aaa.bb.cc , 6a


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

### Installing [`expo-font`](https://docs.expo.io/versions/latest/sdk/font/)
```
$ expo install expo-font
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


### `App.js`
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



## 163. Setting Up a Navigator
### <u>Project Code</u>
#### `navigation/shopNavigator.js`
``` js
import { createAppContainer } from "react-navigation";
import { createStackNavigator } from "react-navigation-stack";
import { Platform } from "react-native";

import ProductsOverviewScreen from "../screens/shop/ProductsOverviewScreen";
import Colors from "../constants/Colors";

const ProductsNavigator = createStackNavigator(
  {
    ProductsOverview: ProductsOverviewScreen,
  },
  {
    defaultNavigationOptions: {
      headerStyle: {
        backgroundColor: Platform.OS === "android" ? Colors.primary : "",
      },
      headerTintColor:
        Platform.OS === "android" ? Colors.light : Colors.primary,
    },
  }
);

export default createAppContainer(ProductsNavigator);
```


#### `screen/shop/ProductsOverviewScreen.js`
``` js
import { useSelector } from "react-redux";

const ProductsOverviewScreen = (props) => {

  // added new
  const availableProducts = useSelector(
    (state) => state.products.availableProducts
  );

  return (
    <View>
      <FlatList
        keyExtractor={(item) => item.id} // older version only
        data={availableProducts}
        renderItem={itemData => <Text>{itemData.item.title}</Text>}
      />
    </View>
  );
};
```


#### `App.js`
``` js
import ShopNavigator from "./navigation/shopNavigator";

export default function App() {
  return (
    <Provider store={store}>
      <ShopNavigator />
    </Provider>
  );
}
```


## 164. Styling the product items
### <u>Project Code</u>
#### `components/shop/ProductItem.js`
``` js
import React from "react";
import { View, Text, Image, StyleSheet, Button } from "react-native";
import Colors from "../../constants/Colors";

const ProductItem = (props) => {
  return (
    <View style={styles.productContainer}>
      <View style={styles.imageContainer}>
        <Image style={styles.image} source={{ uri: props.image }} />
      </View>
      <View style={styles.detailsContainer}>
        <Text style={styles.title}>{props.title}</Text>
        <Text style={styles.price}>${props.price.toFixed(2)}</Text>
      </View>
      <View style={styles.actionsContainer}>
        <Button
          color={Colors.primary}
          title="View Details"
          onPress={props.onViewDetail}
        />
        <Button
          color={Colors.primary}
          title="To Cart"
          onPress={props.onAddToCart}
        />
      </View>
    </View>
  );
};

const styles = StyleSheet.create({
  productContainer: {
    shadowColor: Colors.dark,
    shadowOpacity: 0.25,
    shadowOffset: { width: 0, height: 2 },
    shadowRadius: 8,
    elevation: 5,
    borderRadius: 10,
    backgroundColor: Colors.light,
    height: 300,
    margin: 20,
  },
  imageContainer: {
    width: "100%",
    height: "60%",
    borderTopLeftRadius: 10,
    borderTopRightRadius: 10,
    overflow: "hidden",
  },
  image: {
    width: "100%",
    height: "100%",
  },
  detailsContainer: { alignItems: "center", height: "15%", padding: 10 },
  title: { fontSize: 18, marginVertical: 3 },
  price: { fontSize: 14, color: Colors.grey },
  actionsContainer: {
    flexDirection: "row",
    justifyContent: "space-between",
    alignItems: "center",
    height: "25%",
    paddingHorizontal: 20,
  },
});

export default ProductItem;
```


#### `screen/shop/ProductOverviewScreen.js`
``` js
  const renderProductItem = (itemData) => {
    return (
      <ProductItem
        image={itemData.item.imageUrl}
        title={itemData.item.title}
        price={itemData.item.price}
        onViewDetail={() => {}}
        onAddToCart={() => {}}
      />
    );
  };
```



## 165. Adding Touchable Component

### <u>Project Code</u>
#### `navigation/shopNavigator.js`
``` js
import ProductDetailScreen from "../screens/shop/ProductDetailScreen";
const ProductsNavigator = createStackNavigator(
  {
    ProductsOverview: ProductsOverviewScreen,
    ProductDetail: ProductDetailScreen,
  },
  // more code..
);
```

#### `screens/shop/ProductsOverviewScreen.js`
``` js
const renderProductItem = (itemData) => {
    return (
      <ProductItem
        // more code..
        onViewDetail={() => {
          props.navigation.navigate("ProductDetail", {
            productId: itemData.item.id,
            productTitle: itemData.item.title,
          });
        }}
      />
    );
  };
```


#### `screens/shop/ProductDetailScreen.js`
``` js
import React from "react";
import { View, Text } from "react-native";
import { useSelector } from "react-redux";

const ProductDetailScreen = (props) => {
  const productId = props.navigation.getParam("productId");
  const selectedProduct = useSelector((state) =>
    state.products.availableProducts.find((prod) => prod.id === productId)
  );

  return (
    <View>
      <Text>{selectedProduct.title}</Text>
    </View>
  );
};

ProductDetailScreen.navigationOptions = (navData) => {
  return {
    headerTitle: navData.navigation.getParam("productTitle"),
  };
};
```


#### `components/shop/ProductItem.js`
``` js
import { TouchableOpacity, TouchableNativeFeedback, Platform, } from "react-native";

const ProductItem = (props) => {
  let TouchableComponent = TouchableOpacity;

  if (Platform.OS === "android" && Platform.Version >= 21)
    TouchableComponent = TouchableNativeFeedback;

  return (
    <View style={styles.productContainer}>
      <View style={styles.touchableContainer}>
        <TouchableComponent onPress={props.onViewDetail} useForeground>
          <View>
            // more code...
          </View>
        </TouchableComponent>
      </View>
    </View>
  );
};

const styles = StyleSheet.create({
  // more code...
  touchableContainer: {
    overflow: "hidden",
    borderRadius: 10,
  },
});
```




## 166. Working on the Product Detail Screen
### <u>Project Code</u>
#### `screens/shop/ProductDetailScreen.js`
``` js
const ProductDetailScreen = (props) => {
  return (
    <ScrollView>
      <Image style={styles.image} source={{ uri: selectedProduct.imageUrl }} />
      <View style={styles.actionsContainer}>
        <Button title="Add to Cart" onPress={() => {}} color={Colors.primary} />
      </View>
      <Text style={styles.price}>${selectedProduct.price.toFixed(2)}</Text>
      <Text style={styles.description}>{selectedProduct.description}</Text>
    </ScrollView>
  );
};

const styles = StyleSheet.create({
  image: { width: "100%", height: 300 },
  actionsContainer: {
    marginVertical: 10,
    alignItems: "center",
  },
  price: {
    fontSize: 20,
    color: Colors.grey,
    textAlign: "center",
    marginVertical: 20,
  },
  description: { fontSize: 14, textAlign: "center", marginHorizontal: 20 },
});
```



## 167. Using custom fonts
### Installing [`expo-font`](https://docs.expo.io/versions/latest/sdk/font/)
```
$ expo install expo-font
```

### <u>Project Code</u>
#### `App.js`
``` js
import * as Font from "expo-font";
import { AppLoading } from "expo";

const fetchFonts = () => {
  return Font.loadAsync({
    "open-sans": require("./assets/fonts/OpenSans-Regular.ttf"),
    "open-sans-bold": require("./assets/fonts/OpenSans-Bold.ttf"),
  });
};

export default function App() {
  const [fontLoaded, setFontLoaded] = useState(false);

  if (!fontLoaded) {
    return (
      <AppLoading
        startAsync={fetchFonts}
        onFinish={() => setFontLoaded(true)}
      />
    );
  }

  return (
    <Provider store={store}>
      <ShopNavigator />
    </Provider>
  );
}
```



## 169. Implementing Header Buttons
### <u>Project Code</u>
#### `components/UI/HeaderButton.js`
``` js
import { HeaderButton } from "react-navigation-header-buttons";
import { Ionicons } from "@expo/vector-icons";

const CustomHeaderButton = (props) => {
  return (
    <HeaderButton
      // forward all the props from a parent
      {...props}
      // expecting a vector icon
      IconComponent={Ionicons}
      // icon styling
      iconSize={23}
      color={Platform.OS === "android" ? Colors.light : Colors.primary}
    />
  );
};

export default CustomHeaderButton;
```

#### `navigation/shopNavigator.js`
``` js
import CartScreen from "../screens/shop/CartScreen";

const ProductsNavigator = createStackNavigator(
  {
    ProductsOverview: ProductsOverviewScreen,
    ProductDetail: ProductDetailScreen,

    // added new
    Cart: CartScreen,
  },
};
```


#### `screens/shop/CartScreen.js`
``` js
import React from "react";
import { View, Text, FlatList, Button, StyleSheet } from "react-native";
import { useSelector } from "react-redux";

import Colors from "../../constants/Colors";

const CartScreen = (props) => {
  const cartTotalAmount = useSelector((state) => state.cart.totalAmount);
  const cartItems = useSelector((state) => {
    const transformedCardItems = [];

    // convert the cartItems object into an array***
    for (const key in state.cart.items) {
      transformedCardItems.push({
        productId: key,
        productTitle: state.cart.items[key].productTitle,
        productPrice: state.cart.items[key].productPrice,
        quantity: state.cart.items[key].quantity,
        sum: state.cart.items[key].sum,
      });
    }

    return transformedCardItems;
  });

  return (
    <View style={styles.screen}>
      <View style={styles.summaryContainer}>
        <Text style={styles.summaryText}>
          Total:{" "}
          <Text style={styles.amount}>${cartTotalAmount.toFixed(2)}</Text>
        </Text>
        <Button
          color={Colors.accent}
          title="Order Now"
          disabled={cartItems.length === 0}
        />
      </View>
      <View>
        <Text>CART ITEMS</Text>
      </View>
    </View>
  );
};

const styles = StyleSheet.create({
  screen: { margin: 20 },
  summaryContainer: {
    flexDirection: "row",
    justifyContent: "space-between",
    alignItems: "center",
    marginBottom: 20,
    padding: 10,
    shadowColor: Colors.dark,
    shadowOpacity: 0.25,
    shadowOffset: { width: 0, height: 2 },
    shadowRadius: 8,
    elevation: 5,
    borderRadius: 10,
    backgroundColor: Colors.light,
  },
  summaryText: {
    fontFamily: "open-sans-bold",
    fontSize: 18,
  },
  amount: { color: Colors.primary },
});

export default CartScreen;
```


#### `screens/shop/ProductsOverviewScreen.js`
``` js
import HeaderButton from "../../components/UI/HeaderButton";
import ProductDetailScreen from "./ProductDetailScreen";

ProductDetailScreen.navigationOptions = (navData) => {
  return {
    headerTitle: "All Products",
    headerRight: () => (
      <HeaderButtons HeaderButtonComponent={HeaderButton}>
        <Item
          title="cart"
          iconName={Platform.OS === "android" ? "md-cart" : "ios-cart"}
          onPress={() => {
            navData.navigation.navigate("Cart");
          }}
        />
      </HeaderButtons>
    ),
  };
};
```




## 170. Outputting Cart Items
### <u>Project Code</u>
#### `components/shop/CartItem.js`
``` js
import React from "react";
import {
  View,
  Text,
  TouchableOpacity,
  Platform,
  StyleSheet,
} from "react-native";

import { Ionicons } from "@expo/vector-icons";
import Colors from "../../constants/Colors";

const CartItem = (props) => {
  return (
    <View style={styles.cartItem}>
      <View style={styles.itemData}>
        <Text style={styles.quantity}>{props.quantity} </Text>
        <Text style={styles.mainText}>{props.title}</Text>
      </View>
      <View style={styles.itemData}>
        <Text style={styles.mainText}>${props.amount}</Text>
        <TouchableOpacity onPress={props.onRemove} style={styles.deleteButton}>
          <Ionicons
            name={Platform.OS === "android" ? "md-trash" : "ios-trash"}
            size={23}
            color={Colors.red}
          />
        </TouchableOpacity>
      </View>
    </View>
  );
};

const styles = StyleSheet.create({
  cartItem: {
    flexDirection: "row",
    justifyContent: "space-between",
    marginHorizontal: 20,
    padding: 10,
  },
  itemData: { flexDirection: "row", alignItems: "center" },
  quantity: { fontFamily: "open-sans", fontSize: 16, color: Colors.grey },
  mainText: { fontFamily: "open-sans-bold", fontSize: 16 },
  deleteButton: { marginLeft: 20 },
});

export default CartItem;
```


#### `screens/shop/CartScreen.js`
``` js
import CartItem from "../../components/shop/CartItem";

const CartScreen = (props) => {
  return (
    <View style={styles.screen}>
      // more code...
      <FlatList
        keyExtractor={(item) => item.productId}
        data={cartItems}
        renderItem={(itemData) => (
          <CartItem
            quantity={itemData.item.quantity}
            title={itemData.item.productTitle}
            amount={itemData.item.sum}
            onRemove={() => {}}
          />
        )}
      />
    </View>
  );
};
```



## 171. Adding logic to delete items
### <u>Project Code</u>
#### `store/actions/cart.js`
``` js
export const REMOVE_FROM_CART = "REMOVE_FROM_CART";

export const removeFromCart = (productId) => {
  return {
    type: REMOVE_FROM_CART,
    pid: productId,
  };
};
```


#### `store/reducers/cart.js`
``` js
import { REMOVE_FROM_CART } from "../actions/cart";

export default (state = initialState, action) => {
  switch (action.type) {
    case ADD_TO_CART:
      // more code...

    case REMOVE_FROM_CART:
      const selectedCartItem = state.items[action.pid];
      const currentQty = selectedCartItem.quantity;
      let updatedCartItems;

      if (currentQty > 1) {
        // need to reduce it, not erase it
        const updatedCartItem = new CartItem(
          selectedCartItem.quantity - 1,
          selectedCartItem.productPrice,
          selectedCartItem.productTitle,
          selectedCartItem.sum - selectedCartItem.productPrice
        );
        updatedCartItems = { ...state.items, [action.pid]: updatedCartItem };
      } else {
        // erase it
        updatedCartItems = { ...state.items };
        delete updatedCartItems[action.pid];
      }

      return {
        ...state,
        items: updatedCartItems,
        totalAmount: state.totalAmount - selectedCartItem.productPrice,
      };
      break;
  }
  return state;
};
```


#### `screens/shop/CartScreen.js`
``` js
import { useSelector, useDispatch } from "react-redux";
import * as cartActions from "../../store/actions/cart";

const CartScreen = (props) => {
  const dispatch = useDispatch();

  return (
    <View style={styles.screen}>
      // more code..
          
      <CartItem
        // added new
        onRemove={() => {
          dispatch(cartActions.removeFromCart(itemData.item.productId));
        }}
      />
    </View>
  );
};
```


## 172. Adding Redux logic for orders
### <u>Project Code</u>
#### `model/order.js` (New)
``` js
class Order {
  constructor(id, items, totalAmount, date) {
    this.id = id;
    this.items = items;
    this.totalAmount = totalAmount;
    this.date = date;
  }
}

export default Order;
```

#### `store/actions/orders.js` (New)
``` js
export const ADD_ORDER = "ADD_ORDER";

export const addOrder = (cartItems, totalAmount) => {
  return {
    type: ADD_ORDER,
    orderData: {
      items: cartItems,
      amount: totalAmount,
    },
  };
};

```

#### `store/reducers/orders.js` (New)
``` js
import { ADD_ORDER } from "../actions/orders";
import Order from "../../models/order";

const initialState = {
  orders: [],
};

export default (state = initialState, action) => {
  switch (action.type) {
    case ADD_ORDER:
      const newOrder = new Order(
        new Date().toString(),
        action.orderData.items,
        action.orderData.amount,
        new Date()
      );

      return {
        ...state,
        orders: state.orders.concat(newOrder),
      };
  }
  return state;
};
```


#### `App.js`
* Register `ordersReducer` to the rootReducer
``` js
import ordersReducer from "./store/reducers/orders";

const rootReducer = combineReducers({
  products: productsReducer,
  cart: cartReducer,

  // added new
  orders: ordersReducer,
});
```


#### `screens/shop/CartScreen.js`
``` js
import * as ordersActions from "../../store/actions/orders";

  <Button
    title="Order Now"
    onPress={() => {
      dispatch(ordersActions.addOrder(cartItems, cartTotalAmount));
    }}
  />

```



## 173. SideDrawer & the orders screen
### Installing `yarn add react-navigation-drawer`
```
$ yarn add react-navigation-drawer
```

### <u>Project Code</u>
#### `navigation/shopNavigator.js`
``` js
import React from "react";
import { createDrawerNavigator } from "react-navigation-drawer";
import { Ionicons } from "@expo/vector-icons";
import OrdersScreen from "../screens/shop/OrdersScreen";

const ProductsNavigator = createStackNavigator(
  {
    ProductsOverview: ProductsOverviewScreen,
    ProductDetail: ProductDetailScreen,
    Cart: CartScreen,
  },
  {
    // added new
    navigationOptions: {
      drawerIcon: (drawerConfig) => (
        <Ionicons
          name={Platform.OS === "android" ? "md-cart" : "ios-cart"}
          size={23}
          color={drawerConfig.tintColor}
        />
      ),
    },
    defaultNavigationOptions: defaultNavOptions,
  }
);

const OrdersNavigator = createStackNavigator(
  { Orders: OrdersScreen },
  {
    navigationOptions: {
      drawerIcon: (drawerConfig) => (
        <Ionicons
          name={Platform.OS === "android" ? "md-list" : "ios-list"}
          size={23}
          color={drawerConfig.tintColor}
        />
      ),
    },
    defaultNavigationOptions: defaultNavOptions,
  }
);

const ShopNavigator = createDrawerNavigator(
  {
    Products: ProductsNavigator,
    Orders: OrdersNavigator,
  },
  {
    contentOptions: {
      activeTintColor: Colors.primary,
    },
  }
);

export default createAppContainer(ShopNavigator);
```


#### `screens/shop/OrdersScreen.js` (new)
``` js
import React from "react";
import { FlatList, Text, Platform } from "react-native";
import { useSelector } from "react-redux";
import { HeaderButtons, Item } from "react-navigation-header-buttons";

import HeaderButton from "../../components/UI/HeaderButton";

const OrdersScreen = (props) => {
  const orders = useSelector((state) => state.orders.orders);

  return (
    <FlatList
      keyExtractor={(item) => item.id}
      data={orders}
      renderItem={(itemData) => <Text>{itemData.item.totalAmount}</Text>}
    />
  );
};

OrdersScreen.navigationOptions = (navData) => {
  return {
    headerTitle: "Your Orders",
    headerLeft: () => (
      <HeaderButtons HeaderButtonComponent={HeaderButton}>
        <Item
          title="Menu"
          iconName={Platform.OS === "android" ? "md-menu" : "ios-menu"}
          onPress={() => {
            navData.navigation.toggleDrawer();
          }}
        />
      </HeaderButtons>
    ),
  };
};

export default OrdersScreen;
```


#### `screens/shop/ProductsOverviewScreen.js`
``` js
ProductsOverviewScreen.navigationOptions = (navData) => {
  return {
    // more code..
    headerLeft: () => (
      <HeaderButtons HeaderButtonComponent={HeaderButton}>
        <Item
          title="Menu"
          iconName={Platform.OS === "android" ? "md-menu" : "ios-menu"}
          onPress={() => {
            navData.navigation.toggleDrawer();
          }}
        />
      </HeaderButtons>
    ),
  };
};
```


## 174. Clearing the Cart
### <u>Project Code</u>
#### `store/reducers/cart.js`
``` js
import { ADD_ORDER } from "../actions/orders";

const initialState = {
  items: {},
  totalAmount: 0,
};

export default (state = initialState, action) => {
  switch (action.type) {
    case ADD_TO_CART:
      // more code..

    case REMOVE_FROM_CART:
      // more code..

    case ADD_ORDER:
      /* solution from the course */
      // return initialState; 

      /* Kty's solution */
      return {
        ...state,
        ...initialState,
      };
  }
  return state;
};
```



## 175. Styling order items, Using `moment` for datetime
### Installing [`moment`](https://momentjs.com/)
```
$ yarn add moment
```

### JavaScript Gettger
The [`get`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Functions/get) syntax binds an object property to a function that will be called when that property is looked up.

### <u>Project Code</u>
#### `models/order.js`
``` js
import moment from "moment";

class Order {
  constructor(id, items, totalAmount, date) {
    // more code..
  }

  get readableDate() {
    return moment(this.date).format("MMMM Do YYYY, hh:mm");
  }
}

export default Order;
```


#### `screens/shop/OrdersScreen.js`
``` js
import OrderItem from "../../components/shop/OrderItem";

const OrdersScreen = (props) => {
  const orders = useSelector((state) => state.orders.orders);

  return (
    <FlatList
      keyExtractor={(item) => item.id}
      data={orders}
      renderItem={(itemData) => (
        <OrderItem
          amount={itemData.item.totalAmount}

          // calling the `readableDate` property
          date={itemData.item.readableDate}
        />
      )}
    />
  );
};
```


#### `components/shop/OrderItem.js` (new)
``` js
import React from "react";
import { View, Text, StyleSheet, Button } from "react-native";
import CartItem from "./CartItem";
import Colors from "../../constants/Colors";

const OrderItem = (props) => {
  return (
    <View style={styles.orderItem}>
      <View style={styles.summary}>
        <Text style={styles.totalAmount}>${props.amount.toFixed(2)}</Text>
        <Text style={styles.date}>{props.date}</Text>
      </View>
      <Button color={Colors.primary} title="Show Details" />
    </View>
  );
};

const styles = StyleSheet.create({
  orderItem: {
    margin: 20,
    padding: 10,
    shadowColor: Colors.dark,
    shadowOpacity: 0.25,
    shadowOffset: { width: 0, height: 2 },
    shadowRadius: 8,
    elevation: 5,
    borderRadius: 10,
    backgroundColor: Colors.light,
    alignItems: "center",
  },
  summary: {
    flexDirection: "row",
    justifyContent: "space-between",
    alignItems: "center",
    width: "100%",
  },
  totalAmount: { fontFamily: "open-sans-bold", fontSize: 16 },
  date: { fontFamily: "open-sans", fontSize: 16, color: Colors.grey },
});

export default OrderItem;
```



## 176. Making the 'Show Details' button works
### <u>Project Code</u>
#### `screens/shop/OrdersScreen.js`
``` js
<OrderItem
  amount={itemData.item.totalAmount}
  date={itemData.item.readableDate}

  // added new
  items={itemData.item.items}
/>
```


#### `components/shop/OrderItem.js`
``` js
import React, { useState } from "react";

const OrderItem = (props) => {
  const [showDetails, setShowDetails] = useState(false);

  return (
    <View style={styles.orderItem}>
      // more code..

      <Button
        color={Colors.primary}
        title={showDetails ? "Hide Details" : "Show Details"}
        onPress={() => setShowDetails((prevState) => !prevState)}
      />
      {showDetails && (
        <View style={styles.detailItems}>
          {props.items.map((cartItem) => (
            <CartItem
              key={cartItem.productId}
              quantity={cartItem.quantity}
              amount={cartItem.sum}
              title={cartItem.productTitle}
              deletable={false}
            />
          ))}
        </View>
      )}
    </View>
  );
};
```

#### `screens/shop/CartScreen.js`
``` js
<CartItem
  // more code..
  deletable={true}
/>
```

#### `components/shop/CartItem.js`
``` js
{ props.deletable && <TouchableOpacity /> }
```



## 177. Building the `UserProductsScreen`
### <u>Project Code</u>
#### `navigation/shopNavigator.js`
``` js
import UserProductsScreen from "../screens/user/UserProductsScreen";

const AdminNavigator = createStackNavigator(
  { UserProducts: UserProductsScreen },
  {
    navigationOptions: {
      drawerIcon: (drawerConfig) => (
        <Ionicons
          name={Platform.OS === "android" ? "md-create" : "ios-create"}
          size={23}
          color={drawerConfig.tintColor}
        />
      ),
    },
    defaultNavigationOptions: defaultNavOptions,
  }
);

const ShopNavigator = createDrawerNavigator(
  {
    Products: ProductsNavigator,
    Orders: OrdersNavigator,
    Admin: AdminNavigator,
  },
  // more code..
);
```

#### `screens/user/UserProductsScreen.js` (new)
``` js
import React from "react";
import { FlatList, Platform } from "react-native";
import { useSelector } from "react-redux";
import { HeaderButtons, Item } from "react-navigation-header-buttons";

import ProductItem from "../../components/shop/ProductItem";
import HeaderButton from "../../components/UI/HeaderButton";

const UserProductsScreen = (props) => {
  const userProducts = useSelector((state) => state.products.userProducts);
  return (
    <FlatList
      keyExtractor={(item) => item.id}
      data={userProducts}
      renderItem={(itemData) => (
        <ProductItem
          image={itemData.item.imageUrl}
          title={itemData.item.title}
          price={itemData.item.price}
          onViewDetail={() => {}}
          onAddToCart={() => {}}
        />
      )}
    />
  );
};

UserProductsScreen.navigationOptions = (navData) => {
  return {
    headerTitle: "Your Products",
    headerLeft: () => (
      <HeaderButtons HeaderButtonComponent={HeaderButton}>
        <Item
          title="Menu"
          iconName={Platform.OS === "android" ? "md-menu" : "ios-menu"}
          onPress={() => {
            navData.navigation.toggleDrawer();
          }}
        />
      </HeaderButtons>
    ),
  };
};

export default UserProductsScreen;
```



## 178. Reorganizing the `ProductItem` component
### <u>Project Code</u>
#### `components/shop/ProductItem.js`
* Customized the buttons inside the `TouchableComponent`, so the `ProductItem` component can be reusable in both `ProductsOverviewScreen` and `UserProductsScreen` screens
``` js
// Customized the buttons inside the `TouchableComponent`, so the `ProductItem` component can be reusable in both `ProductsOverviewScreen` and `UserProductsScreen` screens
<TouchableComponent onPress={props.onSelect} useForeground>
  // remove <Button /> components
  <View style={styles.actionsContainer}>{props.children}</View>
</touchableComponent>
```

#### `screens/shop/ProductsOverviewScreen.js`
``` js
const ProductsOverviewScreen = (props) => {
  const selectItemHandler = (id, title) => {
    props.navigation.navigate("ProductDetail", {
      productId: id,
      productTitle: title,
    });
  };

  // more code..
  <ProductItem
    // more code..
    onSelect={() => {
      selectItemHandler(itemData.item.id, itemData.item.title);
    }}
  >

    // moved action buttons to the `ProductsOverviewScreen` 
    <Button
      title="View Details"
      onPress={() => {
        selectItemHandler(itemData.item.id, itemData.item.title);
      }}
    />
    <Button
      title="To Cart"
      onPress={() => dispatch(cartActions.addToCart(itemData.item))}
    />
  </ProductItem>
};
```

#### `screens/user/UserProductsScreen.js`
``` js
  <ProductItem
    // more code..
    onSelect={() => { /* TODO */ }}
  >
    <Button
      title="Edit"
      onPress={() => { /* TODO */ }}
    />
    <Button
      title="Delete"
      onPress={() => { /* TODO */ }}
    />
  </ProductItem>
};
```




## 179. Deleting a Product item
### <u>Project Code</u>
#### `store/action/products.js`
``` js
export const DELETE_PRODUCT = "DELETE_PRODUCT";

export const deleteProduct = (productId) => {
  return {
    type: DELETE_PRODUCT,
    pid: productId,
  };
};
```

#### `store/reducer/products.js`
``` js
import PRODUCTS from "../../data/dummy-data";
import { DELETE_PRODUCT } from "../actions/products";

const initialState = {
  availableProducts: PRODUCTS,
  userProducts: PRODUCTS.filter((product) => product.ownerId === "u1"),
};

export default (state = initialState, action) => {
  switch (action.type) {
    case DELETE_PRODUCT:
      return {
        ...state,
        availableProducts: state.userProducts.filter(
          (product) => product.id !== action.pid
        ),
        userProducts: state.userProducts.filter(
          (product) => product.id !== action.pid
        ),
      };
  }
  return state;
};
```


#### `store/reducer/carts.js`
``` js
import { DELETE_PRODUCT } from "../actions/products";

const initialState = {
  items: {},
  totalAmount: 0,
};

export default (state = initialState, action) => {
  switch (action.type) {
    // more code..

    case DELETE_PRODUCT: {
      if (!state.items[action.pid]) {
        return state;
      }

      const updatedItems = { ...state.items };
      const itemTotal = state.items[action.pid].sum;
      delete updatedItems[action.pid];

      return {
        ...state,
        items: updatedItems,
        totalAmount: state.totalAmount - itemTotal,
      };
    }
  }
  return state;
};
```


#### `screens/user/UserProductsScreen.js`
``` js
import { useDispatch } from "react-redux";
import * as productsActions from "../../store/actions/products";

const UserProductsScreen = (props) => {
  const dispatch = useDispatch();

  return (
    // more code..

    <ProductItem>
      <Button
        title="Delete"
        onPress={() => {
          dispatch(productsActions.deleteProduct(itemData.item.id));
        }}
      />
    </ProductItem>
  );
};
```




## 180. Adding basic editing & navigation logic
### <u>Project Code</u>
#### `navigation/shopNavigator.js`
``` js
import EditProductScreen from "../screens/user/EditProductScreen";

const AdminNavigator = createStackNavigator(
  { 
    UserProducts: UserProductsScreen, 
    EditProduct: EditProductScreen 
  },
  // more code..
);
```

#### `screens/user/EditProductScreen.js`
``` js
import React from "react";
import { View, Text, StyleSheet } from "react-native";

const EditProductScreen = (props) => {
  const id = props.navigation.getParam("productId");
  return (
    <View>
      <Text>EDIT {id}</Text>
    </View>
  );
};

const styles = StyleSheet.create({});

export default EditProductScreen;
```


#### `screens/user/UserProductsScreen.js`
``` js
const UserProductsScreen = (props) => {
  // more code..

  const editProductHandler = (id) => {
    props.navigation.navigate("EditProduct", { productId: id });
  };

  return (
    // more code..
    <ProductItem
      // more code..
      onSelect={() => {
        editProductHandler(itemData.item.id);
      }}
    >
      <Button
        color={Colors.primary}
        title="Edit"
        onPress={() => {
          editProductHandler(itemData.item.id);
        }}
      />
    </ProductItem>
  );
};

UserProductsScreen.navigationOptions = (navData) => {
  return {
    // more code..
    headerRight: () => (
      <HeaderButtons HeaderButtonComponent={HeaderButton}>
        <Item
          title="Add"
          iconName={Platform.OS === "android" ? "md-add" : "ios-add"}
          onPress={() => {
            navData.navigation.navigate("EditProduct");
          }}
        />
      </HeaderButtons>
    ),
  };
};
```




## 181. Handling User Input
### <u>Project Code</u>
#### `screens/user/EditProductScreen.js`
``` js
const EditProductScreen = (props) => {
  const prodId = props.navigation.getParam("productId");
  const editedProduct = useSelector((state) =>
    state.products.userProducts.find((prod) => prod.id === prodId)
  );

  const [title, setTitle] = useState(editedProduct ? editedProduct.title : "");
  const [imageUrl, setImageUrl] = useState(
    editedProduct ? editedProduct.imageUrl : ""
  );
  // price can't be changed
  const [price, setPrice] = useState("");
  const [description, setDescription] = useState(
    editedProduct ? editedProduct.description : ""
  );

  return (
    <ScrollView>
      <View style={styles.form}>
        <View style={styles.formControl}>
          <Text style={styles.label}>Title</Text>
          <TextInput
            value={title}
            onChangeText={(text) => setTitle(text)}
            style={styles.input}
          />
        </View>
        {editedProduct ? null : (
          <View style={styles.formControl}>
            <Text style={styles.label}>Price</Text>
            <TextInput
              value={price}
              onChangeText={(text) => setPrice(text)}
              style={styles.input}
            />
          </View>
        )}

        // more <View> component
      </View>
    </ScrollView>
  );
};

EditProductScreen.navigationOptions = (navData) => {
  const productId = navData.navigation.getParam("productId");
  return {
    headerTitle: productId ? "Edit Product" : "New Product",
    headerRight: () => (
      <HeaderButtons HeaderButtonComponent={HeaderButton}>
        <Item
          title="Save"
          iconName={
            Platform.OS === "android" ? "md-save" : "ios-save"
            // Platform.OS === "android" ? "md-checkmark" : "ios-checkmark"
          }
          onPress={() => {}}
        />
      </HeaderButtons>
    ),
  };
};
```


## 182. Using `Params` to submit user input
### <u>Project Code</u>
#### `screens/user/EditProductScreen.js`
``` js
import React, { useState, useEffect, useCallback } from "react";

const EditProductScreen = (props) => {
  // more code..

  // useCallback() ensures that
  // the function inside (console.log()) isn't recreated every time the component re-render
  // and therefore we avoid entering an infinite loop.
  const submitHandler = useCallback(() => {
    console.log("submited!!");
  }, []);

  useEffect(() => {
    props.navigation.setParams({ submit: submitHandler });
  }, [submitHandler]);

};

EditProductScreen.navigationOptions = (navData) => {
  const submitfn = navData.navigation.getParam("submit");

  return {
    headerRight: () => (
      <HeaderButtons HeaderButtonComponent={HeaderButton}>
        <Item
          title="Save"
          // more code..

          onPress={submitfn}
        />
      </HeaderButtons>
    ),
  };
};
```



## 183. Dispatching Actions for Creating & Update a Product
### <u>Project Code</u>
#### `store/actions/product.js`
``` js
export const CREATE_PRODUCT = "CREATE_PRODUCT";
export const UPDATE_PRODUCT = "UPDATE_PRODUCT";

export const createProduct = (title, description, imageUrl, price) => {
  return {
    type: CREATE_PRODUCT,
    productData: {
      title,
      description,
      imageUrl,
      price,
    },
  };
};

// we need `id` but not `price` for updating a product
export const updateProduct = (id, title, description, imageUrl) => {
  return {
    type: UPDATE_PRODUCT,
    pid: id,
    productData: {
      title,
      description,
      imageUrl,
    },
  };
};
```


#### `store/reducer/product.js`
``` js
import Product from "../../models/product";
import {
  CREATE_PRODUCT,
  DELETE_PRODUCT,
  UPDATE_PRODUCT,
} from "../actions/products";


const initialState = {
  availableProducts: PRODUCTS,
  userProducts: PRODUCTS.filter((product) => product.ownerId === "u1"),
};

export default (state = initialState, action) => {
  switch (action.type) {
    case CREATE_PRODUCT:
      const newProduct = new Product(
        new Date().toString(),
        "u1",
        action.productData.title,
        action.productData.imageUrl,
        action.productData.description,
        action.productData.price
      );

      return {
        ...state,
        availableProducts: state.availableProducts.concat(newProduct),
        userProducts: state.userProducts.concat(newProduct),
      };
    case UPDATE_PRODUCT:
      const userProductIndex = state.userProducts.findIndex(
        (prod) => prod.id === action.pid
      );

      const updatedProduct = new Product(
        action.pid,
        state.userProducts[userProductIndex].ownerId,
        action.productData.title,
        action.productData.imageUrl,
        action.productData.description,
        state.userProducts[userProductIndex].price
      );

      const updatedUserProducts = [...state.userProducts];
      updatedUserProducts[userProductIndex] = updatedProduct;

      const availableProductIndex = state.availableProducts.findIndex(
        (prod) => prod.id === action.pid
      );
      const updatedAvailableProducts = [...state.availableProducts];
      updatedAvailableProducts[availableProductIndex] = updatedProduct;

      console.log("product reducer", updatedAvailableProducts);
      return {
        ...state,
        availableProducts: updatedAvailableProducts,
        userProducts: updatedUserProducts,
      };

    case DELETE_PRODUCT:
      // more code..
  }
  return state;
};

```


#### `screens/user/EditProductScreen.js`
``` js
import { useSelector, useDispatch } from "react-redux";
import * as productsActions from "../../store/actions/products";

const EditProductScreen = (props) => {
  const dispatch = useDispatch();

  const submitHandler = useCallback(() => {
    if (editedProduct) {
      dispatch(
        productsActions.updateProduct(prodId, title, description, imageUrl)
      );
    } else {
      dispatch(
        productsActions.createProduct(title, description, imageUrl, +price)
      );
    }
  }, [dispatch, prodId, title, description, imageUrl, price]);

  useEffect(() => {
    props.navigation.setParams({ submit: submitHandler });
  }, [submitHandler]);
};
```



## 184. Time to improve App! - Alert before delete, Card component
### <u>Project Code</u>
#### `screens/user/UserProductsScreen.js`
``` js
import { Alert } from "react-native";

  // more code..
  const deleteHandler = (id) => {
    Alert.alert("Are you sure?", "Do you really want to delete this item?", [
      {
        text: "No",
        style: "default",
      },
      {
        text: "Yes",
        style: "destructive",
        onPress: () => {
          dispatch(productsActions.deleteProduct(id));
        },
      },
    ]);
  };

  // more code..
  <Button
    color={Colors.primary}
    title="Delete"
    // using binding also works
    // onPress={deleteHandler.bind(this,itemData.item.id)}
    onPress={() => {
      deleteHandler(itemData.item.id);
    }}
  />
```


#### `components/UI/Card.js`
``` js
import React from "react";
import { View, StyleSheet } from "react-native";
import Colors from "../../constants/Colors";

const Card = (props) => {
  return (
    <View style={{ ...styles.card, ...props.style }}>{props.children}</View>
  );
};

const styles = StyleSheet.create({
  card: {
    shadowColor: Colors.dark,
    shadowOpacity: 0.25,
    shadowOffset: { width: 0, height: 2 },
    shadowRadius: 8,
    elevation: 5,
    borderRadius: 10,
    backgroundColor: Colors.light,
  },
});

export default Card;
```