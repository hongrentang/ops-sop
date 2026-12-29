# SOP-MON-010 告警规则评审与定期调优 SOP

| 字段 | 内容 |
|---|---|
| SOP 编号 | SOP-MON-010 |
| 文档名称 | 告警规则评审与定期调优 SOP |
| 版本 | v1.0 |
| SOP 类型 | 技术操作型 |
| 生效日期 | 2026-12-29 |
| 编写人 | 运维团队 / lead |
| 评审人 | 监控平台负责人（待签） |
| 适用对象 | 监控平台运维工程师、值班工程师、各业务线 On-call 负责人、SRE |
| 密级 | 内部保密 |
| 复审周期 | 6 个月 |
| 标准执行时长 | 评审会 60 分钟 + 调优实施 60–120 分钟 |
| 紧急路径时长 | 15 分钟（仅紧急静默或回滚已生效规则） |

---

## 1. 目的与适用范围

**目的**：建立告警规则“评审—灰度—度量—调优—复盘”的闭环，用可量化指标（准确率、误报率、MTTA、噪声告警数）衡量告警质量，降低告警疲劳，保证真正紧急的告警被及时响应，同时让规则变更可追溯、可审计、可回滚。

**适用范围**：Prometheus 告警规则文件（`/etc/prometheus/rules/*.rules.yml`）的所有新增、修改、删除；月度评审会与季度调优；告警质量统计脚本；规则 Git 版本管理；阈值与 `for` 调整；灰度生效与复盘记录。
**不适用范围**：告警通知路由与抑制/静默配置的日常维护（见 SOP-MON-003/004）；告警分级定义（团队告警分级规范）；拨测目标与模块配置（见 SOP-MON-008）；监控系统自身高可用（见 SOP-MON-009）。

**统一技术基线**：Prometheus + Alertmanager + Grafana + Promtail/Loki + SkyWalking/Jaeger + blackbox_exporter；执行环境「堡垒机 / 监控主机」，主机 Linux。

---

## 2. 术语

| 术语 | 说明 |
|---|---|
| 告警质量度量 | 用告警总数、准确率、误报率、MTTA、MTTR、静默次数等指标评价告警是否“有用” |
| 准确率（Precision） | 有效告警数 / 告警总数 × 100%；有效 = 值班确认需要人工介入或真实故障 |
| 误报率（FPR） | 误报告警数 / 告警总数 × 100%；误报 = 系统正常但触发的告警（需静默/忽略的） |
| MTTA | 从告警触发到值班确认（Acknowledge）的平均时间，分钟 |
| 噪声告警 | 单位周期内同一规则触发 ≥ 5 次且均被静默或忽略的告警 |
| `for` 字段 | 规则持续满足条件的等待时间，用于过滤瞬时抖动 |
| 灰度生效 | 新/改规则先在非关键路由（如 `severity=info` 或仅通知值班群不发电话）运行 ≥ 7 天再转正式 |
| 规则版本库 | 用 Git 管理规则文件的仓库，每次变更一条 commit，可 diff、可回滚 |

---

## 3. 角色与职责（RACI）

| 活动 | 规则 Owner（业务 On-call） | 监控平台运维（执行） | 监控平台负责人 | 值班经理 |
|---|---|---|---|---|
| 规则新增/修改申请与理由 | **R** | C | A | I |
| 月度告警质量数据统计与准备 | C | **R** | A | I |
| 评审会主持与决议 | C | **R** | **A** | C |
| 规则修改实施与灰度配置 | C | **R** | A | I |
| 灰度效果复核 | **R** | R | A | I |
| 紧急静默/回滚决策 | I | R | C | **A** |
| 评审记录归档与公示 | I | **R** | I | C |

R=执行，A=最终负责，C=被咨询，I=被通知。

---

## 4. 前置条件与操作前检查（逐项勾选）

