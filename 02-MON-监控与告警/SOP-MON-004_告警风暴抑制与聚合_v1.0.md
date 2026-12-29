# SOP-MON-004 告警风暴抑制与聚合 SOP

| 字段 | 内容 |
|---|---|
| SOP 编号 | SOP-MON-004 |
| 文档名称 | 告警风暴抑制与聚合 SOP |
| 版本 | v1.0 |
| SOP 类型 | 技术操作型 |
| 生效日期 | 2026-12-29 |
| 编写人 | 运维团队 / lead |
| 评审人 | 监控负责人（待签） |
| 适用对象 | SRE、监控维护工程师、值班 On-call、值班经理 |
| 密级 | 内部保密 |
| 复审周期 | 6 个月 |
| 标准执行时长 | 25 分钟（参数调优）/ 15 分钟（风暴应急抑制） |
| 紧急路径时长 | 5 分钟（风暴期间应急，不超过 5 个动作） |

---

## 1. 目的与适用范围

**目的**：在告警风暴（单源故障引发数百条通知，导致真正的 P0 被淹没）发生时，通过**聚合（group_by）**、**抑制（inhibit_rules）**、**静默（silence，带审批与到期时间）**和**降噪脚本**四种手段在 5 分钟内压低通知量，同时保证 P0/P1 仍可触达，风暴后完成根因处置与静默清理。

**适用范围**：Alertmanager 的 `route.group_by`、`group_wait`、`group_interval`、`inhibit_rules`、`silence` API 与 `amtool`；Prometheus 侧可通过 recording rule / 聚合表达式降低告警基数（修改规则按 SOP-MON-002）；通知模板的折叠由 SOP-MON-003 的网关负责。

**不适用范围**：告警规则阈值的长期调优（SOP-MON-010）；路由与 receiver 设计（SOP-MON-003）；故障本身的处置（SOP-INC-001）。

**风暴判定标准（量化）**：满足任一即视为风暴——① 5 分钟内新触发告警（去重后 alertname+instance）> 50 条；② 单个 group 内告警 > 30 条；③ 群消息 5 分钟内 > 20 条；④ 同一告警名在 10 分钟内跨 > 10 台实例触发（常见于存储/网络类连锁）。未达标准按普通告警处理，不启用本 SOP。

---

## 2. 术语

| 术语 | 说明 |
|---|---|
| 风暴 | 满足第 1 节量化标准的告警洪峰 |
| 聚合（group_by） | 将具有相同标签的告警合并为一条通知；维度越少，通知越少但信息越粗 |
| 抑制（inhibit） | 源告警 firing 时，按 `equal` 维度屏蔽目标告警 |
| 静默（silence） | 基于 matchers 的临时屏蔽，有到期时间、创建人、备注（工单号） |
| 父子告警 | 如 `NodeDown` 抑制该节点的 `DiskSpace`/`HighCPU` 等子告警 |
| 降噪 | 通过聚合/抑制/静默/延长 `for`/修改路由等方法减少通知量的统称 |
| 风暴应急模式 | 临时把 root route 的 `group_by` 收敛到 `[team, env]`、`group_interval` 拉长到 10 分钟 |
| 审批单 | 静默与风暴应急模式必须关联的变更单号或故障单号 |

---

## 3. 角色与职责（RACI）

| 活动 | 值班 On-call | 监控维护工程师 | 值班经理 | 团队负责人 |
|---|---|---|---|---|
| 风暴判定与上报 | **R** | C | I | — |
| 应急静默（≤ 4 小时）执行 | **R** | C | **A** | I |
| 长期静默（> 4 小时 / 反复） | C | **R** | A | C |
| inhibit_rules / group_by 修改 | R | **R** | A | I |
| 风暴根因处置 | R | C | A | R（业务方） |
| 静默清理与复盘 | **R** | C | A | I |

R=执行，A=最终负责，C=被咨询，I=被通知。

---

## 4. 前置条件与操作前检查清单

