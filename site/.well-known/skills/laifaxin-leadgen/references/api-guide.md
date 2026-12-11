<!-- 包内文件版本标识：laifaxin-leadgen v1.7.2 -->
# 官方 Agent 接口映射、调用法与排障速查（api-guide）

本文件给出来发信官方 Agent 客户端的 CLI 调用模板、按获客业务链路整理的精确端点映射、主键与字段防混用表、常见报错翻译及 R29 禁重提边界。全量 417 接口完整参数与契约转换统一以独立官方包 `tony-apan/laifaxin-agent` 随包的 `SKILL.md`、`references/workflows.md`、`laifaxin/references/api-params.md`、`laifaxin/references/api-catalog.json`、`laifaxin/references/contracts/` 与 `laifaxin.py describe` 为唯一真源。

---

## 一、CLI 调用模板与跨包协同

`$LFX` 指已装 `laifaxin` 技能的 `scripts/laifaxin.py` 路径。写参数前按需用 `catalog` / `describe` / `workflows.md` 核对契约，不猜接口、不直接把 TypeScript 契约表达式当 JSON。

1. **查看连接与工作区**：`python3 "$LFX" status`、`python3 "$LFX" workspaces`
2. **检索接口与查看契约**：`python3 "$LFX" catalog <关键词>`、`python3 "$LFX" describe /<模块>/<接口>`
3. **执行 API 请求（必带 `--execute`）**：`python3 "$LFX" request /<模块>/<接口> --body-file payload.json --execute`（或 `--body-file -` 读 stdin；GET 接口加 `--method GET`）。**省略 `--execute` 时仅本地预览请求，连只读查询都不会真正发送。**
4. **查询单发批次终态**：`python3 "$LFX" send-status <sendId> --wait 30`
5. **上传附件/图片/导入文件**：`python3 "$LFX" upload <本地文件> --kind att|img|store`（上传后须等 `POST /file/save-log` 登记成功方可用于正文、附件或导入）。
- 配套官方客户端基线为 `laifaxin-agent v6.1.50`（仓库及单文件客户端校验见 `references/onboarding.md`）。

---

## 二、按业务链路分阶段精确端点路由（0 通配符）

