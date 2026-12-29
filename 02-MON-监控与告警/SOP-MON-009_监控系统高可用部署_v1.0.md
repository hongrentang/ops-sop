# SOP-MON-009 监控系统高可用部署 SOP

| 字段 | 内容 |
|---|---|
| SOP 编号 | SOP-MON-009 |
| 文档名称 | 监控系统高可用部署 SOP |
| 版本 | v1.0 |
| SOP 类型 | 技术操作型 |
| 生效日期 | 2026-12-29 |
| 编写人 | 运维团队 / lead |
| 评审人 | 监控平台负责人（待签） |
| 适用对象 | 监控平台运维工程师、SRE、值班经理 |
| 密级 | 内部保密 |
| 复审周期 | 6 个月 |
| 标准执行时长 | 180 分钟（双实例 + Alertmanager 集群 + Grafana 外置库 + 验证） |
| 紧急路径时长 | 15 分钟（主实例故障时切换查询入口到备实例） |

---

## 1. 目的与适用范围

**目的**：消除监控系统单点，使 Prometheus、Alertmanager、Grafana、Loki 任一单节点故障时监控数据不丢、告警不漏、大盘可查；具备监控系统自身的“看门狗”告警与备份恢复能力，并可通过演练证明切换有效。

**适用范围**：自建机房/云上 Linux 主机部署的监控平台：Prometheus 双实例（`mon-01`/`mon-02`）→ Thanos（Sidecar + Query + 对象存储）；Alertmanager 3 节点 gossip 集群；Grafana 双实例 + 外置 PostgreSQL；Loki 双节点；监控系统自身告警（Watchdog）与备份恢复；切换演练。
**不适用范围**：K8s 内 Prometheus Operator 部署；跨地域联邦；APM OAP 集群（另立 SOP）；告警规则内容评审（见 SOP-MON-010）。

**统一技术基线**：Prometheus + Alertmanager + Grafana + Promtail/Loki + SkyWalking/Jaeger + blackbox_exporter；执行环境「堡垒机 / 监控主机」，主机 Linux。

**选型结论与取舍（必须明确）**：

| 方案 | 说明 | 取舍 |
|---|---|---|
| **A. Prometheus 双实例 + Thanos Sidecar/Query（本 SOP 采用）** | 两实例各自抓取相同目标（重复数据），Sidecar 上传区块到对象存储，Thanos Query 去重查询；Alertmanager 双实例都发告警由集群去重 | 优点：查询全局、长期存储、无单点；缺点：组件多，需对象存储（MinIO/S3），运维成本中 |
| B. Prometheus 双实例 + remote_write 到中心 TSDB（VictoriaMetrics/Thanos Receive） | 写入统一 | 优点：写入统一；缺点：中心仍可能单点，需额外集群；查询与存储耦合 |
| C. 纯联邦（federation） | 备实例从主实例拉取聚合指标 | **不采用**：长期存储缺失、原始数据丢失、切换后历史断档 |

**部署拓扑**：

| 节点 | 角色 | 关键端口 |
|---|---|---|
| mon-01 | Prometheus-1、Thanos Sidecar、Alertmanager-1、Grafana-1 | 9090/10901/10902/9093/3000 |
| mon-02 | Prometheus-2、Thanos Sidecar、Alertmanager-2、Grafana-2 | 9090/10901/10902/9093/3000 |
| mon-03 | Alertmanager-3、Thanos Query、Loki-1 | 9093/10901/10900/3100 |
| mon-04 | Loki-2、MinIO（或对接 S3） | 3100/9000 |
| pg-01 | PostgreSQL（Grafana 外置库主库） | 5432 |

---

## 2. 术语

| 术语 | 说明 |
|---|---|
| HA Pair | 两个 Prometheus 实例抓取完全相同目标，互为备份，查询时通过 `replica` 标签去重 |
| Thanos Sidecar | 与 Prometheus 同机部署，负责上传 TSDB 区块到对象存储并响应 StoreAPI 查询 |
| Thanos Query | 统一查询入口，合并 Sidecar/Store 数据并按 `replica` 去重 |
| gossip | Alertmanager 节点间通过 `--cluster.listen-address` 组成集群，同步静默与通知状态，避免重复通知 |
| Watchdog | 监控系统自身“心跳”告警：Prometheus 持续发往外部接收器，未收到即判定监控失效 |
| external_labels | Prometheus 自带标签，本 SOP 用 `replica`（A/B）区分实例用于去重 |
| MinIO | 兼容 S3 的对象存储，作为 Thanos 长期存储后端 |

---

## 3. 角色与职责（RACI）

| 活动 | 监控平台运维（执行） | 监控平台负责人 | 值班经理 | 网络/存储团队 |
|---|---|---|---|---|
| 部署方案评审与选型 | **R** | **A** | C | C |
| 组件安装与配置 | **R** | A | I | C |
| 防火墙与对象存储开通 | C | C | I | **R** |
| 演练与切换验证 | **R** | A | C | I |
| 备份与恢复验证 | **R** | A | I | C |
| 审计归档 | **R** | I | I | I |