| # | 检查项 | 判定标准 | 不合格去向 |
|---|---|---|---|
| 1 | 评审会已排期 | 每月最后一个周三 15:00，提前 3 个工作日发出议程（规则条数 ≥ 1） | 延期需值班经理同意并记录 |
| 2 | 数据已统计 | 评估脚本已产出上月告警总数、Top10 噪声规则、准确率/误报率/MTTA，数据来自 Prometheus+Alertmanager（不是手工估算） | 未产出不得开会，补跑脚本 |
| 3 | 申请清单就绪 | 每条规则变更含：规则名、Owner、变更类型（新增/改阈值/改 for/删除）、期望效果、影响路由 | 缺项退回申请人 |
| 4 | 规则版本库可用 | `git -C /data/ops/monitoring-rules status` 干净，最近一次提交与线上一致（`diff` 为空） | 先同步再开会，避免基线混乱 |
| 5 | 关键规则清单已确认 | 核心业务 P1 规则（如 `ServiceDown`）变更需业务 On-call + 平台负责人双签 | 缺签不得实施 |
| 6 | 变更单 | 规则实施变更单已建（L2/L3），单号写入 `<变更单号>` | 无单号不得实施 |
| 7 | 冻结期 | 距大促/节假日/重要活动 ≤ 3 天或处于故障复盘期 → 仅允许降低误报的规则变更，禁止新增/收紧阈值 | 违者延后到解冻 |
| 8 | 备份 | 规则目录已备份到 `/data/backup/rules/rules-$(date +%F).tgz` | 备份失败不得实施 |
| 9 | promtool 可用 | `promtool --version` 正常 | 缺失则从同版本 Prometheus 包提取 |
| 10 | 回滚点 | 规则 Git 库有 `tag` 或 `git rev-parse HEAD` 已记录 | 无回滚点不得实施 |

---

## 5. 风险分级、安全检查与审批

**风险等级**：评审会本身为 **L1（低）**（只读统计 + 讨论决议，无需审批，留记录）。规则实施：修改阈值/`for`/标签、灰度新增为 **L2（中）**，审批：值班负责人 + 规则 Owner，通知值班；新增/修改 `severity=critical` 或影响 P1 路由、删除规则、批量修改 ≥ 5 条为 **L3（高）**：变更委员会/经理审批 + 双人复核 + 回滚预案 + 灰度验证。紧急静默/回滚为 **L2 快速通道**：值班经理口头批准，事后 24 小时内补记录。

**冻结期**：大促/节假日/重要活动前 3 天起冻结新增和收紧类规则变更；故障复盘后 2 周内禁止在同服务上收紧阈值（防止掩盖问题）。

**安全检查项**：

| 类别 | 检查内容 | 要求 |
|---|---|---|
| 数据 | 评审统计与记录中不得出现真实客户数据；告警标注（annotations）中不含手机号、Token、内部 IP 明细 | 使用脱敏摘要；敏感详情放 `<vault:...>` 或内网 runbook 链接 |
| 权限 | 规则版本库为私有 Git，仅 `ops` 组可写；生产规则目录权限 644、属主 `prometheus`；执行账号 `opsdeploy` 经 sudo | 禁止个人账户直接改生产规则目录 |
| 网络 | 评审统计所需 API（Prometheus 9090、Alertmanager 9093）仅运维网段可达 | 不得对公网暴露 |
| 生产安全 | 任何规则写入前必须 `promtool check rules`；写入后先灰度路由再正式；每次改动记 commit 与变更单号 | 每步三段式 |
| 告警合规 | 每条规则必须有 `severity`、`team`、`summary`、`runbook` 四个标签/注解，缺失不得合入 | 评审清单第 1 项卡点 |

**双人复核签字点**：规则写入 Git 并合并前（服务端 MR 评审）、规则 reload 后验证通过后。

**二次确认**：所有 ⚠️ 命令前手工输入 `CONFIRM-<变更单号>`。

---

## 6. 执行步骤

### 6.1 变量表

