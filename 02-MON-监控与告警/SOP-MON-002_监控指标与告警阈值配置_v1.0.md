# SOP-MON-002 监控指标与告警阈值配置 SOP

| 字段 | 内容 |
|---|---|
| SOP 编号 | SOP-MON-002 |
| 文档名称 | 监控指标与告警阈值配置 SOP |
| 版本 | v1.0 |
| SOP 类型 | 技术操作型 |
| 生效日期 | 2026-12-29 |
| 编写人 | 运维团队 / lead |
| 评审人 | 监控负责人（待签） |
| 适用对象 | SRE、监控维护工程师、值班 On-call、应用负责人（阈值确认方） |
| 密级 | 内部保密 |
| 复审周期 | 6 个月 |
| 标准执行时长 | 40 分钟（新增/修改单条规则） |
| 紧急路径时长 | 10 分钟（P1 期间临时调整误报规则，不超过 5 个动作） |

---

## 1. 目的与适用范围

**目的**：规范 PromQL 告警表达式的编写、阈值设定、`for` 持续时间选择、规则分组与上线验证，确保告警**可触发、不误报、不风暴、可回滚**，并且每一条阈值都有依据、可评审。

**适用范围**：Prometheus 告警规则文件 `/etc/prometheus/rules/*.yml`（Prometheus 自身 `rule_files` 加载，Alertmanager 仅负责后续分发，路由见 SOP-MON-003）；采集对象为 node_exporter 主机指标、blackbox_exporter 拨测指标、以及各服务自身 `/metrics`；规则评审流程见 SOP-MON-010。

**不适用范围**：Grafana 面板告警（Grafana Alerting 未启用，统一走 Prometheus 规则）；通知路由与分组见 SOP-MON-003；静默与抑制见 SOP-MON-004；接入新对象见 SOP-MON-001。

---

## 2. 术语

| 术语 | 说明 |
|---|---|
| Alerting rule | 规则文件 `groups[].rules[]` 中 `alert:` 开头的条目，表达式为真并持续 `for` 时间后进入 firing |
| Recording rule | `record:` 条目，用于预计算复杂表达式，供告警与大盘复用 |
| `for` | 持续时间，表达式首次为真到正式 firing 的等待时间，用于消除抖动 |
| severity | 规则标签，取值 critical/warning/info（映射 P0–P2，见 SOP-MON-003） |
| keep_firing_for | 表达式变假后仍保持 firing 的最短时间，防止告警短时反复触灭 |
| promtool | Prometheus 自带工具，`check rules` 校验语法、`test rules` 执行单元测试、`query` 回放查询 |
| 噪声率 | 近 30 天某规则触发次数中人工判定为"无需处理"的占比，> 30% 必须调优 |

---

## 3. 角色与职责（RACI）

| 活动 | 规则编写人（SRE） | 监控负责人 | 应用/业务负责人 | 值班经理 |
|---|---|---|---|---|
| 提出告警需求与业务影响描述 | C | I | **R** | I |
| PromQL 编写与本地校验 | **R** | C | — | — |
| 阈值与 `for` 确认（业务方确认影响面） | R | C | **A** | I |
| 规则评审（新规则必过评审） | R | **A** | C | I |
| 上线、热加载、测试触发验证 | **R** | **R**（双人复核） | I | I |
| 误报/漏报调优 | **R** | A | C | I |
| 回滚决策 | R | **A** | I | I |

R=执行，A=最终负责，C=被咨询，I=被通知。

---

## 4. 前置条件与操作前检查清单

