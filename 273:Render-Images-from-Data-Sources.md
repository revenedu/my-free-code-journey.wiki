从上节课获得的JSON数组中，每个对象都包含了一个以imageLink为键(key)，以猫的图片的url为值(value)的键值对。

当我们在遍历这些对象时，我们用imageLink的属性来显示img元素的图片。

代码如下：

`html += "<img src = '" + val.imageLink + "'>";`
`<script>`
  `$(document).ready(function() {`

    `$("#getMessage").on("click", function() {`
      `$.getJSON("/json/cats.json", function(json) {`

        `var html = "";`

        `json.forEach(function(val) {`

          `html += "<div class = 'cat'>";`

          `// Only change code below this line.`
          `html += "<img  src='"+ val.imageLink +"'>";`
          
          
          `// Only change code above this line.`

          `html += "</div>";`

        `});`

        `$(".message").html(html);`

      `});`
    `});`
  `});`
`</script>`
