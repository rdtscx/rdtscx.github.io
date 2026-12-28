# rdtscx 站点规范（AI 可读，长期生效）

> 本文件是 `rdtscx.github.io` 根站与 rdtscx 名下全部备份/镜像仓库的唯一规范来源。
> 任何 AI 或维护者在改动本站族页面、下载区、自动同步流程前，必须先完整读取本文件。
>
> **触发约定**：用户说「备份这个站点 / 备份这个项目 / 帮我镜像这个仓库」，或给出上游仓库地址、项目名、介绍文章时，视为授权按 **§12 端到端流程**自主执行到底——建仓库、镜像代码与安装包、写映射页、开 Pages、登记根站、线上验收、交付，不再逐步征求确认。只有 §12.0 列出的三种阻塞情况才需要打断用户。

## 0. 为什么做这些站

建这些仓库只有一个原因：上游哪天删库、改名、或者关起门来转成私有，从我这里还能照常把软件下走。

所以有一条得守住：凡是能下载的东西，都先搬进我自己的仓库。源码、tag、每个版本的全部安装包，一样不能少；页面上不出现指向上游的下载地址。判断标准很直接——把上游当成已经不存在，页面还能点开就下，才算过关。

这条规矩写在文档里，不摆到页面上。访客是来找软件、看怎么装的，不是来听我们怎么备份。页面正文只讲项目本身，下载区顶部留一句「下面的安装包托管在本仓库 Releases」就够，不必再解释同步频率、只增不删这些流程。

## 1. 适用范围

- 根站：`https://rdtscx.github.io/`（仓库 `rdtscx/rdtscx.github.io`）
- 软件映射页（仓库首页即站点页）：`/Android-AI-gateway/`、`/sii-browser-backup/`、`/AccessibilityManagerPro/`、`/shurufa/`、`/alma-backup/`、`/agora-backup/`、`/kelivo-backup/`、`/rikkahub-backup/`、`/conduit-backup/`、`/gpt_mobile-backup/`、`/dsh-go-backup/`、`/ds-harness-remote-backup/`、`/ufi-tools-backup/`、`/anyims-backup/`
- 纯站点页：`/tariff/`、`/arpu/`、`/tc/`、`/fp/` 等
- 后续新增的所有备份站、镜像站仓库同样适用，无例外；新站一律按 §12 接入。

## 2. 站点拓扑与根站职责

- 根站只做仓库索引：卡片列出仓库名、简介、语言、更新时间、站点路径。
- 根站**不得**出现任何安装包下载直链，**不得**列出「版本号 + 体积」形式的版本清单。
- 根站对软件类仓库只登记两项数据：版本数量 `count`、最新版本号 `latest`，用于标记「软件」分类与跳转映射页。
- 每个仓库的可下载内容只在**该仓库映射页的页尾下载区**呈现。

## 3. 下载区规范（核心）

### 3.1 位置与形态

- 下载区以 `<div class="dlx" id="download">` 内联在映射页 `index.html` 中，**位于正文之后、`<footer>` 之前**。
- **禁止**：单独生成 `downloads.html` 二级页；在页面顶部或中部放“全部版本下载页”“立即下载”一类蓝色跳转文字；根站页尾放下载入口。
- 页面正文可以写作“最新版本 X”，但不得给出下载链接。

### 3.2 内容结构

- 区块标题：`下载`，右侧显示「N 个版本 · M 个文件」。
- 版本按版本号从新到旧排列；**最新版本默认展开**，其余版本为可折叠 `<details>`。
- 每个版本摘要行：版本号、`最新` 徽标（仅第一条）、收录日期、文件数、总体积。
- 展开后：该版本全部可下载文件，以 chip 形式列出文件名与体积，点击直接下载。
- 每个版本附**该版本的更新记录**（取自 Release body，去 Markdown 符号后保留 4 行、上限约 420 字），并给「完整更新记录见本仓库 Release」链接。
- 区块底部一行：`仓库：rdtscx/<repo> · 上游：<owner>/<repo>`。

### 3.3 文件命名与展示

