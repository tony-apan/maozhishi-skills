<!-- 包内文件版本标识：laifaxin-leadgen v1.7.13 -->
# 官方 Agent 接口映射、调用法与排障速查（api-guide）

本文件给出来发信官方 Agent 客户端的 CLI 调用模板、按获客业务链路整理的精确端点映射、主键与字段防混用表、常见报错翻译及 R29 禁重提边界。全量 462 接口（含新邮件系统 `/mails-v2/*` 45 接口）完整参数与契约转换统一以独立官方包 `tony-apan/laifaxin-agent` 随包的 `SKILL.md`、`references/workflows.md`、`laifaxin/references/api-params.md`、`laifaxin/references/api-catalog.json`、`laifaxin/references/contracts/` 与 `laifaxin.py describe` 为基准真源。

---

## 一、CLI 调用模板与跨包协同

`$LFX` 指已装 `laifaxin` 技能的 `scripts/laifaxin.py` 路径（内部启用 `Accept-Encoding: gzip` 与 `Content-Length` 短读校验）。写参数前按需用 `catalog` / `describe` / `workflows.md` 核对契约，不猜接口、不直接把 TypeScript 契约表达式当 JSON。

1. **查看连接、Token 有效期与工作区**：`python3 "$LFX" status`（含 `authorized_workspace` 与 OAuth 凭据到期时间戳 `expires_at`）、`python3 "$LFX" workspaces`
2. **检索接口与查看契约**：`python3 "$LFX" catalog <关键词>`、`python3 "$LFX" describe /<模块>/<接口>`
3. **执行 API 请求（必带 `--execute`）**：`python3 "$LFX" request /<模块>/<接口> --body-file payload.json --execute`（或 `--body-file -` 读 stdin；GET 接口加 `--method GET`）。**省略 `--execute` 时仅本地预览请求，连只读查询都不会真正发送。**
4. **查询单发批次终态**：新邮件系统用 `python3 "$LFX" send-job-status <jobId> --wait 30`（终态 `sent`/`failed`/`uncertain`/`cancelled`）；旧版回退用 `python3 "$LFX" send-status <sendId> --wait 30`
5. **上传附件/图片/导入文件**：`python3 "$LFX" upload <本地文件> --kind att|img|store`（底层先调 `POST /file/get-auth` 取 STS 再直传 OSS 并调 `POST /file/save-log` 登记，登记成功方可用于正文、附件或导入；新邮件自有邮箱附件优先走 `POST /mails-v2/attachments/upload` 取 `userAttId`）。
- 配套官方客户端基线为 `laifaxin-agent v6.1.56`（仓库及单文件客户端校验见 `references/onboarding.md`）。

---

## 二、按业务链路分阶段精确端点路由（0 通配符）