| # | 检查项 | 判定标准 | 不合格去向 |
|---|---|---|---|
| 1 | 风暴确认 | 满足第 1 节任一量化标准，且有 2 人（执行人 + 值班经理）确认 | 未达标准 → 不启用，按常规处理 |
| 2 | 故障/变更单 | 已有故障单号（INC）或变更单号（CHG），静默备注必须引用 | 无单号 → 先建单（5 分钟内） |
| 3 | Alertmanager 可用 | `amtool check-config` SUCCESS；3 节点 `/api/v2/status` peer 在线 | 集群异常按 SOP-MON-009，不得单点改配置 |
| 4 | 当前告警快照 | 已导出 TOP 告警名/实例分布（6.3） | 先导出再操作 |
| 5 | P0 通道保活 | 确认当前无 P0 或已单独处理；P0 不纳入静默范围 | 有 P0 → 优先处置 P0，再处理风暴 |
| 6 | 审批 | 静默内容、范围、到期时间已获值班经理确认（故障群/工单记录） | 拒绝执行 |
| 7 | 权限 | `ops-alert` 账号可 `amtool silence add`；改 `alertmanager.yml` 需 `sudo -u alertmanager` | 申请临时授权（≤ 1 天） |
| 8 | 备份 | 若需修改 group_by/inhibit_rules：配置已备份 | 先备份 |
| 9 | 时间同步 | 监控主机与值班台时间一致（误差 < 1 分钟，静默到期才会准） | 修 NTP 再操作 |

---

## 5. 风险分级、安全检查与审批

| 项目 | 要求 |
|---|---|
| 风险等级 | 应急静默 ≤ 4h（单源、带到期）：L2；长期静默 / 修改 group_by、inhibit_rules、repeat_interval：L3；全局静默（`alertname` 通配或 `env="prod"` 无其他约束）：L4 |
| 审批 | L2：值班经理文字确认；L3：变更委员会 + 监控负责人；L4：部门负责人 + 安全负责人 + 双人复核+演练 |
| 冻结期 | 风暴不受变更冻结限制（属故障处置），但必须留痕；非风暴时段的降噪调优遵守冻结期 |
| 数据安全检查 | 静默备注禁止写客户信息；导出告警快照不含敏感注解 |
| 权限安全检查 | `amtool silence add` 只允许带 `--expires`（≤ 4h 应急）；禁止无到期静默；禁止全局静默覆盖 `severity="critical"` 内的 P0（除非 L4 审批） |
| 网络安全检查 | silence API 仅经堡垒机访问内网 9093；不新增对外端口 |
| 生产安全检查 | 修改配置前备份；校验通过再 reload；风暴期间优先用 silence（可随时 expire，改动最小），其次才改配置 |
| 二次确认 | 执行 `amtool silence add` 前复核 "匹配器范围 + 到期时间 + 单号" 三项并回复 `SILENCE-<单号>`；修改 `alertmanager.yml` 前输入 `CONFIRM-<单号>`；全局静默需输入 `GLOBAL-<单号>` |

---

## 6. 执行步骤

### 6.1 变量表

```bash
export INC_ID="INC-20261229-004"
export AM_URL="http://127.0.0.1:9093"
export AM_CFG="/etc/alertmanager/alertmanager.yml"
export AM_CTL="amtool --alertmanager.url=${AM_URL} --config.file=${AM_CFG}"
export BAK_DATE="$(date +%F)"
export SILENCE_TTL="2h"          # 应急上限 4h，默认 2h
export SCOPE_ALERTNAME="NodeHighCPU"   # 被静默的告警名（精确匹配）
export SCOPE_ENV="prod"
export SCOPE_TEAM="order"
export OPERATOR="$(whoami)"
```

| 变量 | 含义 | 示例值 |
|---|---|---|
| INC_ID | 故障单/变更单号 | INC-20261229-004 |
| AM_URL / AM_CTL | Alertmanager 地址与 amtool 封装 | http://127.0.0.1:9093 |
| SILENCE_TTL | 静默有效期 | 2h（应急最大 4h） |
| SCOPE_* | 静默范围（告警名/环境/团队） | NodeHighCPU / prod / order |
| OPERATOR | 执行人 | ops-alert |

### 6.2 阶段一：风暴识别与快照（只读，≤ 2 分钟）

```bash
# [执行环境: 堡垒机 → 监控主机 am-01] [账号: ops-alert]
ssh ops-alert@am-01
# 1) 近 5 分钟活跃告警总数
${AM_CTL} alert query --format json | jq '[.[] | select(.status.state=="active")] | length'
# 2) 按告警名 TOP10 及数量
${AM_CTL} alert query --format json | jq -r '[.[] | select(.status.state=="active")] | group_by(.labels.alertname) | map({name:.[0].labels.alertname, n:length}) | sort_by(-.n) | .[:10][] | "\(.n)\t\(.name)"'
# 3) 按实例 TOP10（判断是否为单源连锁）
${AM_CTL} alert query --format json | jq -r '[.[] | select(.status.state=="active")] | group_by(.labels.instance) | map({i:(.[0].labels.instance // "none"), n:length}) | sort_by(-.n) | .[:10][] | "\(.n)\t\(.i)"'
# 4) 保存快照到工单附件目录
mkdir -p /data/ops/incident/${INC_ID}
${AM_CTL} alert query --format json > /data/ops/incident/${INC_ID}/alerts-snapshot-$(date +%H%M).json
```

