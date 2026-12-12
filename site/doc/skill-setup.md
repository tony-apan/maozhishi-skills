# 贸知事技能仓 · 用户安装指南

本页是面向用户阅读的安装事实指南，说明贸知事三个公开技能——B2B 平台背书（`b2b_platforms`）、独立站建站（`laicms_site_builder`）与来发信获客（`laifaxin_leadgen`）——的公开仓库来源、安全与权限事实、安装途径边界以及装后衔接说明。

- 图文网页版分步指南：`https://skill.maozhishi.com/setup/`
- 面向 AI 助手阅读的统一安装说明真源位于：`https://skill.maozhishi.com/cli-setup.md`
- 公开源码仓库位于：`https://github.com/tony-apan/maozhishi-skills`
- 各技能当前版本均以公开仓库登记为准，本页不固定列示版本号（完整安全与权限边界见文末「安全与权限事实」）。

## 开始前需要了解的三项事实

- **技能形态**：公开仓库中的三个技能不含任何可执行脚本或二进制程序；文件类型为明文目录、Markdown/YAML 文档及建站包内 11 张静态配图（PNG）。
- **环境条件**：通过命令行直拉需要运行环境具备可用的 `Node.js`、`git`、目标目录写入权限以及可访问 `github.com` 的网络连接；不同 AI 助手或设备环境的支持情况存在差异，实际落盘与宿主识别结果取决于具体环境与网络条件。
- **旧版 zip 入口与独立官方 Agent 仓说明**：原 `skill.maozhishi.com` 的 `.zip` 压缩包与发现索引属于旧版入口，已从新版安装路径退役。本指南三个纯文档技能以 GitHub 公开仓 `tony-apan/maozhishi-skills` 为主来源；与之配套的来发信官方 Agent 技能包独立托管于公开仓 `tony-apan/laifaxin-agent`（`https://agent.laifa.xin` 现为该独立官方仓的说明与单文件校验登记站，已下线旧 zip 下载）。

## 途径一：在支持读取链接与调用工具的 AI 助手中安装

适用于支持读取外部链接并调用本地工具的 AI 助手环境（具体客户端的界面入口与识别路径因宿主而异，以所用客户端实际界面为准）。

- **发起方式**：按《安装安全更新规则》v1.0，本页不提供预制复制话术框或内嵌命令代码块。用户可在 AI 助手对话框中用自己的话说明安装需求，告知公开仓库地址 `https://github.com/tony-apan/maozhishi-skills` 及面向 AI 的安装说明真源 `https://skill.maozhishi.com/cli-setup.md`（默认开局一次全量安装全部三个技能 `b2b_platforms`、`laicms_site_builder`、`laifaxin_leadgen`，不再逐项分批装；如仅需单装其中某一个技能，在对话里直接说明即可）。
- **可能看到的界面反馈**：在具备联网与工具调用能力的宿主环境中，AI 助手可能先读取 `https://skill.maozhishi.com/cli-setup.md`，再依据文档从公开仓库拉取文件。若宿主在联网、读取或执行前设有确认机制，界面可能弹出宿主自带的权限或操作确认卡片，由用户按实际情况自行选择允许或取消。
- **核对落盘输出与回执信息**：拉取与落盘结束后，可供核对的三项信息包括：本次安装的技能名称与标识（`b2b_platforms`、`laicms_site_builder`、`laifaxin_leadgen`）、可核实的对应版本信息（无法核实时如实说明，不以公开仓库最新版冒充本次本地已安装版本）、实际存放的本地目录路径。命令退出状态与目标目录文件情况分别反映执行结果和实际落盘情况，均不等同于宿主已识别、加载或启用技能。

## 途径二：在本机终端或文件环境中获取

适用于习惯直接使用本机命令行终端，或所用 AI 助手不代跑工具、但支持读取本机技能目录的环境。

- **本机终端环境**：macOS 可使用系统「终端（Terminal）」，Windows 可使用「PowerShell」或「命令提示符」，Linux 可使用系统终端。用户可通过本地技能管理工具或 Git 工具直接从官方 GitHub 公开仓库 `https://github.com/tony-apan/maozhishi-skills` 获取对应技能目录（`b2b-platforms`、`laicms-site-builder`、`laifaxin-leadgen`）并落盘至宿主支持的技能目录（全局常见路径为 `~/.agents/skills/<技能标识>`，部分宿主会在 `.claude/skills/` 等目录建立同名软链接）。
- **核对本机落盘目录与宿主识别边界**：本机目标目录已写入文件仅反映文件落盘状态，不等同于 AI 宿主已完成识别、加载或启用技能。不同 AI 宿主客户端（包括 Muse、WorkBuddy 等）识别本机已落盘技能的菜单入口与列表刷新机制存在差异，具体识别状态以所用客户端自身文档或新会话内实际加载核实结果为准。

