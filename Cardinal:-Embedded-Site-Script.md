This page is for those using the Cardinal Embedded Site Script.

## Daily CM Sale
Add the following to your page html:
```html
<div id="cardinal-body"></div>
```
You'll need to add the script tag provided as well!

**You can style the view with the following CSS:**  
`#cardinal-body` is the main container for the incoming data.   
`span.cardinal-header` has the text for the CM Sale Item name and the sale price.  
`div.cardinal-image-div` is the container for the CM Sale Image.  
`img.cardinal-image` is the image for the CM Sale.

You can hide the image, for example with:
```CSS
img.cardinal-image {
    display: none;
}
```

## Daily Group Finder Operation
Add the following to your page html:
```html
<div id="swtor-gf-body"></div>
```
**You can style the view with the following CSS:**  
`div#swtor-gf-body` is the main container for the incoming data.  
`span.swtor-gf-header` has the text for the Daily Group Finder operation.  
`div.swtor-gf-wrapper` is the container for the Daily Group Finder screenshot.  
`img.swtor-gf-image` is the screenshot for the Daily Group Finder.

You can hide the image, for example with:
```CSS
img.swtor-gf-image {
    display: none;
}
```