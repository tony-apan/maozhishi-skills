<!-- 包内文件版本标识：laifaxin-leadgen v1.7.10 -->
# 开工卡 · 来发信外贸获客

本卡为每次唤醒与开工的自检入口；详细引导、授权与装包流程见 `references/onboarding.md`。

## 1. 核对工作流程文件与三方向引导

- **首次安装或尚未建档**：安装核验通过后先用三行内简报安装结果（已装技能、版本、目录），同轮直接引导用户选择开工方向（`👍 来发信-主动开发客户`〔推荐理由：可快速启动找客、写信与拿海外客户反馈〕 / `独立站-全自动搭建+SEO+Geo` / `免费 B2B 平台背书`），选定方向后简述读取/修改/外发/后台运行四项影响并确认模式（`全自动` / `每步先问` / `暂不开工`），仅在选定模式 1 或 2 时将工作流程文件写入本地并回读确认（选模式 3「暂不开工」则不写入配置、不安装外部依赖、不启动授权，直接结束本轮）。
  - 选择「免费 B2B 平台背书」且选模式 1/2 确认开工后转入 `b2b-platforms/start-card.md`。
  - 选择包含来发信线的模式 1/2 且工作流程文件写入回读成功后，先按 `references/onboarding.md` 第 2 节自动检查或安装官方 `laifaxin-agent` 工具，随后进入授权与开工三查（装包未成功时不阻塞云端授权流程）。
- **已有工作流程文件续跑**：先核对文件记录的版本、业务线状态（单线或双线 A/B 隔离态）与模式；请用户确认沿用后继续（跨机／换账号续跑须先按 `shared/backup-continuity-spec.md` 完成隔离核验、旧端停写确认与重授权、范围确认并入、只读与待核发送核清及唯一执行器确认后再启定时，不可仅凭新端只读验通跳过停旧检查；仅单技能目录安装且本地无 `shared/` 时，从公开仓读取原文件核对，取不到则先停步报告、不擅自外传或改删）。

## 2. 版本三方交叉核对（R22）

每次开工检查版本一致性（只读比对，发现异常先暂停并向用户报告；自检与更新校验不做任何真实外发）：
- 对照本地 `SKILL.md` 的 `version`、工作流程文件实装记录，以及 GitHub 公开仓（`tony-apan/maozhishi-skills`）的 `release-manifest.json`、仓根 `VERSION` 与公开仓同版 `laifaxin-leadgen/SKILL.md`（不依据 `CHANGELOG.md` 判版）。
- 若需升级（仅拉已发布正式版本并核验），凡涉及权限、成本、外发内容/频率或数据目的地的变更均须先展示变更摘要并获用户同意；升级前完整备份现行目录到同级 `backup/<旧版本号>/` 并核对公开仓 `release-manifest.json` 摘要与权限段落变更，全部附属文件就绪后再更新 `SKILL.md` 并重读说明。

## 3. 当前执行环境授权与开工三查

在用户同意启用或续跑后，执行只读检查（不将对话缓存作实时凭据）：

| 检查项目 | 查验内容与接口真源 | 非正常时去向 |
|---|---|---|
| ① 连接与凭据 | 查当前环境配置目录（`~/.config/laifaxin-skill/` 或 `LAIFAXIN_CONFIG_DIR`）是否有有效凭据：从 `laifaxin.py status` 读回 `authorized_workspace` 与 OAuth 凭据到期 `expires_at`（**不拿 `vipTime` 当凭据到期**），并从 `POST /account/current` 读回账号、`vipTime`（会员到期）与 `creditCount`（通用点数总余额） | 无有效连接或 `expires_at` 已过期 → 先核当前云端浏览器能力，按 `references/onboarding.md` 第 3 节云端直达 `api.laifaxin.com` 授权 |
| ② 身份与自动扣点 | `POST /benefits/refine-data` 回读 `vip`、`isOrg`、今日/本月已用与 `monthlyAutoCharge` 开关，并核对工作流程文件授权清单 | SVIP 开关未开且需续看 → 按 `references/leadgen.md` 查看额度闭环先征求点选确认 |
| ③ 点数余额与发件身份 | 拆分核对三项真源：① 通用总余额 `/account/current.creditCount`；② 月赠桶 `/expenses/give-status`（`creditCount`/`verifyCount` 为 `null` 或 `0` 仅代表本期赠送桶状态，不代表总余额为零）；③ 发信预算 `POST /tasks/mass-count`（`mode` 为字符串）＋ 发件身份 `POST /mailbox/sender-list`（`{"current":1,"pageSize":20,"filter":{},"sort":{}}`；仅触发自有邮箱路线时查 `/mails/accounts-list`） | 总余额不足目标量 → 核算 `点数预算卡` 提示补购 |

## 4. 一行开工结论

在对话桌面用一行明确说明当前状态（细节记录至本地日志，用户需要时展开）：
- `✅ 开工校验通过，账号与额度状态正常。`（统一三态登记：`模式已选、待授权` / `授权已核实、模式未生效` / `已生效`；异常时另标注 `⚠️ 开工提醒：<事项>` / `🚨 开工异常：<异常点与下一步>`）