## 装好之后：装后确认、平台授权与数据备份边界

- **装后确认**：文件落盘仅表示技能文档已存放在当前宿主技能目录，不会自动启动业务作业。具体装后确认项与启用边界以公开仓库内各技能自身的 `SKILL.md` 与 `start-card.md`（《开工卡》）为准；完成安装与宿主加载读回后，助手衔接《开工卡》唯一首屏呈现下一步选择引导，经用户点选后方才推进。
- **业务平台授权**：使用来发信、AllinCMS 或 B2B 平台等功能时，账号关联与平台授权**不属于安装完成的前置条件**，与技能文件落盘相互独立；具体授权办理路径、时机与凭据边界以公开仓库内各技能对应的平台指南与说明文档为准。
- **数据备份与换账号接续**：工作区数据备份与换账号接续同样不属于安装完成的前置条件，不与文件落盘绑定；具体规则与适用条件以公开仓库共用的备份与换账号接续文档（`shared/backup-continuity-spec.md`）为准。

## 其他环境说明

- **仅有 Git 工具的环境**：具备 Git 环境的终端可直接从官方公开仓库 `https://github.com/tony-apan/maozhishi-skills` 获取完整明文目录，将对应技能子目录（`b2b-platforms`、`laicms-site-builder`、`laifaxin-leadgen`）按所用 AI 助手支持的技能目录约定存放。
- **无终端环境的纯对话场景（如仅网页版或移动端应用）**：若所用产品未提供命令行能力或本地技能目录入口，可通过浏览器访问 GitHub 公开仓库（`https://github.com/tony-apan/maozhishi-skills`）查阅各技能的 `SKILL.md` 及配套文档。直接阅读仓库内单个 `SKILL.md` 文件仅属于文本阅读，不等同于包含配套参考文件在内的完整本地安装。
- **旧版 zip 入口与官方 Agent 仓**：原 `skill.maozhishi.com` 的 `.zip` 技能包下载页与发现索引已从新版安装路径退役，本指南不再列示旧版压缩包下载链接；来发信官方 Agent 技能包现行统一指向独立 GitHub 公开仓 `https://github.com/tony-apan/laifaxin-agent`（`https://agent.laifa.xin` 为其配套说明与单文件校验登记站）。

## 版本核对、更新与旧入口迁移

- **版本口径**：各技能当前发布版本以 GitHub 公开仓库（`https://github.com/tony-apan/maozhishi-skills`）根 `VERSION`、`release-manifest.json` 及各技能 `SKILL.md` 文件头 `version` 字段三处分级对应核验为准；本地已安装版本以对应技能目录内 `SKILL.md` 文件头 `version` 读回值及可核实的本地版本记录为依据，不凭单一说明页面或记忆推定版本号。
- **日常更新（尚未定稿）**：经由 GitHub 公开仓安装后的日常更新方式与工具更新行为尚待完整实测验证定稿。
- **旧入口用户迁移**：对于此前经由旧域名入口安装过旧版或异名技能（例如旧入口的 `laifaxin` 对应公开仓的 `laifaxin_leadgen`）的用户，一般原则是在核对公开仓落盘文件无误前保留原有本地目录备份。

## 遇到停顿或异常时的处理渠道

- 拉取或安装过程中可能遇到两类不同性质的阻断：一类是网络超时、无法连接 `github.com`、缺少运行工具、目标目录不可写等技术异常；另一类是宿主依据平台规则或权限设置暂停或拒绝操作，或用户本人的既有决定。两类情况性质不同，也可能同时出现，具体界面提示以实际环境输出为准。若因宿主未获准访问 `skill.maozhishi.com` 导致受阻，可参阅图文排查页 `https://skill.maozhishi.com/help/safety-block/index.html`。
- 问题反馈渠道首选在线反馈页 `https://skill.maozhishi.com/feedback/`（无需 GitHub 账号，可留常用邮箱接收已受理、已确认与已解决自动通知；AI 助手自发现协议见 `https://feedback.laifa.xin/llms.txt`），也支持技术支持邮箱 `help@zhijixinxi.com` 与公开仓库 Issues（`https://github.com/tony-apan/maozhishi-skills/issues`）；反馈材料通常包括停顿界面截图、完整提示原文与所用 AI 助手名称（提交前可自行遮挡个人及客户敏感信息）。
- 未完成安装时，仍可在现有对话能力、资料与授权范围内开展相关工作；具体可完成内容取决于任务条件。

