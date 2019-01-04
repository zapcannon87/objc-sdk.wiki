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
* 关于如何确保缓存的消息是可靠并连续的，请看[消息缓存机制](https://github.com/zapcannon87/objc-sdk/wiki/IM-本地缓存文档#message-缓存机制说明)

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

## 对外 API（面向用户）

### Update

#### New Class

```
// namespace 自行决定
public class ClientLocalCache {
	// 把数据库的数据转化为 Conversation 的实例，然后把这些实例返回给使用者，一般来说，这些实例是驻留于内存的。
	public function getAllConversationsByLastMessageTimestamp(async: Result)

	public function deleteCachedConversation(id: String, async: Result)
}
```

#### Update of Client

```
// 此类即各 SDK IM 中的 Client
public class Client {
	// 增加属性：管理本地缓存的类。每个成功开启了本地缓存功能的 Client 都有一个有效的 ClientLocalCache 成员
	public variable localCache: ClientLocalCache
	// 增加函数：初始化本地数据库，开启 Client 的本地缓存功能
	public function prepareLocalCache(async: Result)
}
```

#### Update of Conversation

```
// 此类即各 SDK IM 中的 Conversation
public class Conversation {
	// 增加属性：表示当前 conversation 的数据是否可靠
	public variable shouldFetch: Bool
	// 功能：只缓存发送失败的消息
	public function insertFailedMessage(message: Message, async: Result)
	// 功能：只删除已缓存的发送失败的消息
	public function deleteCachedFailedMessage(message: Message, async: Result)
	// 增加参数 policy：消息查询策略
	// 当 type 参数有效时（不为 0），忽略 policy 参数以及缓存功能
	public function queryMessages(interval: MessageQueryInterval, direction: MessageQueryDirection, limit: UInt, type: Int, policy: MessageQueryPolicy, async: Result)
	// 增加函数：创建消息查询迭代器
	public function createMessageQueryIterator(limit: UInt) -> MessageQueryIterator
}

public class MessageQueryIterator {

	public function next(async: Result)
}

enum MessageQueryPolicy {
	case FromServerThenCachingResult
	case FromServerAndNotCachingResult
	case FromCacheOnly
	case FromCacheElseFromServerThenCachingResult
	case FromCacheElseFromServerAndNotCachingResult
	default = FromCacheElseFromServerThenCachingResult
}
```

#### Update of Conversation Query

废弃所有和缓存有关的功能以及 API

### Guideline

#### 初始化以及开启缓存功能

```
new clientInstance: Client
// 初始化 Client 
clientInstance.init()
// 初始化 Client 的本地缓存数据库
clientInstance.prepareLocalCache() { (result)
	// 本地缓存数据库初始化成功，本地缓存功能开启
	if result == success {
		// Open Client
		clientInstance.open()		
	}
}
```

#### Conversation 缓存使用示例

```
new clientInstance: Client
clientInstance.init()
clientInstance.prepareLocalCache() { (result)
	if result == success {
		// 在本地缓存初始化成功之后，Client opened 之前，获取缓存的 Conversation
		clientInstance.getAllConversationsByLastMessageTimestamp() { cachedConversations
			if cachedConversations != nil {
				clientInstance.open()
			}
		}
	}
}
```

* 从数据同步来看，**数据可靠性：Server 数据 >> SDK 内存数据 > SDK 本地缓存数据**。
* 从用户需求来看，用户需要在无网络状态下使用缓存数据。

所以鉴于以上两点，`getAllConversationsByLastMessageTimestamp` 的使用范围应该限定在 `prepareLocalCache` 和 `client.open` 之间。

#### Message 缓存机制说明

**Break Point**

<img width="646" alt="screen shot 2019-01-04 at 6 01 35 pm" src="https://user-images.githubusercontent.com/4376676/50682771-e3face80-104a-11e9-90ec-2e144f2a68a7.png">

* 图一：从服务端拉取到的一段连续消息，插入到空的表中时，连续消息头和尾被标记上 breakpoint 。
* 图二：表中已有 **breakpoint 1 - breakpoint 2** 的连续消息，插入 **breakpoint 3 - breakpoint 4** 的连续消息，由于 breakpoint 2 和 breakpoint 3 是同一条消息，所以这一条消息的 breakpoint 标记被消除。两段连续消息合并为一段连续消息 **breakpoint 1 - breakpoint 4** 。
* 图三：表中已有 **breakpoint 1 - breakpoint 2** 的连续消息，插入 **breakpoint 3 - breakpoint 4** 的连续消息，由于 breakpoint 2 被 **breakpoint 3 - breakpoint 4** 包含，breakpoint 3 被 **breakpoint 1 - breakpoint 2** 包含，因此，breakpoint 2 & 3 的标记被取消。两段连续消息合并为一段连续消息 **breakpoint 1 - breakpoint 4** 。
* 图四：表中已有 **breakpoint 1 - breakpoint 2** 的连续消息，插入 **breakpoint 3 - breakpoint 4** 的连续消息，**breakpoint 3 - breakpoint 4** 被 **breakpoint 1 - breakpoint 2** 包含，则表中连续消息段不变，还是 **breakpoint 1 - breakpoint 2** （数据要做覆盖操作）。
* 图五：两段没有交集的连续消息段，表中有 4 个 breakpoing 标记。

其它说明：

1. 从服务端查询到的消息段，如果数量**小于 3（即 2，1，0）**，那 breakpoint 机制对此段消息无效，因此无需插入缓存表。
2. Client 在线状态时接收到的消息，因为独立的一条，因此也无需插入到缓存表中。
3. 新增的 MessageQueryIterator 是为了最大限度的利用缓存机制，详情询问知情人员。