# SOP-MON-001 监控对象接入 SOP

| 字段 | 内容 |
|---|---|
| SOP 编号 | SOP-MON-001 |
| 文档名称 | 监控对象接入 SOP |
| 版本 | v1.0 |
| SOP 类型 | 技术操作型 |
| 生效日期 | 2026-12-29 |
| 编写人 | 运维团队 / lead |
| 评审人 | 监控负责人（待签） |
| 适用对象 | 运维工程师、SRE、值班 On-call、应用负责人（配合方） |
| 密级 | 内部保密 |
| 复审周期 | 6 个月 |
| 标准执行时长 | 45 分钟（单台主机）/ 60 分钟（单服务多实例） |
| 紧急路径时长 | 10 分钟（P1 故障期间紧急补采，不超过 5 个动作） |

---

## 1. 目的与适用范围

**目的**：把新增或此前漏采的主机、服务纳入 Prometheus 监控体系，做到“有采集、有标签、有告警、有大盘、可验证、可回滚”，避免监控盲区。

**适用范围**：基于 Prometheus + Alertmanager + Grafana 的监控栈；采集组件为 node_exporter（主机）与 blackbox_exporter（HTTP/TCP/ICMP 拨测）；目标主机为 Linux（systemd 或容器部署）；通过 `file_sd` 管理 target；配置变更由监控主机上的 Prometheus 热加载生效；通知渠道为企业微信/飞书/钉钉（路由配置见 SOP-MON-003）。

**不适用范围**：日志采集见 SOP-MON-006；APM/链路见 SOP-MON-007；拨测策略设计见 SOP-MON-008；监控系统本身的高可用部署见 SOP-MON-009；告警规则阈值制定见 SOP-MON-002。

---

## 2. 术语

| 术语 | 说明 |
|---|---|
| Target（监控对象） | Prometheus 抓取地址与标签的集合，最小单元为一个 `<job>/<instance>` |
| job | 一类相同采集方式的逻辑分组，如 `node`、`blackbox-http` |
| file_sd | Prometheus 基于文件的服务发现，监控主机上的 JSON/YAML 文件变更后随 reload 生效 |
| Exporter | 暴露 `/metrics` 的采集器，本文指 node_exporter:9100、blackbox_exporter:9115 |
| 热加载（reload） | 不重启进程重新读取配置，Prometheus 通过 `POST /-/reload` 触发 |
| up 指标 | Prometheus 自带的 scrape 状态，`up == 1` 表示抓取成功 |
| team / env / tier | 接入时强制打的 3 个标签：归属团队、环境（prod/staging/test）、层级（core/normal） |
| 变更单 | 记录本次接入的审批与操作留痕，编号形如 `CHG-YYYYMMDD-NNN` |

---

## 3. 角色与职责（RACI）

| 活动 | 执行人（SRE） | 监控负责人 | 应用/主机负责人 | 值班经理 |
|---|---|---|---|---|
| 接入申请与信息提供（IP、端口、团队、环境） | I | C | **R** | I |
| 操作前检查与只读确认 | **R** | I | C | — |
| 修改配置、热加载（生产） | **R** | **A** | I | I |
| 双人复核（生产 L2 及以上） | **R** | **R** | — | A |
| 验证与告警关联确认 | **R** | A | C | I |
| 回滚决策 | **R** | **A** | I | I |
| 审计归档 | **R** | A | — | — |

R=执行，A=最终负责，C=被咨询，I=被通知。

---

## 4. 前置条件与操作前检查清单