| 业务阶段 | 推荐 API 端点（POST） | 关键说明与防错约束 |
|---|---|---|
| **1. 账号、查看额度与每月权益** | `/account/current`、`/benefits/refine-data`、`/benefits/refine-auto-charge`（`{"status": true\|false}`）、`/expenses/give-status`、`/expenses/give-get`（`{"type": "creditCount"\|"verifyCount"}`）、`/expenses/billing/show`（`{"current":1,"pageSize":20,"filter":{"source":"total"},"sort":{"create_time":-1}}`）、`/expenses/orders/show` | **双余额与双有效期拆分**：通用点数总余额看 `/account/current.creditCount`（`vipTime` 仅是会员到期）；OAuth 凭据到期 `expires_at` 与 `authorized_workspace` 看 `laifaxin.py status`；`/expenses/give-status` 的 `creditCount`/`verifyCount` 仅代表**每月赠送桶**（`null` 或 `0` 不代表总余额为零）。`refine-data` 实测规则为**按当日去重后的独立查询页次 `+1`**（新词/新页 `company-list` 无论 `pageSize=10` 或 `3` 均 `+1`、新域名 `/domain/base-info` `+1`；同条件同页重复、同域名复查、`/domain/similar-list` 及 HTTP 422 错均 **`+0`**）；超额自动扣点需先经用户同意开启 |
| **2. 产品档案与 AI 推演（H3 双写）** | `/profile/product-list`（`{current, pageSize, keyword, sort}`）、`/profile/product-add`、`/profile/product-save`、`/profile/product-delete`；`/profile/inference-product-list`（`{}` 返回扁平数组）、`/profile/inference-product-add`、`/profile/inference-product-details`（`{"product_id":"..."}`）、`/profile/inference-product-save`、`/profile/inference-product-delete`、`/profile/inference-segment-generate`、`/profile/inference-segment-list` | **两套产品 ID 严禁混用**：AI 评分用**产品档案 `id`**，推演与客群列表用**推演 `product_id`**（错传档案 `id` 调 `inference-segment-list` 返回 `[]`）。`product-add`/`product-save` 固定传 5 键（`product_name` / `main_business` / `core_value_proposition` / `excluded_customer_types` / `other_message`，空串占位）；**`/profile/inference-product-save` 服务端要求非空 `product_zh`、`product_en` 与 `product_desc_zh`**（缺即 422，`laifaxin-agent v6.1.56` 客户端已硬拦；先调 `inference-product-details` 取回后再保存：`{"product_id":"...","product_zh":"...","product_en":"...","product_desc_zh":"...","product_exclusions":"..."}`）；`inference-segment-generate`/`list` 传 `{"product_id":"..."}`（`generate` 返回 `{input_context, segments, thought_process}`，`list` 返回含 `query_en` 的客群数组）；**客群不可单删（`SEGMENT_LIMIT=100`，无 `segment-delete`）**，测试须建独立 `inference-product-add` 并测后 `/profile/inference-product-delete` 清理 |
| **3. AI 数据库扩池、背调、领英与地图** | `/refine/company-list`、`/refine/company-list-by-name`（`{"name":"..."}`）、`/refine/task-list`、`/domain/base-info`（`{"domain":"<域名或公司id>"}`，键名固定为 `domain`，传 `"id"` 回 422）、`/domain/resolve-domain-name`（`{"id":"..."}`）、`/domain/similar-list`（`{"domain":"..."}`）、`/clues/domain-email-list`（`{"domain":"<域名串>","current":1,"pageSize":10,"filter":{},"sort":{}}`）；领英 `/search/linkedin-company-v2-list`；地图 `/search/map-data-list`、`/search/map-data-search`；字典 `/views/views-list`、`/views/view-fields` | **AI 库 `/refine/company-list` 返回行主键为 `id`（非 `_id`），国家筛选键名用 `filters[].property: "country_code"`（错传 `"field"` 会被静默忽略，客户端已拦），`pageSize` 1–10**；排除 CN 示例见第 3.2 节；结果缺 `domain` 时补调 `/domain/base-info`（新域名耗 `+1` 查看额度、重复同域 `+0`）；单家邮箱线索查 `/clues/domain-email-list`（**`domain` 参数只认域名串〔如 `"giftpromotion.es"`〕，传公司 `id` 会静默回 `total: 0`**，区别于 `/domain/base-info` 兼容域名或公司 `id`；若遇上游偶发 500 见第 5 节）；`/domain/similar-list` 仅限单家参考，不用于批量扩池；领英走 `ES_OPERATORS`（`company_code`），地图走独立字段 + Mongo `OPERATORS`（8 键 `batchBody`） |
| **4. AI 评分（R16）** | 建任务四路按来源分流：`/clues/domain-rating-create`（单家域名，`{domain, productId}`）、`/refine/company-rating`（AI 库）、`/search/linkedin-company-rating`（领英，实测返回双层 `{success:true, data:{success:true, data:{taskId}}}`）、`/clues/rating-result-rating-again`（结果重评，`selectKeys` 传域名串）；管理 `/clues/rating-task-list`、`/clues/rating-task-info`、`/clues/rating-task-start`、`/clues/rating-task-stop`（`{"taskId":"..."}`）、`/clues/rating-task-abort`、`/clues/rating-task-delete`（`{"taskIds":[...]}`）；结果 `/clues/rating-result-list`（**必传 `taskId`**，`filter.scoreLevels` 可选、用于按分档过滤）、`/clues/rating-result-save-contacts`（`selectKeys` 传域名串）、`/clues/rating-result-save-black` | **四路均传产品档案 `id`（错传推演 `product_id` 报 422/「产品画像不存在」）**。`rating-task-info` 查任务进度（`/clues/rating-task-list` 仅作列表）；`rating-task-start` 启动 `waiting`/`paused` 任务（实测对已 `finished` 任务调用会短暂重触发 `running` 重跑，走缓存无额外扣点）；实测 `/clues/rating-task-stop`（`{"taskId":"..."}`）返回 `{"success":true}` 并把状态切为 `"paused"`（`paused` 任务删除前需先调 `rating-task-abort`，`abort` 的 `returnCount` 按暂停时尚未处理家数退点〔如前后两轮实测分别退 1 与 2〕，非固定值）；`/clues/rating-result-list` 缺 `taskId` 回 422（缺参提示可能中文化，见第 5.1 节）。实测 `/refine/company-rating` 与 `/search/linkedin-company-rating` 提交时先按 `selectTotal` 扣 `costCount`，完成时通过 **`returnCount` 退还被排除或无域名企业点数**（净扣可为 0 点） |
| **5. 已存检索、入库查重与字段回写** | `/contacts/company-search`、`/contacts/people-search`（只搜已存）；`/contacts/companies/show`、`/contacts/contacts/show`、`/contacts/company-info`（`{"id":"..."}`）、`/contacts/contact-info`（`{"cid":"..."}`）、`/contacts/email-info`（`{"email":"..."}`）；`/contacts/company/add`、`/contacts/company/save`、`/contacts/companies/save`、`/contacts/companies/delete`；`/contacts/contact/add`、`/contacts/contact/save`、`/contacts/contact/delete`；`/fields/company-fields`、`/fields/field-list`、`/fields/field-index-list` | 建前用 `companies/show` 按域名查重；建公司静态必填 `orgName`（命中国家映射时补写 `countryCode` + `company_country`，实测返回含 `_id` 完整对象）；建联系人可传 `c_id`（公司 `_id`）、实测只回 `{success:true}` 不回 `cid`，建后调 `contacts/show`（`email eq`、`pageSize: 10`）或 `people-search` 反查确认 `cid`；改/删联系人用 `cid`；批量改公司传完整 `BaseParams` 九键 + `changeField`/`changeType`/`changeValue`，非空手工 `short_description` 保留原值；批量删公司传 `BaseParams` + `deleteContacts: false` |
| **6. B8 复合标签与系统标签** | `/contacts/tags-list`（`{"type":"contacts"\|"company"\|"mail"}`）、`/contacts/tags-add`（`{"type":"contacts","name":"...","color":"#1677ff","parent":"0","description":""}`）、`/contacts/contacts/tags`、`/contacts/companies/tags`、`/settings/tags-delete`（`{"ids":[...],"type":"..."}`） | `tags-add` 实测返回 `{id}`；批量打/替换/删标签用完整 `BaseParams` 9 键（需填 `selectOption`，且 **`BaseParams.selectSort` 须传 `{}`，传 `null` 回 422**）+ `tagAction: "add"\|"replace"\|"del"` + `tagValues: [tagId...]`（`contacts` 传 `cid`，`companies` 传 `_id`） |
| **7. 邮箱验证（仅自有邮箱路线）** | `/contacts/contacts/verify` | `{selectAll:false, selectOption:"current", selectKeys:[cid...], selectSort:{}, selectTotal:n, filters:[], keyword:"", logic:"and", sort:{}}`（实测回 `{backendId}`，缺 ID 不视作提交完成；注：前后两轮不同 `cid`/公司实测返回同值 `backendId` `6ab50e44d0ae2e68cf9608c5`，疑似固定/派生值，后续核对，验证终态以 `verify_status` 回读为准）；异步落回 `verify_status` 六态：`"valid"`（可发）/ **`"invalid"`（剔除不发）** / **`"unkown"`（少 `n`，按未知可发）** / **`"full"`（邮箱满，暂不盲发，视作退信高风险跳过或单核）** / **`"waiting"`（验证中）** / **`""`（未验）**（注：`catch-all` 不属于 `verify_status` 枚举，需另从邮箱探测说明并自担退信风险；`waiting`/`""` 最多等待 5 分钟后按未知处理）；不用 `/tools/email-address-check` 代替 |
| **8. 智能跟进、群发任务与退订两路硬停** | 序列：`/sequences/sequence-list`、`/sequences/sequence-create`（`{"name":"...","channel":"system"}`）、`/sequences/sequence-details`（`{"id":"..."}`）、`/sequences/sequence-summary`（`{"id":"..."}`）、`/sequences/sequence-save`、`/sequences/sequence-active`、`/sequences/sequence-delete`、`/sequences/step-list`、`/sequences/step-create`、`/sequences/step-save`、`/sequences/contact-list`、`/sequences/activity-list`、`/sequences/email-list`、`/sequences/contact-add`、`/contacts/contacts/sequence-add`、**`/sequences/contacts-status-change`**；群发：`/tasks/get-mass-config`、`/tasks/mass-count`、`/tasks/mass/add`、`/tasks/mass-info`（`{"gtid":"..."}`）、`/tasks/mass/start`、`/tasks/mass/stop`、`/tasks/mass/delete`、`/tasks/mass/drop`；任务统计：`/marketing/tasks/show`、`/marketing/tasks/show-count`、`/marketing/task-details`（`{"gtid":"..."}`）、`/marketing/task-logs` | 指定加人调 `/contacts/contacts/sequence-add`（**`seqIds` 为数组**，传单数 `seqId` 回 422）；整批加调 `/sequences/contact-add`（`total` 恒 0 看 `add`）；`step-create` 示例：`{"seqId":"...","type":"auto_email","template_ids":["..."],"senders":["<_id>"],"step":1,"wait_mode":"minute","wait_time":0}`（**`template_ids` 必填**，`senders` 传 `/mailbox/sender-list` 的 `_id`）。**退订/回复按联系人移出或停发调 `/sequences/contacts-status-change`**：`{"seqId":"...","current":1,"pageSize":10,"selectKeys":[cid],"selectOption":"current","selectTotal":1,"filter":{},"sort":{"create_time":-1},"status":"delete"\|"finished"\|"paused"\|"active"}`（**实测 `current` 与 `pageSize` 必填**；对已提交但无法单人撤回的群发任务，按「已本地停排 / 序列已撤 / 未发定时已撤 / 已提交群发不能单人撤回」逐项报告）；`/sequences/contact-list` 传 `filter:{}` 返回 **`active + not_sent + paused + finished`** 全部未移出成员，按状态筛时 `filter.status` 需为数组；`mass-count.mode` 与 `sequence-create.channel` 需为字符串；`/tasks/mass/add` 禁传 `sendAtOnce:false + timeStart:0`（client 校验未来 `(now+1s, now+90d]` 毫秒；实测返回 `{success:true}` 建立 `status:"schedule"` 计划任务，`/tasks/mass-info` 回 67 键配置与统计；`/tasks/mass/delete` 移入 `recycle` 回收站，彻底删除用 `/tasks/mass/drop`），`limitNum:0` 表不限量、`match`/`exclude` 为数组、`task-logs` 把 `gtid`/`status` 放 `filter` 内 |
| **9. 单发、定时、收信、上传与追踪** | **优先新邮件系统 `/mails-v2/*`**（45 口，契约见 `mail-v2.ts`）：`/mails-v2/accounts`、`/mails-v2/list`、`/mails-v2/search-facets`、`/mails-v2/detail`、`/mails-v2/send`、`/mails-v2/send-jobs`、`/mails-v2/send-job-status`（CLI `send-job-status`）、`/mails-v2/send-job-cancel`、`/mails-v2/send-job-retry`、`/mails-v2/action`、`/mails-v2/batch-job`、`/mails-v2/batch-job-status`、`/mails-v2/drafts`、`/mails-v2/draft-save`、`/mails-v2/attachments`、`/mails-v2/attachments/upload`、`/mails-v2/tracking`、`/mails-v2/stats`、`/mails-v2/stats/omnichannel`；**旧版兼容回退**：`/mails/sendmail-add`、`/mails/sendmail-status`（CLI `send-status`）、`/mails/mails-list`、`/mails/mail-open`、`/mails/change-timer`、`/mails/cancel-timer`、`/mails/mails-delete`、`/mails/track-info`；**共用模块**：`/mailbox/sender-list`、`/mails/accounts-list`、`/mailbox/templates-list`、`/mailbox/snippets-list`、`/file/get-auth`、`/file/save-log` | **优先调用 `/mails-v2/*`**（仅在目标站点应用授权尚未放行 `/mails-v2/*` 回 403/404、或系统邮箱需附带旧版附件时回退 `/mails/*`）。`/mails-v2/*` 分页键一律用 **`page`**（客户端已硬拦误传 `current`）；`/mails-v2/detail` 默认 `markSeen: true` 会标已读（只读核对请传 `markSeen: false`、`bodyMode: "inline"`）；`/mails-v2/send` 推荐传 `sendSource: "ai_api"` 与 `clientRequestId`，`separate: true`（≤50 人）与 `cc`/`bcc` 互斥，`scheduledAt` 限未来 1 分钟–30 天，`maid: "system"` 暂不支持附件且仍禁发国内邮箱，`uncertain` 态严禁未经用户确认擅自传 `confirmUncertain: true` 重试；小批量 1–500 封用 `/mails-v2/action`（`mailIds` 数组），大批量按条件用 `/mails-v2/batch-job`（客户端已硬拦旧版 `MailScope` 键）。旧版回退仍守：**不用 `/mails/mail-save` 带 `timeStart` 当定时发信用**、`/mails/mail-open` 标已读、`/mails/mails-list` `filter.parent` 传 `""`；新号 0 已发调 `POST /mailbox/sender-list`（`{"current":1,"pageSize":20,"filter":{},"sort":{}}`）取完整 `name` 与 `_id`；`templates-list` 传 `pageSize:100, filter:{}, sort:{_id:1}, owner:"everyone"` |
| **10. 永久禁发名单（⑪）** | 全局 `/contacts/black/domains-list`、`/contacts/black/domains-count`、`/contacts/black/domains-save`、`/contacts/black/domain-save`、`/contacts/black/domains-update`、`/contacts/black/domains-delete`；业务面 `/contacts/companies-black`、`/contacts/contacts-black`、**`/mails/mails-address-black`（`MailScope`）** | 全局新增走 `domains-save`（`{"domains":[...],"types":["send"\|"search"],"comment":""}`，回 `{saved}`）；`domain-save` 仅作按 `_id` 更新（缺 `_id` 静默不建行，**`laifaxin-agent v6.1.56` 客户端已硬拦缺失 `_id`**）；**`domains-update`/`domains-delete` `selectKeys` 传记录 `_id`（传域名触发 500，客户端已拦）**。公司/联系人拉黑传 `BaseParams` 去 `selectAll` 8 键 + `blackAction`（`"add"\|"delete"`）+ `blackTypes` + `blackComment`；**`/mails/mails-address-black` 单独使用 `MailScope`（`{"ids":[...],"filter":{...},"owners":[],"selectOption":"current"\|"all","blackAction":"add"\|"delete","blackTypes":["send"],"blackComment":""}`；`laifaxin-agent v6.1.56` 客户端已硬拦 `front`/`selectAll`/`selectTotal`、非法 `blackAction` 与空 `ids`；仅对含真实 `From`/`Return-Path` 的 `INBOX` 收件生效〔`OUTBOX` 自发信无发件字段不写行〕，写入 `customerBlackDomain` `/contacts/black/domains-list`〔非 `mailBlacklist`〕的 `From`＋`Return-Path` 完整邮箱串，核对须传 `"keyword": "<发件完整邮箱>"` 精确反查，`blackAction:"delete"` 可清除）** |

