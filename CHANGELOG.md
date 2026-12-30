---
doc_id: repo-changelog
title: 版本说明
description: 整仓与各模块的近期版本沿革（简版）；完整早期历史见 HISTORY.md。
status: active
updated: 2026-12-30
owner: 贸知事
---

# 版本说明

当前仓库版本：**2.0.14**（版本号按随版更新；版本判定与更新核对以公开仓 `release-manifest.json` 及各技能 `SKILL.md` 文件头 `version` 字段为准，本文件仅作人工阅读版本说明，不参与更新判定；各模块版本号见下表）

- **官方公开仓库（唯一对外发布与分发源）**：https://github.com/tony-apan/maozhishi-skills
- 贸知事技能仓的唯一对外官方发布与更新源为上述公开仓库（`tony-apan/maozhishi-skills`）。任何 skill 的安装与更新只认该公开仓库的正式发布版本与官方版本元数据，不从搜索结果、第三方文章或其他未登记地址拉取（配套的来发信官方 Agent 工具包独立托管于官方公开仓库 `https://github.com/tony-apan/laifaxin-agent`）。

## 当前发布

| Skill | 版本 | 状态 | 审查记录 |
| --- | --- | --- | --- |
| laicms-site-builder（LaiCMS 建站） | 3.3.8 | 已发布（2026-12-30） | v3.3.8：SKILL.md 顶层内联声明式首次启动分流与装后触发词，name 统一为 kebab-case（`laicms-site-builder`），历史沿革见 HISTORY.md |
| laifaxin-leadgen（来发信获客） | 1.7.13 | 已发布（2026-12-30） | v1.7.13：SKILL.md 顶层内联声明式首次启动分流与装后触发词，name 统一为 kebab-case（`laifaxin-leadgen`），历史沿革见 HISTORY.md |
| b2b-platforms（B2B 平台背书） | 1.3.5 | 已发布（2026-12-30） | v1.3.5：SKILL.md 顶层内联声明式首次启动分流与装后触发词，name 统一为 kebab-case（`b2b-platforms`），历史沿革见 HISTORY.md |

## 整仓 2.0.14 — 2026-12-30

- **三大技能装后启动稳定性与多宿主兼容加固（`laifaxin-leadgen 1.7.13` / `laicms-site-builder 3.3.8` / `b2b-platforms 1.3.5`）**：
  - **顶层声明式「首次启动分流」**：三份 `SKILL.md` 顶部统一内联三态分流规则（① 刚装完或尚无工作流程文件 → 三行简报＋3 选 1 方向，暂不索要产品资料；② 已选方向未定模式 → 四项影响＋模式 3 选 1；③ 方向与模式齐备 → 读 `start-card.md` 与 `references/` 开工），解决只加载 `SKILL.md` 时跳过装后引导直接要产品资料的问题，同时保持声明式零强指令词以兼容各类宿主安全审查。
  - **装后触发词补齐**：三份 `SKILL.md` 的 `description` 均补入「技能刚安装完成，或用户询问『接下来呢、怎么开始、先做什么』进行装后开工引导时同样适用」，避免装完追问时未触发技能加载。
  - **技能标识统一为 kebab-case**：三份 `SKILL.md` frontmatter 及 `skill.yaml` 的 `name` 从下划线（`laifaxin_leadgen` / `laicms_site_builder` / `b2b_platforms`）统一为标准短横线（`laifaxin-leadgen` / `laicms-site-builder` / `b2b-platforms`），与目录名、ZIP 包名及 Agent Skills 规范完全一致，避免严格 kebab-case 宿主导入报错或强行改名（`npx skills add ... --all` 不受影响；仅按需单装 `--skill` 参数改用短横线标识）。
  - **安装引导句衔接**：`README.md` 与展示站安装说明句末尾自然补入「装完后按 start-card.md 引导我选择开工方向」。

## 整仓 2.0.13 — 2026-12-28

