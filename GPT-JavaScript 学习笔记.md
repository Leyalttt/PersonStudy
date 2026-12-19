GPT-Ja

[TOC]

# vaScript 学习笔记

## 第一章：递归与树形数据处理

#### 1.树形数据的深度优先遍历

**1. 基本概念**

树形数据是指数据之间存在层级关系的数据结构。

例如：

- 水果是父节点。
- 苹果、香蕉是水果的子节点。
- 蔬菜是父节点。
- 白菜、萝卜是蔬菜的子节点。

深度优先遍历（DFS）就是：从一个节点开始，优先进入它的子节点，直到没有更深层的子节点，再返回上一层继续遍历。

**2.执行原理**

```js
  const data = [
    {
      name: "水果",
      children: [
        {
          name: "苹果"
        },
        {
          name: "香蕉"
        }
      ]
    },
    {
      name: "蔬菜",
      children: [
        {
          name: "白菜"
        },
        {
          name: "萝卜"
        }
      ]
    }
  ];


  function printData(arr) {
    arr.forEach(item => {
      console.log(item.name);

      if (item.children) {
        printData(item.children);
      }
    });
  }

  printData(data);
```

执行过程：

1. `printData(data)` 接收最外层数组。
2. `forEach` 依次读取数组中的每个对象。
3. `console.log(item.name)` 输出当前节点名称。
4. 如果当前节点存在 `children`，就再次调用 `printData`。
5. 递归进入子节点，继续重复上面的过程。
6. 子节点遍历完成后，返回上一层，继续处理其他节点。

3. 运行结果

   水果
   苹果
   香蕉
   蔬菜
   白菜
   萝卜

   

#### 2.树形数据节点总数统计——递归返回值与共享对象两种写法

1. 方法一：局部变量 + 递归返回值累加

   变量写在函数内部, 这样每次递归都会重新生成一个count, 最后返回给上一层, 累加到上一层的count中

   ```js
   function getTotal(arr) {
       let count = 0;
   
       arr.forEach(item => {
           count++;
   
           if (item.children && item.children.length > 0) {
               count += getTotal(item.children);
           }
       });
   
       return count;
   }
   ```

**核心原理：**

1. 每次调用 `getTotal()`，都会创建一个独立的局部变量 `count`。
2. 当前层每遇到一个节点，`count++`。
3. 如果存在子节点，就递归调用 `getTotal()`。
4. 子函数统计完成后，通过 `return` 把结果交还给上一层。
5. 上一层使用 `count +=` 接收子节点的统计结果。
6. 最终返回整棵树的节点总数。

**每一层负责统计自己的节点和子树，再把结果返回给上一层。**

2.方法二：共享对象 + 递归修改同一个属性

```js
function getTotal(arr, basket = { count: 0 }) {
    arr.forEach(item => {
        basket.count++;

        if (item.children) {
            getTotal(item.children, basket);
        }
    });

    return basket.count;
}
```

**核心原理：**

1. 第一次调用时，没有传入 `basket`，因此创建一个对象。
2. 遇到一个节点，就执行 `basket.count++`。
3. 递归时，把同一个 `basket` 对象传给下一层。
4. 每一层修改的都是同一个对象里的 `count`。
5. 所有节点遍历完成后，返回 `basket.count`。

可以记住一句话：

**每一层递归共享同一个对象，所有层共同修改同一个 count。**

还涉及以下知识点:

1. 递归函数中的局部变量
2. 每次递归调用都会创建独立的执行环境
3. 递归函数的返回值传递
4. 递归返回值的累加
5. JavaScript 对象的引用
6. 函数参数传递对象引用
7. 递归中共享对象进行数据统计
8. 默认参数的使用

#### 3.树形数据的价格汇总——递归返回值累加

**1. 基本概念**

树形数据的价格汇总，就是遍历整棵树，找到所有商品节点，将每个商品的 `price` 相加，最终得到总价格。

这里需要注意：父节点（水果、蔬菜）没有价格，真正有价格的是子节点（苹果、香蕉、白菜、萝卜）。

涉及到局部变量 + 递归返回值累加

```js
  const data3 = [
    {
        name: "水果",
        children: [
            { name: "苹果", price: 5 },
            { name: "香蕉", price: 3 }
        ]
    },
    {
        name: "蔬菜",
        children: [
            { name: "白菜", price: 2 },
            { name: "萝卜", price: 4 }
        ]
    }
];

// 统计所有商品的价格总和。
function totalPrice(arr) {
  let sum = 0;
  arr.forEach((item)=> {
    sum += item.price || 0;
    if (item.children) {
      sum += totalPrice(item.children)
    }

  })

  return sum;
}


let total3 = totalPrice(data3);
console.log('总价格:', total3);
```

执行过程：

1.创建当前函数的局部变量，用来记录当前这一层的价格总和。

2.如果当前节点有价格，就累加价格；如果没有价格，就加 0。

3.如果当前节点存在子节点，就递归调用函数，统计子节点的价格，并把子节点返回的总和累加到当前 `sum`。

4.返回当前这一层统计出来的总价格。

#### 4.递归查找单个节点

**1. 基本概念**

递归查找就是在树形数据中，从最外层开始逐层查找，直到找到符合条件的节点，或者遍历完整棵树仍然没有找到。

**2.方法一：使用 forEach 查找**

```js
function findItem(arr, name) {
    let result = null;

    arr.forEach((item) => {
        if (result) {
            return;
        }

        if (item.name === name) {
            result = item;
            return;
        }

        if (item.children) {
            let find = findItem(item.children, name);
            if (find) {
                result = find;
            }
        }
    });

    return result;
}
```

涉及的知识点：

- return 结束当前函数
- forEach return 会跳出当前的回调函数，继续执行下一个回调函数 而不是整个函数
- 所以要在外面准备一个变量，找到后手动存进去，最后统一 return

**方法二:使用 for...of 查找**

```js
function findItem(arr, name) {
    for (const item of arr) {
        if (item.name === name) {
            return item;
        }

        if (item.children) {
            let find = findItem(item.children, name);

            if (find) {
                return find;
            }
        }
    }

    return null;
}
```

涉及的知识点：

- `for...of` 遍历数组
- return 结束当前函数
- for...of 里面的 return 会直接退出整个函数，(for...of 本身没有创建一个新的函数，所以 return 作用于外层的 findItem())循环自然也就立刻停了

| 对比                 | forEach                | for...of               |
| -------------------- | ---------------------- | ---------------------- |
| return 的作用        | 结束当前回调           | 结束当前函数           |
| 能否直接停止整个遍历 | 不能                   | 可以                   |
| 是否需要外部变量     | 通常需要               | 不需要                 |
| 查找效率             | 找到后仍会继续遍历回调 | 找到后立即停止当前遍历 |

**注意：递归中的 return 默认只返回给当前函数的调用者，不会自动跳过中间层直接返回最外层。**

#### 5.递归查找多个节点

**1. 基本概念**

之前我们查找单个节点：

```
findItem(data, "苹果");
```

找到第一个符合条件的节点就可以返回。

这次查找多个节点：

```
findAllItems(data4, "苹果");
```

需要遍历整棵树，把所有符合条件的节点收集起来，最终返回一个数组。

**2.核心代码分析**

```js
const data4 = [
    {
        name: "水果",
        children: [
            { name: "苹果" },
            { name: "香蕉" },
            { name: "苹果" }
        ]
    },
    {
        name: "蔬菜",
        children: [
            { name: "白菜" },
            { name: "苹果" }
        ]
    }
];
function findAllItems(data4, name) {
    let result = []
  data4.forEach((item)=> {
      if(item.name === name) {
          result.push(item)
      }
      if(item.children) {
          let find = findAllItems(item.children, name)
          /*push() 和 concat() 的区别。*/
          // result.push(...find) // ...数组 => 展开数组 (只有children需要展开)
          result = result.concat(find) // concat 数组 => concat() 的作用就是把两个数组的元素合并到一个新数组中, 不改变原数组
        }
  })
    return result
}


let apple = findAllItems(data4, "苹果");
console.log(apple);
```

执行过程:

**第一步：创建当前函数的结果数组**

每次调用 `findAllItems()`，都会创建一个独立的 `result` 数组。

例如：

- 第一层调用有自己的数组 A。
- 第二层调用有自己的数组 B。
- 更深层调用还会创建自己的数组 C。

它们不是同一个数组。

**第二步：找到符合条件的节点**

```js
if (item.children) {
    let find = findAllItems(item.children, name);
    result = result.concat(find);
}
```

**这是整段代码最重要的部分。**

执行过程：

1. 递归进入子节点。
2. 子函数创建自己的 `result` 数组。
3. 子函数找到符合条件的节点。
4. 子函数遍历完成后，返回自己的结果数组。
5. 父函数使用 `concat()` 合并子函数返回的数组。

**第四步：返回当前层的结果**

当前层遍历结束，把收集到的所有节点返回给上一层。

## 第二章：函数与返回值

#### 1.break、continue、return 的区别

**1. return**

结束当前函数，并返回结果。return 将结果返回给当前函数的调用者

**2.break**

for

for...of

for...in

while

do...while

结束当前循环，但函数后面的代码仍然可以继续执行。

**3.continue**

跳过当前循环，进入下一次循环。

**4.forEach 中的 return**

结束当前回调函数，不能终止整个 forEach 遍历。

#### 2.函数返回值的接收与传递

**1. 基本概念**

函数执行 `return` 后，会把结果返回给调用它的地方。

但是，**函数返回了结果，不代表这个结果会自动传递给更外层的函数。**

如果调用者不接收、不使用这个结果，那么这个返回值就不会继续参与后续计算。

**2.例子一：函数有 return，但调用者没有接收**

```js
function b() {
    return "白菜";
}

function b2() {
    b();
    return null;
}

console.log(b2());
```

执行过程：

1. 调用 `b2()`。

2. `b2()` 调用 `b()`。

3. `b()` 返回 `"白菜"`。

4. 但是 `b2()` 没有接收这个返回值。

5. `b2()` 继续执行 `return null`。

6. 最终 `console.log()` 输出 `null`。

7. 如果想接收，可以这样写：

8. ```js
   function b2() {
       let result = b();
       return result;
   }
   
   // 或者
   function b2() {
       return b();
   }
   ```

**3.例子二：递归调用没有 return，导致结果丢失**

```js
function test(n) {
    if (n === 1) {
        return "找到";
    }

    test(n - 1);
}

console.log(test(3)); // undefined
```

实际执行过程：

| 调用    | 执行结果                                   |
| ------- | ------------------------------------------ |
| test(3) | 调用 test(2)，自己没有 return              |
| test(2) | 调用 test(1)，自己没有 return              |
| test(1) | 返回 "找到"                                |
| test(2) | 没有接收并返回结果，隐式返回 undefined     |
| test(3) | 同样没有接收并返回结果，隐式返回 undefined |

## 第三章：JavaScript 作用域

#### 1.作用域与变量声明

```js
 let a = 10;

 function test() {
     let a = 20;
     let b = 30;

     console.log(a);
     console.log(b);
 }

 test();

 console.log(a);
 console.log(b);
```

这段代码会依次打印什么？ 20 30 10 undefined 不是undefined 是报错 - undefined：变量存在，但是当前没有值。- ReferenceError：尝试访问一个当前作用域中不存在的变量。*

最后一个 console.log(b) 会发生什么？ 打印报错误*

为什么函数里面的 a 和外面的 a 可以同时存在，而且互不影响？ **函数内部和函数外部属于不同的作用域。**

**JavaScript 查找变量时，优先查找当前作用域。如果当前作用域找不到，才会向外层作用域查找。**

这就是作用域链。

#### 2.变量提升与暂时性死区

**1. 基本概念**

`var` 声明的变量具有变量提升（Hoisting）的特点。

JavaScript 执行代码前，会先处理当前作用域中的 `var` 声明。

但是要注意：

**变量声明会提升，变量赋值不会提升。**

==第一, 三题错误==

```js
console.log(a);

var a = 10;

console.log(a);

function test() {
    console.log(b);
    var b = 20;
}

test();
/*
变量提升:
var a;
console.log(a);
a = 10;

*/
// 1. 第一个 console.log(a) 输出什么？ 10  答错了 是 undefined 因为 var 存在变量提升。提升的是声明，不是赋值
// 2. 第二个输出什么？ 10
// 3. 函数里面的 console.log(b) 输出什么？ 20 答错了 是 undefined 因为 var 存在变量提升。提升的是声明，不是赋值
// 4. 为什么？ 变量提升
```

| 执行阶段              | a 的状态                     |
| --------------------- | ---------------------------- |
| 进入代码块            | 已经创建变量绑定，但未初始化 |
| 执行 `console.log(a)` | 处于暂时性死区，访问报错     |
| 执行 `let a = 10`     | 初始化完成                   |
| 再次访问 a            | 正常得到 10                  |

**var 没有暂时性死区（TDZ）**

- var：变量声明提升后，会被初始化为 undefined，所以提前访问不会报错。*

- let：变量虽然已经创建，但必须等执行到 let a = 10 才能初始化，初始化之前不能访问。let 不是没有变量提升，而是提升后，在初始化之前不能访问。*

#### 3.块级作用域与变量遮蔽

- `let` 声明的变量具有块级作用域。
- `{}` 内部可以声明与外部同名的变量。
- 内部变量会遮蔽外部同名变量。
- JavaScript 查找变量时，优先查找当前作用域，再向外层作用域查找。

```js
// let a = 10;

// {
//     console.log(a);

//     let a = 20;

//     console.log(a);
// }
// 1. 第一个 console.log(a) 输出 10 还是报错？ 报错
// 2. 第二个 console.log(a) 输出什么？如果没有前面的报错会输出 20
// 3. 为什么？  第一个a 局部变量 这面先访问 再初始化赋值  存在暂时性死区 所以报错 而 第二个a 访问的时候 都赋值完了 所以输出20
```

#### 4.多层作用域嵌套与变量查找

**基本概念：**

JavaScript 可以存在多个嵌套作用域，每个作用域都可以拥有自己的同名变量。

```js
// let a = 100;

// function test() {
//     let a = 200;

//     if (true) {
//         let a = 300;
//         console.log(a);
//     }

//     console.log(a);
// }

// test();

// console.log(a);
// 请推导三个 console.log(a) 分别输出什么。 300 200 100
```

#### var 与 let 在不同作用域中的区别

==第三题错误==

| 对比               | var      | let    |
| ------------------ | -------- | ------ |
| 全局作用域         | 支持     | 支持   |
| 函数作用域         | 支持     | 支持   |
| 块级作用域         | 不支持   | 支持   |
| 同一函数内重复声明 | 通常允许 | 不允许 |

