# 龙芯 LoongArch64 移植总报告：1Panel 与应用商店

- **报告日期**：2026-11-30（快照链第 2 版；第 1 版见《README-LoongArch64移植总报告-20261123.md》）
- **目标平台**：零刻 ME Pro 迷你主机（龙芯 2K3000，8×LA364E，loongarch64）
- **周期**：2026-11-05（设备装机）～ 2026-11-30（波次 119 收官），共 119 个工作波次 + 2 项专项核查（deepseek-harness / typesense 复核）
- **成果一句话**：1Panel v2.4.2 面板本体 + 自维护 loong64 应用商店体系在 2K3000 上全面落地并转入**被动响应常灾区**——上游目录扩至 **283 应用**（新目录 schema v2），本地商店镜像 **282/283**（差额 = xinference，已判 D 不入商店）；本地可装 **212 应用**（≈75%），体检（audit14 manifest 探测）**248/248 全绿**；本地 registry **211 仓库 / 476 tag**；NEW_APPS 池清零（唯一余项 xinference 判 D）、UNMAPPED 53 全量分诊无新可捞项、漂移双零；D 层拦截 59 条含明确中文提示。

---

## 目录

1. [平台与设备基础](#1-平台与设备基础)
2. [1Panel 移植](#2-1panel-移植)
3. [移植方法论](#3-移植方法论)
4. [应用移植清单](#4-应用移植清单)
5. [移植记录（按时间）](#5-移植记录按时间)
6. [不可移植项与拦截清单](#6-不可移植项与拦截清单)
7. [当前状态与遗留事项](#7-当前状态与遗留事项)
8. [附录](#8-附录)

---

## 1. 平台与设备基础

### 1.1 硬件

| 项 | 规格 |
|---|---|
| 机型 | 零刻 ME Pro（BEELINK，官方无龙芯专用 NAS 系统，官方路线 = Loongnix + 自装私有云应用） |
| CPU | 龙芯 2K3000，8× LA364E（loongarch64），集成 LG200 核显 + VPU 硬解 |
| 内存 | 8 GiB → **2026-11-15 升级 32 GiB**（单 SO-DIMM 槽）；BIOS 为核显/VPU 截留约 2 GiB 属正常 |
| 存储 | NVMe 953.9G（p1 EFI / p2 /boot / p3 / 163G / p4 备用 / p5 /data 601G——/home /opt /root /var 均 bind 挂载于此 / p6 swap 8.8G）；SATA 465.8G 挂 /mnt/hdd（大构建工作区 + 备份异地层） |
| 网络 | 双 RTL8125 2.5GbE（**revision 0x0c / XID 689 新批次**，eno1/eno2）+ WiFi RTL8852BE（rtw89 正常） |
| 防火墙 | Loongnix 25.1 **firewalld 默认启用**（nftables 后端，iptables INPUT 全 ACCEPT 是假象）；新服务必须 `firewall-cmd --permanent --add-port` |

### 1.2 操作系统与内核

- **Loongnix 25.1**（Debian 系 apt），内核 `6.6.52-loong64`，gcc 14.2 + 内核头文件出厂自带（可直接本机编内核模块；wg-easy 15.5.0 实测内核 wireguard.ko 在位）。
- 2026-11-05 全新装机；面板地址与入口路径见本地访问地址清单。
- 远程桌面：xrdp + x11vnc 屏幕镜像（xrdp 直起 Plasma 新会话黑屏，故走 console 镜像方案）；无头运行可用 HDMI 欺骗器兜底。

### 1.3 网卡驱动战役（2026-11-05，已终局）

1. **厂商 r8125 9.018.00 弃用**：在 RTL8125 rev 0x0c + 2K3000 上 **RX 单向损坏**（tcpdump 帧头错乱、`ip -s link` RX dropped 100% 而 ethtool 计数正常）——直连测试证实问题在厂商驱动 DMA/RX 路径，非硬件。
2. **ARP flux 教训**：双网卡同网段时 `arp_ignore=0` 抢答 ARP 造成「设备失联」假象；持久化 `arp_ignore=1 / arp_announce=2 / rp_filter=2`（/etc/sysctl.d/99-multinic-arp.conf）。
3. **正解 = 主线 r8169 RTL8125D 支持回移植到 6.6.52**：上游 commit f75d1fbe7809（XID 688）+ b3593df26ab1（XID 689）+ v6.14 的 PHY 重构回移。关键坑：r8169_main.c 的十余处 `case VER_40...VER_63` 版本区间 switch 必须逐一扩到 VER_64/65；6.6 的 realtek.c 无 vendor 兜底条目，需回移 `rtlgen_supports_mmd()` + NBase-T 内部 PHY 驱动条目。部署于 `/lib/modules/.../updates/`，重启自动加载，直连 1000M 全通。

### 1.4 Docker 运行时（2026-11-05 落地）

- **docker.io 26.1.5 + compose v2 2.26.1 + containerd 1.7.24**，全部来自 Loongnix 官方源（download.docker.com 无 loong64 包）。
- **镜像仓库铁律**：Docker Hub 基本无 loong64 架构且国内不可直连；首选龙芯官方容器仓库 **lcr.loongnix.cn**（library/nginx、redis、mysql、postgres、python、node、golang、rust、temurin 等全为 loong64，国内直连快）。
- daemon.json：日志 50m×3 封顶、`live-restore: true`（重启 docker 服务容器不断，NAS 场景刚需）；镜像加速器现状（2026-11-30 核实）：docker.m.daocloud.io（白名单外镜像 403 拒绝）+ docker.1ms.run（可用，manifest 检查走它）；`registry-1.docker.io` 设备直连不通。
- **事故记录（2026-11-10）**：一次 `docker image prune -a` 误删 181 个自建镜像——本地 registry volume 数据未受损，全量 pull 回填仅 9 分钟；lcr 底座缓存连带被删后回补 26 个。教训已制度化：registry 卷随大波次直接 tar 备份，不再依赖「可重建」。
- **磁盘救援一役（2026-11-29，w108 窗口）**：/data 601G 100% 满（registry 备份包 116G + 各波工作树 ~90G + 未用镜像 95G）→ 备份 mv HDD + 工作树归档删除 + **registry 逐 tag 确认后按 ID 定向 rmi**（绝不 `prune -a`，wave29 惨案防重演）→ 释放 250G+；设备 docker images 由 798 降至 165。2026-11-30 时点 /data 用量 76%（428G）。

### 1.5 远程运维通道

- **LAN 直连**（首选）：设备局域网 IP:22（家/公司两网段随设备搬动），无隧道限速，大文件秒级。
- **公网隧道**（备用/公司环境）：VPS 端口转发 → 设备 22（地址见本地访问地址清单）。特性：SFTP 单流 ~2.4MB/s、多流聚合 ~8MB/s；对持续 7 路大流量会批量 RST。大文件对策 = 256MB 分块 + 3 路并发 + 块级 sha256 校验（13.9G 实测 ~40 分钟）。
- **嵌套跳板**（LAN 全断救场）：paramiko 连 VPS → `direct-tcpip` 通道 → 设备 22（SFTP-over-hop 实测 5MB/s）。
- **PC 侧 hop 工具**（当前在用）：`node hop.js exec "cmd" [timeoutSec]` / `node hop.js put <local> <remote> [timeoutSec]` 双跳封装；**put 必须显式传第 5 个超时参数**（否则远端路径被当 NaN 超时 → 立即失败）；嵌套引号过两跳会被吞 → 一律写 lane 脚本文件上传后跑。
- SSH 长任务纪律：`setsid nohup … </dev/null >/dev/null 2>&1 &` 脱管（**普通 nohup 会在通道关闭时被杀**）+ 设备端 flock 防重入 + 只读轮询日志；`docker exec -d` 才是真脱管（exec 前台会随 SSH 通道断连被 SIGHUP 杀）。

---

## 2. 1Panel 移植

### 2.1 面板本体（v2.4.2）

- **Windows 交叉编译 loong64 二进制，源码零修改一次通过**（纯 Go / CGO-free）：`CGO_ENABLED=0 GOOS=linux GOARCH=loong64 go build -trimpath -ldflags '-s -w'`；工具链 go1.27.3（GOTOOLCHAIN=local + goproxy.cn）。
- 前端 `npm run build:pro`（npmmirror）产物经 vite outDir 直写 `core/cmd/server/web` 由 go:embed 打进二进制；ELF `e_machine=258` 验证。
- 安装包：以官方 amd64 包为模板换两个二进制（core+agent）；install.sh 内部无架构检查（架构门槛只在 CDN 引导层），免交互参数安装，安装器原生处理 firewalld 放行。
- **验收（2026-11-06）**：用户浏览器登录 + 商店装 Redis 端到端闭环（容器实为 lcr redis:7.4.1 由映射层自动改写）；重启持久化实测全部自启。
- **面板 API 升级演练（w81）**：ddns-go 6.17.7 → 6.18.0 经面板 API 走完 UI 等价升级链（detail 拉取 → 镜像站 tar 采纳 → detail 行注册）——应用升级不再依赖重建。

### 2.2 loong64 适配总体架构（五层体系）

```
┌─ ⑤ 上游联动：fork 分支 loong64-support（补丁 v19，~700 行）
│     + 1Panel-dev/appstore 配方 PR #10458（OPEN）
│     + 公开仓库 zhenglibing/1panel-appstore-loong64
├─ ④ ACR 公共主源：crpi 个人实例 / 1panel-loong64 命名空间
│     逐仓库公开 → 匿名可拉；agent 二级回源（registry miss → ACR）
│     （11-21 收官 293 tag 全量 digest 校验；此后逐波增量至 w118 dragonfly）
├─ ③ 自建商店源：/opt/loong-store（nginx :8082 镜像站，282 应用）
│     tar 包内 compose 改写 + 占位文件规范化 + STORE_VERSION 版本戳
│     + 1panel.json.zip 目录同步注入（注册链：目录 + zip + restart 1panel-agent
│       → apps/app_details 行自动生成，download_url 自动重写 8082）
├─ ② 本地 registry：loong-registry 容器 127.0.0.1:5000/loong/<key>:<tag>
│     （2026-11-30 实测：211 仓库 / 476 tag）
└─ ① agent 映射层：app_loong64.go（runtime.GOARCH 门控）
      规则表 + 拦截表 59 条 + base 规则；安装链 3 处接线
```

### 2.3 agent 镜像映射层（核心机制）

- `app/service/app_loong64.go`：`runtime.GOARCH` 门控，对商店 compose 的 image 引用做**主版本路由**（ByMajor 矩阵，如 redis 6.2→6.2.13 / 8→7.4.1；postgres 13/14→13.19-alpine3.21、15/16→15.7-sid、17→17-sid）。
- 安装链 3 处接线：app.go installWithHooks / app_utils.go getUpgradeCompose / app_install.go InstallUpgrade；单测 19 用例起步（TestMain 挂静默 logger 防 nil logrus SIGSEGV），**交叉编译 test binary 后在真机跑**（agent 含 Linux-only syscall，Windows 宿主 go test 必败）。
- 规则形态：精确 repo 路径、`<repo>` ByMajor 矩阵、keep-tag（上游 loong64 化后不改写）、`<host前缀>全路径`（docker.cnb.cool 等）、codeberg 等非 Hub 源。
- **拦截表 `loong64BlockedRepos`**：不可移植项安装返回明确中文提示（UI 红色 toast），落盘前拦截；注意 `isBlockedLoong64Image` 在映射之前判定——**入库一批后必须清同 repo 的历史黑名单**（rustdesk 陈旧条目曾遮蔽活规则）。
- **面板 DB 实际位置**：`/opt/1panel/db/agent.db`（root-only 700 目录，普通 ls 不可见需 sudo；只读打开 `file:...?mode=ro`）。2026-11-30 时点：apps **280 行全 Normal** / app_details **1281 行**。

### 2.4 自建商店源（离线可装的根基）

- `store_loong_build.py` 直解析映射规则生成改写镜像：CDN 下载全量应用 → **双路改写**（安装走整包 `{key}-{ver}.tar.gz`，必须改写 tar 内部 compose；散装 yml 仅是 getRemoteCompose 兜底）→ nginx 容器 `loong-store` 只读托管 /opt/loong-store 于 :8082。
- agent 配置嵌入式（go:embed app.yaml）→ 外置 `/opt/1panel/conf/app.yaml`（名字必须 .yaml，须带完整 base+log 段）`base.app_repo_url` 覆盖 + `systemctl restart 1panel-agent` 切源。
- **上游包占位文件 × v2.4.2 SDK 严格解压器**：上游 1018/1021 个包带 0 字节占位条目且无目录条目，安装即 InstallErr；镜像侧全量规范化（删占位 + 补目录条目），旧残留缓存零清理自愈。
- 商店源切换后**应用更新不再依赖 agent 重编译**（索引/包改写在镜像侧完成），映射层退化为兜底。
- **新应用注册链定型（w108 起免手插 DB 行）**：CDN 包改 image 行 → `/opt/loong-store` 双载体（tar + 散 compose）→ `1panel.json.zip` 注入上游同构条目 → `systemctl restart 1panel-agent` 触发 sync → apps/app_details 行自动生成；存活观察 T+15/30/60 稳定即收官。
- **上游目录 schema v2（2026-11-30 观察）**：1panel.json.zip 条目改为顶层 `id` + `versions[]`（`id: "2-1-0"` 风格，files 树 + 每版本 downloadUrl），并新增 `additionalProperties.architectures` 字段——**该字段是即时可移植性证据**（["amd64"]=无 loong64 官方镜像）；商店注入沿用同构条目追加法。

### 2.5 ACR 公共镜像主源（2026-11-21 收官，此后逐波增量）

- 端点 `crpi-a02ej0ppuvq7b0mw.cn-hangzhou.personal.cr.aliyuncs.com`，命名空间 `1panel-loong64`；docker 凭据仅经脚本 `--user/--pass` 参数使用（不落文件）。
- **293 tag 全量上云（ok=293 fail=0，约 42G）+ 逐 tag digest 全量校验 293/293 bit-exact**；此后每波增量推送（done-list 断点续传，`loong/<repo>|<tag>` 格式——**同 tag 重推必须先删 done 行强推**；11-23 时点累计 370 条，后续波次滚动记录）。
- **匿名拉取正解（终版实测）**：逐仓库设为 PUBLIC 即可匿名拉，无需实例级开关；每波收官必做「ACR 匿名 digest == 本地 digest」MATCH 校验（近期例：dragonfly=6dca2a96、open-notebook=39ae454a、surrealdb=bef6cf41、timescaledb=92daca7d、esphome=8ae08ff3）。
- **agent 二级回源**（fork commit a5fe4ae）：mapImagesForLoong64 对本地 ref 探测 `HEAD /v2/loong/<repo>/manifests/<tag>`（3s 超时），miss/registry 停机即换 ACR ref。坑：必须同时覆盖**预烘焙 ref** 分支；探测 URL 必须带 `loong/` 命名空间。E2E 双阶段验证：A = registry 在线走本地；B = rmi + 停 registry → compose=ACR ref 且 15s Running = 云端真拉。

### 2.6 上游联动与开源回馈

- 上游 PR #14328 被关闭未合并（应用包体系未配套验证 + 维护成本）→ 转自维护。
- **路线 C**：1Panel-dev/appstore 数据层配方 **PR #10458（OPEN）**——638 文件 +25.4 万行：openresty 全源码 loong64 配方 + 7 应用 build/loong64 配方，官方 compose/data.yml 零改动。
- **路线 D**：公开仓库 **zhenglibing/1panel-appstore-loong64**（30M：pipeline + 23 specs + openresty 配方 + README，GPL-3.0，脱敏终扫零命中）。
- fork 分支 `loong64-support`（基线 v2.4.2 tag，补丁 v19 ~700 行），升级流程 = rebase → 真机门禁 → 交叉编译。
- **上游商店形态演进**：上游新应用持续上架（漂移监控逐日捕获）+ 目录 schema v2 化；本侧以「上游新版本/新应用 → drift 监控 → 评估 → 构建 → 采纳 → E2E」循环被动响应（w76-79、w108-119 两轮实战验证）。

### 2.7 质量保障体系

- **体检链（audit 三件套）**：`audit26_parse.py`（从镜像树重建 checks：每应用最新版本改写后 compose 直查改写目标存在性 + NONLOCAL 告警）→ `audit14_gen.py`（生成设备 manifest 探测脚本）→ 设备跑（registry manifest 级 200）→ `audit20_offline.py`（离线可装判定）。**铁律：每入库一批新应用必须重生成 checks 基线，否则新应用假绿。**
- **体检口径演进**：109 →（w29）115 →（w38）129 →（w48）148 →（w57）137 重定基 →（w62）122 probe →（w72）151 →（w75）158 + **NONLOCAL=0** →（w79）170（143 本地 + 27 lcr 缓存）→（w119）**248/248 全本地 manifest 全绿**（212 应用 + 伴生/多镜像行；lcr 项已并入本地口径）。
- **漂移监控双件套（w82 起，w88 定型，每日 09:00 automation）**：`w88_drift.py`（上游 CDN 目录 vs `/opt/loong-store/dev/1panel` 目录名比对 → UPSTREAM_APPS / NEW_APPS / LATEST_DRIFT / HIST_GAP / LOCAL_APPS）+ `w88_recon.py`（LOCAL_CHECKS / UNMAPPED 全量解析）。2026-11-30 终态：UPSTREAM 283 / NEW_APPS 1（xinference，判 D）/ 漂移双零 / LOCAL 282 / LOCAL_CHECKS 212 / UNMAPPED 53。
- **E2E 真装链**（w29_e2e_device.py 及后代）：面板 API 登录（混合加密密码 + EntranceCode 头 + CSRF）→ 按安装名/伴生参数装机 → 轮询 Running → HTTP 探针 → 清理（w81 对历史 E2E 测试装机做了一次全量 API 清理，保留用户真实运行应用）。伴生三坑：伴生容器必须同网络（1panel-network）、DB 用户必须显式 CREATE USER、面板容器名 = `1Panel-<appkey>-<随机>`（与安装名无关）。
- **守望与备份**：`roll_maint.py` 一键巡检（检测→重基线→设备体检→offline→结论）；每日漂移检测 automation（09:00）；周备份 crontab（周日 04:00，registry tar 轮换留 3 份）；资产保护（数据卷 + 面板库 = 真正不可再生资产）。

### 2.8 面板与商店关键坑集（Top 清单）

| # | 坑 | 对策 |
|---|---|---|
| 1 | 带 `build:` 段的商店模板映射被「守卫」吞掉 | 删守卫——规则表精确匹配本身即闸门；静默 continue 是坑源 |
| 2 | loongson LuaJIT 缺 OpenResty fork 的 `table.nkeys` | 镜像末层烘焙纯 Lua shim（lualib/table/nkeys.lua） |
| 3 | 上游包 0 字节占位条目 × 严格解压器 | 镜像侧重打包规范化（w21_fix_tars 内建于 builder） |
| 4 | 安装 compose 以 **agent.db 的 app_details.docker_compose 为准**，tar 改写不回刷 db | sqlite UPDATE + 缓存重提取（w32 修复法），改写已有应用后必跑 |
| 5 | 商店索引三层缓存（包缓存/DB compose/安装渲染） | 版本戳 STORE_VERSION bump + per-version lastModified 提升；bump 必须 printf **无换行**（echo 换行会让面板 strconv.Atoi 崩） |
| 6 | compose 二次插值吃 YAML block scalar 里的 shell 脚本 | compose 内嵌脚本所有运行时变量写 `$$` |
| 7 | 安装时 copyData 白名单拷贝，自建目录不落安装目录 | 新增文件走 scripts/ 或 entrypoint 内嵌生成 |
| 8 | 面板容器名 = `1Panel-<appkey>-<随机>`，CONTAINER_NAME 仅运行时类生效 | E2E 用 appkey 前缀 grep 或 install_and_resolve 动态解析 |
| 9 | 上游新版本目录漂移 404（商店同步后 keep-tag 无镜像） | 体检三分法：同谱系=别名、跨代=重建、F=清规则转拦截；每次商店同步后复跑体检 |
| 10 | 镜像站索引采纳后面板不自动刷新 | 必须重启 1panel-agent（内置 ~240h 定时同步太慢） |
| 11 | 登录失败 1 次触发验证码（IPTracker 内存态） | 重启 1panel-core 清；脚本失败即重启再战 |
| 12 | VAR 运行时类（php/node/java/python/go）`${VAR}` 引用 | CONTENT_PATCHES 行级钉定本地 registry ref，`${}` 尾巴保留 |
| 13 | **docker commit 后 ENTRYPOINT 三踩**（w111 qdrant / w112 esphome / w116 timescaledb 三波实证） | ①EP bash 继承：commit 后必查 Entrypoint；②内联命令丢内层引号变 shell form（`/bin/sh: [path]: not found`）→ **commit 一律走 lane 脚本文件，禁内联**；③空数组被静默忽略 |
| 14 | **entrypoint bare-name 依赖 PATH**（esphome/timescaledb 两踩） | ENV PATH 烤入（Debian 布局 pg 二进制在 `/usr/lib/postgresql/18/bin`） |

---

## 3. 移植方法论

### 3.1 工法九式（+ C++ 增补）

| # | 工法 | 适用 | 代表战例 |
|---|---|---|---|
| 1 | **Go 交叉编译**（PC，CGO=0） | 纯 Go 单体 + 前端 embed | gitea/forgejo/zitadel(173MB)/certimate/silo(30 秒)/mattermost/kubepi/mliev-dwz/redpanda-console |
| 2 | **Rust 设备原生编译**（非交叉） | Rust 服务 | meilisearch/rustfs/stalwart/vector/rustdesk/dbx/qdrant/surrealdb；rustup loong64 官方通道 + rsproxy |
| 3 | **前端 PC 构建 + 设备原生模块** | Node 全栈 | rolldown/vite8、sass-embedded、lightningcss、@tailwindcss/oxide 等 Rust 绑定无 loong64 → PC x64 出纯 JS 产物；better-sqlite3/sharp/isolated-vm 等设备 node-gyp |
| 4 | **amd64/arm64 官方镜像层抽取换芯** | jar/war/静态树应用 | cloudbeaver/koodo-reader/nocobase/nexus(arm64)/rocketmq-dashboard/waline/affine/teable/synapse 前端等 |
| 5 | **deb/jar 抽取** | arch-all deb、fat jar | odoo（arch:all deb 抽树）、stirling-pdf（deb 取 jar）、kkfileview（源码 jar）、mblog（fat jar 换芯） |
| 6 | **全源码设备编译** | C/C++ 大件 | netdata（C+Rust+Go）、zabbix、TDengine、GreatSQL、libvips、OpenResty、sonarqube ES 配套、dragonfly（C++ 重型首试）、typesense（未克，见 §6） |
| 7 | **lcr 基片代位 / tag 别名** | 版本差补丁级 | node 22 代位 26、php 8.4.1 代位 8.5、postgres 15.7-sid 影子 17、gitea 27.3.12←27.3.11、wikijs 3.2/3.3←3.1 |
| 8 | **Python 源码编译链** | PyPI 无 loong64 wheel | trendradar/xiaomusic/filecodebox/domain-admin/qiandao/pgadmin4/odoo/synapse/linkding/esphome/open-notebook |
| 9 | **D 层拦截** | 不可移植项 | 59 条规则，安装返回明确中文提示（详见 §6） |
| 10 | **SSE→LSX 垫片**（w118 开创） | C++ 热路径 x86 SIMD 内建 | dragonfly `sse2lsx.h`：`_mm_*` 4 内建 + 防御性 20 余个 → loongarch64 LSX（`-mlsx`，GCC 14 自带 `lsxintrin.h`） |
| 11 | **narb/闭源判定** | 单二进制打包应用 | deepseek-harness：narb 打包 Node.js 单二进制（架构绑定），无源码即死局 |

### 3.2 底座与工具链资产

| 资产 | 说明 |
|---|---|
| lcr node 20/22/26 全系 | Debian trixie 底座；注意部分烤的是已死的 debian-ports apt 源，需重写为**主档案 sid**（TUNA/SJTU，loong64 已从 debian-ports 毕业） |
| **自编 node 24.22.3**（w45 战略资产） | 设备源码编译 ~50 分钟；`--dest-cpu=loong64 --dest-os=linux --openssl-no-asm`；镜像 `loong/node:24.22.3` 入库；n8n/affine/teable 系直接复用 |
| lcr php 7.4.30 / 8.1-8.4 + 自编 `loong/php:8.4.1-ext` + **自编 php84-base:8.4（w108）** | fpm-alpine 基片 + 自研 install-ext（bundled/pecl 映射 63 项）；pear 配置带死代理 `10.130.43.249:7890` 必须先清；w108 起源码编 php84-base 解 sid php8.4 apt 死局 |
| **Loongnix 官方 JDK21（HotSpot JIT）** | **lcr eclipse-temurin = Zero VM（无 JIT 纯解释器，SHA 慢 130-180 倍）**——Java 密集应用必须 docker cp 宿主 openjdk-21 打进镜像（glibc 底座 sid，不能 alpine） |
| lcr golang 1.25/1.26/1.27 + PC toolchain | GOTOOLCHAIN=auto 经 goproxy 拉工具链；**GOTOOLCHAIN 版本敏感**（certimate 须 go1.25.14 对齐上游） |
| lcr rust:1.100 + rustup loong64 通道 | `1.98.1-loongarch64-unknown-linux-gnu` 官方分发；crates.io 走 rsproxy；**超大产物（.text>128MB）bfd R_LARCH_B26 溢出 → `/usr/local/bin/cc` 放 lld 包装器**（保 cargo 缓存的通解） |
| debian sid apt loong64 | deb.debian.org 主档案（trixie 起 loong64 入主档案）；TUNA deb822 源 `/etc/apt/sources.list.d/debian.sources`；PyPI 走 TUNA（SJTU pypi 隔离构建卡死）；**postgresql-18 (18.7-1) sid 直装可用（w116）** |
| **boost 1.83.0.2（Loongnix 25 apt）**（w118 战略资产） | helio 系 C++ 框架依赖：`libboost-context-dev`，1.82+ 才有 loongarch64 fcontext 汇编 |
| **maturin + PEP517 shim 战法**（w117 定型） | Rust PyPI 包无 loong wheel：cargo 自编 → maturin shim 包（PEP517 hooks 转调 cargo 版二进制/so），手搓包**必须有 dist-info 否则 pip 解析不认** |
| PC 工具链 | node 24.22.3 win-x64（npm 11.19，前端构建解锁）、bun 1.4.3、pnpm 各版本钉版目录、goproxy、esbuild loong64 配方（golang 容器 30 秒出二进制） |
| 抽层工具 | w43_pull.py（PC 直连 Hub blob 拉取 + token 续期）、w75_blobs.py（ghcr 匿名 token dance）、w44_probe.py（manifest 探针） |

### 3.3 语言栈专项解法（速查）

- **Prisma 无 loong64 引擎** → 三代演进：①拦截（早期 umami/blinko）②**Prisma 7 driver-adapter 纯 TS**（engineType="client"，零引擎二进制；umami/arcadia/upage/lobe/affine）③**运行时岛屿 + 桥接**（teable：bundle 内联 6.2.1 客户端与 6.16 runtime 协议错位 → island runtime 检测实例形状现场重建原生 adapter）。配套自写 SQL 迁移器复刻 `migrate deploy`（_prisma_migrations 记账 + sha256 + CONCURRENTLY 拆分）。
- **Node 原生绑定缺失**：esbuild 0.12 拒 loong64 → --ignore-scripts；pnpm≥12 无 loong64 二进制 → 设备锁 pnpm≤11 / PC corepack 钉版；sharp 三种编法（npm 带 binding.gyp 直编 / 从 GitHub tag 抽 binding.gyp + node-addon-api / libvips 8.18.7 源码编译链）；libuv io_uring 在 loongarch64+6.6.52 自旋挂死 → 统一烘 `UV_USE_IO_URING=0`；electron `onlyBuiltDependencies` 白名单摘除（w110 open-design）；Next 16 的 next-swc 无 loong → **`next build --webpack` 上游正解**（w117）。
- **Python 3.14 系**：distutils 已移除（node-gyp 老版全挂 → node-gyp@10 或 apt python3-setuptools）；PEP 668（--break-system-packages / PIP_BREAK_SYSTEM_PACKAGES=1）；brotli 1.0.9 撞 GCC15 → 钉 1.1.0；pip 装 deb 管控路径被拒（no RECORD）→ zipfile 影子路径（odoo pytz 修复法）；源码编应用运行时底座必须补齐对应 .so 运行包（Pillow→libtiff6/libjpeg62-turbo；uwsgi→libpython3.14）。
- **Python venv 全源编完备战法（w117 定型，PyPI 全无 loong wheel 场景）**：patchelf sdist 要 autoreconf（apt autoconf/automake/libtool）；sqlite-vec 连 sdist 都无 → `.c` 手工编译 vec0.so + 手搓 sqlite_vec 包（缺头文件按 `.c` 用的宏手写）；pypdfium2 源编要 GN 工具链 → stub 包；nodejs-wheel-binaries → stub 模块 + 真 node；pillow/libxml/libxslt 系统头前置；**venv 拷贝三坑**：console-script shebang 指向构建路径（sed 批改）、uv.lock 钉死旧版依赖与 pip 自由解析冲突（降级要 cargo 编 maturin）、**pip 装新版本不删旧版残留文件（rm -rf 才干净）**。
- **C/C++ 巨件**：GreatSQL（gcc-14 强制 + 4 处缺 include 批补 + cmake flag 终集 + 官方 my.cnf 占位符替换）；TDengine（`-DBUILD_VER_CPUTYPE=loongarch64` 必须显式防 x64 回退 + rocksdb 三连修 + 内部 dmodule 符号真实现补位）；netdata（installer 空串载荷参数 + corrosion cmake 变量注入 + submodule 烤入 + t64 运行时包名族）。
- **C++ 现代栈（w118 dragonfly 首试定式）**：helio 框架 submodule 必须 `git clone --recursive`（tarball 丢 submodule 元数据）；boost 1.82+ 系统 apt 直装（context 组件）；**helio internal.cmake 架构白名单 → `-DMARCH_OPT="-mlsx"` 预置绕过**；lua makefile 白名单 → 补 loongarch64 空 OPTFLAGS 分支；**gcc14 C++23 严格化 `-Werror=template-id-cdtor` 杀老 C++ 代码**（RocksDB 6.20.3 全片中招，修补面过大即判死）；`__bf16`/`_Float16` loong gcc 14 无 → 手工 IEEE half/bf16 RNE 转换（复用上游 `#ifdef __APPLE__` 分支模式）；LFENCE 落 loong → `#elif defined(__loongarch64)` nop（ISB 汇编不识别）。
- **SSE→LSX 垫片（`sse2lsx.h`）**：`_mm_set1_epi8/16/32/64x`→`__lsx_vreplgr2vr_*`；`loadu/storeu_si128`→memcpy 实现（免对齐炸）；`cmpeq_epi8`→`__lsx_vseq_b`；`movemask_epi8`→`(int)__lsx_vpickve2gr_w(__lsx_vmskltz_b(a),0)`（vmskltz 返回 `__m128i` 须 pickve2gr 取 int）；and/or/xor/andnot、移位（vslli_d/vsrli_d/vbsrl_v）、set_epi8/16 组合式、`_MM_SHUFFLE` 宏全补；sse_port.h 加 `#elif defined(__loongarch64)` include 分支；运行时 2K3000 实测 mask=0x8 正确。
- **Rust nix crate ioctl consts 无 loongarch64**（wave 99 / w117 等三踩）：asm-generic 与 riscv64 同值 → registry 源文件 cfg 扩 arch。
- **rustdesk ring 0.16 三链拆解**：tokio-tungstenite 摘 connect/sqlx 换 native-tls/jsonwebtoken 8→9；nix 0.23 无 loong64 → 父级 mac_address 升级 + **Cargo.lock 必须 `cargo update -p`**（宽化 requirement 不自动刷新）。
- **容器化 PostgreSQL 精要（w116 五连坑）**：①Debian 布局 pg 二进制不在 PATH → ENV PATH 烤入；②initdb --pwfile 进程替换产物属 root 切户读不到 → 真实临时文件 + chown + **必须放 PGDATA 外层**（PG18 拒数据目录含隐藏文件）；③conf/hba 两文件分家（语法行混进 conf 即启动 FATAL），外网可达加 `listen_addresses='*'` + hba `0.0.0.0/0 scram-sha-256`；④initdb 只建 postgres/template → 首启 `createdb $POSTGRES_DB`；⑤commit 内联丢 ENTRYPOINT 引号 → lane 脚本文件。timescaledb 侧：PG18 头文件需 ICU（libicu-dev）。
- **伴生镜像 entrypoint wrapper（w117 surrealdb）**：surreal 2.7 默认绑 127.0.0.1（官方镜像靠 entrypoint 加参），裸镜像跨容器必拒连 → wrapper 注入 `--bind 0.0.0.0:8000`；**通配 `--l*` 会误吞 `--log`**。
- **最小镜像组装（w118 定式）**：strip -s（dragonfly 393MB→16.8MB）+ 运行时库（libboost_context/libzstd/libz）`docker cp` 自宿主入底座容器（容器内 apt 无 loongnix boost 包时的正解）+ ldconfig；DFLY_* env→CLI 旗标 entrypoint（空值跳过，对齐商店表单语义）。

---

## 4. 应用移植清单

### 4.1 总体统计（2026-11-30）

| 维度 | 数值 |
|---|---|
| 上游商店应用总数（schema v2 目录） | **283** |
| 本地商店镜像覆盖 | **282 / 283**（差额 = xinference，判 D 不入商店） |
| 本地可装（LOCAL_CHECKS 解析口径） | **212 应用 ≈ 75%** |
| 离线体检（audit14 manifest 探测） | **248/248 全绿**（212 应用 + 伴生/多镜像行，全部本地 registry 200） |
| NEW_APPS 池（上游新应用待处置） | **1**（xinference 4.3.0，已判 D；池实质清零） |
| UNMAPPED（历史未映射池） | **53**（11-30 全量分诊完结：无新可捞项，全部归入既有 F/D 类别） |
| 漂移（LATEST_DRIFT / HIST_GAP） | **0 / 0** |
| 本地 registry | **211 仓库 / 476 tag** |
| 面板 DB 商店注册 | apps **280（全 Normal）** / app_details **1281** |
| ACR 公共主源 | 11-21 收官 293 tag 全量 digest 校验 + 逐波增量（近例 digest：dragonfly=6dca2a96 等） |
| 设备 docker images | 165（磁盘救援定向 rmi 后） |
| D 层拦截 | **59 条**（安装有明确中文提示） |
| 商店镜像站 | /opt/loong-store（nginx :8082） |
| /data 数据盘 | 428G 用 / 143G 余（76%；11-29 磁盘救援后回升，纳入监控） |

### 4.2 分类清单

> Go/Rust/Java/Node/PHP/Python/C++/数据库八类逐应用明细（工法、版本、首入波次）**沿用《README-LoongArch64移植总报告-20261123.md》§4.2**，本版不重复；下表仅列 2026-11-24 ～ 11-30 新增与重大变化。

### 4.3 本窗口新增（2026-11-24 ～ 11-30）

**上游 NEW_APPS 池处置（12 应用全闭环 + 1 判 D）**

| 应用 | 版本 | 工法/要点 | 波次 |
|---|---|---|---|
| snipe-it | 8.8.4 | sid php8.4 apt 死局 → 源码编 php84-base:8.4 战略资产 + mariadb:11.8-sid 伴生 | w108 |
| searxng | 2026.11.26 | curl_cffi 官方 loong64 libcurl-impersonate 资产静态链；granian cargo git 依赖死路 → gunicorn 换芯 | w109 |
| open-design | 0.27.1 | ghcr 匿名拉取 + Range 断点续传层抽取；electron 白名单摘除；@ffmpeg-installer 双门 shim | w110 |
| qdrant | 1.20.2 | Rust 重型七连环（tonic rev-vendor、protoc、pyroscope stub、SIMD cfg 加宽）；37m29s 全量编 | w111 |
| esphome | 2026.11.1 | PyPI 零 loong wheel → 设备 venv 全源编（gcc16 + apt rustc + maturin；resvg-py 出 cp310-abi3 loong wheel） | w112 |
| openobserve | 1.2.0 | 会话压缩窗口收官批 | w113 |
| wg-easy | 15.5.0 | 内核 wireguard.ko 在位确认 | w113 |
| zeroclaw | 0.9.0 | 会话压缩窗口收官批 | w113 |
| timescaledb | 2.32.1-pg18 | **PG 系首例全源码自建**（sid postgresql-18 + timescaledb cmake；构建容器直接 commit 1.28GB） | w116 |
| open-notebook | 1.15.1 | **最重 Python 全链**（四构建线并行）+ surrealdb v2.7.0 Rust 伴生 51MB/40m53s | w117 |
| dragonfly | 2.1.0 | **C++ 重型首试 + SSE→LSX 垫片开创**；strip 16.8MB + 三运行时库 docker cp；RESP 冒烟 15/15 | w118 |
| xinference | 4.3.0 | **判 D 定档**：上游 architectures ["amd64"] + gpuSupport + CUDA 13.0/NVIDIA 驱动 580+ 硬需求，2K3000 无 GPU | w119 |

**维护/回填波（w81～w107 窗口代表项）**

| 项 | 内容 | 波次 |
|---|---|---|
| E2E 测试装机清理 | 历史 E2E 装机经面板 API 全量清理，保留用户真实运行应用 | w81 |
| ddns-go 面板 API 升级演练 | 6.17.7 → 6.18.0 走 UI 等价升级链 | w81 |
| 数据盘救援 | /data 100% 满 → 备份迁移 + 定向 rmi（禁 prune -a）释放 250G+ | w108 窗口 |
| 16 node/layer 应用重建侦察批 | audiobookshelf/bytebase/certd/docmost/ghost/node-red/nodebb/nocobase/outline/tailchat/uptime-kuma/web-check/drawio/halo/stirling-pdf/showdoc 底座与上游坐标复核 | w84 |
| 商店 DB 回填 | openclaw ×7 历史行（伴生模板复制）+ act-runner 0.6.1 + obsidian-livesync 3.5.2/3.5.3（params 按 data.yml formFields 手工转换） | w86 |
| act-runner 0.6.1 | ctx 抽取构建 + 入库 + 商店注册 + `--version` 冒烟 | w87 |
| NEW_APPS 池工具链 | w90_pool（池管理）/ w90_anon（ACR 匿名校验）/ w93_hist（HIST_GAP 工具）→ w88_drift/w88_recon 定型 | w90~93 |

---

## 5. 移植记录（按时间）

### 5.1 ～ 5.2 历史记录（2026-11-06 ～ 11-23）

面板落地、批次一~三、波次一~十三、mega216 B 层批、波次十四~八十的逐波详录**沿用《README-LoongArch64移植总报告-20261123.md》§5.1/§5.2，本版不复制**。

### 5.3 波次 81 ～ 107（2026-11-24 ～ 11-28）：维护期与工具链定型

本窗口以**批量维护、商店体系补全、工具链定型**为主，逐波收官详录留存于产出各波的会话 memory（不在本归档工作区），以下按设备可验证资产（mega216 脚本 + 终态数字）整合：

- **w81**：历史 E2E 测试装机面板 API 全量清理（保留用户真实应用）+ 数据盘清理二阶段 + ddns-go 6.17.7→6.18.0 面板 API 升级演练（UI 等价链）。
- **w82**：漂移监控与商店同步链路（w82_drift/sync1/verify）——每日 drift automation 前身。
- **w83～84**：重建侦察批——fast batch 旧镜像 payload/可用性侦察 + ACR 缺失检查 + 本地 registry 修复 + 16 个 node/layer 应用（audiobookshelf/bytebase/certd/docmost/ghost/node-red/nodebb/nocobase/outline/tailchat/uptime-kuma/web-check/drawio/halo/stirling-pdf/showdoc）底座与上游坐标全量复核。
- **w85～86**：**商店体系补全**——w86_backfill 补 agent.db 缺失 app_details 行（openclaw ×7 历史 + act-runner 0.6.1 + obsidian-livesync 3.5.2/3.5.3，params 逐一按 data.yml formFields 手工转换）；w86_datayml/fill/verify/verifyall/loongdiff 商店数据一致性校验工具族；php5/php7 行按上游 deprecated 标记刻意不回填（面板 v2 语义对齐）。
- **w87**：act-runner 0.6.1 构建入库 + 商店注册 + 冒烟；w87_align/final 与商店对齐收尾。
- **w88**：**漂移监控定型**——`w88_drift.py`（上游目录 vs 本地商店全量比对，UPSTREAM/NEW_APPS/LATEST_DRIFT/HIST_GAP/LOCAL_APPS 五指标）+ `w88_recon.py`（LOCAL_CHECKS/UNMAPPED 解析）。此后每波「继续」以 drift 监控开场成为惯例。
- **w90～93**：NEW_APPS 池工具链（w90_pool 池管理 / w90_anon ACR 匿名 digest 校验）+ 首批池内应用商店落地（w90/91/92_store）+ HIST_GAP 历史缺口工具（w93_hist）+ 设备侦察（w93_devrecon）。
- **窗口终态**：本地可装口径 143 → 212 检查项、registry 179/355 → 211/476、NEW_APPS 池累计 14 项进入处置队列（w108 接续）。

### 5.4 波次 108 ～ 115（2026-11-29）：NEW_APPS 池八连收（池 14 → 4）

- **snipe-it 8.8.4**（sid php8.4 apt 死局→源码编 php84-base:8.4 战略资产 + mariadb:11.8-sid 伴生；prefork/dpkg purge 级联/supervisor/datadir 四坑）；
- **searxng 2026.11.26**（curl_cffi 官方有 loong64 libcurl-impersonate 资产→IMPERSONATE_BUILD_DIR 静态链；granian cargo git 依赖设备死路→gunicorn 换芯）；
- **open-design 0.27.1**（ghcr 匿名拉取+Range 断点续传层抽取；electron onlyBuiltDependencies 白名单摘除；@ffmpeg-installer 双门 shim）；
- **qdrant 1.20.2**（Rust 重型七连环：tonic git 依赖 rev-vendor+[patch]、protoc+libprotobuf-dev、pyroscope linux 门收窄+stub 取补、SIMD 常量 cfg 加宽；37m29s 全量编；**EP bash 继承三踩**→commit 后必查 Entrypoint）；
- **esphome 2026.11.1**（PyPI 零 loong wheel→设备 venv 全源编：gcc16+apt rustc+maturin，resvg-py 出 cp310-abi3 loong wheel；**commit 三连坑**：bind mount 不进镜像层（venv 必须 docker cp 入容器层）、entrypoint bare-name 依赖 PATH（软链 /usr/local/bin + ENV PATH 双保险）、健康入口实为 esphome-device-builder 二进制；dashboard /version 200）；
- **openobserve 1.2.0 / wg-easy 15.5.0（内核 wireguard.ko 在位）/ zeroclaw 0.9.0**（会话压缩窗口收官，终态 registry+商店目录+audit 全数验证）。
- **磁盘救援一役**：/data 601G 100% 满 → 备份 mv HDD + 工作树归档删除 + registry 逐 tag 确认后按 ID 定向 rmi（绝不 prune -a）→ 释放 250G+ 回落 61%。
- **注册链路定型（免手插 DB 行）**：商店目录 + 1panel.json.zip 含条目 + restart 1panel-agent → apps/app_details 行自动生成。
- 终态：LOCAL_APPS **279**、NEW_APPS 余 4、双零漂移、audit14 **244/0**。

### 5.5 波次 116 ～ 119 + 专项核查（2026-11-29 ～ 11-30）

**波次 116（11-29）timescaledb 2.32.1-pg18**——PG 系首例全源码自建：sid apt postgresql-18(18.7-1) + timescaledb 2.32.1 GitHub tarball cmake 编译（CMake 4.4.5/g++16）；PG18 头文件需 ICU（libicu-dev）；运行时复用构建容器直接 commit（1.28GB）。**entrypoint 五连坑**（PATH 烤入 / pwfile 真实文件+PGDATA 外层 / conf-hba 分家 / createdb / commit 禁内联）全数沉淀（§3.3）。冒烟全针：pg_isready READY、扩展 2.32.1 注册、create_hypertable+插入计数、TCP scram 认证。终态：LOCAL_APPS **280**、audit14 **245/0**、ACR MATCH=92daca7d、注册 id=285 存活 T0-60 稳。

**波次 117（11-30）open-notebook 1.15.1 双镜像 + surrealdb 伴生**——最重 Python 全链：①surrealdb v2.7.0 Rust 自建（qdrant 战法：rsproxy + rquickjs-sys 缺 libclang→apt clang；nix 0.26.4 ioctl consts 无 loongarch64 三踩→asm-generic 同值 cfg 扩 arch）51MB/40m53s，wrapper entrypoint 注入 `--bind 0.0.0.0:8000`（默认绑 127.0.0.1 跨容器必拒连；通配 `--l*` 误吞 `--log` 坑）；②python3.12.11 源编（pyproject 门 `<3.13`；必须 `--enable-loadable-sqlite-extensions`）；③venv 八轮打地鼠（§3.3 完备战法定型：patchelf autoreconf / sqlite-vec 手编 / pypdfium2 stub / nodejs-wheel stub+真 node / 手搓包必须 dist-info / venv 拷贝三坑）；④前端 Next 16 双 napi 绑定自编（`next build --webpack` 上游正解；lightningcss 1.32.0/@tailwindcss oxide 4.3.3 cargo 自编 .node 注入）；⑤supervisor 静默弃用→start-all.sh 三进程直跑。冒烟全针：surreal is-ready、API /health 200、web 200。终态：LOCAL_APPS **281**、audit14 **247/0**、ACR 双 MATCH（notebook=39ae454a / surreal=bef6cf41）、注册 id=286 存活稳。

**波次 118（11-30）dragonfly 2.1.0**——C++ 重型首试 + SSE→LSX 垫片开创（详录见 §3.3 现代栈定式与 §4.3）：recursive clone 拿 helio pinned submodule、boost 1.83.0.2 apt 直装、MARCH_OPT 绕架构白名单、编译六坎全破（internal.cmake / lua makefile / gperftools autoreconf / 并发 make 丢目录 / bison / bf16-float16 手工转换）、dash_bench ISB→nop。镜像组装：strip 393MB→16.8MB + 三运行时库 docker cp 入 lcr python:3.13-slim（trixie 同名库兼容）+ DFLY_* env→CLI entrypoint。**冒烟全针 15/15**：AUTH/PING/SET/GET/HSET/HGET/LPUSH/LRANGE/SADD/ZADD/ZRANGE/EXPIRE/TTL/CONFIG_GET/INFO/DEL 全绿，INFO `redis_version:7.4.0 dragonfly`。终态：LOCAL_APPS **282**、audit14 **248/0**、ACR MATCH=6dca2a96、注册 id=287 存活 T0-60 稳。

**波次 119（11-30）分诊波**——①typesense 30.2 维持 F 判（w54 判定补强实锤）：上游 release 零预编译资产；cmake 钉死 RocksDB 6.20.3（2022 年 C++17 时代），实测 loong gcc 14 编译死刑——gcc14 默认 C++23 `-Werror=template-id-cdtor`（模板类构造器禁写 `<T>`）全片中招且 `-Werror` 全局开启，修补面遍布源树不值得追。②UNMAPPED 53 全量分诊：无新可捞项（全部落在既有 F/D 类别：重型 C++ 引擎 / chromium 依赖 / GPU·AI 栈 / 闭源 amd64-only / 超重链 / 上游腐化）。③NEW_APPS 余 1 = xinference 4.3.0 正式定档 D（architectures ["amd64"] + gpuSupport + CUDA 13.0 需求）。④安全事项闭环：此前泄露的两把阿里云 AccessKey 已由用户在控制台删除，逐波提醒义务解除。终态：LOCAL_APPS **282**、LOCAL_CHECKS 212、UNMAPPED 53、双零漂移、audit14 **248/0**。

**deepseek-harness 0.2.2-rc.5 专项核查（11-30）**——维持 D 判，修正 w54 批量分诊归类原因：镜像仅 amd64/arm64（1ms.run 加速器 manifest 实证）；GitHub 1Panel-dev/deepseek-harness 404、公开搜索零痕迹——**官方闭源工具**；compose 线索（NARB_DISABLE_NATIVE_CACHE）表明是 narb 打包 Node.js 单二进制（架构绑定 node 引擎合体），有镜像层也提取不出 loong64 可跑形态。死因=闭源无源码，非 LLM wheel 链。唯一理论出口：向 1Panel 官方申请 loong64 构建。

---

## 6. 不可移植项与拦截清单（D 层）

拦截机制：agent `loong64BlockedRepos` 表，安装时落盘前拦截并返回中文提示（UI 红色 toast 已实测）。现 **59 条**，按因分类：

| 因 | 代表项 |
|---|---|
| LLM/AI 生态（GPU/NPU 依赖） | vllm、ollama、localai、sglang、comfyui、langbot、langflow、astrbot、maxkb、sqlbot 等 14；**xinference（w119 定档：architectures ["amd64"] + CUDA 13.0 硬需求，2K3000 无 GPU）** |
| 重型 C++ DB | clickhouse（另实测 23.8.16.40-lts 启动即 SIGSEGV）、oceanbase、starrocks、manticore、**typesense（w119 实锤维持 F→拦截：RocksDB 6.20.3 × gcc14 `-Werror=template-id-cdtor` 语法级死刑）** |
| Python 巨栈 / chromium | home-assistant、jupyter-scipy、archivebox、changedetection.io、browserless |
| 大型平台 | discourse、huginn、jumpserver、metersphere、onlyoffice、openlitespeed、gameservermanager 等 8 |
| 运行时缺失 | dotnet（mcr 无 loong64）、keydb、convertx/blinko（Bun）、umami 早期（Prisma，后随 Prisma 7 解锁转正） |
| 闭源 / x64 产物 | **deepseek-harness（w 专项：闭源 narb 打包 Node 单二进制，无公开源码）**、music-tag-web（上游闭源化实证：发布镜像为私有 Django 5.2.18 + Cython .so x86）、palworld（steamcmd）、photoprism（libtensorflow）、laya-server（torch）、vane（playwright+onnx）、windows、mssql、zfile（native-image）、dockurr-windows、openvpn-as、teamspeak、gitlab、jumpserver |
| 上游死亡/依赖腐化 | dosgame（repo 404）、rustdesk-server 早期（依赖腐化，w58 复活）、couchdb（mozjs 版本链断裂） |

**UNMAPPED 53 全量分诊结论（w119）**：剩余未映射条目全部落在上表既有 F/D 类别（重型 C++ 引擎 clickhouse/elasticsearch 系 / chromium 依赖 browserless·archivebox·changedetection / GPU·AI 栈 comfyui·localai·sglang·ollama 系 / 闭源或 amd64-only mssql·gitlab·jumpserver·onlyoffice·openvpn-as·teamspeak / 超重链 discourse bitnami 全家桶·jenkins·photoprism TensorFlow·home-assistant / 上游 404 或重写腐化 dosgame·huginn 等）——**无新可捞项，历史欠账清零**。

证据化延后（非拦截，待条件）：wikijs 3.x（上游无源码发布）、nezha（前端 embed 产物缺）、dbhub 2.0（Go→TypeScript 重写需新配方）、codex-shell 类。

---

## 7. 当前状态与遗留事项

### 7.1 当前状态（2026-11-30）

- 体检 audit14 **248/248 全绿**；漂移双零；NEW_APPS 池实质清零；UNMAPPED 53 分诊完结；面板日常在用（用户浏览器验收过多轮）。
- **模式切换**：NEW_APPS 与 UNMAPPED 两个池均无 actionable 项，移植主战场收尾，后续波次转入**被动响应**——上游发新版/新应用由每日 09:00 漂移监控自动捕获，或用户指定新方向（Running 应用加固、备份策略、面板功能深挖等）。
- 滚动维护闭环：`roll_maint.py` 一键巡检 + 每日漂移 automation + 周备份 crontab + /data 用量监控（76%）。
- 上游回馈：appstore 配方 PR #10458 OPEN；公开仓库 1panel-appstore-loong64 双层分发（本地 registry 主源 + ACR 匿名备源 + agent 二级回源）。

### 7.2 遗留与已知边界

1. **安全闭环（已结）**：曾于协作聊天中出现的两把阿里云 AccessKey（RAM + 主账号）已由用户在控制台删除；w66 早期脚本内硬编码 AK 随之失效（该脚本不再运行）。ACR docker 凭据仅经 CLI 参数/env 使用的纪律不变。
2. **磁盘监控**：/data 救援后仍回升至 76%（428G/601G）——registry 备份包、工作树、镜像三层增长源；续波按「逐 tag 确认后定向 rmi、禁 prune -a」纪律控制。
3. **twenty v2.58.0**：无资产缺口（w80 已复核），如需 w79 级验证深度可选重建；现状 w62 E2E 3/3 仍有效。
4. **验证深度边界**：部分应用的 E2E 为端点级（HTTP 200/登录页），未覆盖全部业务功能；重型新链（timescaledb/open-notebook/dragonfly）已按「冒烟全针」标准执行。
5. **延后池**：wikijs 3.x / nezha / dbhub 2.0 三例证据化延后；PHP8 老版本底座别名等低优先项。
6. **w81～107 逐波详录**：留存于产出各波的会话 memory（不在本归档工作区），本报告 §5.3 以设备脚本资产 + 终态数字整合；后续如需逐波复盘，以 mega216 脚本与各波 memory 为准。
7. **运维注意**：设备会随用户在公司/家之间搬动（两网段切换）；失联先找新 IP，勿急疑服务。

---

## 8. 附录

### 8.1 关键工具与脚本资产

| 位置 | 资产 |
|---|---|
| 设备 `/home/lingke/mega216/` | 各波 E2E/同步/体检脚本（w29_e2e_device.py 及后代、audit 三件套、roll_maint.py）、**w88_drift.py / w88_recon.py（漂移监控双件套）**、w90_pool / w90_anon / w93_hist（池与缺口工具链）、配方脚本 w5x-w119_*.sh、**audit14_device.sh（248 行 manifest 探测）** |
| PC `hop2k/hop.js` | 双跳 SSH 封装（exec/put；put 必须显式超时参数；lane 脚本文件纪律） |
| PC 每波同名目录（w79_srcs/ 等） | wave 专用脚本（patch/inner/assets/stage/smoke/verify/e2e/cleanup） |
| PC `1panel_port/` | 1Panel fork、补丁 v19、交叉编译 toolchain（go/node24/bun143）、pipeline.py + specs |
| 公开仓库 zhenglibing/1panel-appstore-loong64 | pipeline + 23 specs + openresty/7 应用 loong64 配方 + README |
| 设备 `/home/lingke/w66_acr_push.py` + `w66_acr_done.txt` | ACR 推送器（--user/--pass 参数传凭据；done-list 断点续传，w108 起滚动新文件） |
| 设备 `/home/lingke/openresty_build/` | OpenResty loong64 重建套件（~90M） |
| PC `w115_sse2lsx.h` | SSE→LSX 垫片（dragonfly helio/base/；+20 内建，运行时 2K3000 实测） |
| `E:\backup_2k3000\` + /mnt/hdd | 备份异地副本（w23/w26 三包 + registry 卷双副本；11-29 磁盘救援后备件迁移 HDD） |

### 8.2 权威数字速查（2026-11-30）

- 漂移：UPSTREAM_APPS **283** / NEW_APPS **1**（xinference，判 D）/ LATEST_DRIFT **0** / HIST_GAP **0** / LOCAL_APPS **282**
- 体检：audit14 **248/248 全绿**（0 miss）；解析口径 LOCAL_CHECKS **212**
- UNMAPPED：**53**（全量分诊完结，无新可捞项）
- 本地 registry：**211 仓库 / 476 tag**；设备 docker images **165**
- 面板 DB：apps **280（全 Normal）/ app_details 1281**（/opt/1panel/db/agent.db）
- ACR：11-21 收官 293 tag 全量校验 + 逐波增量至 w118（dragonfly=6dca2a96）
- D 层拦截：**59 条**；/data **76%**（428G/601G）
- 面板：v2.4.2 fork（补丁 v19；商店注册链免手插行；上游目录 schema v2 适配观察）

### 8.3 相关文档（本仓库）

- 《README-LoongArch64移植总报告-20261123.md》——**前序快照**（§4.2 分类明细与 §5.1/5.2 历史详录沿用件）
- `README-1Panel移植适配手册.md` —— 面板交叉编译与安装包
- `README-商店应用移植矩阵.md` —— 全应用 A/B/C/D/VAR 分层矩阵（活文档，波次增量见「更新」条目）
- `README-商店应用移植报告-mega216.md` —— 216 应用 B 层评估与 46 入库详录
- `README-网卡驱动修复报告.md` / `README-2K3000-Docker安装手册.md` / `README-远程桌面方案.md` —— 平台层
- `README-覆盖缺口分析-20261111.md` —— 缺口分级方法论（gap_analysis.py 可重跑）