---

## 三、主键、字段名与跨库算子防混用表

### 3.1 高频字段与返 ID 防呆对照
- **主键/字段名**：建公司 `/contacts/company/add` 静态必填 **`orgName`**（命中国家表时补写 **`countryCode`** + `company_country`，非 `name`/`country_code`）；单改公司 `/contacts/company/save` 用 **`id`**（公司 `_id`）；批量改 `/contacts/companies/save` 及其他批操作按完整 **`BaseParams` 九键**（含 `selectOption`、`selectTotal`、`filters` 数组等，且 **`BaseParams.selectSort` 须传 `{}`，传 `null` 回 422**）+ `changeField`/`changeType`/`changeValue` 组包（公司系统注册表无 `remark`，写自定义字段前须经授权，不擅自调用 `/fields/field/create` 改表结构）；查重 `companies/show` 与 `contacts/show` 随包客户端注入 **`viewId: "all"`**、联系人精确反查示例用 **`pageSize: 10`**（两口越界边界待核）；建联系人 `contact/add` 关联公司用 **`c_id`**（单账号实测不回 `cid`，需反查 `contacts/show` 或 `people-search`）；改联系人 `contact/save` 用 **`cid`**（写入后回读确认）；推演 `inference-*` 用 **`product_id`**；单家域名评分 `/clues/domain-rating-create` 用 **`productId`**（驼峰）。
- **双轨命名陷阱**：发件人标识在单发 `sendmail-add` 中用 **`<数字前缀>.<账号标识>`**，在跟进计划 `step-create` 的 `senders` 中用 `/mailbox/sender-list` 的 **`_id`**（实测传 `name` 报错「发送者错误」）；发件昵称在单发用 **`senderName`**（传 `fromName` 被忽略），在群发 `/tasks/mass/add` 用 **`fromName`**。
- **返 ID 不可默认假定**：多数 `add` 类接口仅回 `{success: true}`（仅部分接口有已核回执，如 `/profile/product-add` 回 `{id}`、`/profile/inference-product-add` 回 `{_id, product_id, product_name}`、`/contacts/tags-add` 回 `{id}`、`/sequences/sequence-create` / `/sequences/step-create` 实测回 `{id}`、`/contacts/company/add` 实测回含 `_id` 完整公司对象），其余均按列表或查询接口反查确认。
- **验证字面值拼写**：服务端 `verify_status` 契约六态中未知态字面值为 **`"unkown"`**（少一个 `n`），脚本比对时以此为准。

