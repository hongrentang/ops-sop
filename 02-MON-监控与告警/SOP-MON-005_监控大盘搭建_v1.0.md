# SOP-MON-005 监控大盘搭建 SOP

| 字段 | 内容 |
|---|---|
| SOP 编号 | SOP-MON-005 |
| 文档名称 | 监控大盘搭建 SOP |
| 版本 | v1.0 |
| SOP 类型 | 技术操作型 |
| 生效日期 | 2026-12-29 |
| 编写人 | 运维团队 / lead |
| 评审人 | 监控负责人（待签） |
| 适用对象 | SRE、监控维护工程师、各团队大盘维护人、值班 On-call（只读） |
| 密级 | 内部保密 |
| 复审周期 | 6 个月 |
| 标准执行时长 | 50 分钟（新建一套服务/主机大盘并发布） |
| 紧急路径时长 | 8 分钟（P1 期间临时加一个应急面板，不超过 5 个动作） |

---

## 1. 目的与适用范围

**目的**：以 Dashboard as Code 方式管理 Grafana 大盘：JSON 源文件入 git、通过 Provisioning 或 API 导入、变量标准化、常用面板模板化、文件夹与权限分级，确保大盘**可复现、可评审、可回滚**，值班人打开即可定位问题。

**适用范围**：Grafana 10.x 及以上，数据源为 Prometheus（uid 固定为 `prometheus-main`）与 Alertmanager（uid 固定为 `alertmanager-main`）；大盘源文件目录 `/opt/monitoring/git/grafana-dashboards/`，通过 `/etc/grafana/provisioning/dashboards/*.yml` 自动加载；覆盖主机（CPU/内存/磁盘/网络）、服务（QPS/延迟/错误率）、告警状态、容量概览四类大盘。

**不适用范围**：Grafana 自身 HA 与数据库备份见 SOP-MON-009；告警规则（SOP-MON-002）；通知路由（SOP-MON-003）；数据源账号权限审批（由 Grafana 管理员按平台权限流程执行）。

---

## 2. 术语

| 术语 | 说明 |
|---|---|
| Dashboard as Code | 大盘以 JSON 文件为唯一事实来源（SoT），界面改动必须回写 JSON 并提交 git |
| Provisioning | Grafana 启动/定时从目录加载数据源与大盘配置的机制，`allowUiUpdates: false` 表示界面不可直接改 |
| uid | 大盘与数据源的全局唯一 ID，发布后不可修改（链接、告警面板、书签都引用它） |
| 变量（Variables） | 面板查询参数，如 `$instance`、`$env`、`$team`，来自 Prometheus label_values 查询 |
| `$__rate_interval` | Grafana 自适应 rate 窗口变量，避免小时间范围下 `rate()` 窗口不足 |
| Panel | 面板（graph/timeseries/stat/table/row），JSON 中 `panels[]` |
| Folder | 文件夹，权限与组织边界；命名 `TEAM-<team>`、`OPS-<域>` |
| 模板变量链接 | Panel 的 `data.links` 带 `var-<name>=${__value.raw}` 跳转，用于大盘间联动 |

---

## 3. 角色与职责（RACI）

| 活动 | 大盘维护人（SRE） | 监控负责人 | 团队负责人 | Grafana 管理员 |
|---|---|---|---|---|
| 提出大盘需求（看什么、给谁看） | C | I | **R** | — |
| JSON 编写/修改与本地校验 | **R** | C | — | — |
| 大盘评审（变量、查询正确性、无高基数） | R | **A** | C | — |
| 文件夹/权限申请与执行 | R | C | I | **R** |
| Provisioning 导入与发布 | **R** | **R**（复核） | I | I |
| 回滚决策 | R | **A** | I | I |
| 审计归档 | **R** | A | — | I |

R=执行，A=最终负责，C=被咨询，I=被通知。

---

## 4. 前置条件与操作前检查清单

| # | 检查项 | 判定标准 | 不合格去向 |
|---|---|---|---|
| 1 | 变更单 | 已审批，含大盘 uid、文件夹、目标受众 | 不执行 |
| 2 | 数据源可用 | Grafana 数据源 `prometheus-main` 测试通过（Successfully queried） | 找 Grafana 管理员修复（SOP-MON-005 附录 E） |
| 3 | 指标与标签已确认 | 计划使用的每个 PromQL 在 Explore 中返回 ≥ 1 行，变量 `label_values` 返回 ≥ 1 个值 | 参照 SOP-MON-001/002 补采集/规则，缺指标的 panel 不写进大盘 |
| 4 | 命名规范 | 大盘 uid = `team-<team>-<domain>`（小写、连字符，如 `team-order-host-overview`）；标题含团队与用途 | 修正命名 |
| 5 | 文件夹存在 | `TEAM-<team>` 已创建且当前账号有 Editor 权限 | 向 Grafana 管理员申请（6.3） |
| 6 | 权限最小化 | 执行账号 `ops-alert` 在 Grafana 为 Editor（仅所属文件夹）；发布用 Editor，授予 Viewer 走管理员 | 无权限 → 申请，不得借用管理员账号 |
| 7 | 基线备份 | 已导出当前线上大盘 JSON 到 git（`git status` 干净） | 先导出并提交 |
| 8 | 模板规范 | 变量按 6.4 顺序定义；每个 panel 有 `description`（查询思路一句话） | 补全 |
| 9 | 高基数检查 | 面板查询不使用未聚合的 `instance` 作为唯一 series 展示（单 panel series ≤ 50） | 加 `topk`/`sum by` 或变量过滤 |
| 10 | 变更窗口 | 不在冻结期；发布安排在 10:00–17:00 | 顺延 |

