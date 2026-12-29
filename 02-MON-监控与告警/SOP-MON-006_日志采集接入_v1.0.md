# SOP-MON-006 日志采集接入 SOP

| 字段 | 内容 |
|---|---|
| SOP 编号 | SOP-MON-006 |
| 文档名称 | 日志采集接入 SOP |
| 版本 | v1.0 |
| SOP 类型 | 技术操作型 |
| 生效日期 | 2026-12-29 |
| 编写人 | 运维团队 / lead |
| 评审人 | 监控平台负责人（待签） |
| 适用对象 | 运维工程师、SRE、配合接入的应用开发工程师 |
| 密级 | 内部保密 |
| 复审周期 | 6 个月 |
| 标准执行时长 | 60 分钟（单应用主机，含验证） |
| 紧急路径时长 | 20 分钟（仅重启采集进程或回滚配置） |

---

## 1. 目的与适用范围

**目的**：将应用主机上的日志（应用日志、访问日志、系统日志）以统一标签规范采集到日志平台，保证日志可检索、可关联、可追溯，且不泄露敏感信息。

**适用范围**：Linux 应用主机（物理机/虚拟机/容器宿主机）上部署 **Promtail → Loki**（默认方案）或 **Filebeat → Elasticsearch**（备选方案）的采集接入；Grafana 数据源配置；采集配置变更与回滚。
**不适用范围**：监控主机自身的 Loki/ES 集群部署与扩容（见 SOP-MON-009）；日志告警规则配置（见 SOP-MON-010）；指标类监控接入（见 SOP-MON-001）。

**统一技术基线**：Prometheus + Alertmanager + Grafana + Promtail/Loki（备选 Filebeat/ELK）+ SkyWalking/Jaeger + blackbox_exporter；执行环境统一为「堡垒机 / 监控主机」，主机系统为 Linux。

---

## 2. 术语

| 术语 | 说明 |
|---|---|
| Promtail | Loki 的日志采集代理，部署在应用主机上，负责 tail 文件、打标签、推送 |
| Loki | 日志存储与查询引擎，按标签索引，日志正文不建索引 |
| 采集任务（job） | 一组采集规则，对应一个 `scrape_configs` 条目 |
| labels | 日志标签，用于索引查询，如 `app`、`env`、`host`、`level` |
| 多行合并（multiline） | 将 Java 堆栈等跨行日志合并为一条，避免堆栈被拆散 |
| 脱敏 | 采集前或查询展示前屏蔽密码、Token、手机号、身份证号等敏感字段 |
| 高基数标签 | 取值无限增长的标签（如 request_id、用户 ID），禁止作为 label |

---

## 3. 角色与职责（RACI）

| 活动 | 应用开发 | 运维工程师（执行） | 监控平台负责人 | 安全工程师 |
|---|---|---|---|---|
| 提供日志路径、格式、脱敏需求 | **R** | C | I | C |
| 接入方案确认与变量表填写 | C | **R** | **A** | C |
| 主机部署 Promtail/Filebeat | I | **R/A** | C | I |
| 配置变更与备份 | I | **R** | A | I |
| 脱敏规则审核 | C | R | C | **A** |
| 验证与审计归档 | C | **R** | I | I |

R=执行，A=最终负责，C=被咨询，I=被通知。

---

## 4. 前置条件与操作前检查（逐项勾选，全部通过方可进入第 6 节）