| # | 检查项 | 判定标准 | 不合格去向 |
|---|---|---|---|
| 1 | 变更单/评审单 | 已创建并含规则名称、阈值、依据；新规则已经 SOP-MON-010 评审通过 | 不执行，退回评审 |
| 2 | 指标存在性 | 在 Prometheus 中 `count(<expr>)` 返回 ≥ 1 条序列（非空） | 指标不存在 → 先按 SOP-MON-001 确认采集；指标名拼错 → 修正 |
| 3 | 指标稳定性 | 最近 7 天 `changes(<expr>)` 正常变化，无全 0/全 NaN | 指标不可用 → 不建规则，反馈应用方 |
| 4 | 标签一致性 | 规则表达式与 target 标签（team/env/service）匹配，测试环境隔离用 `env="test"` | 标签不匹配 → 改表达式 |
| 5 | 阈值依据 | 依据类型（容量/延迟/错误率/业务）已写明，推荐 ≥ 30 天历史 P99 或容量规划 | 无依据 → 补分析再评审 |
| 6 | 语法校验 | `promtool check rules <file>` 返回 `SUCCESS` | 按报错修正后再提交 |
| 7 | 备份与版本 | 规则文件已 `cp` 备份并 `git status` 干净 | 先备份再改 |
| 8 | 告警风暴风险评估 | 新规则预估触发频率 ≤ 1 次/天·实例；或已明确分组/抑制策略 | 高频 → 加 `for` / 聚合 / 抑制，按 SOP-MON-004 |
| 9 | 测试环境已就绪 | 存在 `env="test"` 的模拟 target（或启用了 `--dry-run` 模拟脚本） | 无测试环境 → 先用 `promtool test rules` 单测替代，禁止直接在生产造指标 |
| 10 | 变更窗口 | 不在冻结期；生产上线安排在 10:00–17:00 | 顺延 |
| 11 | 已知维护窗 | 若存在计划维护/演练，确认规则不会在维护窗内误报（抑制规则已覆盖） | 补抑制规则（SOP-MON-004） |

---

## 5. 风险分级、安全检查与审批

| 项目 | 要求 |
|---|---|
| 风险等级 | 新增 info 级或 recording rule：L1；新增/修改 warning 或 critical 规则：L2（若新规则可能引发大批量通知，升 L3）；删除规则：L3 |
| 审批 | L2：值班负责人 + 双人复核；L3：变更委员会 + 双人复核 + 回滚预案 |
| 冻结期 | 大促/节假日/重要活动前 3 天冻结；P1 期间允许临时放宽误报规则走紧急路径 |
| 数据安全检查 | 表达式不得拼接敏感信息到 `annotations`；禁止把 `instance` 以外的用户标识写入标签（防高基数） |
| 权限安全检查 | 仅 `ops-alert` 账号 + `sudo -u prometheus` 编辑 `/etc/prometheus/rules/`；禁止直接改仓库外的文件 |
| 网络安全检查 | 不涉及网络开放；`promtool`/`curl` 仅访问本机 9090 端口 |
| 生产安全检查 | 改前备份 + git；`promtool check rules` 通过；`promtool test rules` 通过；reload 前后对比 firing 数量不异常突增 |
| 二次确认 | 修改规则文件并 reload 前，手工输入 `CONFIRM-<变更单号>`；删除规则需输入 `DELETE-<变更单号>` |

---

## 6. 执行步骤

### 6.1 变量表

```bash
export CHG_ID="CHG-20261229-002"
export RULE_DIR="/etc/prometheus/rules"
export RULE_FILE="${RULE_DIR}/node-exporter.rules.yml"      # 本次修改的规则文件
export GROUP="node-disk"
export ALERT_NAME="NodeFilesystemAlmostOutOfSpace"
export SEVERITY="warning"
export BAK_DATE="$(date +%F)"
export PROM_URL="http://127.0.0.1:9090"
export TEAM="node"
```

| 变量 | 含义 | 示例值 |
|---|---|---|
| CHG_ID | 变更单号 | CHG-20261229-002 |
| RULE_DIR / RULE_FILE | 规则目录 / 本次文件 | /etc/prometheus/rules/node-exporter.rules.yml |
| GROUP | 所属 group 名 | node-disk |
| ALERT_NAME | 告警名（Go 标识风格） | NodeFilesystemAlmostOutOfSpace |
| SEVERITY | critical/warning/info | warning |
| TEAM | 归属团队标签 | node |

### 6.2 阶段一：只读确认与指标探查

```bash
# [执行环境: 监控主机 mon-01] [账号: ops-alert]
promtool check rules ${RULE_FILE}
grep -n "${ALERT_NAME}" ${RULE_FILE} || echo "ALERT_NOT_EXISTS"
curl -s "${PROM_URL}/api/v1/query" --data-urlencode 'query=node_filesystem_avail_bytes{env="prod",fstype!~"tmpfs|overlay"}' | jq -r '.data.result[] | [.metric.instance,.metric.mountpoint,(.value[1]|tonumber)] | @tsv' | head -n 20
```

