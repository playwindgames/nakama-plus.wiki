# Nakama 集群缓存：核心设计与使用

本文档深入解析 Nakama 服务器的集群缓存机制。该机制是 Nakama 实现高性能、高可用和可伸缩架构的关键所在。我们将从其核心实现思路入手，并结合 Lua 和 JavaScript 运行时的具体用法进行讲解。

## 1. 实现思路 (How it Works)

Nakama 的集群缓存实现非常精巧，它采用了一个 **分层缓存（Layered Cache）** 的策略，结合了本地内存缓存和分布式 etcd 缓存，并通过 etcd 的 Watch 机制实现了节点间的自动同步。

### 核心组件

#### 1. Ristretto (L1 Cache - 本地内存缓存)
-   **介绍**: 这是一个由 Dgraph 开发的高性能、并发安全的 Go 语言本地内存缓存库。
-   **作用**: 在每个 Nakama 节点内部，提供极速的读写访问。当数据被请求时，会首先检查这个本地缓存。
-   **优点**: 速度极快，无网络开销。
-   **缺点**: 数据只存在于单个节点，无法在集群间共享。

#### 2. etcd (L2 Cache - 分布式 K/V 存储)
-   **介绍**: 这是一个强一致性的分布式键值存储系统，常用于服务发现和配置共享。
-   **作用**: 作为所有节点共享的、持久化的缓存后端。它是缓存数据的 **“事实来源 (Source of Truth)”**。
-   **优点**: 数据在所有节点间共享和同步，保证了集群的一致性。
-   **缺点**: 相比内存缓存，读写有网络开销，速度较慢。

#### 3. PeerCacher (`peer_cacher.go`)
-   **介绍**: 这是整个缓存机制的核心协调者。它将 Ristretto 和 etcd 组合成一个 **链式缓存 (Chain Cache)**。
-   **作用**: 它封装了对 L1 和 L2 缓存的复杂操作，为上层（比如 Lua/JS 运行时）提供统一、简洁的接口。

### 工作流程

下面我们来分解一下缓存的读、写、同步和删除流程：

#### A. 写入/更新 (Set) 流程

当你调用 `nk.localcachePut()` 时：

1.  请求到达 `PeerCacher.Set` 方法。
2.  `PeerCacher` 将数据 **同时** 写入两个地方：
    * **写入 L1 缓存 (Ristretto)**: 数据被立刻存入当前节点的本地内存中，以便后续快速读取。
    * **写入 L2 缓存 (etcd)**: 数据被写入到共享的 etcd 集群中。这是实现同步的关键一步。

#### B. 同步 (Synchronization) 流程

这是最核心的部分，巧妙地利用了 etcd 的 Watch 机制：

1.  **启动监听**: 每个 Nakama 节点在启动时，其 `PeerCacher` 都会在 etcd 上注册一个 Watch 监听器（见 `peer_cacher.go` 中的 `storeEtcd.OnPut` 和 `storeEtcd.OnDelete`）。
2.  **事件广播**: 当节点 A 向 etcd 写入一个缓存项（例如 `key: 'player:1', value: 'data'`) 时，etcd 会将这个“写入事件”广播给所有正在监听的节点（例如节点 B 和 C）。
3.  **事件处理**:
    * 节点 B 和 C 收到这个写入事件。
    * `PeerCacher` 的 `OnPut` 回调函数被触发。
    * 回调函数会检查事件来源，如果事件是本节点自己产生的，则忽略。这是为了防止无限循环更新。
        ```go
        // Simplified Go logic in PeerCacher
        if value.Node == node { return }
        ```
    * 如果事件来自其他节点（来自节点 A），节点 B 和 C 就会将收到的新数据更新到它们各自的 L1 内存缓存 (Ristretto) 中。

这个过程就完成了缓存的自动同步：一个节点的写入操作，通过 etcd 的广播，最终更新了所有其他节点的本地内存缓存。

#### C. 读取 (Get) 流程

当你调用 `nk.localcacheGet()` 时：

1.  请求到达 `PeerCacher.Get` 方法。
2.  `PeerCacher` 首先尝试从 **L1 缓存 (Ristretto)** 中读取。
3.  如果 **命中 (Hit)**: 直接从内存返回数据，速度极快。
4.  如果 **未命中 (Miss)**: `PeerCacher` 会接着尝试从 **L2 缓存 (etcd)** 中读取。
    * 如果 L2 **命中**: 它会把从 etcd 读到的数据 **写回 L1 缓存**（也称为 "cache promotion"，为了下一次能快速读取），然后返回数据。
    * 如果 L2 也 **未命中**: 则返回 `nil` 或你指定的默认值。

#### D. 删除 (Delete) 流程

删除操作与写入和同步类似：

1.  当你调用 `nk.localcacheDelete()` 时，`PeerCacher` 会向 etcd 发送一个删除命令。
2.  etcd 删除该键，并向所有监听节点广播一个“删除事件”。
3.  其他节点的 `OnDelete` 回调函数被触发，它们会从各自的 L1 内存缓存中删除对应的键。

## 2. 用法 (Usage)