| # | 检查项 | 判定标准 | 不合格去向 |
|---|---|---|---|
| 1 | 变更单 | 已建单并审批（等级见第 5 节），单号记入变量 `<变更单号>` | 无单号不得执行，退回补单 |
| 2 | 应用日志路径与格式 | 开发已书面确认路径、轮转方式、时间格式、多行首行正则 | 缺项退回开发，禁止猜测 |
| 3 | 主机资源 | `df -P /data` 使用率 < 80%；`free -m` 可用内存 > 512 MB；CPU 15 分钟负载 < 核数×0.8 | 不达标先扩容或改采集频率 |
| 4 | 网络连通 | 应用主机到 `<Loki地址>:3100` TCP 连通，`curl` 返回 200/204 | 按第 5 节申请最小化防火墙放通 |
| 5 | 采集账号 | 存在专用账号 `promtail`（无登录 shell、仅可读日志目录） | 按第 6 节阶段一创建，禁止 root 运行 |
| 6 | Loki 就绪 | 监控主机 `curl -s http://<Loki地址>:3100/ready` 返回 `ready` | 未就绪转 SOP-MON-009，暂停接入 |
| 7 | 磁盘保护 | 已设置 Loki retention（默认 30 天）且监控主机 `/data/loki` 使用率 < 70% | 不达标先清理或扩容 |
| 8 | 脱敏清单 | 开发已列出日志中可能出现的敏感字段（密码/Token/手机号/身份证/银行卡） | 缺项退回开发，禁止接入 |
| 9 | 备份 | 已备份现有 `/etc/promtail/config.yml` 及 systemd unit | 备份失败不得变更 |
| 10 | 堡垒机 | 所有操作经堡垒机，操作录屏开启 | 否则不得操作 |

---

## 5. 风险分级、安全检查与审批

**风险等级**：本 SOP 默认 **L2（中）**——不影响业务的配置修改、单节点进程安装/重启。审批：**值班负责人**；通知应用负责人。若为批量接入（≥ 10 台主机）或涉及核心交易系统主机，升为 **L3（高）**：变更窗口 + 变更委员会/经理审批 + 双人复核 + 回滚预案。

**冻结期**：大促、节假日、重要活动前 3 天冻结，L3 变更禁止执行；L2 单机接入需值班经理书面同意。

**安全检查项**：

| 类别 | 检查内容 | 要求 |
|---|---|---|
| 数据 | 日志中不得含明文密码/Token/私钥/完整证件号；脱敏规则覆盖开发清单 100% | 脱敏规则须经安全工程师会签（第 3 节） |
| 权限 | 采集进程以 `promtail` 账号运行；日志目录权限 `640`/`750`；`promtail` 仅只读 | 禁止 root 运行；禁止采集 `/etc/shadow`、`~/.ssh` 等路径 |
| 网络 | 仅放通应用主机 → Loki 的 `3100/tcp`（或 ES `9200/tcp`），源 IP 限定到主机级 | 默认 30 天到期回收，到期前复核续期 |
| 生产安全 | 先只读检查（`ls`/`tail`/`curl`）再写入；改配置前备份；重启前确认无其它变更在途 | 每步三段式执行 |

**双人复核签字点**：阶段一（账号与目录权限）完成后、阶段三（配置写入）完成后，复核人在变更单签字。

**二次确认**：所有带 ⚠️ 标记的命令执行前，执行人须手工输入 `CONFIRM-<变更单号>`，复核人确认后才可回车。

---

## 6. 执行步骤

### 6.1 变量表（执行前填写完整，不得留空）

| 变量名 | 含义 | 示例值 |
|---|---|---|
| `<变更单号>` | 变更工单号 | CHG-2026-1229-017 |
| `<应用主机>` | 目标应用主机名/IP | app-order-01 |
| `<应用名>` | 应用标签 `app` | order-service |
| `<环境>` | 环境标签 `env` | prod |
| `<日志目录>` | 日志根目录 | /data/logs/order-service |
| `<日志文件>` | 采集文件名模式 | *.log |
| `<Loki地址>` | Loki 网关/入口 | loki.ops.internal:3100 |
| `<Grafana地址>` | Grafana 入口 | grafana.ops.internal:3000 |
| `<保留天数>` | Loki 保留天数 | 30 |
| `<业务负责人>` | 应用负责人（通知对象） | 张三（订单组） |

### 6.2 阶段一：只读检查与账号准备（应用主机）

**[执行环境: 堡垒机 → 应用主机] [账号: opsdeploy（sudo 提权，留记录）]**