---

## 5. 风险分级、安全检查与审批

| 项目 | 要求 |
|---|---|
| 风险等级 | 新增/修改个人或团队大盘（只读展示）：L2；修改共享大盘（值班总览/生产核心）、数据源配置、文件夹权限：L3；删除大盘、批量改权限、修改 `provisioning` 机制：L3（删除需额外双人复核，等同 L4 流程） |
| 审批 | L2：监控负责人 + 维护人复核；L3：变更委员会 + 双人复核 + 回滚预案 |
| 冻结期 | 大促/节假日/重要活动前 3 天冻结；P1 期间只允许新增应急 row，
不改既有 panel 查询 |
| 数据安全检查 | 大盘标题/描述不写客户名称、IP 与业务敏感值；数据源连接串用 `<vault:...>` 引用；不把 Grafana 管理员密码写入 JSON 或脚本 |
| 权限安全检查 | 执行账号 Editor；Grafana 管理员账号仅用于创建文件夹与授权，且经堡垒机；读者默认 Viewer；匿名访问关闭；`GF_AUTH_ANONYMOUS_ENABLED=false` 已核查 |
| 网络安全检查 | Grafana 仅内网 3000 端口，通过堡垒机/内网反代访问；不新开放端口；API 调用带 token 且 token 存放 `<vault:monitoring/grafana/api-token>` |
| 生产安全检查 | 改前 `GET /api/dashboards/uid` 导出备份并 `git commit`；发布用 `overwrite=false` 先试导入冲突检测；`dry-run` 验证 JSON；发布后逐 panel 打开验证 |
| 二次确认 | 导入/覆盖线上大盘前，手工输入 `CONFIRM-<变更单号>`；删除大盘输入 `DELETE-<变更单号>` |

---

## 6. 执行步骤

### 6.1 变量表

```bash
export CHG_ID="CHG-20261229-005"
export GF_URL="http://grafana.internal:3000"
export GF_TOKEN="$(vault kv get -field=token secret/monitoring/grafana/api-token)"   # 通过 vault CLI 临时获取，不落盘
export REPO_DIR="/opt/monitoring/git/grafana-dashboards"
export DASH_UID="team-order-host-overview"
export DASH_FILE="${REPO_DIR}/team-order/${DASH_UID}.json"
export FOLDER_UID="team-order"
export FOLDER_TITLE="TEAM-order"
export PROV_CFG="/etc/grafana/provisioning/dashboards/monitoring.yaml"
export BAK_DATE="$(date +%F)"
```

| 变量 | 含义 | 示例值 |
|---|---|---|
| CHG_ID | 变更单号 | CHG-20261229-005 |
| GF_URL | Grafana 内网地址 | http://grafana.internal:3000 |
| GF_TOKEN | Grafana Service Account token（vault 临时读取） | `<vault:monitoring/grafana/api-token>` |
| REPO_DIR / DASH_FILE | 大盘仓库 / 本次 JSON | /opt/monitoring/git/grafana-dashboards/team-order/team-order-host-overview.json |
| DASH_UID | 大盘唯一 ID | team-order-host-overview |
| FOLDER_UID / FOLDER_TITLE | 文件夹 | team-order / TEAM-order |
| PROV_CFG | provisioning 配置 | /etc/grafana/provisioning/dashboards/monitoring.yaml |

### 6.2 阶段一：只读确认与导出基线

```bash
# [执行环境: 堡垒机 → 监控主机 mon-01（Grafana 同机部署）] [账号: ops-alert]
ssh ops-alert@mon-01
cd ${REPO_DIR} && git status --short && git pull --ff-only
curl -s -H "Authorization: Bearer ${GF_TOKEN}" "${GF_URL}/api/datasources/uid/prometheus-main" | jq -r '[.name,.type,.url,.uid] | @tsv'
```

**预期输出**：git 工作区干净且为最新；数据源输出 `Prometheus http://127.0.0.1:9090 prometheus-main`。
**判据/失败去向**：token 401 → 找 Grafana 管理员重发 token（8.1）；数据源缺失 → 由管理员创建（附录 E），不得在本 SOP 内改。

导出线上现存大盘作为基线（新增时为空）：

```bash
curl -s -H "Authorization: Bearer ${GF_TOKEN}" "${GF_URL}/api/dashboards/uid/${DASH_UID}" \
  | jq '.dashboard' > /tmp/${DASH_UID}.current.json 2>/dev/null || true
jq -e '.uid' /tmp/${DASH_UID}.current.json >/dev/null 2>&1 && echo "EXISTS" || echo "NEW"
```

**预期输出**：`EXISTS`（修改）或 `NEW`（新建）。
**判据/失败去向**：`EXISTS` 且文件与 git 不一致 → 先提交现状再改（8.2）。

### 6.3 阶段二：文件夹与权限（管理员执行）

