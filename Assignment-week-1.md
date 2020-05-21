`<h1>Heading with a <span>span</span> element.</h1>`
`<p>A paragraph with <span>one</span>, <span>two</span>`
  `spans.</p>`

`<script>`
  `function byTagName(node, tagName) {`
    `let arr = []`
    `tagName = tagName.toUpperCase()`
    
    `function findStuff(node){`
        `for(let i = 0; i < node.childNodes.length; i++) {`
          `let el = node.childNodes[i]`
          
          `let compareType = el.nodeType == document.ELEMENT_NODE`
          `let compareName = el.nodeName == tagName`
          
          `if(compareType) { `
            `if(compareName)`
               `arr.push(el)`
              `findStuff(el)`
          `}`
        `}`
    `}`
  
    `findStuff(node);`

    `return arr`

  `}`

  `console.log(byTagName(document.body, "h1").length);`
  `// → 1`
  `console.log(byTagName(document.body, "span").length);`
  `// → 3`
  `let para = document.querySelector("p");`
  `console.log(byTagName(para, "span").length);`
  `// → 2`
`</script>`