```bash
# 1) 只读确认主机基础信息与资源（L1，无需确认）
hostname && date '+%F %T %Z' && cat /etc/os-release | grep PRETTY_NAME
df -P /data | awk '{print $5,$6}'
free -m | awk '/Mem:/{print "MemAvailable_MB="$7}'
uptime

# 2) 只读确认日志目录与文件
sudo ls -ld <日志目录>
sudo ls -l <日志目录>/<日志文件> | tail -n 5
sudo file <日志目录>/$(sudo ls <日志目录>/<日志文件> | head -n1)
```

**预期输出**：主机名正确；`/data` 使用率 < 80%；`MemAvailable_MB` > 512；`ls` 可见日志文件且属主为应用账号；`file` 显示 UTF-8 text。
**判据/失败去向**：任一不满足 → 停止，按第 4 节对应项处置（#3 资源不足时扩容；文件不存在时联系开发确认路径）。

```bash
# 3) 创建专用采集账号与只读权限（幂等）
if ! id promtail >/dev/null 2>&1; then
  sudo useradd --system --no-create-home --shell /usr/sbin/nologin promtail
fi
sudo setfacl -m u:promtail:rX <日志目录>
sudo -u promtail test -r "<日志目录>/$(sudo ls <日志目录>/<日志文件> | head -n1)" \
  && echo "ACL_OK" || echo "ACL_FAIL"
```

**预期输出**：末行 `ACL_OK`。
**判据/失败去向**：`ACL_FAIL` → 检查 `getfacl <日志目录>`，确认目录父级均有 `x` 权限；仍失败则用 `sudo chmod o+x <日志目录>`（仅到目录级，不改文件权限），5 分钟内未解决升级监控平台负责人。
**签字点**：复核人确认账号为 nologin、ACL 只读后签字。

### 6.3 阶段二：安装 Promtail 并备份现有配置

**[执行环境: 堡垒机 → 应用主机] [账号: opsdeploy（sudo 提权）]**

```bash
# 1) 只读检查是否已安装
command -v promtail && promtail --version || echo "NOT_INSTALLED"

# 2) 备份现有配置（如已存在），备份文件命名带日期
sudo test -f /etc/promtail/config.yml && \
  sudo cp -a /etc/promtail/config.yml /etc/promtail/config.yml.bak-$(date +%F) || echo "NO_EXISTING_CONFIG"
sudo test -f /etc/systemd/system/promtail.service && \
  sudo cp -a /etc/systemd/system/promtail.service /etc/systemd/system/promtail.service.bak-$(date +%F) || true
ls -l /etc/promtail/ 2>/dev/null
```

**预期输出**：`bak-YYYY-MM-DD` 备份文件存在（或 `NO_EXISTING_CONFIG`）。
**判据/失败去向**：备份文件不存在且原配置存在 → 停止，重新备份；磁盘满 → 清理后重做。

```bash
# 3) 安装 Promtail 指定版本（<版本> 由变量表或发布记录指定，禁止 latest）
PROMLOKI_VER="<promtail版本>"   # 例：3.3.0，须与 Loki 主版本一致
cd /tmp && curl -fSLO "https://github.com/grafana/loki/releases/download/v${PROMLOKI_VER}/promtail-linux-amd64.zip"
sha256sum promtail-linux-amd64.zip   # 与发布页 checksum 比对
unzip -o promtail-linux-amd64.zip -d /tmp/promtail-${PROMLOKI_VER}
sudo install -m 0755 /tmp/promtail-${PROMLOKI_VER}/promtail-linux-amd64 /usr/local/bin/promtail
/usr/local/bin/promtail --version
```

**预期输出**：sha256 与官方发布一致；`promtail --version` 输出目标版本号。
**判据/失败去向**：校验不一致 → 删除文件重新下载，两次不一致则暂停并升级；版本不匹配 → 调整 `<promtail版本>` 重装。

### 6.4 阶段三：写入采集配置与 systemd 服务（⚠️ 危险：改配置 + 重启服务）

配置以模板生成，写入前先校验。**⚠️ 危险**：写入 `/etc/promtail/config.yml` 将覆盖现有配置并重启采集进程。执行前请手工输入 `CONFIRM-<变更单号>` 并由复核人确认。

