Here I collected material on use of custom functions in Wordpress. My goal is finding best practices to be flexible without 'touching' core files and hence retain  maintainability.

## Greg Reindels approach
[http://www.gregreindel.com/wordpress-custom-functions-file/](http://www.gregreindel.com/wordpress-custom-functions-file/)

> "At times you may need to add code to your themes functions.php file. I personally like to keep my functions file and other theme files as clean and organized as possible."

Follow these steps  
1    Create a folder within your child theme named “**lib**”  
2    Within the new “lib” folder, create a file named “**my_functions.php**”  
 
    // my_functions.php initial content  
    <?php  
    /**  
    * My Custom Functions  
    */    

3    Paste this code in your themes current **functions.php** file  

    // Add My Custom Functions File  
    include_once( get_stylesheet_directory() . '/lib/my_functions.php' );  

## Justin Tadlocks Plugin approach
[Link to Justins article about custom functions plugin](http://justintadlock.com/archives/2011/02/02/creating-a-custom-functions-plugin-for-end-users)  
[Additional article about functions](http://justintadlock.com/archives/2010/12/30/wordpress-theme-function-files)

> "Creating a custom functions plugin

> For the two methods described in this tutorial, you will need to create a custom functions plugin. This plugin will house all of your custom functions. Before doing anything else, create a file called my-custom-functions.php on your computer. Place the following code in this file."

    <?php  
    /**  
     * Plugin Name: My Custom Functions  
     * Plugin URI: http://yoursite.com  
     * Description: This is an awesome custom plugin with functionality that I'd like to keep when switching things.  
     * Author: Your Name  
     * Author URI: http://yoursite.com  
     * Version: 0.1.0  
     */  
    
    /* Place custom code below this line. */  
    
    /* Place custom code above this line. */  
    ?>  

> ### Option #1: “Must-Use” plugin

> Not many WordPress users are aware of what’s called the mu-plugins folder. WordPress doesn’t even ship with this folder by default, so it’s a bit of a hidden gem that I wish more folks knew about. Traditionally, it’s been thought of as part of the multi-site (old WordPress MU) setup by many people, but this folder works for single-site installs too.

> The “mu” in the mu-plugins folder name stands for “must use.” What this means is that any plugins in this folder automatically run on all sites (single site or all sites on a multi-site install). There’s no need to activate them. They just run. This should feel familiar to those of you that are used to having code that just runs when adding it to your theme’s functions.php.

> If you don’t already have a must-use plugins folder, go to the wp-content directory on your WordPress install and create a sub-directory named mu-plugins. Then, add your my-custom-functions.php file to this directory. Your directory should look like the following:

     /wp-content  
         /mu-plugins  
            /my-custom-functions.php"  


> ### Option #2: Regular plugin

> If you’d rather have a plugin that you can activate/deactivate, you can create a regular plugin. The process is much the same as in the previous step. Rather than adding your plugin to the mu-plugins folder, you would add your my-custom-functions.php file to the plugins folder in the wp-content directory.

> Your file and directory structure would look like the following:

> /wp-content
> 	/plugins
> 		/my-custom-functions.php"

***********************************************************************