**预期输出**：现有规则 `SUCCESS`；`ALERT_NOT_EXISTS`（新增）或已有定义行号（修改）；指标返回 `instance/mountpoint/可用字节数` 若干行。
**判据/失败去向**：指标 0 行 → 停止，反馈采集问题（SOP-MON-001）；`check rules` 失败 → 先修复存量问题（8.1）。

补充稳定性探查（仅修改阈值时执行）：

```bash
curl -s "${PROM_URL}/api/v1/query_range" \
  --data-urlencode 'query=(1 - node_filesystem_avail_bytes{fstype!~"tmpfs|overlay"} / node_filesystem_size_bytes{fstype!~"tmpfs|overlay"}) * 100' \
  --data-urlencode "start=$(date -d '7 days ago' +%s)" --data-urlencode "end=$(date +%s)" --data-urlencode 'step=300' \
  | jq -r '.data.result[] | [.metric.instance,.metric.mountpoint,([.values[][1]|tonumber]|max)] | @tsv' | sort -k3 -nr | head -n 10
```

**预期输出**：每实例每挂载点一行，第 3 列为近 7 天最大使用率；TOP10 列表。
**判据/失败去向**：最大值接近拟设阈值（差值 < 5%）→ 阈值定得过紧，按 6.4 的"阈值依据"调整或加 `for`；最大值远低于阈值（差值 > 30%）→ 阈值可保持用于容量预警，但需标注"容量类，长期不触发属正常"。

### 6.3 阶段二：备份

```bash
sudo -u prometheus cp ${RULE_FILE} ${RULE_FILE}.bak-${BAK_DATE}
ls -l ${RULE_FILE}.bak-${BAK_DATE}
```

**预期输出**：备份文件存在，大小与原文件一致。
**判据/失败去向**：备份失败 → 不继续修改（退出）。

### 6.4 阶段三：编写 PromQL 与阈值（规则模板）

**阈值设定依据表（主机类默认基线，其他类型参考此方法）**：

| 指标 | warning | critical | `for`（warning / critical） | 依据 |
|---|---|---|---|---|
| 磁盘使用率（非 tmpfs） | > 80% | > 90% | 5m / 2m | 容量规划：80% 留 20% 缓冲供清理；90% 可致写失败 |
| inode 使用率 | > 85% | > 95% | 10m / 5m | inode 耗尽先于容量耗尽 |
| CPU 使用率（5 分钟均值） | > 85% | > 95% | 10m / 5m | 持续高负载才告警，短时抖动不触发 |
| 内存可用率 | < 15% | < 8% | 5m / 2m | 低于 8% 易触发 OOM killer |
| 系统负载（5m） | > 核数×1.5 | > 核数×2.5 | 15m / 5m | 按核数比例，避免小核数机器误报 |
| 网络丢包/错误（速率） | > 1/s | > 10/s | 5m / 2m | 持续错误才报警 |
| HTTP 拨测失败（blackbox） | 连续 3 次 | 连续 5 次 | 0 / 0（用 `probe_success==0` 计数） | 单次失败视为瞬时抖动 |
| 接口错误率（5xx） | > 1% | > 5% | 5m / 2m | 业务侧 SLO 1% 错误预算 |
| P99 延迟 | > 500ms | > 1s | 10m / 5m | 业务约定 SLA |

规则 YAML 结构（写入 `${RULE_FILE}` 对应 group 内）：

