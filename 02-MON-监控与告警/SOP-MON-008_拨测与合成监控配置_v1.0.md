# SOP-MON-008 拨测与合成监控配置 SOP

| 字段 | 内容 |
|---|---|
| SOP 编号 | SOP-MON-008 |
| 文档名称 | 拨测与合成监控配置 SOP |
| 版本 | v1.0 |
| SOP 类型 | 技术操作型 |
| 生效日期 | 2026-12-29 |
| 编写人 | 运维团队 / lead |
| 评审人 | 监控平台负责人（待签） |
| 适用对象 | 运维工程师、SRE、值班工程师 |
| 密级 | 内部保密 |
| 复审周期 | 6 个月 |
| 标准执行时长 | 60 分钟（新增 1 个拨测目标，含告警与验证） |
| 紧急路径时长 | 10 分钟（仅摘除故障拨测目标或抑制其告警） |

---

## 1. 目的与适用范围

**目的**：通过外部主动探测（HTTP/HTTPS/TCP/ICMP）与证书到期探测，从用户侧视角度量服务可用性与响应时间，计算可用性 SLA，在用户报障前发现故障。

**适用范围**：`blackbox_exporter` 探测模块配置；Prometheus 通过 `file_sd` 管理拨测目标；拨测目标清单新增/下线/变更；可用性 SLA 计算；拨测告警规则与证书到期告警；测试验证。
**不适用范围**：Prometheus/Alertmanager 自身高可用（见 SOP-MON-009）；告警规则定期评审流程（见 SOP-MON-010）；应用 APM 接入（见 SOP-MON-007）；黑盒拨测节点自身的网络与机房部署（由网络团队提供，本 SOP 只要求 ≥ 2 个探测点）。

**统一技术基线**：Prometheus + Alertmanager + Grafana + Promtail/Loki + SkyWalking/Jaeger + **blackbox_exporter**；执行环境「堡垒机 / 监控主机」，主机 Linux。

---

## 2. 术语

| 术语 | 说明 |
|---|---|
| 拨测（probe） | 由监控节点主动向目标发起的定期探测，如 HTTP GET / TCP 建连 / ICMP ping |
| blackbox_exporter | Prometheus 官方主动探测组件，监听 `9115/tcp`，按 `module` 参数执行探测 |
| module | 探测模块，定义协议、超时、跳转、TLS、断言规则，如 `http_2xx`、`tcp_connect`、`icmp` |
| file_sd | Prometheus 基于文件的动态目标发现，修改 JSON 文件即热加载，无需改主配置 |
| `probe_success` | 探测成功=1 / 失败=0；可用性 SLA 以该指标计算 |
| `probe_ssl_earliest_cert_expiry` | 目标证书最早过期时间戳（秒），用于证书到期告警 |
| SLA | 服务等级协议，本 SOP 指拨测可用性 = 成功探测次数 / 总探测次数 × 100% |
| 探测点 | 部署 blackbox_exporter 的监控节点，至少 2 个（不同机房/网络区域） |

---

## 3. 角色与职责（RACI）

| 活动 | 值班工程师 | 运维工程师（执行） | 监控平台负责人 | 业务方 |
|---|---|---|---|---|
| 拨测目标申请与 SLA 确认 | C | C | **A** | **R** |
| 目标清单（file_sd）维护 | I | **R** | A | C |
| blackbox 模块与 Prometheus 配置 | I | **R** | **A** | I |
| 告警规则与路由配置 | C | **R** | A | I |
| 验证与 SLA 面板核对 | R | **R** | I | C |
| 审计归档 | C | **R** | I | I |

R=执行，A=最终负责，C=被咨询，I=被通知。

---

## 4. 前置条件与操作前检查（逐项勾选）

