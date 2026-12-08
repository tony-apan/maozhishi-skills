<!-- 包内文件版本标识：laifaxin-leadgen v1.6.18 -->
# 开工卡（start-card · 来发信）

> 本文件由原 `开工卡.md` 改名而来（兼容映射登记于 `references/section-resolution/current.md#SR-TITLES-FILES`）。
> 定位：本卡是每次开工第一步的**只读自检路由索引与唯一首屏交互壳**，职责序为「安全事实摘要 → 旧引用解析前置 → 核工作流程文件 → 版本三方对账 → 授权三态查报 → 开工三查 → 一行结论与入口指路」。本卡所含检查均属只读校验，不等于动手执行放行；进入任何有写操作、外发、更新换装或状态变更的节点前，按 `SKILL.md#HR-01` 先读完对应分线规范正文。

## <a id="SC-SAFETY"></a>安全与权限事实摘要

完整安全事实（含默认值、条件、实际边界与尚未验证项）唯一真源见 `SKILL.md#SAFETY-FACTS`（已对照 `tony-apan/laifaxin-agent@0fad8600` 核对）：

- **代码与文件边界**：本获客技能包（`laifaxin-leadgen`）由 Markdown 文档与 YAML 元数据组成，不含可执行脚本或二进制程序（同仓建站包另含 11 张静态配图 PNG）；平台客户端 `scripts/laifaxin.py` 独立属于官方仓库 `tony-apan/laifaxin-agent`（仅用 Python 标准库）。
- **默认通信目标与两域分工（AI 禁止混用）**：正常使用网页端统一走 `https://web.laifaxin.com`（含注册页 `https://web.laifaxin.com/regist`、核对与确需网页的操作；日常执行首选官方 Agent 通道）；授权与接口专用 `https://api.laifaxin.com`（接口 `/api`、授权页 `/authorize`、已授权应用管理页 `/account/authorized-apps`），两者不冲突，上传走服务端返回的阿里云 OSS 目标；安装、版本核对与登记访问 `https://github.com/tony-apan/maozhishi-skills`、`https://github.com/tony-apan/laifaxin-agent`、`https://skill.maozhishi.com` 与 `https://agent.laifa.xin`。官方客户端支持配置其他 API/网页来源（相关 URL 随来源变化）；全部线上站点实时行为尚未逐一实测。
- **Device Flow 与凭据权限边界**：采用 OAuth 2.0 Device Flow（RFC 8628）——客户端发起授权、用户本人在可信网页核码确认后轮询领取可撤销 Bearer 凭据（打开网页不等于授权完成；不存登录密码；有效期按服务端返回校验为大于 0 且不超过 30 天，不保证固定 30 天）。默认写入当前运行环境 `~/.config/laifaxin-skill/`（可用 `LAIFAXIN_CONFIG_DIR` 覆盖）；新建目录请求 `0700`、凭据以私有临时文件原子替换落盘（POSIX 目标 `0600`），但既有目录不会自动收紧且非 POSIX 平台存在差异；工作区台账、对话记忆与备份仓库均不存凭据明文。
- **文件读写边界**：规则包侧读取当前宿主技能目录并读写用户指定工作区与台账；官方客户端侧另读写上述配置目录、读取随包接口契约及用户明确指定的输入/上传文件；不修改系统目录与其他无关程序。
- **撤销与卸载（分开表述）**：远端撤销可在来发信网页端「已授权应用」（默认 `https://api.laifaxin.com/account/authorized-apps`，随所配来源变化）执行；删除本机文件不等同于服务端撤销，也不能保证其他持有方令牌失效。本机彻底移除须按实际安装布局分别删除规则包目录（含软链接）、独立客户端目录（若已装）及实际配置目录（默认 `~/.config/laifaxin-skill/` 或 `LAIFAXIN_CONFIG_DIR` 覆盖目录）；真实宿主冷装与端到端撤销尚未实测。

---

## <a id="SC-PRECHECK"></a>0. 旧引用解析前置（续跑必走）

- **规范真源**：`references/section-resolution/current.md#SR-PRECHECK`（规范 ID：`COMPAT-PRECHECK`）。
- **路由要点**：凡续跑已落盘工作流程、历史交接记录或跨技能引用，动手前先通过当版兼容分片 `references/section-resolution/current.md` 将旧章节号（`§x.x`）、旧规则号、旧中文标题、旧文件名（如 `开工卡.md`）与旧步骤号解析为现行文件与稳定主题 ID 后再执行；仅读当版分片，无法唯一解析时按 `references/section-resolution/current.md#SR-PENDING` 局部暂停受影响动作并由用户按 `SKILL.md#HR-03` 点选定夺，未受影响动作继续。