R=执行，A=最终负责，C=被咨询，I=被通知。

---

## 4. 前置条件与操作前检查（逐项勾选）

| # | 检查项 | 判定标准 | 不合格去向 |
|---|---|---|---|
| 1 | 变更单 | L3 已审批，单号写入 `<变更单号>` | 退回补单 |
| 2 | 主机就绪 | 5 台主机系统已装、`timedatectl` 显示 sync、主机名与主机表一致 | 先修主机 |
| 3 | 资源 | 每台监控节点 CPU ≥ 8 核、内存 ≥ 16 GB、`/data` ≥ 500 GB 且使用率 < 50% | 扩容或调整角色 |
| 4 | 网络 | 节点间互通 9090/9093/9094/10900/10901/10902/3100/5432/9000；策略已提交且有到期回收日期 | 按第 5 节申请 |
| 5 | 对象存储 | MinIO bucket `thanos` 已创建，access key 存 `<vault:secret/thanos/access-key>` 与 `<vault:secret/thanos/secret-key>` | 先部署 MinIO |
| 6 | PostgreSQL | `grafana` 库与账号已创建，密码存 `<vault:secret/grafana/db-password>` | 先建库 |
| 7 | 版本一致 | 各节点 Prometheus/Alertmanager/Thanos/Grafana 版本统一（变量表指定） | 不统一不得混部 |
| 8 | 备份 | 现有单机版配置已备份到 `/data/backup/mon-<日期>/` | 备份失败不得变更 |
| 9 | 回滚预案 | 旧单机入口 URL 保留，回滚时可 5 分钟内切回 | 无预案不得执行 |
| 10 | 演练窗口 | 已通知值班与业务方，窗口内无重大变更 | 另约窗口 |

---

## 5. 风险分级、安全检查与审批

**风险等级**：监控系统高可用改造影响全部监控与告警，定为 **L3（高）**：变更窗口 + 变更委员会/经理审批 + 双人复核 + 回滚预案 + 逐节点灰度（先 mon-02 备实例，验证通过再动 mon-01）。涉及对象存储/数据库权限批量变更按 **L4** 走安全负责人会签。

**冻结期**：大促/节假日/重要活动前 5 天冻结（监控基础设施风险高于普通业务变更）。**允许窗口**：工作日 10:00–17:00 或周末 00:00–06:00，且值班经理在线。

**安全检查项**：

| 类别 | 检查内容 | 要求 |
|---|---|---|
| 数据 | 备份文件加密存放；对象存储 access key、DB 密码仅存 vault，配置中引用 `<vault:...>` | 禁止明文；配置权限 640 |
| 权限 | 服务账号 `prometheus`/`alertmanager`/`grafana`/`thanos` 均 nologin；执行经堡垒机 + sudo | 禁止 root 运行服务 |
| 网络 | 新增端口最小化开放，源地址限节点级；Thanos Query 仅对 Grafana 与运维网段开放 | 策略带到期回收（30 天） |
| 生产安全 | 先备实例后主实例；改配置先 `promtool check`；Grafana 迁移前停写并 `pg_dump` | 每步三段式 |
| 高可用判据 | 任杀 1 个 Prometheus/Alertmanager 节点，告警与查询中断 ≤ 30 秒 | 不达标不得关闭旧实例 |

**双人复核签字点**：阶段二（Prometheus+Thanos）后、阶段三（Alertmanager 集群）后、阶段五（演练）后。

**二次确认**：所有 ⚠️ 命令前手工输入 `CONFIRM-<变更单号>`。

---

## 6. 执行步骤

### 6.1 变量表

| 变量名 | 含义 | 示例值 |
|---|---|---|
| `<变更单号>` | 变更工单号 | CHG-2026-1229-040 |
| `<Prometheus版本>` | Prometheus 版本 | 2.53.0 |
| `<Alertmanager版本>` | Alertmanager 版本 | 0.27.0 |
| `<Thanos版本>` | Thanos 版本 | 0.35.0 |
| `<Grafana版本>` | Grafana 版本 | 11.1.0 |
| `<mon-01>`~`<mon-04>` | 节点主机名/IP | mon-01.ops.internal |
| `<MinIO地址>` | MinIO S3 端点 | minio.ops.internal:9000 |
| `<PG地址>` | PostgreSQL 地址 | pg-01.ops.internal:5432 |
| `<Grafana域名>` | Grafana 统一入口 | grafana.ops.internal |
| `<Watchdog接收器>` | 外部心跳接收 URL | https://heartbeat.ops.internal/watchdog |
| `<探测点1>` | blackbox 探测点 | mon-probe-sh:9115 |

