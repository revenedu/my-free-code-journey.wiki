### 金克斯的迫击炮！

### 实现一个摧毁(destroyer)函数，第一个参数是待摧毁的数组，其余的参数是待摧毁的值。

### 当你完成不了挑战的时候，记得开大招'Read-Search-Ask'。

### 这是一些对你有帮助的资源:
**Arguments object**
**Array.filter()**
`   ` function filterCallback(arr){``
  ``    var args = [];``
  ``    for(var i=0;i<arguments.length;i++){``
    ``   args[i]= arguments[i];``
    ``    return args;``
  ``     }``
  ``     }``
  `return arr.filter(filtered);`

  `var excludedItems = Array.prototype.slice.call(arguments, 1);`//与下面的函数等价，先用小学生的方式把思路提纲写出来，在动用函数代替 由简单到高级
  `for(var i in arguments) {`
    `if(i > 0) {`
      `excludedItems.push(arguments[i]);`
    `}`
  `}`//找出参数
  `var newArr = [];`
  `for(var j in arr) {`
    `var item = arr[j];`
    `if(excludedItems.indexOf(item) === -1) {`
      `newArr.push(item);`
    `}`
  `}`//通过索引目标参数实现过滤
  `return arr.filter(function(item) {`
    `return excludedItems.indexOf(item) === -1 ? true : false;`
  `});`