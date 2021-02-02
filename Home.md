[[CSS]]
# CSS Examples

## Select item by Type

Affects all h1

```html
        h1
        {
            text-decoration: underline;
        }

<body>
    <h1 style="font-size: 10px;"  > First H1  </h1>
</body>
</html>
```

## Select item by Class

Affects all elements with a class of blue, we can also have more that one class in an element

```css
        .blue
        {
            text-decoration: underline;
        }

<body>
    <h1 class="blue" style="font-size: 10px;"  > First H1  </h1>
    <h1 class="yellowstuff farright> Second H1 </h1>
</body>
</html>
```

## Select item by ID

```css
#first-header {
  text-decoration: underline;
}
```

```html
<body>
    <h1 style="font-size: 10px;" id="first-header" > First H1  </h1>
</body>
</html>
```

## By element type and ID

```css
h1#myheader {
  text-align: right;
}
```

```html
<body>
    <h1 style="color: red;" id="myheader">  Second H1 </h1>
</body>
</html>
```

## Element States

Some elements have states like the link for example, we access these with ':'

```css
a:hover {
  color: rgba(255, 0, 106, 0.5);
}
```

```html
<a href="www.google.ie">This is google</a>
```

## Selecting Nested Elements

```css
p strong i {
  color: green;
}
```

```html
<p class="yellowstuff">
  Lorem, ipsum dolor sit amet consectetur adipisicing elit. Quibusdam magni
  repudiandae libero minima voluptatem at accusamus perferendis labore, facilis
  tenetur molestias cupiditate delectus dolore voluptatibus totam, non soluta
  suscipit enim.
  <i>This is italics</i>
  <strong>This is <i>green</i> string that is strong</strong>
  This is a paragraph
</p>
```

## Grouping Selectors

We can group selectors as follows

```css
h3,
div {
  color: rgba(255, 255, 30, 0.5);
}
```

### Selects all h3s and divs and applies the color.

## Div Elements

By default, DIV elements are block elements. This places one underneath another and they will occupy all of the available space. We can modify this by using the inline modifier

```css
div {
  display: inline;
  border: 1px solid rgba(255, 0, 106, 0.5);
}
```

This places them adjacent to one another, but space is restricted to border the enclosed text.

## Box Styling

### With Shadow

The shadow creates either an inner or outter shadow. X offset, Y offset, amount to blur color

```css
#box {
  width: 200px;
  height: 200px;
  background-image: url("./chewy.jpg");
  background-position: center center;
  background-size: cover;
  border: 2px solid black;
  border-radius: 0 50% 0 50%;
  box-shadow: 2px 2px 5px inset rgb(32, 29, 29);
}
```

```html
<body>
  <div id="box"></div>
</body>
```

### Centered

```css
#simplecenteredbox {
  width: 200px;
  height: 200px;
  border: 2px solid black;
  padding: 10px 10px 10px 10px;
  margin: auto;
  display: block;
}
```

### Opaque Overlays

There are two approaches, the first, make the entire box opaque, the second, make the background colour opaque

```css
#opaguebox {
  width: 200px;
  height: 200px;
  background-color: rgba(0, 20, 255, 0.5);
  border: 2px solid black;
  padding: 10px 10px 10px 10px;
  margin: auto;
  display: block;
  /* opacity: 0.5; */
}
```

# JQuery Example

## Loading JQuery from CDN

```js

<script src="https://cdn.jsdelivr.net/npm/jquery@3.5.1/dist/jquery.min.js"></script>
<script>
$(document).ready(function () {
        // jQuery in here
        console.log("JQuery has loaded");
    
</script>
```
## Select by element type and changing text

```html
<h1 class="aheader" id="header_2">Header 2 default</h1>

<p>
  Lorem ipsum dolor sit amet consectetur adipisicing elit. Fugit itaque, nulla
  hic cum a magni nostrum voluptates asperiores maiores, recusandae vero quasi
  dolorum architecto voluptatem dolorem, beatae labore omnis facere.
</p>
```


```js
$("h1").text("This is the new text");
```
We can also change the actual html
```js
$("h1").html(<b>This text is bold</b>)
```


we can select by class by using the class . notation, for example

```js
$(.classname).text("New text value")
```
And by ID also using the # notation

```js
$("#myid").text("This is new text")
```

## Getting and setting an input element


```html
 <input type="text" value="This is the default value">
```
```js
        $("h1").text("This is the new text")
        const value = $("input").val();
        console.log(value);
        $("input").val("This is the new text");
```
## Appending to an element
```html
    <p class="short_paragraph">Lorem ipsum dolor sit amet consectetur adipisicing elit. Fugit itaque, nulla hic cum a magni nostrum voluptates asperiores maiores, recusandae vero quasi dolorum architecto voluptatem dolorem, beatae labore omnis facere.
    </p>
```
```js
        $(".short_paragraph").append("Adding some text at the end");
```
## Chaining
We can chain JQuery methods

```js
        $(".short_paragraph")
         .append(" adding some text at the end");
         .prepend("Adding some text at the start ");
```
## Inserting Before and After

We can use the before and after constructs to insert elemements at specific points.
```js
        $("#header_2").before("<h1>New header before this one</h1>");
        $("#header_2").after("<h1>New header after this one</h1>");
```

## Removing elements

We can remove elements with the remove method. for example

```js
     $("div p.middle-paragraph").remove
```
Select all paragraphs with the class middle-paragraph which are inside a div and delete them.

We can also empty a parent of all child elements and replace then with something else:

```js
     $("div#myparent").empty().html("<h3>Hello header 3 </h3>");
```

```html
    <div class="parent" id="myparent">
    <p class="short_paragraph">Lorem ipsum dolor sit amet <b>consectetur</b> adipisicing elit. Fugit itaque, nulla hic cum a magni nostrum voluptates asperiores maiores, recusandae vero quasi dolorum architecto voluptatem dolorem, beatae labore omnis facere.

    </p>
```

## Event Listeners
We can use JQuery to assign event listeners to certain items: There are a number of different ways:

```html
      <button class="button-class">Mybutton</button>
```

```js
        $("button").click(function () {
            console.log("Button was clicked");
        })

        $("button").on("click", function () {
            console.log("Button was clicked");
        })

        $(document).on("click","button.button-class",function () {
            console.log("Button was clicked");
        })
```

# The This Keyword
The this keyword can refer to the containing JQuery selector
```html
  <input type="text" class="text-input" value="This is the default value">
```
```js
        console.log($(".text-input"));
        $(".text-input").on("keyup", function() {
            console.log("old test: " + $(this).val())
            $(this).val("Changed by this Keyword")

        })
```
