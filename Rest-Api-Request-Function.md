Have 3 ways to call this function
1. Using Vue plugin
2. Import wp-rest-loop/Index.js in your project
3. import direct the file wp-rest-loop/Request.js

All 3 ways work in the same form, just changing the name of the function and how you call him.
## How Use

### 1 Vue.plugin
```
funcion exmaple_function(){
   let args = {
      url: 'https://urlOfRequestApi.com/',
      route: 'posts',
      var: {
         per_page: 2,
         publish: true
      },

      };
   this.$wp_rest_request(args);
}
```
### 1 Using Index.js
```
import Requests from "./src/wp-res-loop/index.js";

funcion exmaple_function(){
   let args = {
      url: 'https://urlOfRequestApi.com/',
      route: 'posts',
      var: {
         per_page: 2,
         publish: true
      },

      };
   Requests.methods.wp_rest_request(args);
}
```
### 3 Using Request.js
```
import {Request} from "./src/wp-res-loop/Request.js";

funcion exmaple_function(){
   let args = {
      url: 'https://urlOfRequestApi.com/',
      route: 'posts',
      var: {
         per_page: 2,
         publish: true
      },

      };
   Request(args);
}
```

### Args
Name  | Type         | Value
------|--------------|-------
url   | __[string]__ | the url of request. __default__: site json endpoint
route | __[string]__ | parameter after the url
var   | __[object]__ | variables in the end of url