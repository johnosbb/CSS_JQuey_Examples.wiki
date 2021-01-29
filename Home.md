# CSS Examples

## Select item by Type

Affects all h1
'''html
```        h1```
        ```{```
            ```text-decoration: underline;```
        ```}```

```<body>```
    ```<h1 style="font-size: 10px;"  > First H1  </h1>```
```</body>```
```</html>```
'''

## Select item by Class

Affects all elements with a class of blue, we can also have more that one class in an element

`        .blue`
        `{`
            `text-decoration: underline;`
        `}`

`<body>`
    `<h1 class="blue" style="font-size: 10px;"  > First H1  </h1>`
    `<h1 class="yellowstuff farright> Second H1 </h1>`
`</body>`
`</html>`


## Select item by ID

`        #first-header`
        `{`
            `text-decoration: underline;`
        `}`

`<body>`
    `<h1 style="font-size: 10px;" id="first-header" > First H1  </h1>`
`</body>`
`</html>`


## By element type and ID

`        h1#myheader`
        `{`
            `text-align: right;`

        `}`

`<body>`
    `<h1 style="color: red;" id="myheader">  Second H1 </h1>`
`</body>`
`</html>`

## Element States
Some elements have states like the link for example, we access these with ':'

`        a:hover {`
            `color: rgba(255, 0, 106, 0.5);`
        `}`

`<a href="www.google.ie">This is google</a>` 

## Selecting Nested Elements

`        p strong i {`
          `color: green;  `
        `}`

`    <p class="yellowstuff">Lorem, ipsum dolor sit amet consectetur adipisicing elit.`
         `Quibusdam magni repudiandae libero minima voluptatem at accusamus perferendis labore, `
         `facilis tenetur molestias cupiditate delectus dolore voluptatibus totam, non soluta suscipit enim.`
         `<i>This is italics</i>`
         `<strong>This is <i>green</i> string that is strong</strong>`
         `This is a paragraph</p>`

## Grouping Selectors

We can group selectors as follows

`        h3,div {`
            `color: rgba(255,255,30,0.5)`
        `}`
Selects all h3s and divs and applies the color.

##Div Elements
By default, DIV elements are block elements. This places one underneath another and they will occupy all of the available space.

We can modify this by using the inline modifier

`        div {`
            `display: inline;`
            `border: 1px solid  rgba(255, 0, 106, 0.5)`
        `}`

This places them adjacent to one another, but space is restricted to border the enclosed text.


## Box Styling
### With Shadow
The shadow creates either an inner or outter shadow. X offset, Y offset, amount to blur color

`        #box {`
            `width: 200px;`
            `height: 200px;`
            `background-image: url("./chewy.jpg");`
            `background-position: center center;`
            `background-size: cover;`
            `border: 2px solid black;`
            `border-radius: 0 50% 0 50%;`
            `box-shadow: 2px 2px 5px inset  rgb(32, 29, 29);`

        `}`

`<body>`
    `<div id="box"></div>`

### Centered

`        #simplecenteredbox {`
            `width: 200px;`
            `height: 200px;`
            `border: 2px solid black;`
            `padding: 10px 10px 10px 10px;`
            `margin: auto;`
            `display: block;`

        `}`

### Opaque Overlays

There are two approaches, the first, make the entire box opaque, the second, make the background colour opaque

`        #opaguebox {`
            `width: 200px;`
            `height: 200px;`
            `background-color: rgba(0,20, 255, 0.5);           `
            `border: 2px solid black;`
            `padding: 10px 10px 10px 10px;`
            `margin: auto;`
            `display: block;`
            `/* opacity: 0.5; */`
        `}`

# JQuery Example

## Loading JQuery from CDN

`    <script src="https://cdn.jsdelivr.net/npm/jquery@3.5.1/dist/jquery.min.js"></script>`
    `<script>`
      `$(document).ready(function () {`
        `// jQuery in here`
        `console.log("JQuery has loaded");`
    
    `</script>`

## Select by element type and changing text
```html
`    <h1 class="aheader" id="header_2">Header 2 default</h1>`

    `<p>Lorem ipsum dolor sit amet consectetur adipisicing elit. Fugit itaque, nulla hic cum a magni nostrum voluptates asperiores maiores, recusandae vero quasi dolorum architecto voluptatem dolorem, beatae labore omnis facere.`
    `</p>`
```
    `$("h1").text("This is the new text")`