```yaml
groups:
  - name: node-disk
    interval: 30s
    rules:
      - alert: NodeFilesystemAlmostOutOfSpace
        expr: |
          (
            node_filesystem_avail_bytes{job="node",fstype!~"tmpfs|overlay|squashfs"}
            / node_filesystem_size_bytes{job="node",fstype!~"tmpfs|overlay|squashfs"}
          ) * 100 < 20
          and
          node_filesystem_readonly{job="node"} == 0
        for: 5m
        keep_firing_for: 5m
        labels:
          severity: warning
          team: node
          category: capacity
        annotations:
          summary: "主机 {{ $labels.instance }} 磁盘 {{ $labels.mountpoint }} 剩余不足 20%"
          description: "当前剩余 {{ printf \"%.1f\" $value }}%，持续 5 分钟。主机 {{ $labels.instance }}，挂载点 {{ $labels.mountpoint }}。"
          runbook_url: "https://wiki.internal/ops/runbook/disk-space"
      - alert: NodeFilesystemAlmostOutOfSpaceCritical
        expr: |
          (
            node_filesystem_avail_bytes{job="node",fstype!~"tmpfs|overlay|squashfs"}
            / node_filesystem_size_bytes{job="node",fstype!~"tmpfs|overlay|squashfs"}
          ) * 100 < 10
          and
          node_filesystem_readonly{job="node"} == 0
        for: 2m
        keep_firing_for: 5m
        labels:
          severity: critical
          team: node
          category: capacity
        annotations:
          summary: "主机 {{ $labels.instance }} 磁盘 {{ $labels.mountpoint }} 剩余不足 10%"
          description: "当前剩余 {{ printf \"%.1f\" $value }}%，持续 2 分钟，可能写入失败，请立即清理或扩容。"
          runbook_url: "https://wiki.internal/ops/runbook/disk-space"
```

规则编写约束（强制）：
1. 告警名唯一且 PascalCase，命名体现"现象"而非"处理动作"，如 `NodeFilesystemAlmostOutOfSpace`，不写 `DiskCleanupNeeded`。
2. `expr` 必须带足筛选标签（`job`、`fstype` 排除伪文件系统），避免多目标/多文件系统误报。
3. `severity` 只能取 `critical`/`warning`/`info`（与 SOP-MON-003 的 P0/P1/P2 路由一一对应）。
4. `annotations.summary` ≤ 100 字，必须包含实例与关键维度；`description` 必须带当前值 `$value` 和 `for` 时长说明；每条规则必须有 `runbook_url`（无则填 `https://wiki.internal/ops/runbook/pending`）。
5. `for` ≥ 2m（除非拨测类），防止瞬时抖动；`keep_firing_for` 与 `for` 同量级，避免反复触灭。
6. 规则 group 按"域"划分（node-disk / node-cpu / node-mem / node-net / app-<service> / blackbox-http），单 group ≤ 20 条规则，group `interval` 通常 30s。
7. 同一现象只在一个文件中定义，禁止跨文件重复告警名；新增前 `grep -rn "alert: ${ALERT_NAME}" ${RULE_DIR}` 确认为 0 行。

### 6.5 阶段四：语法校验与单元测试

```bash
sudo -u prometheus promtool check rules ${RULE_FILE}
```

**预期输出**：`SUCCESS: N rules found`，N ≥ 1。
**判据/失败去向**：报错含行号 → 按提示修正后重跑；不得跳过校验直接 reload。

单元测试（新增或改阈值必须做；测试文件统一放 `/etc/prometheus/tests/`）：

```bash
sudo -u prometheus mkdir -p /etc/prometheus/tests /tmp/rule-test
cat > /tmp/rule-test/disk.yml <<'EOF'
rule_files:
  - /etc/prometheus/rules/node-exporter.rules.yml
evaluation_interval: 1m
tests:
  - interval: 1m
    input_series:
      - series: 'node_filesystem_avail_bytes{job="node",instance="10.10.20.31:9100",mountpoint="/",fstype="ext4"}'
        values: '15x15'     # 15% 可用 → 触发 warning
      - series: 'node_filesystem_size_bytes{job="node",instance="10.10.20.31:9100",mountpoint="/",fstype="ext4"}'
        values: '100x15'
      - series: 'node_filesystem_readonly{job="node",instance="10.10.20.31:9100",mountpoint="/",fstype="ext4"}'
        values: '0x15'
    alert_rule_test:
      - eval_time: 10m
        alertname: NodeFilesystemAlmostOutOfSpace
        exp_alerts:
          - exp_labels:
              severity: warning
              team: node
              category: capacity
              job: node
              instance: 10.10.20.31:9100
              mountpoint: /
              fstype: ext4
            exp_annotations:
              summary: "主机 10.10.20.31:9100 磁盘 / 剩余不足 20%"
              description: "当前剩余 15.0%，持续 5 分钟。主机 10.10.20.31:9100，挂载点 /。"
              runbook_url: "https://wiki.internal/ops/runbook/disk-space"
EOF
sudo -u prometheus promtool test rules /tmp/rule-test/disk.yml
```

