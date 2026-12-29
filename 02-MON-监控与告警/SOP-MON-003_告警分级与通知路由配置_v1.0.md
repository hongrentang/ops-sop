# SOP-MON-003 告警分级与通知路由配置 SOP

| 字段 | 内容 |
|---|---|
| SOP 编号 | SOP-MON-003 |
| 文档名称 | 告警分级与通知路由配置 SOP |
| 版本 | v1.0 |
| SOP 类型 | 技术操作型 |
| 生效日期 | 2026-12-29 |
| 编写人 | 运维团队 / lead |
| 评审人 | 监控负责人（待签） |
| 适用对象 | SRE、监控维护工程师、值班 On-call、值班经理、各团队通知接收人 |
| 密级 | 内部保密 |
| 复审周期 | 6 个月 |
| 标准执行时长 | 35 分钟（修改路由/接收人/模板） |
| 紧急路径时长 | 8 分钟（P0 期间临时增加电话/加急路由，不超过 5 个动作） |

---

## 1. 目的与适用范围

**目的**：统一告警分级（P0–P3）与 severity 标签映射，规范 Alertmanager 的路由树、接收器、分组、重复间隔、抑制规则和通知模板，做到"该响的人第一时间被叫醒、不该响的人不被噪声淹没、每条通知可追溯到规则与 runbook"。

**适用范围**：Alertmanager v0.27+（集群模式为 3 节点，本文操作在 `am-01` 执行并依赖 gossip 同步）；Prometheus 推送告警；通知渠道为企业微信（群机器人）、飞书（群机器人）、钉钉（群机器人）；电话/短信通过 webhook 网关（`<vault:monitoring/sms-gateway/url>`）。告警规则本身见 SOP-MON-002；风暴抑制与静默审批见 SOP-MON-004。

**不适用范围**：规则阈值；Grafana 告警；外部值班排班系统（PagerDuty 类）管理；企业微信/飞书/钉钉机器人账号申请（由各团队管理员按平台流程申请，结果以 `<vault>` 存入）。

---

## 2. 术语

| 术语 | 说明 |
|---|---|
| severity | 规则标签，只能是 `critical` / `warning` / `info` |
| P0–P3 | 值班事件优先级：P0 立即电话响应、P1 5 分钟内响应、P2 30 分钟内响应、P3 工作时间处理 |
| route | Alertmanager 路由节点，按 `matchers` 匹配，首个匹配的 child 生效（除非 `continue: true`） |
| receiver | 通知目的地组合（多个 webhook/邮件/电话网关），按 name 引用 |
| group_by | 聚合维度，同组告警合并为一条通知 |
| group_wait / group_interval / repeat_interval | 首次等待 / 组内新增等待 / 重复通知间隔 |
| inhibit_rules | 抑制规则：某告警 firing 时抑制另一类告警（如 critical 抑制同实例 warning） |
| 通知模板 | Go template，Alertmanager 的 `template_files` 加载，用于渲染企业微信/飞书/钉钉 markdown |
| 路由表设计 | 将"团队 × 环境 × 级别"映射到接收器的矩阵，本文附录 A |

---

## 3. 角色与职责（RACI）

| 活动 | 执行人（SRE） | 监控负责人 | 团队负责人（接收方） | 值班经理 |
|---|---|---|---|---|
| 提出分级/路由需求（谁在何时被通知） | C | I | **R** | I |
| 路由表变更评审 | R | **A** | C | I |
| 修改 alertmanager.yml、模板、热加载 | **R** | **R**（复核） | I | I |
| 接收人/群 webhook 凭据管理（vault） | I | **R** | C | — |
| 测试告警验证与确认 | **R** | A | R（确认收到） | I |
| 回滚决策 | R | **A** | I | I |
| 审计归档 | **R** | A | — | — |

R=执行，A=最终负责，C=被咨询，I=被通知。

---

## 4. 前置条件与操作前检查清单