| # | 检查项 | 判定标准 | 不合格去向 |
|---|---|---|---|
| 1 | 变更单 | L2/L3 已审批，单号写入 `<变更单号>` | 退回补单 |
| 2 | 业务方已确认探测 URL/端口/协议 | 业务方书面确认 `<目标地址>`、期望状态码（如 200 或 200/301）、SLA 目标（如 99.9%） | 缺项退回业务方 |
| 3 | 探测点就绪 | ≥ 2 个探测点 `curl -s http://<探测点>:9115/-/healthy` 返回 `Blackbox Exporter` | 单点不得上线新目标 |
| 4 | 探测点网络可达目标 | 每个探测点对目标 `curl`/`nc`/`ping` 成功 1 次 | 调整探测点或走防火墙申请 |
| 5 | 目标在维护窗口内 | 不在业务方声明的维护/备份窗口，且当前状态正常 | 延后接入或加维护静默 |
| 6 | 备份 | 已备份 `blackbox.yml`、`prometheus.yml`、目标清单、规则文件 | 备份失败不得变更 |
| 7 | 配置检查工具 | 监控主机存在 `promtool` 与 `blackbox_exporter --config.check` | 缺少则从二进制同版本获取 |
| 8 | Grafana 面板 | 已有拨测可用性面板可查看（无则本 SOP 附面板查询） | 无面板不影响执行，但需在验证中用手工查询 |
| 9 | 审计/堡垒机 | 经堡垒机，操作录屏开启 | 不得操作 |

---

## 5. 风险分级、安全检查与审批

**风险等级**：新增/修改单个拨测目标、调整探测模块为 **L2（中）**，审批：值班负责人，通知业务方。批量新增 ≥ 10 个目标、修改全局 `blackbox.yml` 或影响告警路由为 **L3（高）**：变更窗口 + 变更委员会审批 + 双人复核 + 回滚预案。删除全部探测点配置为 **L4**（禁止在本 SOP 执行）。

**冻结期**：大促/节假日/重要活动前 3 天冻结；L2 单项新增需值班经理确认无在途 P1。

**安全检查项**：

| 类别 | 检查内容 | 要求 |
|---|---|---|
| 数据 | 拨测 URL 不得携带 token/password 查询参数；如需认证使用 `<vault:secret/blackbox/basic-auth>`，配置中仅写 `basic_auth` 引用 secrets 文件 | 禁止明文凭据写入 `blackbox.yml` |
| 权限 | `blackbox.yml` 权限 640，属主 `prometheus`；目标清单 644 属主 `prometheus`；执行账号 `opsdeploy` 经 sudo | 禁止 root 直接编辑 |
| 网络 | 探测点 → 目标的出向放通仅限探测协议端口；探测点 `9115` 仅放通 Prometheus 主机 | 默认 30 天到期回收 |
| 生产安全 | 修改前只读确认当前配置与目标状态；`promtool check config` 通过才 reload；reload 使用 `/-/reload` 或 `SIGHUP` | 每步三段式 |
| 探测频率 | 生产目标默认 `scrape_interval: 30s`，单目标不高于每 10 秒 1 次 | 高于阈值需平台负责人书面同意 |

**双人复核签字点**：阶段三（写入 `blackbox.yml` 或 `prometheus.yml`）后、阶段四（reload 后验证）后。

**二次确认**：所有 ⚠️ 命令前手工输入 `CONFIRM-<变更单号>`。

---

## 6. 执行步骤

### 6.1 变量表

| 变量名 | 含义 | 示例值 |
|---|---|---|
| `<变更单号>` | 变更工单号 | CHG-2026-1229-031 |
| `<目标名称>` | 拨测目标展示名 | order-api-prod |
| `<目标地址>` | 探测 URL 或 host:port | https://api.order.example.com/health |
| `<目标主机>` | TCP/ICMP 探测主机 | 10.20.30.40 |
| `<目标端口>` | TCP 端口 | 443 |
| `<探测模块>` | blackbox module 名 | http_2xx |
| `<探测点1>` / `<探测点2>` | 探测点地址 | mon-probe-sh:9115 / mon-probe-bj:9115 |
| `<Prometheus地址>` | Prometheus 入口 | prom.ops.internal:9090 |
| `<监控主机>` | blackbox_exporter 所在监控主机 | mon-01 |
| `<SLA目标>` | 可用性目标 | 99.9% |
| `<业务负责人>` | 业务通知人 | 王五（订单组） |
| `<证书告警天数>` | 证书到期提前告警天数 | 30 |