**预期输出**：`SUCCESS`。
**判据/失败去向**：失败时对比 expected/actual 标签与注解，修正规则或测试期望；`eval_time` 必须大于 `for`（测试中 10m > 5m）。

### 6.6 阶段五：热加载与生效验证

⚠️ **危险**（修改生产规则并 reload）：先手工输入 `CONFIRM-${CHG_ID}`，复核人对 `git diff` 逐行确认。

```bash
sudo -u prometheus cp /tmp/rule-test/disk.yml /etc/prometheus/tests/${GROUP}-$(date +%Y%m%d).yml
sudo -u prometheus promtool check rules ${RULE_FILE}
curl -s -X POST ${PROM_URL}/-/reload -w 'HTTP %{http_code}\n'
curl -s "${PROM_URL}/api/v1/rules?type=alert" | jq -r --arg g "${GROUP}" '.data.groups[] | select(.name==$g) | .rules[] | [.name,.state,.health] | @tsv'
```

**预期输出**：`HTTP 200`；组内规则列表包含 `ALERT_NAME`，`health=ok`，`state=ok`（或 `pending`/`firing` 视当前数据）。
**判据/失败去向**：`health=err` 或 `HTTP 500` → 查看 `journalctl -u prometheus | grep -i rule`，回滚（第 9 节）；有 `state=firing` 且为上线引起的大量新增（> 20 条）→ 确认是否为真实问题，否则回滚。

### 6.7 阶段六：在测试环境触发验证

生产禁止伪造指标。测试环境（`env="test"`）通过 node_exporter 所在测试机模拟：写入大文件占满测试盘（需测试机负责人确认），或使用 blackbox 拨测指向必然失败的端口：

```bash
# [执行环境: 测试主机 test-load-01] [账号: ops-alert，sudo 执行]
# 模拟磁盘占用：在专用挂载点 /data/test 写入到使用率 85%（仅测试机）
dd if=/dev/zero of=/data/test/fill.bin bs=1M count=1024 status=progress
df -h /data/test | tail -n 1
# 等待 for 时间后查看告警是否从 pending → firing
```

```bash
# [执行环境: 监控主机 mon-01] [账号: ops-alert]
curl -s "${PROM_URL}/api/v1/alerts" | jq -r '.data.alerts[] | select(.labels.env=="test" and .labels.alertname=="'${ALERT_NAME}'") | [.labels.instance,.state,.activeAt] | @tsv'
```

**预期输出**：测试环境实例告警在 `for` 时长后（允许 ±1 个 evaluation_interval）变为 `firing`，activeAt 符合预期；Alertmanager 在 1 分钟内收到（另见 SOP-MON-003 验证）。
**判据/失败去向**：不触发 → 检查表达式（6.6 用 `promtool query instant` 可直接把测试实例表达式求值，返回应接近 1）；无测试机 → 仅以 `promtool test rules` 通过作为判据，并在变更单标注"未做实机触发验证"由监控负责人签字确认。
验证完成后清理测试数据：

```bash
# [执行环境: 测试主机 test-load-01] [账号: ops-alert，sudo 执行]
rm -f /data/test/fill.bin
```

⚠️ **危险**（删除测试数据文件）：确认路径为 `/data/test/fill.bin` 后手工输入 `CONFIRM-${CHG_ID}` 再执行 `rm`。

### 6.8 阶段七：提交与收尾

```bash
cd /opt/monitoring/git/prometheus-config && sudo git add -A && sudo git commit -m "${CHG_ID} rule ${GROUP}/${ALERT_NAME} severity=${SEVERITY}" && sudo git log -1 --stat
```

**预期输出**：commit 成功，diff 仅包含本次规则文件与测试文件。
**判据/失败去向**：diff 含无关文件 → 不提交，恢复无关改动。

### 附录 C：紧急路径（P1 期间误报规则临时放宽，≤ 5 步，10 分钟）

