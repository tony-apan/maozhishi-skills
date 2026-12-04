---
name: laifaxin_leadgen
version: 1.6.14
status: active
version_status: 正式版
description: 什么时候用我——用户要做外贸获客时用我：找客户、存联系人、AI 评分、系统通道精发与来发信优质通道群发跟进，全程一张台账，严守发送安全闸；平台操作首选来发信官方 Agent 接口通道、网页操作兜底。
doc_id: laifaxin-skill
title: 来发信获客技能
updated: 2026-12-03
owner: 贸知事
---

# 来发信获客技能 · 地图层（SKILL.md）

> 本文件为地图层（硬顶 ≤30,000 字符），结构分区显名：**首屏入口与总逻辑图** → **硬规矩区（规范正文，唯一真源）** → **分线入口表与 §1.7 精炼入口** → **规则索引** → **摘要区（非准据）**。
> **阅读规程**：先按图定位、再按指针读细则；**图是导航、条文是准据**。旧章节号（`§x.x`）、旧规则号、旧文件名（如 `开工卡.md`）统一按当版兼容分片 `references/section-resolution/current.md` 解析。

---

## <a id="MAP-ENTRY"></a>一、首屏文字入口与开工主链

- **找客主线（一行版，先看这一行）**：推演客群 → 关键词查第一页 → 前十中挑最精准的一个作种子 → 以种子扩池出量 → 抽样审计（批量线）／逐家深判（一对一线）→ 保存发送。**量主要来自种子扩池，不来自换词反复搜。**细则只认 `references/leadgen.md#LG-PIPELINE`，本行与细则不一致时以细则为准。
- **做什么**：给用 Muse 的外贸从业者的获客 Skill。装上后自动找客户、写开发信、按计划跟进、盯询盘；用户只在关键点点头、只在询盘时出手。
- **两包关系**：本获客技能包（`laifaxin-leadgen`）仅含规则与说明文档，授权工具 `laifaxin.py` 由官方 Agent 技能包（`tony-apan/laifaxin-agent`）独立提供，安装命令、齐备判据与完整说明见 `references/onboarding-wizard.md#OB-STEPS-1-3`。
- **每次开工第一步**：先读同目录 `start-card.md`（原 `开工卡.md`）走完开工自检、旧引用解析前置、授权三态检报与开工三查，再按下方总逻辑图与分线入口表进入对应分线文件。当 `start-card.md#SC-VERSION` 检测到无已读基线记录或本地实装版 ≠ 已读基线版本（含回滚）时，按 `references/post-install-checklist.md` 补齐核心层与已启用功能层阅读记录并写回基线。

> **开工主链**
> - **额度口径**：SVIP 身份的免费查看额度（免费每日 500 次、免费每月 10,000 次）只是免费部分，不是找客或发送上限；**免费身份不套该数字，按实时回读与 `references/account.md#ACC-QUOTA-LOOP` 的身份分支判定，且无扣点续看**（用完须升级 SVIP 或等每日重置）；**SVIP 且已开启「本月自动扣点」且点数＞0 时**按 1 点/次自动扣点续看、不中断找客、不缩减原定全天目标（全表唯一真源见 `references/account.md#ACC-QUOTA-LOOP`）。
> - **禁令一**：禁止以免费剩余查看量推算全天找客或发送上限。
> - **禁令二**：禁止自创轮次配给（找客按池推进、不按轮配给额度）。
> - **开工三查**：① 账号类型（核对当前身份为免费还是 SVIP，是否已切到个人 SVIP 账号，企业标准版无 SVIP 查看额度与开关）；② 续看授权（核对工作流程文件可自动执行清单是否覆盖「查看额度自动扣点」）；③ 自动扣点开关回读（SVIP 身份下核对「本月自动扣点」开关实态已开启）。

---

## <a id="MAP-FLOW"></a>二、总逻辑图（导航，节点带细则指针）

> **先按图定位、再按指针读细则；图是导航、条文是准据。**

```mermaid
flowchart TD
    S0["开工入口<br/>start-card.md"] --> S1{"是否续跑旧流程／含旧引用?"}
    S1 -->|是| SR["先过兼容分片解析<br/>references/section-resolution/current.md#SR-PRECHECK"]
    S1 -->|否| S2{"任务定性<br/>SKILL.md#HR-01"}
    SR --> S2

    S2 -->|装包／更新／被拦| IU["安装更新线<br/>references/installation-update.md#IU-TRIGGER-TRIAGE"]
    S2 -->|首装／两包关系／采纳／开工链| OBW["装机向导与开工链线<br/>references/onboarding-wizard.md#OB-STEPS-1-3"]
    S2 -->|授权修复／通道／能力降级| OBA["授权、通道与能力线<br/>references/onboarding-auth-channel.md#OB-AUTH"]
    S2 -->|会员／权益／查看额度| ACC["账号权益线<br/>references/account.md#ACC-QUOTA-LOOP"]
    S2 -->|找客／背调／评分| LG["找客线<br/>references/leadgen.md#LG-PIPELINE"]
    S2 -->|写信／自检| CT["写信线<br/>references/content.md#CT-DUAL-TRACK"]
    S2 -->|发信／排期／调度／熔断| SD["发送线<br/>references/sending.md#SD-CHANNEL-GUARD"]
    S2 -->|每日任务／日报／询盘／复盘| OP["运转线<br/>references/operations.md#OP-DAILY"]
    S2 -->|台账／单写者／崩溃恢复／备份| DL["台账线<br/>references/data-ledger.md#DL-SHEETS"]
    S2 -->|激活闸／合规／异常升级／冲突| GOV["治理线<br/>references/governance.md#GOV-CONFLICT-M6"]

    OBW --> OBA
    OBA --> ACC
    ACC --> LG
    LG --> CT
    CT --> SD
    SD --> OP
    OP --> DL
    OP --> GOV
    IU -.被拦三路摘录.-> OBA
    ACC -.额度闭环表摘录.-> LG
    ACC -.额度闭环表摘录.-> OP
```

