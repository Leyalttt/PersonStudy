```js

```

**问题1：** 最终输出多少？10 



**问题2：** 请写出完整的递归计算过程。

```
4 + test(3)
4 + 3 + test(2)
4 + 3 + 2 + test(1)
4 + 3 + 2 + 1

```

**问题1：** 最终控制台会按照什么顺序输出内容？数据平铺,按照顺序来打印

**问题2：** 为什么 `printData` 函数里面又调用了 `printData` 自己？这样才是在递归函数里面又调用了一次递归

**问题3：** 假设我再增加一层数据：不用改 他们的逻辑都是一样的

CodeGeeX

   Enable Code Completion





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


function findItem(arr, name) {
    let find = null
  arr.forEach((item)=> {
    if(item.name === name) {
        find = true
        return item
    }
     if(item.children) {
         findItem(item.children, name)
     }
  })
    return find
}


findItem(data3, "白菜");
```





```js
function findItem(arr, name) {
    let result = null
    arr.forEach((item)=> {
        if(item.name === name) {
            result = item
            return;
        }
        if(item.children) {
            let find = findItem(item.children, name)
            if (find) {
                result = find
            }
        }
    })
}

let find = findItem(data3, "白菜");
```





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
          result.push(find)
      }
  })
    return result
}


findAllItems(data4, "苹果");
```

