
我身在何处？

先给数组排序，然后找到指定的值在数组的位置，最后返回位置对应的索引。

举例：where([1,2,3,4], 1.5) 应该返回 1。因为1.5插入到数组[1,2,3,4]后变成[1,1.5,2,3,4]，而1.5对应的索引值就是1。

同理，where([20,3,5], 19) 应该返回 2。因为数组会先排序为 [3,5,20]，19插入到数组[3,5,20]后变成[3,5,19,20]，而19对应的索引值就是2。

当你完成不了挑战的时候，记得开大招'Read-Search-Ask'。

这是一些对你有帮助的资源:

Array.sort()

这是对的代码：
function where(arr, num) {
  // Find my place in this sorted array.
  arr.push(num);
  arr.sort(function(a,b){
    return a-b;
  });
 return arr.indexOf(num);
  
}

where([40, 60], 50);
这是错的代码
function where(arr, num) {
  // Find my place in this sorted array.
  var newArr= arr.push(num);
  console.log(newArr);// 输出结果为3；arr.push()函数整体返回值是push之后数组的长度，
  console.log(arr);//输出结果为[40, 60, 50] arr已经发生改变 不需要另外的变量来承载；
  newArr.sort(function(a,b){
    return a-b;
  });
 return newArr.indexOf(num);
  
}

where([40, 60], 50);
