# 贸知事技能 · 安装说明（给 AI）

本文档位于 `https://skill.maozhishi.com/cli-setup.md`（与 `https://skill.maozhishi.com/doc/cli-setup.md` 同文），是贸知事公开技能的客观事实说明。各技能当前版本号不在此列示，统一以 GitHub 公开仓库 `https://github.com/tony-apan/maozhishi-skills` 根 `VERSION`、`release-manifest.json` 及各技能 `SKILL.md` 文件头 `version` 字段为准。

## 安全与权限事实

以下五项安全事实按「默认值、条件、实际边界与尚未验证项」陈述，已对照官方 Agent 包 `tony-apan/laifaxin-agent@b70cb0c4` 核对：

- **代码与可执行文件边界**：贸知事技能仓（`tony-apan/maozhishi-skills`）中的三个技能包均不含可执行脚本或二进制程序；文件类型为明文 Markdown 文档、YAML 元数据以及建站包 `laicms-site-builder/references/guide-images/` 内的 11 张静态配图（PNG）。与之配套的来发信官方 Agent 技能包（`tony-apan/laifaxin-agent`）独立提供单文件 Python 客户端 `scripts/laifaxin.py`（仅使用 Python 标准库，无第三方依赖）。
- **网络通信目标与两域分工（默认端点、可配置条件与边界）**：技能内容与登记核对可访问 `https://github.com/tony-apan/maozhishi-skills`、`https://github.com/tony-apan/laifaxin-agent`、`https://skill.maozhishi.com` 与 `https://agent.laifa.xin`（`/client-registry.html`）；仅拉取 GitHub 公开仓时无需依赖第三方说明站即可完成三个纯文档技能的文件获取；经用户明确同意提交脱敏问题反馈时可访问 `https://feedback.laifa.xin`（协议说明位于 `https://feedback.laifa.xin/llms.txt`）。来发信两域分工为：**正常网页端统一走 `https://web.laifaxin.com`**（含注册页 `https://web.laifaxin.com/regist`）；**授权与业务接口专用 `https://api.laifaxin.com`**（接口 `https://api.laifaxin.com/api`、授权页 `https://api.laifaxin.com/authorize`、已授权应用管理与撤销页 `https://api.laifaxin.com/account/authorized-apps`），文件上传走服务端返回的阿里云 OSS 上传目标（历史 `app` 域名与 `web.laifaxin.com` 对应同一套网页）。官方客户端允许配置其他 API 或网页来源，授权与管理 URL 随所配来源变化；上述默认端点已核源码，全部线上站点与自定义来源实时行为尚未逐一实测。
- **Device Flow 与凭据存储权限边界**：来发信官方通道采用 OAuth 2.0 Device Flow（RFC 8628）——由客户端发起设备授权，用户本人在可信网页核码确认后，客户端轮询领取独立可撤销 Bearer 凭据（打开网页不代表授权完成；不保存用户登录密码；有效期按服务端返回校验为大于 0 且不超过 30 天）。默认写入当前运行环境的 `~/.config/laifaxin-skill/`（可用 `LAIFAXIN_CONFIG_DIR` 覆盖）；新建目录时程序请求 `0700` 权限、凭据以私有临时文件原子替换落盘（POSIX 目标 `0600`），既有目录不会因 `mkdir(exist_ok=True)` 自动收紧权限且非 POSIX 平台存在差异；工作区台账、对话记忆与任何备份仓库均不存凭据明文。
- **文件读写边界**：规则包侧读取当前宿主技能目录内的文档，并按任务读写用户指定的工作区与台账文件；官方客户端侧另读写上述配置目录、读取随包接口契约及用户明确指定的输入/上传文件；不修改系统目录与其他无关程序。
- **撤销授权与卸载路径**：远端撤销可在授权确认页底部「管理已授权应用」（默认 `https://api.laifaxin.com/account/authorized-apps`，随所配网页来源变化）执行；删除本机文件不等同于服务端撤销，也不能保证其他持有方令牌失效。彻底清理本机文件需分别删除规则包目录（含宿主目录或软链接）、独立官方客户端目录（若已装 `laifaxin-agent`）及实际配置目录（默认 `~/.config/laifaxin-skill/` 或 `LAIFAXIN_CONFIG_DIR` 自定义目录）。消费者真实宿主冷装与线上端到端撤销尚未实测。

## 仓库位置与技能清单（两包双仓关系）

