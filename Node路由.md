## Node路由
### 1. 约定
所有的NodeJs路由须放置于如下目录
```file structure
Project  
├── server   
│   ├── controller 
│   │   ├── testCtrl.js 
│   │   ├── ...
│   ├── routers 
│   │   ├── test.js 
│   │   ├── ...
...
```

### 2.描述
  路由文件中应export一个function, funsee会往此方法注入一个路由对象route, 并需求此方法返回数组， 具体写法如下：
``` NodeJs
module.exports = router => ([
  router.post('/test', 'testCtrl.test'),
  router.get('/hello', 'testCtrl.hello')
]);
```

#### route对象：
router对象有2个属性方法， post和get，接受参数形式如下
```
(path, ...controllers, options)
````

+ path<string>: 路由规则的path部分， 具体规则查看路由规则。
+ controllers<string>: 接受若干字符串， 每个字符串应符合规则`ctrlName.ctrlFn`。
funsee会去约定的controller的文件夹下找`ctrlName.js`, 并且将该文件export的方法`ctrlFn`传入路由。
######  &emsp;&emsp;&ensp;约定文件夹如`约定`所示。
+ options<object>: 传入路由的一些可配属性。内容待补充。


#### 路由规则：
```
`/api/${filename}/${path}`
```
+ filename: 改路由文件的文件名
+ path: 上述route对象中的一个属性。

### 3. 例子： 
``` NodeJs
// test.js
module.exports = router => ([
  router.post('/testPath', 'testCtrl.testFn')
]);
```
如上， 在约定routes文件夹下有test.js， 内容如是。
那么经过funsee转换后， 会产生一个path为`/api/test/testPath`的`post`路由，处理的controller会从约定controller文件夹下寻找`testCtrl.js`，返回其`testFn`方法。