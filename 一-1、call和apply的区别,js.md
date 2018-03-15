# apply
apply()方法接受两个参数，一个是在其中运行函数的作用域，另一个是参数数组。其中，第二个参数可以是Array的实例，也可以是arguments对象。
例如：
```js
function sum(num1,num2){
  return num1 + num2;
}
function callSum(num1, num2){
  return sum.apply(this, arguments);
}
function callSum2(num1, num2){
  return sum.apply(this, [num1, num2])
}

console.log(callSum(10,10));//20
console.log(callSum2(10,10));//20
```

# call
call()方法与apply()方法的作用相同，它们的区别仅在于接收参数的方式不同。对于call()来说，第一个参数是this值，其余参数都是直接传递给函数。换句话说，call()方法传递给函数的参数必须逐个列举出来。
例如：
```js
function sum(num1, num2){
  return num1 + num2;
}
function callSum(num1, num2){
  return sum.call(this, num1, num2);
}

console.log(callSum(10, 10));//20
```