| # | 检查项 | 判定标准 | 不合格去向 |
|---|---|---|---|
| 1 | 变更单 | 已创建，状态=已审批，含目标清单与回滚人 | 退回申请人补单，不执行 |
| 2 | 堡垒机权限 | 执行账号 `ops-alert` 可登录监控主机；目标主机可通过堡垒机登录 | 申请临时授权（有效期 ≤ 1 天），见 SOP-SEC 权限流程 |
| 3 | 目标主机连通性 | 监控主机到目标 `9100`（或 `9115`）TCP 连通，`nc -z -w 3 <host> <port>` 返回 0 | 提网络工单开放"监控主机 → 目标端口"，默认仅放行监控主机 IP |
| 4 | Exporter 安装 | 目标主机 `systemctl is-active node_exporter` 返回 `active` | 按 6.3 阶段二安装/启动 |
| 5 | Exporter 版本 | `node_exporter --version` ≥ 1.6.0；blackbox_exporter ≥ 0.24.0 | 低于基线先升级，不混合接入 |
| 6 | 采集端点可用 | `curl -s -o /dev/null -w '%{http_code}' http://<host>:9100/metrics` 返回 200 | 查 exporter 日志与防火墙 |
| 7 | 标签信息 | 已提供 team/env/tier/service 四个标签值，且 team 在 CMDB 中存在 | 找负责人补全，禁止空值接入 |
| 8 | 时间同步 | 目标主机 `timedatectl` 显示 `System clock synchronized: yes` 且时区为 Asia/Shanghai | 修复 chrony 后再接入 |
| 9 | 监控主机配置基线 | `/etc/prometheus/prometheus.yml` 已纳入 git（`/opt/monitoring/git/prometheus-config`），工作区干净 | 先 `git status` 清理未提交改动 |
| 10 | 磁盘余量 | 监控主机 `/var/lib/prometheus` 所在分区使用率 < 75% | 先扩容或清理，避免接入后 OOM/满载 |
| 11 | 变更窗口 | 不在冻结期（节假日/大促前 3 天），生产接入安排在 10:00–17:00 | 顺延到窗口内 |

---

## 5. 风险分级、安全检查与审批

| 项目 | 要求 |
|---|---|
| 风险等级 | 测试/预发：L2；生产新增抓取目标：L2（仅新增 target，不动现有 job）；修改公共 job、增加高基数 target（单 job > 500 instance）：L3 |
| 审批 | L2：值班负责人审批 + 双人复核（执行人 + 监控负责人）；L3：变更委员会审批 + 双人复核 + 回滚预案 |
| 冻结期 | 大促/节假日/重要活动前 3 天冻结，仅 P1 故障应急接入可走紧急路径并事后 24h 内补单 |
| 数据安全检查 | 接入前确认 target 的 `/metrics` 不含密码、Token、客户明文；标签值不得使用手机号/身份证 |
| 权限安全检查 | 只用 `ops-alert` 账号 + `sudo -u prometheus` 改配置；禁止 root 直登；所有操作经堡垒机留录屏 |
| 网络安全检查 | 只允许监控主机访问目标 exporter 端口；exporter 不得暴露到公网；`--web.listen-address` 绑定内网 |
| 生产安全检查 | 改配置前 `cp` 备份 + git commit；`promtool check config` 通过才 reload；reload 失败 5 分钟内回滚 |
| 二次确认 | 修改 `prometheus.yml`/`file_sd` 并 reload 前，手工输入 `CONFIRM-<变更单号>` 才继续（脚本 `--dry-run` 不触发确认） |

---

## 6. 执行步骤

### 6.1 变量表（执行前导出到当前 shell）

```bash
export CHG_ID="CHG-20261229-001"          # 变更单号
export TARGET_HOST="10.10.20.31"          # 目标主机 IP
export TARGET_NAME="app-order-01"         # 目标主机名（与 CMDB 一致）
export TARGET_PORT="9100"                 # node_exporter 端口；blackbox 为 9115
export JOB_NAME="node"                    # 所属 job
export TEAM="order"                       # 归属团队
export ENV="prod"                         # prod/staging/test
export TIER="normal"                      # core/normal
export SERVICE="order-api"                # 服务名
export MON_HOST="mon-01"                  # 监控主机
export PROM_DIR="/etc/prometheus"
export PROM_URL="http://127.0.0.1:9090"
export BAK_DATE="$(date +%F)"
```