- **来发信获客 `1.7.12` 完成 `/mails-v2/*` 全分册收口（线上 OAuth 放行 12 个跨模块核心只读接口实测全通）**：
  - `start-card.md` 开工三查优先走 `POST /mails-v2/accounts`（仅站点未开放 `/mails-v2/*` 返回 403/404 时回退 `/mails/accounts-list`，凭据失效或正式拒权不绕行）；
  - `sending.md` 与 `operations.md` 全面补齐优先 `/mails-v2/*`：真人回复停发与 R11/R21 退订硬停优先 `/mails-v2/send-job-cancel` + `/mails-v2/send-jobs`，R29 对账、首封核验、并发计数与 P-009 熔断补齐 `jobId` / `mailId` / `send-job-status` / `/mails-v2/list` / `/mails-v2/tracking`，P-040 跨接口统计接入 `/mails-v2/stats/omnichannel`；
  - `api-guide.md` 5.1 报错翻译表与 5.3 `KI-08` 补齐 `DOMESTIC_RECIPIENT_BLOCKED`、`SYSTEM_MAILBOX_ATTACHMENT_UNSUPPORTED` 与 `jobId` 对账。
- **三大技能回补 HR-03 对话选项 `👍` 推荐标记与推荐理由**：
  - `laifaxin-leadgen`（**1.7.12**）、`laicms-site-builder`（**3.3.7**）、`b2b-platforms`（**1.3.4**）统一补齐「双条件具备时首项标唯一 `👍` + 一句人话推荐理由（无 emoji 环境降级「推荐」）」口径，补回模式选择 `👍 全自动`、验证码登录 `👍 L3`、单装建站与 B2B 免费档/首批铺设推荐项，并在 `leadgen.md` 显式区分对话选项 `👍` 与外发开发信正文禁 emoji（R7）。

## 整仓 2.0.12 — 2026-12-27

- **来发信获客 `1.7.11` 同步对齐 `laifaxin-agent v6.1.56`（`d7b9feb0`）新邮件系统 `/mails-v2/*`**：
  - `api-guide.md`、`SKILL.md`、`sending.md` 与 `operations.md` 同步接入新邮件系统 `/mails-v2/*` 45 个接口（全量基准 417 → 462 接口）：优先使用 `/mails-v2/*` 进行单封/分别/定时发信（推荐 `sendSource: "ai_api"` 与 `clientRequestId`）、异步发信队列轮询（`send-job-status`）、全文检索（`page` 分页与 `cursor` 游标）、邮件详情（`markSeen: false` 防误标已读 / `bodyMode: "inline"`）、批量动作（`/mails-v2/action` 与 `/mails-v2/batch-job`）、新附件库及单封追踪/外贸统计；保留旧版 `/mails/*` 作 403/404 或系统邮箱附件兼容回退，并在 R29 禁自动重试清单补齐 `/mails-v2/*` 写接口与 `uncertain` 禁自动重试约束。
  - `onboarding.md` 同步更新官方单文件客户端基线至 `v6.1.56`（SHA-256 `91043ded5c7a8b364da985e10d1afd98b0a2c23a46fb4057e5d0a8799f6e5e59`，74,141 字节）；站点安装钉针更新至 `d7b9feb0`。`laicms-site-builder`（3.3.6）与 `b2b-platforms`（1.3.3）内容不变。

## 整仓 2.0.11 — 2026-12-13

- **三大技能统一接入自动化反馈闭环（`skill.maozhishi.com/feedback/` + `feedback.laifa.xin/llms.txt`）**：
  - `laifaxin-leadgen`（**1.7.10**）、`laicms-site-builder`（**3.3.6**）、`b2b-platforms`（**1.3.3**）全面接入在线自动化反馈门户与 AI 自发现直提协议：展示脱敏摘要并经用户确认后，支持生成一键预填 URL（`?msg=...&meta=...`）供用户复核并选填常用邮箱提交，或在联网且获同意的宿主按 `https://feedback.laifa.xin/llms.txt`（18-bit SHA-256 PoW + `POST /api/v1/feedback/agent`）直提；邮箱仅留存服务端用于受理/确认/修复发版 3 阶段自动邮件通知，不公开也不入 GitHub Issues；保留 `help@zhijixinxi.com`、GitHub Issues 与官方客服兜底。
  - `laifaxin-leadgen` **1.7.10** 同步对齐 `laifaxin-agent v6.1.55`（`b70cb0c4`），`cli-setup.md` / `skill-setup.md` 安装钉针更新至 `b70cb0c4` 并补充 `feedback.laifa.xin` 通信目标。

