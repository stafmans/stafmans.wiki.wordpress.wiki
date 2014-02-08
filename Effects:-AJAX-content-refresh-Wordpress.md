source: [Tuts+ AJAX & Wordpress pagination tutorial](http://code.tutsplus.com/articles/getting-started-with-ajax-wordpress-pagination--wp-23099)  

### Part 1: Little test within a Wordpress page  

#### 1. Insert HTML snippet in a Wordpress page  

```
<p><input type="hidden" name="GreetingAll" id="GreetingAll" value="Hello Everyone!" />
  <input type="submit" id="PleasePushMe" />
  <div id="test-div1">
  </div></p>
```

#### 2. Create a my.js file  

Create this file preferrably in a /js subfolder.  

#### 3. Enqueue the my.js file in functions.php  

```
function add_myjavascript(){
  wp_enqueue_script( 'ajax-implementation.js', get_bloginfo('template_directory') . "/scripts/ajax-implementation.js", array( 'jquery' ) );
  }
  add_action( 'init', 'add_myjavascript' );<p></p>
```

#### 4. Insert AJAX function in my.js file  

```
jQuery(document).ready(function() {
  var GreetingAll = jQuery("#GreetingAll").val();
jQuery("#PleasePushMe").click(function(){ jQuery.ajax({
  type: 'POST',
  url: 'http://www.yoursitename.com/wp-admin/admin-ajax.php',
  data: {
  action: 'MyAjaxFunction',
  GreetingAll: GreetingAll,
  },
  success: function(data, textStatus, XMLHttpRequest){
  jQuery("#test-div1").html('');
  jQuery("#test-div1").append(data);
  },
  error: function(MLHttpRequest, textStatus, errorThrown){
  alert(errorThrown);
  }
  });
  }));
  });
```

#### 5. Create function and action in function.php  

```
function MyAjaxFunction(){
  //get the data from ajax() call
   $GreetingAll = $_POST['GreetingAll '];
   $results = "<h2>".$GreetingAll."</h2>";
  // Return the String
   die($results);
  }
  // creating Ajax call for WordPress
   add_action( 'wp_ajax_nopriv_ MyAjaxFunction', 'MyAjaxFunction' );
   add_action( 'wp_ajax_ MyAjaxFunction', 'MyAjaxFunction' );
```

### Part 2: AJAX Page Navigation  