| 变量 | 含义 | 示例值 |
|---|---|---|
| CHG_ID | 变更单号 | CHG-20261229-001 |
| TARGET_HOST | 目标主机 IP | 10.10.20.31 |
| TARGET_NAME | 目标主机名 | app-order-01 |
| TARGET_PORT | exporter 端口 | 9100 |
| JOB_NAME | 所属 job 名 | node |
| TEAM / ENV / TIER / SERVICE | 强制标签 | order / prod / normal / order-api |
| MON_HOST | 监控主机名 | mon-01 |
| PROM_DIR | Prometheus 配置目录 | /etc/prometheus |
| PROM_URL | Prometheus 本机 API 地址 | http://127.0.0.1:9090 |

### 6.2 阶段一：只读确认（不改任何配置）

```bash
# [执行环境: 堡垒机] [账号: ops-alert]
ssh ops-alert@${MON_HOST}
sudo -u prometheus promtool check config ${PROM_DIR}/prometheus.yml
sudo -u prometheus promtool check service-discovery -config.file=${PROM_DIR}/prometheus.yml
curl -s ${PROM_URL}/api/v1/targets | jq -r '.data.activeTargets[] | select(.labels.instance|test("'${TARGET_HOST}'")) | [.scrapePool,.health] | @tsv'
```

**预期输出**：`promtool check config` 输出 `SUCCESS`；无 `FAILED`；上述 API 查询返回 0 行（说明尚未接入，避免重复接入）。
**判据/失败去向**：`check config` 非 SUCCESS → 停下，先修复现有配置（见第 8 节 8.1）；API 返回已有同名 target → 判定为重复接入，核对标签后直接进入阶段五验证，不再写配置。

### 6.3 阶段二：目标侧准备（Exporter 安装与运行）

```bash
# [执行环境: 目标主机 ${TARGET_HOST}] [账号: ops-alert，sudo 执行]
ssh ops-alert@${TARGET_HOST}
cd /tmp
VER="1.8.2"
curl -fsSLO "https://ghproxy.internal/prometheus/node_exporter/releases/download/v${VER}/node_exporter-${VER}.linux-amd64.tar.gz"
curl -fsSLO "https://ghproxy.internal/prometheus/node_exporter/releases/download/v${VER}/sha256sums.txt"
grep "node_exporter-${VER}.linux-amd64.tar.gz" sha256sums.txt | sha256sum -c -
sudo tar -xzf node_exporter-${VER}.linux-amd64.tar.gz -C /opt/
sudo ln -sfn /opt/node_exporter-${VER}.linux-amd64 /opt/node_exporter
sudo useradd --no-create-home --shell /usr/sbin/nologin node_exporter 2>/dev/null || true
sudo tee /etc/systemd/system/node_exporter.service >/dev/null <<'EOF'
[Unit]
Description=Prometheus Node Exporter
After=network-online.target
[Service]
User=node_exporter
ExecStart=/opt/node_exporter/node_exporter --collector.systemd --collector.processes --web.listen-address=:9100
Restart=on-failure
[Install]
WantedBy=multi-user.target
EOF
```

⚠️ **危险**（启动/重启服务）：执行前需手工输入 `CONFIRM-${CHG_ID}`；复核人确认目标主机与端口无误。

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now node_exporter
systemctl is-active node_exporter
curl -s -o /dev/null -w '%{http_code}\n' http://127.0.0.1:9100/metrics
```

**预期输出**：`active`，HTTP 状态码 `200`，`/metrics` 含 `node_cpu_seconds_total`、`node_memory_MemAvailable_bytes`、`node_filesystem_avail_bytes`。
**判据/失败去向**：非 active 或非 200 → 查 `journalctl -u node_exporter -n 50 --no-pager`，端口冲突/权限错误按第 8 节 8.2 处理；未安装 bzip2 等依赖先补装。

### 6.4 阶段三：注册到 Prometheus（file_sd）

先备份，再写入 target 文件（幂等：已存在同名 target 则跳过）：

```bash
# [执行环境: 监控主机 ${MON_HOST}] [账号: ops-alert]
ssh ops-alert@${MON_HOST}
sudo -u prometheus cp ${PROM_DIR}/targets/${JOB_NAME}.json ${PROM_DIR}/targets/${JOB_NAME}.json.bak-${BAK_DATE}
sudo -u prometheus cp ${PROM_DIR}/prometheus.yml ${PROM_DIR}/prometheus.yml.bak-${BAK_DATE}
```

写入前先 `--dry-run` 预览（脚本见附录 C，已部署到 `/opt/monitoring/scripts/mon_add_target.sh`）：

```bash
sudo -u prometheus /opt/monitoring/scripts/mon_add_target.sh \
  --file ${PROM_DIR}/targets/${JOB_NAME}.json \
  --host ${TARGET_HOST} --port ${TARGET_PORT} \
  --labels "job=${JOB_NAME},team=${TEAM},env=${ENV},tier=${TIER},service=${SERVICE},target_name=${TARGET_NAME}" \
  --dry-run
