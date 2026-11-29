---
affected_release_ids: []
fixed_release_ids: []
id: "01a22684-dd97-7989-b5e0-4a521367ca82"
project_ids: ["e4fca292-efe2-423c-a534-aca205260780"]
reference_ids: []
source_issue_id: "01a22684-dd91-7455-b407-d6cd7a652e83"
target_release_ids: []
title: "确认 UOM Server/Agent 端口号"
type: "bug"
---

# 确认 UOM Server/Agent 端口号

## User request

uom 有几个端口号

## Context

- Server（`modules/server/src/main/resources/application.yml`、`modules/server/script/Server.sh`）：HTTPS 端口 `2122`；`application.yml` 中另有注释掉的 HTTP 端口 `2121`。
- Agent（`modules/agent/src/main/resources/application.yml`、`modules/agent/script/Agent.sh`）：端口 `2123`。
- `AGENTS.md` 也注明本地运行端口为 Server `2122`、Agent `2123`。

## Result

当前默认启用 2 个后端服务端口：

- UOM Server：`2122`（HTTPS，SSL 启用，context-path `/uom`）。
- UOM Agent：`2123`（HTTP）。

核对依据：`modules/server/src/main/resources/application.yml:3-4,19-20` 配置 `server.port: 2122` 且 `ssl.enabled: true`；`modules/server/script/Server.sh:56-57` 启动参数同样指定 `--server.port=2122`。`modules/agent/src/main/resources/application.yml:2-3` 配置 `server.port: 2123`；`modules/agent/script/Agent.sh:49` 启动参数指定 `--server.port=2123`。`README.md` 的本地运行说明也写明 Server `2122`、Agent `2123`。

非默认/未启用端口：`modules/server/src/main/resources/application.yml:16-18` 的 HTTP `2121` 已注释；`Server.sh:54` 的调试端口 `3321`、`Agent.sh:47` 的调试端口 `4321` 也已注释。前端 `npm run serve` 的 `3000` 只是 README 中的开发服务器示例地址，不是 UOM 后端服务端口。