| # | 检查项 | 判定标准 | 不合格去向 |
|---|---|---|---|
| 1 | 变更单 | 已审批，含路由表变更前后对照 | 不执行 |
| 2 | 现有配置健康 | `amtool check-config /etc/alertmanager/alertmanager.yml` 返回 `SUCCESS` | 先修复存量（8.1） |
| 3 | 高可用状态 | 3 节点集群 `GET /api/v2/status` 的 `clusterStatus` 均 peer 在线（3/3） | 单节点操作会致通知分裂，先修集群 |
| 4 | vault 凭据可用 | webhook URL/电话网关地址在 vault 中可读（`<vault:monitoring/wecom/ops-p0>` 等），不落盘明文 | 找监控负责人补录 |
| 5 | 接收人名单 | 每个 receiver 对应至少 1 个有效群/人，群存在且机器人未被禁言 | 补群/补人后再变更 |
| 6 | 团队已确认 | 团队负责人确认：级别、响应时限、升级链（书面，工单附件） | 退回确认 |
| 7 | 模板与配置一致 | 模板变量名与 `alertmanager.yml` 中 `send_resolved` 等设置匹配，`amtool` 校验通过 | 修正模板 |
| 8 | 备份就绪 | `alertmanager.yml` 与模板目录已备份 | 先备份 |
| 9 | 变更窗口 | 不在冻结期；生产通知路由修改安排在 10:00–17:00 | 顺延 |
| 10 | 测试告警准备 | 已准备 `env="test"` 的测试告警发送方法（`amtool alert add`） | 准备后执行 |

---

## 5. 风险分级、安全检查与审批

| 项目 | 要求 |
|---|---|
| 风险等级 | 修改 `group_by`/`repeat_interval`/模板文案：L2；新增/删除 receiver、修改 route 匹配与优先级、修改 `inhibit_rules`：L3（影响谁被通知，属生产变更）；关闭 P0 通知路径：L4（须部门负责人 + 安全负责人 + 双人复核 + 演练） |
| 审批 | 按上表；L3 需变更委员会 + 双人复核 + 回滚预案 |
| 冻结期 | 大促/节假日/重要活动前 3 天冻结；P0 故障期间只允许"增加通知对象/缩短等待"，禁止删除或收窄路由 |
| 数据安全检查 | webhook、手机号、邮箱一律用 `<vault:...>` 引用，禁止写入文档配置；模板 `annotations` 不得含敏感数据；通知中不得出现客户信息 |
| 权限安全检查 | 仅 `ops-alert` + `sudo -u alertmanager` 编辑；vault 读取使用 `ops-mon` 服务账号短期 token（TTL ≤ 15 分钟），操作后作废；禁止把 webhook 复制到聊天工具 |
| 网络安全检查 | Alertmanager 仅监听内网，9093/9094 不对外；webhook 出站仅允许到企业微信/飞书/钉钉与内部电话网关域名（出口白名单）；不开新入站端口 |
| 生产安全检查 | 改前备份；`amtool check-config` 通过；热加载后 `amtool config routes test` 对每条关键路径做路由测试；测试告警全链路验证后再发布 |
| 二次确认 | 修改 `alertmanager.yml` 或模板并热加载前，输入 `CONFIRM-<变更单号>`；删除 receiver/route 时输入 `DELETE-<变更单号>` |

---

## 6. 执行步骤

### 6.1 变量表

```bash
export CHG_ID="CHG-20261229-003"
export AM_DIR="/etc/alertmanager"
export AM_CFG="${AM_DIR}/alertmanager.yml"
export AM_TPL_DIR="${AM_DIR}/templates"
export AM_CTL="amtool --alertmanager.url=http://127.0.0.1:9093 --config.file=${AM_CFG}"
export AM_URL="http://127.0.0.1:9093"
export BAK_DATE="$(date +%F)"
export TEAM="order"
export ENV="prod"
```

| 变量 | 含义 | 示例值 |
|---|---|---|
| CHG_ID | 变更单号 | CHG-20261229-003 |
| AM_DIR / AM_CFG | Alertmanager 配置目录/主配置 | /etc/alertmanager/alertmanager.yml |
| AM_TPL_DIR | 通知模板目录 | /etc/alertmanager/templates |
| AM_URL | Alertmanager 本机 API | http://127.0.0.1:9093 |
| TEAM / ENV | 本次变更涉及团队/环境 | order / prod |

### 6.2 阶段一：分级定义与路由表设计（先定表，再改配置）