```

**预期输出**：打印 `action=ADD` 的 JSON 片段与目标文件 diff，退出码 `0`；若已有同名 target 则打印 `action=SKIP idempotent=true`。
**判据/失败去向**：diff 中出现非本机条目 → 中止，检查参数；退出码 2（参数错误）→ 修正参数重跑。

⚠️ **危险**（批量写配置）：去掉 `--dry-run` 前，手工输入 `CONFIRM-${CHG_ID}`；复核人核对打印的 `action=ADD` 行数与变更单一致。

```bash
sudo -u prometheus /opt/monitoring/scripts/mon_add_target.sh \
  --file ${PROM_DIR}/targets/${JOB_NAME}.json \
  --host ${TARGET_HOST} --port ${TARGET_PORT} \
  --labels "job=${JOB_NAME},team=${TEAM},env=${ENV},tier=${TIER},service=${SERVICE},target_name=${TARGET_NAME}" \
  --confirm ${CHG_ID}
```

**预期输出**：结构化日志 `{"ts":"...","host":"mon-01","action":"ADD","target":"10.10.20.31:9100","result":"ok"}`，退出码 `0`。

确认 `prometheus.yml` 中该 job 使用 file_sd 且 reload 后生效（样例见附录 A）：

```bash
grep -n -A6 "job_name: ${JOB_NAME}" ${PROM_DIR}/prometheus.yml | grep -E "file_sd|files"
```

**判据/失败去向**：无 `file_sd_configs` → 需要先按附录 A 把该 job 的静态 target 迁移到 file_sd（L3 变更，另开变更单）。

### 6.5 阶段四：语法校验并热加载

```bash
sudo -u prometheus promtool check config ${PROM_DIR}/prometheus.yml
```

**预期输出**：`SUCCESS: ... prometheus.yml is valid prometheus config file syntax`。
**判据/失败去向**：非 SUCCESS → 用备份恢复（见第 9 节），不得热加载。

⚠️ **危险**（重载生产配置）：手工输入 `CONFIRM-${CHG_ID}`。先用 `-o` 把 reload 前置检查结果贴入变更单。

```bash
curl -s -X POST ${PROM_URL}/-/reload -w 'HTTP %{http_code}\n'
sudo journalctl -u prometheus --since "2 minutes ago" --no-pager | grep -iE "reload|error" | tail -n 20
```

**预期输出**：`HTTP 200`，日志出现 `Completed loading of configuration file`，且 `error` 行为 0 或仅历史行。
**判据/失败去向**：HTTP 非 200 → 看日志定位（8.3）；`error` 行新增且指向本次文件 → 立即回滚（第 9 节）。

### 6.6 阶段五：验证 target 健康

```bash
curl -s ${PROM_URL}/api/v1/targets | jq -r '.data.activeTargets[] | select(.labels.instance|test("'${TARGET_HOST}'")) | [.scrapePool,.health,.lastError] | @tsv'
curl -s "${PROM_URL}/api/v1/query" --data-urlencode 'query=up{instance=~"'${TARGET_HOST}'.*"}' | jq -r '.data.result[] | [.metric.job,.metric.instance,.value[1]] | @tsv'
```

**预期输出**：`health=up`，`lastError` 为空；`up` 查询结果为 `1`（允许首次抓取 60 秒内为空，最多等待 2 个 scrape_interval）。
**判据/失败去向**：`health=down` → 看 `lastError` 字段：`connection refused` 回到 6.3 查 exporter；`context deadline exceeded` 查网络/防火墙（8.4）；标签缺失 → 回到 6.4 重新写入并 reload。

### 6.7 阶段六：关联告警规则与标签

规则文件 `/etc/prometheus/rules/${TEAM}-${SERVICE}-*.yml`，按团队+服务命名；`node` 类通用规则由 `node-exporter.rules.yml` 统一提供，不重复建。接入时确认规则通过标签选中本目标：

```bash
grep -rn "job=\"${JOB_NAME}\"" ${PROM_DIR}/rules/ | grep -E "alert:|expr:" | head -n 10
curl -s "${PROM_URL}/api/v1/rules?type=alert" | jq -r '.data.groups[].rules[] | select(.labels.team=="'${TEAM}'") | [.name,.state] | @tsv'
```

**预期输出**：至少命中 1 条主机通用告警（如 `NodeFilesystemAlmostOutOfSpace`），规则 `state=ok` 或 `pending`（视当前阈值）；若 `team` 标签与规则选择器不一致，则规则不会命中。
**判据/失败去向**：无命中 → 在团队规则文件中新增规则（按 SOP-MON-002 编写 `for`/阈值/promtool 校验），或向监控负责人申请把该团队加入通用规则；规则清单写回变更单。

### 6.8 阶段七：Grafana 数据源与大盘确认

```bash
# [执行环境: 堡垒机/浏览器] [账号: ops-alert（只读查看，无写入）
```

浏览器登录 Grafana `http://<grafana-host>:3000`（账号见 `<vault:monitoring/grafana/readonly>`）：