1. 值班经理在故障群批准：`EMERG-<CHG_ID> adjust <rule>`。
2. 备份规则文件。
3. 修改 `for` 或阈值（仅放宽，不删除规则）。
4. `promtool check rules` + `curl -X POST /-/reload` + 确认告警消失。
5. 故障后 24h 内补变更单与评审，运行 SOP-MON-010 决定是否保留新阈值。

---

## 7. 验证方法

| 验证项 | 方法 | 通过判据 |
|---|---|---|
| 语法 | `promtool check rules <file>` | `SUCCESS` |
| 单元测试 | `promtool test rules` | 全部用例 `SUCCESS` |
| 规则加载 | `/api/v1/rules` 查询 | 新规则存在且 `health=ok` |
| 阈值正确性 | `promtool query instant` 回放当前值 vs 阈值 | 当前值分布与阈值关系符合预期态势 |
| 实机触发（测试环境） | 6.7 模拟 | 在 `for`+1 个周期内变为 firing 并推送到 Alertmanager |
| 不误报（生产） | 上线后观察 24h | 新规则 firing 次数 = 0 或每次均为真实事件 |
| 通知可达 | 查 Alertmanager 告警列表与群消息 | 测试告警通知在 60 秒内到达指定群 |
| 回滚可用 | 备份文件可恢复 | `.bak` 存在且 `promtool` 校验通过 |
| 版本留痕 | git log | commit 含变更单号 |

---

## 8. 异常处理

| # | 现象 | 判定 | 处置 | 升级 |
|---|---|---|---|---|
| 8.1 | `promtool check rules` 失败 | 报错含文件名:行号 | 按 YAML 缩进/字段名提示修复；`expr` 中 PromQL 错误用 `promtool query instant` 验证 | 15 分钟未解决升级监控负责人 |
| 8.2 | reload 后规则 `health=err` | `/api/v1/rules` 或日志含 `Error loading rules` | 立即回滚到 `.bak`，重新校验后再加载 | 立即升级监控负责人 |
| 8.3 | 测试环境不触发 | 6.7 等待超过 `for`+2 个 interval 仍 `state=inactive` | `promtool query instant` 对同实例求值，确认表达式在测试数据下为真；检查标签（env/job）是否与测试实例一致；检查 `for` 是否过长 | 30 分钟升级 |
| 8.4 | 上线后生产大量误报（firing > 20 条且人工确认为噪声） | 值班确认 | 按第 9 节回滚；记录误报原因（阈值过紧/标签过宽/表达式聚合错误） | 15 分钟内升级，走 SOP-MON-010 调优 |
| 8.5 | 告警不触发（漏报） | 业务已出现问题但规则 inactive | 检查数据是否存在（`count(expr)`=0 常见为指标断采）、表达式阈值方向、`for` 过长；修复后加回归单测 | 立即升级，补故障记录 |
| 8.6 | 规则名重复 | `grep` 出 2 个文件同名告警 | 保留一处（通常通用规则文件），另一处删除或改为不同名；避免 Alertmanager 无法区分 | 通知监控负责人 |
| 8.7 | 告警触发但 Alertmanager 未收到 | `/api/v1/alerts` 有 firing 但 AM 无 | 检查 `alerting.alertmanagers` 配置与网络（9093 端口），见 SOP-MON-003 | 15 分钟升级 |
| 8.8 | 指标标签值含高基数导致 Prometheus 内存上升 | 规则新引入未过滤标签 | 在表达式中 `sum by()` / `count by()` 聚合后再比较，或剥离标签 | 立即记录，评估是否回滚 |
| 8.9 | 规则测试文件与规则不符导致 CI 失败 | `promtool test rules` 报 expected 差异 | 同步修改规则后必须同步更新测试文件 | 15 分钟 |

---

## 9. 回滚方案