**分级定义（强制，所有团队统一）**：

| 级别 | severity 来源 | 判定（同时满足） | 响应时限 | 升级规则 | 通知通道 |
|---|---|---|---|---|---|
| P0 | `critical` 且 `tier="core"` | 核心业务不可用/数据面临风险/影响全量用户 | 立即：电话 3 声内接听，5 分钟未响应升级二线 | 5 分钟未响应 → 团队负责人电话；15 分钟未确认 → 值班经理 + 故障指挥 | 电话 + 加急群 @所有人 + 企微/飞书应用消息 |
| P1 | `critical` 且 `tier!="core"` | 非核心不可用，或核心降级但未全停 | 5 分钟内确认 | 10 分钟未响应 → 团队负责人 | 电话/加急群 + 普通群 |
| P2 | `warning` | 资源 nearing 阈值、单实例异常、容量预警 | 30 分钟内确认，工作时间处理 | 2 小时未确认 → 值班经理（汇总） | 普通群 @值班 on-call |
| P3 | `info` | 趋势/记录类、非紧急（capacity 预警、变更完成） | 工作时间 24 小时内 | 不升级 | 只入群、不 @人；每日汇总 |

**路由表设计（按优先级顺序，附录 A 为完整矩阵）**：
1. 先匹配 P0：`severity="critical"` + `tier="core"` → `ops-p0`（电话 + 加急群 + 应用消息）。
2. 再匹配 P1：`severity="critical"`（已落 P0 的不再匹配）→ `team-<team>-p1`（团队专属加急群 + 电话）。
3. 再匹配 P2：`severity="warning"` → `team-<team>-p2`（团队群，按 team 路由）。
4. 再匹配 P3：`severity="info"` → `ops-info`（信息群汇总）。
5. 兜底 `default`：`ops-triage`（任何未标注 severity 的告警不得丢，进兜底群并附"规则缺 severity"提示，由监控负责人修复规则）。
6. 特殊：`env="test"` 的告警在根路由最前面直接 `receiver: test-only` 并 `continue: false`（不进入生产群，防止测试噪声）；`service="monitoring"` 的告警路由到 `ops-monitoring-self`（监控自身故障不能依赖监控通知）。

路由表写入变更单，经团队负责人 + 监控负责人确认后再改配置。

### 6.3 阶段二：只读确认与备份

```bash
# [执行环境: 堡垒机 → 监控主机 am-01] [账号: ops-alert]
ssh ops-alert@am-01
sudo -u alertmanager amtool check-config ${AM_CFG}
curl -s ${AM_URL}/api/v2/status | jq -r '.clusterStatus[0].name, (.clusterStatus[0].peers|length)'
${AM_CTL} config routes test --verify.receivers --tree severity=warning team=order env=prod
```

**预期输出**：`SUCCESS`；集群 3 个 peer 在线；最后一条命令打印当前（变更前）命中的 receiver 路径。
**判据/失败去向**：校验失败 → 8.1；集群不足 3 节点 → 先按 SOP-MON-009 修 HA，不执行变更。

```bash
sudo -u alertmanager cp ${AM_CFG} ${AM_CFG}.bak-${BAK_DATE}
sudo -u alertmanager cp -r ${AM_TPL_DIR} ${AM_TPL_DIR}.bak-${BAK_DATE}
```

**预期输出**：备份文件与目录存在；`ls -l` 显示时间戳为当前。
**判据/失败去向**：备份失败 → 不继续。

### 6.4 阶段三：配置 alertmanager.yml（route / receivers / inhibit_rules）

⚠️ **危险**（修改生产通知路由）：先手工输入 `CONFIRM-${CHG_ID}`，复核人确认路由表与变更单一致。

配置模板（关键部分，完整样例见附录 B）：