```js
var a = 10;

function test() {
    var a = 20;

    if (true) {
        var a = 30;
        let b = 40;
    }

    console.log(a);
    console.log(b);
}

test();

console.log(a);
// 1. 函数里面第一个输出什么？30 因为 var 没有块级作用域。
// 2. 函数里面第二个会输出什么，还是报错？ 报错 因为 let 有块级作用域
// 3. 最后一个输出什么？ 30 错误了 应该是10 因为函数内部的 var a 属于函数作用域，不会影响外面的全局变量 a。s
// 4. 为什么 if 里面的 var a 和 let b 表现不同？ var 以函数作为作用范围，let 以最近的一对 {} 作为作用范围。
```

#### for 循环中的 var 与 let

`var` 和 `let` 在 `for` 循环中的作用域表现不同。

```js
function test() {
    for (var i = 0; i < 3; i++) {
    }

    console.log("var:", i);

    for (let j = 0; j < 3; j++) {
    }

    console.log("let:", j);
}

// test();
// 1. var: i 输出什么？3
// 2. let: j 输出什么，还是报错？报错
// 3. 为什么两个循环结束后，结果不一样？- var i 属于函数作用域，所以循环结束后仍然可以访问，最终 i 是 3。- let j 属于 for 循环的作用域，循环结束后外面无法访问。
```



## 第四章：闭包与异步执行

#### 1.var 与 setTimeout 的变量共享问题

**基本概念：**

`setTimeout` 会延迟执行回调函数。

如果循环使用 `var`，多次创建的回调函数会共享同一个循环变量。

```js
for (var i = 0; i < 3; i++) {
    setTimeout(function () {
        console.log(i);
    }, 1000);
}
// 1. 最终会打印几个数字？3
// 2. 分别打印什么？3
// 3. 为什么不是 0、1、2？ 不仅因为 var 没有块级作用域，三个定时器共享同一个 i。, 还因为 setTimeout 是延迟执行的。
```

#### 2.let 在 for 循环中的独立变量绑定

**基本概念：**

使用 `let` 声明循环变量时，每轮循环都会创建独立的变量绑定。

```js
for (let i = 0; i < 3; i++) {
    setTimeout(function () {
        console.log(i);
    }, 1000);
}
// 这次你认为会打印什么？为什么 let 和 var 的结果会不一样？0 1 2, 每一轮都有自己独立的 i let 在 for 循环中会为每一轮创建独立的变量绑定
```

#### 3.立即执行函数（IIFE）解决 var 循环变量共享问题

**立即执行函数：定义完成后，马上调用。**

```js
for (var i = 0; i < 3; i++) {
    (function (x) {
        setTimeout(function () {
            console.log(x);
        }, 1000);
    })(i);
}
// 最终输出  0 1 2 立即执行函数都有自己的函数作用域
/*
- 创建一个函数作用域。
- x 接收到 0。
- 创建定时器。
- 定时器回调使用 x。

i = 1;
再次调用立即执行函数。
这次会创建一个新的函数作用域，里面的 x = 1。
*/
```

#### 立即执行函数结合闭包解决 var 定时器变量共享问题

**一、基本概念**

使用 `var` 声明循环变量时，多次创建的定时器回调会共享同一个变量绑定。

通过立即执行函数（IIFE），可以为每次循环创建独立的函数作用域，并通过参数保存当轮循环的值。

```js
for (var i = 0; i < 3; i++) {
    (function (x) {
        setTimeout(function () {
            console.log("x:", x);
            console.log("i:", i);
        }, 1000);
    })(i);
}

// 1. x 分别输出什么？ 0 1 2
// 2. i 分别输出什么？2 2 2 答错了应该是 3 3 3 因为有延迟
// 3. 为什么同一个定时器回调中，x 和 i 的输出可能不一样？
// - x：每次立即执行函数调用时创建的独立局部变量。
// - i：外层 for 循环中的同一个变量，三个回调访问的是同一个绑定。
// 这其实就是闭包的一个重要特点：
// 定时器回调可以访问它定义时所在的外层词法作用域中的变量。
```

#### IIFE 中的局部变量与闭包变量访问

**一、基本概念**

立即执行函数：定义完成后，马上调用。

通过立即执行函数创建独立的函数作用域，每轮循环都会产生独立的参数变量和局部变量。

定时器回调通过闭包访问 IIFE 内部的变量，同时也可以访问外部作用域中的变量。

```js
for (var i = 0; i < 3; i++) {
    (function (x) {
        var y = x + 10;

        setTimeout(function () {
            console.log(x, y, i);
        }, 1000);
    })(i);
}

// 请推导最终三次输出分别是什么。
//0 10 3 1 11 3 2 12 3
// | 变量 | 作用域 | 最终表现 |
// |---|---|---|
// | x | 立即执行函数的局部作用域 | 0、1、2 |
// | y | 立即执行函数的局部作用域 | 10、11、12 |
// | i | 外层 for 循环作用域 | 3、3、3 |
```



#### 闭包

1. 闭包的形成：内部函数访问外部函数作用域中的变量。
2. 闭包的变量保持：外层函数执行结束后，内部函数仍然可以访问相关变量。
3. 闭包的独立性：每次调用外层函数，都会创建新的局部变量环境，返回的内部函数分别访问自己的环境。
4. **闭包访问的是外部词法环境中的变量绑定，而不只是保存变量当时的值。**

```js
function test() {
    let a = 10;

    return function () {
        console.log(a);
    };
}

let fn = test();

fn();
// 1. test() 执行完毕后，函数里面的变量 a 是否还可以被内部函数访问？可以
// 2. 为什么 test() 已经执行结束了，fn() 仍然可以打印 10？a 变量还指向let a = 10(说的不是很好) (正确答案:  (因为内部函数形成了闭包，它保留了对外层词法环境中变量 a 的访问能力。))
// 3. 这里的 fn 保存的是什么？是 10 这个数字，还是一个函数？fn保存的是函数


function test() {
    let a = 10;

    return function () {
        a++;
        console.log(a);
    };
}

let fn = test();

fn();
fn();
fn();
// 1. 第一次 fn() 输出什么？11
// 2. 第二次 fn() 输出什么？12
// 3. 第三次 fn() 输出什么？13
// 4. 为什么每次调用，a 都会继续增加，而不是重新从 10 开始？因为fn 是同一个函数啊(更全的答案:  fn 接收这个内部函数。 内部函数形成闭包，可以持续访问外层的变量 a。反复调用同一个fn内部函数。它每次修改的都是闭包所访问的同一个变量绑定 a，而不是重新创建一个 a)

function test() {
    let a = 10;

    return function () {
        a++;
        console.log(a);
    };
}

let fn1 = test();
let fn2 = test();

fn1();
fn1();
fn2();
fn2();
// 1. 四次输出分别是什么？11 12 11 12 
// 2. fn1 和 fn2 是同一个函数吗？ 不是
// 3. 为什么 fn1 和 fn2 修改的 a 不一定是同一个变量？因为f1() 接受到的内部函数和f2()接收到的内部函数是不一样的啊(两次调用创建的不同函数实例)


function counter() {
    let count = 0;

    return {
        add: function () {
            count++;
            console.log(count);
        },
        subtract: function () {
            count--;
            console.log(count);
        }
    };
}

let c1 = counter();
let c2 = counter();

c1.add(); // 1
c1.add(); //2
c1.subtract(); //1
c2.add(); // 1
c2.add(); // 2 
c1.add(); // 3
//推导六次输出。
```



#### **闭包的实际应用**。

**闭包实现数据私有化**

先看一个问题。

假设我们有一个账户，初始余额是 1000 元。

我们希望实现：

- 可以查询余额。
- 可以存钱。
- 可以取钱。
- 不能让外部代码随意修改余额。

如果直接使用普通变量：

```js
let balance = 1000;

function deposit(money) {
    balance += money;
}

function withdraw(money) {
    balance -= money;
}
```

这样有什么问题？

外部代码可以直接修改：

```js
balance = 999999;
```

这显然不是我们想要的。

**现在使用闭包解决**

```js
function createAccount() {
    let balance = 1000;

    return {
        deposit: function (money) {
            balance += money;
            console.log("存款成功，当前余额：" + balance);
        },

        withdraw: function (money) {
            balance -= money;
            console.log("取款成功，当前余额：" + balance);
        },

        getBalance: function () {
            console.log("当前余额：" + balance);
        }
    };
}

const account = createAccount();

account.getBalance();
account.deposit(500);
account.withdraw(200);
```

**这里发生了什么？**

1. `createAccount()` 创建局部变量 `balance`。
2. 返回三个内部函数。
3. 三个内部函数都可以访问同一个 `balance`。
4. 外部代码不能直接通过 `account.balance` 修改这个局部变量。
5. 外部只能通过提供的方法操作余额。

这就是闭包的一个重要用途：

**将数据保存在函数内部，通过返回的方法控制数据的访问和修改。**

这通常称为数据私有化或封装。

```js
function createUser() {
  let name = "张三";
  let age = 18;
    getInfo:function() {
        console.log(`姓名:${name}, 年龄:${age}`)
    },
        setName:function(setname) {
            name = setname
        },
            setAge: function(setage) {
                age = setage
            }
    
    
}
const user = createUser();

user.getInfo();

user.setName("李四");
user.setAge(25);

user.getInfo();
// console.log(user.name);为什么这里无法直接获取 name 和 age？因为两个方法返回的是函数 回答不够完整(name 和 age 是 createUser() 函数内部的局部变量，不属于返回对象的属性)
```

**闭包中的受控读取与对象属性访问**

1.闭包可以访问外层函数的局部变量。

2.局部变量不会自动成为返回对象的属性。

```js
function createUser() {
    let name = "张三";

    return {
        getName: function () {
            return name;
        },

        setName: function (newName) {
            name = newName;
        }
    };
}

const user = createUser();

console.log(user.getName());

user.setName("李四");

console.log(user.getName());

console.log(user.name);
// 1. 第一次 console.log(user.getName()) 输出什么？张三
// 2. 第二次输出什么？李四
// 3. 最后 console.log(user.name) 输出什么？汇报错误
// 4. 为什么这次可以通过 getName() 获取姓名，却仍然不能通过 user.name 获取？因为 通过`getName()`  这个方法 可以return name , 而user里没有name属性
```



**实战题：用户信息管理器**, **闭包实现数据私有化与输入验证**



```js
  function createUser() {
    let name = "张三"
    let age = 18
    return {
      getInfo: function () {
        return `姓名:${name}, 年龄:${age}`
      },
      setName: function (newName) {
        // 名字不能是"",
        /*
        ""
        0
        false
        null
        undefined  这些都是false , 可这道题里只判断 ""
        */ 

        if (typeof newName === "string" && newName.trim() != "") {
          name = newName
          return name
        } else {
          console.log("姓名不能为空，且必须是字符串");
        }
      },
      setAge:function(newAge) {
        // 判断是否是整数不记得了, Number.isInteger(newAge) 判断是否是整数
        if (newAge > 0 && Number.isInteger(newAge)) {
          age = newAge
          return 
        } else {
          console.log("年龄必须是大于0的整数");
        }
      }

    }

  }

  const user = createUser();

  console.log(user.getInfo());

  user.setName("李四");
  user.setAge(25);
  console.log(user.getInfo());

  user.setName("");
  user.setAge(-5);
  console.log(user.getInfo());

  console.log(user.name);
  console.log(user.age);

//   - 为什么外部不能直接修改 name 和 age？不能随便改，需要通过调用函数内定义的方法来改。
// - 为什么 setName() 和 setAge() 可以修改它们？ 因为 setName() 和 setAge() 是我在函数内定义的方法。 补充(这两个方法通过闭包保留了对 createUser() 内部变量 name 和 age 的访问能力。)
// - 如何判断年龄是不是大于 0 的整数？可以研究一下 Number.isInteger()。



/*
Number.isInteger(20);    // true
Number.isInteger(20.5);  // false
Number.isInteger("20");  // false   字符串不会自动转换为数字
Number.isInteger(-5);   // true

*/
```

**闭包函数脱离对象调用后仍可访问外部变量。**

```js
function createUser() {
    let name = "张三";

    return {
        getName: function () {
            return name;
        },
        setName: function (newName) {
            name = newName;
        }
    };
}

const user = createUser();

const get = user.getName;
const set = user.setName;

set("王五");

console.log(get()); // 王五
```

**函数引用与函数调用的区别。**

```js
const user = createUser();

const get = user.getName; // 这行代码没有创建新函数，只是把原来的函数引用赋值给变量 get

user.setName("李四");

console.log(get === user.getName); // true, 比较的是两个变量是否引用同一个函数对象

//- const get = user.getName：复制函数引用。
//- const get = user.getName()：调用函数，并接收它的返回值。
```

```js
function createUser() {
    let name = "张三";

    return {
        getName: function () {
            return name;
        }
    };
}

const user = createUser();

const a = user.getName;
const b = user.getName();

console.log(typeof a);
console.log(typeof b);
console.log(a === user.getName); // a 和原方法引用同一个函数
console.log(b === user.getName); 	// b 是字符串，原方法是函数
// function string  true false
```

**闭包实现计数器与函数返回值**

1. 闭包保存外层函数的局部变量。
2. 多次调用同一个闭包函数，共享同一个变量。
3. counter` 表示函数本身。
4. `counter()` 表示调用函数并获取返回值。

```js
function createCounter() {
    let count = 0;

    return function () {
        count++;
        return count;
    };
}

const counter = createCounter();

console.log(counter()); // 1
console.log(counter()); // 2
console.log(counter); // fucntion函数
```



**实战检验题:**

```js
function createCounter() {
    let count = 0;

    return function () {
        count++;
        return count;
    };
}

const counter1 = createCounter();
const counter2 = createCounter();

const fn = counter1;

console.log(counter1());
console.log(counter1());
console.log(fn());
console.log(counter2());
console.log(counter2());
// 1. counter1 和 counter2 是否共享同一个 count？不
// 2. fn 和 counter1 是否指向同一个函数？ 是
// 3. 调用 fn() 会不会影响 counter1 的计数？不会
```





## 第五章：JavaScript 的 this **指向**

#### 1.this 的基本概念

**普通函数的 this 主要由调用方式决定(谁在调用这个函数，this 通常就指向谁。)，而不是由定义位置决定**

1. 对象方法调用：`user.getInfo()`，this 指向 user。
2. 函数引用赋值：`const fn = user.getInfo`，不会创建新函数。
3. 独立函数调用：`fn()`，this 不再指向原对象。
4. 同一个函数可以被不同对象调用，this 指向不同。
5. 函数定义位置与 this 指向的区别。
6. 严格模式与非严格模式下独立调用的 this 区别。

```js
const user = {
    name: "张三",
    age: 18,
    getInfo: function () {
        console.log(this.name);
        console.log(this.age);
    }
};

user.getInfo();
```

**问题1：**

这里的 `this` 指向谁？ B

A. `window`

B. `user`

C. `getInfo`

**问题2：**

为什么 `this.name` 能够获取到 `"张三"`？ 因为this指向user, user有name属性的

**问题3：**

如果把代码改成：

```
const user = {
    name: "张三",
    getInfo: function () {
        console.log(this.name);
    }
};

