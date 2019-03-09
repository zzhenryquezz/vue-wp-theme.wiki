# Loop of Posts

This theme came with a plugin that works look like the WordPress loop.
Of course, still is not at the same level but with this, you can get every data of the Wp Rest API in any component child of your project.

You can use the loop without vue.js too, just import the **index.js** file of the wp-rest-loop folder in your project. It is pure js so will work in most of the projects.

But remember to change the variable 'siteName' of the file because if you don't get the data with the WordPress files you can't get the loop to work, just change to 'http://yoursitename//wp-json/wp/v2/' and should resolve this issue.
## Examples of usage:
> See the component example: [Click here to see](https://github.com/zzhenryquezz/vue-wp-theme/blob/master/src/components/pages/HomePage.vue) 
### Loop of Posts
1. Default Use
```
export default {
  data() {
    return {
      posts: [],
    };
  },
  created: function(){
    let args = {
        route: "posts",
        filters: {
        per_page: 5,
        order: 'asc'
    }
    this.$get_posts(args).then( (posts) => {
        this.posts = posts;
 
        <!-- see the results in console -->
        console.log(this.posts);
  };
 }
}

```
## Loop Args

Parameter     | Value
------------- | -------------
route         | **string:** First parameter of endpoint: __default:__ posts - [See All Parameter Routes](http://www.google.fr/)
filters      | whenever variable that you want Ex: ?per_page=5, ?order=asc

## EndPoint
This is how is mounted the endPoint of function in /src/wp-rest-loop/GetPosts.js
```
set_filters(args){

    let endPoint = this.siteName;
    
    if (args.route !== undefined) {
      endPoint += args.route;
    }

    if(args.filters !== undefined){
      Object.keys(args.filters).forEach( arg => {
        if (arg !== undefined) {
          endPoint += `?${arg}=${args.filters[arg]}`;
        }
      });
    }

    this.endPoint = endPoint;

  }
```
So you can ignore the filter and use just the routes if you want.

The siteName json is get automaticly by the wp_localize_script();
