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
