让上帝的归上帝，凯撒的归凯撒。

下面我们来介绍风靡全球的凯撒密码Caesar cipher，又叫移位密码。

移位密码也就是密码中的字母会按照指定的数量来做移位。

一个常见的案例就是ROT13密码，字母会移位13个位置。由'A' ↔ 'N', 'B' ↔ 'O'，以此类推。

写一个ROT13函数，实现输入加密字符串，输出解密字符串。

所有的字母都是大写，不要转化任何非字母形式的字符(例如：空格，标点符号)，遇到这些特殊字符，跳过它们。

当你完成不了挑战的时候，记得开大招'Read-Search-Ask'。

这是一些对你有帮助的资源:

[String.charCodeAt()](https://developer.mozilla.org/zh-CN/docs/Web/JavaScript/Reference/Global_Objects/String/charCodeAt)
[String.fromCharCode()](https://developer.mozilla.org/zh-CN/docs/Web/JavaScript/Reference/Global_Objects/String/fromCharCode)

`function rot13(str) { `
  `//String.fromCharCode() 静态方法根据指定的 Unicode 编码中的序号值来返回一个字符串。该方法返回一个字符串，而不是一个 String 对象。`
 `var newStr=""; //定义新的string或者arr要定义为空数组或者空字符串，或者直接赋值。`
  `for (var i= 0 ;i<str.length; i++){`
    `if (str.charAt(i).match(/\w/g)){`
      `if (str.charCodeAt(i)+13<=90){(之前错误的代码用的是“i+13<=90” i 在这里是index而不是i对应的字母的编码！)`
        `newStr += String.fromCharCode(str.charCodeAt(i)+13);`
         `//console.log(newStr);`
      `}else if(str.charCodeAt(i)+13>90){`
        `newStr += String.fromCharCode(str.charCodeAt(i)-13);`
        `//console.log(newStr);`
      `}`
    `} else {`
      `newStr += str.charAt(i);//（这里之前的代码用的是str.chatAt（i）.match(/\W/g）匹配非单词字符，这样做匹配出来的结果是一个由非单词字符组成的数组比如[" "];`
      `//console.log(newStr);`
    `}`
   `}`
  `return newStr;`
`}`
`rot13("ABCD EFGH ZWYQ");`