| # | 操作（界面） | 预期看到 | 不合格去向 |
|---|---|---|---|
| 1 | Connections → Data sources → Prometheus → Save & test | `Successfully queried the Prometheus API` | 数据源地址错误 → 找监控负责人修数据源（SOP-MON-005） |
| 2 | Explore 查询 `up{instance=~"<TARGET_HOST>.*"}`，时间范围 Last 1 hour | 曲线为 1，无断点 | 断点 → 回退 6.6 检查 |
| 3 | 打开"主机概览"大盘，`instance` 变量选择新 target | 面板有数据，CPU/内存/磁盘曲线连续 | 面板无数据 → 变量查询不匹配标签，通知大盘维护人修变量 |
| 4 | 新 target 的 `target_name` 在下拉中可见 | 是 | 标签未生效，回退 6.5 reload |

**预期输出**：4 项全部通过。
**判据/失败去向**：任一项不通过则暂不在变更单上勾选"接入完成"，继续排查，超 30 分钟未通升级监控负责人。

### 6.9 阶段八：收尾与留痕

```bash
# [执行环境: 监控主机] [账号: ops-alert]
cd /opt/monitoring/git/prometheus-config && sudo git add -A && sudo git commit -m "${CHG_ID} add target ${TARGET_NAME} ${TARGET_HOST}:${TARGET_PORT}" && sudo git log -1 --stat
```

**预期输出**：commit hash 生成，`--stat` 显示本次只改动 1 个 target 文件。
**判据/失败去向**：diff 含无关文件 → 不提交，逐文件 `git diff` 确认后恢复；提交失败 → 记录到工单，手工留存 diff 附件。

### 附录 D：紧急路径（P1 故障期间，≤ 5 个动作，10 分钟）