在 Lua 和 JavaScript 运行时中，你可以通过 `nk` (或 `nakama`) 模块提供的函数来使用这个集群缓存。这些函数的设计非常直观。

### 主要函数

| JavaScript | Lua | 描述 |
| :--- | :--- | :--- |
| `localcacheGet(key, defaultValue, options)` | `localcache_get(key, default_value, options)` | 获取缓存 |
| `localcachePut(key, value, ttl, options)` | `localcache_put(key, value, ttl, options)` | 设置缓存，可带过期时间(秒) |
| `localcacheDelete(key, options)` | `localcache_delete(key, options)` | 删除指定键的缓存 |
| `localcacheClear(options)` | `localcache_clear(options)` | 清空所有缓存 |

### 关键参数：`options`

`options` 参数是控制缓存行为的关键，它是一个包含特定键的表/对象。

-   `direction` (string): 控制缓存操作的范围。默认行为和官方一致.
    -   `"LocalOnly"`: **默认 (不提供)** 操作只作用于当前节点的 L1 缓存，不会写入 etcd，因此 **不会在集群间同步**。适用于那些不需要跨节点共享的、生命周期很短的临时数据。
    -   `"Peer"`: 操作会同时作用于 L1 (本地内存) 和 L2 (etcd 分布式)，实现集群同步。这是最常用的模式。
    -   `"MemoryOnly"`: 在 `get` 操作时，只检查 L1 缓存，如果 L1 未命中，**不会** 尝试访问 etcd。

-   `tags` (array of strings): 标签。你可以为一批缓存项打上相同的标签，然后通过 `localcacheDelete` 或 `localcacheClear` 一次性删除所有带有该标签的缓存，非常适合批量失效场景。


### 前缀配置

支持为应用设置缓存前缀

```yaml
cluster:
  gossip_bindaddr: "0.0.0.0"
  gossip_bindport: 7335
  etcd:
    endpoints:
      - "127.0.0.1:2379"
   
  cache:
    prefix: "nakama"
```

### 代码示例

#### JavaScript (runtime_javascript_nakama.js)

```javascript
// InitModule
function InitModule(ctx, logger, nk, initializer) {
    // 写入一个集群同步的缓存，有效期 60 秒
    // 这个操作会写入本地内存和 etcd，并同步到其他节点
    nk.localcachePut('shared_server_message', 'Hello from Node A!', 60);

    // 写入一个只在当前节点有效的缓存
    nk.localcachePut('node_specific_counter', 1, 0, { direction: 'LocalOnly' });

    // 写入带标签的缓存
    nk.localcachePut('player:123:profile', { name: 'John Doe' }, 3600, { tags: ['player_profile', 'player:123'] });
    nk.localcachePut('player:123:inventory', { items: [1, 2, 3] }, 3600, { tags: ['player_inventory', 'player:123'] });

    // 读取缓存，如果不存在则返回 null
    let message = nk.localcacheGet('shared_server_message');
    if (message) {
        logger.info('Shared message is: ' + message);
    }

    // 删除单个缓存
    nk.localcacheDelete('shared_server_message');

    // 通过标签批量删除一个玩家的所有缓存
    nk.localcacheDelete(null, { tags: ['player:123'] });

    logger.info("Nakama JS module loaded.");
}
```

#### Lua (runtime_lua_nakama.go)

```lua
-- init.lua
local nk = require("nakama")

-- 写入一个集群同步的缓存，有效期 60 秒
-- 这个操作会写入本地内存和 etcd，并同步到其他节点
nk.localcache_put("shared_server_message", "Hello from Node A!", 60)

-- 写入一个只在当前节点有效的缓存
nk.localcache_put("node_specific_counter", 1, 0, { direction = "LocalOnly" })

-- 写入带标签的缓存
nk.localcache_put("player:123:profile", { name = "John Doe" }, 3600, { tags = {"player_profile", "player:123"} })
nk.localcache_put("player:123:inventory", { items = {1, 2, 3} }, 3600, { tags = {"player_inventory", "player:123"} })

-- 读取缓存，如果不存在则返回 nil
local message = nk.localcache_get("shared_server_message")
if message then
    nk.logger_info("Shared message is: " .. message)
end

-- 删除单个缓存
nk.localcache_delete("shared_server_message")

-- 通过标签批量删除一个玩家的所有缓存
nk.localcache_delete(nil, { tags = {"player:123"} })

nk.logger_info("Nakama Lua module loaded.")
```


## 3. 总结

* 设计上，Nakama 的集群缓存是一个优雅的 L1/L2 架构，兼顾了高性能读取（Ristretto）和集群一致性（etcd + Watch）。
* 使用上，API 非常简洁，通过 options 参数提供了灵活的控制，开发者可以根据业务场景选择是进行集群同步缓存，还是仅使用节点本地缓存。
* 注意事项，由于同步依赖 etcd，高频的写操作可能会给 etcd 集群带来压力。因此，它非常适合存储那些“读多写少”且需要在集群间共享的数据，例如：游戏全局配置、活动信息、玩家不频繁变更的核心数据等。对于需要极高频写入的场景，可能需要评估其对 etcd 的影响。