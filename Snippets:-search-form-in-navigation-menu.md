Method 1: [http://bavotasan.com/2011/adding-a-search-bar-to-the-nav-menu-in-wordpress/]
(http://bavotasan.com/2011/adding-a-search-bar-to-the-nav-menu-in-wordpress/)  
I guess this is the original shown on WPrecipes.  
```php
// Method 1
add_filter( 'wp_nav_menu_items','add_search_box', 10, 2 );
function add_search_box( $items, $args ) {
    $items .= '<li>' . get_search_form( 'echo=0' ) . '</li>';
    return $items;
}
```
Method 2: [http://www.wprecipes.com/how-to-automatically-add-a-search-field-to-your-navigation-menu](http://www.wprecipes.com/how-to-automatically-add-a-search-field-to-your-navigation-menu)  
Then I geuss this woul be an improved version of the on listed here as 'method 1'.  
```php
// Methode 2 - met get_search_form() en ob (=php output buffer) functies
// om de outputn van get_search_form() te kanaliseren.
add_filter('wp_nav_menu_items','add_search_box', 10, 2);
function add_search_box($items, $args ) {

        ob_start();
        get_search_form();
        $searchform = ob_get_contents();
        ob_end_clean();

        $items .= '<li>' . $searchform . '</li>';
 
    return $items;
}
```
source method 3: [http://www.paulund.co.uk/add-search-form-to-a-wordpress-menu](http://www.paulund.co.uk/add-search-form-to-a-wordpress-menu)
```php
// Search form in primary navigation menu
// Methode 3 met volledig form in <li></li>
add_filter('wp_nav_menu_items', 'add_search_form', 10, 2);

 function add_search_form($items, $args) {
          if( $args->theme_location == 'CHANGE-THIS-TO-YOUR-MENU-NAME' )
          $items .= '<li class="search"><form role="search" method="get" id="searchform" action="'.home_url( '/' ).'"><input type="text" value="search" name="s" id="s" /><input type="submit" id="searchsubmit" value="'. __('Search') .'" /></form></li>';
     return $items;
}
```  

###extra info on the $args argument

####Customizing Only a Specific Menu using the “wp_nav_menu_items” Hook?  

Thanks to some help on here, I've managed to add a custom search box to my main menu... by adding this to my theme's functions.php
```php
add_filter('wp_nav_menu_items','search_box_function');
  function search_box_function ($nav){
  return $nav."<li class='menu-header-search'><form action='http://example.com/' id='searchform' method='get'><input type='text' name='s' id='s' placeholder='Search'></form></li>";
}
```

**Question:** However, I've now added another menu to put in the footer, but the search box gets added to this one too. How would I add the search box to the primary menu only?

My code for registering the menus is:
```php
register_nav_menus( array(
  'primary' => __( 'Primary Navigation', 'twentyten' ),
  'secondary'=>__('Secondary Menu', 'twentyten' ),

 ) );
```
..and the code to display the secondary menu is:
```php
wp_nav_menu( array( 'container_class' => 'menu-header', 'theme_location' => 'secondary' ) );  
```

**Answer:** To only add the custom search box to the main menu you could pass the second parameter provided by the wp_nav_menu_items filter and check if the theme_location is the primary location
```php
add_filter('wp_nav_menu_items','search_box_function', 10, 2);
function search_box_function( $nav, $args ) {
    if( $args->theme_location == 'primary' )
        return $nav."<li class='menu-header-search'><form action='http://example.com/' id='searchform' method='get'><input type='text' name='s' id='s' placeholder='Search'></form></li>";

    return $nav;
}
```