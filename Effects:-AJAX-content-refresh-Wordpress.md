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

#### 1. Check or create pagination links  

For single post navigation single.php, for blog page page.php or index.php

```
<ul id='PaginationExample'>
  <li><?php next_posts_link('&laquo; Older Entries') ?></li>
  <li><?php previous_posts_link('Newer Entries &raquo;') ?></li>
  </ul>
```

#### 2. AJAX content refresh function for my.js  

```
<script type="text/javascript" charset="utf-8">
jQuery(document).ready(function(){
jQuery('#PaginationExample a').live('click', function(e){
  e.preventDefault();
  var link = jQuery(this).attr('href');
  jQuery('#ID').html('Loading...');
  jQuery('#ID').load(link+' #contentInner');
   
  });
   
  });
  </script>
```

Change the #ID with the ID of the div wrapping the #contentInner div of your page (the div holding your content) and add the code in the header.php file of your theme.

#### 3. Check of create DIVs  

In single.php or page.php or index.php.  

```
<div id='mycontent'>
 <div id='contentInner'>
 All the Posts & navigations are located here
 </div>
 </div>
```

### Part 3: Some Best Practices for AJAX in Wordpress

**Always use wp_localize_script() to declare the JavaScript global variables**  

```
// code to embed th  java script file that makes the Ajax request
wp_enqueue_script( 'ajax-request', plugin_dir_url( __FILE__ ) . 'js/ajax.js', array( 'jquery' ) );
   
  // code to declare the URL to the file handling the AJAX request <p></p>
wp_localize_script( 'ajax-request', 'MyAjax', array( 'ajaxurl' => admin_url( 'admin-ajax.php' ) ) );
```

**Always use admin-ajax.php to handle the AJAX requests**
All the AJAX requests should be directed to wp-admin/admin-ajax.php. While using this, there is a required parameter for the requests sent to the admin-ajax. This action parameter will execute one of these hooks depending on whether the user is logged in or not.  

```
// when the user is logged in
do_action( 'wp_ajax_nopriv_' . $_REQUEST['action'] );
 
// when the user is not logged in:
do_action( 'wp_ajax_' . $_POST['action'] );
```

**You can use the in built jQuery Form plugin to submit forms in your WordPress page.**
You will generally use Ajax to avoid page reloading when your are submitting forms in WordPress. To make it more efficient you can use the Jquery plugin to handle the Ajax Form submission. You can use the handler: **jquery-form**  

```
wp_enqueue_script( 'json-form' );
```

Now submit the form using Ajax

```
jQuery('#form').ajaxForm({
  data: {
  // Here you can include additional data along with the form fields
  },
  dataType: 'json',
  beforeSubmit: function(formData, jqForm, options) {
  // optional data processing before submitting the form
  },
  success : function(responseText, statusText, xhr, $form) {
  }
  });
```

**Please be careful with default jQuery JSON Parsing!**  
In jQuery version 1.3.2 or earlier, eval is used to convert a JSON string into an object. It may be fast but it’s not safe. The best way is to include the latest version of Jquery while working.  

### Conclusion

Using Ajax you can make your site more interactive and user friendly. Its highly recommendable to use Ajax while developing your own plugins and Themes. However, its very important to implement Ajax correctly and securely else it may be disastrous.  