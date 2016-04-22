iBlog2 的项目结构大致如下：
```
iBlog2/          --> 项目根目录
  bin/           --> 存放命令行代码文件
  config/        --> 存放配置文件
  doc/           --> 存放项目文档
  models/        --> 存放数据实体文件
  proxy/         --> 关联routes和models，存放注意业务逻辑
  public/        --> 存放前端文件
    images/      --> 存放站点用到的图片
    javascripts/ --> 存放自定义脚本文件
    libs/        --> 存放第三方包
    stylesheets/ --> 存放自定义样式表文件
    uploads/     --> 存放上传文件
  routes/        --> 存放路由文件
  test/          --> 存放测试脚本文件
  utility/       --> 存放工具脚本文件
  views/         --> 存放视图文件
  .bowerrc       --> Bower配置文件
  .gitignore     --> Git忽略文件
  LICENSE        --> 项目许可文件
  README.md      --> 项目说明文件
  app.js         --> 主模块文件
  bower.json     --> Bower包管理文件
  config.json    --> 项目配置文件
  daemon.js      --> 守护进程文件
  package.json   --> NPM包管理文件
```
这是 [Express](http://expressjs.com/) 构建的简单项目的大体结构，在完整的项目中，应该还需要：
```
doc/   --> 存放项目文档
test/  --> 存放测试脚本
```
以及 [Grunt](http://www.gruntjs.net/) / [Gulp](http://gulpjs.com/)、[jshint](http://jshint.com/) 等相关工具脚本。  
另外，[Yeoman](http://yeoman.io/) 可以方便地创建一个包含完整结构的项目。