```bash
# [执行环境: 堡垒机 → 监控主机] [账号: ops-alert 经管理员授权后使用 service account（权限：Admin 仅限 folders）]
# 创建或查询文件夹
FOUND=$(curl -s -H "Authorization: Bearer ${GF_TOKEN}" "${GF_URL}/api/folders?limit=1000" \
  | jq -r --arg t "${FOLDER_TITLE}" '.[] | select(.title==$t) | .uid')
if [[ -z "$FOUND" ]]; then
  curl -s -X POST -H "Authorization: Bearer ${GF_TOKEN}" -H 'Content-Type: application/json' \
    "${GF_URL}/api/folders" -d "{\"uid\":\"${FOLDER_UID}\",\"title\":\"${FOLDER_TITLE}\"}" | jq -r '[.uid,.title] | @tsv'
else echo "FOLDER_EXISTS ${FOUND}"; fi
```

**预期输出**：输出 `${FOLDER_UID} ${FOLDER_TITLE}` 或 `FOLDER_EXISTS`。
**判据/失败去向**：403 → 无管理员权限，请 Grafana 管理员执行本节；409 → 名称冲突，换 uid。

权限模型（最小权限，固定规则）：

| 角色 | 文件夹权限 | 说明 |
|---|---|---|
| 团队成员（`team-<team>` LDAP 组） | Viewer | 只读看大盘 |
| 团队大盘维护人（2 人） | Editor | 可改面板但经 git 流程 |
| 监控负责人 | Editor + Provisioning 维护 | 复核与发布 |
| Grafana 管理员（2 人） | Admin | 文件夹/权限/数据源 |
| 值班 On-call | Viewer（全部服务大盘） | 应急修改走紧急路径 |

### 6.4 阶段三：编写大盘 JSON（Dashboard as Code）

文件 `${DASH_FILE}` 骨架（完整紧凑样例见附录 A）：

```json
{
  "uid": "team-order-host-overview",
  "title": "订单团队 - 主机概览",
  "tags": ["team-order", "host", "ops"],
  "timezone": "Asia/Shanghai",
  "schemaVersion": 39,
  "version": 1,
  "refresh": "30s",
  "time": { "from": "now-1h", "to": "now" },
  "editable": false,
  "graphTooltip": 1,
  "templating": {
    "list": [
      { "name": "env", "type": "query", "datasource": {"type":"prometheus","uid":"prometheus-main"},
        "query": "label_values(up, env)", "includeAll": false, "multi": false, "current": {"text":"prod","value":"prod"} },
      { "name": "team", "type": "query", "datasource": {"type":"prometheus","uid":"prometheus-main"},
        "query": "label_values(up{env=\"$env\"}, team)", "includeAll": false },
      { "name": "instance", "type": "query", "datasource": {"type":"prometheus","uid":"prometheus-main"},
        "query": "label_values(up{env=\"$env\",team=\"$team\"}, instance)", "includeAll": true, "multi": true, "regex": "/.*/" }
    ]
  },
  "panels": [
    { "type": "row", "title": "主机资源", "gridPos": {"h":1,"w":24,"x":0,"y":0} },
    { "type": "timeseries", "title": "CPU 使用率", "datasource": {"type":"prometheus","uid":"prometheus-main"},
      "gridPos": {"h":8,"w":12,"x":0,"y":1},
      "targets": [ { "expr": "(1 - avg by (instance) (rate(node_cpu_seconds_total{env=\"$env\",team=\"$team\",instance=~\"$instance\",mode=\"idle\"}[$__rate_interval]))) * 100",
                     "legendFormat": "{{instance}}" } ],
      "fieldConfig": { "defaults": { "unit": "percent", "max": 100, "min": 0,
        "thresholds": {"mode":"absolute","steps":[{"color":"green","value":null},{"color":"orange","value":80},{"color":"red","value":90}]} },
        "overrides": [] },
      "description": "按实例汇总的 CPU 使用率（5 分钟等效均值），80% 橙 90% 红，与 SOP-MON-002 阈值一致" },
    { "type": "timeseries", "title": "内存使用率", "datasource": {"type":"prometheus","uid":"prometheus-main"},
      "gridPos": {"h":8,"w":12,"x":12,"y":1},
      "targets": [ { "expr": "(1 - node_memory_MemAvailable_bytes{env=\"$env\",team=\"$team\",instance=~\"$instance\"} / node_memory_MemTotal_bytes{env=\"$env\",team=\"$team\",instance=~\"$instance\"}) * 100",
                     "legendFormat": "{{instance}}" } ],
      "fieldConfig": { "defaults": { "unit": "percent", "max": 100 }, "overrides": [] },
      "description": "内存使用率；阈值 85% 预警、92% 紧急（对应可用率 15%/8%）" },
    { "type": "timeseries", "title": "磁盘使用率（最大分区）", "datasource": {"type":"prometheus","uid":"prometheus-main"},
      "gridPos": {"h":8,"w":12,"x":0,"y":9},
      "targets": [ { "expr": "max by (instance, mountpoint) ((1 - node_filesystem_avail_bytes{env=\"$env\",team=\"$team\",instance=~\"$instance\",fstype!~\"tmpfs|overlay\"} / node_filesystem_size_bytes{env=\"$env\",team=\"$team\",instance=~\"$instance\",fstype!~\"tmpfs|overlay\"}) * 100)",
                     "legendFormat": "{{instance}} {{mountpoint}}" } ],
      "fieldConfig": { "defaults": { "unit": "percent", "max": 100 }, "overrides": [] },
      "description": "各挂载点使用率；80% 预警、90% 紧急" },
    { "type": "timeseries", "title": "网络流量（入/出）", "datasource": {"type":"prometheus","uid":"prometheus-main"},
      "gridPos": {"h":8,"w":12,"x":12,"y":9},
      "targets": [
        { "expr": "sum by (instance) (rate(node_network_receive_bytes_total{env=\"$env\",team=\"$team\",instance=~\"$instance\",device!~\"lo|veth.*|docker.*\"}[$__rate_interval]))",
          "legendFormat": "{{instance}} in" },
        { "expr": "sum by (instance) (rate(node_network_transmit_bytes_total{env=\"$env\",team=\"$team\",instance=~\"$instance\",device!~\"lo|veth.*|docker.*\"}[$__rate_interval]))",
          "legendFormat": "{{instance}} out" } ],
      "fieldConfig": { "defaults": { "unit": "Bps" }, "overrides": [] },
      "description": "非虚拟网卡的总入/出流量" }
  ]
}
```