| 变量名 | 含义 | 示例值 |
|---|---|---|
| `<变更单号>` | 规则实施工单号 | CHG-2026-1229-055 |
| `<评审月份>` | 评审统计月份 | 2026-11 |
| `<Prometheus地址>` | Prometheus 入口 | prom.ops.internal:9090 |
| `<Alertmanager地址>` | Alertmanager 入口（Thanos 场景为 `mon-03:9093`） | mon-03:9093 |
| `<规则库目录>` | Git 规则库本地路径 | /data/ops/monitoring-rules |
| `<规则目录>` | 生产规则目录 | /etc/prometheus/rules |
| `<规则文件>` | 待变更规则文件 | mysql.rules.yml |
| `<规则名>` | 规则 alert 名 | MySQLTooManySlowQueries |
| `<Owner>` | 规则负责人 | 赵六（DBA 组） |
| `<灰度天数>` | 灰度观察天数 | 7 |
| `<通知群>` | 评审与被咨询渠道 | #ops-alert-review |
| `<错误预算阈值>` | 月度误报率红线 | 15% |

### 6.2 阶段一：告警质量数据统计（评审前 3 个工作日，只读）

**[执行环境: 堡垒机 → 监控主机] [账号: opsro（只读）]**

```bash
# 1) 拉取上月告警列表（Alertmanager API v2，仅已 firing/已解决告警；按 startsAt 过滤）
mkdir -p /data/ops/review/<评审月份> && cd /data/ops/review/<评审月份>
curl -fsSG "http://<Alertmanager地址>/api/v2/alerts?silenced=false&inhibited=false&active=false" \
  -o alerts_raw.json
jq -r --arg m "<评审月份>" '[.[] | select(.startsAt[:7]==$m)] | length' alerts_raw.json
```

**预期输出**：返回上月告警条数（数值 > 0；为 0 说明 API 过滤条件错，需排查）。
**判据/失败去向**：返回 JSON 解析错 → 检查 Alertmanager 版本与 API 路径；数量明显异常 → 与 Prometheus `/api/v1/alerts` 对照。

```bash
# 2) 按规则聚合：发起次数、未解决次数、被静默次数（Top 10 噪声规则）
jq -r --arg m "<评审月份>" '
  [.[] | select(.startsAt[:7]==$m)] | group_by(.labels.alertname)
  | map({alert: (.[0].labels.alertname), count: length,
         silenced: ([.[] | select(.status.state=="suppressed")] | length),
         severity: (.[0].labels.severity // "NONE"), team: (.[0].labels.team // "NONE")})
  | sort_by(-.count) | .[:10][] | [.alert, .count, .silenced, .severity, .team] | @tsv' alerts_raw.json \
  | column -t -s $'\t' | tee top10_noise.tsv
```

**预期输出**：10 行（或全部规则数 < 10），含告警名/次数/静默数/级别/团队；出现 `count ≥ 5 且 silenced = count` 的规则即“噪声候选”。
**判据/失败去向**：`silenced` 字段全 0 但实际有大量静默 → 静默状态需查 `/api/v2/silences` 单独拉取，改为两张表合并统计。

```bash
# 3) 准确率 / 误报率 / MTTA（值班确认数据来自工单/告警确认记录导出 confirm.csv：alertname,startsAt,ackAt,valid）
# confirm.csv 由值班在工单系统导出或告警平台确认记录导出，包含 alertname,startsAt,ackAt(分钟差),valid(1有效/0误报)
awk -F, 'NR>1 {tot++; if($4==1) ok++; s+=$3} END {printf "total=%d precision=%.1f%% fpr=%.1f%% mtta=%.1fmin\n", tot, ok/tot*100, (tot-ok)/tot*100, s/tot}' confirm.csv \
  | tee quality_metrics.txt
```

**预期输出**：`total=... precision=...% fpr=...% mtta=...min`。
**判据/失败去向**：`fpr` > `<错误预算阈值>`（15%）→ 强制进入本月调优议题并标记为高优先；`precision` < 70% → 同上；MTTA > 15 分钟 → 路由或值班响应议题。

**告警质量度量定义（固定口径，写进评审表）**：