| 业务阶段 | 推荐 API 端点（POST） | 关键说明与防错约束 |
|---|---|---|
| **1. 账号、查看额度与每月权益** | `/account/current`、`/benefits/refine-data`、`/benefits/refine-auto-charge`（`{"status": true\|false}`）、`/expenses/give-status`、`/expenses/give-get`（`{"type": "creditCount"\|"verifyCount"}`）、`/expenses/billing/show` | 余额以 `/expenses/give-status` 分桶读数为准（`creditCount`/`verifyCount` 为 `null` 表本期未领、`0` 表已领用完）；开启超额自动扣点须用户同意；流水示例带 `filter: {"source": "total"}`（`source` 实际筛选行为待核） |
| **2. 产品档案与 AI 推演（H3 双写）** | `/profile/product-list`（`{current, pageSize, keyword, sort}`）、`/profile/product-add`、`/profile/product-save`、`/profile/product-delete`；`/profile/inference-product-list`（`{}`）、`/profile/inference-product-add`、`/profile/inference-product-save`、`/profile/inference-segment-generate`、`/profile/inference-segment-list` | `product-add`/`product-save` 固定传 5 键（未填传 `""`，`excluded_customer_types` 存排除项）；推演写排除项调 `/profile/inference-product-save` 传 `{"product_id":"...","product_exclusions":"..."}`（主键是 `product_id`，部分更新与全量覆盖语义待核）；`inference-segment-generate` 返回 `{input_context, segments, thought_process}`，实际点数消耗以实时余额为准 |
| **3. AI 数据库扩池、领英与地图** | `/refine/company-list`、`/refine/company-list-by-name`、`/domain/base-info`、`/domain/resolve-domain-name`、`/domain/similar-list`；领英 `/search/linkedin-company-v2-list`；地图 `/search/map-data-list`、`/search/map-data-search` | **AI 库 `/refine/company-list` 国家筛选用 `country_code`、`pageSize` 客户端限定 1–10**（严禁混用领英字段 `company_code`）；结果缺 `domain` 时补调 `/domain/base-info`；`/domain/similar-list` 仅限单家参考，禁替代 `/refine/company-list` 批量找客；领英走 `ES_OPERATORS`，地图走独立字段 + Mongo `OPERATORS`（8 键 `batchBody`） |
| **4. AI 评分（R16）** | 建任务四路按来源分流：`/clues/domain-rating-create`（单家域名，`{domain, productId}`）、`/refine/company-rating`（AI 库）、`/search/linkedin-company-rating`（领英，返回 `{success:true, data:{taskId}}`）、`/clues/rating-result-rating-again`（结果重评）；管理 `/clues/rating-task-list`、`/clues/rating-task-info`、`/clues/rating-task-start`、`/clues/rating-task-stop`、`/clues/rating-task-delete`；结果 `/clues/rating-result-list`、`/clues/rating-result-save-contacts`、`/clues/rating-result-save-black` | `/clues/rating-task-list` 等仅作任务管理，该族无建任务端点（单家建评走 `/clues/domain-rating-create`）；仅用于精发且默认关闭（实测单价 1 点/家） |
| **5. 已存检索、入库查重与字段回写** | `/contacts/company-search`、`/contacts/people-search`（只搜已存）；`/contacts/companies/show`、`/contacts/contacts/show`；`/contacts/company/add`、`/contacts/company/save`、`/contacts/companies/save`；`/contacts/contact/add`、`/contacts/contact/save`；`/fields/company-fields` | 建前用 `companies/show` 按域名查重；建公司静态必填 `orgName`（命中国家映射时补写 `countryCode` + `company_country`，实测返回含 `_id` 完整对象）；建联系人可传 `c_id`（公司 `_id`）、单账号实测未回 `cid`，建后须调 `contacts/show`（`email eq`、`pageSize: 10`）或 `people-search` 反查确认 `cid`；改联系人用 `cid`（写后均回读确认）；批量改公司传完整 `BaseParams` 九键 + `changeField`/`changeType`/`changeValue`，非空手工 `short_description` 保留原值（未核白名单字段不假定可写） |
| **6. B8 复合标签与系统标签** | `/contacts/tags-list`（`{"type":"contacts"\|"company"\|"mail"}`）、`/contacts/tags-add`（`{"type":"contacts","name":"...","color":"#1677ff","parent":"0","description":""}`）、`/contacts/contacts/tags`、`/contacts/companies/tags` | `tags-add` 实测返回 `{id}`；批量打/替换/删标签用完整 `BaseParams` 9 键（必填 `selectOption`）+ `tagAction: "add"\|"replace"\|"del"` + `tagValues: [tagId...]`（`contacts` 传 `cid`，`companies` 传 `_id`） |
| **7. 邮箱验证（仅自有邮箱路线）** | `/contacts/contacts/verify` | `{selectAll:false, selectOption:"current", selectKeys:[cid...], selectSort:{}, selectTotal:n, filters:[], keyword:"", logic:"and", sort:{}}`（契约声明回 `{backendId?}`，缺 ID 不视作提交完成）；异步落回 `verify_status`（契约六态 `"valid"` / `"invalid"` / **`"unkown"`（少 `n`）** / `"full"` / `"waiting"` / `""`）；不用 `/tools/email-address-check` 代替（校验深度待核） |
| **8. 智能跟进与群发任务** | 序列：`/sequences/sequence-list`、`/sequences/sequence-create`、`/sequences/sequence-save`、`/sequences/sequence-active`、`/sequences/sequence-delete`、`/sequences/step-create`、`/sequences/step-save`、`/sequences/contact-list`、`/sequences/activity-list`、`/sequences/email-list`、`/sequences/contact-add`、`/contacts/contacts/sequence-add`；群发：`/tasks/mass-count`、`/tasks/mass/add`、`/tasks/mass-info`、`/tasks/mass/start`、`/tasks/mass/stop`、`/tasks/mass/delete`；日志 `/marketing/task-logs` | 计划加指定人用 `/contacts/contacts/sequence-add`，按视图/标签整批用 `/sequences/contact-add`（`total` 恒 0 看 `add`）；`step-create`（实测回 `{id}`）的 `senders` 传 `sender-list` 的 `_id`（非 `<前缀>.<标识>`）；**`/tasks/mass/add` 禁传 `sendAtOnce:false + timeStart:0`**（实测立即置 `running` 真发），客户端校验定时须未来 `(now+1s, now+90d]` 正整数毫秒（取得唯一 `gtid` 时调 `/tasks/mass-info` 回读，响应是否回 `gtid` 待核，拿不到时不猜 ID 或重提），`limitNum: 0` 表不限量、`match`/`exclude` 为数组；`task-logs` 把 `gtid` 与 `status` 放 `filter` 内 |
| **9. 单发、定时、收信与追踪** | `/mails/sendmail-add`、`/mails/sendmail-status`（CLI `send-status`）、`/mails/mails-list`、`/mails/mail-open`、`/mails/change-timer`、`/mails/cancel-timer`、`/mails/track-info`、`/mailbox/sender-list`、`/mails/accounts-list`、`/mailbox/templates-list` | **禁止 `/mails/mail-save` 带 `timeStart` 当定时发信用**；**`/mails/mail-open` 会将未读邮件标为已读，仅列表核对时勿调**；`track-info` 的 `sid` 取 `ssid`；`templates-list` 营销侧拉全量时传 `pageSize:100, filter:{}, sort:{_id:1}, owner:"everyone"`（内容页 `owner` 亦支持 `"mine"\|"team"`） |
| **10. 永久禁发名单（⑪）** | 全局 `/contacts/black/domains-list`、`/contacts/black/domains-save`、`/contacts/black/domain-save`、`/contacts/black/domains-update`、`/contacts/black/domains-delete`；业务面 `/contacts/companies-black`、`/contacts/contacts-black`、`/mails/mails-address-black` | 全局保存 `{"domains":[...],"types":["send"\|"search"],"comment":""}`；业务面传 `BaseParams` 去 `selectAll` 8 键 + `blackAction: "add"\|"delete"`（无 `"cancel"`）+ `blackTypes: ["search"\|"send"]`（移出传 `[]`） |