- 多插件项目（如 fcitx5）文件名过长时，chip 显示压缩标签：`主程序 · arm64-v8a`、`rime · arm64-v8a` 等，完整文件名放在 `title` 悬浮提示。
- 版本日期标注为“收录 YYYY-MM-DD”，指本站收录该版本的时间；**不要**把镜像时间当作上游发布日期。
- 只展示用户可用的安装包（`.apk` 等）；`build-metadata*.json` 一类 CI 元数据不入库、不上页面。

### 3.4 下载来源（硬性要求）

- 上游每个正式 Release 的**全部可下载资产**（apk / ipa / hap / aab / zip / dmg / exe / deb / rpm / 校验清单等）都必须镜像到本仓库 Releases，只增不删；上游删除后本地仍可下载。仅 `build-metadata*.json`、`SHA256SUMS*`、`appcast*.xml`、`*.md` 这类纯 CI 元数据可不入库。
- 页面下载区只展示用户可安装的包（`.apk`、`.zip`、`.dmg`、`.exe`、`.deb`、`.rpm`、`.ipa`、`.hap`、`.AppImage`），`.aab`、校验清单与元数据不上页面。
- 安装包必须**先镜像到用户自有仓库**（`rdtscx/<repo>` 的 Releases），页面内所有下载地址只能指向 `github.com/rdtscx/...`。
- **禁止**任何形式的上游直链（`github.com/<upstream>/...`、F-Droid、Jenkins、Google Play 等第三方链接）。
- 上游仓库被删除、改名、转为私有，本站下载都必须依然可用。
- 页面不写“已完整镜像”“长期有效”“不使用上游链接”这类说明性长句，最多一句：`下面的文件全部托管在本仓库 Releases…`。
- 备份制度本身不上页面（见 §0）：不解释同步频率、只增不删、上游失效仍可下载，这些只留在文档与仓库 README 里。
- 页面内所有指向 GitHub 的链接必须写完整所有者：`https://github.com/rdtscx/<repo>/...`。禁止省略 `rdtscx/`（曾因 `/releases/tag/<tag>` 缺所有者导致全部关联链接 404）。
- 镜像完成后必须做**摘要一致性校验**：以 GitHub Release 资产 API 的 `digest` 字段逐一比对上游与本仓库，全部一致才算完成；不要用下载回来的字节比对（Release 资产走 CDN，短时间会返回旧副本）。

## 4. 视觉规范

- 统一使用根站视觉语言：同一套 CSS 变量（`--bg`、`--text`、`--dim`、`--accent`、`--line` 等）、卡片圆角、`rise` 入场动画、粘性顶栏、等宽字体（ui-monospace）显示版本号。
- 下载区样式自包含（`dlx-` 前缀），深浅色跟随 `prefers-color-scheme`，不依赖宿主页面变量时给出回退值。
- 尊重 `prefers-reduced-motion`：动效可关闭。
- 页面语言为简体中文，商务简洁，不用 Emoji，不用感叹式营销文案。

## 5. 数据与页面一致性

- 版本数量与最新版本号以**本仓库实际 Releases** 为准；页面数据与 Release 不一致时，先修数据再展示。
- 根站 `scripts/sync.py` 在注入数据块时同时写入仓库列表快照 `SNAPSHOT`；GitHub API 被限流或不可达时，前端用快照兜底渲染，不出现空白页。
- 根站首屏直接用本地缓存或 `SNAPSHOT` 渲染列表，GitHub API 只做后台增量刷新；接口失败时状态灯降级为「使用本地快照」，列表与链接不得消失。
- 根站数据块位于 `index.html` 的 `/* SYNC:START … SYNC:END */` 标记内，**禁止手改该块内容**，只能由脚本生成。

## 6. 同步机制