---

## <a id="SC-WORKFLOW"></a>1. 核对工作流程文件与唯一首屏状态机

> 图是导航、条文是准据；节点顺序与本节正文一致，完整细则见 `references/onboarding-wizard.md#OB-STEPS-1-3` 与 `#OB-GUIDE-BASE`。

```mermaid
flowchart TD
    A["续跑前置<br/>start-card.md#SC-PRECHECK"] --> B["核工作流程文件<br/>start-card.md#SC-WORKFLOW"]
    B --> C["版本三方对账<br/>start-card.md#SC-VERSION"]
    C --> D["授权三态查报<br/>start-card.md#SC-AUTH-3STATE"]
    D --> E["开工三查<br/>start-card.md#SC-QUOTA-3CHECK"]
    E --> F["汇报与下一步入口<br/>start-card.md#SC-REPORT"]
    F --> G["动手前查映射表<br/>SKILL.md#HR-01"]
```

- **唯一首屏与三件拍板（装好直引下一步、三方向齐全）**：装机开局默认一次装好三个技能（`laifaxin_leadgen`、`laicms_site_builder`、`b2b_platforms`）；装好并核验落盘后**直接进入本卡首屏引导选方向，不停下来等用户追问**。本卡为首次唤醒与开工续跑的唯一首屏交互壳，与 `references/onboarding-wizard.md#OB-STEPS-1-3` 消费同一选择事件，确保全装、单装、续跑各只问一次。整卡控制在**一屏**内，点选组总数 ≤3，台面仅保留「**选方向**（三项补齐：`来发信-主动开发客户`〔满足 `HR-03` 双条件时带 👍＋一句理由〕／`独立站-全自动搭建+SEO+Geo`／`免费 B2B 平台背书`〔只作背书、实力象征，不承诺询盘〕）→ 短述四项影响后选模式 → 授权（仅业务线含来发信、初登记成功且无可靠隔离存量连接时启用）」，全部遵循 `SKILL.md#HR-03` 条件推荐规则（至多一个 👍、无预选、未选不等于同意、已知不可执行项不展示）。
- **分时点内部校验下沉与五档一行结论**：**首次采纳前（无工作流程文件）只做必要自报（实读本地 `SKILL.md` 文件头 `version`）与本地状态识别，不提前启动完整后台检查与例行续跑落盘（未查平台项一律记「待查／未核实」）**；**已采纳续跑时（禁用上轮缓存）**，节点 B–E 与自动运行清单核对均在后台逐项执行并写入本地工作区校验记录（普通日志与日报只存脱敏摘要与受控证据索引，不记录凭据、密码、短信验证码、带码链接或未脱敏原文）；台面默认仅报一行结论，用户追问再展开明细：
  - **档一（已生效且校验全通过）**：`✅ 开工校验通过，账号与额度状态正常（明细已记入本地记录，问我随时展开）。`（跨会话续跑时一并显名本次拟沿用的工作流程文件位置、各业务线实态与模式，经用户明确确认沿用后再开工。）
  - **档二（待授权态）**：已定线选模式报 `🔐 模式已选、待授权；账号、额度等平台项待接通后核验。`；首次未定线报 `ℹ️ 本地基础校验完成；账号、额度等平台项待选定业务线并接通授权后核验（明细已记入本地记录，问我随时展开）。`
  - **档三（授权已核实但三查阻断未过）**：`⚠️ 授权已核实，模式未生效，待补〈具体项目〉（回执与明细已记入本地记录，问我随时展开）。`
  - **档四（非阻断提醒，如实装落后或凭据临近到期）**：`⚠️ 开工校验提醒：<一句话显名事项>——<一句话下一步>（明细已记入本地记录，问我随时展开）。`
  - **档五（阻断异常，如版本三方不一致、凭据过期、安全检查拦截）**：`🚨 开工校验异常：<一句话显名异常点>——<一句话明确下一步>（脱敏摘要与受控证据索引已记入本地记录，问我随时展开）。`