**流程图规范（五条，写死）**：① 图置于对应真源节首，`SKILL.md#MAP-FLOW` 只作总导航、不复制分线图；② 节点挂全路径主题 ID，节点顺序与正文一致，正文改序图同步改；③ 状态流转用 `stateDiagram-v2`、分支流程用 `flowchart`，按内容选型不混用；④ 单图节点守粒度上限，超限拆子图并互引；⑤ 图是导航、条文是准据，图后留边界句，图文不一致以正文为准并当轮修图。

---

## <a id="HR-ZONE"></a>三、硬规矩区（规范正文 · 唯一真源）

> 本区为全局硬规矩的**规范正文（唯一真源）**，每条带稳定 ID（`HR-01` 至 `HR-14`）。各分线决策点内联的执行摘录须与对应规范正文逐字一致；摘要区与参考材料不得覆盖本区。

### <a id="HR-01"></a>HR-01 入口闸与任务定性前置（硬约束）

> 步骤级必读全集查 `references/topic-registry.md` 下篇 12 步映射表（单点维护）；本节只定触发与回报口径，不另列步骤级清单。
开工先定性本次任务属于哪条流程——首次装机／更新技能／账号与额度／日常找客与保存／写信／发送与调度／收信与询盘处置／台账与备份／排障。**开工只读校验与动手执行分界**：经 `start-card.md` 执行的版本对账、工作流程文件核对、授权三态查报与开工三查均属开工只读校验；任何会产生写操作、外发、更新换装或状态变更的「动手执行」节点，均须先按分线入口表读完其依赖分线文件与配套参考文档再执行（**未按分线入口表读完对应分线文件与配套参考文档，不许动手执行任何操作**）。每次接单动手前，必须在第一条执行输出中如实回报两项内容，缺任一项不开工：① **任务定性**（对应的分线类型及操作性质：只读查询／单次写操作／批量外发／授权与配置等）；② **已读文件与主题 ID**（已通读完毕的 `SKILL.md` 硬规矩、分线文件具体主题 ID 及配套参考文件）。任务中途跨类（如由调研查询转入批量发送），须先补读新增对应分线并补充回报上述两项后再动手，不得沿用旧定性直接执行。

### <a id="HR-02"></a>HR-02 包完整性自检与版本核对
① 开工先核对包内文件是否齐全，并按文件类别逐类核对版本：(a) 主包正文与现行参考文件（`SKILL.md`、`start-card.md` 及除下方豁免项外的 `references/` 现行文件）的文件头版本标识须同为当前发布版；(b) 宿主清单 `skill.yaml` 按其 `version` 字段校验，须与当前发布版一致；(c) 两份共享合同文件 `references/rename-cleanup-contract.md` 与 `references/backup-continuity-spec.md` 按其各自文件头 `module_version` 字段核对，不随技能版本号逐版改写；(d) 历史只读归档分片 `references/section-resolution/archive-*.md` 显名豁免，按其文件名所载版本核对，不随新版升号。缺文件或任一类别版本对不上的，停下并按 `references/installation-update.md#IU-UPDATE-4STEP` 走官方命令路单一路径修复或更新，不许带着残缺或混版的包继续执行。② 执行中每次读 `references/` 文件前，先按上述类别规则比对该文件版本标识（现行文件须与本文件 `version` 一致，共享合同与历史归档按各自豁免口径核对）；不一致即停下、向用户报告、按新版重开任务，不许先读新版内容再停。③ 升级换版时，按公开仓 `release-manifest.json` 登记与《改名清理解析契约》清理旧名文件，清单以外的用户文件只报告、不删除。
**名称映射**：`laifaxin_leadgen` 为宿主清单 ID、`laifaxin-leadgen` 为包目录名，版本校验两者同源。