- 每个备份仓库每天 **08:00 / 20:00（北京时间）** 各同步一次上游：镜像代码与 Release 安装包（只增不删），随后重建页尾下载区并提交推送。
- GitHub Actions 的 cron 用 UTC，写作 `0 0 * * *` 与 `0 12 * * *`。
- 根站同一时刻（08:00 / 20:00）拉取各仓库 Releases，更新 `APPINFO`（版本数量、最新版本号）与仓库索引；有新版本时自动映射到对应映射页。
- 镜像与重建不得覆盖站点自有文件：同步上游代码时排除 `index.html`、`scripts/`、`.github/`、`upstream.json`、`README.md`。
- 推送使用 HTTPS + 含 `repo`、`workflow` scope 的令牌即可；令牌若不含 `workflow` scope，则改用 SSH 远端 `git@github.com:rdtscx/<repo>.git`。
- 镜像的上游项目 `.gitignore` 常把 `scripts/` 列为忽略项，`scripts/build_downloads.py` 必须 `git add -f` 强制入库；CI 的刷新步骤会先校验该文件存在，缺失即失败退出。
- 镜像 tag 只增不删：用 `git fetch --no-tags --force upstream '+refs/tags/*:refs/tags/*'` 对齐本地，再只推送远端缺失的 tag，避免上游重打同版本 tag 导致 `would clobber existing tag` 直接中断。
- 上游改名时（如 `wanwuwww/Sii` → `wanwuwww/Sii-Browser`），需同步更新 workflow 的 `UPSTREAM_REPO`、`scripts/build_downloads.py` 的 `up` 字段与仓库简介链接。

## 7. 上游跟随（强制，备份站与引用型站点同时适用）

上游仓库改名、迁移组织、默认分支从 `main` 改 `master` 时，本站必须自动跟上，不允许人工改 workflow 才算修好；旧名被他人占用后 GitHub 的 301 重定向会失效，写死上游名等于定时炸弹。

### 7.1 上游关系登记

- 每个存在上游的仓库（备份站、镜像站、引用型站点）根目录必须有 `upstream.json`：

```json
{
  "repo": "wanwuwww/Sii-Browser",
  "branch": "auto",
  "mode": "mirror",
  "aliases": ["wanwuwww/Sii"],
  "resolved_at": "2026-11-27T10:45:56Z",
  "history": [{"from": "wanwuwww/Sii", "to": "wanwuwww/Sii-Browser", "at": "2026-11-27T10:45:56Z"}]
}
```

- `branch` 固定写 `auto`（跟随上游默认分支），**禁止**硬编码 `main` / `master`。
- `mode` 取 `mirror`（镜像代码与 Release）或 `reference`（只维护引用与页脚上游链接，不镜像代码）。
- `aliases` 由脚本自动累积历史名，勿手删；`history` 保留最近 12 次改名记录。
- 没有上游关系的自建站点（`tariff`、`arpu`、`tc`、`fp` 等）不需要 `upstream.json`，其余规则不受影响。

### 7.2 解析脚本

- 仓库根 `scripts/resolve_upstream.py`，以根站同名文件为准（新增仓库直接复制，勿各自改写）。
- 每次同步先跑 `python3 scripts/resolve_upstream.py --apply --repo-name "${GITHUB_REPOSITORY#*/}"`，由它：
  1. 用 `gh api repos/<upstream>` 拿到真实 `full_name` 与 `default_branch`（GitHub 会跟随改名 301）；
  2. 当前名 404 时回退 `aliases` 逐个探活，找回改名后的仓库；
  3. 改名时回写 `upstream.json`（含别名与历史）、`scripts/build_downloads.py` 里对应仓库的 `up` 字段、仓库简介中的上游地址；
  4. 输出 `repo` / `branch` / `status` / `renamed` 四个 Actions 输出。
- 上游彻底删除或转私有时输出 `status=missing`，流程跳过镜像、保留本地已有内容，页面照常可用。

### 7.3 工作流要求

- workflow 的第一个 job 必须是 `resolve-upstream`；后续 job 通过 `needs.resolve-upstream.outputs.repo` / `.branch` 取上游名与分支，**禁止**在工作流里写死上游。
- 模板：`scripts/templates/sync-upstream.yml` + `scripts/templates/upstream.example.json`，复制后填好真实上游即可，代码与 Release 镜像、tag 只增、页尾重建均已内置。
- 引用型站点：从模板删掉 `mirror-code` / `mirror-releases`，保留 `resolve-upstream` 与 `refresh-downloads`。
- 同步时排除 `upstream.json` 与 `scripts/`，避免被上游文件覆盖。
- 上游解析成功但代码拉取失败必须 `::error::` 并以非零退出，禁止只留 `::warning::` 静默跳过（曾因分支写错 `main`，`shurufa` 连续多日「同步成功」但镜像步骤一直跳过）。

