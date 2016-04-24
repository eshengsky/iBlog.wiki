使用 [Cluster](https://nodejs.org/dist/latest-v4.x/docs/api/cluster.html) 模块可以方便地让 Node.js 运行在多进程上。  
> https://github.com/eshengsky/iBlog2/blob/master/daemon.js#L4-L15

```js
var numCPUs = require('os').cpus().length;
if (cluster.isMaster) {
    var worker;
    //遍历CPU核心数
    for (var i = 0; i < numCPUs; i++) {
        //生成新的工作进程运行主模块
        worker = cluster.fork();
        console.log('worker：%d 正在运行...', worker.process.pid);
    }
} else {
    //运行主模块
    require('./bin/www');
}
```