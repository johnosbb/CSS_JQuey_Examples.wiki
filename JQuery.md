[Main Page](https://github.com/johnosbb/CSSExamples/wiki)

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
Detecting changes and reporting using the 'THis' Keyword.

```js
$(".device").on("change", function () {
  console.log($(this).val() + "You changed this area");

});
```

# Focus Events
We can use a name as a selector in JQuery, the focus method detects entry into an element, the blur event detects exit from that area

``` html
    <input type="text" name="mytextbox" class="text-input" value="This is the default value">
```
```js
        $("[name='mytextbox']").on("focus", function () {
          console.log("You focused on this area");
        })


       $("[name='mytextbox']").on("blur", function () {
          console.log("You blured away from this area");
        })
```

# Preventing Default Behaviour
We can prevent the default behaviour of any event emitting element by using: preventDefault()
```js
        $("button").on("click", function (event) {
            event.preventDefaul()
            console.log("Button will not work");
        })
```

# Hiding and Revealing Elements
``` html
    <input type="text" name="mytextbox" class="text-input" value="This is the default value">
```
```js
        $("[name='mytextbox']").hide();
       


       $("[name='mytextbox']").show();
```
# Adding, Removing, and Toggling Classes
Note for the examples below to work the order of the definition of the style is important. So we define blue after box1 and box2.

```html

      .box1 {
        width: 100px;
        height: 100px;
        background-color: black;
      }

      .box2 {
        width: 100px;
        height: 100px;
        background-color: black;
      }

      .blue {
        width: 200px;
        height: 200px;
        background-color: blue;
      }
```

```js
        $(".make-style-blue").on("click", function () {
          console.log("Style Button for blue  was clicked");
          $("#box_2").addClass("blue");
        });

        $(".toggle-style-blue").on("click", function () {
          console.log("Style Button for blue was toggled");
          $("#box_2").toggleClass("blue");
        });
```


# Animations
## Fading in and out
```html
  <body>
    <button class="button-animation1" id="change-animation" 1>
      Try Animation Fade Out
    </button>
    <button class="button-animation2" id="change-animation2">
      Try Animation Fade In
    </button>
    <button class="button-animation3" id="change-animation3">
      Try Animation Fade Toggle
    </button>
    <div class="box" id="box_animation"></div>
```
```js
    <script src="https://cdn.jsdelivr.net/npm/jquery@3.5.1/dist/jquery.min.js"></script>
    <script>
      $(document).ready(function () {
        // jQuery in here
        let delay = 5000;
        console.log("JQuery has loaded");
        const $box = $(".box");
        const $button1 = $(".button-animation1");
        const $button2 = $(".button-animation2");
        const $button3 = $(".button-animation3");
        console.log($box);
        $button1.on("click", function () {
          console.log("Clicked: Fade out");
          $box.fadeOut(delay);
        });
        $button2.on("click", function () {
          console.log("Clicked: Fade In");
          $box.fadeIn(delay);
        });

        $button3.on("click", function () {
          console.log("Clicked: Fade In");
          $box.fadeToggle(delay);
        });
      });
    </script>
```


## slide up and down
```html
    <style>
      .box {
        width: 100px;
        height: 100px;
        background-color: black;
      }
    </style>
  </head>
  <body>
    <button class="button-slide1" id="change-slide" 1>
      Try Slide Slide Up
    </button>
    <button class="button-slide2" id="change-slide2">
      Try Slide Slide Down
    </button>
    <button class="button-slide3" id="change-slide3">
      Try Slide Slide Toggle
    </button>
    <div class="box" id="box_Slide"></div>


```

```js
    <script src="https://cdn.jsdelivr.net/npm/jquery@3.5.1/dist/jquery.min.js"></script>
    <script>
      $(document).ready(function () {
        // jQuery in here
        let delay = 1000;
        console.log("JQuery has loaded");
        const $box = $(".box");
        const $button1 = $(".button-slide1");
        const $button2 = $(".button-slide2");
        const $button3 = $(".button-slide3");
        console.log($box);
        $button1.on("click", function () {
          console.log("Clicked: Slide out");
          $box.slideUp(delay);
        });
        $button2.on("click", function () {
          console.log("Clicked: Slide Down");
          $box.slideDown(delay);
        });

        $button3.on("click", function () {
          console.log("Clicked: Slide Toggle");
          $box.slideToggle(delay);
        });
      });

```
### Animation Callbacks
These animations can also take a callback function;
```js
          $box.slideToggle(delay, function () {
            console.log("Slide is complete");
          });
```

### Each Operator
```html
    <div class="flex-container-window">
      <div class="flex-container-header"></div>
      <div class="flex-container-body">
        <div class="flex-container-navigation"></div>
        <div class="flex-container-main"></div>
      </div>
    </div>
```
```js
    <script>
      $(document).ready(function () {
        // jQuery in here
        $("div").each(function (index, element) {
          console.log("element " + element + " " + index);

          $(element).css("background-color", "red");
        });
      });
    </script>
```
```js
$(".flex-container-toolstrip-item").each(function (index) {
  $(this).on("click", function () {
    // For the boolean value
    selectOption($(this));
  });
});
```


### Changing Attributes
```html
    <img class="chewy" src="chewy.jpg" width="500" height="600" />
    <button class="button-change_attribute" id="change-attribute">
      Change Image Attribute
    </button>
```


```js
       const $button4 = $(".button-change_attribute");
        $button4.on("click", function () {
          console.log("Clicked: Change attribute");
          $("img").attr("width", "800");
```



# Change the Contents of a Div Element
```js
  console.log($("#rx_devices").text()); //get the current value
  $("#rx_devices").append("<p>Hello</p>); //change (append a new value)
```
```js
$(document).ready(function(){
    $("button").click(function(){
        $("#pageTitle").html("<h1>Hello, World!</h1>");
    });
});
</script>
```

# Difference between DOM object and JQuery Object
For Reference: [See this video](https://www.youtube.com/watch?v=i3h0e5t-xcc&list=PL3C_1qgacm_ru2DSraD0HHjvQg8D9V_9U&index=6)
## JQuery Object
A jQuery object is a Javascript object, which may or may not have anything to do with the DOM (usually it does). A jQuery object is a convenience wrapper around a DOM element in Javascript which is a method to manipulate the DOM which is a representation of the page which was created from an HTML file.
## Dom Object
The DOM represents the internal structure a browser has of an HTML document. Javascript (or other methods) can be used to manipulate that DOM, which in turn changes the visual render of the page. A DOM node and a DOM element are just two names for the same thing. A DOM element represents a visual or functional element on the page that was created from the original HTML document.
## Getting the DOM object from the JQuery Object
.get(n) returns the nth DOM element in a jQuery wrapper object
```js
$('input').get(0) // gives you the first <input> element in the DOM as if you called document.getElementById()
```
We can also use the syntax
```js
let $input = $('input');
let name = input[0].name //  retrieves the name of the Dom Object pointed wrapped by $input.
```
We can also convert a Dom object into a JQuery object by wrapping it in ${}, for example.
```js
let jqueryObject = $(input[0]); 
let anotherJQueryObject = $(document.getElementById("a"));
```
We can reference DOM methods with the get operator
```js
let conentsOfDOMObject  = $('input').get(0).innerHTML;
```
We can check if JQuery has matched any of our selectors by using the length property, for example
```js
if($('input').length == 1)
{
     let name = input[0].name;
}
```