### 7.4 改名演练（验收方式）

1. 把 `upstream.json` 的 `repo` 改回旧名（如 `wanwuwww/Sii`），清空 `aliases`；
2. 手动触发 `sync-upstream`；
3. 确认 run 成功、`upstream.json` 已回写新名、`aliases` 含旧名、`build_downloads.py` 的 `up` 已更新、页面页脚上游链接指向新地址。
4. 新建仓库没有历史旧名时跳过本演练，改在 §12.10 用一次 `workflow_dispatch` 验证解析与镜像链路。

## 8. 新增备份站接入清单

细分动作见 §12（含命令）；本清单只作核对：

1. 新建或复用 `rdtscx/<repo>`，开启 Pages（legacy，`main` 分支根目录）。
2. 登记 `upstream.json`（`repo`、`branch: auto`、`mode: mirror|reference`），放入 `scripts/resolve_upstream.py` 与 `.github/workflows/sync-upstream.yml`；无上游的自建站点跳过此步。
3. 克隆上游全部 Release 资产到本仓库 Releases（只增不删，失败重试，幂等跳过已存在资产）。
4. 复制 `scripts/build_downloads.py`，在 `APPS` 字典登记 `title`、`up`（上游全名）、`group`（是否多插件）。
5. 编写映射页 `index.html`：项目介绍（定位、能力、安装要求、来源说明）+ 页尾 `<!-- DLX:START -->…<!-- DLX:END -->` 下载区。
6. 运行 `python3 scripts/build_downloads.py <repo>` 注入下载区。
7. 新建 `.github/workflows/sync-upstream.yml`：双 cron、镜像上游、重建下载区、提交推送。
8. 在根站登记：运行 `GITHUB_TOKEN=... python3 scripts/sync.py`，确认 `APPINFO` 出现该仓库的 `count`/`latest`。
9. 线上验收：映射页命中 `id="download"`，版本数与 Release 数一致，页面无上游下载链接。

## 9. 文案与事实

- 页面只写可从仓库事实核实的内容（包名、ABI、许可证、端点、版本号）；不确定信息标【待确认】，不编造。
- 介绍页结构建议：一句话定位 → 解决什么问题 → 主要能力 → 安装/使用 → 文档 → 页尾下载区。
- 不写空洞客套话，不堆叠营销形容词。
- 上游没有 LICENSE 文件时，页面写「许可证 未声明」并标【待确认】，不得自行推断为某个开源协议。

## 10. 脚本与技术索引

| 文件 | 作用 |
| --- | --- |
| 根站 `scripts/sync.py` | 拉取账号仓库与 Releases，注入 `APPINFO` / `EXTRA` / `SNAPSHOT` |
| 根站 `index.html` | 仓库索引页；数据块由脚本注入 |
| 各仓库 `scripts/build_downloads.py` | 生成本仓库页尾下载区并注入 `index.html` |
| 各仓库 `index.html` | 映射页正文；`DLX` 标记块由脚本维护 |
| 各仓库 `.github/workflows/sync-upstream.yml` | 双 cron：先跟随上游 → 镜像 → 重建 → 推送 |
| 各仓库 `upstream.json` | 上游关系登记（真实全名、auto 分支、历史别名） |
| 各仓库 `scripts/resolve_upstream.py` | 跟随上游改名与默认分支变更，回写配置 |
| `scripts/templates/sync-upstream.yml` | 新仓库接入模板（备份站与引用型站点通用） |
| 根站 `sites.json` | 站外条目清单（可选） |

- 数据来源统一为 `https://api.github.com/repos/rdtscx/<repo>/releases?per_page=100`，只统计已发布、非草稿、非预发布版本。
- 生成脚本仅依赖 Python 标准库与 `gh` CLI（本地镜像、发布资产时使用）。