**预期输出**：第 1 条返回总数（判断是否 > 50）；第 2/3 条输出数量+名称/实例 TOP10；快照文件非空。
**判据/失败去向**：总数 ≤ 50 且单组 ≤ 30 且无单源连锁 → 判定非风暴，转常规值班流程；`amtool` 连接失败 → 8.1；第 2 条出现单一告警名占 > 60% → 大概率单源故障，优先定位源头（该告警本身）而非静默。

### 6.3 阶段二：根因定位（优先于任何静默）

```bash
# 判断是否单源：查看 TOP1 告警的详情与抑制关系
${AM_CTL} alert query --inhibited --format json | jq -r '.[] | select(.labels.alertname=="'"${SCOPE_ALERTNAME}"'") | [.labels.instance,.status.state,(.status.inhibitedBy|length)] | @tsv' | head -n 20
# Prometheus 侧：确认是否为采集不可达（TargetDown/up==0）引发大量衍生告警
curl -s "${PROM_URL:-http://127.0.0.1:9090}/api/v1/alerts" | jq -r '.data.alerts[] | select(.state=="firing") | [.labels.alertname,.labels.instance] | @tsv' | awk -F'\t' '{c[$1]++} END{for(k in c) print c[k]"\t"k}' | sort -rn | head -n 10
```

**预期输出**：能看到哪些告警已被抑制（`inhibitedBy` > 0）；Prometheus 侧 TOP 告警名与 AM 一致或更多（存在未路由的）。
**判据/失败去向**：根因明确（某节点 down / 存储卡顿 / 网络中断）→ 进入 6.4 选择手段；根因不明且告警持续累积 → 同时执行 6.6 应急模式并升级值班经理。

### 6.4 阶段三：选择降噪手段（按侵入性从低到高）

| 顺序 | 手段 | 适用 | 生效范围 | 可逆性 | 代价 |
|---|---|---|---|---|---|
| 1 | 修正根因（重启服务/恢复节点） | 根因可快速消除 | — | 不适用 | 最优，优先 |
| 2 | `inhibit_rules`（已有规则命中） | 父子告警关系已定义 | 配置级 | 分钟级（reload） | 需提前设计 |
| 3 | 应急 silence（精确到 alertname+instance 或 +team） | 单一告警名刷屏、已定位分支 | API 即时 | 秒级（expire） | 需带到期与单号 |
| 4 | 应急模式（临时调整 group_by/group_interval） | 多告警名同时刷屏 | 配置级 | 分钟级 | 影响面大，需审批 |
| 5 | 修改规则（聚合/延长 for/降级 severity） | 长期降噪 | 规则级 | 分钟级 | 走 SOP-MON-002/010 |

原则：**能用精确 silence 解决的，不改配置；能改配置解决的，不删规则**。

### 6.5 阶段四：执行精确静默（推荐首选）

**静默规范**：
- 必须指定 `alertname` 且不允许通配；至少再指定 1 个维度（`instance` / `team` / `service`）；
- `--expires` 必须填写，应急 ≤ 4h，默认 2h；
- `--comment` 必须包含单号：`${INC_ID} 原因...`；
- 禁止静默 `severity="critical"` 下的 `tier="core"`（P0）——先确认 P0 已处理或不存在，见第 4 节第 5 项。

先 dry-run 查看会命中哪些告警（不写）：

```bash
sudo -u alertmanager /opt/monitoring/scripts/am_storm_silence.sh --dry-run \
  --alertname "${SCOPE_ALERTNAME}" --team "${SCOPE_TEAM}" --env "${SCOPE_ENV}" \
  --ttl "${SILENCE_TTL}" --ticket "${INC_ID}" --comment "单源故障引发的衍生告警，根因处置中"
```

**预期输出**：列出当前会被该匹配器命中的告警条数（`matched=N`）、是否包含 critical/core（应为 0）、拟创建的 silence 参数。
**判据/失败去向**：`matched=0` → 静默范围写错，核对 alertname/team/env（8.2）；`critical_core>0` → 中止，先处理 P0（8.3）。

⚠️ **危险**（创建屏蔽告警的静默）：复核匹配范围 + 到期时间 + 单号，群里回复 `SILENCE-${INC_ID}` 后执行：