| 指标 | 公式 | 目标 |
|---|---|---|
| 准确率 | 有效告警 / 告警总数 × 100% | ≥ 85% |
| 误报率 | 误报告警 / 告警总数 × 100% | ≤ 15% |
| MTTA | Σ(ackAt − startsAt) / 告警总数 | ≤ 10 分钟（P1 ≤ 5 分钟） |
| 噪声规则数 | 月度触发 ≥ 5 次且 100% 被静默/忽略的规则数 | 0 |
| 规则总数 / 新增 / 删除 | 月末数 = 月初 + 新增 − 删除（对账） | 每月核对一致 |
| 无效规则占比 | 连续 90 天从未触发的规则 / 规则总数 | ≤ 20%（超则纳入评审删除/降级） |

### 6.3 阶段二：规则评审会（60 分钟，L1）

**议程与流程**：

| 顺序 | 时长 | 议题 | 主持/输入 | 决议输出 |
|---|---|---|---|---|
| 1 | 5 min | 上月质量指标回顾（6.2 产出） | 平台运维 | 是否触发红色指标，标记高优先议题 |
| 2 | 15 min | Top 10 噪声 / 误报规则逐条确认 | 规则 Owner 说明业务背景 | 每条结论：调阈值 / 调 `for` / 删除 / 保留并加静默 |
| 3 | 20 min | 新增/修改申请逐条评审 | 申请人陈述理由与期望效果 | 通过 / 修改后通过 / 驳回（附理由） |
| 4 | 10 min | 无效规则（90 天未触发）与覆盖盲区 | 平台运维 | 删除 / 降级 `info` / 保留并说明 |
| 5 | 5 min | 变更排期与灰度计划（谁实施、何时、灰度几天） | 平台运维 | 写入实施排期表 |
| 6 | 5 min | 复盘遗留项与上次评审行动项跟踪 | 值班经理 | 未闭环项标注负责人与截止日 |

**规则评审清单（每条规则逐项勾选，不通过不得合入）**：

| # | 检查项 | 判定标准 |
|---|---|---|
| 1 | 四要素齐全 | 有 `severity`、`team`、`summary`、`runbook` 四个标签/注解 |
| 2 | 触发即行动 | 值班收到后 5 分钟内能按 runbook 执行 ≥ 1 个具体动作（否则改 `info` 或删除） |
| 3 | 表达式正确 | `promtool check rules` 通过；`expr` 在测试环境/历史数据上能复现预期触发 |
| 4 | 阈值有依据 | 阈值来自历史数据 P95/P99 或容量基线，注明样本窗口（≥ 14 天） |
| 5 | `for` 合理 | 抖动类指标 `for` ≥ 5m；瞬时故障类可 1–2m 且 `severity=critical` 有依据 |
| 6 | 标签规范 | 不用高基数指标（用户 ID、request_id）做标签；`cluster`/`service` 与大盘一致 |
| 7 | 告警风暴防护 | 同规则聚合 `group_by` 合理；与 `inhibit_rules` 不冲突；不会 1 分钟内 > 10 条 |
| 8 | 标注可执行 | `summary` 含指标值与实例；`runbook` 指向 SOP 编号或 URL（可达） |
| 9 | 不重复告警 | 与现有规则无语义重叠（如 `CPUHigh` 与 `LoadHigh` 同时覆盖同一场景需说明） |
| 10 | 不误触静默 | 与当前活跃静默不冲突致永久沉默（评审时查 `/api/v2/silences`） |

### 6.4 阶段三：规则版本管理（Git，只读演练 → 提交 → 合并）

**[执行环境: 堡垒机 → 监控主机] [账号: opsdeploy（sudo 提权）]**

```bash
# 1) 同步规则库与生产目录，确认基线一致（只读）
R=<规则库目录>; P=<规则目录>
git -C "$R" fetch --prune && git -C "$R" status -sb
diff -rq "$R/rules" "$P" --exclude='*.bak-*' && echo "IN_SYNC" || echo "OUT_OF_SYNC"
```