## 11. 验收清单

- [ ] 根站无下载直链、无版本体积清单。
- [ ] 映射页下载区在页尾，`id="download"` 存在。
- [ ] 最新版本默认展开，其余可折叠，文件数 = Release 资产数。
- [ ] 每个版本有更新记录与 Release 链接。
- [ ] 所有下载地址指向 `rdtscx` 自有仓库。
- [ ] 页面风格与根站一致，深浅色正常。
- [ ] 双 cron 工作流存在，且不会覆盖站点自有文件。
- [ ] `upstream.json` 存在、`branch` 为 `auto`，workflow 未写死上游名。
- [ ] 根站 `APPINFO` 含该仓库 `count`/`latest`。
- [ ] 上游与本仓库每个 Release 资产的 `digest` 全部一致（§3.4）。
- [ ] 页面正文没有备份制度说明（§0），下载区只留一句托管说明。
- [ ] 仓库没有残留上游 CI 工作流，也没有因 tag 推送产生的多余 run。

## 12. 端到端备份流程（AI 执行手册）

> 目标：一句话触发，一次跑完，交付一个和既有备站同质感的站点。
> 全程使用简体中文、无 Emoji；命令在 `vm`（Linux）环境执行，`gh` 版本可能较旧（2.4.0），注意 §13 的兼容写法。

### 12.0 预检

1. 完整读取本文件；同时打开 1 个最近建成的同类备站作为骨架（Android 应用取 `rdtscx/agora-backup`，桌面端取 `rdtscx/alma-backup`，Flutter 取 `rdtscx/kelivo-backup`）。
2. 令牌：用户给了 GitHub 令牌就直接用（环境变量 `GH_TOKEN`），先 `gh api user -q .login` 确认身份；再核 scope 是否含 `repo`、`workflow`（`curl -sI -H "Authorization: token $GH_TOKEN" https://api.github.com/user | grep x-oauth-scopes`）。
3. 解析上游：`owner/repo`。用户只给项目名或介绍文章时，先确认唯一上游仓库（`gh search repos` 或文章内链接），不要凭印象猜仓库名。
4. 只有下面三种情况才打断用户（一次性说明，不逐步追问）：
   - 上游 404 且搜不到改名线索；
   - `rdtscx/<name>` 已存在且不是本流程产物（避免覆盖别人的站）；
   - 上游没有任何正式 Release（可继续做：镜像代码、页面正文写明「上游暂未发布安装包」，下载区留空）。

### 12.1 采集上游事实（页面正文的唯一素材）

```bash
export GH_TOKEN=<令牌>
gh api repos/<UP> -q '.full_name,.default_branch,.description,.language,.stargazers_count,.license.spdx_id,.created_at,.pushed_at'
gh api repos/<UP>/releases --paginate -q '.[]|"\(.tag_name)\t\(.published_at)\t prerelease=\(.prerelease)"'
gh api repos/<UP>/releases --paginate | python3 -c '...统计资产数与体积...'
git clone --depth 1 https://github.com/<UP>.git src   # 读 README、docs、build.gradle/manifest 等
```

要拿到：定位一句话、解决的问题、主要能力（4–6 条）、系统要求（版本/依赖/权限）、安装与更新步骤、注意事项、包名 / minSdk / ABI / 许可证、README 里的实测环境。
写作纪律见 §9：**只写能核实的事实**，拿不到就标【待确认】，不编造星标、下载量、兼容列表。

### 12.2 建仓库

```bash
REPO=<上游名小写>-backup          # 例：AnyIMS → anyims-backup；上游名本身即站点名时可沿用（shurufa）
gh repo create rdtscx/$REPO --public --description "<Title> 个人镜像备份站 - 上游: <UP>"
gh api -X PATCH repos/rdtscx/$REPO -f homepage="https://rdtscx.github.io/$REPO/" -f has_wiki=false -f has_projects=false
gh api -X PUT repos/rdtscx/$REPO/topics --input - <<'EOJ'
{"names":["android","mirror","backup"]}
EOJ
```