- **工作流程文件四态与分流路由**：
  - 分线三态（`已生效`／`模式已选、待授权`／`授权已核实，模式未生效，待补〈项目〉`）及双线隔离（`line_b_status` 为「待 A 线首份日报后询问，尚未启动」）、跨机切云端态（不拿他机记录替代当前执行环境连接；已有配置但当前环境连接未核实时，台面一行报 `🔐 已识别既有来发信配置（<目标模式>），但当前执行环境连接尚未核实／未接通（明细已记入本地记录，问我随时展开）。`）、文件已删除按撤回采纳处理、缺字段旧文件不推定全自动已生效、无文件但有合规旧采纳记录（非删除撤回）按原记录办既有事项不扩范围并引导补写等完整分支，均以本条与 `references/onboarding-wizard.md#OB-STEPS-1-3` 为准执行。

---

## <a id="SC-VERSION"></a>2. 版本核对与三方对账

- **规范真源**：`references/installation-update.md#IU-VERSION-3READ`、`references/installation-update.md#IU-RECORD-ROLLBACK`、`references/installation-update.md#IU-UPDATE-4STEP` 与 `references/post-install-checklist.md`。
- **只读核对要点**：核对本地 `SKILL.md` 文件头 `version`、工作流程文件版本记录（实装版本／最高已装版本／回滚标记／已读基线版本）与公开仓版本登记三方一致；不一致只如实报告、不擅自改记录或换装。
- **基线与提示路由**：无已读基线记录或实装版 ≠ 已读基线版本（含回滚）时，按 `references/post-install-checklist.md` 补齐阅读基线；实装落后公开仓当前版时，在台面一行结论按档四提醒；三方不一致时按档五暂停业务拍板，仅出示修复点选组（`进入安装更新线核对修复（消除混版／记录漂移）／暂停动手，先由我核查本地工作流程文件`，遵守 `SKILL.md#HR-03` 条件推荐与无预选规则）。

---

## <a id="SC-AUTH-3STATE"></a>3. 授权三态自检与凭据到期提示（只检报、不写修复步骤）

- **规范真源**：授权修复与唯一模板 `AUTH-CHOICE-TPL` 见 `references/onboarding-auth-channel.md#OB-AUTH`；凭据到期提示规则见 `references/account.md#ACC-CRED-EXPIRY`。
- **执行边界**：三态在后台逐项检查并写入本地校验记录，用户点选授权前不启动授权、不打开页面、不登录；未完成轮或终止轮结果不作存量有效连接放行；全流程仅呈现引用自 `#OB-AUTH` 的唯一模板 `AUTH-CHOICE-TPL`，不重复弹窗、不推迟挂起。

| 检查项 | 只读查报口径 | 非正常时的修复入口（只指路） |
|---|---|---|
| ① 账号有无记录 | 报告本工作区是否已有来发信账号与目标工作空间登记（只报在不在与工作空间名，不读明文凭据） | 无记录 → `references/onboarding-auth-channel.md#OB-AUTH` |
| ② 当前执行环境有无凭据 | 核查当前执行 AI 所在私有运行环境（桌面宿主本机或云端宿主隔离目录 `LAIFAXIN_CONFIG_DIR` / `~/.config/laifaxin-skill/`）是否存在有效连接凭据；当前环境无凭据属正常重连路径，不以他机历史记录替代 | 无凭据 → 先核本轮办理能力后，转 `references/onboarding-auth-channel.md#OB-AUTH` |
| ③ 凭据可不可用 | 报告只读状态校验是否通过、账号与工作空间是否匹配，并读回剩余有效天数按 `#ACC-CRED-EXPIRY` 显名提示 | 不可用或已过期 → `references/onboarding-auth-channel.md#OB-AUTH`；到期规则 → `references/account.md#ACC-CRED-EXPIRY` |

---

## <a id="SC-QUOTA-3CHECK"></a>4. 开工三查（账号与查看额度状态核验）

- **规范真源**：完整五分支闭环与扣点开关授权衔接见 `references/account.md#ACC-QUOTA-LOOP`；通道门控见 `references/sending.md#SD-CHANNEL-GUARD`。
- **只读查报口径**：进入找客或每日任务前在后台实时查验并写入本地校验记录（禁用上轮对话缓存；未接通态一律如实标「未接通／未核实」，不报通过）；卡内仅只读报告、不越权开启扣点开关。