### 6.2 阶段一：只读检查（监控主机）

**[执行环境: 堡垒机 → 监控主机] [账号: opsdeploy（sudo 提权）]**

```bash
# 1) 探测点与现有 blackbox 状态
for p in <探测点1> <探测点2>; do
  echo -n "$p: "; curl -fsS --max-time 3 "http://${p}/-/healthy" || echo "UNHEALTHY"
done
sudo systemctl is-active blackbox_exporter prometheus alertmanager

# 2) 只读查看现有模块与目标清单
sudo grep -E '^\s{2}[a-z_0-9]+:' /etc/blackbox_exporter/blackbox.yml
sudo ls -l /etc/prometheus/file_sd/ && sudo jq -r '.[].targets[]' /etc/prometheus/file_sd/http_targets.json 2>/dev/null | head
```

**预期输出**：两个探测点均返回 `Blackbox Exporter`；三个服务 `active`；可见已有模块；目标清单 JSON 可解析。
**判据/失败去向**：探测点不健康 → 先修复探测点（转网络/平台），不得单点上线；配置不存在 → 按下方 `blackbox.yml` 首次创建（`modules:` 下 `http_2xx`/`tcp_connect`/`icmp` 三个模块，见 6.4 ①）。

```bash
# 3) 从探测点验证目标可达（只读）
curl -fsS -o /dev/null -w '%{http_code} %{time_total}\n' --max-time 5 "<目标地址>"
timeout 3 bash -c "</dev/tcp/<目标主机>/<目标端口>" && echo TCP_OK || echo TCP_FAIL
```

**预期输出**：HTTP 状态码符合业务方期望（如 200）；`TCP_OK`。
**判据/失败去向**：目标当前不可用 → 暂缓接入并通知业务方；探测点不通但目标对别的点通 → 走网络放通。

### 6.3 阶段二：备份现有配置

**[执行环境: 堡垒机 → 监控主机] [账号: opsdeploy（sudo 提权）]**

```bash
D=$(date +%F)
for f in /etc/blackbox_exporter/blackbox.yml /etc/prometheus/prometheus.yml \
         /etc/prometheus/file_sd/http_targets.json /etc/prometheus/rules/blackbox.rules.yml; do
  [ -f "$f" ] && sudo cp -a "$f" "${f}.bak-${D}" && echo "BACKUP_OK $f" || echo "SKIP $f"
done
ls -l /etc/prometheus/rules/ /etc/blackbox_exporter/ | grep "bak-${D}"
```

**预期输出**：每个存在的文件一行 `BACKUP_OK`，且 `ls` 可见 `.bak-<日期>`。
**判据/失败去向**：任一 `BACKUP_OK` 缺失但文件存在 → 停止，重新备份；不进入下一阶段。

### 6.4 阶段三：配置探测模块、目标清单与抓取配置（⚠️ 危险：改配置 + reload）

**[执行环境: 堡垒机 → 监控主机] [账号: opsdeploy（sudo 提权）]**

**① blackbox 模块（按需新增；已存在则跳过）**