const fn = user.getInfo;

fn();
```

你觉得这次 `this` 还指向 `user` 吗？指向

**普通函数的 this 指向与调用方式**

```js
const user1 = {
    name: "张三",
    say: function () {
        console.log(this.name);
    }
};

const user2 = {
    name: "李四",
    say: user1.say
};

user1.say(); 
user2.say();
1. 第一行输出什么？ 张三
2. 第二行输出什么？ 李四
3. user2.say 和 user1.say 是不是同一个函数？是同一个函数
```



```js
const user = {
    name: "张三",

    say: function () {
        console.log(this.name);
    }
};

const user2 = {
    name: "李四"
};

const fn = user.say;

user2.say = fn;

fn();
user2.say();
- fn() 是谁调用的？fn() 是window调用的 (错误, 应该是直接调用)
- user2.say() 是谁调用的？user2.say() 是  user2调用的
```



#### 2.**call() 方法指定 this 指向与参数传递**

```js
function say() {
    console.log(this.name);
}

const user = {
    name: "张三"
};

say.call(user);
```

**say.call(user);它做了两件事, call基本用法：**

1. 立即调用 `say()` 函数。
2. 指定这次调用中，`say` 函数内部的 `this` 指向 `user`。

所以，`this.name` 就相当于 `user.name`。

**call() 会立即执行函数**

**call()` 不会永久改变函数的 `this**

**call()` 的第一个参数用于指定 `this`，后续参数依次传给函数**

**call() 后面的参数按照函数形参顺序依次传递。**

**call()` 可以同时完成 `this绑定和参数传递。**

**函数引用赋值不会创建新函数。**

**同一个函数可以通过不同的 `call()` 指定不同的 `this`。**



核心区别

```js
say();           // 普通调用，this 由普通函数调用规则决定
say.call(user);  // 主动指定 this 指向 user
```



练习:

**call() 不会永久改变函数的 this**

```js
function introduce() {
    console.log(this.name);
    console.log(this.age);
}

const user1 = {
    name: "张三",
    age: 18
};

const user2 = {
    name: "李四",
    age: 25
};

introduce.call(user1);
introduce.call(user2);
introduce();
1. 前两次调用分别输出什么？为什么？张三 李四
2. 第三次 introduce() 的 this 指向哪里？- 浏览器非严格模式：this 指向全局对象 window。- 严格模式：this 是 undefined。
3. call() 有没有改变 introduce 函数本身，还是只改变了这一次调用的 this？只改变了这一次调用的 this
```



**call()` 的第一个参数用于指定 `this`，后续参数依次传给函数**

**call() 后面的参数按照函数形参顺序依次传递。**

**call()` 可以同时完成 `this绑定和参数传递。**

```js
function test(a, b) {
    console.log(this.name);
    console.log(a + b);
}

const obj = {
    name: "小明"
};

test.call(obj, 10, 20);
1. this 指向谁？obj
2. a 和 b 分别是多少？ 10 20
3. 最终输出什么？小明 30
```

1. **函数引用赋值不会创建新函数。**
2. **同一个函数可以通过不同的 `call()` 指定不同的 `this`。**

```js
function introduce(city, age) {
    console.log(this.name);
    console.log(city);
    console.log(age);
}

const user1 = {
    name: "张三"
};

const user2 = {
    name: "李四"
};

const fn = introduce;

fn.call(user1, "东京", 25);
fn.call(user2, "大阪", 30);
1. 两次调用的 this 分别指向谁？user1 user2
2. 两次调用分别输出什么？张三  东京 25 李四 大阪 30
3. fn 和 introduce 是不是同一个函数？是同一个函数
```



#### **3.apply() 方法指定 this 与数组参数传递**

1. **apply() 的基本用法**

   1. 立即调用 `say()` 函数。
   2. 指定这次调用中，`say` 函数内部的 `this` 指向 第一个参数。

2. **`apply()` 与 `call()` 的共同点。call apply两者都能指定 `this`，也都会立即调用函数。**

3. **`apply()` 与 `call()` 的参数传递区别。**

   **区别在于：**

   - **`call()`：参数逐个传递。**
   - **`apply()`：参数放在数组（或类数组对象）中传递。**

4. **`apply()` 使用数组传递函数参数。**

5. **调用同一个函数，并指定不同的 `this`。**

```js
function test(a, b) {
    console.log(this.name);
    console.log(a + b);
}

const user = {
    name: "小明"
};

test.apply(user, [10, 20]);
1. this 指向谁？user
2. a 和 b 分别是多少？a是10 b是20
3. 最终输出什么？小明 30
```

**call() 与 apply() 综合比较**

```js
function introduce(city, job) {
    console.log(this.name);
    console.log(city);
    console.log(job);
}

const user = {
    name: "王五"
};

introduce.call(user, "东京", "程序员");
introduce.apply(user, ["大阪", "设计师"]);
1. 两次调用的 this 分别指向谁？都是user
2. 两次调用分别输出什么？王五 东京 程序员 王五 大阪 设计师
3. call() 和 apply() 最大的区别是什么？最大的区别是 call参数逐个传递 apply 参数是已数组的形式
```



#### 4.bind() 方法绑定 this 与延迟调用

1. **bind() 的基本用法**

   创建新函数并绑定 this(早早就绑定上了)

   **const fn = say.bind(user)` 不会修改原来的 `say 函数，而是返回一个新的函数。并且把这个新函数的 `this` 绑定到 `use`**

2. **`bind()` 与 `call()`、`apply()` 的区别。**

   | **方法**    | **是否立即执行** | **返回什么**       |
   | ----------- | ---------------- | ------------------ |
   | **call()**  | **是**           | **原函数的返回值** |
   | **apply()** | **是**           | **原函数的返回值** |
   | **bind()**  | **否**           | **一个新的函数**   |

3. **`bind()` 不会立即执行原函数。**

4. **`bind()` 会返回一个新的函数。**

5. **调用返回的新函数时，使用绑定好的 `this`。**

6. **bind() 的参数预设：可以提前逐个指定原函数的参数，调用返回的新函数时再传入剩余参数。**

7. **bind()` 返回的新函数与原函数是两个不同的函数对象。bind() 一旦绑定了 this，后续通过 call() 或 apply() 就不能覆盖这个绑定**

8. **原函数仍然可以通过 `call()` 或 `apply()` 指定其他 this。**

```js
function say() {
    console.log(this.name);
}

const user = {
    name: "张三"
};

const fn = say.bind(user); // 创建一个新的函数，并且把这个新函数的 this 绑定到 user

console.log("开始");

fn(); // 调用这个新函数。因为它的 this 已经绑定到了 user

console.log("结束");

1. say.bind(user) 有没有立即执行 say？没有立即执
2. fn 是什么？ fn就是say函数里面的this绑定的是user
3. 最终输出顺序是什么？ fn就是say函数里面的this绑定的是user
```



区别

**bind() 一旦绑定了 this，后续通过 call() 或 apply() 就不能覆盖这个绑定**

```js
function say() {
    console.log(this.name);
}

const user1 = {
    name: "张三"
};

const user2 = {
    name: "李四"
};

const fn = say.bind(user1);

console.log("A");

fn.call(user2);

console.log("B");

say.call(user2); 调用的是原函数，不是绑定后的 fn，因此会输出李四。
1. fn.call(user2) 能不能改变已经绑定的 this？ 不能
2. 两次函数调用分别输出什么？都输出张三
3. 最终完整输出顺序是什么？ A 张三 B 李四
```



```js
function introduce(city, job, age) {
    console.log(this.name);
    console.log(city);
    console.log(job);
    console.log(age);
}

const user = {
    name: "王五"
};

const fn = introduce.bind(user, "东京", "程序员");

fn(28);
fn(35);
1. fn 创建时，已经预设了哪些参数？"东京", "程序员"
2. 第一次调用时，三个形参分别是什么？"东京", "程序员" 28
3. 第二次调用时，三个形参分别是什么？"东京", "程序员" 35 
4. 最终完整输出是什么？王五 东京 程序员 28 王五 东京 程序员 35 
```



#### **5.this 综合实战（基础练习）**

==第一题答错了==

```js
function introduce(city, job) {
    console.log(this.name);
    console.log(city);
    console.log(job);
}

const user1 = {
    name: "张三",
    introduce: introduce
};

const user2 = {
    name: "李四"
};

const fn = introduce.bind(user2, "东京");

console.log("A");

user1.introduce("大阪", "设计师");

introduce.call(user2, "上海", "程序员");

fn("教师");

console.log("B");
1. user1.introduce() 中的 this 指向谁？user2 回答错误 正确答案user1(user1 对象调用方法，因此 this 指向 user1)
2. introduce.call() 中的 this 指向谁？指向user2
3. fn() 中的 this 指向谁？两个参数分别是什么？fn指向user2 参数 东京 教师 
4. 最终完整输出顺序是什么？最终顺序: A 张三 大阪 设计师 李四 上海 程序员  李四 东京 教师  B
```

## 第六章：JavaScript 箭头函数

箭头函数的基本语法

1. 使用 `const` 声明变量来接收函数。
2. 参数放在 `()` 中。
3. 使用 `=>` 表示箭头函数

箭头函数让函数表达式的写法更加简洁

**情况一：只有一个参数，可以省略括号**

```js
const double = num => {
    return num * 2;
};
```

**情况二：没有参数，必须保留空括号**

```js
const say = () => {
    console.log("你好");
};
```

**只有一条 return 语句，可以省略大括号和 return**

```js
const add = (a, b) => a + b;
```



实战:创建一个箭头函数 `calculate`

要求：

1. 接收两个参数 `a` 和 `b`。

2. 返回两个参数相加的结果。

3. 调用 `calculate(15, 25)`。

4. 使用 `console.log()` 输出结果。

   

```js
const calculate = (a, b) => {
    return a + b
}
console.log('加法:', calculate(15, 25))

const double = num =>  num * 2
console.log('乘法:', double(8))
```



#### 箭头函数的 this 指向

- 普通函数：`this` 通常由调用方式决定。
- 箭头函数：**没有自己的 this，它会使用外层作用域中的 this**
- **箭头函数创建时，就确定了它要使用哪个外层词法环境中的 this(就是在那里定义的)**
- **箭头函数被返回后，仍然保留原来的 this 绑定。**

```js
const user = {
    name: "张三",

    say1: function() {
        // 普通函数的 this 指向 user

        const say2 = () => {
            // 箭头函数继承 say1 的 this
            console.log(this.name);
        };

        say2();
    }
};
1. A 会输出什么？张三
2. B 会输出什么？张三
3. 为什么箭头函数 say2 没有指向全局对象，而是输出了张三？因为他的外层作用域是say1函数, say1函数的this就是user

```

**箭头函数被返回后，仍然保留原来的 this 绑定。**

**箭头函数创建时，就确定了它要使用哪个外层词法环境中的 this**(多复习之前不懂)**

```js
const user = {
    name: "张三",

    say1: function() {
        const say2 = () => {
            console.log(this.name);
        };

        return say2;
    }
};

const fn = user.say1(); //fn 和 say2 指向同一个函数。

const user2 = {
    name: "李四",
    fn: fn
};

user2.fn();
1. 最终输出张三还是李四？张三
2. 为什么 user2.fn() 没有让箭头函数的 this 指向 user2？箭头函数创建时，就确定了它要使用哪个外层词法环境中的 this,所以只能是say1中的this
执行过程:
1. user.say1() 调用普通函数。
2. 普通函数确定自己的 this 指向 user。
3. 创建箭头函数 say2。
4. say2 使用外层词法环境中的 this，也就是 user。
5. 返回 say2，赋值给 fn。
```



**巩固练习:**

```js
const person = {
    name: "小王",

    say: function() {
        // say的this是person
        const fn = () => {
            console.log(this.name);
        };

        return fn;
    }
};

const fn1 = person.say();  //就是fn箭头函数

const person2 = {
    name: "小李",
    say: fn1 // 就是fn箭头函数
};

person2.say();
1. 最终输出的是“小王”还是“小李”？小王
2. 为什么？因为 fn的外层作用域是 say普通函数 say是被person调用的, 所以this是person

1. person.say() 调用普通函数 say，所以 say 中的 this 指向 person。
2. 在 say 内部创建箭头函数 fn。
3. 箭头函数没有自己的 this，使用外层 say 中的 this。
4. fn 被返回后，赋值给 fn1。
5. 即使后来通过 person2.say() 调用，箭头函数的 this 仍然指向 person。
```





#### 箭头函数与数组方法

| 方法      | 主要作用                                                     |
| --------- | ------------------------------------------------------------ |
| forEach() | 遍历数组, 没有返回值                                         |
| map()     | 遍历数组并生成一个新数组, 不改变原数组, 每个元素都参与转换。 |
| filter()  | 根据条件筛选出新数组, 每个元素都参与判断，符合条件的才留下, 返回新数组 |

- `forEach`：主要是执行操作，不会返回一个由回调结果组成的新数组。
- `map`：把每个元素处理后，组成一个新数组。
- `filter`：根据条件判断，保留符合条件的元素，组成新数组。

1. 箭头函数作为数组方法的回调函数。

   ```js
   乘3
   const numbers = [2, 4, 6, 8];
   let newNumbers = numbers.map(item => item * 3);
   console.log(newNumbers)
   
   大于18
   const ages = [12, 18, 25, 16, 30, 15];
   let adults = ages.filter(item => item >=18)
   console.log(adults)
   
   const fruits = ["苹果", "香蕉", "橘子", "西瓜"];
   fruits.forEach(item=> console.log(`我喜欢吃${item}`))
   ```

**数组方法综合应用**

```js
const products = [
    { name: "苹果", price: 5 },
    { name: "香蕉", price: 3 },
    { name: "西瓜", price: 12 },
    { name: "橘子", price: 8 },
    { name: "葡萄", price: 20 }
];
```

#### **箭头函数与普通函数的其他区别**

知识点一：箭头函数不能作为构造函数

知识点二：箭头函数没有自己的 arguments

知识点三：箭头函数没有 prototype。

`new` 可以创建对象，而是希望你真正理解：**JavaScript 到底是怎么通过一个普通函数创建出对象的**

**构造函数的作用:**

**一套规则，创建多个独立的对象**

- 每次调用 `new Dog()`，都会创建一个独立的新对象。
- 对象之间通过引用来访问，两个独立对象不会因为使用同一个构造函数就变成同一个对象。
- **而构造函数通过 new 调用时，this 指向本次新创建的对象。**

```js
function Person(name, age) { // 构造函数理解为模具
    //this指向通过Person创建出来的这个新对象
    this.name = name;
    this.age = age;
}
console.log(typeof Person); // function
console.log(Person instanceof Object); // true

Person.type = "人物构造函数";
console.log(Person.type); // 人物构造函数

// 利用 Person 这个构造函数，创建一个全新的对象。
const user = new Person("张三", 25); // 使用模具生产产品
```

这里的 `Person` 是一个函数。