### 6.2 阶段一：备份与基线确认

**[执行环境: 堡垒机 → mon-01] [账号: opsdeploy（sudo 提权）]**

```bash
BKDIR=/data/backup/mon-$(date +%F); sudo mkdir -p "$BKDIR" && sudo chmod 700 "$BKDIR"
for f in /etc/prometheus/prometheus.yml /etc/alertmanager/alertmanager.yml \
         /etc/grafana/grafana.ini /etc/systemd/system/prometheus.service; do
  [ -f "$f" ] && sudo cp -a "$f" "$BKDIR/$(basename "$f")" && echo "BACKUP_OK $f"
done
# 记录基线：当前抓取目标数与活跃告警数（用于切换后对比）
curl -fsSG "http://localhost:9090/api/v1/targets?state=active" | jq '.data.activeTargets|length'
curl -fsSG "http://localhost:9093/api/v2/alerts" | jq 'length'
```

**预期输出**：`BACKUP_OK` 覆盖全部现有文件；目标数 ≥ 50、活跃告警数已记入变更单。
**判据/失败去向**：备份缺失 → 停止；目标数为 0 → 先修单机版再改造。

### 6.3 阶段二：Prometheus 双实例 + Thanos Sidecar + Query

**[执行环境: 堡垒机 → mon-02（先备），mon-01 同法] [账号: opsdeploy（sudo 提权）]**

```bash
# 1) 安装 Prometheus（指定版本 + sha256 校验）
V="<Prometheus版本>"; cd /tmp
curl -fSLO "https://github.com/prometheus/prometheus/releases/download/v${V}/prometheus-${V}.linux-amd64.tar.gz"
curl -fSLO "https://github.com/prometheus/prometheus/releases/download/v${V}/sha256sums.txt"
grep "linux-amd64.tar.gz" sha256sums.txt | sha256sum -c -
sudo tar -xzf prometheus-${V}.linux-amd64.tar.gz -C /opt && sudo ln -sfn /opt/prometheus-${V}.linux-amd64 /opt/prometheus
sudo useradd --system --no-create-home --shell /usr/sbin/nologin prometheus 2>/dev/null || true
sudo mkdir -p /etc/prometheus/rules /data/prometheus /etc/thanos && sudo chown -R prometheus:prometheus /data/prometheus
```

**预期输出**：`sha256sum -c` 显示 `OK`；目录存在。
**判据/失败去向**：校验失败 → 重下，两次失败暂停；目录权限不符 → `chown` 后复核。

**2) Prometheus 配置（两实例相同，差异仅在 `replica`；同时开启 Dump 供 Thanos 读取）**

```yaml
# /etc/prometheus/prometheus.yml（关键片段）
global: {scrape_interval: 15s, evaluation_interval: 15s}
rule_files: [/etc/prometheus/rules/*.rules.yml]
alerting:
  alertmanagers:
    - static_configs: [{targets: ["<mon-01>:9093", "<mon-02>:9093", "<mon-03>:9093"]}]
      http_config:
        basic_auth: {username: alertmanager, password_file: /etc/prometheus/secrets/am_basic_auth}  # vault 注入，600
scrape_configs:
  - job_name: prometheus
    static_configs: [{targets: ["localhost:9090"]}]
  - job_name: blackbox_http              # 其余目标同 SOP-MON-001，两实例保持完全一致
    metrics_path: /probe
    params: {module: [http_2xx]}
    file_sd_configs: [{files: [/etc/prometheus/file_sd/http_targets.json]}]
    relabel_configs:
      - {source_labels: [__address__], target_label: __param_target}
      - {source_labels: [module], target_label: __param_module}
      - {source_labels: [__param_target], target_label: instance}
      - {target_label: __address__, replacement: "<探测点1>"}
```

```bash
# 3) 写入配置与 unit（⚠️ 危险：覆盖配置并启动服务，需 CONFIRM-<变更单号>）
read -r -p "输入 CONFIRM-<变更单号>: " CFM; [ "$CFM" = "CONFIRM-<变更单号>" ] || exit 1
sudo cp -a /tmp/prometheus.yml /etc/prometheus/prometheus.yml      # 由发布包/配置库下发，内容同上方 YAML
echo "REPLICA=B" | sudo tee /etc/sysconfig/prometheus
sudo tee /etc/systemd/system/prometheus.service >/dev/null <<'EOF'
[Unit]
Description=Prometheus
After=network-online.target
[Service]
User=prometheus
EnvironmentFile=/etc/sysconfig/prometheus
ExecStart=/opt/prometheus/prometheus --config.file=/etc/prometheus/prometheus.yml \
  --storage.tsdb.path=/data/prometheus --storage.tsdb.retention.time=15d \
  --storage.tsdb.min-block-duration=2h --storage.tsdb.max-block-duration=2h \
  --web.enable-lifecycle --web.enable-admin-api \
  --storage.tsdb.external-labels=replica=${REPLICA}
Restart=on-failure
[Install]
WantedBy=multi-user.target
EOF
sudo promtool check config /etc/prometheus/prometheus.yml | tail -n 2
sudo systemctl daemon-reload && sudo systemctl enable --now prometheus && sleep 5 && sudo systemctl is-active prometheus
curl -fsSG "http://localhost:9090/api/v1/status/buildinfo" | jq -r '.data.version'
```

