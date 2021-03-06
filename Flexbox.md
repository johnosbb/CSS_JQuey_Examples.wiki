[FlexBox Content Alignment](https://www.smashingmagazine.com/2018/08/flexbox-alignment/)

```html

<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Document</title>

    <style>
      .flex-container-vertical {
        display: flex;
        height: 300px;
        background-color: DodgerBlue;
        border: solid 1px rgb(231, 10, 10);
        flex-direction: column; /* determines direction of layout, columns stacks vertically, column-reverse; inverts the stacking order */
        align-items: center; /* aligns withrespect to the vertical reference ,stretch and baseline are other options*/
      }

      .flex-container-horizontal {
        display: flex;
        height: 300px;
        border: solid 1px rgb(20, 20, 20);
        background-color: rgb(88, 185, 49);
        flex-direction: row; /* places children horizontally */
        justify-content: center; /* flex-start is the default, flex-end, space-around, space-between are other options*/
        align-items: flex-start;
        align-content: space-between; /* this property is used to property is used to align the flex lines */
      }

      .flex-container-default {
        display: flex;
        height: 300px;
        border: solid 1px rgb(20, 20, 20);
        background-color: rgb(88, 185, 49);
        flex-direction: row; /* places children horizontally */
      }

      .flex-container-perfect-centre {
        display: flex;
        height: 100px;
        justify-content: center; /* both justify-content and align-items must be set for perfect centrering of an object */
        align-items: center;
        background-color: rgb(162, 49, 185);
      }

      .flex-container-horizontal-wrap {
        display: flex;
        flex-wrap: wrap; /* indicates the behaviour at the end of a line, 
         we can also reverse or use nowrap*/
        /* The flex-flow property is a shorthand property for setting both 
           the flex-direction and flex-wrap properties. */
        background-color: rgb(49, 185, 155);
        flex-direction: row; /* places children horizontally */
      }

      .number-div {
        background-color: #f1f1f1;
        margin: 10px;
        padding: 20px;
        height: 50px;
        width: 100px;
        font-size: 30px;
      }

      .number-div-wide {
        background-color: #f1f1f1;
        margin: 10px;
        padding: 20px;
        height: 50px;
        width: 100px;
        font-size: 30px;
      }

      .flex-container-responsive {
        display: flex;
        flex-direction: row;
        background-color: #8f8213;
      }

      /* Responsive layout - makes a one column layout instead of a two-column layout */
      @media (max-width: 800px) {
        .flex-container-responsive {
          flex-direction: column;
        }
      }
    </style>
  </head>
  <body>
    <div class="flex-container-vertical">
      <div class="number-div">1</div>
      <div class="number-div">2</div>
      <div class="number-div">3</div>
    </div>

    <div class="flex-container-horizontal">
      <div class="number-div">1</div>
      <div class="number-div">2</div>
      <div class="number-div">3</div>
    </div>

    <div class="flex-container-perfect-centre">
      <div class="number-div">Center</div>
    </div>

    <div class="flex-container-horizontal-wrap">
      <div class="number-div-wide">1</div>
      <div class="number-div-wide">2</div>
      <div class="number-div-wide">3</div>
      <div class="number-div-wide">4</div>
      <div class="number-div-wide">5</div>
      <div class="number-div-wide">6</div>
      <div class="number-div-wide">7</div>
      <div class="number-div-wide">8</div>
      <div class="number-div-wide">9</div>
      <div class="number-div-wide">10</div>
      <div class="number-div-wide">11</div>
      <div class="number-div-wide">12</div>
      <div class="number-div-wide">13</div>
      <div class="number-div-wide">14</div>
    </div>

    <!-- Children in a flex container can have order  -->
    <!-- The can use the grow (or shrink) property to specify a relative scale for a number of properties  -->
    <!-- Individial items can specify their own alignment over-riding the container item -->
    <div class="flex-container-default">
      <div style="order: 3; flex-grow: 8" class="number-div">1</div>
      <div
        style="order: 1; flex-grow: 1; align-self: center"
        class="number-div"
      >
        2
      </div>
      <div style="order: 2; flex-grow: 1" class="number-div">3</div>
    </div>

    <div class="flex-container-responsive">
      <div class="number-div">1</div>
      <div class="number-div">2</div>
      <div class="number-div">3</div>
    </div>

    <script src="https://cdn.jsdelivr.net/npm/jquery@3.5.1/dist/jquery.min.js"></script>
    <script>
      $(document).ready(function () {
        // jQuery in here
        let delay = 1000;
        console.log("JQuery has loaded");
      });
    </script>
  </body>
</html>
```