```bash
sudo -u alertmanager /opt/monitoring/scripts/am_storm_silence.sh \
  --alertname "${SCOPE_ALERTNAME}" --team "${SCOPE_TEAM}" --env "${SCOPE_ENV}" \
  --ttl "${SILENCE_TTL}" --ticket "${INC_ID}" --comment "单源故障引发的衍生告警，根因处置中" \
  --confirm "${INC_ID}"
```

**预期输出**：日志 `{"ts":"...","host":"am-01","action":"SILENCE_ADD","result":"ok","silenceId":"<id>","expiresAt":"..."}`；退出码 0。
**判据/失败去向**：失败 → 8.4；`amtool silence query` 能看到新静默且 `endsAt` 正确。

验证命中生效：

```bash
${AM_CTL} alert query --format json | jq '[.[] | select(.status.state=="active" and (.status.silencedBy|length)==0)] | length'
${AM_CTL} silence query --format json | jq -r '.[] | select(.status.state=="active") | [.id,.matchers[0].name+"="+.matchers[0].value,.endsAt] | @tsv'
```

**预期输出**：未被静默的活跃告警数在 30 秒内（Alertmanager 同步周期）明显下降；静默列表中出现新条目，`endsAt` = 现在 + TTL。
**判据/失败去向**：数量不降 → 匹配器未命中（看标签值大小写、team 值）；静默未出现在列表 → 创建到了别的集群节点（8.5）。

### 6.6 阶段五：应急模式（多告警名同时刷屏时）

⚠️ **危险**（修改全局路由聚合参数）：需 L3 审批；手工输入 `CONFIRM-${INC_ID}`。仅修改 `route` 根节点的 `group_by`/`group_interval`，不改 receiver 与子路由：

```bash
sudo -u alertmanager cp ${AM_CFG} ${AM_CFG}.bak-storm-${BAK_DATE}
sudo -u alertmanager cp ${AM_CFG} ${AM_CFG}.storm-edit
# 用 yq 修改临时副本（不要在线上直接改）
yq -i '.route.group_by = ["team","env"] | .route.group_interval = "10m" | .route.group_wait = "1m"' ${AM_CFG}.storm-edit
```

复核 diff 后：

```bash
diff -u ${AM_CFG} ${AM_CFG}.storm-edit
```

**预期输出**：diff 仅 3 行（group_by / group_interval / group_wait），receiver 与 routes 未变。
**判据/失败去向**：diff 含其他变更 → 中止，重新生成副本。

⚠️ **危险**（覆盖生产配置并 reload）：确认 diff 无误后输入 `CONFIRM-${INC_ID}`，再执行：

```bash
sudo -u alertmanager cp ${AM_CFG}.storm-edit ${AM_CFG}
sudo -u alertmanager amtool check-config ${AM_CFG}
curl -s -X POST ${AM_URL}/-/reload -w 'HTTP %{http_code}\n'
```

**预期输出**：`SUCCESS` + `HTTP 200`。
**判据/失败去向**：失败 → 立即恢复 `${AM_CFG}.bak-storm-${BAK_DATE}` 并 reload（第 9 节）。

> 说明：应急模式把长尾告警合并成每组 1 条通知，P0 仍按子路由 `ops-p0` 独立通知（子路由自带 `group_by` 覆盖根节点），不会被合并淹没。P0 需同时被抑制时进入 6.7。

### 6.7 阶段六：全局性抑制（P0 不可用场景，L4 审批）

仅在"确认全站不可用且 P0 已由电话通道知会"时执行，例如数据库主库故障导致所有业务告警：

```bash
# [执行环境: 监控主机 am-01] [账号: ops-alert]
# 先确认电话通道已触达（值班已接听），并获 L4 审批
${AM_CTL} silence add 'alertname=~"HttpErrorRate.*"' 'env="prod"' \
  --duration=1h --comment="${INC_ID} L4审批: 主库故障期间抑制应用层错误率，已电话知会值班经理 ${OPERATOR}" \
  --author="${OPERATOR}"
```

⚠️ **危险**（正则/通配静默影响面覆盖全环境）：执行前必须输入 `GLOBAL-${INC_ID}`；复核匹配器只含应用层告警，不含 `severity="critical",tier="core"` 的基础设施告警（如 `NodeDown`、`PrometheusDown`）。

**预期输出**：静默创建成功，ID 返回；`${AM_CTL} silence query` 可见，`endsAt` = 1h 后。
**判据/失败去向**：误含 P0 core 告警 → 立即 `amtool silence expire <id>`；无 L4 审批记录 → 视为违规操作，记录并升级。