**预期输出**：`IN_SYNC`；`git status` 干净。
**判据/失败去向**：`OUT_OF_SYNC` → 先走第 8 节 8.1 定位是谁绕过流程改了线上；禁止直接覆盖，需补提交并评审。

```bash
# 2) 从 main 建变更分支，修改规则文件（示例：调 threshold 与 for）
cd "$R" && git switch -c "chg/<变更单号>-<规则名>" main
cp -a "rules/<规则文件>" "/tmp/<规则文件>.bak-$(date +%F)"
# 编辑 rules/<规则文件>：修改 expr 阈值/ for / 标签，示例见附录 A
# 3) 校验（先校验再提交）
promtool check rules "rules/<规则文件>" | tail -n 2
git diff --stat && git diff rules/<规则文件>
git add rules/<规则文件>
git commit -m "chg(<变更单号>): tune <规则名> (owner=<Owner>, review=<评审月份>)"
git push -u origin "chg/<变更单号>-<规则名>"
```

**预期输出**：`promtool check rules` 输出 `SUCCESS: ... rules found`；`git diff` 仅包含目标规则改动；push 成功。
**判据/失败去向**：校验失败 → 修正后重跑，不提交；diff 含无关文件 → `git restore` 后重做；push 被拒 → 检查权限/分支保护。

```bash
# 4) 合并前双人复核（服务端 MR）：复核人检查 diff 与评审决议一致后 Approve
# 5) 合并并打回滚点标签
cd "$R" && git switch main && git pull --ff-only
git merge --no-ff "chg/<变更单号>-<规则名>" -m "merge <变更单号>"
git tag "pre-<变更单号>" HEAD~1 && git push origin main --tags
git rev-parse HEAD | tee /tmp/rules_head.txt
```

**预期输出**：main 新 commit 存在；tag `pre-<变更单号>` 指向变更前 commit。
**判据/失败去向**：merge 冲突 → 人工解决并重新跑 `promtool check rules`；tag 失败 → 记录 `git rev-parse HEAD~1` 作为回滚点。

### 6.5 阶段四：调优实施——先观测 → 调整 → 灰度生效（⚠️ 危险：改规则 + reload）

**调优顺序（固定）**：① 先观测（只读查历史触发率与指标分布）→ ② 阈值/`for` 调整 → ③ 写入文件并校验 → ④ 灰度生效 → ⑤ 观察 `<灰度天数>` 天后转正式 → ⑥ 复盘。

**① 观测（只读）**：

```bash
# 查询近 14 天该指标的 P95/P99 与当前值，确定阈值依据
END=$(date +%s); START=$((END-14*86400))
curl -fsSG "http://<Prometheus地址>/api/v1/query_range" \
  --data-urlencode 'query=histogram_quantile(0.99, sum(rate(mysql_global_status_slow_queries_bucket[5m])) by (le))' \
  --data-urlencode "start=$START" --data-urlencode "end=$END" --data-urlencode 'step=300' \
  | jq -r '.data.result[0].values[-5:][] | "\(.[0]|todate) \(.[1])"' | tail -n 5
```

**预期输出**：近 14 天趋势点，末 5 个点可用于定阈值（例如 P99 峰值 80，则阈值取 100）。
**判据/失败去向**：查询无数据 → 指标名/标签错，禁止凭经验定阈值，退回申请人与开发核对指标名。

**②③ 写入并校验（⚠️ 危险：覆盖生产规则文件）**：

```bash
# ⚠️ 危险：写入生产规则目录并 reload（需 CONFIRM-<变更单号>）
read -r -p "输入 CONFIRM-<变更单号>: " CFM; [ "$CFM" = "CONFIRM-<变更单号>" ] || exit 1
sudo cp -a "<规则库目录>/rules/<规则文件>" "/tmp/<规则文件>.new"
promtool check rules "/tmp/<规则文件>.new" | tail -n 2
sudo install -o prometheus -g prometheus -m 644 "/tmp/<规则文件>.new" "<规则目录>/<规则文件>"
sudo curl -fsS -X POST "http://<Prometheus地址>/-/reload" && echo RELOADED
curl -fsSG "http://<Prometheus地址>/api/v1/rules" | jq -r --arg n "<规则名>" '.data.groups[].rules[] | select(.name==$n) | "\(.name) for=\(.duration) state=\(.state) health=\(.health)"'
```