### <a id="HR-03"></a>HR-03 选项呈现通则（含拍板触发面硬句）
凡给用户点选的选项组，**必有且只有一个 👍 推荐项，并带一行理由**——确认类、同意类点选不例外（装后确认、授权终审点选、登录备选、更新批准、定每日目标、**查看额度自动扣点开通确认**及一切流程要求用户拍板的点位全部适用）。**触发面硬句**：凡流程要求用户拍板的点位，必须先给建议并以点选组呈现（唯一 👍 推荐＋一行理由），**不许开放式提问、不许默默跳过**。👍 只是推荐、不是预选，用户不点不动，沉默不算同意。推荐不替代核对与确认：涉及授权、权限与对外发送的，仍按各自条文完成核对、取得有效点选后才成立。某条路径当前不可用而不展示的，不算一组点选；展示出来的组内必有且只有一个推荐项。展示任何选项组前须自检三项（唯一 👍、一行理由、无预选），缺项先补齐再展示。

### <a id="HR-04"></a>HR-04 额度四分类统一、两条禁令与五分支口径
全包谈及额度或量级限制时，必须按**四分类**显名区分：**① 免费查看量**（其中免费每日 500 次／免费每月 10,000 次仅属 SVIP 身份，且只是免费部分、不是找客或发送上限；免费身份不套该数字，按实时回读与 `references/account.md#ACC-QUOTA-LOOP` 身份分支判定）、**② 已批付费预算**（用户已确认的预授权额度或续看授权）、**③ 点数余额**（当前可用点数读回值）、**④ 发送通道硬限**（平台发送通道真实返回限制，或自有邮箱 R27 硬顶）。禁止在无分类限定词的情况下使用「额度内」「按现有额度」「缩量」等笼统表述。**两条禁令**：① 禁止以免费剩余查看量推算全天找客或发送上限；② 禁止自创轮次配给（找客按池推进、不按轮配给额度）。**五分支一致口径**：免费身份无扣点续看（免费额度用完须升级 SVIP 或等每日重置）；「免费查看额度用完按 1 点/次自动扣点续看、不缩减原定全天目标」仅对 **SVIP 且已开启自动扣点且点数＞0** 成立。完整状态闭环表与现查规则见 `references/account.md#ACC-QUOTA-LOOP`（规范 ID：`QUOTA-CLOSED-LOOP`）。**用户面收尾要求（对齐 GS-4 与 GS-2）**：面向用户汇报或提示任一额度受限时，须按 GS-4 分项加粗对应分类名与读回数值，并按 `references/account.md#ACC-QUOTA-LOOP` 对应分支给出下一步动作或 `SKILL.md#HR-03` 点选组收尾，严禁只报分类数字即停。

### <a id="HR-05"></a>HR-05 通道分工与降级禁令
**网页只办授权，执行全程走官方 Agent 接口（唯一例外＝接口不可用时的降级应急，范围限于应急小量）**。授权、绑自有邮箱填授权码及账号级操作走网页；授权办好之后，找客、保存、发信、跟进一律走官方 Agent 接口（`references/agent-channel.md`）。① 开工先查授权状态，未授权或接口不通时不许拿网页模拟硬跑批量；② 处于网页降级路径时，当轮必须在日报与小结显名降级与根因并即时提醒；③ **批量发送与批量保存严禁在降级路径执行**；④ **禁止虚构产能上限**（不许声称「量大质量会下降」「超过 X 封平台不让发」「只能串行跑浏览器所以每天只能发 X 封」），产能只认三本账：点数余额、用户设定的每日发送量、平台接口真实返回。细则见 `references/sending.md#SD-CHANNEL-GUARD`。

### <a id="HR-06"></a>HR-06 凭据红线与授权安全底线（R23）
① 任何密码、邮箱授权码、API 令牌、连接凭据与会话 Cookie **永不进聊天、不进台账、不进记忆、不进备份、不进反馈邮件**；AI 不模拟网页登录用户邮箱、不抓取会话令牌、不读取/保存/经手官方 Agent 通道最终连接凭据（凭据由官方工具存用户本机）。② **四场景验证码严禁混用**：注册开户短信验证码、用户主动选「验证码登录」且本轮当场触发的 6 位码可由用户报码 AI 代填（用完即弃、不留存）；通知邮箱绑定走 C3 读码形态；**授权或登录过程中弹出的滑块、图形验证、非本轮主动触发的短信验证码、异地提示与二次验证一律为安全验证，立即停手转用户本人处理**。③ 授权终审点选、代点强制核验门与收尾读回绑定本轮请求详见 `references/onboarding-auth-channel.md#OB-AUTH`。

### <a id="HR-07"></a>HR-07 发送安全硬闸（不可灵活变通）

- **重点：用系统通道发送无需验证**——平台在发送时自动免费验证，无效自动不发；技能侧不单独调验证接口、不等验证结果、不以未验证拦发（仅自有邮箱路线保留发送前验证闸）。**原因**：验证是发送动作自带的而非省略，验出无效即自动挡下、发不出去也不会产生退信，发前单独再验纯属重复——多耗验证额度、多等一轮，验证服务卡住时还会反过来把整批发送冻住（发后回读即可逐个记账、日报显名；就被判无效地址的挡发与留痕而言，与发前先验一遍效果相同；详见 `references/leadgen.md#LG-VERIFY-GATE`）。