**[执行环境: 堡垒机 → 应用主机] [账号: opsdeploy（sudo 提权）]**

```bash
# 1) 生成配置到临时文件（不覆盖正式配置）
sudo tee /tmp/promtail-config.new.yml >/dev/null <<'EOF'
server: {http_listen_port: 9080, grpc_listen_port: 0}
positions: {filename: /var/lib/promtail/positions.yaml}
clients:
  - url: http://<Loki地址>/loki/api/v1/push
    batchwait: 1s
    batchsize: 1048576
scrape_configs:
  - job_name: <应用名>-app
    pipeline_stages:
      - multiline:
          firstline: '^\d{4}-\d{2}-\d{2} \d{2}:\d{2}:\d{2}'   # 多行首行：时间戳开头
          max_wait_time: 3s
          max_lines: 500
      - regex:
          expression: '^(?P<ts>\d{4}-\d{2}-\d{2} \d{2}:\d{2}:\d{2})\s+(?P<level>[A-Z]+)\s+.*$'
      - labels: [level]
      - replace:                                  # 脱敏：手机号
          expression: '1[3-9]\d{9}'
          replace: '<PHONE>'
      - replace:                                  # 脱敏：password/token
          expression: '(?i)(password|token|secret)[=:]\s*\S+'
          replace: '${1}=<REDACTED>'
    static_configs:
      - targets: [localhost]
        labels:
          job: <应用名>
          app: <应用名>
          env: <环境>
          host: <应用主机>
          __path__: <日志目录>/<日志文件>
EOF

# 2) 离线校验配置（不生效）
docker run --rm -v /tmp/promtail-config.new.yml:/cfg.yml grafana/promtail:<promtail版本> \
  -config.file=/cfg.yml -dry-run 2>&1 | tail -n 20
```

**预期输出**：校验命令无 `error`/`failed to` 关键字，退出码 0。
**判据/失败去向**：校验失败 → 不覆盖正式配置，按报错行修正缩进/YAML 后重试；3 次不通过升级监控平台负责人。

```bash
# ⚠️ 危险：覆盖正式配置并启动/重启服务（需 CONFIRM-<变更单号>）
read -r -p "输入 CONFIRM-<变更单号> 确认写入并重启: " CFM
[ "$CFM" = "CONFIRM-<变更单号>" ] || { echo "ABORTED"; exit 1; }
sudo install -o root -g root -m 0640 /tmp/promtail-config.new.yml /etc/promtail/config.yml
sudo mkdir -p /var/lib/promtail && sudo chown promtail:promtail /var/lib/promtail
sudo tee /etc/systemd/system/promtail.service >/dev/null <<'EOF'
[Unit]
Description=Promtail log agent
After=network-online.target
[Service]
User=promtail
Group=promtail
ExecStart=/usr/local/bin/promtail -config.file=/etc/promtail/config.yml
Restart=on-failure
RestartSec=5
LimitNOFILE=65536
[Install]
WantedBy=multi-user.target
EOF
sudo systemctl daemon-reload
sudo systemctl enable --now promtail
sleep 5 && sudo systemctl is-active promtail
```

**预期输出**：`active`。
**判据/失败去向**：`failed`/`activating` → 立即执行 `journalctl -u promtail -n 50 --no-pager` 查看原因；配置类错误按第 9 节回滚；15 分钟内未恢复升级。
**签字点**：复核人确认 `is-active=active` 且近 50 行 journal 无 `level=error` 后签字。

### 6.5 阶段四：验证日志入库与 Grafana 数据源

**[执行环境: 堡垒机 / 监控主机] [账号: opsro（只读）]**

```bash
# 1) 校验 Loki 已收到该主机日志（最近 5 分钟）
END=$(date +%s%N); START=$((END-300000000000))
curl -sG "http://<Loki地址>/loki/api/v1/query_range" \
  --data-urlencode 'query={app="<应用名>",host="<应用主机>"}' \
  --data-urlencode "start=$START" --data-urlencode "end=$END" \
  --data-urlencode 'limit=5' | jq '.data.result | length'
```

