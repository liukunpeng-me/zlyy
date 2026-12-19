---
name: nb-cli-source-skills
description: nb CLI（@nocobase/cli）在本仓库的用法：运行方式、nb source（download/dev/build/test/publish/registry）、nb skills（check/install/update/remove + 20 个 skills）、nb env add 接管源码的坑
metadata:
  node_type: memory
  type: project
  originSessionId: 242cc728-aa1a-4f71-b16b-a09ff1450fbd
  modified: 2026-12-19T18:11:15.691Z
---

# nb CLI：source 与 skills（zlyy 源码操作速查）

## 在本环境里怎么跑 nb
- 仓库自带新版 CLI：`node_modules/.bin/nb`（`@nocobase/cli/2.2.58`，入口 `packages/core/cli/bin/run.js`）。老脚本仍是 `nocobase-v1`：`yarn dev`、`yarn build`、`yarn test` 等走 package.json scripts。
- openhands 用户的 `HOME=/home/openhands` 不存在，直接跑 nb 会 `EACCES mkdir '/home/openhands'`。必须带环境变量：
  - `NB_CLI_LOG_DISABLED=1` 关闭命令日志（日志默认在 `<cli home>/logs`，可用 `NB_CLI_LOG_DIR` 改路径）；
  - 或 `NB_CLI_ROOT=<可写目录>` 改变 cli home（默认 `~/.nocobase`，见 `packages/core/cli/src/lib/cli-home.ts`）；
  - `nb skills` 还会调 `npm`/`npx`，需要可写的 HOME / `npm_config_cache`，否则也会失败。
- Node 必须在 PATH：`/opt/stacks/ai-agent/openhands/env/node-v22.24.0-linux-x64/bin`。
- 现成命令模板：

```bash
sudo -n -u openhands bash -c 'cd /opt/stacks/ai-agent/openhands/projects/zlyy && export PATH=/opt/stacks/ai-agent/openhands/projects/zlyy/node_modules/.bin:/opt/stacks/ai-agent/openhands/env/node-v22.24.0-linux-x64/bin:$PATH NB_CLI_LOG_DISABLED=1 && nb --help'
```

- 当前工作区没有配置任何 nb env（`nb env list` → “No envs configured.”）。`nb api` 没 env 时只有通用 `api resource create/get/list/update/destroy/query`；配好 env 后才会按实例 swagger 生成动态命令树。
- nb 顶层主题：`api`、`app`、`backup`、`config`、`db`、`env`、`license`、`plugin`、`proxy`、`revision`、`scaffold`、`self`、`session`、`skills`、`source`，另有 `init`。

## nb source（本地源码项目）
- `nb source download`：从 npm / Docker / Git 拉取源码或镜像。
  - 常用参数：`--source/-s docker|npm|git`、`--version/-v`（npm 版本 / Docker tag / Git ref；Git 下 `latest`→`main`、`beta`→`next`、`alpha`→`develop`）、`--output-dir/-o`、`--replace/-r`、`--dev-dependencies/-D` / `--no-dev-dependencies`、`--build` / `--no-build`、`--build-dts`、`--npm-registry`、`--git-url`、`--docker-registry`、`--docker-platform auto|linux/amd64|linux/arm64`、`--docker-save` / `--no-docker-save`、`--hook-script`、`--yes/-y`、`--verbose`、`--locale en-US|zh-CN`。
  - 例：`nb source download -y --source npm --version alpha --no-build`、`nb source download --source git --version alpha --git-url=git@github.com:nocobase/nocobase.git`。
  - `--hook-script` 只在本次运行生效，钩子默认导出 `beforeDependencyInstall({ sourcePath, version, envConfig })`（git clone/npm scaffold 之后、yarn install 之前执行）。