但是在 JavaScript 中，函数本身也属于对象。函数可以被调用，也可以拥有属性

```js
function Dog(name) {
    this.name = name; // this 指向新创建的对象
}

const dog1 = new Dog("旺财");
const dog2 = new Dog("小黑");



1. Dog 本身是什么？是构造函数
2. dog1 是什么？新对象
3. dog2 是什么？新对象
4. dog1 和 dog2 是同一个对象吗？为什么？不是同一个对象 因为他俩的地址不是同一个

5.第一次执行 new Dog()，this 指向谁？dog1

6.第二次执行 new Dog()，this 又指向谁？ dog2
```

练习:构造函数中的 `this`

```js
function Dog(name) {
    this.name = name;
}

const dog1 = new Dog("旺财");

const dog2 = Dog("小黑");

console.log(dog1.name); //旺财
console.log(dog2); // 小黑 错误 应该是undefined - this 默认指向全局对象 window。
//- this.name = name 相当于给 window 添加一个 name 属性。
//- 函数没有写 return，所以默认返回 undefined。
```

构造函数显式 return 的规则:**使用 new 时，构造函数如果返回一个对象，就会用这个对象替代默认创建的新对象；如果返回基本类型，则忽略这个返回值。**

```js
function Dog(name) {
    this.name = name;

    return {
        name: "小黑"
    };
}

const dog1 = new Dog("旺财");

console.log(dog1.name); // 小黑

1. new 创建一个新对象 A。
2. this 指向对象 A。
3. this.name = name，所以对象 A 的 name 是 "旺财"。
4. 构造函数主动返回了另一个对象 B：
```

## **第七章JavaScript 原型（prototype）**。

#### **多个实例共享原型方法**

为什么我们通过同一个构造函数创建的多个对象，可以共享同一个方法，而不需要每个对象都保存一份？

```js
function Dog(name) {
    this.name = name;

    this.sayHello = function() {
        console.log("汪汪！");
    };
}

const dog1 = new Dog("旺财");
const dog2 = new Dog("小黑");
console.log(dog1.sayHello === dog2.sayHello); // false
```

`dog1` 和 `dog2` 都有一个 `sayHello` 方法。

但实际上，这两个对象分别创建了一份自己的 `sayHello` 函数。

有没有办法让它们共用同一个方法？

有！这就是 `prototype` 的用途之一。

**认识 prototype**

我们把方法放到构造函数的 `prototype` 属性上：

```js
function Dog(name) {
    this.name = name;
}

Dog.prototype.sayHello = function() {
    console.log("汪汪！");
};

const dog1 = new Dog("旺财");
const dog2 = new Dog("小黑");
dog1.sayHello();
dog2.sayHello(); // 两只狗都可以调用这个方法。
console.log(dog1.sayHello === dog2.sayHello); // true
```

为什么 dog1 能找到 Dog.prototype 里面的方法？

**1. Dog.prototype**

这是构造函数 Dog 自带的一个属性，它指向一个对象。

我们把共享的方法放在这个对象上。

```js
const dog1 = new Dog("旺财");
console.log(Object.getPrototypeOf(dog1) === Dog.prototype); // true
```

JavaScript 会建立一条原型链接，让 dog1 的内部原型指向 `Dog.prototype`。

```js
dog1.sayHello();
```

JavaScript 首先在 dog1 自己身上寻找 `sayHello`。

找不到，就沿着原型链接去 `Dog.prototype` 上寻找。

找到了，就调用它。

**这个查找过程就是原型链查找的基础。**

```js
function Dog(name) {
    this.name = name;
}

Dog.prototype.sayHello = function() {
    console.log("汪汪！");
};

const dog1 = new Dog("旺财");
const dog2 = new Dog("小黑");
1. sayHello 是直接保存在 dog1 身上，还是保存在 Dog.prototype 上？保存在 Dog.prototype
2. 为什么 dog1 没有直接保存 sayHello，却仍然能够执行 dog1.sayHello()？因为先在dog1上找没有找到, 再在Dog的prototype上找
3. dog1.sayHello === dog2.sayHello 的结果是 true 还是 false？true
```

**属性查找与属性覆盖（遮蔽）**。

因为 JavaScript 查找属性时，有一个规则：

**先找对象自己身上的属性，找到了就直接使用，不再继续向原型链查找。**

这就叫作**属性遮蔽**：对象自身的同名属性遮蔽了原型上的同名属性。

```js
function Dog(name) {
    this.name = name;
}

Dog.prototype.name = "默认狗狗";

const dog1 = new Dog("旺财");
const dog2 = new Dog("小黑");

console.log(dog1.name); //旺财
console.log(dog2.name); // 小黑
```

**修改对象自己的属性，会影响原型吗？**

1. 修改实例属性不会自动修改原型属性

```js
function Dog(name) {
    this.name = name;
}

Dog.prototype.name = "默认狗狗";

const dog1 = new Dog("旺财");

dog1.name = "大旺财";

console.log(dog1.name); // 大旺财
console.log(Dog.prototype.name); // 默认狗狗
```



```js
function Dog(name) {
    this.name = name;
}

Dog.prototype.name = "默认名字";
Dog.prototype.age = 3;

const dog1 = new Dog("旺财");
const dog2 = new Dog("小黑");

dog1.age = 5;

console.log(dog1.name);// 旺财
console.log(dog1.age); // 5

console.log(dog2.name);// 小黑
console.log(dog2.age); // 3

console.log(Dog.prototype.age); // 3
请你推导这五行输出的结果，并解释为什么。
```

| 表达式              | 结果 | 原因                              |
| ------------------- | ---- | --------------------------------- |
| `dog1.name`         | 旺财 | dog1 自己有 name                  |
| `dog1.age`          | 5    | dog1 自己有 age，遮蔽原型属性     |
| `dog2.name`         | 小黑 | dog2 自己有 name                  |
| `dog2.age`          | 3    | dog2 自己没有 age，沿原型链找到 3 |
| `Dog.prototype.age` | 3    | 原型对象上的 age 没有被修改       |

**delete 与原型链**

- `delete` 删除对象自身属性
- 删除实例属性后重新进行原型链查找

```js
function Dog(name) {
    this.name = name;
}

Dog.prototype.age = 3;

const dog1 = new Dog("旺财");

dog1.age = 5;

delete dog1.age;

console.log(dog1.age); // 3
```

**综合题**

```js
function Person(name) {
    this.name = name;
}

Person.prototype.name = "默认姓名";
Person.prototype.age = 18;

const p1 = new Person("张三");
const p2 = new Person("李四");

p1.age = 25;
delete p1.name;

console.log(p1.name);// 默认姓名
console.log(p1.age);// 25
console.log(p2.name); // 李四
console.log(p2.age); // 18
```

#### **prototype、__proto__ 和 constructor 的关系。**

我们之前学过：

```js
Person.prototype
```

它是构造函数 Person 的一个属性，指向一个对象。

我们可以给这个对象添加共享方法：

```js
Person.prototype.sayHello = function() {
    console.log("你好！");
};
```

- `Person` 是构造函数。
- `Person.prototype` 是它的原型对象。
- `p1` 是通过 `new Person()` 创建的实例。

```js
const p1 = new Person("张三");
console.log(p1.__proto__ === Person.prototype); // true
```

 JavaScript 创建 p1 时，会建立一条原型链接，让 p1 的内部原型指向 `Person.prototype`。

       Person（构造函数）
              |
          prototype
              |
              ▼
       Person.prototype
              ▲
              |
          __proto__
              |
             p1
这里要特别注意：

- **`prototype` 是构造函数上的属性。**
- **`__proto__` 是访问对象内部原型的历史访问器。**
- **两者不是同一个属性，但它们可以指向同一个对象。**

**Object.getPrototypeOf(p1);获取对象的内部原型，而不是直接使用 `__proto__`。**

**认识 constructor**

```js
console.log(Person.prototype.constructor === Person); // true
```

**因为函数创建时，它的 `prototype` 属性指向的原型对象上，默认有一个 `constructor` 属性，这个属性通常指回构造函数本身。**

**而 p1 可以通过原型链找到这个属性：**

```js
console.log(p1.constructor === Person); // true
```

**p1自己并没有 `constructor` 属性，它是在原型对象上找到的。**

**hasOwnProperty()` 判断自身属性**

![2f2f5f2699243b0550e45a5ff1904cbb](D:\TTT\GPT\2f2f5f2699243b0550e45a5ff1904cbb.jpg)

```js
function Person(name) {
    this.name = name;
}

const p1 = new Person("张三");
const p2 = new Person("李四");

console.log(p1.__proto__ === p2.__proto__); // true

console.log(p1 === p2); // false

console.log(p1.constructor === p2.constructor); // true

console.log(p1.hasOwnProperty("constructor")); // false

console.log(p1.hasOwnProperty("name")); // true
```

**原型链是如何一层一层向上查找属性的**

`Person.prototype` 本身也是一个普通对象。

而普通对象默认也有自己的原型，这个原型就是 `Object.prototype`

Object.prototype的原型是null

原型链的终点 `null`

```js
function Person(name) {
    this.name = name;
}

const p1 = new Person("张三");

console.log(p1.toString());
```

**第一层：p1 自己**

寻找 `toString`。

没有找到。

**第二层：Person.prototype**

继续寻找 `toString`。

还是没有找到。

**第三层：Object.prototype**

找到了 `toString`。

于是调用这个方法。

所以：

```
p1.toString();
```

可以正常执行。

- `null`：原型链的终点。
- `undefined`：最终没有找到这个属性时，读取属性得到的结果。

```js
function Person(name) {
    this.name = name;
}

Person.prototype.age = 18;

const p1 = new Person("张三");

console.log(p1.name);
console.log(p1.age);
console.log(p1.toString);
console.log(p1.hasOwnProperty);
console.log(p1.abc);
1. p1.name 是在哪一层找到的？p1层 在自己里面找到的
2. p1.age 是在哪一层找到的？自己层没找到, 在.Person.prototype层找到的 
3. p1.toString 是在哪一层找到的？自己层没找到, 在.Person.prototype层也没找到, 在Object.prototype里找到
4. p1.hasOwnProperty 是在哪一层找到的？自己层没找到, 在.Person.prototype层也没找到, 在Object.prototype里找到
5. p1.abc 最终是什么结果？.null, 自己层没找到, 在.Person.prototype层也没找到, 在Object.prototype里也没找到, null 也没有 就是undefined
```



**为什么 Object.prototype 的原型是 null？**

因为 **原型链必须有一个终点，否则属性查找就没有尽头了。**

**Object.create(null) 的意思就是：创建一个新对象，并且不让它拥有原型对象。**

```js
const obj = Object.create(null);

console.log(Object.getPrototypeOf(obj)); // null
```

实际项目中什么时候使用？

它可以用来创建一个纯粹的键值存储对象。

它没有继承来的属性，可以避免某些键名与原型属性发生冲突的问题。

不过，现代项目中也经常使用 `Map` 来做键值存储。

```js
const a = {};
const b = Object.create(null);

console.log(Object.getPrototypeOf(a));
console.log(Object.getPrototypeOf(b));

1. a 有没有原型？a有原型
2. b 有没有原型？ b没有原型
3. 为什么 a.toString 能找到函数，而 b.toString 是 undefined？a.string自己里面没有可以向上找, 找到Object.prototype, 就找到了, 而b他是通过create创建的 是没有原型的 所以是undefined
```

**既然 Object.create(null) 创建的对象没有 hasOwnProperty()，那我们应该怎么判断它是否拥有某个属性？**

`Object.hasOwn()`

`Object.hasOwn(obj, "name")` 用来判断对象自身是否拥有 `name` 属性。它不会沿着原型链向上查找。 返回true /  false

`Object.prototype.hasOwnProperty.call()`  返回true/ false

1. `Object.prototype.hasOwnProperty`：从 Object.prototype 上取得这个方法。
2. `.call(obj, "name")`：指定方法中的 `this` 为 obj。
3. 判断 obj 自身是否拥有 name 属性。

因为 `obj` 没有原型，所以不能直接调用 `obj.hasOwnProperty()`。

==回答错误==

```js
const obj = Object.create(null);

obj.name = "张三";

console.log(Object.hasOwn(obj, "name"));//true
console.log(Object.hasOwn(obj, "age")); // false
console.log(obj.hasOwnProperty("name")); // undefined 答错了 正确是:报错原因是 obj 通过 Object.create(null) 创建，内部原型是 null，没有继承 Object.prototype 上的 hasOwnProperty 方法。
```



综合题:

```js
function Person(name) {
    this.name = name;
}

Person.prototype.sayHello = function () {
    return "Hello, " + this.name;
};

const p1 = new Person("张三");
const p2 = new Person("李四");

p1.age = 20;

console.log(p1.name);
console.log(p2.name);

console.log(p1.sayHello());
console.log(p2.sayHello());

console.log(p1.hasOwnProperty("sayHello"));

delete p1.name;

console.log(p1.name);
console.log(p1.hasOwnProperty("name"));

1. 这段代码总共会输出什么？张三
李四
Hello, 张三
Hello, 李四
false
undefined
false
2. 为什么 p1 和 p2 都能使用 sayHello()，却不需要各自定义这个方法？`sayHello()`  是定义在Person.prototype上的 所以都可以访问
3. p1.hasOwnProperty("sayHello") 为什么是 false？p1.hasOwnProperty 是判断自己有没有属性 而不是原型链上
4. 删除 p1.name 后，为什么 p1.name 会变成什么结果？.undefined
```



## 第八章JavaScript 对象与数组操作

#### **对象解构**

**对象解构的基本语法**

```js
const user = {
    name: "张三",
    age: 25,
    city: "深圳"
};

const name = user.name;
const age = user.age;
const city = user.city;
```

这种写法没有问题，但如果对象属性很多，就会显得比较繁琐。

对象解构可以简化它：

```js
const user = {
    name: "张三",
    age: 25,
    city: "深圳"
};

const { name, age, city } = user;

console.log(name);
console.log(age);
console.log(city);
张三
25
深圳
```

**解构到底做了什么？**

const { name, age } = user;

你可以理解成：

1. 从 `user` 对象中读取 `name` 属性。
2. 将属性值赋给变量 `name`。
3. 从 `user` 对象中读取 `age` 属性。
4. 将属性值赋给变量 `age`。

**注意：解构不会删除或改变原对象。**

**属性改名**

如果不想让变量名和对象属性名相同，可以这样写：

```js
const user = {
    name: "张三",
    age: 25
};

const { name: userName } = user;

console.log(userName); // 张三
```

这里：

- **name：对象原来的属性名。**
- **`userName`：新创建的变量名。**

注意，不能再直接使用变量 `name`，因为这里创建的是 `userName`。

```js
const product = {
    title: "苹果手机",
    price: 5999,
    brand: "Apple",
    color: "黑色"
};

const { title, price: productPrice, color } = product;