### 3.2 `/refine/company-list` 筛选算子与跨库区分
- **AI 企业库 `/refine/company-list`（最小可跑排除 CN 示例）**：
  ```json
  {
    "keyword": "custom promotional gift supplier",
    "current": 1,
    "pageSize": 10,
    "logic": "and",
    "filters": [{"property": "country_code", "operator": "exclude", "values": ["CN", "TW", "HK", "MO"], "valueType": "select"}],
    "sort": {},
    "filter": {"matchScore": [50, 100]}
  }
  ```
  - 无关键词时 `filter:{}`，随包客户端校验 `pageSize` **1–10**；返回行主键为 **`id`**（非 `_id`）。`filters` 条件元素字段键名用 **`property`**（误写 `"field"` 会被服务端静默忽略，客户端已硬拦）。不认识的算子会被静默丢弃（常见误写对比：**`exclude` [非 `notInclude`] / `null` [非 `isNull`] / `beginWith` [非 `startWith`] / `regexp` [非 `regex`] / `neq` [非 `notEq`] / 不使用 `in`**）：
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
- **优先：`POST /mails-v2/send`（新邮件系统，异步入队返回 `jobId`）**：
  ```json
  {
    "maid": "system",
    "to": ["zhangsan@example.com"],
    "subject": "<邮件主题>",
    "html": "<p>正文</p>",
    "sendSource": "ai_api",
    "clientRequestId": "lfx-20261227-001"
  }
  ```
  - 支持 `to`/`cc`/`bcc` 字符串数组（无需强制尖括号）、`sender`（系统邮箱别名取自 `/mailbox/sender-list`）、`senderName`/`replyTo`、`scheduledAt`（未来 1 分钟–30 天 ISO 8601 或毫秒时间戳）、`separate: true`（≤50 人且与 `cc`/`bcc` 互斥）；入队后用 `python3 "$LFX" send-job-status <jobId> --wait 30` 轮询终态；已发送/收件回读用 `POST /mails-v2/list`（分页键 **`page`**/`pageSize`，支持 `cursor`），查看正文传 `{"mailId":"...","markSeen":false,"bodyMode":"inline"}` 调 `POST /mails-v2/detail`。
