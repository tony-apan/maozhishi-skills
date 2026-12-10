<!-- 包内文件版本标识：laifaxin-leadgen v1.7.1 -->
# 官方 Agent 接口映射、参数契约与排障速查（api-guide）

本文件汇总来发信官方 Agent 客户端接口调用契约、必填字段护栏、单发/群发/改字段标准配方及常见故障索引（原 agent-channel + api-params-excerpt + known-issues 精编）。

---

## 一、核心端点与职责划分

| 业务动作 | 推荐 API 端点（POST） | 关键说明与防错约束 |
|---|---|---|
| 账号与额度三查 | `/account/current`、`/benefits/refine-data`、`/expenses/give-status`、`/expenses/billing/show` | 余额优先采信 `/expenses/give-status` 分桶读数；流水查询须带 `filter:{source:'total'}` |
| AI 推演与产品档案 | `/profile/inference-product-add`、`/profile/inference-segment-generate`、`/profile/inference-segment-list`；`/profile/product-list`、`/profile/product-add`、`/profile/product-save`、`/profile/product-delete` | 建品 `-2` 点仅一次前置；生成客群 `-2` 点；仅 `product-add`/`inference-product-add` 返回 ID，其余 `add` 类接口需从列表接口回读 ID |
| **AI 数据库扩池与查重** | `/refine/company-list`、`/refine/company-list-by-name`、`/domain/base-info`、`/domain/resolve-domain-name` | **`/refine/company-list` 必须用 `country_code` 作国家筛选，严禁混用领英库字段 `company_code`**；返回结果无 `domain` 时补调 `/domain/base-info`；`/domain/similar-list` 仅限单家零星参考，禁止替代 `/refine/company-list` 批量找客 |
| 已存客户检索与入库 | `/contacts/company-search`、`/contacts/people-search`（只搜已存）；`/contacts/company/add`、`/contacts/company/save`、`/contacts/contact/add`、`/contacts/contact/save`、`/contacts/companies/show` | `company/add` 不按域名自动去重，新建前须用 `companies/show` 按域名查存；`contact/add` 必带 `c_id`，撞重后通过 `contacts/show` 取 `cid` 调 `contact/save` 补挂关联（注意 `name` 在 `contact/save` 不生效，改名回网页） |
| 批量改字段 | `/contacts/companies/save` | 参数必须带 `{selectAll:false, selectKeys:[id], selectSort:{}, selectTotal:1, changeField, changeType:"renew", changeValue}`；缺 `selectTotal` 报 422；`companies` 无系统 `remark` 字段，非空手工 `short_description` 保留原值不发更新（提炼稿另记），仅空简介才写入 |
| 邮箱验证（仅自有邮箱） | `/contacts/contacts/verify` | `{selectAll:false, selectKeys:[cid...], selectSort:{}, selectTotal:n}`，结果异步落回联系人 `verify_status`；禁用 `/tools/email-address-check` 代替验证（只验格式） |
| 智能跟进与群发任务 | `/sequences/*`；`/tasks/mass-count`、`/tasks/mass/add`、`/tasks/mass-info`、`/tasks/mass/start`、`/tasks/mass/stop`、`/tasks/mass/delete` | 跟进加指定人用 `/contacts/contacts/sequence-add`，按标签整批用 `/sequences/contact-add`；**`/tasks/mass/add` 禁传 `sendAtOnce:false + timeStart:0`**（否则服务端立刻置为 `running` 实发），定时必须传未来毫秒时间戳并在提交后立即回读 `/tasks/mass-info` |
| 单发/定时/回读追踪 | `/mails/sendmail-add`、`/mails/mails-list`、`/mails/sendmail-status`（CLI `send-status`）、`/mails/change-timer`、`/mails/cancel-timer`、`/mails/track-info`、`/mailbox/sender-list` | **禁止用 `/mails/mail-save` 带 `timeStart` 充当定时发送**（到点不发）；`track-info` 的 `sid` 取已发记录的 `ssid` 字段 |
| 模板/签名/标签/禁发 | `/mailbox/templates-list`（必带 `sort:{_id:1}, owner:"everyone"`）；`/contacts/black/*`、`/contacts/companies-black` | 查看 `/marketing/task-logs` 时 `gtid` 放在 `filter` 内，且 `status` 传具体枚举值（不传 `"all"`） |