### 6.8 阶段七：根因处置期间与结束

1. 根因处置（SOP-INC-001）：每 15 分钟在故障群同步一次告警总量变化（`active`/`silenced` 计数）。
2. 根因恢复后：**先** 等待 5 分钟确认告警不再增加；**再** 清理本次创建的全部静默；**最后** 恢复正常配置。

```bash
# 列出本单创建的所有静默并逐一到期
${AM_CTL} silence query --format json | jq -r '.[] | select(.comment|test("'"${INC_ID}"'")) | .id'
# 逐个 expire（示例）
# ${AM_CTL} silence expire <silence-id>
```

⚠️ **危险**（提前解除屏蔽）：确认根因已恢复、衍生告警已 resolved 后输入 `SILENCE-EXPIRE-${INC_ID}`，再执行 `amtool silence expire`。

**预期输出**：`silence expire` 返回成功；`silence query` 中该单相关静默消失；10 分钟内观察是否再次触发（若再次触发说明根因未除，回到 6.3）。
**判据/失败去向**：清理后告警重新爆发 → 不重新全局静默，回到 6.3 定位；若为同一根因未愈，延长原静默（重走审批）而非新建。

恢复配置（若启用过应急模式）：

```bash
sudo -u alertmanager cp ${AM_CFG}.bak-storm-${BAK_DATE} ${AM_CFG}
sudo -u alertmanager amtool check-config ${AM_CFG}
curl -s -X POST ${AM_URL}/-/reload -w 'HTTP %{http_code}\n'
```

**预期输出**：`SUCCESS` + `HTTP 200`；`amtool config routes test` 恢复为设计值。
**判据/失败去向**：失败 → 8.6，保留备份并升级。

### 6.9 阶段八：记录与复盘

```bash
# 保存风暴期间的关键证据到故障目录
cp /data/ops/incident/${INC_ID}/alerts-snapshot-*.json /data/ops/incident/${INC_ID}/ 2>/dev/null || true
${AM_CTL} silence query --format json > /data/ops/incident/${INC_ID}/silences.json
```

**预期输出**：快照、静默清单齐备。
**判据/失败去向**：缺失 → 从 AM 审计日志/群记录补录；复盘会（SOP-INC-001）上必须回答：风暴由什么引起、哪条规则/聚合缺失、是否需要新增 inhibit/调 group_by。

### 附录 D：紧急路径（风暴期间，≤ 5 步，5 分钟）

1. 群里回复风暴判定（满足第 1 节哪一条）+ 单号。
2. 导出 TOP 告警名快照。
3. `am_storm_silence.sh --dry-run` 确认范围不含 P0。
4. `--confirm <单号>` 创建 2h 精确静默（单告警名+team+env）。
5. 根因处置中，每 15 分钟同步；恢复后清理静默。

---

## 7. 验证方法

| 验证项 | 方法 | 通过判据 |
|---|---|---|
| 风暴已收敛 | `amtool alert query` 未静默活跃告警数 | 5 分钟内从 > 50 降至 ≤ 10（根因仍存在时 ≤ 20%） |
| 静默命中 | `silence query` + `alert query` 的 `silencedBy` | 目标告警 `silencedBy` 含新静默 ID |
| P0 未被淹没 | 测试一条 `severity=critical,tier=core` 告警 | 仍按 P0 路由送达（群内可见 `【P0】`），未被静默/合并 |
| 静默合规 | 静默列表 | 每条有 comment 含单号、endsAt 在 4h 内、无无到期静默、无通配 alertname |
| 应急模式生效 | `curl /api/v2/status` 的 config 与路由测试 | 根 `group_by=[team,env]`、`group_interval=10m`；子路由不变 |
| 恢复后无残留 | 清理后静默列表 | 本单静默 0 条；配置与 git 基线一致（`git diff` 为空） |
| 告警量恢复 | 故障恢复后 30 分钟新触发速率 | 回落至基线（< 5 条/5 分钟） |

---

## 8. 异常处理