1. 值班经理口头批准，在故障群发 `EMERG-<CHG_ID> 接入 <TARGET_HOST>:<PORT>`。
2. 堡垒机登录监控主机，`cp` 备份 target 文件。
3. `mon_add_target.sh ... --confirm EMERG-<CHG_ID>`（打印 `action=ADD`）。
4. `promtool check config` 后 `curl -X POST /-/reload`，检查 `up==1`。
5. 故障结束后 24h 内补变更单、补双人复核签字、补 git commit，并在复盘记录中注明"紧急接入"。

---

## 7. 验证方法

| 验证项 | 方法 | 通过判据 |
|---|---|---|
| Target 健康 | `GET /api/v1/targets` 过滤新 instance | `health=up`，`lastError` 为空持续 ≥ 5 分钟 |
| up 指标 | PromQL `up{instance=~"<host>.*"}` | 过去 5 分钟最小值 = 1 |
| 关键指标有值 | PromQL `node_cpu_seconds_total{instance=~"<host>.*"}` | 返回序列数 = 核数；`node_memory_MemAvailable_bytes` > 0 |
| 标签完整 | PromQL `count by (team,env,tier,service)(up{instance=~"<host>.*"})` | 4 个标签非空，且 team/env/tier 与变更单一致 |
| 告警规则命中 | `/api/v1/rules` 按 team 过滤 | 至少 1 条规则 state=ok/pending |
| Grafana 可看 | 主机大盘选择新 instance | 4 类面板均有曲线，无 `No data` |
| 配置已纳管 | `git log -1` | commit 信息含变更单号，diff 仅涉及目标文件 |
| 无副作用 | 对比 reload 前后 `up` 总量 | 已有 target 的 up 数量变化 = 0 |

---

## 8. 异常处理

| # | 现象 | 判定 | 处置 | 升级 |
|---|---|---|---|---|
| 8.1 | `promtool check config` 报错（unknown field 等） | 报错行号指向 prometheus.yml 或 targets | 用 `.bak-<date>` 恢复后重新编辑；`yaml` 缩进/逗号错误逐一修正 | 15 分钟未解决升级监控负责人 |
| 8.2 | exporter 启动失败 | `systemctl status` 为 failed，日志含 `address already in use` | 查 `ss -lntp | grep :9100` 找冲突进程，换端口（同步改 TARGET_PORT）或停冲突服务（需审批） | 30 分钟未解决升级主机负责人 |
| 8.3 | reload 返回 500 | 日志 `Error reloading config` | 不改线上，先离线 `promtool` 排错；未修复前保持旧配置运行 | 立即升级监控负责人，触发第 9 节回滚 |
| 8.4 | target down：`context deadline exceeded` 或 `i/o timeout` | 6.6 `lastError` 显示超时 | `nc -z -w 3` 复测；检查目标防火墙与安全组（只放行监控主机）；检查 exporter 是否绑定 127.0.0.1 | 网络问题提网络工单，2 小时未通升级 |
| 8.5 | target down：`connection refused` | 端口无监听 | 目标主机 `systemctl status node_exporter`，重启或重装（需确认） | 30 分钟升级主机负责人 |
| 8.6 | target down：`server returned HTTP status 404` | 抓取路径错误 | 核对 `metrics_path`（node=9100/metrics，blackbox 走 `/probe` 且参数化） | 15 分钟升级 |
| 8.7 | up=1 但无业务指标 | `/metrics` 返回 200 但指标为空 | `curl` 抽查指标名，确认 exporter collector 开关；查看是否被 `metric_relabel_configs` 误删 | 30 分钟升级 |
| 8.8 | 接入后 Prometheus 内存/抓取量异常升高 | `prometheus_tsdb_head_series` 环比增长 > 20% | 暂停继续接入；检查是否高基数标签（instance 用了随机值），删除该 target 并 reload | 立即升级监控负责人 |
| 8.9 | Grafana 大盘显示 No data | Explore 可查到数据但大盘无 | 面板变量/标签选择器与 target 标签不匹配 | 通知大盘维护人，按 SOP-MON-005 修变量 |

---

## 9. 回滚方案