**预期输出**：`SUCCESS`；`active`；版本号 = `<Prometheus版本>`。
**判据/失败去向**：`failed` → `journalctl -u prometheus -n 60` 查 YAML/端口/权限错误；配置类回滚至 `$BKDIR` 备份；15 分钟未解升级。

```bash
# 4) Thanos Sidecar 安装与启动
TV="<Thanos版本>"; cd /tmp
curl -fSLO "https://github.com/thanos-io/thanos/releases/download/v${TV}/thanos-${TV}.linux-amd64.tar.gz"
curl -fSLO "https://github.com/thanos-io/thanos/releases/download/v${TV}/thanos-${TV}.linux-amd64.tar.gz.sha256"
sha256sum -c thanos-${TV}.linux-amd64.tar.gz.sha256
sudo tar -xzf thanos-${TV}.linux-amd64.tar.gz -C /opt && sudo install -m 755 /opt/thanos-${TV}.linux-amd64/thanos /usr/local/bin/thanos
sudo tee /etc/thanos/objstore.yml >/dev/null <<'EOF'
type: S3
config: {bucket: thanos, endpoint: <MinIO地址>, insecure: false,
         access_key: "<vault:secret/thanos/access-key>", secret_key: "<vault:secret/thanos/secret-key>"}
EOF
sudo chmod 640 /etc/thanos/objstore.yml && sudo chown root:prometheus /etc/thanos/objstore.yml
sudo tee /etc/systemd/system/thanos-sidecar.service >/dev/null <<'EOF'
[Unit]
Description=Thanos Sidecar
After=prometheus.service
[Service]
User=prometheus
ExecStart=/usr/local/bin/thanos sidecar --tsdb.path=/data/prometheus \
  --prometheus.url=http://127.0.0.1:9090 --http-address=0.0.0.0:10902 \
  --grpc-address=0.0.0.0:10901 --objstore.config-file=/etc/thanos/objstore.yml --min-time=-2h
Restart=on-failure
[Install]
WantedBy=multi-user.target
EOF
# ⚠️ 危险：启动 Sidecar（需 CONFIRM-<变更单号>）
sudo systemctl daemon-reload && sudo systemctl enable --now thanos-sidecar && sleep 5 && sudo systemctl is-active thanos-sidecar
curl -fsS "http://localhost:10902/-/healthy" && echo "SIDECAR_OK"
```

**预期输出**：`active`、`SIDECAR_OK`。
**判据/失败去向**：`failed` → 查对象存储连通与凭据（`thanos tools bucket ls --objstore.config-file=/etc/thanos/objstore.yml`）；凭据错误走第 8 节 8.4。

**5) 在 mon-01 重复上述步骤（`REPLICA=A`）；在 mon-03 部署 Thanos Query：**

```ini
# mon-03: /etc/systemd/system/thanos-query.service（[Service] 片段）
User=thanos
ExecStart=/usr/local/bin/thanos query --http-address=0.0.0.0:10901 --grpc-address=0.0.0.0:10900 \
  --query.replica-label=replica --endpoint=mon-01:10901 --endpoint=mon-02:10901 --store=<MinIO地址>
```

```bash
sudo systemctl daemon-reload && sudo systemctl enable --now thanos-query && sleep 3
curl -fsSG "http://localhost:10901/api/v1/query" --data-urlencode 'query=count(up)' | jq -r '.data.result[0].value[1]'
# 期望：数值 ≈ 目标数（每 target 仅 1 条，已按 replica 去重）；与单实例 up 条数一致
```

**预期输出**：与 mon-01 单实例 `count(up)` 一致。
**判据/失败去向**：结果约为两倍 → 检查 `--query.replica-label=replica` 与 `external_labels` 实际值（`/api/v1/status/flags`）；为空 → 查 Sidecar `10901` 连通。

### 6.4 阶段三：Alertmanager 3 节点 gossip 集群

**[执行环境: 堡垒机 → mon-01/02/03] [账号: opsdeploy（sudo 提权）]**

**配置要点**（`/etc/alertmanager/alertmanager.yml`，三节点相同）：`route` 按 `severity=critical` → 电话通道（`repeat_interval: 1h`），其余 → 群 webhook（`repeat_interval: 4h`）；`group_by: [alertname, cluster, service]`、`group_wait: 30s`、`group_interval: 5m`；`inhibit_rules` 用 `severity=critical` 抑制同 `alertname+instance` 的 warning；接收器地址为 `<告警网关>` webhook，凭据存 `<vault:secret/am/webhook-token>`。