| # | 现象 | 判定 | 处置 | 升级 |
|---|---|---|---|---|
| 8.1 | `amtool` 连接失败 | `connection refused` 或超时 | 查 `systemctl status alertmanager`；集群单节点宕机按 SOP-MON-009；勿在单点创建静默 | 立即升级监控负责人 |
| 8.2 | 静默 dry-run `matched=0` | 匹配器与告警标签不符 | 用 `amtool alert query` 打印实际 labels 对照（team/env/service 大小写）；调 matchers 重跑 dry-run | 5 分钟 |
| 8.3 | dry-run 命中 P0（critical+tier=core） | `critical_core>0` | 中止；先按 P0 流程知会/处置；确需抑制走 6.7 L4 | 立即升级值班经理 |
| 8.4 | `silence add` 失败 | API 4xx/5xx | 4xx 检查 matchers 语法（`amtool silence add alertname=~"..."` 需引号）；5xx 查 AM 日志与集群 quorum | 10 分钟 |
| 8.5 | 静默创建成功但告警未变 silenced | 集群 3 节点 gossip 未同步 | `curl /api/v2/status` 检查 peer 状态；等待 ≤ 30 秒重查；仍不生效则逐节点刷新（gossip 应自动） | 10 分钟，升级 HA 负责人 |
| 8.6 | 应急模式 reload 失败 | HTTP 500 / 校验失败 | 恢复 `.bak-storm` 并 reload；保持精确静默兜底 | 立即升级 |
| 8.7 | 根因恢复后告警二次爆发 | 清理静默后 10 分钟内告警回升 > 20 条 | 判定根因未除；重新进入 6.2，禁止"静默了事" | 升 P1 通知值班经理 |
| 8.8 | 风暴由采集系统自身故障引起（Prometheus 重启、exporter 集体 down） | `TargetDown` 大面积、`prometheus_*` 异常 | 不静默业务告警，直接修监控自身（SOP-MON-009）；`TargetDown` 的抑制规则应自动覆盖子告警 | 立即升级监控负责人 |
| 8.9 | 长期静默被遗忘 | 静默超过 24h 仍 active | 按交接班 SOP 静默清理流程：找创建人确认，废弃的立即 expire；反复出现则走 SOP-MON-010 | 值班经理 |
| 8.10 | 抑制规则过宽导致真实告警被吞 | 告警无通知但业务异常 | `alert query --inhibited` 查 `inhibitedBy`；修正 `inhibit_rules.equal` 维度（如补 `team` 或 `alertname`） | 30 分钟内修，P0 走故障流程 |

---

## 9. 回滚方案

| 项目 | 内容 |
|---|---|
| 触发条件 | 静默/抑制误伤 P0 或 core 告警；应急模式导致 P0 通知延迟 > 1 分钟；静默范围超出审批范围；配置 reload 失败；清理后根因未除但配置已恢复导致再次风暴 |
| 回滚步骤 | ① 静默类：`amtool silence expire <id>`（逐个，先核心业务）；② 配置类：`cp ${AM_CFG}.bak-storm-${BAK_DATE} ${AM_CFG}` → `amtool check-config` → `curl -X POST /-/reload` → 逐节点确认；③ `git checkout -- alertmanager.yml` 或恢复备份 commit；④ 用测试告警验证路由恢复 |
| 回滚验证 | 目标告警重新可通知（`silencedBy` 为空或仅剩审批保留项）；5 类 `routes test` 恢复设计值；`/api/v2/status` config 恢复；P0 测试告警 45 秒内送达 |
| 回滚时限 | 误伤 P0：3 分钟内；配置类：5 分钟内；静默类：立即（单条 expire ≤ 10 秒） |
| 回滚审批 | 值班经理确认（故障群文字有效）；L4 需同步部门负责人知会 |

---

## 10. 审计记录

| 字段 | 填写要求 |
|---|---|
| 故障单/变更单号 | INC / CHG |
| 执行人 / 确认人 | 姓名 + 账号 |
| 风暴判定依据 | 第 1 节哪一条 + 触发数值 |
| 告警快照路径 | `/data/ops/incident/<INC_ID>/alerts-snapshot-<HHMM>.json` |
| TOP 告警分布 | 告警名 / 实例 / 数量 |
| 采取手段 | 精确静默 / 应急模式 / 抑制 / 根因修复（可多选） |
| 静默 ID / 匹配器 / 到期时间 | 逐条 |
| 静默审批 | 审批人 + 渠道（故障群/工单） |
| 生效前后告警数 | 操作前/后 5 分钟未静默活跃数 |
| 清理时间 | 静默 expire 时间与结果 |
| 执行结果 | 完成 / 部分完成 / 回滚 |
| 异常编号 | 第 8 节编号 |

- **归档路径**：`/data/ops/incident/<年>/<月>/<INC_ID>/storm/`（快照、静默清单、时间线）；复盘报告引用该目录。
- **留存**：≥ 1 年；涉及 P0/P1 的保留至复盘后 2 年。
- **权限**：`ops`、`mon` 组可读；审计只读导出。全部 `silence add/expire` 操作在 Alertmanager 审计日志中留存 90 天，同步导出归档。