- **兼容回退：`POST /mails/sendmail-add`（仅当站点未放行 `/mails-v2/*` 回 403/404 或系统邮箱需附带旧版附件时使用）**：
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
  - `to` 使用字面尖括号（`"<a@b.com>"` 或 `"Name <a@b.com>"`），多人逗号连接并保持 `"single": true`；可选 `"senderName"`、`"replyTo"`；定时传 `"sendAtOnce": false` + `(now + 1s, now + 90d]` 整数毫秒 `"timeStart"`（改期用 `change-timer` 不清空昵称/回信邮箱；带 `id` 重调 `sendmail-add` 会清空未传项）；**`sender` 从 `POST /mailbox/sender-list`（`{"current":1,"pageSize":20,"filter":{},"sort":{}}`）获取完整 `<数字前缀>.<标识>`（新号 0 已发也可用）**，亦可在 `/mails/mails-list` 已发记录核对。
  - **开工 8 项请求体自检清单**：① `maid`；② `sender`（完整 `<数字前缀>.<标识>`）；③ `to`（字面尖括号）；④ `subject`；⑤ `html`；⑥ `sendAtOnce`；⑦ `single: true`；⑧ `track`（可选 `senderName`/`replyTo` 一并核对）。
- **`POST /mails/mails-list`**：`{"current":1,"pageSize":10,"sort":{},"owners":[],"filter":{"maid":"system","parent":"","boxName":"OUTBOX","keyword":""}}`（**`parent` 固定传空串 `""`**，匹配 `/mails/accounts-list` 子节点，避免传 `"/"` 引起 524 与跨箱混出；`boxName` 取 `INBOX`、`OUTBOX`、`Drafts`、`Deleted` 或 `Spam`，网络半截包最多退避重试 3 次，2s/5s/10s）。

