## FunSee整体配置
### 1. 约定
项目的整体配置应符合如下文件夹及文件规则

```file structure
Project  
├── config   
│   ├── funsee.< env >.js
...
├── server   
│   ├── middleware 
...
...
```

 ### < env > 为当前NODE_ENV的值， 如dev, test, uat, production
 如
 ``` filename
funsee.dev.js
funsee.test.js
funsee.uat.js
funsee.production.js
 ```
###### *注： 由于我司使用环境变量为DEPLOY_ENV, 所以DEPLOY_ENV会被映射至NODE_ENV。 TODO: 后续会开放自定义环境变量*  

### 2.基本配置项
该文件应export一个配置对象， 属性及描述如下。

```javascript
/**
 *
 * config: {
 *   port<number>: node启动端口号
 *   middleware<array of optionObj>: 配置FunSee所使用的第三方中间件, optionObj如下
 *   customMiddleware<array of optionObj>: 配置FunSee所使用的自定义中间件, optionObj如下,
 *   log<object>: object详细描述如下
 * }
 *
 * ------------------------------------------------------------------
 *
 * optionObj: {
 *  name<string || function>: 中间件。1.传入字符串str， 将会在<project>/server/middleware下找到str.js的文件并传入koa
 *                                   2. 传入require(<pkgName>), 第三方中间件须以这种方式传入
 *  param<any || array of any>: 传入中间件的参数。 如果是array的话，将会把数组的每一项依次传入中间件
 *  needApp<bool>: 是否需要app传入中间件， 需要的话会再中间件的使用方法最后传入app
 *  desc<string>: 打印日志用, 希望可以标识你的中间件
 *  sort<string>: 中间件传入funsee的顺序，程序中会将次转为数字， 非数字或为空会被转为9999
 * }]
 *
 */
```

#### Log配置
该配置接受一个对象。以如下形式出现
```
{ <logLevel>: <options> }
```
其中logLevel可选范围如下, 从低到高排列。如果key不在下列范围内， 会被忽略
1. silly
2. debug
3. verbose
4. info
5. warn
6. error

options可以接受字符串或者对象。
1. string: 如果为字符串的话可以选择'console'或者'文件完整路径'
2. object: 如果为对象， 请参照winstonjs的自定义对象（不推荐）

##### example
```
module.exports = {
  silly: 'console'
  info: 'console',
  debug: 'temp/filelog-error1.log'
  error: { // 不推荐
    name: 'test',
    type: 'file',
    filename: 'temp/filelog-error1.log',
    json: false,
    timestamp: () => Date.now(),
    formatter: function(options) {
      return options.timestamp() + ' ' +
        (options.message ? options.message : '') +
        (options.meta && Object.keys(options.meta).length ? '\n\t'+ JSON.stringify(options.meta) : '' );
    }
  }
};
```