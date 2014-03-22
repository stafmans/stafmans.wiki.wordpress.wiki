###Wildcards

First Header | Second Header
------------ | -------------
Content from cell 1 | Content from cell 2
Content in the first column | Content in the second column

\d  = digit  
\w  = alfanumeric  
\s  = space  
.  = almost everything, 1 character  
^  = start of string  
$  = end of string  
|  = or  
?  = with or without for the last character  
\*  = zero or more times  

###Examples

^.* = selects all files before the .dot  

- [x] @mentions, #refs, [links](), **formatting**, and <del>tags</del> supported
- [x] list syntax required (any unordered or ordered list supported)
- [x] this is a complete item
- [ ] this is an incomplete item

#1
mojombo#1
mojombo/github-flavored-markdown#1

16c999e8c71134401a78d4d46435517b2271d6ac
mojombo@16c999e8c71134401a78d4d46435517b2271d6ac
mojombo/github-flavored-markdown@16c999e8c71134401a78d4d46435517b2271d6ac