## 整仓 2.0.10 — 2026-12-12

- **LaiCMS 建站 `3.3.5`（真实后台 `U1–U5` / `C1·C4·C6·C9·C11`、4 个此前未测模块补测与 37 项 Blocks 目录核对）**：
  - 升级 `module-standards.md`、`site-build.md`、`article-writing.md`、`seo-geo-optimization.md`、`ai-api-and-language.md`、`allincms-docs-index.md` 6 份分册并清除正文 11 处「两说并列」口径：闭合 `U1`（`Social Floating Button` 清空 URL 保存重载仍回填默认号 `447762109411`，通过 `Visible=OFF` 隐藏或删除，关开关零 DOM）、`U2`（0 文章站 `ebnwzfdnxr` `Products` 页设计器预览 `iframe` 拖入 `Recommended Articles (Grid)` 实渲 `366px` 并露字面 `"No content is available yet."`，未发布、`Discard` 还原，0 产品发布态未单独实测）、`U3`（Inspector 改后不点 Save 直接切页无弹窗且静默丢弃草稿回退原值）、`U4`（文章编辑页仅标题/摘要 2 文本框，摘要硬截断 **200** 字符且无独立 SEO 框）、`U5`（`Media Display` 5 项枚举实渲切换 `object-contain`）。
  - 纠偏 `C1`（存量 1920×1280、桌面实渲 ~1214×672、`loading="lazy"`，未做清晰度 AB 对照）、`C4`（AI 配置在 Workspace 级 `/settings/ai`，含 4 控件与保存/测试连接）、`C6`（分类前端 URL 为 `/products?category=<slug>`，去空格与连字符）、`C9`（地图 URL 与 Lat/Lng 并存时以手动 `Lat/Lng` 为准）、`C11`（`/forms/<formId>/update` 后台重载持久化，主题改动后 `Save + Publish` 立即带 `?cb=` 读 HTML 仍见旧快照、未做发布后二次 POST 复测）；补齐 `Header (Card)`、`Image Gallery`、`Video Section`、`Logo Cloud` 4 模块实测 Schema 并连同此前已盘点 33 种核对 Blocks 10 类 **37** 模块目录清单。
- **来发信获客 `1.7.9` 对齐 `laifaxin-agent v6.1.54`（`5aa6041d`）**：
  - 随 `laifaxin-agent v6.1.54` 同步发布 #10 / `P-048` 完整收口：`workflows.md` 与 `api-guide.md` 补齐 422 缺参中文化注记（`"是必须的"` / `"is required"`）、`/tasks/mass/drop` 入表齐平、`/clues/domain-email-list` 传域名串与 `BaseParams.selectSort:{}` 约束；站点安装钉针更新至 `5aa6041d`。

## 整仓 2.0.9 — 2026-12-11

- **Muse 全量接口复测 4 项契约边界收口**：
  - `laifaxin-leadgen` **1.7.8** 对齐 `laifaxin-agent v6.1.53`：
    - `/profile/inference-product-save`：补齐 `product_en` 非空必填契约（5 键完整示例：`product_id` / `product_zh` / `product_en` / `product_desc_zh` / `product_exclusions`），`laifaxin.py` 客户端 `validate_sensitive_body()` 同步硬拦缺失或空 `product_en`（`test-guardrails.py` 12/12 通过）。
    - `/clues/rating-result-list`：明确仅 **`taskId`** 必填，`filter.scoreLevels` 为可选过滤条件。
    - `/mails/mails-address-black`：明确仅对含真实 `From`/`Return-Path` 的 `INBOX` 收件生效（`OUTBOX` 自发信无该发件字段时写 0 行）。
    - `/clues/rating-task-abort`：依据实测（`paused` 任务先调 `abort` 再 `rating-task-delete` 方可删除）与源码契约补入冻结台账（`98/156`）；站内 `cli-setup.md` / `skill-setup.md` 客户端钉针更新至 `056e2d93`。

