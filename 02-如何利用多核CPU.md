使用 [Cluster](https://nodejs.org/dist/latest-v8.x/docs/api/cluster.html) 模块可以方便地让 Node.js 运行在多进程上。  
> https://github.com/eshengsky/iBlog2/blob/master/daemon.js#L2-L18

```js
const numCPUs = require('os')
    .cpus()
    .length;

if (cluster.isMaster) {
    let worker;

    // 遍历CPU核心数
    for (let i = 0; i < numCPUs; i++) {
        // 生成新的工作进程运行主模块
        worker = cluster.fork();
        console.log(`worker：${worker.process.pid} 正在运行...`);
    }
} else {
    // 运行主模块
    require('./bin/www');
}
```