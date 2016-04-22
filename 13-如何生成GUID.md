可以使用 [node-uuid](https://github.com/broofa/node-uuid) 、 [shortid](https://github.com/dylang/shortid) 等生成一个唯一标识。  
以 shortid 为例：  
安装  
```Shell
$ npm install --save shortid
```
使用
```js
var shortid = require('shortid');
//输出 4kyTq04Ae
console.log(shortid.generate());
```
iBlog2 中的代码：

> https://github.com/eshengsky/iBlog2/blob/master/routes/admin.js#L195

```js
uniqueId: shortid.generate()
```