```bash
# ⚠️ 危险：写入集群 unit 并重启 Alertmanager（需 CONFIRM-<变更单号>）
read -r -p "输入 CONFIRM-<变更单号>: " CFM; [ "$CFM" = "CONFIRM-<变更单号>" ] || exit 1
sudo tee /etc/systemd/system/alertmanager.service >/dev/null <<'EOF'
[Unit]
Description=Alertmanager
After=network-online.target
[Service]
User=alertmanager
ExecStart=/opt/alertmanager/alertmanager --config.file=/etc/alertmanager/alertmanager.yml \
  --storage.path=/data/alertmanager --cluster.listen-address=0.0.0.0:9094 \
  --cluster.peer=mon-01:9094 --cluster.peer=mon-02:9094 --cluster.peer=mon-03:9094 \
  --cluster.advertise-address=$(hostname -i) --web.listen-address=0.0.0.0:9093
Restart=on-failure
[Install]
WantedBy=multi-user.target
EOF
sudo systemctl daemon-reload && sudo systemctl enable --now alertmanager && sleep 5 && sudo systemctl is-active alertmanager
curl -fsSG "http://localhost:9093/api/v2/status" | jq -r '.cluster.status'
```

**预期输出**：`active`；三节点均 `settled`（非 `unsettled`/`error`），`peers` 含 3 个节点。
**判据/失败去向**：`unsettled` → 查 9094 互通、节点时间差 < 1s；单节点起不来 → 修该节点，剩 2 节点已满足 quorum。

**集群去重验证（只读，不产生真实告警）**：

```bash
curl -fsS -X POST "http://<mon-01>:9093/api/v2/alerts" -H 'Content-Type: application/json' \
  -d '[{"labels":{"alertname":"HA-Drill-Test","severity":"info","team":"ops"},"annotations":{"summary":"演练测试告警"},"startsAt":"'$(date -u +%FT%TZ)'"}]'
sleep 30
for h in mon-01 mon-02 mon-03; do echo -n "$h: "; curl -fsSG "http://$h:9093/api/v2/alerts?filter=alertname=HA-Drill-Test" | jq 'length'; done
```

**预期输出**：三行均为 `1`；`<告警网关>` 只收到 1 条通知（`severity=info` 测试标记）。
**判据/失败去向**：网关收到 > 1 条 → 节点未成簇或存在旧单机 AM 仍被 Prometheus 引用，按第 8 节 8.3。

### 6.5 阶段四：Grafana 双实例 + 外置 PostgreSQL

**[执行环境: 堡垒机 → mon-01（Grafana-1）] [账号: opsdeploy（sudo 提权）]**

**`/etc/grafana/grafana.ini` 关键项**：`[database]` `type=postgres`、`host=<PG地址>`、`name=grafana`、`user=grafana`、`password=<vault:secret/grafana/db-password>`、`ssl_mode=require`；`[server]` `domain=<Grafana域名>`；`[security]` `secret_key=<vault:secret/grafana/secret-key>`；`[metrics]` `enabled=true`。凭据由 EnvironmentFile 注入（`GF_DATABASE_PASSWORD`），不落明文。

```bash
# ⚠️ 危险：切库前必须先 pg_dump（需 CONFIRM-<变更单号>）
read -r -p "输入 CONFIRM-<变更单号>: " CFM; [ "$CFM" = "CONFIRM-<变更单号>" ] || exit 1
pg_dump -Fc -h <PG地址> -U grafana grafana > /data/backup/mon-$(date +%F)/grafana-pre.dump && ls -l /data/backup/mon-$(date +%F)/grafana-pre.dump
sudo cp -a /etc/grafana/grafana.ini /etc/grafana/grafana.ini.bak-$(date +%F)
sudo cp -a /tmp/grafana.ini.new /etc/grafana/grafana.ini      # 由配置库下发，内容同上
sudo systemctl restart grafana-server && sleep 5 && sudo systemctl is-active grafana-server
curl -fsS "http://localhost:3000/api/health" | jq -r '.database'
```

**预期输出**：`grafana-pre.dump` > 10 KB；`active`；`.database` 为 `ok`。
**判据/失败去向**：迁移失败/连接超时 → 核对 PG 连通、账号对 `grafana` 库全部权限、`ssl_mode`；30 分钟未解回滚单库版（`type=sqlite3`）。

**双实例与入口**：Grafana-2 同配置部署在 mon-02；入口 LB（LVS/Nginx/云 LB）指向两台 3000 端口，健康检查 `/api/health`。两实例共享同一 PG 后大盘、用户、数据源一致。

### 6.6 阶段五：Watchdog 与监控系统自监控

**[执行环境: 堡垒机 → mon-01] [账号: opsdeploy（sudo 提权）]**

