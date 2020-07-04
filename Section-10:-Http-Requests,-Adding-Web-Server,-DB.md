## 198. Setup & How to Send Requests
* [Firebase Realtime Database](https://firebase.google.com/docs/database)
* [rn-topsho](https://console.firebase.google.com/u/0/project/rn-topshop/database/rn-topshop/data) Firebase console



## 199. Installing Redux Thunk
[Redux Thunk](https://www.npmjs.com/package/redux-thunk) middleware allows you to write action creators that return a function instead of an action. The thunk can be used to delay the dispatch of an action, or to dispatch only if a certain condition is met. The inner function receives the store methods `dispatch` and `getState` as parameters.
```
$ npm install redux-thunk
```


## 201. Fetch Products from Server
### Response from a `fetch` call from Firebase
``` js
Object {
  "-MBNUZ_4lZc-8RIPRjr7": Object {
    "description": "Canadian mountain hat",
    "imageUrl": "https://cdn.pixabay.com/photo/2015/11/29/18/29/hat-1069100_1280.jpg",
    "price": 85.99,
    "title": "Hat",
  },
}
```