**预期输出**：`SUCCESS`；`RELOADED`；新规则 `health=ok`，`for` 为调整后的值。
**判据/失败去向**：reload 失败 → 按第 9 节回滚到 `pre-<变更单号>`；规则 `health=err` → 查 `lastError`，不生效并回滚。

**④ 灰度生效（L3 场景必须）**：新/改的 `critical` 规则先在副本规则文件中以 `severity: info` + `team: ops` 运行，或临时把路由指向 `#ops-alert-review` 群（不发电话）观察 `<灰度天数>`；灰度期内每日记录触发次数与有效性，期满评审会确认后转正式。灰度期间禁止对同规则二次改阈值。

### 6.6 阶段五：复盘（灰度期满 7 天内）

填写《规则变更复盘记录》：变更前/后触发次数、有效性、误报数、对值班影响、是否达到期望效果、下一步（保留/再调/回退）。连续 2 轮调优仍未达标的规则，调整为降级或删除。

### 6.7 阶段六：评审记录与审计归档

保存 6.2 统计产出、6.3 评审表（附录 B）、Git commit 与 tag、6.5 验证输出到 `/data/ops/audit/mon/rule-review/<评审月份>/`，并在 `<通知群>` 公示本月决议。

---

## 7. 验证方法

| 验证项 | 方法 | 通过判据 |
|---|---|---|
| 统计数据完整 | 6.2 全部产出文件 | `top10_noise.tsv`、`quality_metrics.txt` 存在且非空 |
| 质量红线 | 误报率 / 准确率 | 误报率 ≤ 15%、准确率 ≥ 85%（超出则列为本月调优） |
| 评审覆盖 | 评审表条目数 | 上月 Top10 噪声规则 100% 有结论 |
| 规则校验 | `promtool check rules` | 全部 `SUCCESS` |
| 规则生效 | `/api/v1/rules` | 目标规则 `health=ok`，`for` 与 Git 一致 |
| Git 可追溯 | `git log --oneline -5` | 每次变更 commit 含变更单号与 Owner |
| 基线同步 | `diff -rq` | 生产目录与 Git `main` 差异为 0 |
| 灰度效果 | 灰度期触发统计 | 与新阈值预期一致；误报数下降 ≥ 50% 为目标 |
| 审计完整 | 第 10 节字段 | 无空字段 |

---

## 8. 异常处理

| # | 现象 | 判定 | 处置 | 升级 |
|---|---|---|---|---|
| 8.1 | 生产规则与 Git 不一致 | 6.4 第 1 步 `OUT_OF_SYNC` | 用 `diff` 找出差异规则，查明操作人/变更单；差异需补评审或恢复 Git 版本；审计记录绕过流程事件 | 平台负责人 |
| 8.2 | reload 后规则未更新 | `/api/v1/rules` 仍为旧值 | 确认 reload 返回 200 且 `--web.enable-lifecycle` 开启；`journalctl -u prometheus` 查加载错误；规则文件权限/属主错则修正 | 15 分钟未解 → 平台负责人 |
| 8.3 | 新规则误报率超 15% | 灰度期统计 | 立即回滚到 `pre-<变更单号>` tag（见第 9 节），规则 Owner 分析表达式/阈值 | 值班经理 |
| 8.4 | 规则导致告警风暴（> 10 条/分钟） | Alertmanager 告警数突增 | 立即 Alertmanager 静默该 `alertname` 30 分钟（带工单号）或回滚；检查表达式是否丢了聚合维度 | 立即升级值班经理 |
| 8.5 | `promtool check rules` 报错 | 语法/标签表达式错 | 不写入生产，Git 分支内修正；常见为 `expr` 引号、`$labels` 拼写、`for` 单位 | 申请人 |
| 8.6 | 评审会数据缺失 | `confirm.csv` 未导出 | 会前用工单系统/告警平台确认记录补导；仍缺失则该月 MTTA 标“不可得”并记录原因，不得估算 | 值班经理 |
| 8.7 | 规则误删 | `/api/v1/rules` 缺少现有规则 | 从 `pre-<变更单号>` tag 或 `/data/backup/rules/rules-<日期>.tgz` 恢复并 reload | 15 分钟未解 → 平台负责人 |
| 8.8 | 90 天未触发规则误删业务关键规则 | 评审建议删除但 Owner 提出异议 | 不删除，降级为 `info` 并加 Owner 确认；连续 180 天未触发再议 | 值班经理裁决 |