console.log(title);
console.log(productPrice);
console.log(color);
console.log(price);
1. 前三行分别输出什么？苹果手机 5999 黑色 最后一行读取不到属性
2. 最后一行会输出什么？为什么？汇报错误 
3. product 原来的对象有没有发生改变？没有变化
```

**解构默认值**

- 对象解构默认值
- 默认值仅在属性值为 `undefined` 时生效
- ==null`、`0`、`false`、空字符串不会触发默认值(这个之前还真不知道)==

```js
const user = {
    name: "张三",
    age: 0
};

const { name, age, city = "深圳" } = user;

console.log(name);
console.log(age);
console.log(city);
张三  0 深圳
```



```js
const user = {
    name: "张三",
    age: undefined,
    city: null
};

const {
    name: userName,
    age = 18,
    city = "深圳",
    job = "前端开发"
} = user;

console.log(userName);
console.log(age);
console.log(city);
console.log(job);
张三18 null 前端开发
```

#### **对象扩展运算符的基本使用**

==基础的用途：把一个对象的属性展开到另一个对象中==

展开运算符创建新对象。

```js
const user = {
  name: "张三",
  age: 25
};

const newUser = {
  ...user
};
// ...user 会把 user 对象中的属性展开到新对象里。
console.log(newUser);
```

#### 展开运算符与属性覆盖

**对象中如果出现相同的属性名，后面出现的值会覆盖前面的值。**

```js
const user = {
  name: "张三",
  age: 25,
  city: "深圳"
};

const newUser = {
  ...user,
  age: 30
};

console.log(newUser);
console.log(user);
// newUser
{
  name: "张三",
  age: 30,
  city: "深圳"
}

// user
{
  name: "张三",
  age: 25,
  city: "深圳"
}
```

- **展开顺序对最终结果的影响**

```js
const product = {
  name: "手机",
  price: 5000,
  color: "黑色"
};

const newProduct = {
  ...product,
  price: 4500,
  brand: "Apple"
};

console.log(newProduct);
console.log(product);

1. newProduct 最终是什么？{
  name: "手机",
  price: 4500,
  color: "黑色",
  brand: "Apple"
};
2. product 最终是什么？{
  name: "手机",
  price: 5000,
  color: "黑色"
};
3. 为什么两个对象的 price 不一样？对象展开不会修改原对象,相同的属性名被覆盖了
```



```js
const product = {
  name: "手机",
  price: 5000
};

const newProduct = {
  price: 4500,
  ...product
};

console.log(newProduct);
1. newProduct.price 是多少？5000 
2. 为什么这次结果和上一题不一样？对象属性发生冲突时，后面出现的值覆盖前面出现的值
```



#### **对象浅拷贝**

- ==展开运算符创建新对象。==
- 浅拷贝只复制第一层属性。
- 如果属性值是对象或数组，复制的是引用，而不是内部内容。

```js
const user = {
  name: "张三",
  address: {
    city: "深圳"
  }
};

const newUser = {
  ...user
};

newUser.name = "李四";
newUser.address.city = "北京";

console.log(user.name);
console.log(user.address.city);
虽然 newUser 和 user 是两个不同的对象，为什么修改 newUser.address.city，可能会影响 user.address.city？因为他俩指向同一个地址
```

user这个对象只有两个属性：

- `name`
- `address`

它们都直接写在 `user` 的大括号里面。

我们把它们称为 **第一层属性**。

**但 address 里面的 city 和 street 是第二层属性**

==...user 做的事情是：==

1. 复制 `user` 第一层的 `name` 属性。
2. 复制 `user` 第一层的 `address` 属性。

name是个基本类型属性：复制它的值。

但是，`address` 的值本身是一个对象。

浅拷贝不会继续创建一个新的 `address` 对象，而是复制它的引用。

```js
const student = {
  name: "小明",
  school: {
    name: "第一中学",
    location: {
      city: "深圳"
    }
  }
};
```

1. `student` 的 `name` 属于第几层？第一层
2. `school` 属于第几层？第一层
3. `school.name` 属于第几层？第二层
4. `school.location.city` 属于第几层？第三层

```js
const student = {
  name: "小明",
  school: {
    name: "第一中学",
    location: {
      city: "深圳"
    }
  }
};

const copy = { ...student };
```

1. `copy.name` 和 `student.name` 是不是相互独立的？相互独立的
2. `copy.school` 和 `student.school` 是不是指向同一个对象？是
3. 修改 `copy.school.name = "第二中学"`，会不会影响 `student.school.name`？不会
4. 修改 `copy.school.location.city = "北京"`，会不会影响 `student.school.location.city`？会影响

**==浅拷贝总结:==**

- 修改第一层的基本类型属性：不会影响原对象。
- 修改第一层引用类型属性内部的内容：会影响原对象。
- 修改嵌套对象里的属性：同样会影响原对象，只要它们仍然共享引用。
- 修改引用对象 = 改变原来那个对象里面的内容。
- 替换引用 = 让变量不再指向原来的对象，而是指向另一个新对象

综合练习题:

```js
const data = {
  count: 10,
  info: {
    age: 20
  }
};

const copy = { ...data };

copy.count = 99;
// 修改引用对象 = 改变原来那个对象里面的内容。
copy.info.age = 30;
// 替换引用 = 让变量不再指向原来的对象，而是指向另一个新对象
copy.info = { age: 40 }; // 因为加{} 所以指向新地址

console.log(data.count); 10
console.log(data.info.age); 40 
console.log(copy.count);99
console.log(copy.info.age); 40
```

==易混点:==

1. 修改两个变量共同指向的对象。
2. 修改其中一个变量保存的引用。

```js
const a = {
  info: {
    age: 20
  }
};

const b = { ...a };
```

a.info ──┐
         ├──→ info 对象 { age: 20 }
b.info ──┘

虽然它们指向同一个对象，但 `a.info` 和 `b.info` 是两个不同对象里的两个属性。**它们保存的引用值相同，但各自独立保存。**

**如果修改共同对象的内容**

```js
b.info.age = 30;
```

你修改的是对象info内部的 age。

a.info ──┐
         ├──→ info 对象 { age: 30 }
b.info ──┘

**如果修改 b.info 保存的引用**

```js
b.info = {
  age: 40
};
```

这次不是修改对象 A。

而是把 `b` 对象里面的 `info` 属性，重新赋值为一个新对象的引用。

```
a.info ─────→ 对象info（age: 30）

b.info ─────→ 对象 info（age: 40）
```



#### **对象深拷贝**

1. **深拷贝的基本概念。**

   **拷贝是创建一个全新的对象，并递归复制原对象内部的嵌套对象和数组，使新对象与原对象之间不共享这些被复制的引用。**

   ```js
   import cloneDeep from "lodash/cloneDeep";
   
   const user = {
     name: "张三",
     address: {
       city: "深圳"
     }
   };
   
   const copy = cloneDeep(user);
   
   copy.name = "李四";
   copy.address.city = "北京";
   
   console.log(user.name);
   console.log(user.address.city);
   
   console.log(copy.name);
   console.log(copy.address.city);
   张三 深圳 李四 北京
   ```

   

2. **浅拷贝与深拷贝的区别。**

3. | 对比           | 浅拷贝         | 深拷贝             |
   | -------------- | -------------- | ------------------ |
   | 创建新对象     | 是             | 是                 |
   | 第一层基本类型 | 独立           | 独立               |
   | 嵌套对象       | 可能共享引用   | 递归复制，彼此独立 |
   | 修改嵌套对象   | 可能影响原对象 | 不影响原对象       |

4. 深拷贝会复制嵌套对象。

5. 深拷贝后的对象之间不共享被复制的嵌套对象引用。

浅拷贝和深拷贝并不是谁一定更好。

- 只需要复制第一层属性时，`{ ...obj }` 通常就够了。
- 需要复制嵌套数据，且不希望修改影响原对象时，可以考虑 `cloneDeep()`



#### 数组解构,浅拷贝

数组也可以解构，但它和对象解构有一个重要区别：

- 对象解构：根据属性名提取值。
- 数组解构：根据位置提取值。

```js
const fruits = ["苹果", "香蕉", "橘子"];

const [a, b, c] = fruits;

console.log(a); // 苹果
console.log(b); // 香蕉
console.log(c); // 橘子
```

```js
const [a, b, c] = fruits;
```

相当于：

```js
const a = fruits[0];
const b = fruits[1];
const c = fruits[2];
```

**只提取需要的元素**, 使用空位跳过不需要的元素。使用空位跳过不需要的元素。

```js
const fruits = ["苹果", "香蕉", "橘子", "葡萄"];

const [first, , third] = fruits;

console.log(first);
console.log(third);
苹果
橘子
```

中间的空位表示跳过第二个元素

```js
const products = ["手机", "电脑", "平板", "耳机"];

const [a, , b, c] = products;

console.log(a);
console.log(b);
console.log(c);
console.log(products);
1. 四个输出分别是什么？手机 平板 耳机 
2. 为什么 b 是什么值，而不是第二个元素？b是平板 ab之前有个空位表示跳过,
3. 数组 products 本身有没有发生变化？
  没变化
```

**数组解构默认值**

**数组解构的默认值，只有在对应位置的值是 undefined 时才会生效。**

```js
const fruits = ["苹果"];

const [a, b = "香蕉"] = fruits;

console.log(a);
console.log(b);
1. a 输出什么？苹果
2. b 输出什么？香蕉
3. 为什么 b 会得到这个结果？b设置了默认值啊
```



```js
const data = ["手机", undefined, null];

const [a, b = "电脑", c = "平板"] = data;

console.log(a);手机
console.log(b);电脑
console.log(c);null
```

**使用数组解构交换两个变量的值**。

传统交换两个变量的值是需要第三个值

使用数组解构交换:

```js
let a = "苹果";
let b = "香蕉";

[a, b] = [b, a]; //这里是解构赋值，不是声明新变量，所以左边不需要写 let 或 const。

console.log(a);
console.log(b);
```

**数组解构的剩余元素（...）**

`...rest` 可以接收剩余的所有元素。

- 收集剩余数组元素

- 剩余元素必须位于解构结构的最后, 收集到一个新数组里

```js
const numbers = [10, 20, 30, 40, 50];

const [a, b, ...rest] = numbers;
console.log(a);    // 10
console.log(b);    // 20
console.log(rest); // [30, 40, 50]
```



```js
const products = ["手机", "电脑", "平板", "耳机", "键盘"];

const [first, ...others] = products;

console.log(first);手机
console.log(others);["电脑", "平板", "耳机", "键盘"] 
console.log(products); ["手机", "电脑", "平板", "耳机", "键盘"];
```

**数组扩展运算符**

- 解构中的 `...`：收集剩余元素。
- 普通数组中的 `...`：展开数组元素。

 数组扩展运算符

**本质: ...fruits会把数组中的元素逐个展开。**

```js
const fruits = ["苹果", "香蕉", "橘子"];

console.log(...fruits); 苹果 香蕉 橘子
```

**使用扩展运算符合并数组**

两个数组分别展开，然后放进一个新的数组中。不影响原数组

注意：`arr1` 和 `arr2` 本身都没有改变。

```js
const arr1 = [1, 2, 3];
const arr2 = [4, 5, 6];

const result = [...arr1, ...arr2];

console.log(result); //[1, 2, 3, 4, 5, 6]
```



```js
const a = [10, 20];
const b = [30, 40];

const c = [...a, 100, ...b];

console.log(c);[10, 20, 100, 30, 40]
console.log(a);[10, 20]
console.log(b);[30, 40]
c 和 a   不是同一个数组
```

```js
const arr1 = [10, 20, 30];

const arr2 = [...arr1];

arr2[0] = 999;

console.log(arr1); [10, 20, 30]
console.log(arr2);[999, 20, 30]
```

**数组浅拷贝**

...arr1创建了一个新数组，但是**没有复制数组里面的对象**。

**它复制的是对象的引用。**

- **创建新的最外层数组。**
- 基本类型元素复制值。
- 引用类型元素复制引用。
- 修改共享对象内部属性，会影响两个数组看到的内容。
- 替换其中一个数组的元素，不会改变另一个数组对应位置的引用。

```js
const arr1 = [
  { name: "苹果" },
  { name: "香蕉" }
];

const arr2 = [...arr1];

arr2[0].name = "橘子";


console.log(arr1[0].name); // 橘子
console.log(arr2[0].name); // 橘子
```

替换 arr2 中的元素

现在换一种操作：

```
arr2[0] = { name: "橘子" };
```

这句话不是修改原来的对象，而是：

**让 arr2 的第一个位置，改为指向一个全新的对象。**

arr1 ──→ [ 引用A ] ──→ { name: "苹果" }

arr2 ──→ [ 引用B ] ──→ { name: "橘子" }

**综合题**

```js
const arr1 = [
  10,
  { name: "苹果", price: 5 },
  { name: "香蕉", price: 3 }
];

const arr2 = [...arr1];

// 操作一
arr2[0] = 100;

// 操作二
arr2[1].price = 8;

// 操作三
arr2[2] = { name: "橘子", price: 6 };

console.log(arr1);
console.log(arr2);
1. arr1 最终是什么？[
  10,
  { name: "苹果", price: 8 },
  { name: "香蕉", price: 3 }
];
2. arr2 最终是什么？[
  100,
  { name: "苹果", price: 8 },
  { name: "橘子", price: 6 }
];
3. 为什么操作一不会影响 arr1？为因为是基本类型
4. 为什么操作二会影响 arr1？因为是引用类型指向相同地址
5. 为什么操作三不会影响 arr1？替换成一个新的对象 地址就不同了啊 
```

#### **数组深拷贝——Lodash 的 cloneDeep**

**原理: 创建新的外层数组。修改任何一层，都不影响原数组。**

 **Lodash 提供的 `cloneDeep()` 实现深拷贝**

```js
import cloneDeep from "lodash/cloneDeep";

const arr2 = cloneDeep(arr1);
```

- `cloneDeep`：深拷贝函数。
- `arr1`：需要复制的数据。
- `arr2`：复制出来的新数据

```js
const arr1 = [
  {
    name: "苹果",
    detail: {
      color: "红色"
    }
  }
];

const arr2 = cloneDeep(arr1);

arr2[0].name = "香蕉";
arr2[0].detail.color = "黄色";
1. arr1[0].name 是什么？苹果
2. arr1[0].detail.color 是什么？红色
3. arr2[0].name 是什么？香蕉
4. arr2[0].detail.color 是什么？黄色
```

练习:

```js
import cloneDeep from "lodash/cloneDeep";

const arr1 = [
  10,
  {
    name: "苹果",
    detail: {
      price: 5
    }
  }
];

const arr2 = [...arr1];
const arr3 = cloneDeep(arr1);

arr2[1].detail.price = 20;
arr3[1].name = "香蕉";

console.log(arr1);
console.log(arr2);
console.log(arr3);
1. arr1[1].detail.price 最终是多少？20
2. arr2[1].detail.price 最终是多少？20
3. arr3[1].detail.price 最终是多少？5
4. arr1[1].name 最终是什么？苹果
5. arr3[1].name 最终是什么？香蕉
```