```yaml
global:
  resolve_timeout: 5m
  wecom_api_url: "https://qyapi.weixin.qq.com/cgi-bin/webhook/send?key=<vault:monitoring/wecom/ops-p0-key>"

templates:
  - /etc/alertmanager/templates/*.tmpl

route:
  receiver: ops-triage
  group_by: [alertname, team, env, cluster]
  group_wait: 30s
  group_interval: 5m
  repeat_interval: 4h
  routes:
    - matchers: ['env="test"']
      receiver: test-only
      continue: false
    - matchers: ['service="monitoring"']
      receiver: ops-monitoring-self
      continue: true
      group_wait: 10s
    - matchers: ['severity="critical"', 'tier="core"']
      receiver: ops-p0
      group_by: [alertname, team, cluster]
      group_wait: 10s
      group_interval: 2m
      repeat_interval: 30m
      continue: false
    - matchers: ['severity="critical"']
      receiver: team-order-p1        # 按团队细分，示例为 order
      group_wait: 20s
      group_interval: 3m
      repeat_interval: 1h
      continue: false
    - matchers: ['severity="warning"', 'team="order"']
      receiver: team-order-p2
      group_wait: 1m
      group_interval: 10m
      repeat_interval: 4h
      continue: false
    - matchers: ['severity="info"']
      receiver: ops-info
      group_wait: 5m
      group_interval: 1h
      repeat_interval: 12h
      continue: false

inhibit_rules:
  - source_matchers: ['severity="critical"']
    target_matchers: ['severity="warning"']
    equal: [alertname, instance, team]
  - source_matchers: ['severity="warning"']
    target_matchers: ['severity="info"']
    equal: [alertname, instance, team]
  - source_matchers: ['alertname="TargetDown"']
    target_matchers: ['severity=~"warning|info"']
    equal: [instance]

receivers:
  - name: ops-p0
    webhook_configs:
      - url: "<vault:monitoring/wecom/ops-p0>"
        send_resolved: true
        max_alerts: 10
    webhook_configs: []   # 电话/应用消息由下方独立 receiver 组合，见附录 B 的 receivers 写法
  - name: test-only
    webhook_configs:
      - url_file: /etc/alertmanager/secrets/test-webhook.url
        send_resolved: true
```

`repeat_interval` 设计原则：

| 级别 | repeat_interval | 依据 |
|---|---|---|
| P0 | 30m | 未恢复必须每 30 分钟再次叫醒 |
| P1 | 1h | 每小时提醒一次 |
| P2 | 4h | 半天两次，够用不扰 |
| P3 | 12h | 每日两次信息汇总 |

**路由优先级陷阱（必须检查）**：Alertmanager 按 route 顺序深度优先匹配，子路由中首个匹配生效；`continue: true` 表示继续匹配兄弟节点。修改后必须用 `amtool config routes test` 逐条验证（6.6），**特别验证 P0 未被 P1 抢先、test 未进入生产群、未标 severity 的告警进 ops-triage**。

### 6.5 阶段四：通知模板

模板文件 `${AM_TPL_DIR}/webhook.tmpl`（企业微信 markdown 格式，完整见附录 C）。要求：
1. 首行必须为级别标签：`【P0】【critical】`，接收人一眼可分级。
2. 必须包含：告警名、实例、摘要、当前值、触发时间（本地时间）、runbook 链接、静默/抑制提示、告警恢复（resolved）时的"已恢复，持续 XX 分钟"。
3. 单条通知 ≤ 4096 字节（企业微信 markdown 上限），超出时只列 TOP10 并提示"共 N 条，查看 Alertmanager"。
4. 模板中禁止内联 webhook、手机号；变量只取 `.Status`/`.Alerts`/`.GroupLabels`/`.CommonLabels`/`.CommonAnnotations`/`.ExternalURL`。

### 6.6 阶段五：校验、路由测试与热加载

```bash
sudo -u alertmanager amtool check-config ${AM_CFG}
# 逐条验证路由（输出应命中期望的 receiver）
${AM_CTL} config routes test --tree --verify.receivers severity=critical tier=core team=order env=prod
${AM_CTL} config routes test --tree --verify.receivers severity=critical tier=normal team=order env=prod
${AM_CTL} config routes test --tree --verify.receivers severity=critical tier=core team=order env=test
${AM_CTL} config routes test --tree --verify.receivers severity=warning team=order env=prod
${AM_CTL} config routes test --tree --verify.receivers team=order env=prod
```

