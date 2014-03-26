```
// Search form in primary navigation menu
// Methode 1 - met get_search_form() en ob (=php output buffer) functies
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
```
// Search form in primary navigation menu
// Methode 2 met volledig form in <li></li>
add_filter('wp_nav_menu_items', 'add_search_form', 10, 2);

 function add_search_form($items, $args) {
          if( $args->theme_location == 'CHANGE-THIS-TO-YOUR-MENU-NAME' )
          $items .= '<li class="search"><form role="search" method="get" id="searchform" action="'.home_url( '/' ).'"><input type="text" value="search" name="s" id="s" /><input type="submit" id="searchsubmit" value="'. __('Search') .'" /></form></li>';
     return $items;
}
```