## 整仓 2.0.8 — 2026-12-11

- **历史基线对照 7 项阻断＋3 项提醒收口**：
  - `laifaxin-leadgen` **1.7.7**：`sending.md` 将真人回复/询盘与退订/拒收拆流，明令真人正常回复不入永久禁发名单 `⑪`、不调平台拉黑接口；`operations.md` 恢复首条建联草稿单列确认、送达或回话方打 `阶段-已建联`（7 天无果记「建联未确认」），修正 `状态-离职` 仅标本人并补全 `postmaster` 退信逐人/硬软退归属，并在 §2.3 恢复原授权有效与发送生效端失权隔离必过前提。
  - `laicms-site-builder` **3.3.4**：`daily-ops.md` 补全同版受管文件清单全核、半成品禁仅凭版本号放行，以及凭据/对外发送/删除/发布/渠道读取五类敏感变更在模式二「预授权自动」下仍先报摘要获批再换版。
  - `b2b-platforms` **1.3.2**：统一「默认只用免费档」口径（冷静期满用户明确决定除外）并同步单技能引用提示。
  - `shared/` 共用规范：`backup-continuity-spec.md` 与 `onboarding.md` 恢复外部备份每档明示选择（禁静默默认与自动降档）及写入回读完成判据；`rename-cleanup-contract.md` 恢复路径中间组件符号链接拦截、先全判后删与删前二次复核；三技能引用处均补齐单装缺失 `shared/` 时的公开仓核对/停步说明。

## 整仓 2.0.7 — 2026-12-11

- **B2B 平台背书 `1.3.1`**：恢复 48 小时最低冷静期与不在询盘/催单当口代做付费决定规则，明确用户催促时仍先交代防骗提醒与四项验真结论再起草回复，恢复 `b2b/` 备份档位例外、来发信就绪自动补发平台反馈与公司档案漂移当场纠偏规则。
- **来发信获客 `1.7.6`**：在保留 `S1-1b` 首轮取样通道的前提下，恢复正式进入种子扩池与筛选前的每轮四问自查（`Q1`–`Q4` 状态答与事实更新，重申 `INFERENCE-SKIP` 不可替代 `INFERENCE`＋`TOP10`）。
- **LaiCMS 建站 `3.3.3` & 公开分发归一**：明确批内换部署或过期约 25 分钟即时重抓、修正节号引用并要求隐藏单品「相关产品」模块后同步发布验前台；公开 `.well-known` 安装包统一切为由归一化公开快照直接打包（解包与公开仓逐字节一致）。

## 整仓 2.0.6 — 2026-12-11

- LaiCMS 建站 `3.3.2`：完整回补建站写文章与全流程实用规则——新增 `references/article-writing.md`（选题四类证据、痛点六格、交易词隔离、10 项元数据、篇幅地板、H2 意图映射与加粗 6 角色、四维质检+两轮自审 6 步与定稿锁定、配图做图、五阶段内链/CTA 与 Validate 两轮收资、接口上传 6 条边界），补强 `site-build.md`（首页 11 模块顺位、B2B 合格站清单与 FAQ 五题、平台 18 条实测避坑〔含 Slug 自动去连字符〕、6 套记录模板），修复 `domain-analytics.md` AI 问答「且」归因与 5 步登录卡，并同步完善 `daily-ops.md`、`onboarding-flow.md` 与 `style-profiles.md`。来发信 `1.7.5`、B2B 背书 `1.3.0` 内容不变。

