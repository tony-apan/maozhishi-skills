<!-- 包内文件版本标识：laifaxin-leadgen v1.6.15 -->
# 已证实问题与绕法（known-issues，指针索引版）

> 从属与定位：本文件为问题记录表，**只记现象、涉及版本、证据锚点、当前状态与处理入口（指向对应分线真源）**；不再承载独立的操作规程或规范正文（原 `KI-04` 地区拦截操作规则已全量迁入 `references/sending.md#SD-PRECISION-ROUTE`）。本文件与分线正文或 `SKILL.md` 硬规矩冲突时，一律以对应分线真源为准。下文版本号均已显名区分「整仓 Release 版本」与「模块版本（`laifaxin-leadgen`）」。

## <a id="KI-01"></a>KI-01 更新时官网读不到、页面被拦、包下载不了
- **现象**：更新检查读不到公开仓版本清单、页面打不开、官方命令路拉不下或装不下去（问题库 P-017 类）。
- **涉及版本**：整仓 Release 1.6.1 版起；模块 1.6.10 版（重构版）及现行版沿用，官网 zip 下载路径已退役。
- **证据锚点**：实证存在环境报不存在的版本号充当最新版，及非官方来源触发宿主安全拦截案例。
- **当前状态**：现行有效（单路官方命令路＋三路分流拦截处置）。
- **处理入口**：`references/installation-update.md#IU-VERSION-3READ`（版本判定两类异常）、`references/installation-update.md#IU-BLOCK-3WAY`（三路分流、访问权限自修指引与更新救援，不再使用官网 zip 下载路径）。

## <a id="KI-02"></a>KI-02 授权码对不上、授权页打不开
- **现象**：网页授权时授权码核对不上、授权确认页打不开或被本地浏览器/插件接管导致尾码丢失（问题库 P-019 类）。
- **涉及版本**：整仓 Release v1.6.1 起；整仓 Release v1.6.4 改为两段点选默认。
- **证据锚点**：2026-11-20 实测：带码链接在云端浏览器直达确认页，本地打开或经插件接管会把尾部授权码弄丢、只剩手动输码页。
- **当前状态**：现行有效。
- **处理入口**：`references/onboarding-auth-channel.md#OB-AUTH`（终审点选、强制核验门、共同规则与自开路径）、`references/onboarding-auth-channel.md#OB-LOGIN-ENTRY`。

## <a id="KI-03"></a>KI-03 搜不到客户、扩池命中率低
- **现象**：关键词搜不到目标客户，或精准种子扩池前 30 家累计命中率低于 70%（问题库 P-024 类）。
- **涉及版本**：整仓 Release v1.6.1 起；模块版 v1.6.10（重构版）补充预算/授权阻塞单列类别。
- **证据锚点**：P-024 假阴性实测复盘。
- **当前状态**：现行有效。
- **处理入口**：`references/leadgen.md#LG-AUDIT-SEARCH`（「搜不到」先查找法、精准种子扩池异常处置与封口判据）。

## <a id="KI-04"></a>KI-04 发送回「该邮箱无法发送，请联系客服解锁发送」或 `RECIPIENT_REGION_BLOCKED`
- **现象**：系统通道发送被平台拒绝，返回明确错误码 `RECIPIENT_REGION_BLOCKED` 或通用中文提示「该邮箱无法发送，请联系客服解锁发送」。
- **涉及版本**：整仓 Release v1.6.1 起；模块版 v1.6.10 细化 `.com.cn` 实测边界与三步排查定性红线；模块版 v1.6.10 重构后将全部操作规则迁入 `references/sending.md#SD-PRECISION-ROUTE`。
- **证据锚点**：不可变历史来源锚点——来发信模块版 v1.6.9 发布包（随母仓整仓 Release v1.6.11 发布的 `laifaxin-leadgen` zip 附件）内 `references/agent-channel.md` 报错排查表第 156–157 行（含 2026-11-19 同账号同通道对照实测、网页端真实用户事故记录及官方客服 `bd@zhijixinxi.com` 白名单口径）；后续实测补证 `.com.cn` 触发 `RECIPIENT_REGION_BLOCKED`、`.com` 样本有成功案例、`.cn` 未直测。**证据边界**：历史来源锚点仅说明平台存在反诈地区禁发政策，不替代个案通用报错的具体定性证据。
- **当前状态**：现行有效（规则正文唯一真源在发送线）。
- **处理入口**：`references/sending.md#SD-PRECISION-ROUTE`（「平台禁发口径与地区拦截规则」含域名实测边界、三步排查序、定性红线与 `bd@zhijixinxi.com` 白名单解法口）、`references/agent-channel.md` 报错翻译表。

