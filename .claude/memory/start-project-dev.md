---
name: start-project-dev
description: "如何以 openhands 身份完整启动 zlyy（NocoBase）开发环境，含 rsbuild: not found 的坑"
metadata:
  node_type: memory
  type: project
  originSessionId: 7d30e3e3-8400-4d53-92c9-2294fc7da1ed
  modified: 2026-12-19T17:12:30.296Z
---

启动 zlyy 项目开发环境（2026-12-20）：

```bash
sudo -n -u openhands bash -c 'cd /opt/stacks/ai-agent/openhands/projects/zlyy && export PATH=/opt/stacks/ai-agent/openhands/projects/zlyy/node_modules/.bin:/opt/stacks/ai-agent/openhands/env/node-v22.24.0-linux-x64/bin:/opt/stacks/ai-agent/openhands/env/yarn-v1.22.22/bin:$PATH && exec yarn dev --rsbuild'
```

- 端口：client 13000、server(Gateway) 13001、client-v2 13002（`/v/`）。
- 坑：`packages/core/cli-v1/src/commands/dev.js` 用 `execa('rsbuild', {shell: true})` 启动前端，openhands 用户 PATH 里没有 `node_modules/.bin`，会报 `rsbuild: not found`，导致前端 dev server 起不来、只剩 server 孤儿进程。必须把 `node_modules/.bin` 加进 PATH。
- `.env`：postgres `172.17.0.1:5432`，库 `zlyy`，schema `dev`；首页 `http://localhost:13000`，API 取 `13001/api/app:getInfo` 可返回 version 2.2.58。
- 启动后日志里有 `subAgentWebSearch.test` 的 vitest 报错可忽略。