```bash
sudo tee /tmp/blackbox.modules.yml >/dev/null <<'EOF'
http_2xx:
  prober: http
  timeout: 5s
  http: {valid_http_versions: ["HTTP/1.1", "HTTP/2.0"], valid_status_codes: [200], method: GET, follow_redirects: true, preferred_ip_protocol: ip4}
tcp_connect: {prober: tcp, timeout: 5s, tcp: {preferred_ip_protocol: ip4}}
icmp: {prober: icmp, timeout: 5s, icmp: {preferred_ip_protocol: ip4}}
http_2xx_auth:                          # 需认证的接口：凭据来自 secrets 文件，禁用明文密码
  prober: http
  timeout: 5s
  http: {valid_status_codes: [200], basic_auth: {username: "<拨测账号>", password_file: /etc/blackbox_exporter/secrets/basic_auth_password}}
EOF
# 合并模块到正式配置（不覆盖其他已有模块，幂等：同名模块先移除再追加）
sudo python3 - <<'PY'
import yaml
p="/etc/blackbox_exporter/blackbox.yml"
cur=yaml.safe_load(open(p)) or {}
new=yaml.safe_load(open("/tmp/blackbox.modules.yml"))
cur.update(new)
yaml.safe_dump(cur, open("/tmp/blackbox.yml.new","w"), sort_keys=False)
PY
/usr/local/bin/blackbox_exporter --config.file=/tmp/blackbox.yml.new --config.check 2>&1 | tail -n 3
# ⚠️ 危险：写入正式 blackbox.yml（需 CONFIRM-<变更单号>）
read -r -p "输入 CONFIRM-<变更单号>: " CFM; [ "$CFM" = "CONFIRM-<变更单号>" ] || exit 1
sudo install -o prometheus -g prometheus -m 640 /tmp/blackbox.yml.new /etc/blackbox_exporter/blackbox.yml
sudo systemctl restart blackbox_exporter && sleep 2 && sudo systemctl is-active blackbox_exporter
```

**预期输出**：`--config.check` 输出无 error；合并后 `is-active` 为 `active`。
**判据/失败去向**：check 失败 → 不覆盖正式文件，按报错行修正模块缩进；重启后 unhealthy → 恢复 `.bak-<日期>` 并 `restart`，走第 9 节。

**② 目标清单（file_sd JSON，热加载）**

```bash
# 读取现有清单 → 追加/更新目标（幂等：按 job+target 去重）→ 写回
sudo cp -a /etc/prometheus/file_sd/http_targets.json /tmp/http_targets.json.new
sudo python3 - <<'PY'
import json
p="/etc/prometheus/file_sd/http_targets.json"
data=json.load(open(p)) if __import__("os").path.exists(p) else []
entry={"targets":["<目标地址>"],"labels":{"job":"blackbox_http","target_name":"<目标名称>","module":"<探测模块>","sla_target":"<SLA目标>","owner":"<业务负责人>"}}
data=[d for d in data if not (d.get("targets")==entry["targets"])]
data.append(entry)
json.dump(data,open("/tmp/http_targets.json.new","w"),ensure_ascii=False,indent=2)
PY
jq -e . /tmp/http_targets.json.new >/dev/null && echo "JSON_OK"
# ⚠️ 危险：写入正式目标清单（需 CONFIRM-<变更单号>）
read -r -p "输入 CONFIRM-<变更单号>: " CFM; [ "$CFM" = "CONFIRM-<变更单号>" ] || exit 1
sudo install -o prometheus -g prometheus -m 644 /tmp/http_targets.json.new /etc/prometheus/file_sd/http_targets.json
```

**预期输出**：`JSON_OK`；写入后 `jq '.[] | select(.labels.target_name=="<目标名称>")' /etc/prometheus/file_sd/http_targets.json` 返回 1 条。
**判据/失败去向**：JSON 不合法 → 不写入；去重后数量不符 → 检查原清单是否已有同名目标（改为更新）。

**③ Prometheus 抓取配置（只需一次，已存在则跳过）**

