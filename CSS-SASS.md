### Version
* CSS 3.x / SASS: 3.4.x

### Naming
* Keep the names of classes en id’s uniformly across all projects. 
* General variables. Example: $mainFontcolor, $backgroundColor, etc
* Create different file to hold variables.
* Seperate id en class names with “-”. Example: `article-title`

### Method of working
* Specifity: http://tinyurl.com/oq8r4vp
* Bootstrap v3
* Use the outliner tool to check your headings. http://tinyurl.com/nmqkjw8
* Add an ID to the body tag for identification
* Add classes to the body tag to manipulate other elements.
* Indent CSS for readability
Example:

```
body{}   
    body .container{}  
        body .container .article{}
    body .footer{}
```

* Links styled to a block element and then adjusted using lineheight and padding.
* Font-size: 0 on the container when using inline-block.
* Use the “Active” selector.
* Use 100% width + max-width for responsiveness and centering