标「灵活规则」的条款只许在信息落盘与查找路径上灵活变通；**发送闸门类硬规矩一律按原文执行、永不灵活放宽**：R1（不统一附加 footer）、R8（70% 审计质量闸，只管本流样本、不是数量目标）、R10（分阶段熔断）、R11（回复/退订/拒收两路硬停）、R13（发送前四查＋验证状态查〔仅自有邮箱路线；系统通道不含此查〕＋禁按联系人更新时间筛选）、R18（原生五状态验证与 30 天复验，仅自有邮箱路线甲/乙/丙①/丁及拟走自有邮箱发送的导入名单适用；系统通道单发与群发均由平台发送时先验）、R19（渠道冲突未核清不发，用户确认指风险已核清后的确认）、R21（全局禁发名单 ⑪ 首查永久生效）、R27（自有邮箱单箱默认 30/硬顶 50/全池 ≤100，严禁套用到系统通道）、R30（冷发默认不带我方公司名与官网）、R31（四类确认必附对照结论，未声明偏离不免责）、R32（收件域名灰名单停发）、R33（发件域名被拦截延后 24 小时重试一次不停批）、发送前验证闸（系统通道单发免技能侧验证、平台发送时先验、无效自动不发、发后回读记账日报显名；仅自有邮箱路线甲/乙/丙①/丁保留技能侧验证闸：valid 与全域可发、unknown 可发、结果未出按 unknown 对待、仅 invalid 不发；群发由平台侧验）。**单发退信脱敏硬规则**：退信原文（`message`）只留后台台账与内部排障；面向用户的汇报与日报严禁出现发信 IP、发信域名、黑/灰名单机构名称；统一用中性表述——一般发送未成功报「发送未成功，建议优化邮件内容，6 小时后或次日重试」，平台拦截类答复「有风险、24 小时后再试」。

### <a id="HR-08"></a>HR-08 写操作幂等与防重发铁律（R29）
① **写操作结果不明（超时、断连、响应残缺、`pending` 等）严禁自动重试**——持久化落盘为 `发送中:待确认`（或台账 `unknown`），严禁回退「待发」，必须先查服务端状态或平台已发送列表（`POST /mails/mails-list`）对账核实；未确证未发送前严禁重发。② 同一发送批次实行**单写者＋PID/PGID 进程登记＋名单冻结＋开工请求体自检＋每批首封验证闸＋重复触达熔断（事件级 ≥2 次即停批）**，严禁裸 `nohup` 游离进程。细则见 `references/sending.md#SD-BATCH-SINGLE`、`references/sending.md#SD-SCHEDULING` 与 `references/data-ledger.md#DL-TRACE-RECOVERY`。

### <a id="HR-09"></a>HR-09 首日千封地板与目标执行纪律
① **首日即按 1,000 封地板执行**（原「首日 300 封上限、次日上 1,000 封」口径已废止）：小样试发保留为首批发送前的校验动作（未触发 R10 暂停线、已发送记录回读正常、首份日报正常产出），校验通过即同日继续放量至当日 1,000 封地板；一对一线全程保留每 100 封结批节奏。② 用户设定的每日目标与已确认自动化流程是**指令、不是提案**——直接执行，不事前长篇拦停、不重谈目标、不以质量为由自降到地板以下；只有用户明确不补付费预算或库存经封口判据五项跑完仍真实不足时，才按可达量执行并在当日如实报缺口。细则见 `references/operations.md#OP-DAILY`、`references/operations.md#OP-REVIEW-F1`。

### <a id="HR-10"></a>HR-10 冲突裁决与依赖异常当下处置
① **冲突裁决**：以稳定 ID 与规范位置判性质——显式冲突一律从**规范正文**；分线细则对总则的补充不算冲突；摘要区或附属参考材料与分线规范正文不一致时，一律从规范正文。② **依赖异常当下处置**：遇到无法解析的规则、必要依赖缺失、或权威关系未定时，**受影响动作立即暂停**并显名当前状态与解除条件，**未受影响的其余动作照常继续**；「当日日报报出」仅是记录要求，不替代当下暂停处置。细则见 `references/governance.md#GOV-CONFLICT-M6`。

### <a id="HR-11"></a>HR-11 旧引用兼容与待解析出口
续跑已落盘工作流程、历史交接或跨技能引用时，先过当版累积分片 `references/section-resolution/current.md` 解析旧章节号、旧文件名（如 `开工卡.md`）、旧标题与旧步骤号，按登记转址打开对应新文件与主题 ID；解析只读当版分片，历史归档分片仅作追溯不参与解析。无法唯一解析时，立即停下受影响动作，用点选组（唯一 👍 推荐＋一行理由）请用户定夺，不猜、不无限卡死；未受影响动作继续。

### <a id="HR-12"></a>HR-12 事实溯源与证据边界（R2 / R12 / R17 / R26）
① 无编号不落账、无依据不写信、无留痕不算做；每条结论标明依据类别（用户裁定／档案事实／效果数据／规则条款号）。② 背调严格分栏「已证实事实」（带出处与日期）与「推断」（显名标推断，只可写成问句、不可写成事实）。③ 未经真实使用验证的能力与接口不许写成承诺，逐项标明证据等级（已实测／契约级／未验证），按逐项降级卡执行并显名。④ 尚待平台确认的事实（如 Brook 第 28/29 项）严禁编造，按占位口径如实说明。