```yaml
# /etc/prometheus/prometheus.yml 相关片段（追加到 scrape_configs；每探测点一个 job，此处给探测点1）
  - job_name: blackbox_http
    metrics_path: /probe
    params: {module: [http_2xx]}
    file_sd_configs: [{files: [/etc/prometheus/file_sd/http_targets.json], refresh_interval: 30s}]
    relabel_configs:
      - {source_labels: [__address__], target_label: __param_target}
      - {source_labels: [module], target_label: __param_module}
      - {source_labels: [__param_target], target_label: instance}
      - {target_label: __address__, replacement: "<探测点1>"}
  - job_name: blackbox_tcp            # 结构同上，仅替换如下三处
    params: {module: [tcp_connect]}
    file_sd_configs: [{files: [/etc/prometheus/file_sd/tcp_targets.json]}]
  - job_name: blackbox_icmp           # 结构同上，入口用 <探测点2>
    params: {module: [icmp]}
    file_sd_configs: [{files: [/etc/prometheus/file_sd/icmp_targets.json]}]
```

```bash
# 校验并热加载（⚠️ 危险：reload Prometheus 配置，需 CONFIRM-<变更单号>）
read -r -p "输入 CONFIRM-<变更单号>: " CFM; [ "$CFM" = "CONFIRM-<变更单号>" ] || exit 1
sudo promtool check config /etc/prometheus/prometheus.yml | tail -n 3
curl -fsS -X POST "http://<Prometheus地址>/-/reload" && echo "RELOAD_SENT"
```

**预期输出**：`SUCCESS: ... is valid`；`RELOAD_SENT`。
**判据/失败去向**：`check config` 失败 → 不 reload，修正缩进与路径；reload 返回非 2xx（需 `--web.enable-lifecycle`）→ 改用 `sudo systemctl reload prometheus` 或 `kill -HUP $(pidof prometheus)`（⚠️ 需确认）。

### 6.5 阶段四：告警规则（可用性 + 证书到期）

**[执行环境: 堡垒机 → 监控主机] [账号: opsdeploy（sudo 提权）]**

```bash
sudo tee /tmp/blackbox.rules.yml >/dev/null <<'EOF'
groups:
  - name: blackbox-availability
    rules:
      - alert: ProbeDown
        expr: probe_success == 0 and on(job,instance) (count_over_time(probe_success[3m]) >= 6)
        for: 2m
        labels: {severity: critical, team: ops, service: blackbox}
        annotations:
          summary: "拨测失败 {{ $labels.target_name }} ({{ $labels.instance }})"
          runbook: "SOP-MON-008 第8节"
      - alert: ProbeSlow
        expr: probe_duration_seconds > 2 and probe_success == 1
        for: 5m
        labels: {severity: warning, team: ops}
        annotations: {summary: "拨测耗时超 2s {{ $labels.target_name }}"}
      - alert: CertExpiry30d
        expr: (probe_ssl_earliest_cert_expiry - time()) / 86400 < <证书告警天数>
        for: 1h
        labels: {severity: warning, team: ops}
        annotations: {summary: "证书将在 {{ $value | printf \"%.0f\" }} 天内到期 {{ $labels.target_name }}"}
      - alert: CertExpiry7d
        expr: (probe_ssl_earliest_cert_expiry - time()) / 86400 < 7
        for: 10m
        labels: {severity: critical, team: ops}
        annotations: {summary: "证书 7 天内到期 {{ $labels.target_name }}"}
EOF
sudo promtool check rules /tmp/blackbox.rules.yml
# ⚠️ 危险：写入规则文件并 reload（需 CONFIRM-<变更单号>）
read -r -p "输入 CONFIRM-<变更单号>: " CFM; [ "$CFM" = "CONFIRM-<变更单号>" ] || exit 1
sudo install -o prometheus -g prometheus -m 644 /tmp/blackbox.rules.yml /etc/prometheus/rules/blackbox.rules.yml
sudo promtool check rules /etc/prometheus/rules/blackbox.rules.yml && curl -fsS -X POST "http://<Prometheus地址>/-/reload"
```

**预期输出**：`SUCCESS: ... rules found`（≥ 4 条）。
**判据/失败去向**：规则校验失败 → 不写入正式目录；reload 失败 → 见 6.4 ③。

### 6.6 阶段五：验证探测结果与 SLA

