---
name: laifaxin_leadgen
version: 1.7.10
status: active
description: 用于协助外贸用户通过来发信完成目标买家推演找客、保存建档、AI 评分、写信、系统通道一对一精发与群发跟进及询盘监测回流；优先使用官方来发信 Agent 客户端通道，网页端用于授权及账号设置。
doc_id: laifaxin-skill
title: 来发信获客技能
updated: 2026-12-13
owner: 贸知事
---

# 来发信外贸获客技能

本技能通过工作流规则与单台账协助用户推进海外开发全流程；接口执行工具由官方独立仓库 `tony-apan/laifaxin-agent` 提供，与本技能各自独立安装与维护。

## 安全与权限边界

1. **包体构成**：本技能仅包含 Markdown 说明与 YAML 配置，无任何可执行脚本或二进制文件；客户端脚本 `scripts/laifaxin.py` 独立来自官方仓库 `tony-apan/laifaxin-agent`（仅用 Python 标准库）。
2. **域名分工**：正常使用网页端、注册新号与人工查账访问 `https://web.laifaxin.com`；OAuth 设备码授权与业务 API 请求使用 `https://api.laifaxin.com`（授权页 `/authorize`、已授权应用管理与撤销页 `/account/authorized-apps`）；技能安装与版本源来自 `https://github.com/tony-apan/maozhishi-skills` 与 `https://github.com/tony-apan/laifaxin-agent`；问题反馈在经用户同意后可使用 `https://skill.maozhishi.com/feedback/` 或接口 `https://feedback.laifa.xin`（协议说明见 `https://feedback.laifa.xin/llms.txt`）。
3. **凭据授权与存放**：采用 OAuth 2.0 Device Flow（RFC 8628）由用户本人在官方网页核码确认后生成可撤销 Bearer 凭据，不存储用户登录密码或浏览器 Cookie；凭据保存在当前执行环境 `~/.config/laifaxin-skill/`（或 `LAIFAXIN_CONFIG_DIR` 指定目录）。本地台账、记忆与备份中不写入密码、授权码或原始令牌。
4. **远端撤销**：用户可随时前往 `https://api.laifaxin.com/account/authorized-apps` 撤销授权；删除本地文件不等同于服务端撤销。

## 参考文档地图

开工前先读 `start-card.md`，动手执行对应阶段前阅读所需分册：

| 文档 | 覆盖范围 |
|---|---|
| [start-card.md](start-card.md) | 每次开工核对入口：工作流程文件、三读版本比对、授权三态与额度三查 |
| [references/onboarding.md](references/onboarding.md) | 装后三方向引导、模式选择、自动装 `laifaxin-agent`、云端直达授权域、4A 启动链、绑箱与安装问题分诊 |
| [references/leadgen.md](references/leadgen.md) | AI 推演前置、前十种子扩池、三圈层、70% 审计、A1–A5/B1–B8、六看背调、AI 评分、双轨写信、R1/R30 与查看额度闭环 |
| [references/sending.md](references/sending.md) | Agent 通道优先、系统通道千封地板与阶梯、市场时间窗、群发与精发排期、询盘切自有邮箱、R10/R27/R32/R33 安全闸 |
| [references/operations.md](references/operations.md) | 日常目标对账、6 段精发日报、P-012 汇报纪律、R31 对照结论、12 页签台账与系统标签、收信询盘处置链、F1/G1/D1/D2 |
| [references/api-guide.md](references/api-guide.md) | `laifaxin-agent v6.1.55` CLI 调用法、精确端点路由、主键防混用与报错翻译 |

## 核心作业规则

1. **先定性、读规则再执行**：根据用户请求确定目标阶段（装机/找客/写信/发送/收信/台账）并先读取相应参考分册；对重大外发、激活或付费变更，附带简要规则对照供用户确认。
2. **找客主线**：产品档案准备 → **AI 推演客群 → 挑选前 10 家中最准客户作种子集 → 通过 AI 数据库 `/refine/company-list` 种子相似扩池**（主量源，不混用单家接口 `/domain/similar-list`，不跳过推演直接原始库直拉）→ 跑干后关键词召回 → 背调判断与入库发送。
3. **开发双线与发信通道**：默认推荐**一对一线**（逐家深判、系统通道单发，适用运行日 **1,000 封地板起步**）；用户明确需求时采用**批量线**（70% 临界点抽样保存、群发计划 12 步×30 天）。**用系统通道单发无需技能侧额外调验证接口**（发送时由平台自动免费验证、无效地址自动不发）；仅自有邮箱路线需在发送前完成验证检查并遵守单箱默认 30/硬顶 50、全池 ≤100 限制（R27）。
4. **冷发边界**：陌生开发信默认不带我方公司名与官网链接（R30，落款按用户自定义昵称），仅在用户当批明确要求或已成立首个真人询盘后放宽；不发送未校对的机器翻译本地语种开发信（R20）。
5. **额度与目标对齐**：SVIP 免费查看额度（每日 500 / 每月 10,000）仅代表免费部分；存在适用发送目标的运行日，日报首行先汇报 `已发 / 目标 / 差额`，不拿过程储备池或查看额度耗尽代替发送成果。
6. **冲突裁决与依赖异常当下暂停（HR-10 / HR-11）**：摘要、索引或附注与对应参考分册正文不一致时，以参考分册正文为准；遇到必要依赖缺失、规则未定或状态无法核实时，受影响动作当即暂停并列明阻塞点与解除条件，未受影响动作照常继续，不以日报记录替代当下暂停。历史标题、旧锚点或平台参考资料仅作定位辅助，无法唯一对应现行条款时，相关写入或外发动作先暂停待核。
