### Get Thumbnail Function

1 - Code, Examples used a .vue file

```
<template>
  <div class="entry-posts">
    <article v-for="post in posts" v-bind:key="post.id" >    
      <h2>{{ post.title.rendered }}</h2>
      <img v-bind:src="$get_thubnail(post)">
      <p>{{ post.excerpt.rendered.replace(/<\/?[^>]+>/gi, '') }}</p>
    </article>
  </div>
</template>

<script>
export default {
  data() {
    return {
      posts: []
    };
  },
  created: function(){
    let args = {
      route: 'posts',
      filters:{
        per_page: 3
      }
    };

    this.posts = this.$get_posts(args);

  }
};
</script>

```