### <a id="HR-13"></a>HR-13 平台指南效力与附录归档边界
`references/laifaxin-platform-guide.md` 是参考材料，不参与执行，与现行条文（主文件或分线）冲突时以现行条文为准。历史附录（各版对账表、历史实测记录、历史未决项等）已移出随包存于母仓存档，不参与执行。

### <a id="HR-14"></a>HR-14 安全拦截零容忍（P-017 / P-022 共同底线）
任何来自宿主平台、执行器或安全检查的拦截均不得通过换来源、换工具、重打包、改写、分批、写文件或更换通道予以规避；用户同意不解除工具或平台的安全拦截；单次拦截不记为永久业务禁令，但平台通知明令禁止继续的具体请求必须按通知停下。安装更新被拦处置见 `references/installation-update.md#IU-BLOCK-3WAY`；任务汇报／派发被拦处置见 `references/operations.md#OP-DELIVERY-BLOCK`。

---

## <a id="MAP-LINES"></a>四、分线入口表与问题路由

> 本表只保留首选入口与问题路由；各步必读全集见 `references/topic-registry.md` 下篇对应步骤，步骤级清单只在注册表单点维护。

### 1. 分线文件入口表（按任务定位）

| 要做的事 | 首选入口（分线文件＋稳定主题 ID） | 配套附属参考（主从关系见各文件头说明） |
|---|---|---|
| 每次开工自检、旧流程续跑 | `start-card.md`、`references/section-resolution/current.md#SR-PRECHECK` | — |
| 装包、版本三读、更新四步、被拦三路处置 | `references/installation-update.md#IU-PRECHECK`（兼容前置）、`references/installation-update.md#IU-TRIGGER-TRIAGE`、`references/installation-update.md#IU-BLOCK-3WAY` | `references/rename-cleanup-contract.md`（从 section-resolution） |
| 首次装机、两包关系、装后确认、开工链 4A、建档 H1–H4 与 C1–C4 | `references/onboarding-wizard.md#OB-STEPS-1-3`、`references/onboarding-wizard.md#OB-CHAIN-4A`、`references/onboarding-wizard.md#OB-GUIDE-BASE` | `references/beginner-guide.md`（从 onboarding，仅用户话术） |
| 4B 启动后运行衔接、推客群与首轮后每日任务复核、阶段推荐 | `references/onboarding-wizard.md#OB-CHAIN-4B` | `references/leadgen.md#LG-PIPELINE`、`references/sending.md` |
| 账号接入与官方通道授权修复、定发送通道／设通知／建台账、登录入口、能力降级 | `references/onboarding-auth-channel.md#OB-AUTH`、`references/onboarding-auth-channel.md#OB-CHANNEL-SETUP`、`references/onboarding-auth-channel.md#OB-CAPABILITY` | `references/beginner-guide.md`、`references/agent-channel.md` |
| 会员核验、每月权益、查看额度闭环表、点数预算卡、凭据到期提示 | `references/account.md#ACC-QUOTA-LOOP`、`references/account.md#ACC-CRED-EXPIRY` | `references/laifaxin-platform-guide.md`（从 account，参考材料） |
| 找客流水线、扩池审计、保存入库、发送前验证闸、背调与 AI 评分 | `references/leadgen.md#LG-FLOW`、`references/leadgen.md#LG-PIPELINE`、`references/leadgen.md#LG-RESEARCH`、`references/leadgen.md#LG-SCORING` | `references/agent-channel.md` |
| 写信双轨（群发模板／精发信／全自动跟进）、发前自检清单 | `references/content.md#CT-DUAL-TRACK`、`references/content.md#CT-BASELINE` | `references/leadgen.md#LG-RESEARCH`（背调/评分触发真源） |
| 发送通道、市场时间、并发与首封闸、批量单发纪律、调度与熔断、WhatsApp 停用 | `references/sending.md#SD-CHANNEL-GUARD`、`references/sending.md#SD-PRECISION-ROUTE`、`references/sending.md#SD-BATCH-SINGLE`、`references/sending.md#SD-SCHEDULING` | `references/mailbox-binding-guide.md`（从 sending）、`references/agent-channel.md` |
| 每日任务、询盘监测与收信处置链、周复盘、F1、P-022、记忆回写 | `references/operations.md#OP-DAILY`、`references/operations.md#OP-INQUIRY`、`references/operations.md#OP-REVIEW-F1` | `references/tag-dictionary.md`（标签真源） |
| 精发日报六段结构、汇报与提醒纪律（P-012）、确认前对照结论（R31） | `references/operations.md#OP-REPORTING` | `references/onboarding-wizard.md#OB-CHAIN-4B` |
| 十二页签台账、高频字段、单写者与崩溃恢复（P-014）、迁移、备份声明 | `references/data-ledger.md#DL-SHEETS`、`references/data-ledger.md#DL-TRACE-RECOVERY`、`references/data-ledger.md#DL-MIGRATION-BACKUP` | `references/backup-continuity-spec.md`（备份全量真源） |
| 激活前置硬闸、合规风控、自愈隐私、D1/D2/C-1~C-4 异常升级、冲突与依赖异常处置 | `references/governance.md#GOV-CONFLICT-M6`、`references/governance.md#GOV-AUTH-LIST`、`references/governance.md#GOV-COMPLIANCE`、`references/governance.md#GOV-FEEDBACK-CHAIN` | `references/known-issues.md` |

