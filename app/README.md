# WatchYourLAN Device Monitor

TOS 7 Deb 应用（iframe / .sock）：watchyourlan 的 TOS 认证网关、访问审计与 webhook 事件入口。

## 集成点

- 健康检查：`GET /api/status` 探测上游（默认 `http://127.0.0.1:8840`）
- 事件入口：`POST /v2/proxy/watchyourlan-sso/api/webhook`（配置到 watchyourlan 的 outgoing webhook）
- 审计：`GET /api/audit`，记录访问与 webhook 事件（JSONL，2MB 轮转）
- 认证：平台 `Cookie` + `X-Csrf-Token`（缺失返回 401）

## 构建与提交

```bash
python3 tos-apps/gateway-kit/generate.py --app=watchyourlan-sso
# 产物：tos-apps/watchyourlan-sso/（4 文件 + DEBIAN + bin + webui.bz2）
```

## 权限与运行时清单

| 权限/路径 | 用途 |
|---|---|
| Unix socket `/var/api/watchyourlan-sso.sock` | 平台代理 |
| `/usr/local/watchyourlan-sso/data` | 配置与审计日志 |
| User `watchyourlan-sso` | 隔离运行 |
| Shared Folder: None | 不使用共享文件夹 |
