I give my directions for both a **single-site** and **multi-site** install. All steps are needed for a single-site migration, but I make a remark when something _extra_ is needed for a multi-site migration.

###step 1: sync dev directory with FTP

Be careful with the `config.php` file. 
Try to exclude `.DS_Store` files. I use a filter with sync.
Better install WP and just sync `wp-content` or `wp-content/themes` directory.   

###step2: doublecheck config.php

**single-site**: database details are valid?  

**multi-site**: root-path details are valid?  

###step3: expert and import SQL database

You can do this via the **phpMyAdmin** page of the hostingprovider, but when you do it often it's more convenient to use a local tool to connect to your MySQL databases. Your hostingprovider need to facilitate this access. (The professional ones do this, but for me this was a reason to switch hosting). I use the free **[Sequel Pro](http://www.sequelpro.com)** tool.  

###step 4: find and replace URL's in SQL database

I use the Free and excellent **[interconnectit search and replace script](https://interconnectit.com/products/search-and-replace-for-wordpress-databases/)** for this but of course you can as well make a SQL query within Sequel Pro. Something I will probably do some time too.  

**single-site**  
replace `localhost/mydomain.dev` with `mydomain.com`  

You can also use `http://localhost/mydomain.dev` and `http://mydomain.com`.  
Careful choose the proper strings, especially when using subdomains or directories. If you make a mistake you can empthy the database and re-import it again. Do this, because correcting after a mistake can be tricky. Especially if you are not sure what excactly your mistake was.  

**multi-site**
A multi-site migration needs two extra queries because of extra tables for blogs and sites.  
Careful that you start with the most specific query, otherwise the next queries wont't lead to proper results.  

1. replace `localhost/mydomain.dev` with `mydomain.com`
2. replace `localhost` with `mydomain.com` ONLY the root!
3. replace (this one I have to check still, cause i do it manually with phpMyAdmin or Sequel Pro)

I give a real example:  
1. `localhost/staflab.wp` becomes `staflab.net/wp`  
2. `localhost` becomes `staflab.net`  
3. `staflab.wp` becomes `wp`  

