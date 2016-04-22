Node.js 下可以使用 [node_redis](https://github.com/NodeRedis/node_redis) 客户端来操作 Redis.
#### 安装 Redis
```Shell
$ npm install --save redis
```
#### 连接 Redis

> https://github.com/eshengsky/iBlog2/blob/master/utility/redisClient.js#L1-L7

```js
var redis = require('redis');
var config = require('../config');
var client = redis.createClient(config.RedisPort, config.RedisHost);
client.on('error', function (err) {
    console.error('Redis连接错误: ' + err);
    process.exit(1);
});
```
#### 读取缓存
> https://github.com/eshengsky/iBlog2/blob/master/utility/redisClient.js#L28-L40

```js
/**
 * 获取缓存
 * @param key 缓存key
 * @param callback 回调函数
 */
exports.getItem = function (key, callback) {
    client.get(key, function (err, reply) {
        if (err) {
            return callback(err);
        }
        return callback(null, JSON.parse(reply));
    });
};
```
#### 写入缓存

> https://github.com/eshengsky/iBlog2/blob/master/utility/redisClient.js#L9-L26

```js
/**
 * 设置缓存
 * @param key 缓存key
 * @param value 缓存value
 * @param expired 缓存的有效时长，单位秒
 * @param callback 回调函数
 */
exports.setItem = function (key, value, expired, callback) {
    client.set(key, JSON.stringify(value), function (err) {
        if (err) {
            return callback(err);
        }
        if (expired) {
            client.expire(key, expired);
        }
        return callback(null);
    });
};
```
#### 删除缓存

> https://github.com/eshengsky/iBlog2/blob/master/utility/redisClient.js#L42-L54

```js
/**
 * 移除缓存
 * @param key 缓存key
 * @param callback 回调函数
 */
exports.removeItem = function (key, callback) {
    client.del(key, function (err) {
        if (err) {
            return callback(err);
        }
        return callback(null);
    });
};
```
#### 一个读写缓存的例子

> https://github.com/eshengsky/iBlog2/blob/master/proxy/category.js#L37-L72

```js
//缓存的key名称
var cache_key = isAll ? 'categories_all' : 'categories';
if (cached) {
	//尝试读取缓存
	redisClient.getItem(cache_key, function (err, categories) {
		//读取缓存出错
		if (err) {
			return callback(err);
		}
		//缓存中有数据
		if (categories) {
			return callback(null, categories);
		}
		//缓存中没有数据，则从数据库中读取
		categoryModel.find(function (err, categories) {
			//读取数据库出错
			if (err) {
				return callback(err);
			}
			if (isAll) {
				categories.unshift(cateAll);
				categories.push(cateOther);
			}
			//从数据库中读到数据
			if (categories) {
				//将数据塞入缓存
				redisClient.setItem(cache_key, categories, redisClient.defaultExpired, function (err) {
					if (err) {
						return callback(err);
					}
				})
			}
			return callback(null, categories);
		});
	});
}
```