编写约束（强制）：
1. **uid 稳定**：发布后不得改 uid；标题可改，uid 不可改。
2. **数据源显式**：每个 target 与变量都写 `datasource.uid`，禁止用默认数据源（避免多环境切换错源）。
3. **变量顺序**：`env → team → service(可选) → instance`，后一个依赖前一个；`instance` 允许 All 且 `multi: true`；变量查询必须用 `label_values()`，不用 `query_result` 拼字符串。
4. **查询条件**：所有查询必须带 `env="$env"`、`team="$team"`（服务类加 `service="$service"`）、`instance=~"$instance"`；rate 一律用 `$__rate_interval`，不写死 `[5m]`。
5. **Panel ≤ 50 series**：单 panel 返回 series 超过 50 时用 `topk(20, ...)` 或按实例聚合。
6. **阈值与单位**：CPU/内存/磁盘用 `percent`（0–100），网络用 `Bps`，延迟用 `ms`/`s`；阈值 color 与 SOP-MON-002（80/90 磁盘、85/95 CPU 等）保持一致。
7. **description 非空**：每个 panel 用一句话写清"查什么、阈值含义、对应哪个 SOP"。
8. **告警状态面板**：必须有 1 个 row「当前告警」，内含 Alertmanager 表格（数据源 `alertmanager-main`，查询 `ALERTS`，过滤 `state=firing`）与 Prometheus `ALERTS{alertstate="firing"}` 表格；查询样例见附录 B。
9. **链接联动**：`instance` 面板 data link 指向主机大盘 `team-<team>-host-detail`，带 `var-instance=${__field.labels.instance}`。
10. **editable=false**：provisioning 管控的大盘禁止界面编辑；需要改动时改 JSON 走 git。

### 6.5 阶段四：本地校验与 dry-run 导入

```bash
jq -e '.uid and .panels and (.panels|length>0)' ${DASH_FILE} >/dev/null && echo JSON_OK
# 冲突检测：overwrite=false 试导（未变更返回 200 或 412）
sudo -u grafana /opt/monitoring/scripts/grafana_import_dashboard.sh \
  --url "${GF_URL}" --token-file /etc/grafana/secrets/api-token \
  --file ${DASH_FILE} --folder-uid ${FOLDER_UID} --dry-run
```

**预期输出**：`JSON_OK`；脚本打印 `plan: import uid=<uid> folder=<folder> overwrite=false version=<n>` 及与现有版本的 diff 摘要（新增时 diff 为全量），退出码 0。
**判据/失败去向**：JSON 不合法 → 用 `jq .` 定位；`dry-run` 输出 `conflict=true`（线上 version 高于文件且内容不同）→ 先拉取线上 JSON 合并（8.3），不得直接 overwrite。

### 6.6 阶段五：发布（git → provisioning 生效）

先提交 git，再让 Provisioning 加载（路径 `/opt/monitoring/git/grafana-dashboards/<team>/` 已在 provisioning 的 `options.path` 中）：

```bash
cd ${REPO_DIR} && git add team-order/${DASH_UID}.json && git commit -m "${CHG_ID} dashboard ${DASH_UID}" && git log -1 --stat
```

⚠️ **危险**（发布/覆盖生产大盘）：确认 git diff 中仅本次大盘文件，手工输入 `CONFIRM-${CHG_ID}` 后继续。

```bash
# 通过 Grafana API 正式导入（service account 有 Editor 权限）
sudo -u grafana /opt/monitoring/scripts/grafana_import_dashboard.sh \
  --url "${GF_URL}" --token-file /etc/grafana/secrets/api-token \
  --file ${DASH_FILE} --folder-uid ${FOLDER_UID} --confirm "${CHG_ID}"
```

**预期输出**：日志 `{"ts":"...","action":"IMPORT","result":"ok","uid":"team-order-host-overview","version":N,"status":"success"}`，退出码 0。
**判据/失败去向**：`status=success` 但 version 未递增 → 内容未变化（确认是否真的改对了）；`412 precondition failed` → 线上版本已变，按 8.3 处理；`403` → 权限不足（8.4）。

> 说明：Provisioning 方式（`allowUiUpdates: false`）只需把 JSON 放到 `options.path` 目录，Grafana 每 10 秒（`updateIntervalSeconds`）自动加载，无需 API 导入；API 导入方式用于需要即时生效或尚未接入 provisioning 的文件夹。两种方式不得同时管同一个 uid——本 SOP 统一用 provisioning，API 导入仅用于 `dry-run` 校验与应急。