练习:

```js
const products = [
  {
    name: "手机",
    price: 5000,
    detail: {
      color: "黑色"
    }
  },
  {
    name: "电脑",
    price: 8000,
    detail: {
      color: "银色"
    }
  }
];

const newProducts = cloneDeep(products)
newProducts[0].price = 4500
newProducts[1].detail.color = '白色'

// 深拷贝 改为浅拷贝 ->const newProducts = [...products];
/*
1. products[0].price 最终是多少？4500
2. products[1].detail.color 最终是什么？白色
3. 为什么这两个修改都会影响原数组？-浅拷贝 引用类型都是指向同一个地址的 products 和 newProducts 是两个不同的数组。
- 但两个数组中的商品对象，指向的是同一个对象。
- 商品对象里面的 detail 对象，也被两个数组共享。
```

练习:

```js
const products = [
  { name: "手机", price: 5000 },
  { name: "电脑", price: 8000 }
];

const newProducts = [...products];

newProducts[0] = {
  name: "平板",
  price: 3000
};
1. products[0].name 是什么？手机
2. newProducts[0].name 是什么？平板
3. 为什么这次修改不会影响原数组？创建了一个新对象，然后让 newProducts[0] 指向这个新对象。所以不受影响
```

练习:

```js
const arr1 = [
  {
    name: "苹果",
    detail: {
      color: "红色"
    }
  },
  {
    name: "香蕉",
    detail: {
      color: "黄色"
    }
  }
];

const arr2 = [...arr1];

arr2[0].name = "橘子";

arr2[1] = {
  name: "西瓜",
  detail: {
    color: "绿色"
  }
};

arr2[0].detail.color = "橙色";
1. arr1[0].name 是什么？橘子
2. arr1[0].detail.color 是什么？橙色
3. arr1[1].name 是什么？香蕉
4. arr1[1].detail.color 是什么？黄色
5. arr2[1].name 是什么？西瓜
最后解释一下：为什么第一个商品的修改影响了原数组，而第二个商品的修改没有影响原数组？arr2 使用浅拷贝 引用类型指向同一个地址, 第二个是重复赋值了一个新的对象 引用地址变了 就不会影响了呗
```

实战:

```js
const products = [
  {
    id: 1,
    name: "手机",
    price: 5000,
    detail: {
      color: "黑色"
    }
  },
  {
    id: 2,
    name: "电脑",
    price: 8000,
    detail: {
      color: "银色"
    }
  },
  {
    id: 3,
    name: "平板",
    price: 3000,
    detail: {
      color: "白色"
    }
  }
];
let cart = cloneDeep(products).map(item=> {
  if(item.name === '手机') {
    return {
      ...item,
      price: 4500
    }
  }
  if(item.name === '电脑') {
    return {
      ...item,
      detail: {
        color: '白色'
      }
    }
  }
  if(item.name === '平板') {
    return {
      name: '手表',
      price: 2000,
      detail: {
        color: '黑色'
    }
  }}
    return item // 不用再加{} 因为clonmeDeep已经深拷贝了
})
console.log(cart)
```

**==看到 ...，想到展开；看到 {...obj} 创建新对象，复制属性或 [...arr]创建新数组复制每一项，想到浅拷贝。==**

练习题:仔细看题

```js
const a = {
  name: "苹果",
  detail: {
    color: "红色"
  }
};

const b = { ...a };

b.name = "香蕉";
b.detail.color = "黄色";
1. a.name 最终是什么？苹果
2. a.detail.color 最终是什么？黄色
3. 为什么两个结果不同？因为 ...浅拷贝对象 里面的引用类型复制的是引用 导致指向统一地址 一个变了另一个对象也受影响
```

练习2:

```js
const a = {
  name: "苹果",
  detail: {
    color: "红色"
  }
};

const b = { ...a };

b.detail = {
  color: "黄色"
};
1. a.detail.color 最终是什么？红色
2. b.detail.color 最终是什么？黄色
3. 这次为什么和上一题的结果不一样？因为 b.detail 赋值了一个新对象, 地址就变了 影响不到a.detail
```

练习3:

==第四点后面有点错误==

```js
const a = {
  name: "苹果",
  detail: {
    color: "红色",
    info: {
      origin: "山东"
    }
  }
};

const b = {
  ...a,
  detail: {
    ...a.detail
  }
};

b.name = "香蕉";
b.detail.color = "黄色";
b.detail.info.origin = "陕西";

1. a.name 最终是什么？香蕉
2. a.detail.color 最终是什么？黄色
3. a.detail.info.origin 最终是什么？ 陕西 
4. 为什么会出现这样的结果？
```



第五题:

```js
const products = [
  {
    name: "苹果",
    detail: {
      color: "红色"
    }
  },
  {
    name: "香蕉",
    detail: {
      color: "黄色"
    }
  }
];

const newProducts = products.map(item => ({
  ...item,
  detail: {
    ...item.detail
  }
}));

newProducts[0].name = "橘子";
newProducts[0].detail.color = "橙色";
newProducts[1].detail.color = "绿色";
1. products[0].name 是什么？苹果
2. products[0].detail.color 是什么？橙色 
3. products[1].detail.color 是什么？绿色
4. 为什么？
这次不要只给结果，试着解释 map()、...item 和 ...item.detail 分别做了什么。虽然生成一个新对象, 对象里面对item进行浅拷贝也就是说此时detail对象的引用是共享的, 然后他有建一个个属性, 是个新对象 新对象不是指向旧的 detail 对象，而是把旧 detail 的属性复制到一个新对象里。
```



```js

```

==展开属性和复制引用混了==

展开运算符：创建新对象，复制属性

**直接赋值引用：复制引用，不创建新对象。**

`**map() 返回的新数组不代表里面所有对象都独立, 这里只创建了新数组，数组里的对象仍然是原来的对象, 修改可能会影响原数组(那就是用CloneDeep)**

```js
const products = [{
  name: "苹果",
  detail: {
    color: "红色",
    info: {
      origin: "山东"
    }
  }
}];

const newProducts = products.map(item => ({
  ...item,
  detail: {
    ...item.detail
  }
}));

newProducts[0].detail.info.origin = "陕西";
1. products[0].detail.color 最终是什么？红色
2. products[0].detail.info.origin 最终是什么？陕西
3. 为什么 color 和 info.origin 的结果不同？newProducts 里面的detail进行浅拷贝创建了一个新对象detail info 是指向produect的info地址 所以products[0].detail.info.origin是陕西 
```

第六题:

```js
const products = [
  {
    name: "苹果",
    detail: {
      color: "红色",
      info: {
        origin: "山东"
      }
    }
  }
];

const newProducts = products.map(item => ({
  ...item, //创建新的商品对象，但内部的 detail 暂时仍然共享引用。
  detail: {
    ...item.detail, // 创建新的 detail 对象，复制 color 和 info 属性。此时 info 仍然共享引用。
    info: {
      ...item.detail.info // 再次创建新的 info 对象。此时最深层的 info 也独立了。

    }
  }
}));

newProducts[0].detail.info.origin = "陕西";
1. products[0].detail.info.origin 最终是什么？山东
2. 这次为什么不会影响原数组？首先newProducts浅拷贝item item里面的内容都一次展开到新对象里, 引用类型复制的是地址, 然后又有一个detail属性 特也是浅拷贝item.detail 展开后就是color, info引用类型地址共享, 然后又有一个info 会把刚才的info替换掉, 此时 info对象浅拷贝detail.info 就是把他的第一层展开进行复制  到一个新对象里面 此时 info与product里面的info地址就不同了 所以你改 newProduct的info 原数组没有影响
3. 这段代码一共创建了几个新对象？（不算原来已经存在的对象） 一共创建了 3个吧
```

实际业务代码。修改商品购物车

```js
const products = [
  {
    id: 1,
    name: "手机",
    price: 5000,
    detail: {
      color: "黑色",
      info: {
        brand: "苹果",
        origin: "中国"
      }
    }
  },
  {
    id: 2,
    name: "电脑",
    price: 8000,
    detail: {
      color: "银色",
      info: {
        brand: "联想",
        origin: "中国"
      }
    }
  },
  {
    id: 3,
    name: "平板",
    price: 3000,
    detail: {
      color: "白色",
      info: {
        brand: "华为",
        origin: "中国"
      }
    }
  }
];
const cart = products.map(item => {
  if (item.name === "手机") {
    return {
      ...item,
      price: 4500,
        detail: {
        ...item.detail,
        info: {
          ...item.detail.info,
        }
      }

    }
  } else if (item.name === "电脑") {
    return {
      ...item,
      detail: {
        ...item.detail,
        color: "白色",
        info: {
          ...item.detail.info,
        }
      },
    }
  } else if (item.name === "平板") {
    return {
      ...item,
      name: "手表",
      price: 2000,
      detail: {
        ...item.detail,
        color: "黑色",
        info: {
          ...item.detail.info,
        }
      }
    }
  }
  else{
    return {
      ...item, 
      detail: {
      ...item.detail,
      info: {
        ...item.detail.info,
      }
    }
    }
  }
})

console.log(cart);
console.log(products);
```

**任务要求**

创建一个新的购物车数组 `cart`，完成以下操作：

1. 手机价格修改为 4500。
2. 电脑颜色修改为白色。
3. 平板替换成手表，价格 2000，颜色黑色，品牌华为，产地中国。
4. 不能影响原来的 `products` 数组。
5. 新数组中的商品对象、detail 对象、info 对象都必须与原数组相互独立。

**额外要求**

- 使用 `map()`。
- 使用扩展运算符。
- 不允许使用 `cloneDeep()`。
- 不允许直接修改原数组。

练习:

```js
  const products = [
    {
      id: 1,
      name: "手机",
      price: 5000,
      stock: 20,
      detail: {
        color: "黑色",
        info: {
          brand: "苹果",
          origin: "中国"
        }
      }
    },
    {
      id: 2,
      name: "电脑",
      price: 8000,
      stock: 10,
      detail: {
        color: "银色",
        info: {
          brand: "联想",
          origin: "中国"
        }
      }
    },
    {
      id: 3,
      name: "平板",
      price: 3000,
      stock: 15,
      detail: {
        color: "白色",
        info: {
          brand: "华为",
          origin: "中国"
        }
      }
    }
  ];

  const newProducts = products.map(item => {
    if (item.name === "手机") {
      return {
        ...item,
        price: item.price - 500,
        detail: {
          ...item.detail,
          info: {
            ...item.detail.info,
          }
        }
      }
    } else if (item.name === "电脑") {
      return {
        ...item,
        stock: item.stock + 5,
        detail: {
          ...item.detail,
          info: {
            ...item.detail.info,
          }
        }
      }
    } else if (item.name === "平板") {
      return {
        ...item,
        name: "手表",
        price: 2000,
        stock: 30,
        detail: {
          ...item.detail,
          color: "黑色",
          info: {
            ...item.detail.info,
          }
        }
      }
    } else {
      return {
        ...item, detail: {
          ...item.detail,
          info: {
            ...item.detail.info,
          }
        }
      };
    }
})
console.log(newProducts);
console.log(products)
1. 为什么选择 map()？
2. 为什么每一层都需要考虑是否创建新对象？
3. 如果以后商品增加了一个 weight 属性，你的代码能否自动保留它？
```

**任务要求**

创建一个新的数组 `newProducts`：

1. 手机降价 500 元。
2. 电脑库存增加 5 件。
3. 平板替换为手表：
   - 名称：手表
   - 价格：2000
   - 库存：30
   - 颜色：黑色
   - 品牌：华为
   - 产地：中国
4. 原数组不能受到任何影响。
5. 新数组中每个商品的三层对象必须完全独立。
6. 必须使用 `map()` 和扩展运算符。
7. 不允许使用 `cloneDeep()`。



**filter**

**从数组中筛选出符合条件的元素，组成一个新数组。不会改变原数组**

1. `filter()` 会遍历原数组。
2. 回调函数需要返回一个判断结果。

```js
const products = [
  { name: "手机", price: 5000 },
  { name: "电脑", price: 8000 },
  { name: "平板", price: 3000 },
  { name: "耳机", price: 500 }
];
```

现在有一个需求：

找出价格大于 3000 元的商品。

我们可以使用 `filter()`：

```js
const result = products.filter(item => {
  return item.price > 3000;
});

console.log(result);
[
  { name: "手机", price: 5000 },
  { name: "电脑", price: 8000 }
]
```

你可以把它理解成一个筛选器：

1. 第一次拿到手机，判断 `5000 > 3000`，符合，留下。
2. 第二次拿到电脑，判断 `8000 > 3000`，符合，留下。
3. 第三次拿到平板，判断 `3000 > 3000`，不符合，丢弃。
4. 第四次拿到耳机，判断 `500 > 3000`，不符合，丢弃。

最后返回一个新数组。

```js
const numbers = [1, 2, 3, 4, 5, 6];

const result = numbers.filter(item => {
  return item % 2 === 0;
});
1. result 最终是什么？ [2,4,6]
2. numbers 会不会发生变化？不会
3. 为什么？filter生成新数组 不会改变原数组
```

`filter()` 虽然创建了新数组，但如果数组里面是对象，**新数组和原数组中的对象仍然共享引用**。

```js
const users = [
  { name: "张三", age: 20 },
  { name: "李四", age: 17 }
];

const result = users.filter(item => item.age >= 18);

result[0].name = "王五";

console.log(users[0].name); // 王五
```

**实战一：商品筛选**

```js
const products = [
  { id: 1, name: "手机", price: 5000, stock: 20 },
  { id: 2, name: "电脑", price: 8000, stock: 5 },
  { id: 3, name: "平板", price: 3000, stock: 15 },
  { id: 4, name: "耳机", price: 500, stock: 0 },
  { id: 5, name: "手表", price: 2000, stock: 30 }
];
let result = products.filter(item => {
  if(item.price >= 2000 && item.stock > 10) {
    return item;
}})
console.log(result);
1. 你筛选出了哪些商品？手机平板手表
2. 原数组会不会改变？不会
3. 为什么两个条件要同时成立？
```

**业务需求**

筛选出满足以下两个条件的商品：

1. 价格大于等于 2000 元。
2. 库存大于 10 件。

将筛选结果保存到 `result` 中。

**实战二：筛选库存不足的商品**

```js
const products = [
  { id: 1, name: "手机", price: 5000, stock: 20 },
  { id: 2, name: "电脑", price: 8000, stock: 5 },
  { id: 3, name: "平板", price: 3000, stock: 15 },
  { id: 4, name: "耳机", price: 500, stock: 0 },
  { id: 5, name: "手表", price: 2000, stock: 30 }
];