---

## 三、主键、字段名与跨库算子防混用表

### 3.1 高频字段与返 ID 防呆对照
- **主键/字段名**：建公司 `/contacts/company/add` 静态必填 **`orgName`**（命中国家表时补写 **`countryCode`** + `company_country`，非 `name`/`country_code`）；单改公司 `/contacts/company/save` 用 **`id`**（公司 `_id`）；批量改 `/contacts/companies/save` 按完整 **`BaseParams` 九键**（含 `selectOption`、`selectTotal`、`filters` 数组等）+ `changeField`/`changeType`/`changeValue` 组包（公司系统注册表无 `remark`，写自定义字段前须经授权，不擅自调用 `/fields/field/create` 改表结构）；查重 `companies/show` 与 `contacts/show` 随包客户端注入 **`viewId: "all"`**、联系人精确反查示例用 **`pageSize: 10`**（两口越界边界待核）；建联系人 `contact/add` 关联公司用 **`c_id`**（单账号实测不回 `cid`，需反查 `contacts/show` 或 `people-search`）；改联系人 `contact/save` 用 **`cid`**（写入后回读确认）；推演 `inference-*` 用 **`product_id`**；单家域名评分 `/clues/domain-rating-create` 用 **`productId`**（驼峰）。
- **双轨命名陷阱**：发件人标识在单发 `sendmail-add` 中用 **`<数字前缀>.<账号标识>`**，在跟进计划 `step-create` 的 `senders` 中用 `/mailbox/sender-list` 的 **`_id`**（实测传 `name` 报错「发送者错误」）；发件昵称在单发用 **`senderName`**（传 `fromName` 被忽略），在群发 `/tasks/mass/add` 用 **`fromName`**。
- **返 ID 不可默认假定**：多数 `add` 类接口仅回 `{success: true}`（仅部分接口有已核回执，如 `/profile/product-add` 回 `{id}`、`/profile/inference-product-add` 回 `{_id, product_id, product_name}`、`/contacts/tags-add` 回 `{id}`、`/sequences/sequence-create` / `/sequences/step-create` 实测回 `{id}`、`/contacts/company/add` 实测回含 `_id` 完整公司对象），其余均按列表或查询接口反查确认。
- **验证字面值拼写**：服务端 `verify_status` 契约六态中未知态字面值为 **`"unkown"`**（少一个 `n`），脚本比对时以此为准。

