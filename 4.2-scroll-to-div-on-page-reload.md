I did not test them yet. Just collecting options.

```
function scrollToElement(ele) {
    $(window).scrollTop(ele.offset().top).scrollLeft(ele.offset().left);
}
```

where ele is your element (jQuery) .. for example : `scrollToElement($('#myid'));`

##### Options to try:  
[jQuery scroll To Element](http://stackoverflow.com/questions/6677035/jquery-scroll-to-element#answer-6677069) (Stackoverflow)  
[jQuery.ScrollTo](http://flesler.blogspot.nl/2007/10/jqueryscrollto.html)  
[Keep scroll position](http://stackoverflow.com/questions/17642872/refresh-page-and-keep-scroll-position) (Stackoverflow)  