**预期输出**：5 条依次命中 `ops-p0`、`team-order-p1`、`test-only`、`team-order-p2`、`ops-triage`（最后一条为无 severity 的兜底）。`--tree` 打印匹配路径。
**判据/失败去向**：任一条命中不符合路由表 → 不热加载，调整 route 顺序或 matchers（8.2）。

⚠️ **危险**（热加载生产 Alertmanager 配置）：输入 `CONFIRM-${CHG_ID}`。

```bash
curl -s -X POST ${AM_URL}/-/reload -w 'HTTP %{http_code}\n'
sudo journalctl -u alertmanager --since "1 minute ago" --no-pager | grep -iE "reload|error" | tail -n 20
curl -s ${AM_URL}/api/v2/status | jq -r '.config.original' | head -n 5
```

**预期输出**：`HTTP 200`；日志 `Completed loading of configuration file`（或等价）；`/api/v2/status` 的 config 为新配置。
**判据/失败去向**：非 200 → 8.3 并立即回滚（第 9 节）。

### 6.7 阶段六：测试告警全链路验证

```bash
# [执行环境: 监控主机 am-01] [账号: ops-alert]
# 发送一条测试告警（伪造 labels 直接进 Alertmanager，不经过生产规则）
${AM_CTL} alert add alertname=RouteSmokeTest severity=critical tier=core team=order env=prod \
  instance=10.0.0.99:9100 service=order-api \
  --annotation="summary=路由演练测试告警(可忽略)" --annotation="description=变更单 ${CHG_ID} 验证 P0 路由" \
  --ends-at="$(date -u -d '+5 minutes' +%FT%TZ)"
sleep 45
curl -s "${AM_URL}/api/v2/alerts?filter=alertname%3DRouteSmokeTest" | jq -r '.[] | [.labels.severity,.status.state,.receivers[].name] | @tsv'
```

**预期输出**：45 秒内（P0 `group_wait=10s`）该告警进入 `ops-p0` 的 receiver 列表，状态 `active`；对应群收到带 `【P0】` 的测试消息；值班电话按配置不响（`amtool alert add` 不会触发电话 receiver，除非该 receiver 的 webhook 网关对所有告警外呼——按附录 B 网关应为"仅处理带 `call_me=true` 的 P0"，测试消息不带该标签）。
**判据/失败去向**：45 秒未出现 → 看 `curl ${AM_URL}/api/v2/alerts` 是否有告警（有则路由/c 配置问题，按 8.4）；群里未收到 → 查 webhook 返回码（8.5）；电话误响 → 停止，检查网关过滤并回滚。
测试完成后让告警自然过期或手动消除，并在群里回复"测试结束"。再重复对 `severity=warning team=order env=prod` 发一条确认 P2 路由；对 `env=test` 发一条确认只进 `test-only`。

### 6.8 阶段七：提交与收尾

```bash
cd /opt/monitoring/git/alertmanager-config && sudo git add -A && sudo git commit -m "${CHG_ID} route/receivers/template update" && sudo git log -1 --stat
```

**预期输出**：commit 生成，diff 仅包含 alertmanager.yml 与 templates。
**判据/失败去向**：diff 含无关文件 → 不提交。

### 附录 D：紧急路径（P0 期间临时加急路由，≤ 5 步，8 分钟）

1. 值班经理在故障群批准：`EMERG-<CHG_ID> add receiver <name>`。
2. 备份 alertmanager.yml，追加临时 receiver（加急群）并把 P0 的 `repeat_interval` 从 30m 改为 10m。
3. `amtool check-config` 通过。
4. `curl -X POST /-/reload` + `amtool alert add` 验证临时 receiver 可达。
5. 故障结束后 24h 内补单，评估是否保留（默认回滚到变更前）。

---

## 7. 验证方法