---

## 11. 附录

### 附录 A：inhibit_rules 设计参考（按告警层级）

```yaml
inhibit_rules:
  # 1) 节点不可达 → 抑制该节点上的所有资源类告警
  - source_matchers: ['alertname="NodeDown"']
    target_matchers: ['alertname=~"Node(Cpu|Memory|Filesystem|Network).*"']
    equal: [instance]
  # 2) critical 抑制同 alertname 同实例的 warning（配合 SOP-MON-002 双规则命名）
  - source_matchers: ['severity="critical"']
    target_matchers: ['severity="warning"']
    equal: [alertname, instance, team]
  # 3) 采集目标 down → 抑制该目标的拨测/up 类衍生告警
  - source_matchers: ['alertname="TargetDown"']
    target_matchers: ['alertname="ProbeFailed"']
    equal: [instance]
  # 4) 整机房/集群故障 → 抑制上层业务错误率（需审批后启用，平时注释）
  # - source_matchers: ['alertname="ClusterUnavailable"']
  #   target_matchers: ['severity=~"warning|info"']
  #   equal: [cluster]
```

设计约束：
1. `equal` 维度必须精确，宁缺毋滥；`alertname` 作为 `equal` 仅当源/目标告警名不同且需同实例关联时才写，跨告警抑制时用 `instance`/`team`。
2. 每条抑制规则必须有注释说明"谁抑制谁、为什么"，并在 SOP-MON-010 评审中定期复核。
3. 不允许 `target_matchers` 命中 `severity="critical", tier="core"`（即不允许抑制 P0）。
4. 抑制只对**已处于 firing 的源告警**生效；源告警 resolved 后目标告警立即恢复通知。

### 附录 B：group_by 调优对照表

| 场景 | group_by | 效果 |
|---|---|---|
| 默认（按告警类型+团队+环境+集群） | `[alertname, team, env, cluster]` | 信息全，量大时刷屏 |
| 单源故障（同指标多实例） | `[alertname, cluster]` | 合并全部实例为一条，适合 NodeDown 类 |
| 应急模式（多告警名） | `[team, env]` | 每组一条，信息粗，仅风暴期间使用 |
| 业务 SLO 类 | `[team, service, severity]` | 按服务聚合，便于业务方定位 |
| 监控自身 | `[alertname]` | 避免与业务告警混组 |

`group_wait`：10–30s（P0 短）→ 1m（P2）→ 5m（P3）；`group_interval`：2–5m（P0/P1）→ 10m（P2）→ 1h（P3）。任何调优必须同步更新 SOP-MON-003 附录 A 路由表。

### 附录 C：风暴静默脚本 `am_storm_silence.sh`（部署于 `/opt/monitoring/scripts/`）

要求：`--dry-run`、结构化日志、幂等（同范围同单号已存在有效静默则跳过）、失败非零退出、禁止通配静默、禁止命中 P0。