**[执行环境: 堡垒机 / 监控主机] [账号: opsro（只读）]**

```bash
# 1) 目标已被发现并可探测
curl -fsSG "http://<Prometheus地址>/api/v1/query" \
  --data-urlencode 'query=probe_success{target_name="<目标名称>"}' | jq -r '.data.result[] | "\(.metric.instance) \(.value[1])"'
```

**预期输出**：每个探测点一行，值为 `1`。
**判据/失败去向**：无结果 → 检查 file_sd 文件是否被加载（`/api/v1/targets?state=active` 搜索 job）；值为 0 且 curl 可达 → 看 Prometheus targets 页面的 Last Error（多为 module 名或 relabel 错）；10 分钟未解走第 8 节 8.1。

```bash
# 2) 可用性 SLA（24h 滑动窗口）
curl -fsSG "http://<Prometheus地址>/api/v1/query" \
  --data-urlencode 'query=avg_over_time(probe_success{target_name="<目标名称>"}[24h]) * 100' \
  | jq -r '.data.result[].value[1] | tonumber | "SLA24h=\(. * 100 | floor / 100)%"'
```

**预期输出**：SLA 百分比数值，且 ≥ `<SLA目标>`（如 99.9）。
**判据/失败去向**：低于目标但目标本身正常 → 检查是否有探测点网络抖动；低于目标且目标有故障 → 通知业务方，不阻断接入但记录。

```bash
# 3) 证书到期信息（HTTPS 目标）
curl -fsSG "http://<Prometheus地址>/api/v1/query" \
  --data-urlencode 'query=(probe_ssl_earliest_cert_expiry{target_name="<目标名称>"} - time()) / 86400' \
  | jq -r '.data.result[].value[1] | tonumber | "cert_days=\(. | floor)"'
```

**预期输出**：`cert_days` > `<证书告警天数>`（即 30）。
**判据/失败去向**：≤ 30 → 通知业务方续期并记录；≤ 7 → 按第 8 节 8.4 升级。

```bash
# 4) 告警规则已加载
curl -fsSG "http://<Prometheus地址>/api/v1/rules" | jq -r '.data.groups[].rules[].name' | grep -E 'ProbeDown|CertExpiry'
```

**预期输出**：出现 `ProbeDown`、`CertExpiry30d`、`CertExpiry7d`。
**判据/失败去向**：缺失 → 检查 `prometheus.yml` 的 `rule_files` 是否包含 `rules/*.rules.yml`；未包含则按 6.4 ③ 追加并 reload。

**SLA 计算口径**（写入 SLA 面板与月度报表）：
`SLA = count_over_time(probe_success==1)[窗口] / count_over_time(probe_success)[窗口] × 100%`，按探测点去重后取所有探测点均值；排除业务方登记的维护窗口（通过 Alertmanager 静默不排除计算，需在报表中单独扣除维护时长：`SLA = (总时长 − 不可用时长 − 维护时长) / (总时长 − 维护时长)`）。

### 6.7 阶段六：审计归档与通知

保存 6.2–6.6 输出、目标清单条目、规则片段到审计目录；通知 `<业务负责人>`：已接入、探测点、频率、SLA 目标、当前 24h SLA、证书剩余天数、告警接收群。

---

## 7. 验证方法

| 验证项 | 方法 | 通过判据 |
|---|---|---|
| 探测点健康 | `/-/healthy` | 2 个探测点均返回 `Blackbox Exporter` |
| 目标发现 | `/api/v1/targets` 过滤 job | 目标数 ≥ 1，状态 up |
| 探测成功 | 6.6 第 1 步 | 每探测点 `probe_success=1` |
| 探测耗时 | `probe_duration_seconds` | < 2s（正常业务） |
| SLA | 6.6 第 2 步 | ≥ `<SLA目标>` |
| 证书 | 6.6 第 3 步 | `cert_days` > 30 |
| 告警规则 | 6.6 第 4 步 | 4 条规则全部加载 |
| 故障演练 | 临时探测一个不存在端口的目标 | 5 分钟内触发 `ProbeDown` 并路由到值班通道 |
| 配置校验 | `promtool check config`、`blackbox_exporter --config.check` | 均通过 |

