
***
Welcome to the my-free-code-journey wiki!
# # 真假美猴王！

## 删除数组中的所有假值。

在JavaScript中，假值有false、null、0、""、undefined 和 NaN。

当你完成不了挑战的时候，记得开大招'Read-Search-Ask'。

这是一些对你有帮助的资源:

***

[Boolean Objects](https://developer.mozilla.org/zh-CN/docs/Web/JavaScript/Reference/Global_Objects/Boolean)

[Array.filter()](https://developer.mozilla.org/zh-CN/docs/Web/JavaScript/Reference/Global_Objects/Array/filter)

the code below is the result of reference from Rafase282,the version of mine is deleted ,the error is"arr.fliter "is not defined or is not a function ,i did not remember clearly. maybe i should learn how to use expresson instead of using var "arr=();"
***
 



``function bouncer(arr) {``
``function filtered(element){``
  ``return Boolean(element);``
``}``
  ``return arr.filter(filtered);``
``}``
``bouncer([7, "ate", "", false, 9]);``

***


我刚开始试图用Boolean(arr[i]) 和for循环来创造一个新的数组。新数组包含原数组转换为布尔值之后的结果。再将新数组应用filter方法，结果一直报错newarr.filter newarr is not defined.或许我对于函数之间值的传递理解不够。
***