let lowStockProducts = products.filter(item => {
  return item.stock < 10;
})
console.log(lowStockProducts);
```



**实战三：筛选并提取商品名称**, **filtermap都可以链式调用**

第一步：筛选出价格大于等于 2000 元的商品。

第二步：只提取这些商品的名称，组成一个新数组。

```js
const products = [
  { id: 1, name: "手机", price: 5000, stock: 20 },
  { id: 2, name: "电脑", price: 8000, stock: 5 },
  { id: 3, name: "平板", price: 3000, stock: 15 },
  { id: 4, name: "耳机", price: 500, stock: 0 },
  { id: 5, name: "手表", price: 2000, stock: 30 }
];
let names = []
let result = products.filter(item => {
  return item.price >= 2000
}).forEach(item => {
  names.push(item.name);
})
console.log(names);
```

**实战四：订单筛选与数据提取**, **先筛选，再转换**

**业务需求**

我们要生成一份已支付订单的商品清单。

要求：

1. 只保留 `status === "已支付"` 的订单。
2. 只提取商品名称和价格。
3. 最终生成一个新数组 `result`。
4. 不允许修改原数组。

最终结果应该是：

```
[
  { product: "手机", price: 5000 },
  { product: "平板", price: 3000 },
  { product: "手表", price: 2000 }
]
```

```js
const orders = [
  { id: 101, product: "手机", price: 5000, status: "已支付" },
  { id: 102, product: "电脑", price: 8000, status: "未支付" },
  { id: 103, product: "平板", price: 3000, status: "已支付" },
  { id: 104, product: "耳机", price: 500, status: "已取消" },
  { id: 105, product: "手表", price: 2000, status: "已支付" }
];
let result = orders.filter(item=> {
  return item.status === "已支付"
}).map(item => {
  return {
    product: item.product,
    price: item.price
  }
})
console.log(result);

```

**reduce**

- **filter()：筛选元素。**
- **`map()`：转换元素。**
- **`reduce()`：把数组中的多个元素逐步汇总成一个结果。**

现在要求：计算数组中所有数字的总和。

```js
const numbers = [10, 20, 30, 40];
let sum = 0;

numbers.forEach(item => {
  sum += item;
});

console.log(sum); // 100
```

现在我们使用 `reduce()` 实现同样的功能：

```js
const sum = numbers.reduce((total, item) => {
  return total + item;
}, 0);

console.log(sum); // 100
```

**理解 reduce() 的两个核心参数**

| 参数  | 含义                         |
| ----- | ---------------------------- |
| total | 累计值，保存上一次计算的结果 |
| item  | 当前遍历到的数组元素         |

最后的 `0` 是初始累计值。

你可以暂时把它理解成：

**有初始值: reduce() 拿着一个累计值，依次处理数组中的每个元素，最终得到一个结果。**

当 `reduce()` **没有提供初始值**时，有一个特殊规则：

**无初始值: 数组第一个元素直接作为初始的 total，不会参与第一次回调。**

```js
const numbers = [5, 10, 15];

const result = numbers.reduce((total, item) => {
  return total + item;
});
```

| 轮次  | total | item | 返回结果 |
| ----- | ----- | ---- | -------- |
| 第1次 | 5     | 10   | 15       |
| 第2次 | 15    | 15   | 30       |

- `total` 第一次是 `5`。
- `item` 第一次是 `10`。
- 第一个元素 `5` 没有参与回调，而是直接作为初始累计值。

练习:求总和

```js
const prices = [100, 200, 300, 400];
let sum = prices.reduce((total,item)=> {
    return total + item
},0)
```

**使用 reduce() 计算购物车所有商品的总价。**

```js
const cart = [
  { name: "手机", price: 5000 },
  { name: "电脑", price: 8000 },
  { name: "耳机", price: 500 }
];
let sum = cart.reduce((total, item)=> {
    return total += item.price
},0)
```

| 轮次  | total | item.price | 返回结果 |
| ----- | ----- | ---------- | -------- |
| 第1次 | 0     | 5000       | 5000     |
| 第2次 | 5000  | 8000       | 13000    |
| 第3次 | 13000 | 500        | 13500    |

```js
简写: return total + item.price;
```

因为 `reduce()` 会把 `return` 返回的结果自动交给下一轮的 `total`。

**不需要你手动修改 total，reduce 会负责传递累计结果。**

**计算购物车的总金额。**

```js
const cart = [
  { name: "手机", price: 5000, quantity: 2 },
  { name: "电脑", price: 8000, quantity: 1 },
  { name: "耳机", price: 500, quantity: 3 }
];

let sum = cart.reduce((total, item)=> {
    return total + item.price * item.quantity
}, 0)
```

| 轮次    | total（累计值） | item.price × item.quantity | 新的 total |
| ------- | --------------- | -------------------------- | ---------- |
| 初始值  | 0               | —                          | 0          |
| 第 1 轮 | 0               | 5000 × 2 = 10000           | 10000      |
| 第 2 轮 | 10000           | 8000 × 1 = 8000            | 18000      |
| 第 3 轮 | 18000           | 500 × 3 = 1500             | 19500      |

练习:

```js
const products = [
    { name: "手机", price: 5000 },
    { name: "电脑", price: 8000 }
];

const result = products.map(item => {
    return item;
});

result[0].price = 1000;

console.log(products[0].price);
你认为最后输出多少？更重要的是，解释为什么。1000 虽然map生成最新数组, 但是里面是对象 map遍历的时候 对象的的引用地址与product的对象引用地址相同 所以 输出1000
```

## **第九章JavaScript 异步编程进阶——Promise、async/await。**

#### **同步与异步**

**1. 什么是同步？**

同步就是：**上一件事情执行完毕，才执行下一件事情。**

```js
console.log("第一步");

console.log("第二步");

console.log("第三步");
第一步
第二步
第三步
代码按照顺序执行。
```

### 2. 什么是异步？

异步就是：**某些任务不会阻塞后续代码的执行，而是在适当的时候再执行。**

```js
console.log("第一步");

setTimeout(() => {
    console.log("第二步");
}, 2000);

console.log("第三步");
第一步
第三步
第二步
```

1. 执行第一条 `console.log`。
2. 遇到 `setTimeout`，安排一个延迟执行的任务。
3. 不等待两秒，继续执行第三条 `console.l`

 **练习:**

```js
console.log("A");

setTimeout(() => {
    console.log("B");
}, 0);

console.log("C");

setTimeout(() => {
    console.log("D");
}, 0);

console.log("E");
1. 最终输出顺序是什么？ACEBD
2. 为什么 setTimeout 设置为 0，里面的代码也没有立即执行？setTimeout  就是延时异步请求 这道题他放在了宏任务里面 同步任务执行完才会执行它
```

- 宏任务（Macrotask）
- 任务队列
- 事件循环（Event Loop）

```js
console.log("A");

setTimeout(() => {
    console.log("B");
}, 0);

Promise.resolve().then(() => {
    console.log("C");
});

console.log("D");
1. 最终输出顺序是什么？ADCB
2. 为什么 C 会在 B 前面？then的回调函数是微任务 我们的事件循环是先执行 同步 在执行微任务 微任务执行完 在执行宏任务`
```

**事件循环的顺序**

执行同步代码
      ↓
清空微任务队列
      ↓
执行一个宏任务
      ↓
清空微任务队列
      ↓
执行下一个宏任务
      ↓
循环往复

==事件循环顺序答错了==

```js
console.log("A");

setTimeout(() => {
    console.log("B");

    Promise.resolve().then(() => {
        console.log("C");
    });
}, 0);

Promise.resolve().then(() => {
    console.log("D");

    setTimeout(() => {
        console.log("E");
    }, 0);
});

console.log("F");
AFDBEC 正确答案是 A → F → D → B → C → E。
```

**宏任务执行过程中产生的微任务，什么时候执行？**

1. 宏任务可以产生微任务。
2. 微任务可以产生宏任务。
3. 每执行完一个宏任务，都要先清空微任务队列。
4. 微任务队列中的任务执行过程中，如果又产生新的微任务，也要继续执行，直到微任务队列清空。

宏任务 B 开始执行
       ↓
执行 console.log("B")  ← 同步代码
       ↓
遇到 Promise.then()
       ↓
把 C 放入微任务队列
       ↓
宏任务 B 执行完毕
       ↓
执行微任务 C



#### ==**Promise**== 

**一、什么是回调地狱？**

假设我们有三个异步任务：

1. 获取用户信息。
2. 根据用户信息获取订单。
3. 根据订单获取商品详情。

如果使用回调函数，可能会写成这样：

```js
getUser(function(user) {
    getOrders(user.id, function(orders) {
        getGoods(orders[0].id, function(goods) {
            console.log(goods);
        });
    });
});
```

回调函数一层套一层，代码越来越向右缩进。

这就是常说的**回调地狱（Callback Hell）**。

**二、Promise 解决了什么？**

Promise 可以让异步任务通过 `.then()` 链式组织：

Promise 并不是让异步任务变成同步任务。

它仍然是异步的，只是让我们更容易管理异步任务。

```js
getUser()
    .then(user => {
        return getOrders(user.id);
    })
    .then(orders => {
        return getGoods(orders[0].id);
    })
    .then(goods => {
        console.log(goods);
    });
```

**认识promise**

Promise 本身是一个对象，用来管理异步操作的结果, 想成一种结构。

- `resolve()`：表示成功。
- `reject()`：表示失败。

| 状态        | 含义   |
| ----------- | ------ |
| `pending`   | 等待中 |
| `fulfilled` | 已成功 |
| `rejected`  | 已失败 |

注意：Promise 的状态一旦从 `pending` 变成成功或失败，就不能再改变。

```js
const promise = new Promise((resolve, reject) => {
    resolve("请求成功");
});
```

这里先认识三个东西：

1. ==new Promise()`：创建一个 Promise 对象。==
2. `resolve`：成功时调用。
3. `reject`：失败时调用。
4.  Promise 创建时，里面的代码是同步执行
5. 立即执行 (除非里面有异步和延时)

```js
const promise = new Promise((resolve, reject) => {
    console.log("开始请求");

    resolve("请求成功");

    console.log("请求结束");
});

console.log("外部代码");
1. 最终输出顺序是什么？开始请求 请求成功 请求结束 外部代码 正确的是(开始请求 请求结束 外部代码)
2. Promise 创建时，里面的代码是同步执行还是异步执行？同步的吧
```

1. 创建 Promise。
2. Promise 构造函数中的执行器函数立即执行。
3. 输出「开始请求」。
4. 调用 `resolve("请求成功")`，Promise 状态变成 fulfilled。
5. 继续执行，输出「请求结束」。
6. Promise 创建完成，执行外部代码，输出「外部代码」。

**Promise 本身不代表异步执行，Promise 构造函数中的代码也不会自动变成异步代码。**

**Promise 不会自动帮你制造异步操作。 真正执行异步工作的，是网络请求、定时器等具体,当异步操作完成时，可以通过 `resolve()` 或 `reject()` 通知 Promise，再通过 `.then()` 或 `.catch()` 处理结果。**

它负责记录异步操作的结果：

创建 Promise
     ↓
  pending
  等待结果
     ↓
异步操作完成
     ↓
  ┌───────────┐
  ↓           ↓
成功         失败
resolve     reject
  ↓           ↓
fulfilled   rejected

```js
const promise = new Promise((resolve, reject) => {
    console.log("A");
    resolve();
    console.log("B");
});

promise.then(() => {
    console.log("C");
});

console.log("D");
A → B → D → C
```

**resolve() 传递的数据，如何被 .then() 接收？**

```js
const promise = new Promise((resolve, reject) => {
    resolve("学习 JavaScript");
});

promise.then((result) => {
    console.log(result);
});
```

- `resolve("学习 JavaScript")`：告诉 Promise，成功结果是 `"学习 JavaScript"`。
- `.then((result) => {})`：接收这个成功结果。
- `result`：接收到的值。

注意：`result` 只是一个形参名称，你也可以叫它 `data`、`value`，名字可以自己决定。

**同一个 Promise 可以注册多个 .then()，它们都会接收到同一个成功结果。**

**每调用一次 then()，就会返回一个新的 Promise。**

```js
const promise = new Promise((resolve, reject) => {
    resolve(100);
});

promise.then((result) => {
    console.log(result + 50);
});

promise.then((result) => {
    console.log(result * 2);
});
1. 最终会输出什么？150 100
2. 两个 .then() 接收到的 result 分别是多少？100
3. 为什么两个 .then() 都能接收到 100？因为都是从resolve()里面接收的值
```

```js
const promise = new Promise((resolve, reject) => {
    resolve(100);
});

promise.then((result) => {
    return result + 50;
});

promise.then((result) => {
    console.log(result);
});
100
```

**调用 .then() 会返回一个新的 Promise(处理数据的)。**

- `return 150`：决定新 Promise 成功时的结果。
- `return` 不会修改原来的 Promise。
- 新 Promise 可以继续调用 `.then()`。
- 没有显式 return 时，回调返回 `undefined`。

**then结果画图**

Promise
成功结果：100
     |
     ↓
   then()
     |
  result = 100
     |
  return 150
     |
     ↓
 新 Promise
 成功结果：150

**连续then链式调用**

```js
const promise = new Promise((resolve) => {
    resolve(10);
});

promise
    .then((result) => {
        return result + 5;
    })
    .then((result) => {
        return result * 2;
    })
    .then((result) => {
        console.log(result);
    });
这里还有一个细节：最后一个 .then() 没有写 return，因此它返回的新 Promise 成功结果是 undefined。

这个细节暂时记住即可，后
练习：先不要运行代码，回答三个问题。
1. 第一个 .then() 接收到多少？10
2. 第二个 .then() 接收到多少？ 15
3. 最终输出多少？30
```



```js
const promise = new Promise((resolve) => {
    resolve(5);
});

promise
    .then((result) => {
        console.log("A", result);
        return result + 5;
    })
    .then((result) => {
        console.log("B", result);
        return result + 10;
    })
    .then((result) => {
        console.log("C", result);
    });
1. A、B、C 分别输出什么？5 10 20
2. 每个 .then() 接收到的 result 分别是多少？5 10 20
```



```js
const promise = new Promise((resolve) => {
    resolve(10);
});

promise
    .then((result) => {
        return result + 5;
    })
    .then((result) => {
        console.log(result);
    })
    .then((result) => {
        console.log(result);
    });
第三个 .then() 接收到的 result 是多少？为什么？  undefined
```

**但如果 `return` 返回的不是数字，而是另一个 Promise 对象呢？**

```js
const promise = new Promise((resolve) => {
    resolve(100);
});

promise
    .then((result) => {
        return new Promise((resolve) => {
            resolve(result + 50);
        });
    })
    .then((result) => {
        console.log(result);
    });
```

主要来看这一步:

1. `result` 接收到 `100`。
2. `result + 50` 得到 `150`。
3. 创建了一个新的 Promise(不直接把整个Promise塞进下一个then里, 而是自动解包等到他resolve() 然后把值给到下一个then)。
4. 新 Promise 通过 `resolve(150)` 成功。

| then 回调中的 return | 下一个 then 接收到什么                    |
| -------------------- | ----------------------------------------- |
| `return 150`         | `150`                                     |
| `return Promise`     | 等待这个 Promise 成功，再接收它的成功结果 |
| 没有 return          | `undefined`                               |

```js
const promise = new Promise((resolve) => {
    resolve(10);
});