**预期输出**：数值 ≥ 1（5 分钟内至少有 1 条日志流）。
**判据/失败去向**：返回 0 → 检查应用主机 `journalctl -u promtail` 是否有 push 失败；`401/403` → 检查 Loki 鉴权或代理白名单；10 分钟仍为 0 走第 8 节 8.1。

```bash
# 2) 验证多行合并与脱敏生效
curl -sG "http://<Loki地址>/loki/api/v1/query_range" \
  --data-urlencode 'query={app="<应用名>"} |~ "(?i)password|token"' \
  --data-urlencode "start=$START" --data-urlencode "end=$END" --data-urlencode 'limit=20' \
  | jq -r '.data.result[].values[][1]' | grep -cE '1[3-9][0-9]{9}' || true
```

**预期输出**：`0`（无未脱敏手机号）。
**判据/失败去向**：> 0 → 立即停止接入，补充脱敏规则并重放验证（见第 8 节 8.3），安全工程师复核。

```bash
# 3) Grafana 数据源配置（界面操作，一次性）
# 登录 <Grafana地址> → Configuration → Data sources → Add data source → Loki
#   URL: http://<Loki地址>:3100
#   Access: Server (default)    Max lines: 1000
#   点击 "Save & test" → 预期显示 "Data source connected and labels found."
```

**预期输出**：界面提示 `Data source connected and labels found.`
**判据/失败去向**：失败 → 核对 Grafana 到 Loki 的网络连通与同网段 DNS；无 labels → 回到 6.5 第 1 步。

### 6.6 阶段五（备选方案）：Filebeat → Elasticsearch

当组织已有 ELK 而暂未部署 Loki 时采用；命令与判断点与 6.3–6.5 同构。

**[执行环境: 堡垒机 → 应用主机] [账号: opsdeploy（sudo 提权）]**

```bash
sudo rpm -Uvh --replacepkgs filebeat-<filebeat版本>-x86_64.rpm   # Debian: sudo dpkg -i
sudo cp -a /etc/filebeat/filebeat.yml /etc/filebeat/filebeat.yml.bak-$(date +%F)
sudo tee /etc/filebeat/filebeat.yml >/dev/null <<'EOF'
filebeat.inputs:
  - type: filestream
    id: <应用名>-app
    paths: ["<日志目录>/<日志文件>"]
    multiline.type: pattern
    multiline.pattern: '^\d{4}-\d{2}-\d{2} \d{2}:\d{2}:\d{2}'
    multiline.negate: true
    multiline.match: after
    fields: {app: <应用名>, env: <环境>}
processors: [{add_host_metadata: {}}]
output.elasticsearch:
  hosts: ["<ES地址>:9200"]
  username: "${ES_USER}"          # 来自 /etc/filebeat/secrets.env（权限 600）
  password: "${ES_PASS}"
  index: "logs-<应用名>-<环境>-%{+yyyy.MM.dd}"
setup.ilm.enabled: true
EOF
sudo filebeat test config -c /etc/filebeat/filebeat.yml && sudo filebeat test output -c /etc/filebeat/filebeat.yml
```

**预期输出**：`Config OK` 与 `talk to server... OK`。
**判据/失败去向**：`Config OK` 缺失 → 修正 YAML；`talk to server` 失败 → 查网络与账号，按第 8 节 8.5 处理。

```bash
# ⚠️ 危险：启动/重启 Filebeat（需 CONFIRM-<变更单号>）
read -r -p "输入 CONFIRM-<变更单号>: " CFM; [ "$CFM" = "CONFIRM-<变更单号>" ] || exit 1
sudo systemctl enable --now filebeat && sleep 5 && sudo systemctl is-active filebeat
curl -s "http://<ES地址>:9200/logs-<应用名>-<环境>-$(date +%F)/_count" | jq '.count'
```

**预期输出**：`active` 且 `.count` > 0。
**判据/失败去向**：`count`=0 → 查 `filebeat test output`、索引模板或 ILM 策略；仍为 0 按第 9 节回滚。

