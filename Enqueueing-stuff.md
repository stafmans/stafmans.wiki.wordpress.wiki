[Sourcelink to Tutsplus article](http://wp.tutsplus.com/tutorials/the-ins-and-outs-of-the-enqueue-script-for-wordpress-themes-and-plugins/)

The wp_enqueue_script function is the best solution for loading JavaScript files into your WordPress site. If you’re developing a theme that uses JavaScript or JavaScript Libraries, the wp_enqueue_script function is the way to go. If you haven’t really used this before though, it can be confusions… so today, we’ll be taking an in depth look into how to properly load scripts into your theme or plugin using the enqueue function.

## Why Do We Use The Enqueue Function?
If you’re coming from a basic HTML background, you’re probably used to simply loading up Javascript files (including anything from jQuery to plugin scripts) directly into the header or footer of your document. That’s fine when you’re in a standalone environment like a basic HTML page… but once you introduce the myriad of other scripts that might potentially run on a WordPress installation, it gets trickier to do what I’ll call “crowd management” with your scripts.
So why not load your JavaScript in the Header or the Footer? The answer is pretty simple: By including your JavaScript like that, you run the risk of having conflicts with your JavaScript across your installation (think, multiple plugins trying to load the same scripts, or different versions of that script). Furthermore, your JavaScript will load on every page, even if you don’t need it to. This will cause an unnecessarily longer load time for you pages, and can interfere with other JavaScript, like from a plugin or within the dashboard… and that’s a No No in WP development.
By using the wp_enqueue_script function. You’ll have better control with how and when you load your JavaScript. You can even decide whether to load into the header or footer.

## Understanding the wp_enqueue_script Function
The wp_enqueue_script function is what loads scripts into you WordPress site. You’re usually going to use it in your functions.php file.
The wp_enqueue_script function itself is pretty straight forward, so let’s take a look it’s structure.

		wp_enqueue_script( $handle, $src, $deps, $ver, $in_footer );

**$handle**  
This is the handle (the name) of the script to be loaded. It should be in all lower case.  
This is Required  
Default: None  
**$scr**  
This is the URL of the script.  
If you’re loading locally from your server you shouldn’t hard code the URL for scripts on your server. It’s better to use content_url, bloginfo("template_url"), or get_template_directory_uri() (recommended by the WordPress Function Reference) for themes, and plugins_url for plugins.  

		<?php wp_enqueue_script('myscript', content_url('/myTheme/js/myScript.js'__FILE__)); // content_url ?>  
		<?php wp_enqueue_script('myscript', bloginfo('template_url').'/js/myScript.js'__FILE__); // bloginfo("template_url") ?>  
		<?php wp_enqueue_script('myscript', get_template_directory_uri().'/js/myScript.js'__FILE__); // get_template_directory_uri() ?>  
		<?php wp_enqueue_script('myscript', plugins_url('/myPlugin/js/myScript.js'__FILE__)); // plugins_url ?>  


...nog afmaken