- 简介格式固定：`<Title> 个人镜像备份站 - 上游: <owner>/<repo>`（根站卡片直接取这行文字）。
- `topics` 必须用 `--input` 传 JSON（`-f "names[]=x"` 会报 `names wasn't supplied`）。

### 12.3 导入源码（先删上游 CI）

```bash
git clone https://github.com/<UP>.git src && cd src
rm -rf .github                                  # 关键：上游 workflow 一旦随 tag 树进入仓库，推送 tag 会自动触发它
git remote set-url origin https://github.com/rdtscx/$REPO.git
git config user.name "rdtscx" && git config user.email "rdtscx@users.noreply.github.com"
```

- 保留上游完整提交历史与 tag（源码溯源）；只排除 `.github`。
- 不修改上游代码、不动 `.gitignore`（需要时用 `git add -f` 强制入库站点文件）。
- 上游默认分支不是 `main` 时，先把本地分支改名为 `main` 再推。

### 12.4 推送 main 与 tag（避免触发上游 CI）

首选：临时关闭 Actions → 推 tag → 立刻恢复。

```bash
git add -A && git add -f scripts/build_downloads.py scripts/resolve_upstream.py upstream.json .github/workflows/sync-upstream.yml
git commit -m "site: 初始化 <Title> 镜像备份站（映射页、页尾下载区脚本、上游跟随工作流）"
git push -q -u origin main
gh api -X PUT repos/rdtscx/$REPO/actions/permissions --input - <<'EOJ'
{"enabled":false}
EOJ
git push -q origin --tags
gh api -X PUT repos/rdtscx/$REPO/actions/permissions --input - <<'EOJ'
{"enabled":true}
EOJ
```

- 若直接推 tag 后发现 `Release Build & Publish` 一类上游流水线被触发：`gh run list --repo rdtscx/$REPO` 查 id，`gh api -X POST repos/rdtscx/$REPO/actions/runs/<id>/cancel` 取消；已经跑完的 run 会覆盖资产，按 §12.6 的回滚步骤恢复上游原始字节。
- 首推 main 时 `.github` 已在同一提交内删除，因此 main 推送不会触发任何上游 CI。

### 12.5 写站点文件（固定 6 件套）

| 文件 | 来源 | 要点 |
| --- | --- | --- |
| `index.html` | 复制同类备站骨架，只改正文 | 正文顺序：一句话定位 → 解决的问题 → 主要能力 → 系统要求（表格）→ 安装与更新 → 注意事项 → 来源与文档 → `<!-- DLX:START --><!-- DLX:END -->` 占位 |
| `README.md` | 照 `agora-backup` 的结构改写 | 三行定位 + 源码/安装包/下载站三条说明 + 站点、镜像仓库、上游三个链接 + 手动同步说明 |
| `upstream.json` | 新建 | `repo`、`branch:"auto"`、`mode:"mirror"`、`aliases:[]`、`history:[]`、`resolved_at`、`branch_resolved` |
| `scripts/build_downloads.py` | 复制同类备站的最新版 | 在 `APPS` 顶部加一条：`'<repo>': dict(title='<Title>', up='<UP>', group=False)`；多插件项目才 `group=True`；只有 APK 才 `show='apk'` |
| `scripts/resolve_upstream.py` | 直接复制根站同名文件 | 不改写 |
| `.github/workflows/sync-upstream.yml` | 复制 `scripts/templates/sync-upstream.yml` 或同类备站现成文件 | 双 cron 不动；`UPSTREAM_REPO` 只出现在 `resolve-upstream` 输出引用处 |

- 正文**禁止**出现下载链接、版本+体积清单、“立即下载”。可以写「最新版本 vX.Y.Z」。
- 正文只讲项目本身；不写备份流程、同步频率、“上游失效仍可下载”这类制度文字（§0）。许可证、包名这类事实照常写，不做说明性发挥。
- `index.html` 的 meta：`<title><Title> 镜像备份站</title>` + 一句 description。
- 正文用 `ul`/`ol`/`table` 排布，`table` 用于「检查项 | 要求」这类对照信息。
- 站点自有文件不要写进上游会同步的路径（上游 `scripts/` 会被排除，安全；`docs/` 会被覆盖，别放站点文件）。