> 归档：将 6.2–6.6 的命令输出保存到 `<审计目录>`，填写第 10 节记录表并向 `<业务负责人>` 发送上线通知（含查询示例）。

---

## 7. 验证方法

| 验证项 | 方法 | 通过判据 |
|---|---|---|
| 采集进程 | `systemctl is-active promtail` | `active`，连续 5 分钟无重启 |
| 日志入库 | 6.5 第 1 步查询 | 近 5 分钟日志流 ≥ 1；近 1 小时条数 ≥ 100 |
| 多行合并 | Grafana Explore 查询 `{app="<应用名>"} |~ "Exception"` | 堆栈为单条而非分散 |
| 标签规范 | Explore 查看 labels | 仅含 app/env/host/job/level，无高基数标签 |
| 脱敏 | 6.5 第 2 步 | 未脱敏手机号/密码命中数 = 0 |
| 资源消耗 | `pidstat -p $(pgrep promtail) 1 5` | CPU < 5%，RSS < 200 MB |
| 数据源 | Grafana Save & test | 提示 connected |
| 审计完整 | 第 10 节字段 | 无空字段 |

---

## 8. 异常处理

| # | 现象 | 判定 | 处置 | 升级 |
|---|---|---|---|---|
| 8.1 | Loki 查询 0 条 | 6.5 第 1 步返回 0 且 promtail active | 查 `journalctl -u promtail -n 50`，确认 `__path__` 与实际文件匹配、positions 未卡住（可删 `/var/lib/promtail/positions.yaml` 重启） | 15 分钟未解 → 监控平台负责人 |
| 8.2 | promtail 反复重启 | `systemctl status` 显示 `start-limit-hit` | 查配置校验错误；回滚到 `.bak-日期`；按第 9 节 | 30 分钟未解 → 经理 |
| 8.3 | 脱敏失效（命中敏感数据） | 6.5 第 2 步 > 0 | 立即停止采集（`systemctl stop promtail`）；补充 `replace` 规则并重放验证；已入库敏感日志按 Loki retention 与安全流程清除 | 立即升级安全工程师 |
| 8.4 | 磁盘 / 日志增长异常 | Loki 主机 `/data/loki` > 85% | 缩短 retention 至 14 天；排查是否误采高基数路径；清 `positions.yaml` 无效时查批量重采 | 监控平台负责人 |
| 8.5 | Filebeat 输出报错 | `test output` 401/403/连接超时 | 核对 `secrets.env` 权限（600）与 ES 账号权限；核对网络放通 | 15 分钟未解 → 平台负责人 |
| 8.6 | 网络防火墙拦截 | `curl <Loki地址>:3100/ready` 超时 | 按第 5 节申请源主机级放通，注明到期时间 | 网络负责人 |
| 8.7 | 采集账号无读权限 | `ACL_FAIL` | 检查 ACL 父目录执行位；临时 `chmod o+x` 仅到目录 | 10 分钟未解 → 应用负责人 |
| 8.8 | Loki 不可用 | `/ready` 非 ready | 暂停本机接入，转 SOP-MON-009 高可用故障处理 | 值班经理 |

---

## 9. 回滚方案

| 项目 | 内容 |
|---|---|
| 触发条件 | promtail 导致主机 CPU > 20% 持续 5 分钟；日志入库延迟 > 5 分钟；脱敏失效；Loki 指标异常；L3 变更窗口内出现业务异常 |
| 回滚步骤 | ① `sudo systemctl stop promtail`（⚠️ 危险，需 `CONFIRM-<变更单号>`）；② `sudo cp -a /etc/promtail/config.yml.bak-$(date +%F) /etc/promtail/config.yml` 恢复备份；③ `sudo systemctl daemon-reload && sudo systemctl restart promtail`；④ 验证 `is-active` 与第 7 节 1–3 项；⑤ 通知业务负责人 |
| 回滚验证 | `systemctl is-active promtail` 为 `active` 或已停止且 Loki 不再新增流；主机 CPU/内存回到变更前基线 ±5% |
| 回滚时限 | 发现后 10 分钟内；L3 窗口内 5 分钟内 |
| 回滚后动作 | 变更单记录回滚原因；保留 `.bak-日期` 文件 30 天；按 SOP-MON-010 复盘 |

