<div align="center">

# Shop & Coupon Hub

**高并发电商交易 × 分库分表优惠券微服务系统（Monorepo 后端工程作品集）**

[![CI](https://github.com/ssda56/shop-coupon-hub/actions/workflows/ci.yml/badge.svg)](https://github.com/ssda56/shop-coupon-hub/actions/workflows/ci.yml)
[![Python 3.12](https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-Async-009688?logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com/)
[![MySQL 8.4](https://img.shields.io/badge/MySQL-8.4%20Sharding-4479A1?logo=mysql&logoColor=white)](https://www.mysql.com/)
[![Redis Lua](https://img.shields.io/badge/Redis-Lua%20%2B%20ARQ-DC382D?logo=redis&logoColor=white)](https://redis.io/)
[![TCC + Outbox](https://img.shields.io/badge/Consistency-TCC%20%2B%20Outbox-6B4FBB)](#系统架构)

*完整电商交易服务（`shop-hub`）与高并发分片发券服务（`coupon-hub`）通过轻量异步 `coupon-sdk` 解耦协作，落实 Database per Service、TCC + Transactional Outbox、Redis Lua 原子抢券与百万行流式导入。*

[系统架构](#系统架构) · [核心工程亮点](#核心工程亮点) · [仓库结构](#仓库结构) · [快速联调](#快速开始与联调) · [压测与验证](#压测与自动化校验)

</div>

---

## 系统架构

```mermaid
flowchart LR
    U[买家 / 商家 / 演示控制台] --> S[Shop Hub :8002\n电商交易 · 鉴权 · 订单 · 售后 · AI 导购]
    U --> C[Coupon Hub :8001\n高并发发券 · 领券中心 · 责任链校验]

    S --> SDK[coupon-sdk\n轻量异步 HTTPX + Pydantic 客户端]
    SDK -->|Try: lock / Confirm: redeem / Cancel: release| C

    S --> SDB[(MySQL 8.4\nshop_db\n订单 · 库存乐观锁 · t_coupon_outbox)]
    S -. 后台协程指数退避补发 .-> SDK

    C --> R[(Redis\nLua 原子抢券 · @idempotent 幂等 · ARQ 队列)]
    R --> W[ARQ 异步落库 Worker\n批量分片写入]
    W --> CDB[(MySQL 8.4 分库分表\ncoupon_db_0 / coupon_db_1\n2库 × 4表 = 8分片)]
    C --> CDB
```

> **微服务物理边界**：`shop-hub` 与 `coupon-hub` 严格遵守 **Database per Service**，独立进程、独立端口、独立数据库；`shop-hub` 零 Redis 强依赖，当 `coupon-hub` 不可用时支持按原价优雅降级下单。

---

## 核心工程亮点

### 1. Shop Hub（`shop-hub/` · 端口 `8002`）
- **交易强一致性与防死锁**：多商品下单按 `product_id ASC` 固定加锁顺序 + MySQL 乐观锁扣减库存防超卖；`uk_user_idem` 保障事务级下单幂等；冻结商品价格与收货地址快照。
- **跨服务 TCC + Transactional Outbox**：下单阶段调用 `coupon-sdk` 执行 `lock` 锁券（失败即时 `release` 回滚）；支付核销（`REDEEM`）与取消/超时关单释放（`RELEASE`）与订单状态更新**同事务写入 `t_coupon_outbox`**，后台协程指数退避补偿投递，保障最终一致。
- **优雅降级与完整电商闭环**：`coupon-hub` 异常时可按原价降级下单；内置 JWT + Argon2 鉴权、买家/商家 RBAC、购物车、商品评价与商家回复、售后退款、流式降级 AI 导购助手与三视图零构建演示台。

### 2. Coupon Hub（`coupon-hub/` · 端口 `8001` + ARQ Worker）
- **Redis Lua 原子抢券 + ARQ 异步削峰**：单次 Lua 原子脚本完成有效期校验、单人限领校验与库存扣减，彻底杜绝超卖与重复领取，抢券成功后投递 ARQ 异步批量落库。
- **应用层分库分表 + 雪花 ID**：2 个物理库（`coupon_db_0` / `coupon_db_1`）× 每库 4 张分表 = 8 分片，避免奇偶倾斜，支持平台通用券（`shop_number=0`）与店铺券。
- **百万行 Excel 流式推送防 OOM**：O(1) 内存流式解析百万行发券任务，按分片聚合批量入库，内置 RSS 内存峰值压测脚本。
- **责任链校验 + `@idempotent` 异步幂等装饰器**：分层校验优惠券模板参数（空参 → 规则 → 时间 → 库存），基于 Redis 状态机 + Lua 安全释放统一防护接口重复提交与 Worker 重复消费。

### 3. Coupon SDK（`coupon-hub/sdk/`）
- 零业务耦合的轻量异步客户端（仅依赖 `httpx` + `pydantic`），提供 `preview`、`lock`、`redeem`、`release` 完整 TCC 接口与超时重试封装，在 Monorepo 中由 `shop-hub` 通过相对路径 `../coupon-hub/sdk` 开箱即用。

---

## 仓库结构

```text
shop-coupon-hub/
  README.md                   # 本总览文档
  .github/workflows/ci.yml    # 双服务 + SDK 统一 CI（Ruff + Mypy + Pytest）
  shop-hub/                   # 电商交易微服务（FastAPI + SQLAlchemy 2 + Alembic + Outbox）
    app/                      # 核心业务、TCC Outbox、AI 导购、鉴权与路由
    alembic/                  # shop_db 迁移脚本
    scripts/                  # init_shop_db.py 等初始化工具
    tests/                    # 单元与契约测试
    web/                      # 三视图零构建商城演示台
    README.md                 # Shop Hub 详细说明
    ARCHITECTURE.md           # Shop Hub 架构设计
  coupon-hub/                 # 高并发优惠券微服务（FastAPI + 2x4 分片 + Redis Lua + ARQ）
    app/                      # 责任链、@idempotent、分片路由、Lua 抢券、ARQ Worker
    sdk/                      # 独立可安装的轻量异步 coupon-sdk
    scripts/                  # init_sharded_db.py、百万行流式压测、并发抢券压测
    tests/                    # 单元与高并发模拟测试
    web/                      # 零构建发券控制台与领券中心 (/center)
    README.md                 # Coupon Hub 详细说明
    ARCHITECTURE.md           # Coupon Hub 架构设计
```

---

## 快速开始与联调

### 1. 安装依赖（`uv` 自动关联本地 `../coupon-hub/sdk`）

```powershell
# 安装 coupon-hub 依赖
cd coupon-hub && uv sync

# 安装 shop-hub 依赖（自动以 editable 模式关联 ../coupon-hub/sdk）
cd ..\shop-hub && uv sync
```

### 2. 配置环境变量并初始化数据库

分别在 `coupon-hub/` 和 `shop-hub/` 下复制 `.env.example` 为 `.env`，填入你的 MySQL 8.4 与 Redis 配置后初始化：

```powershell
# 初始化 coupon-hub 2库×4表分片
cd coupon-hub && uv run python scripts/init_sharded_db.py

# 初始化 shop-hub 业务库并执行迁移
cd ..\shop-hub && uv run python scripts/init_shop_db.py && uv run alembic upgrade head
```

### 3. 启动双服务联调

```powershell
# 终端 1：Coupon Hub API（控制台 http://127.0.0.1:8001 ，领券中心 /center）
cd coupon-hub && uv run uvicorn app.main:app --reload --port 8001

# 终端 2：Coupon Hub ARQ 异步落库 Worker
cd coupon-hub && uv run arq app.worker.arq_worker.WorkerSettings

# 终端 3：Shop Hub API（商城演示台 http://127.0.0.1:8002 ，Swagger /docs）
cd shop-hub && uv run uvicorn app.main:app --reload --port 8002
```

---

## 压测与自动化校验

```powershell
# Shop Hub 静态检查与单元测试
cd shop-hub
uv run ruff check . && uv run mypy app && uv run pytest tests/unit -q

# Coupon Hub + SDK 静态检查与单元测试
cd ..\coupon-hub
uv run ruff check . && uv run mypy app && uv run pytest tests/unit sdk/tests -q

# Coupon Hub 百万行 Excel 流式 O(1) 内存压测 & 离线并发抢券压测
uv run python scripts/bench_excel_1m.py --rows 1000000 --batch-size 1000
uv run python scripts/bench_claim_concurrency.py --embedded --unique-users --requests 1000 --concurrency 100 --stock 100
```

更多单服务细节请分别阅读 [shop-hub/README.md](shop-hub/README.md)、[shop-hub/ARCHITECTURE.md](shop-hub/ARCHITECTURE.md)、[coupon-hub/README.md](coupon-hub/README.md) 与 [coupon-hub/ARCHITECTURE.md](coupon-hub/ARCHITECTURE.md)。