### 6.7 阶段六：页面验证

浏览器登录 `${GF_URL}`（只读账号 `<vault:monitoring/grafana/readonly>`）：

| # | 操作 | 预期看到 | 不合格去向 |
|---|---|---|---|
| 1 | 进入文件夹 `TEAM-order` → 打开 `DASH_UID` | 标题/uid 正确，无 "Dashboard not found" | 8.4/8.5 |
| 2 | 切换 `env`/`team` 变量 | 下拉选项非空；切换后所有 panel 重新加载 | 变量查询不匹配 → 修 templating 后重新发布 |
| 3 | 勾选 `instance` 的 2 个实例 | 面板只显示选中实例的曲线 | 变量未生效 → 检查 `=~"$instance"` 写法 |
| 4 | 逐一打开每个 panel 的 Inspect → Data | 有 series 返回，无 `Template variable not found` / `Bad Gateway` | 查询错误按 8.5 |
| 5 | CPU/内存/磁盘/网络 4 个面板 | 曲线连续，单位/阈值颜色正确 | 8.6 |
| 6 | 「当前告警」面板 | 列出当前 firing 告警（可与 Alertmanager 页对照） | 8.7 |
| 7 | 点 CPU 面板的实例链接 | 跳转到主机详情大盘并自动带上对应 instance | 修 data link |
| 8 | 大盘 URL 复制给同事打开 | 以 Viewer 身份可看、不可编辑 | 权限问题 → 管理员检查文件夹权限 |
| 9 | 手机端/企业微信打开（如已配置） | 布局正常 | 记录问题，不阻塞发布 |

### 6.8 阶段七：收尾

```bash
cd ${REPO_DIR} && sudo git add -A && sudo git commit -m "${CHG_ID} dashboard ${DASH_UID} verified" || true
sudo git log -3 --oneline
```

**预期输出**：提交记录含变更单号；工作区干净。
**判据/失败去向**：无变更 → 正常（验证阶段未产生改动）。

### 附录 D：紧急路径（P1 期间应急面板，≤ 5 步，8 分钟）

1. 值班经理在故障群批准：`EMERG-<CHG_ID> add emergency row <dash-uid>`。
2. 克隆现有大盘到临时 uid `emergency-<INC_ID>`（不出现在共享文件夹）。
3. 只加 1 个 row + 1–2 个 panel（如请求量/错误率/下游延迟）。
4. 把链接发到故障群，值班 Viewer 直接打开。
5. 故障结束后：删除临时大盘（`DELETE-<CHG_ID>` 二次确认），把有用的 panel 以正式变更并入主线 JSON。

---

## 7. 验证方法

| 验证项 | 方法 | 通过判据 |
|---|---|---|
| JSON 合法 | `jq -e` + 导入脚本 dry-run | 退出码 0；字段 `uid/title/panels` 存在 |
| 已发布 | `GET /api/dashboards/uid/<uid>` | 200，`meta.folderUid=<FOLDER_UID>`，`version` 递增 |
| 变量可用 | 页面四变量逐个切换 | 选项非空，切换后无报错提示 |
| Panel 有数据 | 每个 panel 的 Inspect | 至少 1 条 series，无报错；空数据 panel 需有说明（如"无数据"提示语） |
| 单位与阈值 | 目视 + JSON 检查 | 单位与附录 C 一致；阈值颜色分段正确 |
| 告警面板 | 与 Alertmanager UI 对照 | 当前 firing 告警数一致 |
| 链接联动 | 点击实例链接 | 目标大盘打开并带 instance 变量 |
| 权限 | Viewer 账号打开 | 只读；Editor 维护人可编辑 |
| 版本一致 | git 文件 vs 线上版本 | 线上版内容 = git HEAD，`updateIntervalSeconds` 内完成 |
| 无高基数 | 每个 panel series 数 | ≤ 50，最大时间范围（30 天）下也不超 |
| 性能 | 打开大盘加载时间 | 首屏加载 ≤ 5 秒（30 天范围 ≤ 15 秒） |

---

## 8. 异常处理

