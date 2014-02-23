I give my directions for both a **single-site** and **multi-site** install. All steps are needed for a single-site migration, but I make a remark when something _extra_ is needed for a multi-site migration.

###step 1: sync dev directory with FTP

Be careful with the `config.php` file. 
Try to exclude `.DS_Store` files. I use a filter with sync.
Better install WP and just sync `wp-content` or `wp-content/themes` directory.   

###step2: doublecheck config.php

