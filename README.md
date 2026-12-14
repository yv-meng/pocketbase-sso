# PocketBase SSO Gateway

在 PocketBase 之上增加 TOS 单点登录、访问审计与 record 事件接入的 Deb 应用。

## 为什么

PocketBase 是单文件后端（SQLite + REST + 实时订阅），自带 admin UI 和用户认证，但：

- 没有 TOS 单点登录，用户需要单独维护一套 PocketBase 账号；
- 没有平台级访问审计，谁在什么时候打开了应用、触发了哪条 record 事件，管理员看不到；
- record 变更事件（create/update/delete）只在 PocketBase 内部或通过 webhook 暴露，无法进入 NAS 的统一审计/通知链路。

本应用把这三件事补上，且不修改 PocketBase 本身。

## 与 Wekan 集成版的区别

| 维度 | Wekan SSO Gateway | PocketBase SSO Gateway |
|---|---|---|
| 上游 | Wekan（看板） | PocketBase（后端） |
| 健康检查 | `GET /api/info` | `GET /api/health` |
| 事件模型 | card/list/board 事件 | collection + record 事件 |
| 事件字段 | board/card/user | collection/record/action |
| 审计语义 | 看板操作 | 数据记录变更 |
| 适配器 | `adapters/wekan.py` | `adapters/pocketbase.py` |

两者共享 gateway-kit 的认证/审计骨架，但适配器、事件语义、健康检查与配置均独立；不是同一模板改名。

## TOS 集成点

- `.sock` 模式：`/var/api/pocketbase-sso.sock`（0660），由平台 nginx 在 8181 代理。
- 认证契约：校验 `Cookie`（TMSESSNAME）与 `X-Csrf-Token`；缺失返回 401；依赖 TOS 登录与管理员授权。
- iframe 管理页：`webui.bz2`，在 TOS 桌面内打开，配置上游地址、查看健康与审计。
- 审计：JSONL，记录访问与 PocketBase record 事件，2MB 轮转。
- 打包：Deb 单包（`config.ini`、26 语言 `lang`、SVG、systemd unit、webui.bz2）。

## 结构

```
gateway-kit/            # 共享组件：socket 服务、认证、审计、适配器注册、打包器
app/                    # 生成的 PocketBase 集成应用包（Deb 源码）
  config.ini
  pocketbase-sso.lang
  pocketbase-sso.svg
  bin/
  init.d/
  webui/
  webui.bz2
```

## 构建与测试

```bash
python3 gateway-kit/generate.py \
  --app=pocketbase-sso \
  --name='PocketBase SSO Gateway' \
  --adapter=pocketbase \
  --upstream=http://127.0.0.1:8090

# 本地 socket 测试
bash gateway-kit/test_gateway.sh app pocketbase-sso

# 真实 Deb 安装测试（S4）
# 见 gateway-kit/CONTRACT.md 的测试契约
```

## 配置

| 路径 | 用途 |
|---|---|
| `/var/api/pocketbase-sso.sock` | 平台代理 socket（0660） |
| `/usr/local/pocketbase-sso/data` | 配置与审计 |
| `/usr/local/pocketbase-sso/logs` | 日志 |
| Shared Folder: None | 不使用共享文件夹 |

## 隐私

应用不接收、不存储 PocketBase 的业务数据；审计只记录事件元数据（collection、record id、action、时间）。所有数据留在 NAS 本地。

## 许可

- 应用代码：MIT（见 LICENSE）
- PocketBase 上游：MIT（不作为本仓库代码分发）
