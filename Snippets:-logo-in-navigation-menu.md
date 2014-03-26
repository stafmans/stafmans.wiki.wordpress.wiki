**Question:** How to add logo in navigation bar before menu items?

**Answer:** Try this from your child themes functions.php file.  

You can add the image using various methods. Tested on a Twenty Thirteen & Twenty Twelve child  
```php
theme.add_filter( 'wp_nav_menu_items', 'wpsites_add_logo_nav_menu', 10, 2 );

function wpsites_add_logo_nav_menu( $menu, stdClass $args ){

    if ( 'primary' != $args->theme_location )
        return $menu;

    $menu .= sprintf( '<span class="nav-logo">%s</span>', __( '<a href="http://www.example.dev/wp-content/uploads/2013/12/zapier.jpg"><img src="http://www.example.dev/wp-content/uploads/2013/12/zapier.jpg" alt="zapier" width="86" height="42" class="alignnone size-full wp-image-37427" /></a>' ) );

    return $menu;
}

Sample CSS for your child themes style.css file:
```css
.nav-logo {
float: left;
margin-right: 20px;
}
```
You'd also want some Media Queries which will vary per theme.

Here's the result on Twenty Twelve:

[<iframe src="https://app.box.com/embed_widget/f668o4egbhsq/s/f3vzqhp6mazj44u8xlmq?view=list&sort=name&direction=ASC&theme=blue" width="500" height="400" frameborder="0" allowfullscreen webkitallowfullscreen mozallowfullscreen oallowfullscreen msallowfullscreen></iframe>](example in twenty twelve)