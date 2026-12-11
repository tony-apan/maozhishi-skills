---
name: laicms_site_builder
version: 3.3.3
status: active
description: 用于协助外贸企业或个人使用 LaiCMS（AllinCMS）搭建和维护独立站、上架产品、撰写 SEO/GEO 文章、美化页面、绑定域名、接入 GA4/GSC 数据及每日运营更新。
doc_id: laicms-skill
title: LaiCMS 建站技能
updated: 2026-12-11
owner: 贸知事
---

# LaiCMS 独立站建站技能

本技能用于陪伴中国外贸用户（工厂、贸易商、工贸一体、外贸服务商及 SOHO）完成 LaiCMS（AllinCMS）独立站搭建与长期运维。

## 开工入口与资料索引

- **开工卡**：`start-card.md` 为每次开工入口（先核对工作流程文件、按需更新版本、汇报当前状态）。
- **装后引导与三方向选择**：首次使用或重新确认工作范围见 `references/onboarding-flow.md`，新手图解见 `references/beginner-guide.md`。
- **建站施工与页面验收**：12 步建站全流程、产品规格、B2B 合格站与 11 模块结构、平台 18 条实测避坑及 6 套记录模板见 `references/site-build.md`。
- **文章写作与质量审计**：痛点六格与 10 项元数据、篇幅地板、五段结构、五阶段 CTA/内链、配图做图、四维质检与两轮自审及接口上传边界见 `references/article-writing.md`。
- **域名绑定与数据接入**：全服务商 DNS 解析规则、GA4 衡量 ID、GSC 验证及每日指标统计见 `references/domain-analytics.md`。
- **日常运营与迁移维护**：工作区 7 层结构、每日文章爬坡、社媒分发、日报与异常报警、换号迁移及版本检查见 `references/daily-ops.md`。
- **专项标准参考**：
  - 主题模块字段与实测边界：`references/module-standards.md`
  - 风格双轨（默认 `track: b2b` / 按需 `track: c2c`）：`references/style-profiles.md`
  - 美观六维评审细则：`references/beauty-review.md`
  - SEO / GEO 实操标准：`references/seo-geo-optimization.md`
  - 社媒分享包模板：`references/social-sharing.md`
  - 站点 AI API 配置与语言策略：`references/ai-api-and-language.md`
  - 官方文档索引与平台速查：`references/allincms-docs-index.md`、`references/laicms-platform-guide.md`、`contact-guide.md`

## 核心工作原则

1. **受众适配与双执行路线**：面向各类外贸从业者；服务商若无实物产品，可用服务项目与真实案例作为「产品」。环境支持浏览器接口回放时优先走接口路线（`website-content-ops`），否则登录 [LaiCMS 后台](https://workspace.laicms.com) 在网页端操作。
2. **分步沟通与凭据安全**：每次仅请用户做一个明确动作（外部操作列明网址与步骤）；账号密码类后台（如 LaiCMS、模型 API Key）通过密码库/凭据卡录入，OAuth 平台（GitHub、Google、Gmail、Outlook）由用户本人在授权页确认，WhatsApp 由用户手机扫码，聊天不传输明文密码。无 LaiCMS 账号时按 `contact-guide.md` 引导联系官方开通。
3. **默认 B 端轨（不预设商城功能）**：默认按外贸 B 端批发轨建站（开头说明定位即可），仅当用户主动说明面向个人消费者时按 `references/style-profiles.md` 切换 `track: c2c`。平台详情页无购物车与在线支付，转化入口统一走页眉报价按钮、询盘弹窗与联系模块。
4. **事实真源与双小样验收**：全部页面、参数与文章仅采用产品事实底稿中已确认的信息，缺项列入待确认清单；先制作 1 个产品与 1 篇文章双小样，经用户确认后再批量铺设并做全站收口检查。
5. **交接文件与权限边界**：工作状态与每日额度留存在本地工作区（`allincms/` 分区）及工作流程文件中；重大变更（首次正式发布、付费、变更计划、启用每日定时任务、增删敏感权限）先由用户确认后再执行。