promise
    .then((result) => {
        return new Promise((resolve) => {
            resolve(result * 2);
        });
    })
    .then((result) => {
        return result + 5;
    })
    .then((result) => {
        console.log(result);
    });
1. 第一个 .then() 接收到多少？10
2. 第一个 .then() 返回的 Promise，成功结果是多少？20
3. 第二个 .then() 接收到多少？20
4. 最终输出多少？25
```

综合测试:

```js
const promise = new Promise((resolve) => {
    resolve(5);
});

promise
    .then((result) => {
        console.log("A:", result);
        return result * 2;
    })
    .then((result) => {
        console.log("B:", result);

        return new Promise((resolve) => {
            resolve(result + 10);
        });
    })
    .then((result) => {
        console.log("C:", result);
        return result * 2;
    })
    .then((result) => {
        console.log("D:", result);
    });
1. A、B、C、D 分别输出什么？5 10 20 40
2. 每个 .then() 接收到的 result 分别是多少？5 10 20 40
```



2.解释 Promise 链式调用的数据传递过程。`resolve(value)` 会让 Promise 成功，并将 `value` 作为成功结果 then拿到结果进行下一步处理 then 里面的return 是给下一个链式调用then成功的值

3.解释 Promise 链式调用的数据传递过程。`resolve(value)` 会让 Promise 成功，并将 `value` 作为成功结果 第一个then拿到结果进行处理 return 这个值作为下一个then接受的结果如果then里面还有new Promise 那么就会先执行这个Promise 拿到resolve (X) 把这个X 作为成功结果 给到下一个then



##### **Promise 的失败处理**

**当 Promise 失败时，如何捕获错误？**

网络请求失败、服务器报错、数据读取失败。这时候就需要 `reject()` 和 `catch()`。

它和 `.then()` 一起构成 Promise 成功与失败的处理体系。

```js
const promise = new Promise((resolve, reject) => {
    reject("请求失败");
});
```

这里发生了什么？

1. 创建 Promise，初始状态是 `pending`。
2. 执行 `reject("请求失败")`。
3. Promise 状态变成 `rejected`。
4. `"请求失败"` 成为失败原因。

注意：`reject()` 和 `resolve()` 一样，都只是通知 Promise 状态和结果，并不会自动打印内容。

**使用 catch() 接收失败结果**

**reject() 只改变 Promise 的状态，不会像 return 一样终止当前函数。**

**catch() 也会返回一个新的 Promise。**

```js
const promise = new Promise((resolve, reject) => {
    reject("请求失败");
});

promise.catch((error) => {
    console.log(error);
});
```

练习:

```js
const promise = new Promise((resolve, reject) => {
    console.log("A");

    reject("请求失败");

    console.log("B");
});

promise.catch((error) => {
    console.log("C", error);
});

console.log("D");
1. 最终输出顺序是什么？ABDC
2. 为什么调用 reject() 后，console.log("B") 仍然会执行？失败并不耽误后续代码的执行吧
catch() 中的 error 接收到什么？错误原因也就是"请求失败"
```

补充一个重要细节：

`then()` 也可以接收第二个参数处理失败：

```js
promise.then(
    (result) => {
        console.log("成功", result);
    },
    (error) => {
        console.log("失败", error);
    }
);
```

但我们目前先重点使用 `.then()` 和 `.catch()` 分开处理。

```js
const promise = new Promise((resolve, reject) => {
    reject("错误 A");
});

promise
    .then((result) => {
        console.log("B", result);
        return 100;
    })
    .then((result) => {
        console.log("C", result);
    })
    .catch((error) => {
        console.log("D", error);
    });
1. B 会输出吗？不会
2. C 会输出吗？不会
3. D 会输出什么？会
```

**Promise 处于 rejected 状态时，成功回调不会执行，失败原因会继续向后传递，直到遇到能够处理它的失败处理函数。**

**Promise 的状态不可逆，说的是单个 Promise 对象，而不是整条 Promise 链。**

**catch() 处理错误后，如果正常返回一个值，就可以让后续链条恢复成功。**

**不过，还有一个细节：**

**如果 `catch()` 没有写 `return`，它返回的新 Promise 也会成功，只不过成功结果是 `undefined`。**

```js
const promise = new Promise((resolve, reject) => {
    reject("请求失败");
});

promise
    .catch((error) => {
        console.log(error);
        return 100;
    }) // 新Promise成功
    .then((result) => {
        console.log(result);
    });
1. catch() 会输出什么？请求失败
2. 后面的 .then() 会执行吗？会执行
3. 如果执行，接收到的 result 是多少？100吧
```



**finally() —— 无论成功还是失败，都会执行**

**finally() 不管 Promise 最终成功还是失败，都会执行。**

比如关闭加载动画。

```js
const promise = new Promise((resolve, reject) => {
    resolve("请求成功");
});

promise
    .then((result) => {
        console.log("成功：", result);
    })
    .catch((error) => {
        console.log("失败：", error);
    })
    .finally(() => {
        console.log("请求结束");
    });
成功： 请求成功
请求结束
```

**finally() 会返回新 Promise**

他会保留之前Promise的状态, 他自己return 不会改变结果

有个例外:`

finally()返回 rejected Promise或者抛出错误：也会改变为失败状态。

```js
const promise = new Promise((resolve, reject) => {
    reject("错误 A");
});

promise
    .catch((error) => {
        console.log("B", error);
        return 100;
    })
    .finally(() => {
        console.log("C");
    })
    .then((result) => {
        console.log("D", result);
    });
1. 最终会输出什么？顺序是什么？错误 A C  D undefined 正确应该是B -> 错误 A-> C 100
2. D 接收到的 result 是多少？ undefined 正确应该是 100
```



```js
Promise.reject("错误 B")
    .finally(() => {
        console.log("A");
        return 999;
    })
    .then((result) => {
        console.log("B", result);
    })
    .catch((error) => {
        console.log("C", error);
    });
1. A、B、C 哪些会执行？顺序是什么？A C 错误 B
2. return 999 会不会让后面的 then() 执行？顺序就是Promise 是reject 失败 执行finally 打印A 返回的值 不改变后续的结果 状态依然是失败 执行catch 打印C return 999是finally的返回值 它不影响后续的结果 所以不会让then执行 catch接收到的就是 reject里面的
3. 最终 catch() 接收到什么？错误 B
```



```js
Promise.resolve(100)
    .finally(() => {
        return Promise.reject("清理失败");
    })
    .then((result) => {
        console.log("成功：", result);
    })
    .catch((error) => {
        console.log("失败：", error);
    });

```

失败：清理失败

**原来的失败原因被新的失败原因覆盖。**

```js
Promise.reject("原始错误")
    .finally(() => {
        return Promise.reject("新的错误");
    })
    .catch((error) => {
        console.log(error);
    });

//新的错误
```

**Promise 综合练习**

```js
Promise.resolve(10)
    .then((result) => {
        console.log("A", result);
        return result + 5;
    })
    .then((result) => {
        console.log("B", result);
        throw new Error("错误 C");
    })
    .catch((error) => {
        console.log("C", error.message);
        return 100;
    })
    .finally(() => {
        console.log("D");
        return 999;
    })
    .then((result) => {
        console.log("E", result);
    });
1. 最终输出是什么？顺序是什么？A 10 B 15 C  错误 C D E 100
2. 哪些回调会执行？哪些不会执行 ? 这些回调都会执行
3. 最后一个 then() 接收到的 result 是多少？100
4. 为什么 finally() 中的 return 999 没有改变最终结果？他不改变结果 他只保存之前的状态和结果
```



#### async / await

`async/await` 就是为了让异步代码写起来更接近同步代码。

`async` 是一个关键字，用来声明异步函数。

**==async 函数无论 return 什么值，最终都会返回一个 Promise。==**

`await` 通常写在 `async` 函数内部，用来等待一个 Promise 完成

await 就是把resolve()里面的值拿出来 赋值给新变量

```js
async function test() {
    return 100;
}

const result = test();

console.log(result); return Promise.resolve(100);
```



```js
function getData() {
    return new Promise((resolve) => {
        setTimeout(() => {
            resolve("数据获取成功");
        }, 2000);
    });
}

async function test() {
    const result = await getData();

    console.log(result);
}

test();
```

const result = await getData();的意思是:

1. 调用 `getData()`，得到一个 Promise。
2. 等待这个 Promise 成功完成。
3. 取出它的成功结果。
4. 把结果赋值给 `result`。
5. 继续执行后面的代码。

注意一个关键区别：

const result = getData();

`result` 得到的是 Promise 对象。

```
const result = await getData();
```

`result` 得到的是 Promise 成功后的结果。

```js
async function test() {
    const promise = Promise.resolve(100);

    const result = await promise;

    console.log(result);
}

test();
```

1.创建了一个 Promise 对象 给promise变量。

**2.等待 Promise 成功，然后取出它的成功结果。**

| 写法                     | 作用                                           |
| ------------------------ | ---------------------------------------------- |
| `new Promise()`          | 手动创建 Promise，通过 resolve/reject 决定状态 |
| `Promise.resolve(100)`   | 直接创建一个成功的 Promise，结果为 100         |
| `Promise.reject("错误")` | 直接创建一个失败的 Promise，原因是 "错误"      |

注意：`Promise.resolve()` 不需要你手动调用 `resolve`，它创建出来的 Promise 已经是 fulfilled 状态了

```js
const a = Promise.resolve(200);

const b = Promise.reject("请求失败");

const c = new Promise((resolve) => {
    resolve(300);
});
1. a 的状态和结果是什么？fulfilled结果 200 A 才是Promise对象
2. b 的状态和失败原因是什么？rejected 结果 Promise 请求失败 b是Promise对象
3. c 的状态和结果是什么？fulfilled 结果300 c是Promise对象
```



```js
const a = Promise.resolve(200);

console.log(a);
- a：Promise 对象。
- a 的状态：fulfilled。
- a 的成功结果：200。
```

**await 如何处理 rejected Promise**

**await 遇到 rejected Promise，会像在当前 async 函数中抛出一个错误一样**

```js
async function test() {
    const promise = Promise.reject("请求失败");
    // 创建了一个失败的 Promise：状态：rejected, 失败原因：请求失败

    const result = await promise; 

    console.log(result);
}

test();
```

**如何处理这个错误？**

以使用之前学过的 `try...catch`：

```js
async function test() {
    try {
        const promise = Promise.reject("请求失败");

        const result = await promise; // await 看到Promise状态是rejected 就跳进catch

        console.log(result);
    } catch (error) {
        console.log("捕获错误：", error); // 捕获错误：请求失败
    }
}

test();
```



```js
async function test() {
    try {
        console.log("A");

        const result = await Promise.reject("错误 B");

        console.log("C", result);
    } catch (error) {
        console.log("D", error);
    }

    console.log("E");
}

test();

console.log("F");
1. 最终输出顺序是什么？A D 错误 B EF
2. console.log("C", result) 会不会执行？不会
3. 为什么 E 还能执行？错误呗捕获了
```

**await 遇到普通值会发生什么？**

await 不仅能接收 Promise，也能接收普通值

 `await` 遇到普通值 `100` 时，可以理解为先把它当作一个成功的 Promise 来处理：await Promise.resolve(100);

```js
async function test() {
    const result = await 100;
    console.log(result); // 100
}
```

**单个await 的执行顺序**

```js
async function test() {
    console.log("A");

    const result = await 100;

    console.log("B", result);
}

console.log("C");

test();

console.log("D");
1. 最终输出顺序是什么？C A D B 100
2. 为什么 B 不会紧跟在 A 后面执行？ await 要等待 await 100 执行完 await 下一行的代码要放进微任务里, 继续向下执行就是D
```

**多个 await 的执行顺序**

```js
async function test() {
    console.log("A");

    const a = await 100;

    console.log("B", a);

    const b = await 200;

    console.log("C", b);
}

console.log("D");

test();

console.log("E");
1. async 函数调用时，遇到第一个 await 之前的同步代码会怎样执行？同步代码正常执行
2. 遇到 await 后，当前 async 函数会怎样？我不知道 正确答案 暂停执行
3. 外部同步代码执行完毕后，微任务会怎样执行？从第一个开始执行
```



```js
async function test() {
    console.log("A");

    await 100;

    console.log("B");
}

console.log("C");

test();

console.log("D");
```

**多个 await 的暂停与恢复**

```js
async function test() {
    console.log("A");

    const a = await 100;
    console.log("B", a);

    const b = await 200;
    console.log("C", b);
}

console.log("D");
test();
console.log("E");
D A E B100 c 200 第二个await 后面的代码放入微任务里面
```

**总结Promise 和 async /await关系**

await 会拿到 Promise 的成功结果

`await` 可以接收普通值，也可以接收 Promise。普通值会按照一个成功完成的 Promise 来处理

| Promise                             | async/await                     |
| ----------------------------------- | ------------------------------- |
| `.then()` 接收上一步的结果          | `await` 取得 Promise 的成功结果 |
| `return` 把结果传给下一个 `.then()` | 变量保存中间结果                |
| 通过链式调用组织流程                | 通过顺序代码组织流程            |

```js
async function test() {
    const a = await Promise.resolve(10);
    const b = await Promise.resolve(a + 20);
    return b + 30;
}

test().then(result => console.log(result));
```



**await 遇到 rejected Promise、try...catch 捕获错误**

当 `await` 等待一个 rejected Promise 时，会把这个失败转换成当前 async 函数中的错误，然后由 `try...catch` 捕获。

```js
async function test() {
    try {
        const result = await Promise.reject("请求失败");

        console.log("A", result);
    } catch (error) {
        console.log("B", error);
    }

    console.log("C");
}

test();
1. console.log("A", result) 会执行吗？ 不会
2. catch 会打印什么？请求失败
3. 最后的 console.log("C") 会执行吗？ 会
```

- Promise 链式调用使用 `.catch()` 捕获错误。
- async/await 使用 `try...catch` 捕获错误。
- 错误被捕获后，程序可以继续执行后续代码。

```js
async function test() {
    try {
        const result = await Promise.reject("请求失败");
    } catch (error) {
        console.log("捕获错误", error);
        throw new Error("新的错误");
    }

    console.log("C");
}

test();
```

**catch 里面再次抛出错误，会不会影响后面的代码？**

 会 try catch 后面的代码不会执行 没有能接住错误

```js
async function test() {
    try {
        await Promise.reject("错误A");
    } catch (error) {
        console.log("B");
    }

    return 100;
}

test().then(result => {
    console.log("C", result);
}).catch(error => {
    console.log("D", error);
});
1. 会打印 B 吗？会
2. 会打印 C 还是 D？C
3. 最终 test() 返回的 Promise 是 fulfilled 还是 rejected？fulfilled
```

