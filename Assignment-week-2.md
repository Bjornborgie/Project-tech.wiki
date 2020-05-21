`<!DOCTYPE html>`
`<html lang="en">`
`<head>`
    `<meta charset="UTF-8">`
    `<title>Document</title>`
`<style>`
   `.trail { /* className for the trail elements */`
    `position: absolute;`
    `height: 6px; width: 6px;`
    `border-radius: 3px;`
    `background: teal;`
  `}`
  `body {`
    `height: 300px;`
  `}`
   `<style/>`
    
`</head>`
`<body>`
`<div class="trail"></div>`
`<div class="trail"></div>`
`<div class="trail"></div>`
`<div class="trail"></div>`
`<div class="trail"></div>`

`</body>`
`</html>`





`<script>`
`/*jslint browser: true, devel: true, eqeq: true, plusplus: true, sloppy: true, vars: true, white: true*/`


`window.addEventListener("mousemove", function (e) {`
    `var x = (e.pageX);`
    `var y = (e.pageY);`
    `var element = document.getElementsByClassName("trail");`
    `//    console.log(element.length);`
    `for (var i = 0; i < element.length; i++) {`
        `var changeStyle = function setTimeout() {`
        `element[i].style.left = (event.x+i+5) + "px";`
        `element[i].style.top = (event.y+i+15) + "px";`
        `}`

        `changeStyle(1000);`


    `}`


`});`

`</script>`