### 12.6 镜像 Release 与资产（只增不删）

```bash
# 1) 建 Release（标题、正文原样搬运，目标 main）
gh release view <tag> --repo <UP> --json body -q .body > body.md
gh release create <tag> --repo rdtscx/$REPO --title "<上游标题>" --notes-file body.md --target main

# 2) 拉资产（gh 2.4.0 的 release download 不支持 --clobber，用 curl）
gh api repos/<UP>/releases --paginate > up.json
# 逐条：tag / name / size / browser_download_url
curl -sL --retry 3 -H "Authorization: token $GH_TOKEN" -o "<name>" "<browser_download_url>"
stat -c%s "<name>"      # 与 API 的 size 对齐再上传

# 3) 上传（本地文件名必须与资产名完全一致）
gh release upload <tag> "<name>" --repo rdtscx/$REPO
```

规则：

- 已存在的同名资产跳过（幂等）；必须覆盖时先 `gh api -X DELETE repos/rdtscx/$REPO/releases/assets/<id>` 再上传。
- 上游每个正式 Release 的**全部资产**都入库（含 `SHA256SUMS.txt`）；页面只展示可安装包。
- 摘要校验（唯一可信方式）：

```bash
gh api repos/<UP>/releases --paginate --jq '.[]|.tag_name as $t|.assets[]|"\($t)\t\(.name)\t\(.size)\t\(.digest)"' | sort > up.tsv
gh api repos/rdtscx/$REPO/releases --paginate --jq '.[]|.tag_name as $t|.assets[]|"\($t)\t\(.name)\t\(.size)\t\(.digest)"' | sort > our.tsv
diff up.tsv our.tsv && echo 全部一致
```

- 出现差异且本仓库是被上游流水线重建包覆盖：删除该版本全部资产，用上游原始下载地址重新拉取、按原名上传，再跑上面的 diff。
- `releases.json`（部分仓库有）由 workflow 生成，不在本地手写。

### 12.7 生成下载区

```bash
python3 scripts/build_downloads.py $REPO
```

核对三点：版本数 = 本仓库非预发布 Release 数；chip 数 = 各版本可安装资产数；更新记录取 Release 正文里的产物表（`文件名 · 体积 · 用途`）+ 项目符号行（如签名方式），最多 4 行、420 字。
`DLX` 区块**只能由脚本写入**，手改会被下次同步覆盖。

### 12.8 开启 Pages

```bash
gh api -X POST repos/rdtscx/$REPO/pages --input - <<'EOJ'
{"source":{"branch":"main","path":"/"}}
EOJ
gh api repos/rdtscx/$REPO/pages -q '.html_url,.build_type,.source'
```

必须用 JSON body；`-f "source[branch]=main"` 会 422。返回 `build_type=legacy`、`source=main:/` 即正确，站点地址固定为 `https://rdtscx.github.io/<repo>/`。

### 12.9 根站登记

```bash
git clone https://github.com/rdtscx/rdtscx.github.io.git rootsite && cd rootsite
GITHUB_TOKEN=$GH_TOKEN python3 scripts/sync.py
# 确认：APPINFO['<repo>'] == {count: N, latest: vX.Y.Z}；SNAPSHOT 出现该仓库且 has_pages=true
git commit -am "chore: 登记 <repo>（N 个版本，最新 vX.Y.Z）" && git push origin main
```

`APPINFO` 注入后根站才会把它标成「软件」并给出 `count` / `latest`；不登记等于没有入口。

### 12.10 线上验收（必须逐项过，缺一项不算完成）

```bash
curl -s -o p.html -w "%{http_code}\n" "https://rdtscx.github.io/<repo>/"
# 期望：200；含 id="download"；版本数、chip 数正确；最新版本无 <details>（默认展开）
grep -o 'https://github.com/[^/"]*' p.html | sort -u     # 期望只出现 rdtscx（页脚上游链接除外）
grep -c '<UP>/releases/download' p.html                   # 期望 0
curl -sI -o /dev/null -w "%{http_code}\n" https://github.com/rdtscx/<repo>/releases/download/<tag>/<file>
```