### 3.2 `/refine/company-list` 筛选算子与跨库区分
- **AI 企业库 `/refine/company-list`**：`{"keyword":"...","current":1,"pageSize":10,"logic":"and","filters":[...],"sort":{},"filter":{"matchScore":[50,100]}}`（无关键词时 `filter:{}`，随包客户端校验 `pageSize` **1–10**）。契约注记称不认识的算子会被**静默丢弃**（常见误写对比：**`exclude` [非 `notInclude`] / `null` [非 `isNull`] / `beginWith` [非 `startWith`] / `regexp` [非 `regex`] / `neq` [非 `notEq`] / 不使用 `in`**）：
  - `select` 类（`country_code` 未知 `"unkown"`、`email_size` 仅 `include`/`exclude`）：带值多用 **`values`** 数组。
  - `text` 类：`include`、`exclude`、`beginWith`、`beginNotWith`、`endWith`、`endNotWith`、`regexp` 用 `values` 数组，`eq`、`neq` 用 `value`，`notNull`、`null` 无值。
  - `digit` / `money` / `percent` 类：`eq`、`neq`、`gte`、`lte`、`gt`、`lt` 用数值 `value`，`notNull`、`null` 无值（**无 `before`/`after`**）。
  - `date` / `dateTime` 类：`lt`、`gt`、`before`、`after`、`eq`、`neq` 用 `value`（`before`/`after` 传天数），`notNull`、`null` 无值（**无 `gte`/`lte`**）；`boolean` 类仅 `notNull`、`null`。
  - 动态可筛字典：`POST /views/view-fields` 传 `{"type": "companyDbSearch"}`。
- **领英库 `/search/linkedin-company-v2-list`**：国家字段为 **`company_code`**，走契约 `ES_OPERATORS`（`text` 仅 `include`/`all`/`exclude`/`notNull`/`null`，`select` 仅 `include`/`exclude`/`notNull`/`null`，`digit` 仅 `range`/`notNull`/`null`，`boolean` 仅 `notNull`/`null`，带值算子全部用 `values` 数组；本次样本对 `company_code` 传 `eq` 与无筛选基线一致）。
- **谷歌地图 `/search/map-data-list` & `/search/map-data-search`**：使用独立地图字段字典并复用通用 Mongo `OPERATORS`（`map-data-search` 传 8 键 `batchBody`：`viewId/selectOption/selectKeys/selectTotal/selectSort/filters/keyword/logic`），不套用领英 `ES_OPERATORS`。

---

## 四、单发配方、收信列表与缺参 500 预检

### 4.1 标准单发与已发送回读配方
- **`POST /mails/sendmail-add`**：
  ```json
  {
    "maid": "system",
    "sender": "<数字前缀>.<账号标识>",
    "to": "<收件邮箱>",
    "subject": "<邮件主题>",
    "html": "<p>正文</p>",
    "sendAtOnce": true,
    "single": true,
    "track": true
  }
  ```
  - `to` 使用字面尖括号（`"<a@b.com>"` 或 `"Name <a@b.com>"`），多人逗号连接并保持 `"single": true`；可选 `"senderName"`、`"replyTo"`；定时传 `"sendAtOnce": false` + `(now + 1s, now + 90d]` 整数毫秒 `"timeStart"`（改期用 `change-timer` 不清空昵称/回信邮箱；带 `id` 重调 `sendmail-add` 会清空未传项）；`sender` 从 `/mails/mails-list` 已发记录获取完整 `<数字前缀>.<标识>`。
  - **开工 8 项请求体自检清单**：① `maid`；② `sender`（完整 `<数字前缀>.<标识>`）；③ `to`（字面尖括号）；④ `subject`；⑤ `html`；⑥ `sendAtOnce`；⑦ `single: true`；⑧ `track`（可选 `senderName`/`replyTo` 一并核对）。
- **`POST /mails/mails-list`**：`{"current":1,"pageSize":10,"sort":{},"owners":[],"filter":{"maid":"system","parent":"/","boxName":"OUTBOX","keyword":""}}`（`boxName` 取 `INBOX`、`OUTBOX`、`Drafts`、`Deleted` 或 `Spam`，网络半截包最多退避重试 3 次，2s/5s/10s）。