```yaml
# /etc/prometheus/rules/watchdog.rules.yml
groups:
  - name: watchdog
    rules:
      - alert: Watchdog
        expr: vector(1)
        labels: {severity: none, team: ops}
        annotations: {summary: "监控链路心跳：收到说明 Prometheus→Alertmanager→网关 通路正常"}
      - alert: PrometheusDown
        expr: up{job="prometheus"} == 0
        for: 1m
        labels: {severity: critical, team: ops}
        annotations: {summary: "Prometheus 实例不可抓取 {{ $labels.instance }}"}
      - alert: PrometheusTargetsDown
        expr: count(up == 0) / count(up) > 0.2
        for: 5m
        labels: {severity: warning, team: ops}
        annotations: {summary: "超过 20% 目标抓取失败"}
      - alert: AlertmanagerClusterUnsettled
        expr: changes(alertmanager_cluster_status_settled[10m]) > 0 or alertmanager_cluster_members != on(cluster) group_left() count(alertmanager_cluster_members)
        for: 5m
        labels: {severity: warning, team: ops}
        annotations: {summary: "Alertmanager 集群成员不一致"}
      - alert: ThanosSidecarNotUploading
        expr: rate(thanos_objstore_bucket_operation_successful_total[15m]) == 0
        for: 30m
        labels: {severity: warning, team: ops}
        annotations: {summary: "Thanos Sidecar 30 分钟未向对象存储上传"}
```

```bash
# ⚠️ 危险：写入规则并 reload（需 CONFIRM-<变更单号>）
read -r -p "输入 CONFIRM-<变更单号>: " CFM; [ "$CFM" = "CONFIRM-<变更单号>" ] || exit 1
sudo install -o prometheus -g prometheus -m 644 /tmp/watchdog.rules.yml /etc/prometheus/rules/watchdog.rules.yml
sudo promtool check rules /etc/prometheus/rules/watchdog.rules.yml | tail -n 2
curl -fsS -X POST "http://localhost:9090/-/reload" && echo RELOADED
```

**预期输出**：`SUCCESS`；`RELOADED`；`<告警网关>` 5 分钟内收到 1 条 `Watchdog`（`severity=none`）。**外部接收器规则**：5 分钟未收到 Watchdog → 自动向值班发“监控已失联”P1 并转人工巡检大盘（SOP-OPS-001）。
**判据/失败去向**：未收到 → 查路由是否把 `severity=none` 丢弃、`alertmanager_notifications_failed_total`；走第 8 节 8.5。

### 6.7 阶段六：备份与恢复

**[执行环境: 堡垒机 → 监控主机] [账号: opsdeploy（sudo 提权）]**

```bash
sudo tee /usr/local/bin/mon-backup.sh >/dev/null <<'EOF'
#!/usr/bin/env bash
set -euo pipefail
D=$(date +%F); B=/data/backup/mon-$D; mkdir -p "$B"
log(){ printf '{"time":"%s","host":"%s","action":"%s","result":"%s"}\n' "$(date -Is)" "$(hostname)" "$1" "$2"; }
tar -czf "$B/etc-mon.tgz" /etc/prometheus /etc/alertmanager /etc/thanos /etc/grafana || { log tar FAIL; exit 1; }
pg_dump -Fc -h <PG地址> -U grafana grafana > "$B/grafana.dump" || { log pg_dump FAIL; exit 1; }
log backup "OK $B"
find /data/backup -maxdepth 1 -name 'mon-*' -mtime +14 -exec rm -rf {} +; log cleanup OK
EOF
sudo chmod 750 /usr/local/bin/mon-backup.sh && sudo crontab -l 2>/dev/null | grep -q mon-backup || \
  (sudo crontab -l 2>/dev/null; echo "0 2 * * * /usr/local/bin/mon-backup.sh >> /var/log/mon-backup.log 2>&1") | sudo crontab -
# ⚠️ 危险：立即执行一次备份（会清理 14 天前备份，需 CONFIRM-<变更单号>）
read -r -p "输入 CONFIRM-<变更单号>: " CFM; [ "$CFM" = "CONFIRM-<变更单号>" ] || exit 1
sudo /usr/local/bin/mon-backup.sh && ls -lh /data/backup/mon-$(date +%F)/
```

**预期输出**：两条 `OK` JSON 日志；目录含 `etc-mon.tgz`（> 10 KB）与 `grafana.dump`（> 10 KB）。
**判据/失败去向**：任一步 FAIL → 退出码非 0，查 PG 连通/账号或磁盘；恢复验证（每季度演练）：解压到 `/tmp/restore` 后 `diff -r /etc/prometheus /tmp/restore/etc/prometheus` 差异为 0；`pg_restore --list grafana.dump` 成功。

### 6.8 阶段七：演练切换验证（必须双人，复核人在场）

**[执行环境: 堡垒机 → mon-01] [账号: opsdeploy（sudo 提权）]**