| 验证项 | 方法 | 通过判据 |
|---|---|---|
| 配置合法 | `amtool check-config` | `SUCCESS` |
| 路由正确 | `amtool config routes test` 对 5 类标签组合 | 命中 receiver 与路由表一致 |
| 集群同步 | `/api/v2/status` 3 节点 | peer 均 online；配置一致性由 gossip 保证，reload 在每节点执行或等待同步 |
| 测试告警送达 | 6.7 三条测试告警 | P0 ≤ 45s、P1 ≤ 60s、P2 ≤ 2min 到达对应群；测试 env 不进生产群 |
| 模板渲染 | 群消息 | 首行含级别，含告警名/实例/摘要/runbook，无 `{{` 未渲染残留，无敏感信息 |
| 抑制生效 | 同实例同时 critical+warning | 仅 critical 通知；resolved 后 warning 才出现 |
| 重复间隔 | `repeat_interval` 配置查询 | 与设计表一致 |
| 恢复通知 | `send_resolved: true` | 告警恢复后群内出现"已恢复"消息 ≤ group_interval |
| 回滚可用 | 备份 `.bak` 校验 | 可 `amtool check-config` 通过 |

---

## 8. 异常处理

| # | 现象 | 判定 | 处置 | 升级 |
|---|---|---|---|---|
| 8.1 | `amtool check-config` 失败 | 报错含文件:行 | 按提示修 YAML；模板语法错误用 `amtool template render` 单独校验 | 15 分钟升级 |
| 8.2 | `config routes test` 命中错误 receiver | 打印的实际路径与路由表不符 | 调整 route 顺序：更具体的子路由必须在前面；避免父路由带 `continue:true` 导致重复通知；检查 matchers 语法（`=` 精确/`=~` 正则） | 15 分钟 |
| 8.3 | reload 返回 500 或日志报错 | config 未被加载 | 立即恢复备份并 reload；未恢复前旧配置仍在生效 | 立即升级监控负责人 |
| 8.4 | 测试告警未进入预期 receiver | `/api/v2/alerts` 有告警但 receivers 不含目标 | 看 `amtool config routes test` 结果；检查是否被 inhibit_rules 抑制（8.6） | 10 分钟 |
| 8.5 | 群未收到通知但路由正确 | Alertmanager 日志有 `Notify for alerts failed` | 看 webhook 返回：4xx 检查 URL 是否被 vault 正确注入；429 为限流→降低 `group_interval` 或 `max_alerts`；关键词错误检查机器人关键词配置 | 10 分钟升级 |
| 8.6 | 告警被意外抑制 | 群里比预期少 | `amtool alert query` 看 alert 上 `inhibitedBy`；核对 inhibit_rules 的 `equal` 维度是否过宽（如漏了 `alertname` 或 `team`） | 30 分钟 |
| 8.7 | 告警风暴（同组 100+ 告警） | 群消息刷屏 | 按 SOP-MON-004 处置（分组/抑制/静默），不得直接关闭 receiver | 立即升级值班经理 |
| 8.8 | P0 电话未响 | 测试告警处理正常但实际 P0 未触发电话 | 检查 call 网关过滤条件（是否要求 `call_me=true`），本 SOP 约定 P0 规则必须带 `call_me="true"` 标签（由 002 规则模板给出） | 立即 P0 故障流程 |
| 8.9 | 模板渲染出现 `{{` 残留或字段为空 | 群消息异常 | 用 `amtool template render` 修复；缺字段用 `default "无"` | 30 分钟 |
| 8.10 | 单节点 reload 后集群配置不一致 | 不同节点行为不同 | 逐节点 reload 并 `curl /api/v2/status` 对比；仍不一致按 SOP-MON-009 重启 Alertmanager 节点（需审批） | 立即升级 |

---

## 9. 回滚方案

| 项目 | 内容 |
|---|---|
| 触发条件 | reload 失败；路由测试不通过；P0/P1 未按预期触达；测试告警误入生产群造成骚扰；出现非预期的电话外呼；通知风暴 |
| 回滚步骤 | ① `sudo -u alertmanager cp ${AM_CFG}.bak-${BAK_DATE} ${AM_CFG}`；模板目录同理 `cp -r ${AM_TPL_DIR}.bak-${BAK_DATE}/* ${AM_TPL_DIR}/`；② `amtool check-config`；③ `curl -s -X POST ${AM_URL}/-/reload`；④ 逐节点确认（3 节点）；⑤ `git revert <commit>` 提交；⑥ 发一条测试告警确认旧路由生效 |
| 回滚验证 | 5 类 `routes test` 恢复为变更前结果；测试告警命中旧 receiver；`/api/v2/status` config 为旧内容；群消息无重复扰动 |
| 回滚时限 | 触发后 3 分钟内（P0/P1 期间）；其他 5 分钟内 |
| 回滚审批 | L2 由监控负责人确认；L3/L4 由值班经理确认（故障群文字有效，事后补单） |

