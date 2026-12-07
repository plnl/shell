# 变更日志

## v1.4.3

**新增菜单 20「一键更新」：走自建 GitHub 代理，下载+校验+安装一条命令**

- 新增 `WB_GH_PROXY` + `WB_GH_TOKEN`（写在安装目录 `.env`）：下载地址拼成
  `<proxy>/<github URL>?auth_token=<token>`，优先级高于 `WB_GITHUB_MIRROR`
- 为什么不让 `update.py` 自己下自建代理：它只接受「前缀型」镜像（URL 不允许带 query，
  `normalize_mirror` 会直接丢弃），而自建代理是 `?auth_token=` 形式。所以由本脚本拉包，
  再作为离线包（`WB_UPDATE_PACKAGE`）交给官方更新器——校验强度不变，仍以发布页 sha256 为准
- `srvmenu update auto`（菜单 20）= `update fetch` + `update local --yes`，先快照后安装，
  失败可回滚；下载失败时不会碰到正在跑的服务
- `update fetch` 的通道优先级：自建代理 → 公共镜像 → 直连；终端里 token 显示为 `***`
- `.meta` 的 `MIRROR` 只记不带 token 的基地址，凭据不落盘到清单
- 实测：9.18 MB 包自建代理 **1.5 秒**下完并校验通过（公共镜像约 70 秒）

## v1.4.2

**修三个「更新明明成功却报失败」的坑**

- 前台 `update run` 没把 `.env` 里的变量 **export** 给子进程：`update.py` 只认环境变量，
  于是 `WB_GITHUB_MIRROR` 形同虚设，每次更新都退化成直连 `github.com` → 大包必然超时
  - 现在执行更新器前 `set -a` + source `.env`，镜像真正生效（实测 9.2 MB 包 31 秒下完）
  - 后台单元那条路本来就有 `set -a`，这次只补了前台
- 后台单元 `exit "${PIPESTATUS[0]}"` 取到空值，报 `exit: : numeric argument required`，
  systemd 把「更新已完成」的单元判成 `failed`
  - 改用 `set -o pipefail` + `exit $?`，取不到值也不会踩空
- 校验时容器刚重建还是 `running/starting` 就判失败，误报「更新后状态不正常」并弹回滚询问
  - 现在会等它自检完成（最多 `wait_s` 秒）再下结论

## v1.4.1

**健康检查的站点 HTTPS 改成可配置，脚本里不再硬编码域名**

- 原来 `health` 里写死 `www.bende.site`（某台机器的博客域名），换机器会误报「博客 HTTPS 不通」
- 改为读 `srvmenu.conf` 的 `BLOG_DOMAIN`：配置了就 `--resolve` 到 `127.0.0.1` 验证本机回源，
  没配置就打印「未配置 BLOG_DOMAIN，跳过」，不再计入失败
- 输出文案从「博客 HTTPS」改为「站点 HTTPS（<域名> 回源本机 443）」，不再假设用途
- README 的登记表示例补上 `BLOG_DOMAIN`

## v1.4.0

**菜单 19 自动补摘要：只上传 tar.gz 也能安全安装，不用手抄 sha256**

- `update local` 在包旁没有 `.meta`（或清单里没有 SHA256）时，自动用包内 `.version` 的 tag
  去发布页查该 Release 的官方 digest
  - 先核对「发布页文件名 == 本地文件名」「发布页大小 == 本地大小」，任一不符即拒绝套用
  - 查到后打印官方摘要，并把 `.meta` 补写到包旁（下次免查）
  - 查不到 / 版本不存在 / 文件名或大小不符 → 仍按原规则拒绝，回落到 `--sha256=` 手工指定
- 新增 `--dry-run`：只跑四关校验、不安装，用于预检刚上传的包
- `wbm_pkg_release` 支持按 tag 查询（原来只查 latest），供上面的补摘要逻辑使用
- 安全边界不变：摘要必须来自发布页/API，**仍然拒绝「能解开就算过」**；
  自动补摘要只省掉手抄摘要，不降低校验强度

## v1.3.0

**新增离线升级包通道（菜单 18 / 19）—— 更新阶段完全不走网络**

- 官方 `deploy/update.py` 支持 `WB_UPDATE_PACKAGE`（issue #153）：给一份本机 tar.gz 即跳过
  GitHub 查询与下载，版本取包内 `.version`，大小 + sha256 校验照做。srvmenu 把它串成菜单
- `srvmenu update link`：打印直连/镜像链接、上传目录、发布页 digest，并写 `<包名>.meta` 留档
- `srvmenu update fetch`：服务器端经镜像下载到包目录并立即校验（不想手动 scp 时用），已有合格包则跳过
- `srvmenu update local`：校验本地包 → 快照 → 官方更新器离线更新（默认后台单元执行）
  - 四关校验：大小 / `gzip -t` / 包内 `.version` 与清单 tag / sha256 与发布页一致
  - 任一不过即拒绝、不打快照、返回非零；**没有摘要也拒绝**，不留「能解开就算过」的口子
  - 支持 `--sha256=`、`--target=`、`--yes`、`--foreground`