---

## 10. 审计记录

| 字段 | 填写要求 |
|---|---|
| 变更单号 / 风险等级 | 第 5 节 |
| 操作人 / 复核人 | 真实姓名 + 堡垒机会话 ID |
| 操作时间（起/止） | 精确到分钟，含时区 |
| 目标主机 / 应用名 / 环境 | 变量表值 |
| 备份文件路径 | `/etc/promtail/config.yml.bak-<日期>` 等 |
| 执行结果 | 成功 / 失败 / 回滚（命中第 8/9 节编号） |
| 验证结果 | 第 7 节 8 项逐项通过/失败 |
| 安全复核 | 脱敏规则与安全工程师签字 |

- **归档路径**：`/data/ops/audit/mon/log-collect/<年>/<变更单号>/`（命令输出、备份清单、验证截图）
- **留存周期**：≥ 2 年；涉及安全事件的留存至事件闭环后 3 年
- **权限**：`ops` 组只读；审计可导出

---

## 11. 附录

### 附录 A：接入检查脚本 `log_pipeline_check.sh`

```bash
#!/usr/bin/env bash
# 用法: log_pipeline_check.sh --host <应用主机> --app <应用名> --env <环境> --loki <Loki地址> [--dry-run]
set -euo pipefail
DRY_RUN=0; HOST=""; APP=""; ENV=""; LOKI=""
while [[ $# -gt 0 ]]; do case "$1" in
  --dry-run) DRY_RUN=1; shift ;;
  --host) HOST="$2"; shift 2 ;; --app) APP="$2"; shift 2 ;;
  --env) ENV="$2"; shift 2 ;; --loki) LOKI="$2"; shift 2 ;;
  *) echo '{"level":"ERROR","msg":"unknown arg '$1'"}'; exit 2 ;;
esac; done
[[ -n "$HOST" && -n "$APP" && -n "$LOKI" ]] || { echo '{"level":"ERROR","msg":"missing args"}'; exit 2; }
log() { printf '{"time":"%s","host":"%s","action":"%s","result":"%s"}\n' "$(date -Is)" "$HOST" "$1" "$2"; }
run() { if [[ "$DRY_RUN" == "1" ]]; then log "$1" "DRY_RUN"; else eval "$1"; fi; }

log "promtail_active" "CHECK"
if [[ "$DRY_RUN" == "0" && -n "${SSH_TARGET:-}" ]]; then
  ssh -o BatchMode=yes -o ConnectTimeout=5 "$SSH_TARGET" 'systemctl is-active promtail' >/dev/null \
    || { log "promtail_active" "FAIL"; exit 1; }
fi
END=$(date +%s%N); START=$((END-300000000000))
CNT=$(curl -fsSG "http://${LOKI}/loki/api/v1/query_range" \
  --data-urlencode "query={app=\"${APP}\"}" --data-urlencode "start=$START" \
  --data-urlencode "end=$END" --data-urlencode "limit=1" | jq '.data.result|length')
if [[ "$CNT" -ge 1 ]]; then log "loki_ingest" "OK(streams=$CNT)"; else log "loki_ingest" "FAIL(streams=0)"; exit 1; fi
exit 0
```

脚本说明：`--dry-run` 仅打印将执行的检查；日志为单行 JSON（时间/主机/动作/结果）；可重复执行，幂等；任何检查失败退出码非 0。

### 附录 B：参考

- 上位规范：`00-SOP编制规范.md`
- 关联 SOP：SOP-MON-009（监控高可用）、SOP-MON-010（告警规则评审）、SOP-MON-007（APM 接入，trace_id 与日志关联）

---

## 修订记录

| 版本 | 日期 | 修改人 | 修改说明 |
|---|---|---|---|
| v1.0 | 2026-12-29 | lead | 初版发布 |