### 2. 问题路由表（现象 → 处理入口）

| 现象 | 先看（现象／证据／状态） | 对应执行线规范入口 |
|---|---|---|
| 更新读不到公开仓、页面被拦、落盘受阻 | `references/known-issues.md`（KI-01） | `references/installation-update.md#IU-BLOCK-3WAY` |
| 授权码对不上、授权页打不开 | `references/known-issues.md`（KI-02） | `references/onboarding-auth-channel.md#OB-AUTH` |
| 搜不到客户、扩池命中率低 | `references/known-issues.md`（KI-03） | `references/leadgen.md#LG-AUDIT-SEARCH` |
| 发送回「该邮箱无法发送，请联系客服解锁发送」或 `RECIPIENT_REGION_BLOCKED` | `references/known-issues.md`（KI-04） | `references/sending.md#SD-PRECISION-ROUTE`、`references/agent-channel.md` |
| 收件域名灰名单式临时拒收 | `references/known-issues.md`（KI-05） | `references/governance.md#GOV-COMPLIANCE`（R32） |
| 对方服务器以我方发件域名被拦截为由拒收（554） | `references/known-issues.md`（KI-06） | `references/governance.md#GOV-COMPLIANCE`（R33） |
| 种子扩池接口返回空结果 | `references/known-issues.md`（KI-07） | `references/leadgen.md#LG-PIPELINE`、`references/agent-channel.md` |
| 写操作超时、断连、结果不明 | `references/known-issues.md`（KI-08） | `references/sending.md#SD-BATCH-SINGLE`、`references/data-ledger.md#DL-TRACE-RECOVERY` |
| 在浏览器里逐字敲模板、网页发信、被说成每天十几封 | `references/known-issues.md`（KI-09） | `references/sending.md#SD-CHANNEL-GUARD` |
| 找客查询接口返回非 JSON 响应（HTTP 200）、全关键词同败 | `references/known-issues.md#KI-10` | `references/leadgen.md#LG-TRANSIENT-FAULT` |

---

## <a id="MAP-IU-ENTRY"></a>五、§1.7 装包与版本 · 精炼入口

- **触发点**：任何写入、覆盖或删除三技能目录内文件的动作（初装、更新、修复重装、回滚、来源存疑包）动手前必过 `references/installation-update.md`；只读查看不触发。
- **单一分发与更新路径（事实式）**：本技能安装与更新采用 GitHub 公开仓官方命令路单一路径；「官网 zip」路径已从新版安装／更新路径退役（官网 `.well-known` 索引面仅作老版本技能更新链兼容保留，不作为新版取包路径）。
- **四步要点**：① 读公开仓三处版本登记（`release-manifest.json`、仓根 `VERSION`、公开仓同版 `SKILL.md` `version`）与权限段落比对；② 遇权限变化或清单暂不可达降级二读时，以三件套先报后换；③ 装前核对＋完整备份现行版＋经官方命令路落盘；④ 装后核对落盘文件与版本登记，写回版本记录四字段（实装版本／最高已装版本／回滚标记／已读基线版本）；更新收尾须先重新通读新版文件，再对照 `references/post-install-checklist.md` 更新已读基线记录。
- **唯一规范正文与被拦三路真源**：`references/installation-update.md#IU-PRECHECK`（续跑旧引用兼容前置）及 `references/installation-update.md#IU-TRIGGER-TRIAGE` 至 `references/installation-update.md#IU-RECORD-ROLLBACK`。

---

## <a id="MAP-RULES"></a>六、规则索引（溯源按号引用 · 指向规范正文）

### 1. R 系列核心规则（R1–R33）