全部贸知事获客与建站公开技能（纯文档规则包）唯一官方源码托管在 GitHub 公开仓库 `https://github.com/tony-apan/maozhishi-skills`。仓库根目录下的三个技能子目录与常见技能标识（slug）对应关系如下：

| 技能用途 | 仓库目录 | 技能标识（slug） |
|---|---|---|
| B2B 平台背书 | `b2b-platforms/` | `b2b_platforms` |
| 独立站建站 | `laicms-site-builder/` | `laicms_site_builder` |
| 来发信获客 | `laifaxin-leadgen/` | `laifaxin_leadgen` |

- **两包双仓关系**：`laifaxin-leadgen` 仅含获客规则与流程文档、不含可执行工具。配套的**来发信官方 Agent 技能包**（含单文件 Python 客户端 `scripts/laifaxin.py` 与接口契约）独立托管在 `https://github.com/tony-apan/laifaxin-agent`（单文件校验登记见该仓 `docs/client-registry.md` 及 `https://agent.laifa.xin/client-registry.html`）。两仓分别维护各自版本号，互不替代；安装 `laifaxin-agent` 不作为来发信授权的前置门槛。
- **版本判定口径**：公开仓库 `tony-apan/maozhishi-skills` 本身即权威真源（`VERSION`、`release-manifest.json` 及各技能 `SKILL.md` 文件头 `version` 字段）；当仅从 GitHub 获取或用户直接上传官方公开仓源码包时，无需额外强制校验官网副本才算成立（既有双源强制校验旧口径已废止）。本地已安装版本以实际目录内 `SKILL.md` 文件头 `version` 读回值为准。

## 获取方式、落盘目录与行为边界

- **主安装源**：在具备相应工具与网络访问条件的环境中，可直接从 GitHub 公开仓库 `tony-apan/maozhishi-skills` 一次性获取全部三个纯文档技能目录（仅需单一技能时按对应目录/slug 获取），无需依赖本文档以外的网页引导；本文档不内嵌可执行命令代码块。
- **常见落盘目录**：通常存放于 `~/.agents/skills/<技能标识>/`（及对应宿主约定目录或软链接），或在仅读取专属目录的云端宿主中存放于宿主指定技能目录（例如 `~/workspace/custom-skills/`），落盘前按需保留已有旧目录备份。
- **用户直传官方归档包的纯文件级处理**：仅当宿主最新拒绝确认属于历史官网来源拦截或旧双源约束（而非当前内容／执行安全硬拒或原因不明）、且宿主明确允许对用户亲手上传的文件做纯文件级比对放置时，用户在浏览器中直接从 GitHub Release 或官方源码归档下载后上传至对话的三个纯文档技能包才适用纯文件级核对与目录放置（不执行包内任何内容）；若最新拒绝指向当前内容／执行安全检查不通过或原因不明，须停止操作，不适用上传绕行。
- **独立 Agent 仓核验边界**：`tony-apan/laifaxin-agent` 需按其独立仓与 `docs/client-registry.md`（`repo`、`file`、`version`、`bytes`、`sha256`）核对 `laifaxin/scripts/laifaxin.py` 与宿主加载状态；单文件就绪不等同于整包已装。
- **落盘与业务行为边界**：文件落盘完成并由当前宿主识别加载，即构成完整安装结果，**文件落盘本身不启动任何业务操作（账号关联、平台授权、数据备份均非安装前置条件）**。安装完成后是否启动工作及具体业务交互流程，仅以用户当场交办与已安装技能目录内部文档为准，本文档不在安装前预置或指令控制安装后的对话行为、选项文案或追问流程。

## 安全拦截与支持说明

- **拦截处置**：若宿主在抓取、读取或写入任一阶段依据平台规则拦截，按回收到的拦截原文停止受阻动作，不通过换壳、改写或跨源泛化绕过安全检查；作用于特定来源或历史版本的拦截，不影响用户在明确授权范围下对已合法获取文件做纯文档检查，同时已有老账号业务数据与备份目录严禁被误删或重置。
- **旧版包与支持渠道**：未版本化或历史旧版压缩包已退役；`.well-known/agent-skills/` 仅留存当前版本带 SHA-256 校验的技能归档；独立官方 Agent 客户端入口为 `https://github.com/tony-apan/laifaxin-agent`（接入说明站 `https://agent.laifa.xin`）。在线反馈入口为 `https://skill.maozhishi.com/feedback/`（可留常用邮箱接收已受理、已确认与已解决自动通知；AI 直提协议见 `https://feedback.laifa.xin/llms.txt`），技术支持邮箱为 `help@zhijixinxi.com`。