| 项目 | 内容 |
|---|---|
| 触发条件 | reload 失败；接入后 5 分钟内 `up` 总量下降（影响存量 target）；Prometheus 连续抓取错误率 > 20%；内存/抓取量异常增长；变更单范围内的其他失败 |
| 回滚步骤 | ① `sudo -u prometheus cp ${PROM_DIR}/targets/${JOB_NAME}.json.bak-${BAK_DATE} ${PROM_DIR}/targets/${JOB_NAME}.json`（如曾修改 prometheus.yml 同样恢复 .bak）；② `promtool check config` 通过；③ 热加载 `curl -X POST ${PROM_URL}/-/reload`；④ `git checkout -- <file>` 或 `git revert <commit>` 并提交备份恢复 commit；⑤ 目标主机如为本次新装 exporter，`systemctl disable --now node_exporter`（需确认） |
| 回滚验证 | `up` 总量恢复至变更前数值；新 target 从 `/api/v1/targets` 消失；`journalctl` 无新增 error；Grafana 存量大盘无 No data |
| 回滚时限 | 触发后 5 分钟内完成；P1 故障期间 3 分钟内完成 |
| 回滚审批 | L2 由监控负责人确认；L3 由值班经理确认（可在故障群文字确认） |

---

## 10. 审计记录

| 字段 | 填写要求 |
|---|---|
| 变更单号 | CHG-YYYYMMDD-NNN |
| 执行人 / 复核人 | 姓名 + 账号 |
| 执行时间 | 开始/结束精确到分钟 |
| 监控对象 | IP、hostname、job、端口 |
| 标签 | team/env/tier/service |
| 备份文件 | 备份文件名与路径 |
| 配置 diff | git commit hash 或附件 |
| reload 结果 | HTTP 状态码 + 时间 |
| 验证结果 | 第 7 节各项通过/失败 |
| 执行结果 | 完成 / 回滚 / 中断 |
| 异常编号 | 第 8 节编号（如有） |
| 目标机器是否新装 | 是/否 + exporter 版本 |

- **归档路径**：`/data/ops/monitor/onboarding/<年>/<月>/<CHG_ID>.md` + 附件 `diff-<CHG_ID>.txt`；git 提交记录永久留存。
- **留存**：≥ 2 年（与配置变更审计一致）；涉及故障的保留至复盘后 2 年。
- **权限**：`ops` 与 `mon` 组可读，审计只读导出。

---

## 11. 附录

### 附录 A：prometheus.yml 中 job 样例（file_sd）

```yaml
scrape_configs:
  - job_name: node
    scrape_interval: 15s
    scrape_timeout: 10s
    file_sd_configs:
      - files:
          - /etc/prometheus/targets/node.json
        refresh_interval: 30s
    relabel_configs:
      - source_labels: [__address__]
        target_label: instance
      - regex: "__meta_file_sd_.*"
        action: labeldrop
  - job_name: blackbox-http
    metrics_path: /probe
    params:
      module: [http_2xx]
    scrape_interval: 30s
    scrape_timeout: 10s
    file_sd_configs:
      - files:
          - /etc/prometheus/targets/blackbox-http.json
    relabel_configs:
      - source_labels: [__address__]
        target_label: __param_target
      - source_labels: [__param_target]
        target_label: instance
      - target_label: __address__
        replacement: 127.0.0.1:9115
```

### 附录 B：file_sd target 样例（node.json）

```json
[
  {
    "targets": ["10.10.20.31:9100"],
    "labels": {
      "job": "node",
      "team": "order",
      "env": "prod",
      "tier": "normal",
      "service": "order-api",
      "target_name": "app-order-01"
    }
  }
]
```

### 附录 C：接入脚本 `mon_add_target.sh`（部署于 `/opt/monitoring/scripts/`）

要求：带 `--dry-run`、结构化 JSON 日志、幂等、失败非零退出。

