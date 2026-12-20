---
name: env-directory-layout
description: /env 共享环境里 Node/Yarn/pnpm/JDK/Maven/Go 的实际路径、查找规则，以及操作身份/openhands 用户约束
metadata:
  node_type: memory
  type: reference
  originSessionId: bedbcb82-50d3-4845-a70a-7f5dca9cd820
  modified: 2026-12-20T00:24:02.040Z
---

`/env` 共享环境规则（含“命令找不到先查 /env，没有就下载装进 /env 并记录”）已写入用户级全局记忆 `~/.claude/CLAUDE.md`。宿主机实际路径 `/opt/stacks/ai-agent/openhands/env`。另有 openhands 侧用户级长期记忆 `/opt/stacks/ai-agent/openhands/openhands/memory/MEMORY.md`（容器内 `/home/openhands/.openhands/memory/MEMORY.md`），同样记录了这些规则。

## 操作身份与目录（2026-12-20 用户明确要求）
- WSL 里可以继续用 `www` 用户执行/查看命令，但所有实际操作（写文件、安装、chmod/chown、改配置）都要用 `openhands` 用户（uid 10001，`sudo -n` 免密，docker 组）；不要用 root/www 写入。
- 操作范围限 `/opt/stacks/ai-agent/openhands`（对应容器 `/env`、`/projects`、`/home/openhands/.openhands`）。
- 方式：`docker exec -u openhands openhands ...`。

## 权限模式（2026-12-20 用户明确要求）
- 每次操作 WSL 前，先切换到 bypass permissions mode（`bypassPermissions`）再执行命令/改文件/装工具/docker/chmod 等操作。已写入 `~/.claude/CLAUDE.md`。
- 注意：当前会话由桌面 App 启动时未带 `--dangerously-skip-permissions`，通过工具切换 bypassPermissions 被拒绝（"session was not launched with --dangerously-skip-permissions"）；openhands 容器当时未运行，openhands 侧的 `~/.openhands/memory/MEMORY.md` 尚未同步这条规则。

## 已装入的工具（2026-12-19/20）
- Node 22.24.0：`/env/node-v22.24.0-linux-x64/bin/`（node、npm、npx、corepack），原始包在 `.resources/installers/node/`。
- Yarn 1.22.22：`/env/yarn-v1.22.22/bin/`（调用需 Node 在 PATH），原始包在 `.resources/installers/yarn/`。
- pnpm/pnpx：`/env/node-global/bin/`。
- Java/Maven/Go：`/env/jdk*/bin/`、`/env/apache-maven-3.9.16/bin/`、`/env/go-1.26.7/bin/`。
- Python：`/env` 无独立安装；openhands 容器自带 `/usr/local/bin/python3` 3.13.15、`/usr/bin/uv` 0.13.7（WSL 宿主机 /usr/bin/python3 3.14.4）。独立安装 Python 到 /env 的尝试被拦截，未完成。

## 遗留
- `/env/node-v22.24.0-linux-x64`、`/env/yarn-v1.22.22` 两个顶层符号链接仍是 root 属主（之前用 root 容器写入造成，chown 被拦截未修）。
- openhands 容器默认 PATH 只有 jdk8u、maven 的 bin 和 /usr/local/bin；/env 的 node/yarn 不在默认 PATH 中，需要完整路径或临时 PATH。

## SSH / Git 推送（2026-12-20 实测）
- `/opt/stacks/ai-agent/openhands/env/.resources/config/ssh`（`env/ssh` 软链）里有 `id_ed25519`(600)/`id_ed25519.pub`（openhands@d3412a1ecf22）、`config`、`known_hosts`、`git-credentials`、`nas`。GitHub 已认这个公钥（`Hi liukunpeng-me!`）。
- GitHub 22 端口超时，要走 `ssh.github.com:443`（`known_hosts` 里已有 `[ssh.github.com]:443`）。
- zlyy 仓库 origin 已切为 `ssh://git@ssh.github.com:443/liukunpeng-me/zlyy.git`，仓库级 `core.sshCommand` 用宿主机路径的 key/known_hosts：`ssh -i /opt/stacks/ai-agent/openhands/env/.resources/config/ssh/id_ed25519 -o IdentitiesOnly=yes -o UserKnownHostsFile=/opt/stacks/ai-agent/openhands/env/.resources/config/ssh/known_hosts -o ConnectTimeout=15`（env 自带的 `ssh/config` 写的是容器内 `/env/ssh/...`，WSL 宿主机上不存在，不能直接 `-F`）。
- 以 openhands 用户 commit/push 时要把 `/opt/stacks/ai-agent/openhands/env/node-v22.24.0-linux-x64/bin` 加进 PATH，否则 husky/lint-staged 与 pre-push hook 会报 `env: 'node': No such file or directory`。
