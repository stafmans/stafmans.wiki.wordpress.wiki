source: [Tuts+ AJAX & Wordpress pagination tutorial](http://code.tutsplus.com/articles/getting-started-with-ajax-wordpress-pagination--wp-23099)  

### Part 1: Little test within a Wordpress page  

1. Insert HTML snippet in a Wordpress page  

```
<p><input type="hidden" name="GreetingAll" id="GreetingAll" value="Hello Everyone!" />
  <input type="submit" id="PleasePushMe" />
  <div id="test-div1">
  </div></p>
```

2. Create a my.js file  

Create this file preferrably in a /js subfolder.  

3. Enqueue the my.js file in functions.php  

```
function add_myjavascript(){
  wp_enqueue_script( 'ajax-implementation.js', get_bloginfo('template_directory') . "/scripts/ajax-implementation.js", array( 'jquery' ) );
  }
  add_action( 'init', 'add_myjavascript' );<p></p>
```

4. Insert AJAX function in my.js file  
5. Create function and action in function.php  


### Part 2: AJAX Page Navigation  