| # | 现象 | 判定 | 处置 | 升级 |
|---|---|---|---|---|
| 8.1 | Grafana API 401/403 | token 无效或权限不足 | 用 vault 重新取 token；Service Account 角色需 Editor（写）或 Admin（文件夹）；仍 403 → 联系 Grafana 管理员 | 15 分钟升级管理员 |
| 8.2 | git 工作区脏或 JSON 与线上不一致 | `git status` 非空 / 导出 diff 非空 | 先 `git stash` 或提交现状，再基于最新基线修改；禁止直接覆盖他人未提交改动 | 10 分钟 |
| 8.3 | 导入返回 412（版本冲突） | 线上 version > 文件 version | 重新导出线上 JSON，三方合并后提交，重跑 dry-run | 10 分钟 |
| 8.4 | 导入返回 404 folder / 403 | 文件夹不存在或无权限 | 回到 6.3 创建文件夹/授权 | 管理员 |
| 8.5 | panel 报 `Template variable not found` / `Bad Gateway` | 变量名写错或数据源不可达 | 变量引用为 `$name` 或 `${name}`，检查 templating 定义；数据源测试连不通查 SOP-MON-009 | 15 分钟 |
| 8.6 | 面板 No data 但 Explore 有数据 | 标签条件过窄/变量值为带引号的选中态 | 用 Explore 复制 `expr` 逐段排查（通常 `instance=~"$instance"` 在 All 时展开为多值正则，需用 `=~`）；检查 `team` 标签是否与 target 一致 | 20 分钟 |
| 8.7 | 告警面板为空但 Alertmanager 有告警 | alertmanager 数据源未配置或查询写错 | 检查 alertmanager 数据源 `uid=alertmanager-main` 存在；用 Prometheus `ALERTS` 兜底；查 Grafana 日志 `logger=tsdb.alertmanager` | 15 分钟 |
| 8.8 | 大盘加载慢 / 超时 | 30 天范围内查询过重 | 降 `maxDataPoints`，用 recording rule 预聚合，或限制默认时间范围到 6h | 30 分钟，走 SOP-MON-010 |
| 8.9 | 误删或误覆盖大盘 | 版本回退或空面板 | `GET /api/dashboards/uid/<uid>/versions` 找上一版本 → `POST /api/dashboards/db` 带 `"dashboard":{"version":<旧版本>}` 恢复；或 git revert + 重新加载 | 立即升级监控负责人 |
| 8.10 | Provisioning 报 `failed to load dashboard` | Grafana 日志含 JSON 解析失败 | 按日志行修 JSON；`jq .` 校验；不得把非法文件留在 provisioning 目录（会持续报错） | 15 分钟 |

---

## 9. 回滚方案

| 项目 | 内容 |
|---|---|
| 触发条件 | 发布后大盘加载失败；关键 panel 无数据/报错；线上大盘被覆盖且内容错误；误删文件夹内大盘；大盘拖慢 Grafana（查询超时率上升） |
| 回滚步骤 | ① `git checkout HEAD~1 -- team-order/${DASH_UID}.json`（或 `git revert <commit>`）；② 确认 JSON 合法（`jq -e`）并 `--dry-run`；③ provisioning 自动加载（≤ 10 秒）或 API 导入旧版本；④ 若是误删：`git show HEAD~1:team-order/<uid>.json` 导出后重新导入；⑤ 验证第 7 节关键项 |
| 回滚验证 | 页面打开无报错；变量/panel 与回滚前一致；`GET /api/dashboards/uid` 的 version 递增且内容 = git 回滚后版本；Grafana 日志无 dashboard 加载错误 |
| 回滚时限 | 触发后 5 分钟内；P1 期间 3 分钟内 |
| 回滚审批 | L2 由监控负责人确认；L3 由值班经理确认（故障群文字有效） |

---

## 10. 审计记录

| 字段 | 填写要求 |
|---|---|
| 变更单号 | CHG-YYYYMMDD-NNN |
| 执行人 / 复核人 | 姓名 + 账号 |
| 执行时间 | 起止时:分 |
| 大盘 uid / 标题 / 文件夹 | 完整信息 |
| 变更类型 | 新建 / 面板修改 / 变量修改 / 权限变更 / 删除 |
| 变更前版本 | version 号 + git commit |
| 变更后版本 | version 号 + git commit |
| 数据源 | prometheus-main / alertmanager-main |
| 权限变更 | 账号/组 → 角色（仅记录，不记录密码） |
| 验证结果 | 第 7 节各项通过/失败 |
| 执行结果 | 完成 / 回滚 / 中断 |
| 异常编号 | 第 8 节编号 |

- **归档路径**：`/data/ops/monitor/dashboards/<年>/<月>/<CHG_ID>.md`；大盘 JSON 随 git 仓库永久留存；Grafana 自身版本快照保留默认 20 个版本。
- **留存**：≥ 2 年；审计报表季度导出。
- **权限**：`ops`、`mon` 组可读；Grafana 管理员组可写。

---

## 11. 附录

### 附录 A：主机概览大盘完整 JSON（紧凑版，可直接导入）