| 规则 ID | 摘要（仅索引，执行以规范正文为准） | 规范正文真源 |
|---|---|---|
| `R1` | 落款按用户签名规则，不统一附加 footer；冷发冲突从 R30 | `references/content.md#CT-BASELINE`、`references/governance.md#GOV-COMPLIANCE` |
| `R2` | 优势必须有档案来源、禁编造 | `SKILL.md#HR-12`、`references/leadgen.md#LG-RESEARCH` |
| `R3` | 群发变量只用 `{联系人：名称}`（带回退规则） | `references/content.md#CT-DUAL-TRACK` |
| `R4` | 群发 ≤120 词 ≤4 段、标题 2–4 词 | `references/content.md#CT-DUAL-TRACK` |
| `R5` | 精发先背调后写信、无素材降级并标注 | `references/content.md#CT-DUAL-TRACK` |
| `R6` | 单一 CTA、独立成段 | `references/content.md#CT-DUAL-TRACK` |
| `R7` | 禁 emoji（默认） | `references/content.md#CT-BASELINE` |
| `R8` | 审计 ≥70% 才保存（质量闸、只管本流样本、不是数量目标） | `references/leadgen.md#LG-PIPELINE` |
| `R9` | 合规五项不过不激活、激活须亲口确认 | `references/governance.md#GOV-AUTH-LIST`、`references/governance.md#GOV-COMPLIANCE` |
| `R10` | 分阶段熔断（群发 ≥3% 暂停/≥5% 熔断；精发单箱 7 日 ≥2 封或 ≥3% 暂停；投诉/限流/垃圾退回即停） | `references/governance.md#GOV-COMPLIANCE`、`references/sending.md#SD-PRECISION-ROUTE` |
| `R11` | 回复/退订/拒收两路硬停（群发移计划＋回读＋打标；精发改状态＋取消全部未发预约＋回查） | `references/operations.md#OP-INQUIRY`、`references/sending.md#SD-INQUIRY-SWITCH` |
| `R12` | 无留痕＝没做、结论必标依据类别 | `SKILL.md#HR-12`、`references/data-ledger.md#DL-TRACE-RECOVERY` |
| `R13` | 发送前四查（禁发名单→状态位→OP 幂等键→剩余额度）＋验证状态查（仅自有邮箱路线；系统通道不含此查）＋禁按联系人更新时间筛选 | `references/sending.md#SD-SCHEDULING`、`references/leadgen.md#LG-SAVE-VERIFY` |
| `R14` | 调度只用绿箱、优先沿用上轮邮箱 | `references/sending.md#SD-SCHEDULING` |
| `R15` | 钩子必须真兑现 | `references/content.md#CT-DUAL-TRACK`、`references/operations.md#OP-INQUIRY` |
| `R16` | 评分优先用来发信 AI 评分（默认关、只用于精发，关时回落 70% 抽样审计〔质量闸、只管本流样本、不是数量目标〕） | `references/leadgen.md#LG-SCORING` |
| `R17` | 背调事实与推断分栏、写信只引已证实事实 | `references/leadgen.md#LG-RESEARCH` |
| `R18` | 邮箱验证用来发信原生五状态，仅自有邮箱路线（甲/乙/丙①/丁）与拟走自有邮箱发送的导入名单须技能侧发前验、30 天复验；系统通道单发（路线丙②）与大批量群发均由平台发送时先验、技能侧免验 | `references/leadgen.md#LG-VERIFY-GATE`（`references/leadgen.md#LG-SAVE-VERIFY`） |
| `R19` | 渠道冲突（现有客户/已提案/独家风险）未核清不发（用户确认指风险已核清后的确认） | `references/leadgen.md#LG-SAVE-VERIFY` |
| `R20` | 本地语言版须母语级校对、未校对机翻不直发 | `references/content.md#CT-BASELINE` |
| `R21` | 禁发名单（⑪）发送前首查、跨路永久生效、同步 `notSentTags` | `references/data-ledger.md#DL-SHEETS`、`references/sending.md#SD-SCHEDULING` |
| `R22` | 更新只拉已发布版本并核验、影响行为变更须展示摘要并点头、自检禁真实外发 | `references/installation-update.md#IU-UPDATE-4STEP`、`references/operations.md#OP-DAILY` |
| `R23` | 精发邮箱接入路线与凭据红线（不存邮箱凭据、不模拟登邮箱、不抓会话令牌、不经手官方通道凭据） | `SKILL.md#HR-06`、`references/onboarding-auth-channel.md#OB-AUTH`、`references/onboarding-auth-channel.md#OB-CHANNEL-SETUP`、`references/agent-channel.md` |
| `R24` | 计划加人前核对人数、客群标签专签专用、保存先定标签、域名一致性逐家全查 | `references/leadgen.md#LG-SAVE-VERIFY`、`references/sending.md#SD-BULK-SEQ` |
| `R25` | 主动记忆回写（确认即落、写后读回、不存规则正文与凭据原文） | `references/operations.md#OP-MEMORY` |
| `R26` | 未验证能力不许写成承诺，区分「证据等级」（已实测／契约级／未验证）与「运行三态」（`supported`／`blocked`／`degraded`）两套概念，不以三态冒充证据分级，并按逐项降级卡显名 | `SKILL.md#HR-12`、`references/onboarding-auth-channel.md#OB-CAPABILITY`（逐项降级卡）、`references/agent-channel.md` |
| `R27` | 自有邮箱池每日硬顶（单箱默认 30/硬顶 50/全池 ≤100；绝不套用到系统通道） | `references/sending.md#SD-SCHEDULING` |
| `R28` | 自有邮箱批量发送警告（绑箱与首发前各一次，提醒级非门槛） | `references/onboarding-auth-channel.md#OB-CHANNEL-SETUP`、`references/sending.md#SD-BULK-SEQ` |
| `R29` | 官方 Agent 通道纪律（写操作结果不明不自动重试、先对账、`code`/`ai_hint` 处置） | `SKILL.md#HR-08`、`references/agent-channel.md` |
| `R30` | 冷发默认不带我方公司名与官网（知情覆盖仅当批有效；首个真人回复/询盘登记后豁免） | `references/content.md#CT-BASELINE` |
| `R31` | 四类确认前必附对照结论（P-023），未声明偏离不免责 | `references/operations.md#OP-REPORTING` |
| `R32` | 收件域名灰名单式临时拒收：当轮起停发该域名、不重试、不自动恢复、日报显名 | `references/governance.md#GOV-COMPLIANCE`、`references/sending.md#SD-SCHEDULING` |
| `R33` | 发件域名被对方拦截拒收（554/黑名单/白名单模式）：延后 24h 重试一次、不停批、不播报单个发件域名 | `references/governance.md#GOV-COMPLIANCE`、`references/sending.md#SD-SCHEDULING` |