- 后台单元在 `source .env` 之后才设置离线包变量，避免被 `.env` 同名键覆盖
- `update check` 的下一步提示改为「下载卡住就走菜单 18 → 19」

## v1.2.0

**更新支持非交互与后台执行（解决「更新会掐断发起它的连接」）**

- `srvmenu update run --target=both|manager|upstream`：范围可由命令行给出，不再强制交互
- `--yes`：跳过 YES 确认，适合脚本 / cron
- `--detach`：把官方更新器放进独立的 systemd 临时单元执行
  - 管理器自我重启不会打断它（前台执行时，更新最后那步 `systemctl restart` 恰好会把发起它的会话一起掐断）
  - 后台单元会先 `source /opt/workbuddy-manager/.env`——否则 `WB_GITHUB_MIRROR` 不生效，下载退化成直连 GitHub（实测 11.5 MB 约 38 KB/s，要四五分钟）
- 新增 `srvmenu update status`：当前版本 + 最近一次更新日志尾 + 后台单元状态 + 一次健康校验

## v1.1.1

**登记表外置到 `/etc/srvmenu.conf`，脚本内置只留通用示例**

- 机器相关的服务清单不再写死在脚本里：启动时 `source /etc/srvmenu.conf` 覆盖内置示例，
  也可用 `SRVMENU_CONF=/path/to/conf` 临时换一份
- 升级（`install.sh` 直接覆盖 `/usr/local/bin/srvmenu`）不再冲掉本机配置；
  `install.sh` 会提示检测到 / 未检测到该文件
- `2) 服务清单` 顶部显示当前生效的登记表来源
- 内置示例精简为 `docker` / `zerotier-one` 两条，其余以注释形式给出写法
- 依赖基线明确为 bash 4.4+（空数组在 `set -u` 下的展开行为）

## v1.1

**新增「更新 / 回滚」四个菜单（14~17），给宿主 systemd + Docker 上游的面板类项目用**

- **检查更新**：对比 GitHub Release；直连失败自动回退镜像（`WB_GITHUB_MIRROR`），支持
  `WB_GITHUB_TOKEN` 绕过 60 次/小时的未认证限流；同时显示当前上游镜像的构建日期与容器镜像 ID
- **执行更新**：预检（root / 磁盘 ≥2G / 更新器存在 / 当前健康）→ 快照 → 调官方
  `deploy/update.py` → 事后校验 → 校验不过询问是否立刻回滚；范围可选「全部 / 仅面板 / 仅上游」
- **回滚**：按快照还原管理端代码与 `venv`，旧镜像打回 `latest` 并重建容器，修属主后启动再校验；
  可选「只回滚面板、不动上游」
- **快照**：`/root/backups/workbuddy-manager/pre-update/<时间戳>/`
  （管理端代码 8M + venv 25M + 上游源码 1M + manifest），保留最近 3 个；旧镜像打
  `workbuddy2api-wb2api:pre-<时间戳>` 标签，防止被 `image prune` 带走
- 新增命令：`srvmenu update check|run|points|rollback [ts]|snapshot`

## v1.0

**第一版：把三层托管的服务摆进一张菜单**

- 三层分组展示：systemd / Docker / init.d，各带中文说明、运行状态、开机自启
- 登记表（`UNITS` / `CONTAINERS`）+ 自动发现未登记项，顶部过滤系统自带 unit
- 健康检查：HTTP 状态码 / TCP 端口 / `docker health` / ZeroTier 在线 / 关键链路（含 nginx 语法、磁盘余量）
- 运行概览：负载、内存、磁盘、内网入口（自动识别 zt/wg 网卡）、三层服务计数、异常数
- 端口占用：端口 → 进程 → 归属备注
- 资源 Top：内存 Top12、CPU Top8、`systemd-cgtop`、`docker stats`
- 容器详情：状态、重启策略、端口映射、`docker system df`
- 日志与备份：按 unit/容器看最近 60 行；crontab 备份任务与备份新鲜度
- 启停：systemd 与容器；危险服务（docker / zerotier / 数据库）停之前必须手打 `YES`，
  停 ZeroTier 时若当前 SSH 来自 ZT 网段会额外警告「你会当场断线」
- nginx 单独一页：检查 / 重载（reload 前强制 `nginx -t`）/ 看生效配置 / 进程与端口
- 磁盘清理：悬空镜像、构建缓存、已停容器
- 直出命令：`overview` / `services` / `health` / `ports` / `top` / `containers` / `drift` /
  `backups`；`health --quiet` 只输出异常行，可直接挂 cron