## <a id="KI-05"></a>KI-05 收件域名临时拒收（灰名单式）
- **现象**：某收件域名出现 4xx 临时失败、回执含 greylist 类表述，或同域名多次尝试多次扣点。
- **涉及版本**：整仓 Release v1.6.2 起（R32）。
- **证据锚点**：平台发送回执与扣点实测案例。
- **当前状态**：现行有效。
- **处理入口**：`references/governance.md#GOV-COMPLIANCE`（R32 全文：当轮起停发该域名、不重试、不自动恢复、跳过登记与日报显名）。

## <a id="KI-06"></a>KI-06 对方服务器以发件域名为由拒收
- **现象**：回执显示收件方以我方发件域名被拦截为由拒收（554 类、文案提黑名单，或对方白名单模式）。
- **涉及版本**：整仓 Release v1.6.2 起（R33）。
- **证据锚点**：系统通道单发回执实测案例。
- **当前状态**：现行有效。
- **处理入口**：`references/governance.md#GOV-COMPLIANCE`（R33 全文：单封延后 24 小时重试一次、单封拒收不停批、不播报单个发件域名、日报只报聚合）。

## <a id="KI-07"></a>KI-07 种子扩池接口返回空结果
- **现象**：用域名相似接口（`/domain/similar-list`）扩池返回空或明显不对路。
- **涉及版本**：整仓 Release v1.6.2 起；2026-11-25 修正为接口保留可用但不作大批量扩池主路。
- **证据锚点**：2026-11-18/25 接口实测与 Tony 口径修正。
- **当前状态**：现行有效。
- **处理入口**：`references/leadgen.md#LG-PIPELINE`（扩池主路走 `/refine/company-list` 关键词搜索）、`references/agent-channel.md` 接口映射表。

## <a id="KI-08"></a>KI-08 接口超时、断连、结果不明
- **现象**：写操作调用超时、断连、响应残缺，或 `send-status` 返回 `pending` 等状态待确认。
- **涉及版本**：整仓 Release v1.6.2 起；模块版 v1.6.10 统一批量单发持久化子状态 `发送中:待确认`。
- **证据锚点**：R29 写操作幂等对账与批量单发事故复盘。
- **当前状态**：现行有效。
- **处理入口**：`references/data-ledger.md#DL-TRACE-RECOVERY`（崩溃恢复与幂等对账）、`references/sending.md#SD-BATCH-SINGLE`（`发送中:待确认` 状态机与对账回填）、`references/agent-channel.md` 调用纪律。

## <a id="KI-09"></a>KI-09 在浏览器里操作来发信干活（逐字敲模板、网页发信、拿浏览器登录代替授权）
- **现象**：执行端 AI 在浏览器里操作来发信干活——在网页模板编辑器里逐字敲模板、用网页向导建群发、或用浏览器登录代替官方授权，并把执行慢归因于平台、给出「每天只能发 10–20 封」一类低产能说法。
- **涉及版本**：整仓 Release v1.6.4 增补。
- **证据锚点**：2026-11-25 两起真实用户事故。
- **当前状态**：现行有效。
- **处理入口**：`references/sending.md#SD-CHANNEL-GUARD`（通道自检与降级纪律：网页只办授权、降级不跑批量、不许虚构产能上限）、`references/sending.md#SD-PRECISION-ROUTE`（系统通道量级纪律与一对一线千封地板）、`references/onboarding-auth-channel.md#OB-AUTH`（官方通道授权）、`references/agent-channel.md`（接口配方）。

## <a id="KI-10"></a>KI-10 接口返回非 JSON 响应（HTTP 200）
- **现象**：`/refine/company-list` 返回 HTTP 200 但响应体不是 JSON，全关键词同败（含上午能用的关键词）；`/clues/domain-email-list` 同期不稳；登录与状态查询正常。定性为平台瞬时故障（网关回 HTML 页型），不是账号问题、不是关键词问题。
- **涉及版本**：模块版 v1.6.10（重构版）起沿用；事件 2026-12-02 约 17:08 起、约 17:44 自行恢复。
- **证据锚点**：客户端自有错误串「接口返回非 JSON 响应（HTTP 200）」（`laifaxin.py` L224 写死）；2026-12-02 同日以本机凭据同关键词实测已恢复正常（`success`、`total 10000`）。
- **当前状态**：现行有效。
- **处理入口**：处置规程真源在 `references/leadgen.md#LG-TRANSIENT-FAULT`（停手退避重试、不换关键词、不重走授权、只重试查询类、超 30 分钟按反馈闭环上报），本条只登记现象与证据。