## 整仓 2.0.5 — 2026-12-11

- 来发信获客 `1.7.5`：对齐 `laifaxin-agent v6.1.52`（单文件客户端新增 `/contacts/black/domain-save` 缺失 `_id` 硬拦与 `/mails/mails-address-black` `MailScope` 硬拦，离线单测 12/12 通过）；实测确认 `/clues/rating-task-stop` 置状态 `"paused"`（删除须先 `abort`）；明确写明 `mails-address-black` 写入 `customerBlackDomain` 后须经 `/contacts/black/domains-list` 传 `keyword` 精确反查，以及推演客群不可单删（测试须建独立推演产品并在测后 `inference-product-delete` 清理）。建站 `3.3.1`、B2B 背书 `1.3.0` 内容不变。

## 整仓 2.0.4 — 2026-12-11

- 来发信获客 `1.7.4`：热修 `/domain/base-info` 请求参数键为 `"domain"`（同时接受域名与公司 `id`，误传 `"id"` 报 422 `"domain" is required`），同步修正 `api-guide.md` 与 `leadgen.md`（与 `laifaxin-agent v6.1.51` 全链复测确认客群列表、CN 排除、查看额度 7 项对照与样信全通）。建站 `3.3.1`、B2B 背书 `1.3.0` 内容不变。

## 整仓 2.0.3 — 2026-12-11

- 来发信获客 `1.7.3`：完成 155 项审计范围端点台账中 **96 项实测锁定**（P0/P1 待验项已全清零）与 `/benefits/refine-data` 查看额度规则（按当日去重后独立查询页次 `+1`，同条件同页重复/同域名复查/`similar-list`/422 为 `+0`），同步 `laifaxin-agent v6.1.51` 护栏（`gzip`＋流式上限解压＋`chunked`/`Content-Length` `incomplete_read` 校验、`filters[].field` 无条件硬拦、必填与 `_id` 校验、`status` 返回 `expires_at`）；修正 `mails-list` `filter.parent: ""`、`company-rating` `returnCount` 净消耗口径、`account/current` 与 `give-status` 双余额拆分、新号 `/mailbox/sender-list`、6 态 `verify_status`、`S1-1b` 首轮选种子与云端容器 VM 授权入口，并补齐统计边界与 KI-10 兜底。建站 `3.3.1`、B2B 背书 `1.3.0` 内容不变。

## 整仓 2.0.2 — 2026-12-11

- 来发信获客 `1.7.2`：重构 `api-guide.md` 与分册路由，明确以 `laifaxin-agent v6.1.50` 为平台 API 唯一真源、三技能仓专注外贸业务路由与高危防呆（0 通配符、CLI 调用模板、主键与双轨字段隔离、`verify_status="unkown"`、`/mails/mail-open` 标已读风险、`ai_hint` 与报错翻译表）。建站 `3.3.1`、B2B 背书 `1.3.0` 内容不变。

## 整仓 2.0.1 — 2026-12-10

- 来发信 `v1.7.1`、建站 `v3.3.1` 与共用备份说明补齐修订：恢复 `R19` 渠道冲突正文、`R29` 保守无自动重提硬锁（消除后继行隐含再发口径并补 `api-guide` 禁重试清单）、`HR-03/10/11` 呈现与当下暂停护栏、`B1/B3/B6/B7/F1/G1/H2/H3` 业务闭环（撞重回查、不覆盖手工字段、禁先建后停、历史信同意与脱敏、排除项双落 `product_exclusions`）、会员/每月权益（单独授权每周检查）/凭据实际有效期到期规则、每日收尾 10 项巡检，在 `onboarding`/`leadgen`/`sending` 恢复 3 张精简 Mermaid 骨架图，在 `shared/backup-continuity-spec.md` 补齐写前验权与跨机换账号四步恢复检查点，清理来发信与建站开工卡残留「双源摘要」旧口径；并勘误上版整仓发布摘要：`check_ai_facing_docs.py` 门禁脚本位于维护母仓管线、公开技能包零脚本，旧分节锚点与三册冗余大文档属有意退役。B2B `v1.3.0` 内容不变。