```json
{
  "uid": "team-order-host-overview",
  "title": "订单团队 - 主机概览",
  "tags": ["team-order", "host"],
  "timezone": "Asia/Shanghai",
  "schemaVersion": 39,
  "version": 1,
  "refresh": "30s",
  "time": {"from": "now-1h", "to": "now"},
  "editable": false,
  "graphTooltip": 1,
  "templating": {"list": [
    {"name":"env","type":"query","datasource":{"type":"prometheus","uid":"prometheus-main"},"query":"label_values(up, env)","includeAll":false},
    {"name":"team","type":"query","datasource":{"type":"prometheus","uid":"prometheus-main"},"query":"label_values(up{env=\"$env\"}, team)","includeAll":false},
    {"name":"instance","type":"query","datasource":{"type":"prometheus","uid":"prometheus-main"},"query":"label_values(up{env=\"$env\",team=\"$team\"}, instance)","includeAll":true,"multi":true}
  ]},
  "panels": [
    {"type":"row","title":"主机资源","gridPos":{"h":1,"w":24,"x":0,"y":0}},
    {"type":"timeseries","title":"CPU 使用率","datasource":{"type":"prometheus","uid":"prometheus-main"},"gridPos":{"h":8,"w":12,"x":0,"y":1},
     "targets":[{"expr":"(1 - avg by (instance) (rate(node_cpu_seconds_total{env=\"$env\",team=\"$team\",instance=~\"$instance\",mode=\"idle\"}[$__rate_interval]))) * 100","legendFormat":"{{instance}}"}],
     "fieldConfig":{"defaults":{"unit":"percent","max":100,"min":0,"thresholds":{"mode":"absolute","steps":[{"color":"green","value":null},{"color":"orange","value":80},{"color":"red","value":90}]}},"overrides":[]},
     "description":"按实例的 CPU 使用率；80% 橙 / 90% 红，对应 SOP-MON-002 阈值"},
    {"type":"timeseries","title":"内存使用率","datasource":{"type":"prometheus","uid":"prometheus-main"},"gridPos":{"h":8,"w":12,"x":12,"y":1},
     "targets":[{"expr":"(1 - node_memory_MemAvailable_bytes{env=\"$env\",team=\"$team\",instance=~\"$instance\"} / node_memory_MemTotal_bytes{env=\"$env\",team=\"$team\",instance=~\"$instance\"}) * 100","legendFormat":"{{instance}}"}],
     "fieldConfig":{"defaults":{"unit":"percent","max":100},"overrides":[]},
     "description":"内存使用率；85% 预警 / 92% 紧急"},
    {"type":"timeseries","title":"磁盘使用率","datasource":{"type":"prometheus","uid":"prometheus-main"},"gridPos":{"h":8,"w":12,"x":0,"y":9},
     "targets":[{"expr":"max by (instance, mountpoint) ((1 - node_filesystem_avail_bytes{env=\"$env\",team=\"$team\",instance=~\"$instance\",fstype!~\"tmpfs|overlay\"} / node_filesystem_size_bytes{env=\"$env\",team=\"$team\",instance=~\"$instance\",fstype!~\"tmpfs|overlay\"}) * 100)","legendFormat":"{{instance}} {{mountpoint}}"}],
     "fieldConfig":{"defaults":{"unit":"percent","max":100},"overrides":[]},
     "description":"各挂载点使用率；80% 预警 / 90% 紧急"},
    {"type":"timeseries","title":"网络流量","datasource":{"type":"prometheus","uid":"prometheus-main"},"gridPos":{"h":8,"w":12,"x":12,"y":9},
     "targets":[{"expr":"sum by (instance) (rate(node_network_receive_bytes_total{env=\"$env\",team=\"$team\",instance=~\"$instance\",device!~\"lo|veth.*|docker.*\"}[$__rate_interval]))","legendFormat":"{{instance}} in"},
                {"expr":"sum by (instance) (rate(node_network_transmit_bytes_total{env=\"$env\",team=\"$team\",instance=~\"$instance\",device!~\"lo|veth.*|docker.*\"}[$__rate_interval]))","legendFormat":"{{instance}} out"}],
     "fieldConfig":{"defaults":{"unit":"Bps"},"overrides":[]},
     "description":"非虚拟网卡总入/出流量"},
    {"type":"row","title":"当前告警","gridPos":{"h":1,"w":24,"x":0,"y":17}},
    {"type":"table","title":"Firing 告警（Prometheus）","datasource":{"type":"prometheus","uid":"prometheus-main"},"gridPos":{"h":8,"w":24,"x":0,"y":18},
     "targets":[{"expr":"ALERTS{alertstate=\"firing\",env=\"$env\",team=\"$team\"}","instant":true,"format":"table","legendFormat":""}],
     "transformations":[{"id":"organize","options":{"excludeByName":{"Time":true,"__name__":true}}}],
     "description":"当前 firing 告警，与 Alertmanager 视图应一致"}
  ]
}
```

### 附录 B：告警状态面板查询样例

```promql
# 1) 当前 firing 告警数（stat 面板，单值）
count(ALERTS{alertstate="firing"})

# 2) 按团队/级别的 firing 告警矩阵（table，instant 查询）
count by (team, severity) (ALERTS{alertstate="firing"})

# 3) 最近 24h 触发过的告警（表格，按次数）
sum by (alertname) (count_over_time(ALERTS{alertstate="firing"}[24h]))

# 4) 被静默的告警（需 Alertmanager 数据源或结合 silence 查询；Prometheus 侧仅能看 firing）
# 推荐在「当前告警」row 放第二个 table panel：datasource=alertmanager-main，query 类型 = Alerts，Filter = active
```

### 附录 C：单位与阈值规范速查

| 指标类 | 单位 | warning 阈值 | critical 阈值 | 备注 |
|---|---|---|---|---|
| CPU 使用率 | percent | 85 | 95 | 与 SOP-MON-002 一致 |
| 内存使用率 | percent | 85 | 92 | 等价可用率 15%/8% |
| 磁盘使用率 | percent | 80 | 90 | 排除 tmpfs/overlay |
| 网络流量 | Bps | — | — | 不做阈值，仅展示 |
| 延迟 | ms | 500 | 1000 | 业务约定 |
| 错误率 | percent | 1 | 5 | 5xx 比例 |

### 附录 D：数据源配置样例（Provisioning，管理员执行）

