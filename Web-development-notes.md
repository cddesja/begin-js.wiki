

## HTML
Each page needs a:
```
<!DOCTYPE HTML>
<html>
</html>
```
and consists of `<head></head>` and a `<body></body>`.
- Title goes in `<head>`

use `style =""` and add `font-family:`, `color:`, `font-size:`, `background-color:` to that. seperate these arguments with `;`

use `<table>` for tables and `<thead>` and `<tbody>` for the head and the body of the table. Use `<th>` inside `<tr>` for `<thead>` and use `<td>` inside `<tr>` for `<tbody>`. the `colspan` attribute sets the nubmer of columns

`<span>` should be used to give attributes to individual elements like turning words red, e.g.

insert `<br/>` to include vertical white space

## CSS

- to link to the CSS: `<link type="text/css" rel="stylesheet" href="stylesheet.css"/>`

```
selector {
    property: value;
}
```

CSS allows you to make changes to styles over and over again with less writing and to be able reuse code for multiple pages.

can set font size with units of `px` (for number of pixels) or `em` to specify relative font size depending upon the device.

`margin: auto;  /* this sets equal margins for the element */`

- any HTML element can be a CSS selector

- For nested elements in CSS

```
div div p {
    /*CSS stuff!*/
}
```
- There's also a very special selector you can use to apply CSS styling to every element on the page: the * selector.

```
div > p { 
/* Some CSS */ 
}
```
This only grabs `<p>`s that are nested directly inside of `<div>`s; 

```
.class {
	
	}
```
- this is a class for multiple elements :)

```
#id {
	
}	
```
- this is an ID, use it for creating a unique element


The CSS syntax for pseudo selectors is
```
selector:pseudo-class_selector {
    property: value;
}
```
- useful for changing the properties of selected links (i.e. links that have already been clicked), hovering effects, etc.
- Another useful pseudo-class selector is first-child. It's used to apply styling to only the elements that are the first children of their parents
- Well done! You can actually select any child of an element after the first child with the pseudo-class selector nth-child; you just add the child's number in parentheses after the pseudo-class selector. 
```
p:nth-child(2) {
    color: red;
}
```

- Divs an be displayed as block, inline-block, inline, none.
- The margin is the space around the element. The larger the margin, the more space between our element and the elements around it. 
- The border is the edge of the element.
- The padding is the spacing between the content and the border.
- Setting a `margin` to `auto` centers the page horizontally.
- Can specify `margin`/`padding` like in latex `margin: tm rm bm lm` or individually `margin-top:`
- can speciy `float` to tell webpage where to put the element.
- Use `clear` to make sure an element clears other elements 
- `position: absolute;` tells an element to move wrt to it's nearest parent with absolute positioning.
- `position: relative;` tells it's to move wrt to where it would have been by default.
- `position: fixed;` anchors an element to the browser window.
- You can think of the z-index as a measure of importance: the higher an element's z-index, the higher it will be "stacked" on the page. 

- Bootstrap.css partitions a web page into 12 columns. __This is what Shiny uses!__

## Javascript

- To tell HTML to load my Javascript code, MyCommonFunctions.js,:
```
<script type=”text/javascript” src=”MyCommonFunctions.js”></script>
```
- The HTML page is referred to as `document` in Javascript. I'm guessing this means it's a object of class document.
- A web page is parsed from top to bottom, this includes the Javascript! (this is very nice)
- Variables must be declared before they can be used or before assignment occurs.
```
var example_variable;
example_variable = 100;
```
- Assignment may be initialized at the same time as they are declared.
- `myVar++;` and `myVar--;` increment by 1 and decrement by 1. Can be placed before as well.
- Can also increment by a certain value, `myVar += 6; Can do this with `-` and `*` as well.

- to get user input: `prompt();`
- to write to the HTML page: `document.write()`
- to have a pop-dialog (annoying): `alert();`
- For logical operations: AND (`&&`), OR (`||`), and NOT (`!(degCent < 100)`).
- Enclose a value in `Number()` to force the value of an object to be a number.