---

## 二、`/refine/company-list` 筛选算子与 `sendmail-add` 配方

### 2.1 公司搜索 `filters` 关键约束（不识别的算子会被后端静默忽略）
- 请求体：`{"keyword": "...", "current": 1, "pageSize": 10, "logic": "and", "filters": [...], "sort": {}, "filter": {"matchScore": [50, 100]}}`（无关键词时 `filter: {}`）。
- 仅使用合法算子（常见误写对比：**`exclude` [非 `notInclude`] / `null` [非 `isNull`] / `beginWith` [非 `startWith`] / `regexp` [非 `regex`] / `neq` [非 `notEq`] / 不使用 `in`**）：
  - `select` 类（如 `country_code` ISO 二字码，未知为 `"unkown"`；`email_size` 如 `["1-10","11-50"]` 仅支持 `include` 与 `exclude`）：多值用 **`values`** 数组。
  - `text` 类：`include`、`exclude`、`beginWith`、`endWith`、`regexp` 用 `values` 数组，`eq` 与 `neq` 用 `value`。
  - `digit` 与 `date` 类：`eq`、`neq`、`gte`、`lte`、`gt`、`lt`、`before`、`after`（`before` 与 `after` 传天数）用数值 `value`。
- 获取动态可筛字典：`POST /views/view-fields` 传 `{"type": "companyDbSearch"}`。
- 配套客户端基线：`laifaxin-agent v6.1.49`（`tony-apan/laifaxin-agent`）；按已装版本用 `catalog` 定位、`describe` 查看接口，全量接口与请求转换见该仓 `laifaxin/references/api-params.md`、`laifaxin/references/api-catalog.json` 与 `laifaxin/references/contracts/`（目录中的 TypeScript 请求表达式不可直接作 JSON 使用）。

### 2.2 标准单发与已发送回读配方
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
  - `to` 字段使用尖括号格式（`"<a@b.com>"` 或 `"Name <a@b.com>"`），多人按英文逗号连接；多人发信传 `"single": true`；可选 `"senderName"`（昵称，不用 `fromName`）与 `"replyTo"`；定时时传 `"sendAtOnce": false` + `(now + 1s, now + 90d]` 整数毫秒 `"timeStart"`（通过 `change-timer` 改期不清空昵称/回信邮箱，而带 `id` 重调 `sendmail-add` 会清空未传项）。
  - `sender` 从 `/mails/mails-list` 已发记录获取完整 `<前缀>.<标识>`（缺 prefixes 直接填 `name` 会触发地区或发送拒收报错）。
  - **开工 8 项请求体自检清单**（每批首封提交前逐项核对）：① `maid`（`"system"` 或 `/mails/accounts-list` 对应行）；② `sender`（完整 `<数字前缀>.<标识>`）；③ `to`（字面尖括号 `"<邮箱>"` 或 `"名 <邮箱>"`）；④ `subject`（非空且与定稿一致）；⑤ `html`（合法 `<p>`/`<br>` HTML 排版）；⑥ `sendAtOnce`（显式布尔值）；⑦ `single: true`；⑧ `track`（显式布尔值，按批配置；可选 `senderName`/`replyTo` 一并核对）。
- **`POST /mails/mails-list`**：必带 `{"current":1,"pageSize":10,"sort":{},"owners":[],"filter":{"maid":"system","parent":"/","boxName":"OUTBOX","keyword":""}}`（`boxName` 取 `INBOX`、`OUTBOX`、`Drafts`、`Deleted` 或 `Spam`，遇网络半截包最多退避重试 3 次，2s/5s/10s）。

---

## 三、缺参 500 预检、报错翻译与常见故障索引

### 3.1 六个常见缺参即回 500 的列表接口
调用前在本地核验必填参数齐备再发，不拿 500 当探针：`/sequences/contact-list`、`/sequences/activity-list`（注意 `sort` 用 `{"createAt": -1}`，另外两口用 `{"create_time": -1}`）、`/sequences/email-list`（需带 `seqId, current, pageSize, filter:{}, sort`）；以及 `/refine/task-list`、`/expenses/orders/show`、`/record/task-list`（统一带 `filter:{}, sort:{}, current, pageSize`）。