### 4.2 跟进计划子列表及待核列表接口请求体对照（调用前核对参数，不拿服务端错误当探针）
- `/sequences/contact-list`（实测）：`{"seqId":"...","current":1,"pageSize":10,"filter":{},"sort":{"create_time":-1}}`
- `/sequences/activity-list`（实测）：`{"seqId":"...","current":1,"pageSize":10,"filter":{},"sort":{"createAt":-1}}`（**注意排序键 `createAt`，与另两口不同**）
- `/sequences/email-list`（实测）：`{"seqId":"...","current":1,"pageSize":10,"filter":{},"sort":{"create_time":-1}}`
- `/refine/task-list`（实测 `{current:1, pageSize:10}` 成功，支持可选 `filter/sort`）与 `/expenses/orders/show`（`PageQuery`，`filter/sort` 可选）：推荐统一带齐 `{"current":1,"pageSize":10,"filter":{},"sort":{}}`；`/record/task-list`（`ListQuery` 普查 `{}` 成功，契约限制 `pageSize <= 100`）按 CRM `ListQuery` 形状传 `{"current":1,"pageSize":10,"keyword":"","filters":[],"logic":"and","sort":{},"viewId":"all","filter":{}}`（三口专属筛选/排序字段待核，仍报错时不反复试探，按报错表转人工/网页核对）。

---

## 五、报错翻译表、`ai_hint` 处置与常见故障索引

### 5.1 平台常见报错原文翻译表
| 平台返回特征 | 真实原因 | 对应处置 |
|---|---|---|
| HTTP 500（`Internal Server Error` 无缺参提示） | 多为缺参易回 500 的接口（如序列三口等）漏传必填参数，或账号工作区不匹配 | 先按第 4.2 节核对必填并补齐再发一次；参数已齐仍 500 即停手，不原样硬闯，转对账或回网页 |
| HTTP 422（提示具体字段名/`selectTotal`/`pageSize`） | 正常参数校验拦截 | 按报错补齐或修正字段取值后重提交；不作故障上报 |
| HTTP 401/403 或 203（`access_denied` / 未授权） | 三类分流：① 接口未开放；② 凭据过期；③ 正式权限拒绝 | ① 小量查询/设置可走受限网页降级（禁批量发送/保存/群发）；② 回 `onboarding.md` 重走设备码授权；③ 原样停手汇报 |
| 买点数包 `/expenses/pay/order-create` 回 HTTP 500 | 下单接口服务端异常（可能未建单，亦可能响应丢失） | **不重复下单**；先只读查订单与余额确认后再按结论引导，未核清前不重复购买 |
| `success: true` 但回读无记录（假成功） | 上传附件误用 `store` 类别，或改公司误传 `{ids}` 致 `matchedCount=0` | 写操作以回读为准：附件重用 `--kind att` 并等 `/file/save-log`；改公司改用 `BaseParams` + `selectTotal` |
| 建自定义字段 `/fields/field/create` 回 500（`11000`） | 重复键类错误或间歇故障 | 先回读字段列表确认是否已建成；未建成仅换名重试一次，仍败即停 |
| 「该邮箱无法发送，请联系客服解锁发送」或 `RECIPIENT_REGION_BLOCKED` | 显式 `RECIPIENT_REGION_BLOCKED` 为国内反诈禁发；通用中文提示也可能源于 `sender` 缺数字前缀或发件身份停用 | 显式码即记拦截并停对该收件人发送（内贸白名单找 `bd@zhijixinxi.com`）；通用提示先核国内域、完整 `sender` 与账号身份状态 |
| 「发送对象地址格式错误」/「需要明确 sendAtOnce」 | `to` 未用 `<邮箱>` 尖括号，或漏传 `sendAtOnce` | 补全 `<邮箱>` 格式与显式布尔 `sendAtOnce` 并重过 8 项自检 |

### 5.2 接口引导信息 `ai_hint` 与 `code` 处置
- 部分接口返回 `code` 与 `ai_hint`（非报错）：收到后先核对当次操作真实状态（已成功者不重做/不撤销），后续同类批次按引导调整路线——`SMALL_BATCH_USE_SINGLE`（小批量改系统通道单发）、`SINGLE_VIA_BOUND_MAILBOX`（冷发回切系统通道，保留绑定邮箱给询盘跟进）；查看额度五分支 `ai_hint` 统一回 `references/leadgen.md` 第 1.2 节裁决。每次收到引导及是否改道（若用户要求原路需写明理由）记入日报第⑥段。

