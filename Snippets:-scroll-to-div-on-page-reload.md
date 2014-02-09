I did not test them yet. Just collecting options.

```
function scrollToElement(ele) {
    $(window).scrollTop(ele.offset().top).scrollLeft(ele.offset().left);
}
```

where ele is your element (jQuery) .. for example : `scrollToElement($('#myid'));`