| 查验项 | 官方接口实时回读真源 | 边界说明 |
|---|---|---|
| ① 账号类型与工作空间 | `POST /account/current`（`uid`/`userid`、`isOrg`、`orgName`、`vip`/`vipTime`、`balance`/`creditCount`） | 以接口回读为准，不拿网页 UI 标签差异阻断 |
| ② 续看授权与扣点开关 | `POST /benefits/refine-data`（`vip`、`isOrg`、`dailyLimit`/`dailyUsed`、`monthlyLimit`/`monthlyUsed`、`monthlyAutoCharge`） | 核对工作流程文件是否覆盖自动扣点；SVIP 开关未开不直接等同缺授权，需开启时转 `#ACC-QUOTA-LOOP` |
| ③ 点数余额与赠送桶 | `POST /expenses/give-status`＋`POST /tasks/mass-count`＋`/expenses/billing/show` | 缺字段沿既有官方路径补核，不凭空推定 |
| ④ 按所选通道查发件标识 | 冷开发默认系统通道查 `POST /mailbox/sender-list`；仅触发自有邮箱路线（首个成立询盘后或用户选用自有邮箱）时查 `/mails/accounts-list` | 不以自有邮箱绑定作冷开发普遍门槛；阻断项未过记「授权已核实，模式未生效，待补〈具体项目〉」 |

---

## <a id="SC-BLOCK-EXCERPT"></a>5. 安装／更新被安全检查拦下时的处置（指针索引与导航摘要）

- **唯一规范真源**：`references/installation-update.md#IU-BLOCK-3WAY`（规范 ID：`BLOCK-3WAY`）；独立轻客户端备路边界见 `references/onboarding-auth-channel.md#OB-FALLBACK-CLIENT`。以下甲、乙、丙三条仅为**导航摘要**，**不替代真源规范正文**；实际触发处置前，必须完整读取上述真源的全部前提与条文。
- **三路分流导航摘要**：遇平台或工具安全检查拦截时，以回收到的完整拦截原文划界，用户同意不解除工具或平台的安全拦截，不通过换来源、克隆、拷贝或改写重做同一受阻动作：
  - **（甲）来源不受信类（非官方命令路引发）**：回收原文后改走官方命令路重取，限一次；再拦转（乙）（丙）停下。
  - **（乙）内容或执行安全检查不通过**：立即停止、原样报告，不出示继续或绕行选项，保持现行版本并在当轮小结留痕。
  - **（丙）无法判明拦截类型**：立即停止、回收完整原文并报告，不做试探或重试。
  - **用户自行动手步骤卡与备路**：仅在读取并满足真源 `#IU-BLOCK-3WAY` 与 `#OB-FALLBACK-CLIENT` 全部前提时适用，范围不明即停。
  - **安全拦截装不上时的新老号分流救援（只指路）**：出现 P-017 家族安全拦截导致无法安装时，严格区分新号与老号——**新号（经本人确认无任何业务数据）**可按 `references/installation-update.md#IU-BLOCK-3WAY` 补充细则第 5·附条执行分步救援：先按候选 96 ②完整四边界（能力门、确认门、读回门、停步门，未清即停）清理冲突旧记忆，再由用户本人在 Muse 界面执行重置（中文一级入口「设置 → 数据控制」，对应 Meta 官方路径 `Settings → Data controls → Reset Muse → Reset`，不可撤销）后重装；**老号（已有业务数据）禁止删除业务数据或重置环境**，维持业务先行与截图找客服。

---

## <a id="SC-REPORT"></a>6. 内部校验留痕与一行结论汇总（追问再展开）

- **台面与本地留痕分工**：台面按 GS-4 四件套（语义 emoji 标头、有序编号、短句、重点加粗）默认只报一行结论，不向用户裸露无用的内部文件路径或锚点 ID（正常续跑按规程显名本次沿用的具体工作流程文件位置、各业务线实态与模式不在此限）；当内部校验仅涉上游元数据微小错位（如 `skill.yaml` 漏升一版而 `SKILL.md` 与公开仓一致）时，记入本地日志并报备、不输出审计长文。本地校验记录与用户追问展开按以下八项编号留痕：
  1. 当前版本与三方对账结论；
  2. 备份位置（主备份／镜像或未定）；
  3. 更新结果与回滚标记；
  4. 采纳状态与分线模式三态（`line_a_status` 与双线 `line_b_status`）；
  5. 授权三态与凭据剩余天数；
  6. 开工三查结果；
  7. 自动运行清单（未生效与 B 线未启动态明示尚未开启）；
  8. 缺口与下一步精确动作。
- **发信昵称复核**：发件身份 `fromName` 仍为默认值或与已确认昵称不符时，转 `references/onboarding-wizard.md#OB-GUIDE-BASE`（C1）处理。
- **只读边界重申**：本卡汇报不构成动作放行凭据；用户点选下一步后，先按 `SKILL.md#HR-01` 读完对应分线规范正文再执行。
