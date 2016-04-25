Node.js 操作 [MongoDB](https://www.mongodb.org/)，可以使用 MongoDB 自家为 Node.js 开发的驱动 [node-mongodb-native](https://github.com/mongodb/node-mongodb-native)，也可以使用 [Mongoose](http://mongoosejs.com/)，后者是一个 ORM 框架，更能体现面向对象的思想，但性能逊于前者。  
iBlog2 使用 Mongoose 来操作 MongoDB，并搭配模块 [mongoose-schema-extend](https://github.com/briankircho/mongoose-schema-extend) 创建每一个数据模型的基类。
#### 安装 mongoose & mongoose-schema-extend
```Shell
$ npm install --save mongoose
$ npm install --save mongoose-schema-extend
```
#### 连接 MongoDB
> https://github.com/eshengsky/iBlog2/blob/master/models/db.js#L1-L10

```js
var dbPath = require('../config').DbPath;
var mongoose = require('mongoose');
var extend = require('mongoose-schema-extend');
mongoose.connect(dbPath);
var db = mongoose.connection;
db.on('error', function (err) {
    console.error('MongoDB连接错误: ' + err);
    process.exit(1);
});
exports.mongoose = mongoose;
```
#### 创建数据模型
创建基类型，基类型可以定义所有文档都包含的一些字段，如id、创建时间、修改时间、操作人等等。

> https://github.com/eshengsky/iBlog2/blob/master/models/db.js#L12-L21

```js
//基础Schema
var base = new mongoose.Schema({
    //唯一键
    _id: {type: String, unique: true},
    //创建时间
    CreateTime: {type: Date},
    //修改时间
    ModifyTime: {type: Date}
});
exports.base = base;
```
创建一个数据模型，会继承基类型中的属性。

> https://github.com/eshengsky/iBlog2/blob/master/models/post.js#L5-L30

```js
var postSchema = base.extend({
    //标题
    Title: {type: String},
    //文章别名
    Alias: {type: String},
    //摘要
    Summary: {type: String},
    //来源
    Source: {type: String},
    //内容
    Content: {type: String},
    //分类Id
    CategoryId: {type: String},
    //标签
    Labels: {type: String},
    //外链Url
    Url: {type: String},
    //浏览次数
    ViewCount: {type: Number},
    //是否草稿
    IsDraft: {type: Boolean},
    //是否有效
    IsActive: {type: Boolean, default: true}
});

exports.PostModel = mongoose.model('post', postSchema, 'post');
```
**注意：**使用 `mongoose.model()` 时，第三个参数可以传入 MongoDB 中集合（collection）的名称。
#### 查询文档
* 使用 [findById](http://mongoosejs.com/docs/api.html#model_Model.findById) 根据文档的唯一键查询该文档。

> https://github.com/eshengsky/iBlog2/blob/master/proxy/post.js#L284-L289

```js
postModel.findById(id, function (err, article) {
	if (err) {
		return callback(err);
	}
	return callback(null, article);
});
```
* 使用 [findOne](http://mongoosejs.com/docs/api.html#model_Model.findOne) 根据一个条件对象查询该文档。

> https://github.com/eshengsky/iBlog2/blob/master/proxy/post.js#L262-L275

```js
postModel.findOne({"Alias": alias}, function (err, article) {
	if (err) {
		return callback(err);
	}
	if (!article) {
		return callback(null, true);
	} else {
		if (article._id === articleId) {
			return callback(null, true);
		} else {
			return callback(null, false);
		}
	}
})
```
* 使用 [find](http://mongoosejs.com/docs/api.html#model_Model.find) 根据一个条件对象查询符合的所有数据。

> https://github.com/eshengsky/iBlog2/blob/master/proxy/post.js#L11-L51
https://github.com/eshengsky/iBlog2/blob/master/proxy/post.js#L69-L89

```js
/**
 * 为首页数据查询构建条件对象
 * @param params 查询参数对象
 * @returns {{}}
 */
function getPostsQuery(params) {
    var query = {};
    query.IsActive = true;
    query.IsDraft = false;
    if (params.cateId) {
        query.CategoryId = params.cateId;
    }
    if (params.keyword) {
        switch (params.filterType) {
            case '1':
                query.Title = {"$regex": params.keyword, "$options": "gi"};
                break;
            case '2':
                query.Labels = {"$regex": params.keyword, "$options": "gi"};
                break;
            case '3':
                query.CreateTime = {"$regex": params.keyword, "$options": "gi"};
                break;
            default:
                query.$or = [{
                    "Title": {
                        "$regex": params.keyword,
                        "$options": "gi"
                    }
                }, {
                    'Labels': {
                        "$regex": params.keyword,
                        "$options": "gi"
                    }
                }, {
                    'Summary': {
                        "$regex": params.keyword,
                        "$options": "gi"
                    }
                }, {
                    'Content': {
                        "$regex": params.keyword,
                        "$options": "gi"
                    }
                }];
        }
    }
    return query;
}

var page = parseInt(params.pageIndex) || 1;
var size = parseInt(params.pageSize) || 10;
page = page > 0 ? page : 1;
var options = {};
options.skip = (page - 1) * size;
options.limit = size;
options.sort = params.sortBy === 'title' ? 'Title -CreateTime' : '-CreateTime';
var query = getPostsQuery(params);
postModel.find(query, {}, options, function (err, posts) {
	if (err) {
		return callback(err);
	}
	if (posts) {
		redisClient.setItem(cache_key, posts, redisClient.defaultExpired, function (err) {
			if (err) {
				return callback(err);
			}
		})
	}
	return callback(null, posts);
});
```
第三个参数 `[options]` 可以用来设置分页、排序等。
#### 新增文档
生成一个新的实体对象：

> https://github.com/eshengsky/iBlog2/blob/master/proxy/post.js#L299-L311

```js
var entity = new postModel({
	Title: params.Title,
	Alias: params.Alias,
	Summary: params.Summary,
	Source: params.Source,
	Content: params.Content,
	CategoryId: params.CategoryId,
	Labels: params.Labels,
	Url: params.Url,
	IsDraft: params.IsDraft === 'True',
	IsActive: true,
	ModifyTime: new Date()
});
```
调用对象方法 [save](http://mongoosejs.com/docs/api.html#model_Model-save) 插入该文档：

> https://github.com/eshengsky/iBlog2/blob/master/proxy/post.js#L321-L326

```js
entity.save(function (err) {
	if (err) {
		return callback(err);
	}
	return callback(null);
});
```
如果想批量插入文档，可以调用原生 `insert` 方法，传入的第一个参数是 json 数组：

> https://github.com/eshengsky/iBlog2/blob/master/proxy/category.js#L179-L187

```js
//插入全部分类
//categoryModel.create(jsonArray, function (err) {}); //不用这个，因为这个内部实现依然是循环插入，不是真正的批量插入
//这里采用mongodb原生的insert来批量插入多个文档
categoryModel.collection.insert(jsonArray, function (err) {
    if (err) {
        return callback(err);
    }
    return callback(null);
});
```
#### 更新文档
使用 [update](http://mongoosejs.com/docs/api.html#model_Model.update) 或者 [findOneAndUpdate](http://mongoosejs.com/docs/api.html#model_Model.findOneAndUpdate) 更新文档。

> https://github.com/eshengsky/iBlog2/blob/master/proxy/post.js#L130-L132

```js
//此处不需要等待MongoDB的响应，所以不想传一个回调函数，但如果不传回调函数，则必须在调用Query对象上的exec()方法！
//postModel.update({"Alias": alias}, {"ViewCount": 1}, function () {});
postModel.update({"Alias": alias}, {"$inc": {"ViewCount": 1}}).exec();
```

> https://github.com/eshengsky/iBlog2/blob/master/proxy/category.js#L166-L170

```js
post.update({"$or": updateQuery}, {"CategoryId": "other"}, {multi: true}, function (err) {
	if (err) {
		return callback(err);
	}
});
```
#### 删除文档
使用 [remove](http://mongoosejs.com/docs/api.html#model_Model.remove) 或者 [findOneAndRemove](http://mongoosejs.com/docs/api.html#model_Model.findOneAndRemove) 删除文档。

> https://github.com/eshengsky/iBlog2/blob/master/proxy/category.js#L174

```js
//将分类全部删除
categoryModel.remove(function (err) {
    //...
}
```
#### 关于事务
MongoDB 自身并不提供事务，如果你需要使用事务的功能，可以自己监听错误并及时回滚，或者直接使用 [mongoose-transaction](https://github.com/anand-io/mongoose-transaction)。