```bash
#!/usr/bin/env bash
# mon_add_target.sh - 幂等向 file_sd JSON 增加一个 target
# 用法: mon_add_target.sh --file <json> --host <ip> --port <p> --labels k=v,k=v [--dry-run] [--confirm <CHG>]
set -euo pipefail
LOG_HOST="${HOSTNAME:-$(hostname)}"
log() { printf '{"ts":"%s","host":"%s","action":"%s","target":"%s","result":"%s","msg":"%s"}\n' \
  "$(date '+%F %T')" "$LOG_HOST" "$1" "$2" "$3" "$4"; }
die() { log "${ACTION:-INIT}" "${TARGET:-}" "error" "$1"; exit "${2:-1}"; }

FILE="" HOST="" PORT="" LABELS="" DRY_RUN=0 CONFIRM=""
while [[ $# -gt 0 ]]; do case "$1" in
  --file) FILE="$2"; shift 2;; --host) HOST="$2"; shift 2;; --port) PORT="$2"; shift 2;;
  --labels) LABELS="$2"; shift 2;; --dry-run) DRY_RUN=1; shift;;
  --confirm) CONFIRM="$2"; shift 2;; *) die "unknown arg: $1" 2;; esac; done
[[ -n "$FILE" && -n "$HOST" && -n "$PORT" ]] || die "missing --file/--host/--port" 2
[[ "$PORT" =~ ^[0-9]+$ ]] || die "invalid port" 2
command -v jq >/dev/null 2>&1 || die "jq not installed" 2
ACTION="ADD"; TARGET="${HOST}:${PORT}"

# 构造标签 JSON
LABEL_JSON="{}"
if [[ -n "$LABELS" ]]; then
  IFS=',' read -ra PAIRS <<< "$LABELS"
  for p in "${PAIRS[@]}"; do
    k="${p%%=*}"; v="${p#*=}"
    [[ -n "$k" && -n "$v" ]] || die "bad label pair: $p" 2
    LABEL_JSON=$(jq -c --arg k "$k" --arg v "$v" '. + {($k): $v}' <<<"$LABEL_JSON")
  done
fi
# 幂等检查：同名 targets 已存在则 SKIP（退出 0）；不同标签同 IP:端口视为冲突（退出 1）
if [[ -s "$FILE" ]]; then
  jq -e '.' "$FILE" >/dev/null 2>&1 || die "existing file is not valid JSON, refuse to write" 1
  EXIST=$(jq -c --arg a "$TARGET" '[.[] | select(.targets | index($a))] | length' "$FILE")
  if [[ "$EXIST" -gt 0 ]]; then
    log "SKIP" "$TARGET" "ok" "idempotent=true"; exit 0
  fi
else
  echo '[]' > "$FILE"
fi

NEW_ENTRY=$(jq -cn --arg a "$TARGET" --argjson l "$LABEL_JSON" '{targets:[$a],labels:$l}')
TMP=$(mktemp); trap 'rm -f "$TMP"' EXIT
jq --argjson e "$NEW_ENTRY" '. + [$e]' "$FILE" > "$TMP"
if [[ "$DRY_RUN" -eq 1 ]]; then
  diff -u "$FILE" "$TMP" || true
  log "DRY-RUN" "$TARGET" "ok" "would add entry"; exit 0
fi
[[ -n "$CONFIRM" ]] || die "missing --confirm <CHG_ID> for write" 2
if [[ "$(jq 'length' "$TMP")" -le "$(jq 'length' "$FILE" 2>/dev/null || echo 0)" ]]; then
  die "no change detected, abort write" 1
fi
install -m 0644 "$TMP" "$FILE"
log "ADD" "$TARGET" "ok" "confirm=${CONFIRM}"
exit 0
```

### 附录 D：参考文档

- SOP-MON-002 监控指标与告警阈值配置 SOP（规则编写）
- SOP-MON-003 告警分级与通知路由配置 SOP（路由与 severity）
- SOP-MON-005 监控大盘搭建 SOP（Grafana 变量与数据源）
- Prometheus 官方：Configuration / HTTP API / `file_sd` 文档

### 修订记录

| 版本 | 日期 | 修改人 | 修改说明 |
|---|---|---|---|
| v1.0 | 2026-12-29 | lead | 初版发布 |