### 4.2 跟进计划子列表及待核列表接口请求体对照（调用前核对参数，不拿服务端错误当探针）
- `/sequences/contact-list`（实测）：`{"seqId":"...","current":1,"pageSize":10,"filter":{},"sort":{"create_time":-1}}`（`filter:{}` 返回 `active + not_sent + paused + finished` 总数；按状态筛时 `filter.status` 传数组如 `["active"]`）
- `/sequences/activity-list`（实测）：`{"seqId":"...","current":1,"pageSize":10,"filter":{},"sort":{"createAt":-1}}`（**注意排序键 `createAt`，与另两口不同**）
- `/sequences/email-list`（实测）：`{"seqId":"...","current":1,"pageSize":10,"filter":{},"sort":{"create_time":-1}}`
- `/refine/task-list`（实测 `{current:1, pageSize:10}` 成功，支持可选 `filter/sort`）与 `/expenses/orders/show`（`PageQuery`，`filter/sort` 可选）：推荐统一带齐 `{"current":1,"pageSize":10,"filter":{},"sort":{}}`；`/record/task-list`（`ListQuery` 普查 `{}` 成功，契约限制 `pageSize <= 100`）按 CRM `ListQuery` 形状传 `{"current":1,"pageSize":10,"keyword":"","filters":[],"logic":"and","sort":{},"viewId":"all","filter":{}}`（三口专属筛选/排序字段待核，仍报错时不反复试探，按报错表转人工/网页核对）。

---

## 五、报错翻译表、`ai_hint` 处置与常见故障索引