### 5.3 高频故障索引（KI-01 至 KI-12）
- **KI-01 安装或拉取被拦截**：见 `references/onboarding.md` 第六节三类分诊（权限开 8 开关 / 官源重拉 / 停步护旧）。
- **KI-02 授权码丢失或页面打不开**：优先云端浏览器直达 `api.laifaxin.com/authorize?user_code=...`，不先登录 `web.laifaxin.com`。
- **KI-03 搜不到客或扩池命中率低（含原 KI-07 单家相似口误用）**：核对是否误用 `/domain/similar-list` 或写错 `company_code`（应为 `country_code`）；替换推演前十家其余精准种子调 `/refine/company-list`，跑干后再放宽筛选（`references/leadgen.md` 第 2.2 节）。
- **KI-04 返回「该邮箱无法发送」或 `RECIPIENT_REGION_BLOCKED`**：见上表与 `references/sending.md` 第四节三步排查。
- **KI-05/06 退信与域名拒收**：灰名单（4xx/`greylist`）当轮停该收件域；发件域拦截（554）延后 24h 重试一次，日报不露平台 IP/域名/名单名（`references/sending.md` 第四节）。
- **KI-08 超时/结果不明与下单 500**：写操作结果不明或买点数包 `order-create` 报 500 时不盲目重提交，先只读核对状态/列表与订单记录（有 `sendId` 查 `send-status` + `mails-list`；无 `sendId` 仅查 `mails-list` 且空列表不作未发出证明）。
- **KI-09 网页敲模板误认产能上限**：群发与批量操作走 `laifaxin-agent` API，不在网页逐字敲或用浏览器代替授权。
- **KI-10 `/refine/company-list` HTTP 200 非 JSON**：全词同败且账号接口正常属网关瞬时波动，退避重试（1–2m 最多 2 次 + 10m 1 次），不改关键词、不重授权。
- **KI-11/12 业务反模式规避**：不跳过 AI 推演做原始库直拉；存在当日适用目标且尚有差额时，日报先报实发数而非用储备池或查看额度耗尽作头条。

---

## 六、R29 写操作禁自动重试清单
- 以下写操作遇超时、断连、HTTP 500 或结果不明时**暂停自动重提、保持停手**（同类写操作亦受本条约束；仅只读查询接口如 `POST /mails/mails-list` 断包可按 2s/5s/10s 最多退避重试 3 次）：
  - 发送与定时写操作：`POST /mails/sendmail-add`、`POST /mails/change-timer`、`POST /mails/cancel-timer`
  - 群发与跟进计划：`POST /tasks/mass/add`、`/tasks/mass/start`、`/tasks/mass/stop`、`/tasks/mass/delete`、`/sequences/sequence-create`、`/sequences/sequence-save`、`/sequences/sequence-active`、`/sequences/sequence-delete`、`/sequences/step-create`、`/sequences/step-save`、`/sequences/contact-add`、`/contacts/contacts/sequence-add`
  - 入库、标签、权益与禁发写操作：`/contacts/company/add`、`/contacts/company/save`、`/contacts/contact/add`、`/contacts/contact/save`、`/contacts/companies/save`、`/contacts/tags-add`、`/contacts/contacts/tags`、`/contacts/companies/tags`、`/profile/inference-product-add`、`/profile/inference-product-save`、`/benefits/refine-auto-charge`、`/expenses/give-get`、`/expenses/pay/order-create`、`/contacts/black/domain-save`、`/contacts/black/domains-save`、`/contacts/black/domains-update`、`/contacts/black/domains-delete`、`/contacts/companies-black`、`/contacts/contacts-black`
- 结果不明时先经只读接口对账（有 `sendId` 查 `/mails/sendmail-status`〔CLI `send-status`〕与 `/mails/mails-list`；无 `sendId` 查 `/mails/mails-list` / `/tasks/mass-info` 或列表回读，查无记录不作未发出证明），未核清前保持待核、不产生自动重提或新发送许可（见 `references/operations.md` 第 2.3 节）。