- `nb source dev`：npm/Git 源码 env 的开发模式。`--env/-e`、`--db-sync`、`--port/-p`、`--client/-c`、`--server/-s`、`--inspect/-i <port>`。等价于 `nb dev`。是前台进程，后台跑要 nohup + 日志；结束时要把 `nocobase-v1 dev`、`tsx watch`、`rsbuild-node` 子进程整棵树一起杀。本仓库日常直接用 `yarn dev --rsbuild`（见 start-project-dev.md）。
- `nb source build [packages...]`：转发到仓库根的老 build 流程（`npm run build`）。`--cwd/-c`、`--no-dts`、`--sourcemap`、`--verbose`。可只构建指定包：`nb source build @nocobase/acl`。
- `nb source test [paths...]`：先自动重建内置 Docker 测试数据库并注入内部 `DB_*` 环境变量，再跑测试。`--cwd/-c`、`--watch/-w`、`--run`、`--allowOnly`、`--bail`、`--coverage`、`--single-thread`、`--server`、`--client`、`--db-clean/-d`、`--db-dialect postgres|mysql|mariadb|kingbase`、`--db-image`、`--db-port`、`--db-database`、`--db-user`、`--db-password`、`--verbose`。仓库里单测一般直接 `yarn test <file>`。
- `nb source publish`：把当前源码仓库作为 snapshot 版本发到 npm registry 供安装测试。`--snapshot`、`--npm-registry`、`--cwd`、`--no-build`、`--build-dts`、`--json`、`--verbose`。
- `nb source registry logs|start|status|stop`：管理 `source test`/`publish` 用的本地 Docker npm registry。

## nb skills（全局 NocoBase AI coding skills）
- 来源：GitHub `nocobase/skills`，npm 包 `@nocobase/skills`。由 nb 全局管理，状态文件 `<cli home>/skills.json`（默认 `~/.nocobase/skills.json`），缓存 `<cli home>/cache/skills/node_modules/@nocobase/skills`。
- 子命令：
  - `nb skills check [--json]`：检查全局已装 skills 是否由 nb 管理、是否有更新。
  - `nb skills install [--yes/-y] [--json] [--verbose]`：全局安装（已装时不会更新）。
  - `nb skills update [--yes/-y] [--json] [--verbose]`：更新已安装的 `@nocobase/skills`。
  - `nb skills remove [--yes/-y] [--json] [--verbose]`：移除由 nb 管理的全局 skills。
- 实现（`packages/core/cli/src/lib/skills-manager.ts`）：`resolveGlobalSkillsRoot()` = `resolveCliHomeDir('global')`；`npm view @nocobase/skills version` 查版本、`npm pack @nocobase/skills` 下载、`npx -y skills add <packageDir> -g -y --skill '*'` 安装、`npx -y skills list -g --json` 检查。
- 20 个 skill：`nocobase-acl-manage`、`nocobase-ai-builder`、`nocobase-ai-employee`、`nocobase-ai-knowledge-base-manager`、`nocobase-ai-manager`、`nocobase-data-analysis`、`nocobase-data-modeling`、`nocobase-dsl-reconciler`、`nocobase-env-manage`、`nocobase-file-manager`、`nocobase-notification-manage`、`nocobase-plugin-development`、`nocobase-plugin-manage`、`nocobase-portal-manage`、`nocobase-prototype-repro`、`nocobase-publish-manage`、`nocobase-revision`、`nocobase-ui-builder`、`nocobase-utils`、`nocobase-workflow-manage`。
- 文档：`docs/docs/en/api/cli/source/*.md`、`docs/docs/en/api/cli/skills/*.md`、`docs/docs/en/ai-dev/index.md`、`docs/docs/en/ai/claude-code/index.md`。

## 用 nb env add 接管本仓库（来自 2026-12-12 旧环境笔记）
- 不要用 `nb init --setup-mode manage-local`：会重新下载应用代码/镜像并升级，对有未提交改动/已装依赖的源码树是破坏性的。
- 顺序：装依赖 → `yarn nocobase install` → 起 app（`yarn dev --rsbuild`，端口 13000）→ 再 `nb env add`：

```bash
nb env add zlyy-src \
  --api-base-url http://127.0.0.1:13000/api \
  --auth-type basic --username <email> --password <pwd> \
  --source git \
  --app-path /opt/stacks/ai-agent/openhands/projects/zlyy \
  --app-root-path /opt/stacks/ai-agent/openhands/projects/zlyy \
  --storage-path /opt/stacks/ai-agent/openhands/projects/zlyy/storage \
  --app-port 13000 --env-file /opt/stacks/ai-agent/openhands/projects/zlyy/.env
```

- 约束：`--api-base-url` 必须以 `/api` 结尾且 `${apiBaseUrl}/__health_check` 可访问（没有跳过开关）；`nb env info` 里的 `sourcePath` 必须等于 `appPath`，不给 `--app-root-path` 会变成 `<appPath>/source`；`--app-root-path`/`--storage-path` 虽标记 deprecated 但仍是唯一入口。
- 坑：`nb db check` 要显式 `--env <name>`；没有 `nb app status`，状态看 `nb env info` 的 `appStatus`。
- 常用：`nb env list`、`nb env info <name>`、`nb env use <name>`、`nb db ps`。
