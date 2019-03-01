# Loop of Posts

This theme came with a plugin that works look like the WordPress loop.
Of course, still is not at the same level but with this, you can get every data of the Wp Rest API in any component child of your project.

You can use the loop without vue.js too, just import the **index.js** file of the wp-rest-loop folder in your project. It is pure js so will work in most of the projects.

But remember to change the variable 'siteName' of the file because if you don't get the data with the WordPress files you can't get the loop to work, just change to 'http://yoursitename//wp-json/wp/v2/' and should resolve this issue.
## Examples of usage:

### Loop of Posts
1. Default Use
```
function myCustomDeafultLoop(){
    let args = {
        route: "posts",
        filters: {
        per_page: 5,
        order: 'asc'
    }
    let posts = this.$get_posts(args);

    <!-- see the results in console -->
    console.log(posts);
    };
}

```




2. Using custom Endpoint:
```     
function myCustomEndpoint(){
    let args = {}
    let endipoint = '';
    let posts = this.$get_posts(args, endipoint);

    <!-- see the results in consol -->
    console.log(posts);
};
```     
## Loop Args

Parameter     | Value
------------- | -------------
route         | **string:** First parameter of endpost: __default:__ posts - [See All Parameter Routes](http://www.google.fr/)
per_Page      | **int:** Number of Posts to receve

## EndPoint
This is how is moutend the endPoint of $GetPosts Loop
```
let endPoint = http://siteName/wp-json/v2/ + route + endline + filters;
```
So if you wnat you can ignore the filter and routes and use just the endline.

The siteName json is get automaticly by the wp_localize_script();