## 安全与权限事实

以下五项安全事实按「默认值、条件、实际边界与尚未验证项」陈述，已对照官方 Agent 包 `tony-apan/laifaxin-agent@b70cb0c4` 核对：

- **代码与可执行文件边界**：公开仓库 `tony-apan/maozhishi-skills` 中的三个技能包均不含可执行脚本或二进制程序；文件类型为明文 Markdown 文档、YAML 元数据以及建站包 `laicms-site-builder/references/guide-images/` 内的 11 张静态配图（PNG）。与之配套的来发信官方 Agent 技能包独立托管于 `https://github.com/tony-apan/laifaxin-agent`，含单文件 Python 客户端 `scripts/laifaxin.py`（仅使用 Python 标准库，无第三方依赖）。
- **网络通信目标与两域分工（默认端点、可配置条件与边界）**：安装、版本核对与单文件校验登记访问 `https://github.com/tony-apan/maozhishi-skills`、`https://github.com/tony-apan/laifaxin-agent`、`https://skill.maozhishi.com` 与接入登记站 `https://agent.laifa.xin`（`/client-registry.html`）；经用户同意提交脱敏问题反馈时访问 `https://feedback.laifa.xin`；来发信两域分工明确、互不冲突——**正常使用网页端统一走 `https://web.laifaxin.com`**（含注册页 `https://web.laifaxin.com/regist`）；**授权与接口专用 `https://api.laifaxin.com`**（接口 `https://api.laifaxin.com/api`、授权页 `https://api.laifaxin.com/authorize`、已授权应用管理页 `https://api.laifaxin.com/account/authorized-apps`），文件上传走服务端返回的阿里云 OSS 上传目标。官方客户端允许配置其他 API 或网页来源，授权与管理 URL 随所配来源变化；上述默认端点已核源码，全部线上站点与自定义来源实时行为尚未逐一实测。
- **Device Flow 与凭据存储权限边界（区分权限要求与程序保证）**：来发信官方通道采用 OAuth 2.0 Device Flow（RFC 8628）——由客户端发起设备授权，用户本人在可信网页核码确认后，客户端轮询领取独立可撤销 Bearer 凭据（打开网页本身不代表授权完成；不保存用户登录密码）。RFC 8628 不规定固定有效期；客户端按服务端返回的 `expires_in` 校验为大于 0 且不超过 30 天，不保证固定 30 天。默认写入当前运行环境的 `~/.config/laifaxin-skill/`，可通过 `LAIFAXIN_CONFIG_DIR` 覆盖目录；新建目录时程序请求 `0700` 权限、凭据以私有临时文件原子替换落盘（POSIX 目标 `0600`），但已存在目录不会因 `mkdir(exist_ok=True)` 自动收紧权限且非 POSIX 平台存在差异，实际目录权限须按运行环境核实；工作区台账、对话记忆与任何备份仓库均不存凭据明文。
- **文件读写边界（分列规则包、客户端配置与用户指定数据）**：规则包侧读取当前宿主对应的技能目录（常见为 `~/.agents/skills/<技能标识>/` 或宿主专属技能目录）内的文档，并按任务读写用户指定的工作区与台账文件；官方客户端侧另读写上述配置目录（`~/.config/laifaxin-skill/` 或 `LAIFAXIN_CONFIG_DIR` 覆盖目录）、读取随包接口契约目录及用户明确指定的输入/上传文件；不修改系统目录与其他无关程序。
- **撤销授权与卸载路径（远端撤销与本机清理分开）**：远端撤销可在授权确认页底部「管理已授权应用」（默认 `https://api.laifaxin.com/account/authorized-apps`，随所配网页来源变化）执行；删除本机文件不等同于服务端撤销，也不能保证其他持有方令牌失效。本机彻底卸载需按实际安装布局分别删除规则包目录（含宿主目录或软链接）、独立官方客户端目录（若已装 `laifaxin-agent`）以及实际配置目录（默认 `~/.config/laifaxin-skill/`，若设置了 `LAIFAXIN_CONFIG_DIR` 须清理该自定义目录）。消费者真实宿主冷装与线上端到端撤销尚未实测。
