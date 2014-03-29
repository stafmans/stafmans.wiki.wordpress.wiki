## How can I implement it into WordPress?

1. Copy the CSS and JS folders to your theme folder. 
2. Open your header.php of your theme. 
3. Add the HoverAlls.js and HoverAlls.css links as shown in the DOCS 
4. Run your site and view the source code. You should see links to the hoveralls.css, hoveralls.min.js, and your version of jquery that is loaded with WordPress. Make sure each of these is loaded and linked correctly. Click the link and it should go out and show you that file. 
5. If jQuery isn’t showing up in your theme, search the web for “wordpress enqueue jquery”. 
6. Once all of those are added and you’ve confirmed that WordPress is linking, finding and loading those files, you’re ready to use it :) 
7. If you want a site-wide effect, open your footer.php and enter your HoverAlls calls there (same format as in DOCs) 
8. If you want a single page effect, open your single page file and add the info there

### Question: where to put css?
Thank you so much for getting back to me! All your suggestions worked, the only thing is that I don’t understand is where I copy the css then to when I link the html id to the css. Do I create a new file or add it to my existing main stylesheet?  
**Answer:** _When assigning classes inside your HoverAlls call it will use the classes available, so you can place your styles in whatever stylesheet you want – as long as that page is loading it._