```bash
#!/usr/bin/env bash
# am_storm_silence.sh - 带保护的告警静默工具
# 用法: am_storm_silence.sh --alertname X --team T --env E --ttl 2h --ticket INC-xxx --comment "..." [--dry-run] [--confirm <单号>]
set -euo pipefail
LOG_HOST="${HOSTNAME:-$(hostname)}"
AM_URL="${AM_URL:-http://127.0.0.1:9093}"
AM_CTL=(amtool --alertmanager.url="${AM_URL}" --output=json)
log() { printf '{"ts":"%s","host":"%s","action":"%s","result":"%s","msg":"%s"}\n' "$(date '+%F %T')" "$LOG_HOST" "$1" "$2" "$3"; }
die() { log "SILENCE" "error" "$1"; exit "${2:-1}"; }

ALERTNAME="" TEAM="" ENV="" TTL="" TICKET="" COMMENT="" DRY_RUN=0 CONFIRM=""
while [[ $# -gt 0 ]]; do case "$1" in
  --alertname) ALERTNAME="$2"; shift 2;; --team) TEAM="$2"; shift 2;; --env) ENV="$2"; shift 2;;
  --ttl) TTL="$2"; shift 2;; --ticket) TICKET="$2"; shift 2;; --comment) COMMENT="$2"; shift 2;;
  --dry-run) DRY_RUN=1; shift;; --confirm) CONFIRM="$2"; shift 2;; *) die "unknown arg: $1" 2;; esac; done
[[ -n "$ALERTNAME" && -n "$TTL" && -n "$TICKET" && -n "$COMMENT" ]] || die "missing required args" 2
case "$ALERTNAME" in *'~'*|*'*'*|*'.'*) die "alertname must be exact, no regex" 2;; esac
[[ "$TTL" =~ ^[0-9]+(m|h)$ ]] || die "ttl must be like 30m/2h" 2
# TTL 上限 4h
TTL_NUM="${TTL%[mh]}"; TTL_UNIT="${TTL: -1}"
if [[ "$TTL_UNIT" == "h" && "$TTL_NUM" -gt 4 ]] || [[ "$TTL_UNIT" == "m" && "$TTL_NUM" -gt 240 ]]; then
  die "ttl exceeds 4h emergency limit, use L3 approval flow" 2
fi
command -v jq >/dev/null 2>&1 || die "jq not installed" 2

# 1) 幂等：同票据 + 同告警名已有活跃静默则跳过
EXIST=$("${AM_CTL[@]}" silence query --format json 2>/dev/null | jq -r --arg a "$ALERTNAME" --arg t "$TICKET" \
  '[.[] | select(.status.state=="active") | select(any(.matchers[]; .name=="alertname" and .value==$a)) | select(.comment|contains($t))] | length' 2>/dev/null || echo 0)
if [[ "${EXIST:-0}" -gt 0 ]]; then log "SKIP" "ok" "idempotent=true existing silence for ${TICKET}/${ALERTNAME}"; exit 0; fi

# 2) 命中评估：统计将被命中的告警，且禁止命中 critical+core
MATCHERS=( "alertname=\"${ALERTNAME}\"" )
[[ -n "$TEAM" ]] && MATCHERS+=( "team=\"${TEAM}\"" )
[[ -n "$ENV" ]] && MATCHERS+=( "env=\"${ENV}\"" )
ALERTS=$("${AM_CTL[@]}" alert query --format json 2>/dev/null || echo '[]')
MATCHED=$(jq -r --arg a "$ALERTNAME" --arg t "$TEAM" --arg e "$ENV" \
  '[.[] | select(.status.state=="active") | select(.labels.alertname==$a)
        | select($t=="" or .labels.team==$t) | select($e=="" or .labels.env==$e)] | length' <<<"$ALERTS")
CRIT_CORE=$(jq -r --arg a "$ALERTNAME" --arg t "$TEAM" --arg e "$ENV" \
  '[.[] | select(.status.state=="active") | select(.labels.alertname==$a)
        | select(.labels.severity=="critical" and .labels.tier=="core")
        | select($t=="" or .labels.team==$t) | select($e=="" or .labels.env==$e)] | length' <<<"$ALERTS")
log "EVAL" "ok" "matched=${MATCHED} critical_core=${CRIT_CORE}"
if [[ "${CRIT_CORE:-0}" -gt 0 ]]; then die "refuse: silence would hit P0 (critical+tier=core), handle P0 first" 3; fi
if [[ "$DRY_RUN" -eq 1 ]]; then log "DRY-RUN" "ok" "would create silence: ${MATCHERS[*]} ttl=${TTL}"; exit 0; fi
[[ -n "$CONFIRM" ]] || die "missing --confirm <ticket> for write" 2
[[ "$CONFIRM" == "$TICKET" ]] || die "confirm ticket mismatch" 2

# 3) 创建静默
OUT=$("${AM_CTL[@]}" silence add "${MATCHERS[@]}" --duration="${TTL}" --comment="${TICKET} ${COMMENT}" --author="$(whoami)" 2>&1) \
  || die "silence add failed: ${OUT}" 1
log "SILENCE_ADD" "ok" "silenceId=${OUT} matched=${MATCHED} ttl=${TTL} ticket=${TICKET}"
exit 0
```

使用约束：脚本强制 `alertname` 精确匹配（否定则退出码 2）；TTL > 4h 拒绝（退出码 2）；命中 P0 拒绝（退出码 3）；`--confirm` 必须与 `--ticket` 一致。

### 附录 D：参考文档

- SOP-MON-002（severity 与规则分组）
- SOP-MON-003（路由、group_by 默认值、重复间隔）
- SOP-MON-009（Alertmanager HA）
- SOP-INC-001（故障应急与恢复）
- Alertmanager 官方：Inhibition / Silences / `amtool silence`

### 修订记录

| 版本 | 日期 | 修改人 | 修改说明 |
|---|---|---|---|
| v1.0 | 2026-12-29 | lead | 初版发布 |
