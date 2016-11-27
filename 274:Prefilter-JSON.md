如果我们不想把所有从JSON API中得到的图片都展现出来，我们可以在遍历之前做一次过滤。

我们把其中 "id" 键的值为1的图片过滤掉。

代码如下:

`json = json.filter(function(val) {`
  `return (val.id !== 1);`
`});`
`<script>`
  `$(document).ready(function() {`

    `$("#getMessage").on("click", function() {`
      `$.getJSON("/json/cats.json", function(json) {`

        `var html = "";`

        `// Only change code below this line.`
        `json= json.filter(function(val){`//[ECMAScript 修改对象](http://www.w3school.com.cn/js/pro_js_object_modifying.asp)json.filter不是json对象原有的功能，而是通过ES6prototype属性添加上去的方法
          `return (val.id!==1);`
        `});`
        
        `// Only change code above this line.`

        `json.forEach(function(val) {`

          `html += "<div class = 'cat'>"`

          `html += "<img src = '" + val.imageLink + "'>"`

          `html += "</div>"`

        `});`

        `$(".message").html(html);`

      `});`
    `});`
  `});`
`</script>`