| 项目 | 内容 |
|---|---|
| 触发条件 | reload 失败或规则 health=err；上线后误报 > 20 条/日且确认为配置问题；漏报导致业务受影响；Prometheus 内存/规则评估耗时异常升高（`prometheus_rule_group_duration_seconds` > 5s） |
| 回滚步骤 | ① `sudo -u prometheus cp ${RULE_FILE}.bak-${BAK_DATE} ${RULE_FILE}`；② `promtool check rules ${RULE_FILE}`；③ `curl -s -X POST ${PROM_URL}/-/reload`；④ `git revert <commit>` 并提交；⑤ 确认告警状态与通知恢复 |
| 回滚验证 | `/api/v1/rules` 中规则恢复为变更前列表；`health=ok`；变更引起的 firing 告警在 5 分钟内转 resolved（无残留通知）；Panel/大盘无异常 |
| 回滚时限 | 触发后 5 分钟内；P1 期间 3 分钟内 |
| 回滚审批 | L2 由监控负责人确认；L3 由值班经理确认（故障群文字确认有效） |

---

## 10. 审计记录

| 字段 | 填写要求 |
|---|---|
| 变更单号 / 评审单号 | CHG / REV 编号 |
| 执行人 / 复核人 | 姓名 + 账号 |
| 执行时间 | 开始/结束时:分 |
| 规则文件 / group / 告警名 | 完整路径与名称 |
| 阈值变化 | 旧值 → 新值（含 `for`） |
| 阈值依据 | 章节 6.4 依据表条目或业务方确认记录 |
| promtool 结果 | check rules / test rules 输出摘要 |
| reload 结果 | HTTP 状态码与时间 |
| 触发验证 | 测试环境结果或"单测替代"说明 |
| 执行结果 | 完成 / 回滚 / 中断 |
| 异常编号 | 第 8 节编号 |

- **归档路径**：`/data/ops/monitor/rules/<年>/<月>/<CHG_ID>.md`；规则与测试文件随 git 仓库留存。
- **留存**：≥ 2 年；规则变更历史永久（git）。
- **权限**：`ops`、`mon` 组只读。

---

## 11. 附录

### 附录 A：PromQL 编写速查（常用模式）

```promql
# 磁盘使用率（百分比）
(1 - node_filesystem_avail_bytes{fstype!~"tmpfs|overlay|squashfs"} / node_filesystem_size_bytes{fstype!~"tmpfs|overlay|squashfs"}) * 100 > 80

# CPU 使用率（5 分钟均值，排除 idle）——单行等价于 100 - avg(rate(idle)) * 100
(1 - avg by (instance) (rate(node_cpu_seconds_total{mode="idle"}[5m]))) * 100 > 85

# 内存可用率（百分比）
(node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes) * 100 < 15

# 负载超过核数 1.5 倍（1m 负载）
node_load1 > count by (instance) (node_cpu_seconds_total{mode="idle"}) * 1.5

# 网络错误速率
rate(node_network_receive_errs_total{device!~"lo|veth.*|docker.*"}[5m]) > 1

# HTTP 拨测失败（blackbox_exporter）
probe_success{job="blackbox-http"} == 0

# 目标本身 down（任何 job 通用）
up == 0

# 预测磁盘 4 小时内写满（容量类，可设为 warning）
predict_linear(node_filesystem_avail_bytes{fstype!~"tmpfs|overlay|squashfs"}[6h], 4*3600) < 0
```

### 附录 B：group 结构与 `for` 选择速查

| 场景 | 推荐 `for` | 说明 |
|---|---|---|
| 资源容量类（磁盘/inode） | 5–10m | 趋势型，允许持续观察 |
| 资源饱和度（CPU/内存/负载） | 2–10m | 短时峰值不告警 |
| 可用性类（up/down、拨测） | 1–3m | 不能太慢，P0 关注 |
| 错误率/延迟（业务 SLO） | 5–10m | 避免单个慢请求触发 |
| 拨测单次失败 | 0（用计数表达式） | 用 `count_over_time` 或连续次数替代 |

### 附录 C：参考文档

- SOP-MON-001 监控对象接入 SOP（target 标签来源）
- SOP-MON-003 告警分级与通知路由配置 SOP（severity → 路由）
- SOP-MON-004 告警风暴抑制与聚合 SOP（抑制与分组）
- SOP-MON-010 告警规则评审与定期调优 SOP（噪声率治理）
- Prometheus 官方：Alerting rules / Unit testing rules / PromQL 文档

### 修订记录

| 版本 | 日期 | 修改人 | 修改说明 |
|---|---|---|---|
| v1.0 | 2026-12-29 | lead | 初版发布 |