```bash
# 演练 1：停 mon-01 的 Prometheus（⚠️ 危险：停主实例，需 CONFIRM-<变更单号>）
read -r -p "输入 CONFIRM-<变更单号>: " CFM; [ "$CFM" = "CONFIRM-<变更单号>" ] || exit 1
sudo systemctl stop prometheus && sleep 30
curl -fsSG "http://<mon-03>:10901/api/v1/query" --data-urlencode 'query=count(up)' | jq -r '.data.result[0].value[1]'   # Thanos 仍可查
curl -fsSG "http://<mon-02>:9090/api/v1/query" --data-urlencode 'query=count(up)' | jq -r '.data.result[0].value[1]'   # 备实例正常
# 演练 2：停 mon-01 的 Alertmanager，2/3 quorum 下告警仍可发送
sudo systemctl stop alertmanager && sleep 5
curl -fsSG "http://<mon-02>:9093/api/v2/status" | jq -r '.cluster.status'
sudo systemctl start prometheus && sudo systemctl start alertmanager && sleep 30
sudo systemctl is-active prometheus alertmanager
```

**预期输出**：停 1 个 Prometheus 期间 Thanos 与 mon-02 的 `count(up)` 与基线一致；停 1 个 Alertmanager 后集群仍 `settled`；测试告警仍送达；恢复后均 `active`。
**判据/失败去向**：Thanos 结果下降 → 查 Sidecar `--min-time=-2h` 与对象存储；AM 非 settled → 查剩余节点 quorum；演练失败不得关闭旧单机入口，按第 9 节回退并另约窗口复演。

### 6.9 阶段八：切换流量与下线旧入口

**⚠️ 危险**：将 Grafana 入口（DNS/LB）与 Prometheus 数据源从旧单机切到 Thanos Query / 新实例；切换前复核人确认 6.8 通过并手工输入 `CONFIRM-<变更单号>`。切换后观察 30 分钟：告警送达率 100%、大盘无空白、目标数与基线一致；确认后旧单机保留 7 天只读作为回滚点，再下线。

---

## 7. 验证方法

| 验证项 | 方法 | 通过判据 |
|---|---|---|
| 双实例抓取 | 两实例 `/api/v1/targets` | 目标数一致，up 比例均 ≥ 99% |
| 去重查询 | Thanos Query `count(up)` | 与单实例一致（不翻倍） |
| 对象存储上传 | `thanos_objstore_bucket_operation_successful_total` | 每 15 分钟增长 > 0 |
| Alertmanager 集群 | 三节点 `/api/v2/status` | peers=3，status=settled |
| 通知去重 | 测试告警观察网关 | 仅 1 条通知，三节点告警视图一致 |
| Grafana 外置库 | `/api/health` | database=ok，重启后大盘/用户不丢 |
| Watchdog | 告警网关 5 分钟心跳 | 1 条/5 分钟，缺失即 P1 |
| 备份可恢复 | 6.7 恢复验证 | diff=0，`pg_restore --list` 成功 |
| 单点故障 | 6.8 演练 | 查询/告警中断 ≤ 30 秒 |

---

## 8. 异常处理

| # | 现象 | 判定 | 处置 | 升级 |
|---|---|---|---|---|
| 8.1 | Thanos Query 结果翻倍 | 同 target 2 条 | 检查 `--query.replica-label=replica` 与 `external_labels.replica` 实际值 | 平台负责人 |
| 8.2 | Alertmanager `unsettled` | 集群状态非 settled | 查 9094 互通、三节点互指、时间同步；重启单节点 | 30 分钟未解 → 经理 |
| 8.3 | 重复发送告警 | 网关同告警 > 1 条/周期 | 核对三节点同集群；确认 Prometheus 未指向已下线旧 AM | 平台负责人 |
| 8.4 | Sidecar 上传失败 | `thanos_objstore_*` 失败计数增长 | 查 `<MinIO地址>` 连通、bucket、access key 是否过期（vault 轮换后重启 Sidecar 读新值） | 存储团队 + 安全 |
| 8.5 | Watchdog 未送达 | 网关 5 分钟无心跳 | 按 `alertmanager_notifications_failed_total` → 路由 → 接收器排查；期间人工巡检大盘 | 立即升级值班经理 |
| 8.6 | Grafana 迁移后登录/大盘丢失 | 登录报错或数据源空 | 核对 `pg_restore` 备份、`[database]` 指向、`secret_key` 一致（影响加密的数据源凭据） | 平台负责人 |
| 8.7 | 目标抓取失败比例 > 20% | `PrometheusTargetsDown` 触发 | 两实例同时失败 → 查目标网络/DNS；仅一个 → 查该节点网络；暂停 6.9 切流量 | 值班经理 |
| 8.8 | Loki 单节点故障 | 3100 不可用 | 临时将 Promtail clients 指向另一节点（逐主机变更单）；恢复后切回 | 平台负责人 |

