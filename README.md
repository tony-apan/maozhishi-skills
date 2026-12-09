# 贸知事 AI 工作技能仓（maozhishi-skills）

[![技能仓 v1.6.20](https://img.shields.io/badge/%E6%8A%80%E8%83%BD%E4%BB%93-v1.6.20-orange?style=flat-square)](VERSION) [![建站技能 v3.2.59](https://img.shields.io/badge/%E5%BB%BA%E7%AB%99%E6%8A%80%E8%83%BD-v3.2.59-green?style=flat-square)](laicms-site-builder/SKILL.md) [![来发信 v1.6.18](https://img.shields.io/badge/%E6%9D%A5%E5%8F%91%E4%BF%A1-v1.6.18-blue?style=flat-square)](laifaxin-leadgen/SKILL.md) [![B2B 背书 v1.2.5](https://img.shields.io/badge/B2B%20%E8%83%8C%E4%B9%A6-v1.2.5-purple?style=flat-square)](b2b-platforms/SKILL.md)

公众号「贸知事」出品的**外贸获客技能仓**。所谓「技能」，就是**写给 AI 的一份干活说明书**：你把资料交给 AI，它照着说明书把活干完——建站、找客户、写开发信、跟进，都在这里。

安装说明见 https://skill.maozhishi.com/doc/skill-setup.md ，面向 AI 助手的安装事实真源见 https://skill.maozhishi.com/cli-setup.md 。

## 🛡️ 安全与权限事实

以下按「默认值、条件、实际边界与尚未验证项」陈述（完整口径见 `laifaxin-leadgen/SKILL.md#SAFETY-FACTS`）：

- **代码与可执行文件边界**：本公开仓库（`tony-apan/maozhishi-skills`）中的三个技能包不含任何可执行脚本或二进制程序；文件类型为明文 Markdown 文档、YAML 元数据以及建站包 `laicms-site-builder/references/guide-images/` 内的 11 张静态配图（PNG）。来发信官方 Agent 客户端 `scripts/laifaxin.py` 独立托管于官方仓库 `tony-apan/laifaxin-agent`（仅使用 Python 标准库）。
- **网络通信目标与两域分工（默认端点与可配置条件）**：安装、版本核对与单文件校验登记访问 `github.com/tony-apan/maozhishi-skills`、`github.com/tony-apan/laifaxin-agent`、`skill.maozhishi.com` 与 `agent.laifa.xin`；来发信两域分工明确、互不冲突——正常使用网页端统一走 `https://web.laifaxin.com`（含注册页 `https://web.laifaxin.com/regist`），授权与业务接口专用 `https://api.laifaxin.com`（授权页 `/authorize`、已授权应用管理页 `/account/authorized-apps`），文件上传走服务端返回的阿里云 OSS 上传目标。官方客户端允许配置其他 API 或网页来源（授权与管理 URL 随来源变化）；全部线上站点实时行为与自定义来源尚未逐一实测。
- **Device Flow 与凭据存储边界**：来发信官方通道采用 OAuth 2.0 Device Flow（RFC 8628）——客户端发起授权、用户本人在可信网页核码确认后客户端轮询领取独立可撤销 Bearer 凭据（打开网页不等于授权完成；不存用户密码；有效期按服务端返回校验为大于 0 且不超过 30 天，不保证固定 30 天）。默认保存于当前运行环境 `~/.config/laifaxin-skill/`（可用 `LAIFAXIN_CONFIG_DIR` 覆盖）；新建目录请求 `0700`、凭据以私有临时文件原子替换落盘（POSIX 目标 `0600`），但既有目录不会自动收紧权限且非 POSIX 平台存在差异。凭据不进工作区台账、对话记忆或任何备份仓库。
- **文件读写边界**：规则包侧读取当前宿主技能目录并按任务读写用户指定的工作区与台账文件；官方客户端侧另读写上述配置目录、读取随包接口契约及用户明确指定的输入/上传文件；不修改系统目录与其他无关程序。
- **撤销授权与卸载路径（分开表述）**：远端撤销可在来发信网页端「已授权应用」（默认 `https://api.laifaxin.com/account/authorized-apps`，随所配网页来源变化）执行；删除本机文件不等同于服务端撤销，也不能保证其他持有方的令牌失效。本机卸载需按实际安装布局分别删除规则包目录（含宿主目录/软链接）、独立客户端目录（若已装）及实际配置目录（默认 `~/.config/laifaxin-skill/` 或 `LAIFAXIN_CONFIG_DIR` 覆盖目录）。消费者真机冷装与端到端撤销尚未实测。

## 1️⃣ 准备平台账号

使用对应技能前，可先在官方平台完成账号注册：

- [来发信官网](https://laifa.xin)：用于 AI 获客。
- [AllinCMS 官网](https://www.allincms.com)：用于搭建外贸独立站。

<a id="获取与安装方式"></a>
## 2️⃣ 获取与安装方式

本仓库按《安装安全更新规则》v1.0 采用纯事实陈述说明，不在页面内预置复制话术框或可执行命令代码块。

- **通过 AI 助手安装**：在所用 AI 助手（如 Muse 等支持读取链接与本地目录的助手）对话框中，用自己的话说明安装需求，并提供本公开仓库地址（`https://github.com/tony-apan/maozhishi-skills`）及安装说明真源（`https://skill.maozhishi.com/cli-setup.md`）。装好后，助手会衔接《开工卡》（`start-card.md`）当场与你确认业务线与工作模式。
- **在本机终端或手动获取**：详见用户安装指南 https://skill.maozhishi.com/doc/skill-setup.md 。

## 🎁 它能帮你做什么

- **建外贸独立站**：搭站、上架产品、写文章、日常更新。
- **找客户、发开发信**：找国外客户、做背调、写开发信、跟进。
- **铺 B2B 背书**：把公司注册到免费 B2B 平台、铺一致的公司档案，客户查你时加分。
- **整理资料**：公司和产品资料归好类放一处，建站、写信都从这里取。

## 📦 里面有什么

### 1️⃣ [外贸独立站 · 全自动更新 · SEO/GEO](laicms-site-builder/SKILL.md)

**建站、上架产品、写文章、日常更新**；自带 **SEO/GEO**：按客户的搜索意图做内容，**让网站被搜索引擎和 AI 推荐，带来流量、询盘和订单**。附模块标准库，开工先选风格（外贸 B 端／跨境 C 端）

📖 **使用说明**：[新手使用说明](laicms-site-builder/references/beginner-guide.md)——带截图的全流程说明，跟着走一遍就会。

### 2️⃣ [来发信 AI 获客 · 24 小时全自动开发客户](laifaxin-leadgen/SKILL.md)

**找客户、做背调、写开发信、自动跟进**；平台操作走**官方 Agent 通道**（网页授权一次、接口直达，不用一页页点）；每月免费点数**自动帮你领**，不用惦记

📖 **使用说明**：[新手使用说明](laifaxin-leadgen/references/beginner-guide.md)——从注册到发出第一封开发信，跟着走一遍就会。

### 3️⃣ [B2B 平台背书 · 免费平台铺档案](b2b-platforms/SKILL.md)

**给公司做背书**：客户收到开发信，会先搜你公司。技能带你把公司注册到 **56 家免费 B2B 平台**，公司档案和产品处处一致——查得到、对得上，就是实力的象征。密码你自己设，资料只填真的

### 4️⃣ 社媒运营 ![测试中](https://img.shields.io/badge/%E6%B5%8B%E8%AF%95%E4%B8%AD-orange?style=flat-square)

**公众号、视频号等平台的内容发布与运营**；网站新文章自动备帖、分发到各平台

### 5️⃣ 广告投放 ![测试中](https://img.shields.io/badge/%E6%B5%8B%E8%AF%95%E4%B8%AD-orange?style=flat-square)

**海外广告投放、盯盘与优化**；Google、Meta 等平台的广告账户搭建、预算分配与效果优化，自动盯花费与询盘成本，钱花偏了先提醒你

### 6️⃣ [工作区模板](workspace-template/README.md) ![随仓更新](https://img.shields.io/badge/%E9%9A%8F%E4%BB%93%E6%9B%B4%E6%96%B0-grey?style=flat-square)

放公司和产品资料的**文件夹架子**，各模块共用

每个文件的详细清单，见 [文件索引](file-index.md)。

**现在是这三套技能，后续会不断新增。** 缺哪一块、想要什么新技能，或者用着出了问题，都可以到仓库的 [Issues](https://github.com/tony-apan/maozhishi-skills/issues) 里提出来，作者会看、会更新。

## 🔄 版本与更新

每次更新改了什么，见仓库里的版本说明（CHANGELOG.md，给人看的版本历史）。新技能、新版本**先在贸知事社群里发**，社群成员优先更新、优先用上；想优先，扫文末二维码进社群。

## 🏗️ 建站先开通 AllinCMS

想先了解平台本身？看 [AllinCMS 平台介绍与文档地图](laicms-site-builder/references/laicms-platform-guide.md)：平台是什么、怎么收费、官方教程在哪，一篇看懂。

建外贸独立站用的是 AllinCMS。还没有账号的，先看 [联系说明](laicms-site-builder/contact-guide.md)，里面写了怎么联系官方开通；也可以先到 [AllinCMS 官网](https://www.allincms.com) 了解一下。账号开通后，回来让你的 AI 照着建站技能开工就行。

## 📧 来发信

想先了解平台本身？看 [来发信平台介绍与文档地图](laifaxin-leadgen/references/laifaxin-platform-guide.md)：平台是什么、点数怎么花、官方文档在哪，一篇看懂。

[来发信官网](https://laifa.xin)：上面「来发信 AI 获客」技能配套的平台。找客户、验证邮箱、发开发信、自动跟进，都在来发信里完成；技能是写给 AI 的说明书，让你的 AI 照着把这些活一步步干完。先在官网注册账号，再回来用技能开工。

## 💬 联系与社群

用着有问题，或者想和同行交流 AI 做外贸的经验，欢迎来找我们：

- 仓库 [Issues](https://github.com/tony-apan/maozhishi-skills/issues)：提问、提需求、报问题，作者会回、会更新
- 邮箱：**help@zhijixinxi.com**
- 微信：扫下面的码加好友，备注「技能仓」，拉你进贸知事社群——**新技能、新版本在群里优先发**

<img src="https://cos.files.maozhishi.com/data/web/web-files/wx/tony-apan.png" width="220" alt="微信二维码">