### 5.1 平台常见报错原文翻译表
| 平台返回特征 | 真实原因 | 对应处置 |
|---|---|---|
| HTTP 500（`Internal Server Error` 无缺参提示） | 多为缺参易回 500 的接口、黑名单删改误传域名、或上游下游接口（如 `/clues/domain-email-list`）间歇故障 | **先判读/写与 R29（写操作不直接重试）**：写操作结果不明先查列表/状态对账，不自动重提；只读且疑缺参/错键的接口（如 `domains-update` 确认 `_id`、序列三口确认参数）补齐正确字段后再查一次，仍 500 即停手转对账或网页 |
| HTTP 422（提示具体字段名/`selectTotal`/`pageSize`，缺参文案可能中文化为 `"是必须的"` 或英文 `"is required"`） | 参数校验拦截（如缺 `product_zh`/`product_en`/`taskId`/`domain`/`name`/`template_ids`/`current`、`mode` 或 `channel` 非字符串、或 `BaseParams.selectSort` 传 `null`；实测 `/domain/base-info`、`/clues/rating-result-list`、`/file/save-log` 等服务端缺参提示已中文化为 `"<字段>" 是必须的`，HTTP 422 拒绝行为不变） | **先判读/写与 R29，且按 HTTP 422 与字段名判定而非英文原文 `"is required"` 断言**：只读或明确在服务端校验层即被拒绝的请求可按提示修正后重发；若写操作是否提交存在疑点（或并发超时交叠），先经只读接口回查状态再决定 |
| HTTP 401/403 或 203（`access_denied` / 未授权） | 三类分流：① 接口未开放；② 凭据过期；③ 正式权限拒绝 | ① 小量查询/设置可走受限网页降级（禁批量发送/保存/群发）；② 回 `onboarding.md` 重走设备码授权；③ 原样停手汇报 |
| 买点数包 `/expenses/pay/order-create` 回 HTTP 500 | 下单接口服务端异常（可能未建单，亦可能响应丢失） | **不重复下单**；先只读查订单与余额确认后再按结论引导，未核清前不重复购买 |
| `success: true` 但回读无记录（假成功） | 上传附件误用 `store` 类别，或改公司误传 `{ids}` 致 `matchedCount=0` | 写操作以回读为准：附件重用 `--kind att` 并等 `/file/save-log`；改公司改用 `BaseParams` + `selectTotal` |
| 建自定义字段 `/fields/field/create` 回 500（`11000`） | 重复键类错误或间歇故障 | 先回读字段列表确认是否已建成；未建成仅换名重试一次，仍败即停 |
| 「该邮箱无法发送，请联系客服解锁发送」或 `RECIPIENT_REGION_BLOCKED` / `DOMESTIC_RECIPIENT_BLOCKED` | 显式 `RECIPIENT_REGION_BLOCKED`（旧版）或 `DOMESTIC_RECIPIENT_BLOCKED`（新邮件 V2）均为国内反诈禁发；通用中文提示也可能源于 `sender` 缺数字前缀或发件身份停用 | 显式码即记拦截并停对该收件人发送（内贸白名单找 `bd@zhijixinxi.com`）；通用提示先核国内域、完整 `sender` 与账号身份状态 |
| `SYSTEM_MAILBOX_ATTACHMENT_UNSUPPORTED`（新邮件 V2） | 系统邮箱（`maid: "system"`）在 `/mails-v2/send` 下暂不支持附带附件 | 带附件发送请切换已绑定的自有邮箱（经 `/mails-v2/attachments/upload` 取 `userAttId`），或按业务需要回退旧版流程 |
| 「发送对象地址格式错误」/「需要明确 sendAtOnce」 | `to` 未用 `<邮箱>` 尖括号，或漏传 `sendAtOnce` | 补全 `<邮箱>` 格式与显式布尔 `sendAtOnce` 并重过 8 项自检 |

### 5.2 接口引导信息 `ai_hint` 与 `code` 处置
- 部分接口返回 `code` 与 `ai_hint`（非报错）：收到后先核对当次操作真实状态（已成功者不重做/不撤销），后续同类批次按引导调整路线——`SMALL_BATCH_USE_SINGLE`（小批量改系统通道单发）、`SINGLE_VIA_BOUND_MAILBOX`（冷发回切系统通道，保留绑定邮箱给询盘跟进）；查看额度五分支 `ai_hint` 统一回 `references/leadgen.md` 第 1.2 节裁决。每次收到引导及是否改道（若用户要求原路需写明理由）记入日报第⑥段。