---

## 8. 异常处理

| # | 现象 | 判定 | 处置 | 升级 |
|---|---|---|---|---|
| 8.1 | 新目标无 `probe_success` | 6.6 第 1 步无结果 | 查 `/api/v1/targets` 中 job 是否加载、file_sd 路径与权限（644，属主 prometheus）；确认 Prometheus 支持 file_sd 热加载 | 10 分钟未解 → 监控平台负责人 |
| 8.2 | `probe_success=0` 但手工 curl 成功 | Prometheus targets 页面 Last Error 非空 | 核对 module 名（`<探测模块>` 是否在 blackbox.yml）、relabel 中 `__param_module` 取值、探测点 IP 是否填对；修复后 reload | 20 分钟未解 → 平台负责人 |
| 8.3 | blackbox_exporter 启动失败 | `systemctl is-active` 非 active，`journalctl` 报 YAML 解析错 | 恢复 `/etc/blackbox_exporter/blackbox.yml.bak-<日期>` 并 restart；核对模块缩进与 `password_file` 路径可读（prometheus 用户） | 15 分钟未解 → 值班经理 |
| 8.4 | 证书 7 天内到期告警 | `CertExpiry7d` 触发 | 联系业务方紧急续期；如为内部证书，走证书申请流程；续期后验证 `cert_days` > 30 | 业务负责人 + 安全负责人 |
| 8.5 | 探测点单点故障导致误报 | 仅 1 个探测点 `probe_success=0`，其他为 1 | 先确认是否该点网络问题（`ping` 目标）；通过 Alertmanager 静默该探测点 `instance` 2h（带工单号）；修复探测点 | 网络负责人 |
| 8.6 | Prometheus reload 失败 | `/-/reload` 返回 403/500 | 403 为未开启 `--web.enable-lifecycle`，改用 `systemctl reload prometheus`（⚠️ 需确认）；500 查 `promtool check config` 输出 | 平台负责人 |
| 8.7 | 探测频率过高导致目标告警/限流 | 目标 WAF 返回 429，`valid_status_codes` 不含 429 | 将 `scrape_interval` 调回 30s 以上；必要时改用 `tcp_connect` 探测端口；与业务方确认 | 平台负责人 |
| 8.8 | 告警未路由到值班通道 | 演练时 5 分钟内未收到 | 检查 Alertmanager 路由 `team: ops` 匹配、静默是否误加；转 SOP-MON-003/010 | 值班经理 |

---

## 9. 回滚方案

| 项目 | 内容 |
|---|---|
| 触发条件 | 新配置导致 blackbox_exporter 不可用；Prometheus reload 失败或规则错误阻断抓取；新目标造成探测风暴/目标限流（429 ≥ 10 次/分钟）；误报告警影响值班 ≥ 2 条 |
| 回滚步骤 | ① 恢复 `blackbox.yml.bak-<日期>`（⚠️ 需 `CONFIRM-<变更单号>`）并 `restart blackbox_exporter`；② 恢复 `file_sd/*.json.bak-<日期>`；③ 恢复 `rules/blackbox.rules.yml.bak-<日期>`；④ `promtool check config` 与 `check rules`；⑤ reload Prometheus；⑥ 第 7 节 1–3、6 项复验 |
| 回滚验证 | 探测点 healthy；目标清单回到变更前条目数；规则数回到变更前；无新增 ProbeDown |
| 回滚时限 | 发现后 10 分钟内；L3 窗口内 5 分钟内 |
| 回滚后动作 | 变更单记录原因；备份保留 30 天；通知业务方；按 SOP-MON-010 复盘 |

---

## 10. 审计记录