### 3.2 高频故障索引（KI-01 至 KI-12 快速定位）
- **KI-01 安装或拉取被拦截**：见 `references/onboarding.md` 第六节三类分诊（权限开 8 开关 / 官源重拉 / 停步护旧）。
- **KI-02 授权码丢失或页面打不开**：优先云端浏览器直达 `api.laifaxin.com/authorize?user_code=...`，不先登录 `web.laifaxin.com`。
- **KI-03 搜不到客或扩池命中率低（含原 KI-07 单家相似口误用）**：先检查是否误用 `/domain/similar-list` 或写错 `company_code`（应用 `country_code`）；替换推演前十家其余精准种子调 `/refine/company-list`，跑干后再放宽筛选（`references/leadgen.md` 第 2.2 节）。
- **KI-04 返回「该邮箱无法发送」或 `RECIPIENT_REGION_BLOCKED`**：国内邮箱/`.com.cn` 反诈禁发，确需内贸联系 `bd@zhijixinxi.com` 申请白名单；仅通用报错时核对完整 `sender` 与非国内邮箱对照。
- **KI-05/06 退信与域名拒收**：灰名单（4xx/`greylist`）当轮停该收件域；发件域拦截（554）延后 24h 重试一次，日报不露平台 IP/域名/名单名（`references/sending.md` 第四节）。
- **KI-08 超时/结果不明与下单 500**：写操作结果不明或买点数包 `order-create` 报 500 时禁止盲目重提交，先只读核对状态/列表与订单记录（有 `sendId` 时查 `/mails/sendmail-status`〔CLI `send-status`〕与 `/mails/mails-list`；无 `sendId` 时仅查 `/mails/mails-list` 且空列表不作未发出证明）。
- **KI-09 网页敲模板误认产能上限**：群发与批量操作一律走 `laifaxin-agent` API，不在网页逐字敲或用浏览器代替授权。
- **KI-10 `/refine/company-list` HTTP 200 非 JSON**：全词同败且账号接口正常属网关瞬时波动，退避重试（1–2m 最多 2 次 + 10m 1 次），不改关键词、不重授权。
- **KI-11/12 业务反模式规避**：不跳过 AI 推演做原始库直拉；存在当日适用目标且尚有差额时，日报先报实发数而非用储备池或查看额度耗尽作头条。

### 3.3 R29 写操作禁自动重试清单
- 以下写操作遇超时、断连、HTTP 500 或结果不明时**暂停自动重提、保持停手**（下列为常见代表接口，其余未列出的同类写操作亦受本条约束；当前仅只读查询接口如 `POST /mails/mails-list` 断包可按 2s/5s/10s 最多退避重试 3 次）：
  - 发送与定时写操作：`POST /mails/sendmail-add`、`POST /mails/change-timer`、`POST /mails/cancel-timer`
  - 群发与跟进计划：`POST /tasks/mass/add`、`/tasks/mass/start`、`/tasks/mass/stop`、`/tasks/mass/delete`、`/sequences/sequence-create`、`/sequences/sequence-save`、`/sequences/sequence-active`、`/sequences/sequence-delete`、`/sequences/step-save`、`/sequences/contact-add`、`/contacts/contacts/sequence-add`
  - 入库、订单与禁发写操作：`/contacts/company/add`、`/contacts/company/save`、`/contacts/contact/add`、`/contacts/contact/save`、`/contacts/companies/save`、`/expenses/pay/order-create`、`/contacts/black/domain-save`、`/contacts/black/domains-save`、`/contacts/black/domains-update`、`/contacts/black/domains-delete`
- 结果不明时均先经只读接口对账（有 `sendId` 时查 `/mails/sendmail-status`〔CLI `send-status`〕与 `/mails/mails-list`；无 `sendId` 时直接查 `/mails/mails-list` / `/tasks/mass-info` 或列表回读，查无记录不作未发出证明），未核清前保持待核、不产生自动重提或新发送许可（见 `references/operations.md` 第 2.3 节）。