```yaml
# /etc/grafana/provisioning/datasources/monitoring.yaml
apiVersion: 1
datasources:
  - name: Prometheus
    uid: prometheus-main
    type: prometheus
    access: proxy
    url: http://127.0.0.1:9090
    isDefault: true
    jsonData:
      timeInterval: 15s
      httpMethod: POST
  - name: Alertmanager
    uid: alertmanager-main
    type: alertmanager
    access: proxy
    url: http://127.0.0.1:9093
    jsonData:
      implementation: prometheus
      handleGrafanaManagedAlerts: false
```

### 附录 E：导入脚本 `grafana_import_dashboard.sh`（部署于 `/opt/monitoring/scripts/`）

要求：`--dry-run`、结构化日志、幂等（内容相同则 SKIP）、失败非零退出、禁止无 token 写入。

```bash
#!/usr/bin/env bash
# grafana_import_dashboard.sh - 幂等导入 Grafana 大盘
# 用法: grafana_import_dashboard.sh --url <gf> --token-file <f> --file <json> --folder-uid <u> [--dry-run] [--confirm <CHG>]
set -euo pipefail
LOG_HOST="${HOSTNAME:-$(hostname)}"
log() { printf '{"ts":"%s","host":"%s","action":"%s","result":"%s","uid":"%s","msg":"%s"}\n' \
  "$(date '+%F %T')" "$LOG_HOST" "$1" "$2" "${UID_VAL:-}" "$3"; }
die() { log "IMPORT" "error" "$1"; exit "${2:-1}"; }
GF_URL="" TOKEN_FILE="" FILE="" FOLDER_UID="" DRY_RUN=0 CONFIRM=""
while [[ $# -gt 0 ]]; do case "$1" in
  --url) GF_URL="$2"; shift 2;; --token-file) TOKEN_FILE="$2"; shift 2;; --file) FILE="$2"; shift 2;;
  --folder-uid) FOLDER_UID="$2"; shift 2;; --dry-run) DRY_RUN=1; shift;; --confirm) CONFIRM="$2"; shift 2;;
  *) die "unknown arg: $1" 2;; esac; done
[[ -n "$GF_URL" && -n "$TOKEN_FILE" && -n "$FILE" && -n "$FOLDER_UID" ]] || die "missing required args" 2
[[ -r "$TOKEN_FILE" ]] || die "token file not readable: $TOKEN_FILE" 2
command -v jq >/dev/null 2>&1 || die "jq not installed" 2
TOKEN=$(tr -d '\r\n' < "$TOKEN_FILE")
jq -e '.uid and .title and (.panels|type=="array")' "$FILE" >/dev/null || die "invalid dashboard json" 1
UID_VAL=$(jq -r '.uid' "$FILE")
API="${GF_URL%/}/api"
AUTH=(-H "Authorization: Bearer ${TOKEN}" -H 'Content-Type: application/json')

# 当前线上版本（存在则比较内容）
CUR=$(curl -s -o /tmp/.gf_cur.json -w '%{http_code}' -H "Authorization: Bearer ${TOKEN}" "${API}/dashboards/uid/${UID_VAL}" || true)
if [[ "$CUR" == "200" ]]; then
  jq -S '.dashboard | del(.id, .version)' /tmp/.gf_cur.json > /tmp/.gf_cur.cmp
  jq -S 'del(.id, .version)' "$FILE" > /tmp/.gf_new.cmp
  if cmp -s /tmp/.gf_cur.cmp /tmp/.gf_new.cmp; then log "SKIP" "ok" "idempotent=true content unchanged"; exit 0; fi
  OVERWRITE=true
else
  OVERWRITE=false
fi

PAYLOAD=$(jq -c --argjson ow "$OVERWRITE" --arg folder "$FOLDER_UID" \
  '{dashboard: (. + {id: null}), overwrite: $ow, folderUid: $folder, message: "SOP-MON-005 import"}' "$FILE")
if [[ "$DRY_RUN" -eq 1 ]]; then
  log "DRY-RUN" "ok" "plan: overwrite=${OVERWRITE} folder=${FOLDER_UID}"
  [[ -f /tmp/.gf_cur.cmp ]] && diff -u /tmp/.gf_cur.cmp /tmp/.gf_new.cmp | head -n 60 || true
  exit 0
fi
[[ -n "$CONFIRM" ]] || die "missing --confirm <CHG_ID> for write" 2
RESP=$(curl -s -w '\n%{http_code}' -X POST "${AUTH[@]}" "${API}/dashboards/db" -d "${PAYLOAD}")
CODE=$(tail -n1 <<<"$RESP"); BODY=$(sed '$d' <<<"$RESP")
[[ "$CODE" == "200" ]] || die "import failed http=${CODE} body=${BODY}" 1
echo "$BODY" | jq -e '.status=="success"' >/dev/null || die "unexpected response: ${BODY}" 1
VER=$(echo "$BODY" | jq -r '.version')
log "IMPORT" "ok" "version=${VER} confirm=${CONFIRM}"
exit 0
```

### 附录 F：参考文档

- SOP-MON-001（target 标签：team/env/service/instance 的来源）
- SOP-MON-002（阈值与告警规则，供大盘阈值颜色对齐）
- SOP-MON-003（Alertmanager 数据源与告警展示）
- SOP-MON-009（Grafana HA 与数据源可用性）
- Grafana 官方：Provisioning / Dashboard JSON model / HTTP API / Templating

### 修订记录

| 版本 | 日期 | 修改人 | 修改说明 |
|---|---|---|---|
| v1.0 | 2026-12-29 | lead | 初版发布 |