| 字段 | 填写要求 |
|---|---|
| 变更单号 / 风险等级 | 第 5 节 |
| 操作人 / 复核人 / 堡垒机会话 ID | 真实姓名 + 会话 ID |
| 操作时间（起/止） | 精确到分钟，含时区 |
| 目标名称 / 目标地址 / 模块 | 变量表值 |
| 探测点列表与频率 | 2 个探测点，30s |
| SLA 目标与当前 24h SLA | 数值 |
| 证书剩余天数 | 数值 |
| 执行结果 | 成功 / 失败 / 回滚（命中第 8/9 节编号） |
| 验证结果 | 第 7 节逐项通过/失败 |

- **归档路径**：`/data/ops/audit/mon/probe/<年>/<变更单号>/`
- **留存周期**：≥ 2 年
- **权限**：`ops` 组只读；审计可导出

---

## 11. 附录
### 附录 A：目标变更脚本 `probe_target_sync.sh`（幂等 + dry-run）

```bash
#!/usr/bin/env bash
# 用法: probe_target_sync.sh --file <targets.json> --name <目标名称> --target <地址> \
#        --module <模块> --sla <SLA> --owner <业务方> [--remove] [--dry-run]
set -euo pipefail
DRY_RUN=0; FILE="/etc/prometheus/file_sd/http_targets.json"; NAME=""; TGT=""; MOD=""; SLA=""; OWNER=""; REMOVE=0
while [[ $# -gt 0 ]]; do case "$1" in
  --dry-run) DRY_RUN=1; shift ;; --file) FILE="$2"; shift 2 ;; --name) NAME="$2"; shift 2 ;;
  --target) TGT="$2"; shift 2 ;; --module) MOD="$2"; shift 2 ;; --sla) SLA="$2"; shift 2 ;;
  --owner) OWNER="$2"; shift 2 ;; --remove) REMOVE=1; shift ;;
  *) echo '{"level":"ERROR","msg":"unknown arg"}'; exit 2 ;;
esac; done
log() { printf '{"time":"%s","host":"%s","action":"%s","result":"%s"}\n' "$(date -Is)" "$(hostname)" "$1" "$2"; }
[[ -n "$NAME" && ( "$REMOVE" == "1" || -n "$TGT" ) ]] || { log "args" "FAIL"; exit 2; }
TMP=$(mktemp); jq 'map(select(.labels.target_name != "'"$NAME"'"))' "$FILE" > "$TMP"
if [[ "$REMOVE" == "0" ]]; then
  jq --arg t "$TGT" --arg n "$NAME" --arg m "$MOD" --arg s "$SLA" --arg o "$OWNER" \
    '. + [{"targets":[$t],"labels":{"job":"blackbox_"+(if ($m|startswith("tcp")) then "tcp" elif ($m|startswith("icmp")) then "icmp" else "http" end),"target_name":$n,"module":$m,"sla_target":$s,"owner":$o}}]' \
    "$TMP" > "${TMP}.2" && mv "${TMP}.2" "$TMP"
fi
jq -e . "$TMP" >/dev/null || { log "json" "FAIL"; exit 1; }
if [[ "$DRY_RUN" == "1" ]]; then log "sync" "DRY_RUN(count=$(jq length "$TMP"))"; exit 0; fi
install -o prometheus -g prometheus -m 644 "$TMP" "$FILE" && log "sync" "OK(count=$(jq length "$FILE"))"
```

说明：`--dry-run` 只输出将写入的条目数；按 `target_name` 去重保证幂等；失败退出码非 0；单行 JSON 日志含时间/主机/动作/结果。

### 附录 B：参考

- 上位规范：`00-SOP编制规范.md`
- 关联 SOP：SOP-MON-009（监控高可用）、SOP-MON-010（告警规则评审与调优）、SOP-MON-004（告警风暴抑制）

---

## 修订记录

| 版本 | 日期 | 修改人 | 修改说明 |
|---|---|---|---|
| v1.0 | 2026-12-29 | lead | 初版发布 |
