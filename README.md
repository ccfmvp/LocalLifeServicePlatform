# 优选团购 - 本地生活服务精选平台

<!-- SHIELD.IO 徽章 -->
![Java](https://img.shields.io/badge/Java-1.8+-green.svg)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-2.3.12-brightgreen.svg)
![Redis](https://img.shields.io/badge/Redis-6.0+-red.svg)
![MySQL](https://img.shields.io/badge/MySQL-8.0-blue.svg)
![License](https://img.shields.io/badge/License-MIT-yellow.svg)

> 基于 Spring Boot + Redis 的高并发本地生活服务团购系统

## 📖 项目简介

**优选团购** 是一个面向本地生活服务场景的精选团购平台，为用户提供附近商家发现、团购抢购、社交分享等核心功能。系统重点解决高并发场景下的库存扣减、订单一致性、缓存穿透等技术难题。

## 🏠 业务场景

| 场景 | 说明 |
|------|------|
| **商家发现** | 基于LBS的附近商家搜索，支持按距离/评分排序 |
| **团购抢购** | 限时团购活动，支持高并发下单与库存控制 |
| **用户体系** | 登录注册、每日签到、用户关注 |
| **内容社区** | 笔记分享、点赞互动、粉丝推送 |

## 🛠️ 技术栈

```
├── 基础框架    Spring Boot 2.3.12 / MyBatis-Plus
├── 数据存储    MySQL 8.0
├── 缓存中间件  Redis 6.0 (Lettuce客户端)
├── 分布式组件  Redisson (分布式锁/队列)
├── 脚本语言    Lua (Redis原子操作)
└── 构建工具    Maven
```

## 📦 核心功能模块

### 1. 高并发抢购系统
- **技术实现**：Lua脚本 + Redis Stream消息队列
- **核心流程**：
  1. Lua脚本原子检查：库存>0 AND 用户未购买 → 扣减库存 + 记录购买标识
  2. Redis Stream异步下单：生产端推送消息，消费端单线程处理
  3. Pending List重试机制：消息超时/失败自动进入pending list重试

```
seckill.lua 核心逻辑：
if redis.call('exists', 'seckill:stock:' .. voucherId) == 0 then
    return 1  -- 库存不足
end
if redis.call('sismember', 'seckill:orders:' .. voucherId, userId) == 1 then
    return 2  -- 已购买
end
redis.call('decr', 'seckill:stock:' .. voucherId)
redis.call('sadd', 'seckill:orders:' .. voucherId, userId)
return 0
```

### 2. 订单一致性保障
- **分布式锁**：Redisson可重入锁 + WatchDog自动续期
- **数据库层**：乐观锁 (version字段) 防止超卖
- **消息补偿**：Pending List + 定时任务兜底

### 3. 三层缓存架构
| 层级 | 策略 | 适用场景 |
|------|------|----------|
| 第一层 | 空值缓存 | 热点key查询 |
| 第二层 | 逻辑过期 | 数据一致性要求不高 |
| 第三层 | 互斥锁 | 缓存击穿防护 |

### 4. 全局唯一ID生成器
- **实现方案**：基于Redis INCR的时间戳移位算法
- **ID结构**：`timestamp << 32 | sequence`
- **优势**：趋势递增、支持分片、可反解时间

### 5. LBS地理位置服务
- **技术选型**：Redis Geo
- **功能实现**：
  - 附近商家搜索（5km范围）
  - 按距离排序返回
  - 支持分页（cursor式游标）

### 6. 用户签到系统
- **技术选型**：Redis BitMap
- **存储设计**：`sign:{userId}:{yyyyMM}`
- **查询优化**：BITFIELD命令一次性读取整月签到数据

## 🔥 技术亮点

> 以下均为基于源码的客观实现描述

| 亮点 | 技术关键词 | 说明 |
|------|-----------|------|
| **高并发扣减** | Lua + Redis原子操作 | 库存扣减与购买记录在单次Redis执行中完成 |
| **异步订单处理** | Redis Stream | 生产端与消费端解耦，支持消息持久化和重消费 |
| **缓存穿透防护** | 空值缓存 + 布隆过滤器 | 恶意攻击场景下保护数据库 |
| **缓存击穿防护** | 互斥锁 + 逻辑过期 | 热点key过期时避免大量并发回源 |
| **缓存雪崩防护** | 随机TTL + 多级过期 | 避免大量key同时过期引发数据库压力 |
| **分布式锁** | Redisson + WatchDog | 锁自动续期，避免业务超时导致死锁 |
| **订单幂等性** | 用户-商品唯一约束 + Lua校验 | 防止重复下单 |
| **消息可靠性** | Pending List + 定时扫描 | 死信补偿，保证最终一致性 |

## 🚀 快速开始

### 环境要求
- JDK 1.8+
- Maven 3.6+
- Redis 6.0+
- MySQL 8.0+

### 配置修改
```yaml
# application.yaml
spring:
  redis:
    host: localhost
    port: 6379
  datasource:
    url: jdbc:mysql://localhost:3306/hm-dianping
    username: root
    password: your_password
```

### 启动步骤
```bash
# 1. 导入数据库
mysql -u root -p < sql/init.sql

# 2. 启动应用
mvn spring-boot:run

# 3. 访问接口文档
http://localhost:8080
```

## 📁 项目结构

```
hm-dianping/
├── src/main/java/com/hmdp/
│   ├── controller/          # 控制层
│   ├── service/impl/       # 业务实现
│   ├── dto/                 # 数据传输对象
│   ├── entity/             # 实体类
│   ├── config/             # 配置类
│   └── utils/              # 工具类
├── src/main/resources/
│   ├── lua/                # Lua脚本
│   └── application.yaml    # 配置文件
└── sql/
    └── init.sql            # 数据库初始化脚本
```

## 📊 核心代码说明

### VoucherOrderServiceImpl.java
订单服务核心实现，包含：
- 抢购下单（Lua脚本调用）
- Redis Stream消息生产
- 异步订单消费（单线程消费者）
- Pending List重试补偿

### CacheClient.java
三级缓存工具类：
- `queryWithPassThrough()` - 空值缓存模式
- `queryWithMutex()` - 互斥锁模式
- `queryWithLogicalExpire()` - 逻辑过期模式

### RedisIdWorker.java
全局ID生成器：`(timestamp << 32) | sequence`

## 📝 License

MIT License

---

**Star ⭐ 支持一下，让更多人看到这个项目**