## 整仓 2.0.0 — 2026-12-10

- 全域瘦身与去指令化重构（来发信 `v1.7.0`、建站 `v3.3.0`、B2B 背书 `v1.3.0`、共享备份与清理说明 `v2.0`）：移除三包冗余随附的 41.7KB 备份规范、清除宿主记忆干预词及重复执行摘录，以客观事实架构重构说明书（`laifaxin-leadgen` 26 文件→8 文件、体量缩减 92%+；`laicms-site-builder/SKILL.md` 955 行→38 行并分拆三份专项参考），保留装后三方向引导与核心业务主线（遗漏细节于 `v2.0.1` 补齐），并在维护母仓管线新增 `check_ai_facing_docs.py` 门禁（公开技能包零脚本）。

## 整仓 1.6.21 — 2026-12-10

- 来发信 v1.6.19：彻底删除已有账号先登 `web.laifaxin.com`、优先云端浏览器直达 API 授权域（实证 L3 验证码冷登录自动回跳授权确认页，L1/L2 保留丢失恢复兜底）、已装齐官方 Agent 包 1 行就绪不兜圈、授权后同轮闭环 `AC-02` 主动收集产品与目标市场资料、异常澄清预算与救援页按拦截原文严格分诊同步，并更新引用 `laifaxin-agent v6.1.49` 官方客户端登记与护栏口径。建站 v3.2.59、B2B v1.2.5 内容不变。

## 整仓 1.6.20 — 2026-12-08

- 来发信 v1.6.18：两域分工写死（正常网页统一走 web.laifaxin.com、授权与接口专用 api.laifaxin.com，历史 app 域名不再另列独立入口）、登录方式先选再开浏览器＋验证状态机（四态＋三步串行重发）与登录后授权页丢失恢复、首次发信完整闭环三步、开局一次全装三技能并装好直引选方向、安全拦截新老号分流救援（新号清记忆四边界＋本人重置、老号禁删业务数据）；旧 zip 发现索引随本版物理退役下线。
- 建站 v3.2.59：开工卡与装后向导同步开局全装三技能、三方向补齐与推荐项，版本标识最后对齐。B2B v1.2.5：开工卡首行承接装好直引与三方向选项。

## 整仓 1.6.19 — 2026-12-07

- 来发信 v1.6.17：装后授权流程优化与开工卡瘦身落地（唯一首屏、先选业务线再短述四项影响后选模式、无本地工具包时的云端设备码授权路径、安装受阻后的独立轻客户端降级边界、工作流程写入／续跑／日报三端分线三态与双线隔离修复）；优化公开仓库说明与安装指引（独立官方仓直拉命令、统一发布与更新源口径）；对齐 laifaxin-agent v6.1.48 接口参数摘录（add 类接口多数不回 id、mass/add 定时安全约束、定时发送统一走 sendmail-add）与反馈三级互斥链。
- 建站 v3.2.58：复核 AllinCMS 活文档并同步教程索引（新增《注册账号》共 41 页、《建站流程》AI 14 节操作说明）、补充 Theme 面板预设配色口径并同步更新模块标准库说明。B2B v1.2.4 内容不变。

## 整仓 1.6.18 — 2026-12-05

- 来发信 v1.6.16：落地找客主线纠偏、接口参数摘录与发送主线防架空。建站 v3.2.57、B2B v1.2.4 内容不变。

## 整仓 1.6.17 — 2026-12-04

- 来发信 v1.6.15：落地执行保障与守护链、瞬时故障分级重试、存量环境修复与选项呈现通则、装后交接、授权码消耗纪律、接口失败恢复四步与搜索结果较少放宽规则。建站 v3.2.57 仅同步共用模块副本，B2B v1.2.4 内容不变。