### 5.3 高频故障索引（KI-01 至 KI-12）
- **KI-01 安装或拉取被拦截**：见 `references/onboarding.md` 第六节三类分诊（权限开 8 开关 / 官源重拉 / 停步护旧）。
- **KI-02 授权码丢失或页面打不开**：优先云端浏览器直达 `api.laifaxin.com/authorize?user_code=...`，不先登录 `web.laifaxin.com`。
- **KI-03 搜不到客或扩池命中率低（含原 KI-07 单家相似口误用）**：核对是否误用 `/domain/similar-list` 或写错 `company_code`（应为 `country_code`）；替换推演前十家其余精准种子调 `/refine/company-list`，跑干后再放宽筛选（`references/leadgen.md` 第 2.2 节）。
- **KI-04 返回「该邮箱无法发送」或 `RECIPIENT_REGION_BLOCKED`**：见上表与 `references/sending.md` 第四节三步排查。
- **KI-05/06 退信与域名拒收**：灰名单（4xx/`greylist`）当轮停该收件域；发件域拦截（554）延后 24h 重试一次，日报不露平台 IP/域名/名单名（`references/sending.md` 第四节）。
- **KI-08 超时/结果不明与下单 500**：写操作结果不明或买点数包 `order-create` 报 500 时不盲目重提交，先只读核对状态/列表与订单记录（新邮件有 `jobId` 查 `send-job-status` + `/mails-v2/list`，`uncertain` 态禁擅自 `confirmUncertain: true`；旧版有 `sendId` 查 `send-status` + `mails-list`；无 ID 仅查列表且空列表不作未发出证明）。
- **KI-09 网页敲模板误认产能上限**：群发与批量操作走 `laifaxin-agent` API，不在网页逐字敲或用浏览器代替授权。
- **KI-10 `/refine/company-list` HTTP 200 非 JSON**：全词同败且账号接口正常属网关瞬时波动，退避重试（1–2m 最多 2 次 + 10m 1 次），不改关键词、不重授权。
- **KI-11/12 业务反模式规避**：不跳过 AI 推演做原始库直拉；存在当日适用目标且尚有差额时，日报先报实发数而非用储备池或查看额度耗尽作头条。

---

## 六、R29 写操作禁自动重试清单
- 以下写操作遇超时、断连、HTTP 500、HTTP 422 结果存疑或回包丢失时**暂停自动重提、保持停手**（同类写操作亦受本条约束；仅只读查询接口如 `POST /mails/mails-list` 断包可按 2s/5s/10s 最多退避重试 3 次）：
  - 发送与定时写操作：`POST /mails-v2/send`、`POST /mails-v2/send-job-cancel`、`POST /mails-v2/send-job-retry`、`POST /mails-v2/action`、`POST /mails-v2/batch-job`、`POST /mails-v2/account-add`、`POST /mails-v2/account-save`、`POST /mails-v2/account-delete`；旧版 `POST /mails/sendmail-add`、`POST /mails/change-timer`、`POST /mails/cancel-timer`
  - 群发与跟进计划：`POST /tasks/mass/add`、`/tasks/mass/start`、`/tasks/mass/stop`、`/tasks/mass/delete`、`/sequences/sequence-create`、`/sequences/sequence-save`、`/sequences/sequence-active`、`/sequences/sequence-delete`、`/sequences/step-create`、`/sequences/step-save`、`/sequences/contact-add`、`/sequences/contacts-status-change`、`/contacts/contacts/sequence-add`
  - 入库、标签、权益与禁发写操作：`/contacts/company/add`、`/contacts/company/save`、`/contacts/companies/delete`、`/contacts/contact/add`、`/contacts/contact/save`、`/contacts/contact/delete`、`/contacts/companies/save`、`/contacts/tags-add`、`/contacts/contacts/tags`、`/contacts/companies/tags`、`/profile/inference-product-add`、`/profile/inference-product-save`、`/benefits/refine-auto-charge`、`/expenses/give-get`、`/expenses/pay/order-create`、`/contacts/black/domain-save`、`/contacts/black/domains-save`、`/contacts/black/domains-update`、`/contacts/black/domains-delete`、`/contacts/companies-black`、`/contacts/contacts-black`、`/mails/mails-address-black`
- 结果不明时按四类唯一 ID 分开只读对账：**新邮件单发有 `jobId`** 查 `send-job-status` + `/mails-v2/list`（`uncertain` 态严禁未经用户确认擅自传 `confirmUncertain: true` 重试）；**旧版即时单发有 `sendId`** 查 `send-status` + `/mails/mails-list`（`parent:""`, `OUTBOX`）；**定时单发有草稿 `id`** 查 `/mails/mails-list`（`parent:""`, `Drafts`/`OUTBOX`）或 `mail-open`；**群发任务有 `gtid`** 查 `/tasks/mass-info`（`{"gtid":"..."}`）与 `/marketing/tasks/show`；**序列/建档/黑名单** 查对应 `*-list`/`show`（查无记录不作未生效证明），未核清前保持待核、不产生自动重提或新发送许可（见 `references/operations.md` 第 2.3 节）。
