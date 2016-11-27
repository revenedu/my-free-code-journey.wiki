通过点击事件来更改文本。

当我们点击按钮时，我们可以更新HTML页面

任务：点击"Get Message"按钮，将class为message 的元素的文本改为：“Here is the message”。

为此在我们的点击事件中加入如下代码：

`$(".message").html("Here is the message");`
`<script>`
  `$(document).ready(function() {`
    `$("#getMessage").on("click", function(){`
      `// Only change code below this line.`
      `$(".message").html("Here is the message");`
      `// Only change code above this line.`
    `});`
  `});`
`</script>`