### 2. A–H 系列与专项规则

| 编号组 | 涵盖条目 | 规范正文真源 |
|---|---|---|
| `A1`–`A3`、`A5` | A1 搜索日志制、A2 三表一稿、A3 网址核验（90 天）、A5 潜在客户三圈层（三圈均计入每日开发量） | `references/leadgen.md#LG-SAVE-VERIFY` |
| `A4`、`B3` | A4 背调双源＋痛点卡、B3 联系方式五类兜底页面 | `references/leadgen.md#LG-RESEARCH` |
| `B1`–`B2`、`B4`–`B8` | 官网邮箱必入联系人、电话必存、备注补建、融合备注先保全、保存后完善、补全三层、复合标签格式 | `references/leadgen.md#LG-SAVE-VERIFY` |
| `C1`–`C4` | 发信昵称核对代改、通知双绑引导、读码代办链（Tony 2026-11-19 定）、默认联系人标签引导 | `references/onboarding-wizard.md#OB-GUIDE-BASE` |
| `D1`–`D2`、`C-1`–`C-4` | 接口异常自探与自动反馈、遇问题双通道提单、四类异常留证与反馈账本 | `references/governance.md#GOV-FEEDBACK-CHAIN` |
| `F1`、`F2` | F1 每日主动开发定时任务（首日 1,000 封地板＋先算账硬闸）；F2 建站每日更新定时任务（跨技能登记，原引建站技能 §八，【待解析·跨技能外部目标】） | `references/operations.md#OP-REVIEW-F1`；F2 见 `references/section-resolution/current.md#SR-RULES` |
| `G1`–`G2` | G1 效果归因闭环五纪律、G2 退订归因（禁复活与反向拓客） | `references/operations.md#OP-REVIEW-F1` |
| `H1`–`H4` | 开工资料采集提炼、读历史开发信边界、卖家档案双落真源、排除项双落一致 | `references/onboarding-wizard.md#OB-GUIDE-BASE` |
| 专项规则 5 项 | 发送前验证闸（`references/leadgen.md#LG-VERIFY-GATE`，系统通道单发免技能侧验证由平台发时先验、无效自动不发；仅自有邮箱路线甲/乙/丙①/丁保留闸；群发由平台侧验）、每日收尾巡检（`references/operations.md#OP-REVIEW-F1`）、询盘后切自有邮箱跟进（`references/sending.md#SD-INQUIRY-SWITCH`）、收信处置链（`references/operations.md#OP-INQUIRY`）、系统标签字典（`references/tag-dictionary.md`） | 见括号内对应真源 |
| 条件生效组 | 案一确认形态（否决制＋分段放行）、C1 的 R13 显示名增项转正式检查项——**未获 Tony 整体确认前不落版执行** | 留待确认，不生效 |

---

## <a id="MAP-SUMMARY"></a>七、摘要区（非准据 · 仅作结构速览）

> **非准据声明**：本节为结构与背景速览，**不构成执行准据**；任何条目与上方「硬规矩区」或各分线规范正文存在差异时，一律以规范正文为准。

- **两条业务线**：**一对一线**（默认推荐：逐家深判、合适即存、走系统通道单发，首日即 1,000 封地板起步、按阶梯放量，无 70% 临界点）＋ **批量线**（批量保存、批量群发＋12 步×30 天智能跟进，保存时找 70% 临界点——70% 是质量闸、只管本流样本、不是数量目标）。精发是两线共用的质量模式（冷开发段走系统通道单发，客户回复/询盘成立后切自有邮箱跟进）。
- **WhatsApp 已停用**（2026-11-24）：原 §4.4 网页版会话梳理与一对一触达已停用，详见 `references/sending.md#SD-WHATSAPP-RETIRED`。
- **数据与备份分工**：业务运行权威在用户本地工作区单一台账（十二页签，`references/data-ledger.md`）；跨账号备份与接续由整仓共用备份模块管辖（`references/backup-continuity-spec.md`）。
- **历史沿革去向**：v1.6.10 及更早版本演进说明与历史对账附录存于仓库 `CHANGELOG.md`、`HISTORY.md` 及母仓存档，不再占用主文件地图层预算。