---

## 9. 回滚方案

| 项目 | 内容 |
|---|---|
| 触发条件 | 6.8 演练失败；告警送达率 < 100%；Grafana 不可用 > 5 分钟；集群持续 `unsettled` > 15 分钟；对象存储写入持续失败 > 30 分钟 |
| 回滚步骤 | ① 入口切回旧单机（DNS/LB，⚠️ 需 `CONFIRM-<变更单号>`）；② 恢复 `$BKDIR` 中 prometheus.yml/alertmanager.yml/grafana.ini，停新组件（`systemctl disable --now thanos-sidecar thanos-query`）；③ 启动旧实例并 `promtool check config`；④ 第 7 节 1、5、6 项复验；⑤ 通知值班与业务 |
| 回滚验证 | 旧入口大盘正常、告警可达、目标数回到基线；旧实例 curl 返回 200 |
| 回滚时限 | 发现后 10 分钟内；冻结期 5 分钟内 |
| 回滚后动作 | 变更单记录失败组件与日志；保留新部署目录与备份 30 天；复盘后另约窗口 |

---

## 10. 审计记录

| 字段 | 填写要求 |
|---|---|
| 变更单号 / 风险等级 | L3 |
| 操作人 / 复核人 / 堡垒机会话 ID | 真实姓名 + 会话 ID |
| 操作时间（起/止） | 精确到分钟，含时区 |
| 变更节点列表与组件版本 | 5 台主机 + 版本号 |
| 演练结果 | 6.8 每项通过/失败，切换中断时长 |
| 备份文件清单与校验 | 备份路径、pg_dump 大小 |
| 执行结果 | 成功 / 失败 / 回滚 |
| 验证结果 | 第 7 节逐项 |
| 安全复核 | 凭据轮换记录、防火墙到期日 |

- **归档路径**：`/data/ops/audit/mon/ha/<年>/<变更单号>/`
- **留存周期**：≥ 3 年
- **权限**：`ops` 组只读；审计可导出

---

## 11. 附录

### 附录 A：组件与告警链路示意

```text
Prometheus-A(mon-01) ─┐   ┌─ Thanos Sidecar ─┐
                      ├───┤                  ├── Thanos Query(mon-03) ── Grafana
Prometheus-B(mon-02) ─┘   └─ Thanos Sidecar ─┘         │
         │ 告警                                        └── MinIO 对象存储
         ▼
Alertmanager×3 (mon-01/02/03, gossip 9094) ── 通知网关 ── 值班通道；网关未收到 Watchdog → 人工接管
```

### 附录 B：单点故障切换检查脚本 `ha_failover_check.sh`

```bash
#!/usr/bin/env bash
# 用法: ha_failover_check.sh --primary mon-01 --peer mon-02 --am mon-03 [--dry-run]
set -euo pipefail
DRY_RUN=0; P=""; PEER=""; AM=""
while [[ $# -gt 0 ]]; do case "$1" in
  --dry-run) DRY_RUN=1; shift ;; --primary) P="$2"; shift 2 ;;
  --peer) PEER="$2"; shift 2 ;; --am) AM="$2"; shift 2 ;;
  *) echo '{"level":"ERROR","msg":"unknown arg"}'; exit 2 ;;
esac; done
log(){ printf '{"time":"%s","host":"%s","action":"%s","result":"%s"}\n' "$(date -Is)" "$(hostname)" "$1" "$2"; }
if [[ "$DRY_RUN" == "1" ]]; then log check "DRY_RUN(primary=$P peer=$PEER am=$AM)"; exit 0; fi
ok=0
curl -fsS --max-time 5 "http://$PEER:9090/-/healthy" >/dev/null && log "prometheus:$PEER" OK || { log "prometheus:$PEER" FAIL; ok=1; }
curl -fsS --max-time 5 "http://$AM:9093/api/v2/status" | jq -e '.cluster.status=="settled"' >/dev/null \
  && log "am_cluster:$AM" settled || { log "am_cluster:$AM" FAIL; ok=1; }
curl -fsS --max-time 5 "http://$AM:10901/-/healthy" >/dev/null && log "thanos_query:$AM" OK || { log "thanos_query:$AM" FAIL; ok=1; }
exit $ok
```

说明：`--dry-run` 仅打印参数；JSON 日志含时间/主机/动作/结果；只读幂等；任一失败退出码 1。

### 附录 C：参考

- 上位规范：`00-SOP编制规范.md`
- 关联 SOP：SOP-MON-001（监控对象接入）、SOP-MON-006（日志接入）、SOP-MON-008（拨测）、SOP-MON-010（告警规则评审）

---

## 修订记录

| 版本 | 日期 | 修改人 | 修改说明 |
|---|---|---|---|
| v1.0 | 2026-12-29 | lead | 初版发布 |
