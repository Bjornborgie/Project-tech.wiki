



``window.addEventListener("mousemove", function (e) {``
    ``var x = (e.pageX);``
    ``var y = (e.pageY);``
    ``var element = document.getElementsByClassName("trail");``
    ``//    console.log(element.length);``
    ``for (var i = 0; i < element.length; i++) {``
        ``var changeStyle = function setTimeout() {``
        ``element[i].style.left = (event.x+i+5) + "px";``
        ``element[i].style.top = (event.y+i+15) + "px";``
        ``}``

        ``changeStyle(1000);``


    ``}``


``});``