---

## 10. 审计记录

| 字段 | 填写要求 |
|---|---|
| 变更单号 | CHG-YYYYMMDD-NNN |
| 执行人 / 复核人 | 姓名 + 账号 |
| 执行时间 | 起止时:分 |
| 变更内容 | route / receiver / 模板 / inhibit_rules 逐项 |
| 路由表前后对照 | 附录 A 矩阵 diff |
| 凭据变更 | 仅记录 vault 路径，不记录值 |
| 校验结果 | check-config、routes test 输出 |
| 测试告警结果 | 级别 / 预期 receiver / 实际 receiver / 到达时间 |
| 接收方确认 | 群内回复确认人（脱敏为 `@群名`） |
| 执行结果 | 完成 / 回滚 / 中断 |
| 异常编号 | 第 8 节编号 |

- **归档路径**：`/data/ops/monitor/alertmanager/<年>/<月>/<CHG_ID>.md`；配置随 git 仓库留痕。
- **留存**：≥ 2 年；路由决策记录保留 5 年（与值班/事件审计一致）。
- **权限**：`ops`、`mon` 组只读；vault 访问日志单独保留 ≥ 1 年。

---

## 11. 附录

### 附录 A：路由表设计矩阵

| 匹配条件（自上而下） | receiver | group_by | group_wait | group_interval | repeat_interval | 通道 |
|---|---|---|---|---|---|---|
| `env="test"` | test-only | alertname | 10s | 5m | 4h | 测试群 |
| `service="monitoring"`（continue） | ops-monitoring-self | alertname, team | 10s | 2m | 30m | 监控值班群 |
| `severity="critical", tier="core"` | ops-p0 | alertname, team, cluster | 10s | 2m | 30m | 电话 + 加急群 + 应用消息 |
| `severity="critical"` | team-`<team>`-p1 | alertname, team, instance | 20s | 3m | 1h | 团队加急群 + 电话 |
| `severity="warning", team="<team>"` | team-`<team>`-p2 | alertname, team, cluster | 1m | 10m | 4h | 团队群 @on-call |
| `severity="info"` | ops-info | team | 5m | 1h | 12h | 信息群（不 @人） |
| （兜底） | ops-triage | alertname | 30s | 5m | 4h | 兜底群 + 提醒补 severity |

### 附录 B：alertmanager.yml 完整样例（节选核心）

```yaml
global:
  resolve_timeout: 5m
  smtp_from: "alerts@example.internal"
  smtp_smarthost: "smtp.example.internal:25"

templates:
  - /etc/alertmanager/templates/*.tmpl

route:
  receiver: ops-triage
  group_by: [alertname, team, env, cluster]
  group_wait: 30s
  group_interval: 5m
  repeat_interval: 4h
  routes:
    - matchers: ['env="test"']
      receiver: test-only
    - matchers: ['service="monitoring"']
      receiver: ops-monitoring-self
      continue: true
      group_wait: 10s
      repeat_interval: 30m
    - matchers: ['severity="critical"', 'tier="core"']
      receiver: ops-p0
      group_wait: 10s
      group_interval: 2m
      repeat_interval: 30m
    - matchers: ['severity="critical"']
      receiver: team-order-p1
      group_wait: 20s
      group_interval: 3m
      repeat_interval: 1h
    - matchers: ['severity="warning"', 'team="order"']
      receiver: team-order-p2
      group_wait: 1m
      group_interval: 10m
      repeat_interval: 4h
    - matchers: ['severity="info"']
      receiver: ops-info
      group_wait: 5m
      group_interval: 1h
      repeat_interval: 12h

inhibit_rules:
  - source_matchers: ['severity="critical"']
    target_matchers: ['severity="warning"']
    equal: [alertname, instance, team]
  - source_matchers: ['alertname="TargetDown"']
    target_matchers: ['severity=~"warning|info"']
    equal: [instance]

receivers:
  - name: ops-triage
    webhook_configs:
      - url: "<vault:monitoring/wecom/ops-triage>"
        send_resolved: true
        max_alerts: 20
  - name: ops-p0
    webhook_configs:
      - url: "<vault:monitoring/wecom/ops-p0>"
        send_resolved: true
        max_alerts: 10
    # 电话由内部电话网关提供：仅对带 call_me="true" 的 critical 告警外呼
    webhook_configs: []
  - name: team-order-p1
    webhook_configs:
      - url: "<vault:monitoring/wecom/order-p1>"
        send_resolved: true
        max_alerts: 10
  - name: team-order-p2
    webhook_configs:
      - url: "<vault:monitoring/feishu/order-p2>"
        send_resolved: true
        max_alerts: 20
  - name: ops-info
    webhook_configs:
      - url: "<vault:monitoring/dingtalk/ops-info>"
        send_resolved: false
        max_alerts: 30
  - name: ops-monitoring-self
    webhook_configs:
      - url: "<vault:monitoring/wecom/monitoring-self>"
        send_resolved: true
  - name: test-only
    webhook_configs:
      - url_file: /etc/alertmanager/secrets/test-webhook.url
        send_resolved: true
```