外加：`gh run list --repo rdtscx/$REPO` 手动 `workflow_dispatch` 一次 `sync-upstream`，run 必须成功且不引入额外提交（重建结果与页面一致）。
Pages 构建有 1 分钟左右的延迟，等构建完成（`gh run list` 看 `pages build and deployment`）再抓页面。

### 12.11 交付话术

只给：站点 URL、镜像仓库 URL、版本数/资产数、双 cron 时间、上游缺失项（如无 LICENSE）、需要用户注意的一句。不贴内部路径、不贴令牌、不复述文件清单。

固定句式：

> **<Title> 备份站已上线：https://rdtscx.github.io/<repo>/**
> 下载区在映射页页尾（与既有备站一致，未另开二级页），N 个版本 · M 个安装包，直链全部指向本仓库；已按上游摘要逐个校验一致。
> 每天 08:00 / 20:00（北京时间）自动同步上游代码与 Release；可在 Actions 手动触发。
> 根站已登记（软件，N 个版本，最新 vX.Y.Z）。

## 13. 已知坑与修复

| 现象 | 原因 | 处理 |
| --- | --- | --- |
| 推 tag 后仓库里冒出 `Release Build & Publish` 等上游流水线 run | push tag 事件读取的是 **tag 树**里的 workflow，删掉 `.github` 也拦不住 | 按 §12.4 先临时关闭 Actions 再推 tag；已触发的 `gh api -X POST .../runs/<id>/cancel` |
| 某版本资产体积/摘要与上游不一致 | 上游发版流水线在本仓库重建并覆盖了资产 | 删除该版本资产→用上游原始 URL 重拉→按原名上传→`digest` 复核 |
| `gh release download/upload` 报 `unknown flag: --clobber` | `gh` 2.4.0 无此参数 | 下载用 `curl`，上传前确认无同名资产；覆盖先 DELETE 资产 |
| 资产名变成 `up_v1.0.0-xxx.apk` 之类 | 上传时用了带前缀的本地文件名 | 本地文件名必须与资产名一致后再 `gh release upload` |
| 下载回来校验对不上，但 API 摘要一致 | Release 资产走 CDN，短时间返回旧副本 | 以 API `digest` 为准（§3.4） |
| `gh api -X POST .../pages` 报 422 `data matches no possible input` | 用 `-f "source[branch]=..."` 传参 | 改 `--input` 传 `{"source":{"branch":"main","path":"/"}}` |
| `topics` 报 `names wasn't supplied` | `-f "names[]=android"` 不被解析 | `--input '{"names":[...]}'` |
| 根站卡片没有「软件」标记、没有版本数 | 没跑 `sync.py`，或没推根站 | 按 §12.9 注入 `APPINFO` 并推送 |
| 页面下载区版本数偏少 | `build_downloads.py` 未 `--paginate`，或资产被过滤 | 保留 `--paginate`；只过滤不可安装扩展名与 CI 元数据 |
| workflow「成功」但代码没更新 | 分支写死、上游改名、`::warning::` 静默跳过 | 按 §7.3 用 `resolve-upstream` 输出，拉取失败必须 `::error::` 非零退出 |
| 上游仓库删除后页面失效 | 下载直链指向上游 | 一律镜像到本仓库 Releases，页面只写 `rdtscx/...` |

## 14. 一页速查

1. 读本文件 → 2. `gh api repos/<UP>` 采集事实 → 3. `gh repo create` + homepage + topics → 4. 克隆上游、删 `.github` → 5. 写 6 件套 → 6. 推 main、（关 Actions）推 tag → 7. 建 Release + 拉资产 + 上传 → 8. `digest` 全量一致 → 9. `build_downloads.py` → 10. 开 Pages（JSON body）→ 11. 根站 `sync.py` + 推送 → 12. 线上验收 → 13. 交付三段话。

验收不过就停在对应步骤修，不要带着「上游直链」「缺资产」「页面没登记」上线。
