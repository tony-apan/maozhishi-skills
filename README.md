<div align="center">

# 贸知事 AI 工作技能仓

**一个人，也能顶一个外贸团队。**<br>
开源免费的外贸 AI 技能集——把建独立站、找海外客户、写开发信、铺 B2B 平台背书写成纯 Markdown 说明书，交给 AI 照着跑。

[![技能仓 v2.0.14](https://img.shields.io/badge/%E6%8A%80%E8%83%BD%E4%BB%93-v2.0.14-1770cb?style=flat-square)](VERSION) [![建站技能 v3.3.8](https://img.shields.io/badge/%E5%BB%BA%E7%AB%99%E6%8A%80%E8%83%BD-v3.3.8-177a4c?style=flat-square)](laicms-site-builder/SKILL.md) [![来发信 v1.7.13](https://img.shields.io/badge/%E6%9D%A5%E5%8F%91%E4%BF%A1-v1.7.13-0ea5e9?style=flat-square)](laifaxin-leadgen/SKILL.md) [![B2B 背书 v1.3.5](https://img.shields.io/badge/B2B%20%E8%83%8C%E4%B9%A6-v1.3.5-64748b?style=flat-square)](b2b-platforms/SKILL.md)

[官网首页](https://skill.maozhishi.com/) · [📖 分步安装指南](https://skill.maozhishi.com/setup/index.html) · [🚀 新手入门](https://skill.maozhishi.com/start/index.html) · [🛡️ 被拦截排查](https://skill.maozhishi.com/help/safety-block/index.html) · [💬 在线反馈](https://skill.maozhishi.com/feedback/)

</div>

<a id="获取与安装方式"></a>
## ⚡ 快速安装

### 方式一 · 发给 AI 助手（新手推荐）

复制下面这句话，发给 [Muse](https://muse.ai) 或其他支持技能的 AI 助手：

```text
请联网看 GitHub 仓库 tony-apan/maozhishi-skills 最新版（别用旧记录），装齐贸知事全部 3 个技能并核对版本号，装完后按 start-card.md 引导我选择开工方向。
```

### 方式二 · 终端命令行直拉

```bash
npx skills add tony-apan/maozhishi-skills -g -y --all
```

- 只装单个技能：把 `--all` 换为 `--skill <标识>`（`laifaxin-leadgen` / `laicms-site-builder` / `b2b-platforms`）。
- 无 `npx` 但有 Git：`git clone --depth 1 https://github.com/tony-apan/maozhishi-skills.git`。

> 详细图文步骤见 [📖 分步安装指南](https://skill.maozhishi.com/setup/index.html)；装包遇到「安全检查没过」看 [🛡️ 被拦截排查](https://skill.maozhishi.com/help/safety-block/index.html)。

## 📦 仓库里有什么

| # | 模块 | 干什么用 | 上手入口 |
|---|---|---|---|
| 1 | [外贸独立站 · 自动更新 · SEO/GEO](laicms-site-builder/SKILL.md) | 建站、传产品、写文章、SEO/GEO 优化与日常巡检 | [新手教程](laicms-site-builder/references/beginner-guide.md) |
| 2 | [来发信 AI 获客 · 全自动开发客户](laifaxin-leadgen/SKILL.md) | 找买家、六看背调、写开发信、官方 Agent 通道直连发信与自动跟进 | [开机与授权指南](laifaxin-leadgen/references/onboarding.md) |
| 3 | [B2B 平台背书 · 免费平台铺档案](b2b-platforms/SKILL.md) | 54 家免费 B2B 平台统一档案注册与背书，资料只填真的 | [技能说明](b2b-platforms/SKILL.md) |
| 4 | [工作区模板](workspace-template/README.md) | 共用公司与产品资料目录架子（随仓更新） | [目录说明](workspace-template/README.md) |

- 测试中模块：社媒运营、海外广告投放（将随版本陆续开放）；完整文件清单见 [文件索引](file-index.md)，更新历史见 [版本说明](CHANGELOG.md)。

## 🧭 装好后 3 步跑起来

1. **按需准备平台账号**：获客发信用 [来发信](https://laifa.xin)（已有账号无需提前登录网页端，装完按引导直连授权）；建站用 [AllinCMS](https://www.allincms.com)（开通见 [联系说明](laicms-site-builder/contact-guide.md)，平台介绍见 [AllinCMS 指南](laicms-site-builder/references/laicms-platform-guide.md)）。
2. **选方向与工作模式**：装完后 AI 自动读取《开工卡》（`start-card.md`）并汇报简报，由你点选业务方向和模式（全自动 / 每步先问），不点头绝不外发。
3. **白天抓业务，晚上看日报**：建站更新、客户背调、开发信跟进与买家回信分拣全部沉淀在你本地工作区，数据全归你自己。

## 💬 联系与社群

- **在线问题反馈（首选）**：前往 [在线反馈页](https://skill.maozhishi.com/feedback/)（免登录、2 步提交，可留常用邮箱接收已受理/已确认/已解决自动邮件通知；AI 助手自发现协议见 `https://feedback.laifa.xin/llms.txt`）
- **GitHub Issues**：提问、提需求、报问题可直接在 [Issues](https://github.com/tony-apan/maozhishi-skills/issues) 提交
- **技术支持邮箱**：`help@zhijixinxi.com`
- **微信社群**：扫码加好友备注「技能仓」，拉你进贸知事交流群（新技能、新版本优先在群里同步）

<img src="https://cos.files.maozhishi.com/data/web/web-files/wx/tony-apan.png" width="200" alt="微信二维码">

## 🛡️ 安全与权限事实

<details>
<summary>展开查看完整 5 项安全与权限边界（纯文档无脚本 · OAuth 授权 · 随时可撤销卸载）</summary>

以下按「默认值、条件、实际边界与尚未验证项」陈述（完整口径见 `laifaxin-leadgen/SKILL.md`）：

- **代码与可执行文件边界**：本公开仓库（`tony-apan/maozhishi-skills`）中的三个技能包不含任何可执行脚本或二进制程序；文件类型为明文 Markdown 文档、YAML 元数据以及建站包 `laicms-site-builder/references/guide-images/` 内的 11 张静态配图（PNG）。来发信官方 Agent 客户端 `scripts/laifaxin.py` 独立托管于官方仓库 `tony-apan/laifaxin-agent`（仅使用 Python 标准库）。
- **网络通信目标与两域分工（默认端点与可配置条件）**：安装、版本核对与单文件校验登记访问 `github.com/tony-apan/maozhishi-skills`、`github.com/tony-apan/laifaxin-agent`、`skill.maozhishi.com` 与 `agent.laifa.xin`；经用户同意提交脱敏问题反馈时访问 `feedback.laifa.xin`；来发信两域分工明确、互不冲突——正常使用网页端统一走 `https://web.laifaxin.com`（含注册页 `https://web.laifaxin.com/regist`），授权与业务接口专用 `https://api.laifaxin.com`（授权页 `/authorize`、已授权应用管理页 `/account/authorized-apps`），文件上传走服务端返回的阿里云 OSS 上传目标。官方客户端允许配置其他 API 或网页来源（授权与管理 URL 随来源变化）；全部线上站点实时行为与自定义来源尚未逐一实测。
- **Device Flow 与凭据存储边界**：来发信官方通道采用 OAuth 2.0 Device Flow（RFC 8628）——客户端发起授权、用户本人在可信网页核码确认后客户端轮询领取独立可撤销 Bearer 凭据（打开网页不等于授权完成；不存用户密码；有效期按服务端返回校验为大于 0 且不超过 30 天，不保证固定 30 天）。默认保存于当前运行环境 `~/.config/laifaxin-skill/`（可用 `LAIFAXIN_CONFIG_DIR` 覆盖）；新建目录请求 `0700`、凭据以私有临时文件原子替换落盘（POSIX 目标 `0600`），但既有目录不会自动收紧权限且非 POSIX 平台存在差异。凭据不进工作区台账、对话记忆或任何备份仓库。
- **文件读写边界**：规则包侧读取当前宿主技能目录并按任务读写用户指定的工作区与台账文件；官方客户端侧另读写上述配置目录、读取随包接口契约及用户明确指定的输入/上传文件；不修改系统目录与其他无关程序。
- **撤销授权与卸载路径（分开表述）**：远端撤销可在来发信网页端「已授权应用」（默认 `https://api.laifaxin.com/account/authorized-apps`，随所配网页来源变化）执行；删除本机文件不等同于服务端撤销，也不能保证其他持有方的令牌失效。本机卸载需按实际安装布局分别删除规则包目录（含宿主目录/软链接）、独立客户端目录（若已装）及实际配置目录（默认 `~/.config/laifaxin-skill/` 或 `LAIFAXIN_CONFIG_DIR` 覆盖目录）。消费者真机冷装与端到端撤销尚未实测。

相关存档文档：[纯文本用户安装指南](https://skill.maozhishi.com/doc/skill-setup.md) · [面向 AI 的安装事实真源](https://skill.maozhishi.com/cli-setup.md)

</details>
