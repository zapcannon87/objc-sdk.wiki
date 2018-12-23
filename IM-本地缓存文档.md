## 数据库方案

[SQLite](https://www.sqlite.org/)，不用多介绍了，一般的移动 App 都使用了它。

* [WeChat](https://github.com/Tencent/wcdb) 和 [telegram](https://github.com/peter-iakovlev/Postbox) 都把对 sqlite 封装后的库开源了，有兴趣可以看一下。

## 数据结构

按现有的业务，两个 table 即可，一个 conversation 的 table，一个 message 的 table。