> 说明：`webhook_configs` 每项必须配独立 webhook 网关（钉钉/飞书/企微各自格式不同），由网关统一把 Alertmanager payload 转成平台 markdown；`<vault:...>` 在部署时通过启动脚本注入为 `url_file` 或环境变量，配置文件中不得落盘明文值。电话网关 receiver 在集群中单独定义（`name: ops-phone`），通过 `webhook_configs` 调用 `<vault:monitoring/phone-gateway/url>`，并约定只在 payload 含 `call_me="true"` 时外呼。

### 附录 C：通知模板 `webhook.tmpl`

```gotemplate
{{ define "webhook.title" }}
{{ if eq .Status "firing" }}【告警触发】{{ else }}【告警恢复】{{ end }}{{ .CommonLabels.alertname }}
{{ end }}

{{ define "webhook.body" }}
{{- range .Alerts }}
> 级别：{{ .Labels.severity }}
> 实例：{{ .Labels.instance }}
> 团队：{{ .Labels.team }} / 环境：{{ .Labels.env }}
> 摘要：{{ .Annotations.summary }}
> 详情：{{ .Annotations.description }}
> 开始：{{ .StartsAt.Format "2006-01-02 15:04:05" }}
> Runbook：{{ .Annotations.runbook_url }}
{{- if .EndsAt }}> 恢复：{{ .EndsAt.Format "2006-01-02 15:04:05" }}{{ end }}
{{- end }}
> 查看：{{ .ExternalURL }}
{{ end }}
```

> 实际渲染由各平台 webhook 网关按平台 markdown 语法二次包装（企微 `msgtype=markdown`、飞书 interactive card、钉钉 markdown）；网关接口见 `<vault:monitoring/webhook-gateway/spec>`。单条消息 > 4096 字节时网关截断为 TOP10 并附"查看 Alertmanager"。`amtool template render` 可直接用此模板渲染测试 payload。

### 附录 D：测试告警命令速查

```bash
# P0 路由
${AM_CTL} alert add alertname=RouteSmokeTest severity=critical tier=core team=order env=prod call_me=true instance=10.0.0.99:9100 --annotation="summary=测试" --ends-at="$(date -u -d '+5 min' +%FT%TZ)"
# P2 路由
${AM_CTL} alert add alertname=RouteSmokeTest severity=warning team=order env=prod instance=10.0.0.99:9100 --annotation="summary=测试" --ends-at="$(date -u -d '+5 min' +%FT%TZ)"
# 查看当前告警与抑制关系
${AM_CTL} alert query
${AM_CTL} alert query --inhibited
```

### 附录 E：参考文档

- SOP-MON-002（severity 与规则模板）
- SOP-MON-004（抑制/静默运营）
- SOP-MON-009（Alertmanager 集群高可用）
- Alertmanager 官方：Configuration / Routing tree / Notification templates / `amtool`

### 修订记录

| 版本 | 日期 | 修改人 | 修改说明 |
|---|---|---|---|
| v1.0 | 2026-12-29 | lead | 初版发布 |