---

## 9. 回滚方案

| 项目 | 内容 |
|---|---|
| 触发条件 | 新/改规则误报率 > 15% 或误报绝对数 > 20 条/月；告警风暴 > 10 条/分钟；关键规则缺失导致漏报（值班确认）；reload 后规则 `health=err`；L3 窗口内业务异常与规则相关 |
| 回滚步骤 | ① 若正在风暴：Alertmanager 静默该 `alertname` 30 分钟（记录工单号）；② `git -C <规则库目录> checkout pre-<变更单号> -- rules/<规则文件>` 或 `sudo cp -a /data/backup/rules/rules-<日期>.tgz` 解压恢复；③ `promtool check rules <规则目录>/<规则文件>`；④ `sudo curl -fsS -X POST "http://<Prometheus地址>/-/reload"`（⚠️ 需 `CONFIRM-<变更单号>`）；⑤ 第 7 节 4、5 项验证；⑥ Git 提交回滚 commit 并打 tag `rollback-<变更单号>` |
| 回滚验证 | 目标规则恢复变更前 `expr`/`for`；`health=ok`；告警数量回落至基线 ±20%；误报消失 |
| 回滚时限 | 发现后 15 分钟内；紧急静默 5 分钟内 |
| 回滚后动作 | 评审会记录回滚原因；规则 Owner 重新准备申请；保留 `pre-<变更单号>` tag 与备份 90 天 |

---

## 10. 审计记录

| 字段 | 填写要求 |
|---|---|
| 评审月份 / 评审会日期 | 精确到日，会议时长 |
| 参会人（角色） | 平台运维、规则 Owner、值班经理 |
| 上月质量指标 | 告警总数、准确率、误报率、MTTA、噪声规则数 |
| 评审条目清单 | 每条：规则名、变更类型、Owner、结论（通过/修改/驳回） |
| 实施单号 / 风险等级 | 第 5 节 |
| 操作人 / 复核人 / 堡垒机会话 ID | 真实姓名 + 会话 ID |
| Git commit / tag | 变更提交与回滚点 |
| 灰度天数与效果 | 触发数、有效/误报数 |
| 执行结果 | 成功 / 失败 / 回滚（命中第 8/9 节编号） |
| 验证结果 | 第 7 节逐项 |

- **归档路径**：`/data/ops/audit/mon/rule-review/<年>/<评审月份>/`（统计文件、评审表、diff、验证输出）
- **留存周期**：≥ 2 年；涉及 P1 漏报/误报事件的留存至事件闭环后 3 年
- **权限**：`ops` 组只读；审计可导出；Git 私有库保留全部历史

---

## 11. 附录

### 附录 A：规则调优 diff 示例

```diff
 # rules/mysql.rules.yml
 - alert: MySQLTooManySlowQueries
   expr: sum(rate(mysql_global_status_slow_queries[5m])) by (instance) > 5
-  for: 2m
+  for: 10m
   labels:
     severity: warning
     team: dba
+  annotations:
+    runbook: "SOP-MON-010 第8节 / runbook dba#slow-query"
     summary: "MySQL 慢查询过多 {{ $labels.instance }} 当前={{ $value | printf \"%.1f\" }}/s"
```

### 附录 B：规则评审记录表模板（可直接贴入工单/会议纪要）

