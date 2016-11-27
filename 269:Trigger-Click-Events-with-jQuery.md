通过jQuery来绑定点击事件。

首先，我们来看一下函数 $(document).ready() 干了些什么。

这个函数中的代码只会在我们的页面加载时候运行一次，确保执行js之前页面所有的dom已经准备就绪。

任务：给"Get Message"按钮绑定一个点击事件。

我们先在$(document).ready()函数中增加一个click事件。代码如下：$(document).ready() function by adding this code:

`$("#getMessage").on("click", function(){`

`});`

`<script>`
  `$(document).ready(function() {`
    `// Only change code below this line.`
    `$("#getMessage").on("click", function(){`
      
    `});`
    `// Only change code above this line.`
  `});`
`</script>`