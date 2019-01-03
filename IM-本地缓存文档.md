## 数据库方案

[SQLite](https://www.sqlite.org/)，不用多说，一般的移动 App 都使用了它。

* [WeChat](https://github.com/Tencent/wcdb) 和 Telegram ([Swift](https://github.com/peter-iakovlev/Postbox)，[Android](https://github.com/DrKLO/Telegram)) 都把对 sqlite 封装后的库或 App 开源了，有兴趣可以看一下。

## 数据结构

按现有的业务，两个 table 即可，一个 conversation 的 table，一个 message 的 table。

### Conversation Table & Index

#### Column

| 会话属性名称 | 控制台属性名称 | 会话属性数据类型 | sqlite 数据类型 | 其它说明 |
| -- | -- | -- | -- | -- |
| conversationId | objectId | String | TEXT | PRIMARY KEY |
| unreadMessagesCount | - | Int | INTEGER | - |
| unreadMessagesMentioned | - | Bool | INTEGER | - |
| shouldFetch | - | Bool | INTEGER | - |
| lastMessageAt | lm | INTEGER（控制台显示的是格式化日期） | INTEGER | 后端不会返回 lm 的数据，SDK 实际上是使用 lastMessage 的 timestamp（Unix timestamp), 单位**毫秒**；给这个创建 Index |
| lastDeliveredAt | - | INTEGER | INTEGER | Unix timestamp, 单位**毫秒** |
| lastReadAt | - | INTEGER | INTEGER | Unix timestamp, 单位**毫秒** |
| rawData | - | JSON | BLOB | Conversation 的二进制数据 |
| lastMessage | - | AVIMMessage | BLOB | message 的二进制数据 |

#### Index

* PRIMARY KEY (conversationId)
* Index (lastMessageAt)

### Message Table

#### Column

| 消息属性名称 | 消息属性数据类型 | sqlite 数据类型 | 其它说明 |
| -- | -- | -- | -- |
| conversationId | String | TEXT | PRIMARY KEY 1 |
| messageId | String | TEXT | PRIMARY KEY 3 |
| fromPeerId | String | TEXT | - |
| mentionList | Array\<String\> | TEXT | ["a","b"] -> "a,b" |
| mentionAll | Bool | INTEGER | - |
| status | Int | INTEGER | - |
| breakpoint | Bool | INTEGER | - |
| timestamp | Int | INTEGER | PRIMARY KEY 2；Unix timestamp, 单位**毫秒** |
| deliveredTimestamp | Int | INTEGER | Unix timestamp, 单位**毫秒** |
| readTimestamp | Int | INTEGER | Unix timestamp, 单位**毫秒** |
| patchTimestamp | Int | INTEGER | Unix timestamp, 单位**毫秒** |
| payload | String | BLOB | - |
| binaryPayload | Binary Data | BLOB | - |

#### Index

* PRIMARY KEY (conversationId,timestamp,messageId)
    * 注意联合唯一索引的顺序，这个很影响效率

## 本地缓存模块 API

把封装了 `sqlite` 的本地缓存模块称为 `LocalCache`

### 初始化


`LocalCache.init(path: String)`
* SQL
```
create table if not exists {conversation table name}(conversationId text primary key,unreadMessagesCount integer,unreadMessagesMentioned integer,shouldFetch integer,lastMessageAt integer,lastDeliveredAt integer,lastReadAt integer,rawData blob,lastMessage blob);
create index if not exists {conversation table name}_lastMessageAt on {conversation table name}(lastMessageAt);
create table if not exists {message table name}(conversationId text,messageId text,fromPeerId text,mentionList text,mentionAll integer,status integer,breakpoint integer,timestamp integer,deliveredTimestamp integer,readTimestamp integer,patchTimestamp integer,payload blob,binaryPayload blob,primary key(conversationId,timestamp,messageId));
```
* 初始化的本地路径，需和 App ID 以及 client ID 关联，避免数据错位的风险。例：`root/{App ID MD5}/_IM/{client ID base64}.db`
* 初始化方法要做的具体类容：
    * 创建 DB 文件并 open
    * 设置 `pragma user_version`，目前是初版，所以为 `1`
    * 创建 Conversation 表以及 Message 表

### CRUD

**插入 conversation**

`LocalCache.insertOrReplaceConversations(conversations: [Conversation])`
* SQL 
```
insert or replace into {conversation table name}(conversationId,unreadMessagesCount,unreadMessagesMentioned,shouldFetch,lastMessageAt,lastDeliveredAt,lastReadAt,rawData,lastMessage) values(?,?,?,?,?,?,?,?,?)
```

**更新 conversation**

`LocalCache.updateOrIgnoreConversation(conversationId: String, columns: [String], values: [Value])`
* SQL 
```
update or ignore {conversation table name} set ({columns}) = ({values}) where conversationId = ?
```
* columns 和 values 中的数据是一一对应的，例：["rawData","lastMessage"] <-> [{JSON Data}, {Message Data}]

**标记所有缓存 conversation 为不可靠**

`LocalCache.updateAllConversationsToShouldFetch`
* SQL 
```
update {conversation table name} set shouldFetch = 1
```
* 因为 RTM notification 队列有数量限制，如果出现不可靠情况，需把所有缓存标记为不可靠

**查询所有 Conversation**

`LocalCache.selectAllConversationsByLastMessageTimestamp -> [Conversation]`
* SQL 
```
select * from {conversation table name} order by lastMessageAt desc
```
* 返回结果按 lastMessageAt 降序排列

**插入连续的 Message**

`LocalCache.insertOrReplaceContinuousMessages(messages: [Message])`
* SQL 
```
select timestamp,messageId,breakpoint from {message table name} where conversationId = ? and timestamp {>,>=,<,<=} ? and messageId {>,>=,<,<=} ? and status != {message failed status value} order by timestamp {asc,desc},messageId {asc,desc} limit 2;
insert or replace into {message table name}(conversationId,messageId,fromPeerId,mentionList,mentionAll,status,breakpoint,timestamp,deliveredTimestamp,readTimestamp,patchTimestamp,payload,binaryPayload) values(?,?,?,?,?,?,?,?,?,?,?,?,?);
```
* messages 必须是从服务端拉取的连续的消息，且数量大于等于 3
* 关于如何确保缓存的消息是可靠并连续的，请看：XXX

**更新 Message**

`LocalCache.updateOrIgnoreMessage(message: Message)`
* SQL 
```
update or ignore {message table name} set (fromPeerId,mentionList,mentionAll,status,deliveredTimestamp,readTimestamp,patchTimestamp,payload,binaryPayload) = (?,?,?,?,?,?,?,?,?) where conversationId = ? and timestamp = ? and messageId = ?
```

**插入发送失败的 Message**

`LocalCache.insertOrReplaceFailedMessage(message: Message)`
* SQL 
```
insert or replace into {message table name}(conversationId,messageId,fromPeerId,mentionList,mentionAll,status,breakpoint,timestamp,deliveredTimestamp,readTimestamp,patchTimestamp,payload,binaryPayload) values(?,?,?,?,?,?,?,?,?,?,?,?,?)
```
* timestamp 可以使用系统当前时间，单位**毫秒**；messageId 可以使用 dt（去重 token）
* failed message 的 status == failed，这是用来判定的条件

**查询连续的 Message**

```
MessageBound {
    messageId: String
    timestamp: Int
    closed: Bool
}
MessageInterval {
    start: MessageBound
    end: MessageBound
}
enum MessageQueryDirection {
    case TimestampNewToOld
    case TimestampOldToNew
}
LocalCache.selectMessages(conversationId: String, interval: MessageInterval, direction: MessageQueryDirection, limit: UInt)
```
* SQL，查询条件很复杂，建议阅读已经实现的代码或者询问知情人员
```
"select * from {message table name} where conversationId = ? and ({some condition, you should read Code or ask Someone!}) order by timestamp {desc,asc},messageId {desc,asc} limit ?
```

**删除 Conversation 以及相关 Message**

`LocalCache.deleteConversationAndMessages(conversationId: String)`
* SQL 
```
delete from {conversation table name} where conversationId = ?;
delete from {message table name} where conversationId = ?;
```

**删除发送失败的 Message**

`LocalCache.deleteFailedMessage(message: Message)`
* SQL 
```
delete from {message table} where conversationId = ? and timestamp = ? and messageId = ? and status = {failed value}
```

## 如何确保缓存的可靠性和易用性

本地缓存的可靠性，基本等同最大程度的去同步本地缓存和云端的数据。易用性，即提供方便的 API，来帮助用户实现各种需求。

根据我们 IM 服务所提供的功能，客户端在收到 session opened 之后，即表示 IM 服务连接成功，保持在线状态的 Client 可能会在后续的任何时间点发送或者接收到各种 command 或 notification（统称为 event 吧），这些 event 可能都表示着云端数据的改变。那么相应的，Client 得处理这些 event，更新内存以及本地缓存中的数据，来和云端数据保持一致。

所以从这一点来看，本地数据库的初始化工作，最好就是在「Client 初始化」到「Client open 之前」这之间来做。如果再考虑一下后续数据库可能存在的扩展需求，那么将本地数据库的初始化作为 Client 的实例方法可能是最好的。如下：
```
Client.init()
Client.prepareLocalCache() { result in
	if result == succeeded {
		Client.open()
	}
}
```
`prepareLocalCache` 这个函数除了用来初始化本地缓存数据库，还可以看作为「开启本地缓存功能」的开关。用户正确的调用这个函数并成功初始化本地数据库，即 Client 开启缓存功能。未来如果有扩展数据库的需求，扩展逻辑也可以放在这个函数里。

然后出于功能模块化的思想，可以定义一个新的类 `LocalCache` 以及给 Client 增加一个相应的属性 **localCache**，和缓存有关的 API 都由 `LocalCache` 来提供。如下：
```
Client.init()
Client.prepareLocalCache() { result in
	if Client.localCache != nil {
		// Client 初始化本地数据库成功后，Client 实例即拥有一个对应的 LocalCache 实例
		Client.open()
	}
}
```

### Conversation 缓存

由于目前我们的服务并不能保证绝对可靠，因为 notification 机制的有数量限制。不过这个机制采用了一个折衷方案，会主动告诉 SDK notifications 是否可靠（当有通知被丢弃时，即不可靠）。所以在 Conversation 的属性中，我们增加一个属性 **shouldFetch**，用户可以通过这个属性来判断是否需要主动拉取云端的数据。
```
if (conversation.shouldFetch) {
	conversation.fetch()
}
```

另外，从数据时效性来看，**云端数据 >> 客户端内存数据 > 客户端本地缓存数据**，鉴于这个特性，对于获取 conversation 本地缓存数据的 API，有必要加上限制。如下：