```markdown
# 告警规则评审记录 — ____年__月
日期：____-__-__  主持：______  参会：______
## 1. 上月质量指标
| 指标 | 数值 | 目标 | 是否达标 |
|---|---|---|---|
| 告警总数 | | — | — |
| 准确率 | % | ≥85% | |
| 误报率 | % | ≤15% | |
| MTTA | min | ≤10 | |
| 噪声规则数 | | 0 | |

## 2. 评审条目
| # | 规则名 | 变更类型 | 申请人/Owner | 结论 | 理由/条件 | 实施单号 | 灰度截止 |
|---|---|---|---|---|---|---|---|
| 1 | | | | 通过/修改/驳回 | | | |

## 3. 行动项跟踪
| 行动项 | 负责人 | 截止日 | 状态 |
|---|---|---|---|
| | | | |
```

### 附录 C：告警质量评估脚本 `alert_quality_report.sh`（只读 + dry-run）

```bash
#!/usr/bin/env bash
# 用法: alert_quality_report.sh --am <Alertmanager地址> --month <YYYY-MM> --out <目录> [--dry-run]
set -euo pipefail
DRY_RUN=0; AM=""; MONTH=""; OUT="/data/ops/review"
while [[ $# -gt 0 ]]; do case "$1" in
  --dry-run) DRY_RUN=1; shift ;; --am) AM="$2"; shift 2 ;;
  --month) MONTH="$2"; shift 2 ;; --out) OUT="$2"; shift 2 ;;
  *) echo '{"level":"ERROR","msg":"unknown arg"}'; exit 2 ;;
esac; done
log(){ printf '{"time":"%s","host":"%s","action":"%s","result":"%s"}\n' "$(date -Is)" "$(hostname)" "$1" "$2"; }
[[ -n "$AM" && -n "$MONTH" ]] || { log "args" "FAIL"; exit 2; }
if [[ "$DRY_RUN" == "1" ]]; then log "report" "DRY_RUN(am=$AM month=$MONTH out=$OUT)"; exit 0; fi
mkdir -p "$OUT/$MONTH"
curl -fsSG "http://$AM/api/v2/alerts?silenced=false&inhibited=false&active=false" -o "$OUT/$MONTH/alerts_raw.json" \
  || { log "fetch" "FAIL"; exit 1; }
TOTAL=$(jq -r --arg m "$MONTH" '[.[] | select(.startsAt[:7]==$m)] | length' "$OUT/$MONTH/alerts_raw.json")
jq -r --arg m "$MONTH" '[.[] | select(.startsAt[:7]==$m)] | group_by(.labels.alertname)
  | map({alert:(.[0].labels.alertname), count:length, silenced:([.[]|select(.status.state=="suppressed")]|length)})
  | sort_by(-.count) | .[:10][] | [.alert,.count,.silenced] | @tsv' "$OUT/$MONTH/alerts_raw.json" > "$OUT/$MONTH/top10_noise.tsv"
NOISE=$(awk -F'\t' '$2>=5 && $3==$2 {n++} END {print n+0}' "$OUT/$MONTH/top10_noise.tsv")
log "report" "OK(total=$TOTAL noise_rules=$NOISE)"
echo "$TOTAL" > "$OUT/$MONTH/total.txt"
```

说明：`--dry-run` 只打印参数不取数；JSON 日志含时间/主机/动作/结果；只读幂等；取数失败退出码 1。准确率/误报率/MTTA 依赖值班确认导出 `confirm.csv`，由 6.2 第 3 步 awk 计算。

### 附录 D：参考

- 上位规范：`00-SOP编制规范.md`
- 关联 SOP：SOP-MON-002（指标与阈值配置）、SOP-MON-003（分级与路由）、SOP-MON-004（风暴抑制与聚合）、SOP-MON-008（拨测告警）、SOP-OPS-001（值班交接）

---

## 修订记录

| 版本 | 日期 | 修改人 | 修改说明 |
|---|---|---|---|
| v1.0 | 2026-12-29 | lead | 初版发布 |
