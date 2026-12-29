# SOP-MON-007 APM 与链路追踪接入 SOP

| 字段 | 内容 |
|---|---|
| SOP 编号 | SOP-MON-007 |
| 文档名称 | APM 与链路追踪接入 SOP |
| 版本 | v1.0 |
| SOP 类型 | 技术操作型 |
| 生效日期 | 2026-12-29 |
| 编写人 | 运维团队 / lead |
| 评审人 | 监控平台负责人（待签） |
| 适用对象 | 运维工程师、SRE、配合接入的应用开发工程师 |
| 密级 | 内部保密 |
| 复审周期 | 6 个月 |
| 标准执行时长 | 90 分钟（单应用，含性能对比与验证） |
| 紧急路径时长 | 15 分钟（仅摘除 agent 并重启应用） |

---

## 1. 目的与适用范围

**目的**：为应用接入应用性能监控（APM）与分布式链路追踪，获得接口耗时、调用拓扑、慢调用、错误率和跨服务 trace 关联能力，同时保证探针性能开销可控、数据不泄露敏感参数。

**适用范围**：Java 应用（**SkyWalking Java Agent**，默认方案）与非 Java/多语言服务（**Jaeger SDK/OpenTelemetry 上报到 Jaeger Collector**，备选方案）的接入；包括启动参数、Sidecar/探针部署、采样率、URL 白名单、验证与回滚。
**不适用范围**：APM 服务端（OAP/Collector + 存储）自身的高可用部署（见 SOP-MON-009）；日志接入（见 SOP-MON-006）；业务代码级埋点开发（由开发按团队规范执行）。

**统一技术基线**：Prometheus + Alertmanager + Grafana + Promtail/Loki + SkyWalking/Jaeger + blackbox_exporter；执行环境「堡垒机 / 监控主机」，主机 Linux。

---

## 2. 术语

| 术语 | 说明 |
|---|---|
| Agent（探针） | 随应用进程启动的字节码插桩组件（SkyWalking Java Agent），无需改业务代码 |
| SDK | 语言级埋点库（Jaeger Client / OpenTelemetry SDK），需在代码或启动参数中引入 |
| Trace / Span | 一次完整请求链路 / 链路中的一个调用节点 |
| 采样率（sampling rate） | 被记录并上报的 trace 比例，生产默认 10%（全量仅在排障窗口临时开启） |
| URL 白名单 | 排除不采集/不参与追踪的路径（健康检查、静态资源、内部心跳） |
| 服务名（service name） | APM 中的服务标识，规范为 `<业务域>-<应用名>` |
| 开销基线 | 接入前后 P95 延迟、CPU、GC 次数的对比基线 |

---

## 3. 角色与职责（RACI）

| 活动 | 应用开发 | 运维工程师（执行） | 监控平台负责人 | 安全工程师 |
|---|---|---|---|---|
| 确认接入范围、服务名、白名单、敏感参数 | **R** | C | I | C |
| 变更单与变量表 | C | **R** | **A** | I |
| Agent/SDK 部署与启动参数变更 | C | **R/A** | C | I |
| 采样率与白名单配置 | C | R | **A** | C |
| 性能开销评估（压测/灰度） | **R** | C | C | I |
| 验证链路数据与回滚决策 | C | **R** | A | I |
| 审计归档 | I | **R** | I | I |

R=执行，A=最终负责，C=被咨询，I=被通知。

---

## 4. 前置条件与操作前检查（逐项勾选）

| # | 检查项 | 判定标准 | 不合格去向 |
|---|---|---|---|
| 1 | 变更单 | L2/L3 已审批，单号写入 `<变更单号>` | 无单号退回补单 |
| 2 | 服务名规范 | 开发确认 `<服务名>` = `<业务域>-<应用名>`，与注册中心/监控大盘一致 | 不一致先改服务名 |
| 3 | Agent 版本 | 与 SkyWalking OAP 服务端主版本兼容（相差 ≤ 1 个小版本） | 不兼容换版本，禁止 latest |
| 4 | OAP/Collector 连通 | 应用主机 `nc -zv <OAP地址> 11800`（gRPC）和 `12800`（HTTP）返回成功 | 按第 5 节申请放通 |
| 5 | 启动方式确认 | 已确认应用是 systemd / 容器 / Tomcat 哪种启动方式并记录原启动命令 | 未知启动方式禁止变更 |
| 6 | 备份 | 已备份原启动脚本/服务 unit/容器编排文件；备份路径写入变更单 | 备份失败不得变更 |
| 7 | 性能基线 | 已记录接入前 24h P95 延迟、CPU 使用率、GC 频率（Grafana 截图或导出） | 无基线不得评估开销 |
| 8 | 白名单清单 | 开发提供 `/health`、`/actuator/**`、静态资源等排除路径清单 | 缺项退回开发 |
| 9 | 磁盘水位 | OAP 存储节点 `/data` 使用率 < 70%；trace 保留期已设为 7 天（默认） | 先扩容/清理 |
| 10 | 采样率 | 生产默认 10%，排障临时全量需单独审批并注明截止时间 | 未确认不得全量 |

---

## 5. 风险分级、安全检查与审批

**风险等级**：单应用 agent 接入（不影响业务逻辑、需重启应用实例）为 **L2（中）**，审批：值班负责人，通知业务方，必须在业务低峰或逐实例滚动执行。涉及核心交易链路、全量实例同时重启、或采样率临时调 100% 为 **L3（高）**：变更窗口 + 变更委员会审批 + 双人复核 + 回滚预案 + 灰度验证。涉及 SDK 代码改动随应用发布走 SOP-CHG 发布流程。

**冻结期**：大促/节假日/重要活动前 3 天冻结；L2 逐实例滚动需值班经理确认当前无在途 P1。

**安全检查项**：

| 类别 | 检查内容 | 要求 |
|---|---|---|
| 数据 | Trace 中的 SQL 参数、HTTP 参数/Header（Authorization、Cookie）不得明文入库 | 开启脱敏开关：`agent.ignore_suffix` + OAP 侧 `sensitive_parameters` 配置；示例数据脱敏 |
| 权限 | Agent 目录权限 `750`，归属应用运行账号；OAP 上报 token 存 `<vault:secret/skywalking/auth-token>`，禁止写入命令行 | 禁止 root 运行应用；不在脚本中回显 token |
| 网络 | 仅放通应用到 OAP 的 11800/12800；OAP UI 仅运维网段可访问 | 默认 30 天到期回收 |
| 生产安全 | 启动参数变更前备份；先单实例灰度，观察 ≥ 15 分钟无异常再滚动剩余实例 | 每步三段式；性能开销超阈立即回滚 |
| 开销红线 | 接入后 P95 延迟增幅 ≤ 10%，CPU 增幅 ≤ 5 个百分点，GC 停顿增幅 ≤ 20% | 超过任一阈值即回滚（见第 9 节） |

**双人复核签字点**：阶段二（启动参数写入）后、阶段三（首实例重启并验证）后。

**二次确认**：所有 ⚠️ 命令前手工输入 `CONFIRM-<变更单号>`。

---

## 6. 执行步骤

### 6.1 变量表

| 变量名 | 含义 | 示例值 |
|---|---|---|
| `<变更单号>` | 变更工单号 | CHG-2026-1229-021 |
| `<应用主机>` | 应用主机名 | app-pay-01 |
| `<服务名>` | APM 服务名 | pay-core |
| `<环境>` | 环境 | prod |
| `<应用实例>` | 实例标识/编组 | pay-core-01 |
| `<OAP地址>` | SkyWalking OAP 入口 | oap.ops.internal |
| `<Agent版本>` | SkyWalking Java Agent 版本 | 9.3.0 |
| `<采样率>` | 采样率（千分比，SkyWalking `sample_n_per_3_secs` 语义：每 3 秒采样数） | 10 |
| `<Agent目录>` | Agent 安装目录 | /opt/skywalking-agent |
| `<Java进程>` | 应用进程标识 | pay-core.jar |
| `<白名单>` | 排除路径，逗号分隔 | /health,/actuator/**,*.css,*.js |
| `<业务负责人>` | 应用负责人 | 李四（支付组） |

### 6.2 阶段一：只读检查与基线记录

**[执行环境: 堡垒机 → 应用主机] [账号: opsdeploy（sudo 提权）]**

```bash
# 1) 确认应用运行方式与原启动命令（L1 只读）
ps -ef | grep -E '<Java进程>' | grep -v grep
systemctl cat <应用服务名> 2>/dev/null | head -n 40 || true
docker ps --format '{{.Names}} {{.Image}}' 2>/dev/null | head -n 20 || true
java -version 2>&1 | head -n 2

# 2) 确认 OAP 端口连通
for p in 11800 12800; do timeout 3 bash -c "</dev/tcp/<OAP地址>/$p" && echo "PORT_$p=OK" || echo "PORT_$p=FAIL"; done
```

**预期输出**：可见 Java 进程与原启动参数；`PORT_11800=OK`、`PORT_12800=OK`。
**判据/失败去向**：任一 `FAIL` → 按第 5 节申请防火墙放通，未放通前停止；进程不存在 → 联系应用负责人确认主机。

```bash
# 3) 记录接入前基线（Grafana/命令行均可，保存输出到审计目录）
top -b -n1 -p $(pgrep -f '<Java进程>' | head -n1) | tail -n 2
```

**预期输出**：输出一行 CPU/内存占用，记入变更单“接入前基线”栏。
**判据/失败去向**：无法取得 → 从 Grafana 面板导出近 24h P95/CPU/GC 截图，缺失则暂停。

### 6.3 阶段二：部署 Agent 并配置启动参数（⚠️ 危险：改配置 + 重启应用）

**[执行环境: 堡垒机 → 应用主机] [账号: opsdeploy（sudo 提权）]**

```bash
# 1) 安装 Agent（指定版本，校验 sha512）
AGENT_VER="<Agent版本>"
cd /tmp && curl -fSLO "https://archive.apache.org/dist/skywalking/java-agent/${AGENT_VER}/apache-skywalking-java-agent-${AGENT_VER}.tgz"
curl -fSLO "https://archive.apache.org/dist/skywalking/java-agent/${AGENT_VER}/apache-skywalking-java-agent-${AGENT_VER}.tgz.sha512"
sha512sum -c apache-skywalking-java-agent-${AGENT_VER}.tgz.sha512
sudo mkdir -p <Agent目录> && sudo tar -xzf apache-skywalking-java-agent-${AGENT_VER}.tgz -C <Agent目录> --strip-components=1
sudo chown -R <应用运行账号>:<应用运行账号> <Agent目录> && sudo chmod 750 <Agent目录>
```

**预期输出**：sha512 校验 `OK`；`<Agent目录>/skywalking-agent.jar` 存在。
**判据/失败去向**：校验失败 → 删除重下，连续两次失败暂停并升级；目录权限不符 → `chmod 750` 后复核。

```bash
# 2) 写入 agent 配置（备份原文件，脱敏与白名单）
sudo cp -a <Agent目录>/config/agent.config <Agent目录>/config/agent.config.bak-$(date +%F)
sudo tee <Agent目录>/config/agent.config >/dev/null <<'EOF'
agent.service_name=${SW_AGENT_NAME:<服务名>}
collector.backend_service=<OAP地址>:11800
agent.sample_n_per_3_secs=<采样率>
agent.ignore_suffix=<白名单>
agent.keep_tracing=false
plugin.toolkit.log.transmit_formatted=false
agent.authentication=${SW_AGENT_TOKEN}     # 由 systemd EnvironmentFile 注入，禁止明文
logging.level=INFO
logging.file_name=<Agent目录>/logs/skywalking-api.log
EOF

# 3) 生成 token 环境文件（权限 600，值从 vault 读取，不回显）
sudo install -m 600 /dev/null /etc/sysconfig/skywalking-agent.env
sudo tee /etc/sysconfig/skywalking-agent.env >/dev/null <<'EOF'
SW_AGENT_NAME=<服务名>
SW_AGENT_TOKEN=<vault:secret/skywalking/auth-token>
EOF
sudo chmod 600 /etc/sysconfig/skywalking-agent.env
```

**预期输出**：`agent.config` 写入成功，`agent.config.bak-<日期>` 存在；env 文件权限 `600`。
**判据/失败去向**：`ls -l /etc/sysconfig/skywalking-agent.env` 非 `-rw-------` → 立即 `chmod 600` 并复核；写入失败按第 8 节 8.2。

```bash
# ⚠️ 危险：修改应用启动参数并重启首个实例（需 CONFIRM-<变更单号>）
read -r -p "输入 CONFIRM-<变更单号> 确认修改 <应用服务名> 启动参数并重启: " CFM
[ "$CFM" = "CONFIRM-<变更单号>" ] || { echo ABORTED; exit 1; }
sudo cp -a /etc/systemd/system/<应用服务名>.service /etc/systemd/system/<应用服务名>.service.bak-$(date +%F)
sudo mkdir -p /etc/systemd/system/<应用服务名>.service.d
sudo tee /etc/systemd/system/<应用服务名>.service.d/10-skywalking.conf >/dev/null <<'EOF'
[Service]
EnvironmentFile=/etc/sysconfig/skywalking-agent.env
Environment="JAVA_TOOL_OPTIONS=-javaagent:<Agent目录>/skywalking-agent.jar"
EOF
sudo systemctl daemon-reload && sudo systemctl restart <应用服务名>
sleep 20 && sudo systemctl is-active <应用服务名>
```

**预期输出**：`active`；`ps -ef | grep <Java进程>` 可见 `-javaagent:<Agent目录>/skywalking-agent.jar`。
**判据/失败去向**：`failed` → `journalctl -u <应用服务名> -n 80 --no-pager` 查启动错误（常见为 jar 路径错/token 未注入），必要时按第 9 节回滚；15 分钟未恢复升级应用负责人与值班经理。

**容器方式（K8s/容器化应用）**：使用 initContainer 将 agent 拷贝到共享 emptyDir，主容器设置 `JAVA_TOOL_OPTIONS` 与 `SW_AGENT_COLLECTOR_BACKEND_SERVICES`；本 SOP 仅给出 systemd 示例，容器化部署按团队 K8s 变更单执行，配置项一致。

### 6.4 阶段三：验证链路数据出现

**[执行环境: 堡垒机 / 监控主机] [账号: opsro（只读）]**

```bash
# 1) 确认 OAP 已收到该服务的数据（查询 OAP GraphQL 或 UI）
curl -fsS -X POST "http://<OAP地址>:12800/graphql" -H 'Content-Type: application/json' \
  -d '{"query":"query{getAllServices(duration:{start:\"'"$(date -u +%FT%TZ -d '-10 minutes')"'\",end:\"'"$(date -u +%FT%TZ)"'\",step:MINUTE}){id name}}"}' \
  | jq -r '.data.getAllServices[] | select(.name=="<服务名>") | .name'
```

**预期输出**：输出 `<服务名>` 至少 1 行。
**判据/失败去向**：无输出 → 查 `<Agent目录>/logs/skywalking-api.log` 是否有 `Connect to ... failed` 或 `authentication` 失败；10 分钟仍无数据走第 8 节 8.1。

```bash
# 2) 生成一条测试流量并确认 trace 出现（从业务侧或 curl 触发一个只读接口）
curl -fsS -o /dev/null -w '%{http_code} %{time_total}\n' "http://<应用地址>/<只读接口>"
# 在 SkyWalking UI（<OAP UI 地址>:8080）→ 服务 <服务名> → Trace 查询最近 5 分钟
```

**预期输出**：curl 返回 200 且耗时正常；UI 最近 5 分钟 trace 数 ≥ 1，包含完整 span 链。
**判据/失败去向**：trace 数 = 0 但服务已注册 → 检查采样率是否为 0、白名单是否误排除该路径；UI 无服务 → 回到第 1 步。

### 6.5 阶段四：性能开销评估与滚动剩余实例

**[执行环境: 堡垒机 → 应用主机] [账号: opsdeploy（sudo 提权）]**

```bash
# 1) 单实例观察 15 分钟后对比基线
top -b -n1 -p $(pgrep -f '<Java进程>' | head -n1) | tail -n 2
# 从 Grafana 读取该实例 P95 延迟、GC 次数，与 6.2 基线对比
```

**预期输出**：P95 延迟增幅 ≤ 10%；CPU 增幅 ≤ 5 个百分点；GC 停顿增幅 ≤ 20%。
**判据/失败去向**：任一超阈 → 立即按第 9 节回滚该实例并暂停滚动，通知应用负责人；全部达标 → 逐个实例重复 6.3 第 3 步（每实例间隔 ≥ 10 分钟），全部实例完成后再观察 30 分钟。

### 6.6 阶段五（备选方案）：Jaeger SDK / OpenTelemetry 接入

Java 以外的服务或无 agent 场景，以 OpenTelemetry Java Agent 上报到 Jaeger Collector（OTLP），或 SDK 直接配置 Jaeger exporter。以环境变量配置：

**[执行环境: 堡垒机 → 应用主机] [账号: opsdeploy（sudo 提权）]**

```bash
# 备份原启动参数后追加（示例：OTel agent）
sudo cp -a /etc/systemd/system/<应用服务名>.service /etc/systemd/system/<应用服务名>.service.bak-$(date +%F)
OTEL_VER="<otel版本>"; curl -fSL -o /opt/otel/opentelemetry-javaagent.jar \
  "https://github.com/open-telemetry/opentelemetry-java-instrumentation/releases/download/v${OTEL_VER}/opentelemetry-javaagent.jar"
sudo tee /etc/systemd/system/<应用服务名>.service.d/10-otel.conf >/dev/null <<'EOF'
[Service]
Environment="OTEL_SERVICE_NAME=<服务名>"
Environment="OTEL_EXPORTER_OTLP_ENDPOINT=http://<JaegerCollector地址>:4317"
Environment="OTEL_TRACES_SAMPLER=parentbased_traceidratio"
Environment="OTEL_TRACES_SAMPLER_ARG=<采样率小数，如0.1>"
Environment="OTEL_JAVAAGENT_ENABLED=true"
Environment="JAVA_TOOL_OPTIONS=-javaagent:/opt/otel/opentelemetry-javaagent.jar"
EOF
# ⚠️ 危险：重启应用（需 CONFIRM-<变更单号>）
read -r -p "输入 CONFIRM-<变更单号>: " CFM; [ "$CFM" = "CONFIRM-<变更单号>" ] || exit 1
sudo systemctl daemon-reload && sudo systemctl restart <应用服务名> && sleep 20 && sudo systemctl is-active <应用服务名>
```

**预期输出**：`active`；Jaeger UI 查询服务 `<服务名>` 最近 5 分钟有 trace。
**判据/失败去向**：无 trace → 检查 Collector 4317/4318 端口与 `OTEL_TRACES_SAMPLER_ARG`（0 会关闭采样）；`failed` → 回滚 unit 备份。

### 6.7 阶段六：审计归档与通知

保存 6.2–6.5 输出、基线对比截图、采样率与白名单配置到审计目录，向 `<业务负责人>` 发送接入完成通知（含服务名、采样率、白名单、回滚联系人）。

---

## 7. 验证方法

| 验证项 | 方法 | 通过判据 |
|---|---|---|
| Agent 加载 | `ps -ef \| grep javaagent`、`skywalking-api.log` 无 ERROR | 参数存在，日志 ERROR 数 = 0（近 5 分钟） |
| 服务注册 | 6.4 第 1 步 | 返回 `<服务名>` |
| 链路出现 | 6.4 第 2 步 | 最近 5 分钟 trace ≥ 1；完整 span 链 |
| 采样有效 | UI 看 trace 数量与请求量之比 | 接近 `<采样率>`（±3 个百分点） |
| 白名单生效 | UI 查 `/health` | 不产生 trace |
| 脱敏生效 | 查含 SQL 参数的 trace | 参数值为 `<REDACTED>`/占位，无明文 |
| 性能开销 | 6.5 第 1 步 | 三阈值全部达标 |
| 审计完整 | 第 10 节字段 | 无空字段 |

---

## 8. 异常处理

| # | 现象 | 判定 | 处置 | 升级 |
|---|---|---|---|---|
| 8.1 | OAP 无该服务数据 | 6.4 第 1 步无输出 | 查 `skywalking-api.log` 连接/鉴权报错；核对 `collector.backend_service` 与 token 是否注入（`systemctl show <应用服务名> -p Environment`） | 10 分钟未解 → 监控平台负责人 |
| 8.2 | Agent 配置写入失败/校验报错 | tee 退出码非 0 或日志报配置错误 | 恢复 `agent.config.bak-<日期>`；检查目录属主与磁盘空间 | 平台负责人 |
| 8.3 | 应用启动失败 | `systemctl is-active` 为 `failed` | `journalctl` 查 `-javaagent` 路径与权限；`JAVA_TOOL_OPTIONS` 与原有冲突时改为仅在 `ExecStart` 追加；必要时回滚 | 15 分钟未恢复 → 应用负责人 + 值班经理 |
| 8.4 | P95 延迟增幅 > 10% 或 CPU > 5 个百分点 | 6.5 第 1 步 | 立即回滚该实例；检查采样率是否被设为全量；改用更小采样率后重试 | 监控平台负责人 |
| 8.5 | trace 中敏感参数明文 | 第 7 节脱敏验证失败 | 立即停止采集该服务（`agent.ignore_suffix` 排障后或停 agent）；开启 OAP 敏感参数过滤；清理已入库数据 | 立即升级安全工程师 |
| 8.6 | OAP 存储水位 > 70% | 监控平台 OAP 节点磁盘检查 | 缩短 trace 保留期至 3 天，或降低采样率；持续高则扩容 | 平台负责人 |
| 8.7 | 白名单未生效，健康检查刷屏 | UI 出现 `/health` trace | 核对 `agent.ignore_suffix` 语法（逗号分隔、通配符）；修正后重启实例 | 平台负责人 |
| 8.8 | token 鉴权失败（401） | `skywalking-api.log` 报 `authentication failed` | 从 vault 重新获取 token 更新 env 文件（600 权限），重启实例 | 安全负责人 + 平台负责人 |

---

## 9. 回滚方案

| 项目 | 内容 |
|---|---|
| 触发条件 | 应用启动失败 15 分钟内未恢复；P95 延迟增幅 > 10% 或 CPU > 5 个百分点持续 5 分钟；GC 停顿增幅 > 20%；OAP 异常影响业务；L3 窗口内业务抖动 |
| 回滚步骤 | ① 删除 agent 注入：`sudo rm -f /etc/systemd/system/<应用服务名>.service.d/10-skywalking.conf`；② 恢复 unit 备份：`sudo cp -a /etc/systemd/system/<应用服务名>.service.bak-<日期> /etc/systemd/system/<应用服务名>.service`；③ `sudo systemctl daemon-reload && sudo systemctl restart <应用服务名>`（⚠️ 需 `CONFIRM-<变更单号>`）；④ `systemctl is-active` 与第 7 节 1–2 项验证；⑤ 通知应用负责人 |
| 回滚验证 | 应用 `active`；`ps -ef` 无 `-javaagent`；P95 回到基线 ±5%；OAP 不再收到该服务新 trace |
| 回滚时限 | 发现后 10 分钟内；L3 窗口内 5 分钟内 |
| 回滚后动作 | 变更单记录回滚原因与影响实例；保留 agent 目录与备份 30 天；按 SOP-MON-010 复盘 |

---

## 10. 审计记录

| 字段 | 填写要求 |
|---|---|
| 变更单号 / 风险等级 | 第 5 节 |
| 操作人 / 复核人 / 堡垒机会话 ID | 真实姓名 + 会话 ID |
| 操作时间（起/止） | 精确到分钟，含时区 |
| 服务名 / 环境 / 实例列表 | 变量表值 |
| Agent 版本 / 采样率 / 白名单 | 实际写入值 |
| 性能基线对比（P95/CPU/GC） | 接入前 vs 接入后数值 |
| 执行结果 | 成功 / 失败 / 回滚（命中第 8/9 节编号） |
| 验证结果 | 第 7 节 8 项逐项通过/失败 |
| 安全复核 | 脱敏配置与安全工程师签字 |

- **归档路径**：`/data/ops/audit/mon/apm/<年>/<变更单号>/`
- **留存周期**：≥ 2 年
- **权限**：`ops` 组只读；审计可导出

---

## 11. 附录

### 附录 A：SkyWalking agent.config 关键项样例

```properties
# <Agent目录>/config/agent.config（关键项）
agent.service_name=${SW_AGENT_NAME:<服务名>}
collector.backend_service=<OAP地址>:11800
agent.sample_n_per_3_secs=<采样率>          # 每 3 秒最多采样 trace 数，0 表示不限但需审批
agent.ignore_suffix=<白名单>                 # 例：/health,/actuator/**,*.css,*.js
agent.keep_tracing=false
agent.authentication=${SW_AGENT_TOKEN}
logging.level=INFO
logging.file_name=<Agent目录>/logs/skywalking-api.log
```

### 附录 B：性能开销评估脚本 `apm_overhead_check.sh`

```bash
#!/usr/bin/env bash
# 用法: apm_overhead_check.sh --app <服务名> --loki <Loki或Prom地址> --pid <进程PID> \
#        --base-p95 <基线ms> --base-cpu <基线%> [--dry-run]
set -euo pipefail
DRY_RUN=0; APP=""; PID=""; BASE_P95=""; BASE_CPU=""
while [[ $# -gt 0 ]]; do case "$1" in
  --dry-run) DRY_RUN=1; shift ;;
  --app) APP="$2"; shift 2 ;; --pid) PID="$2"; shift 2 ;;
  --base-p95) BASE_P95="$2"; shift 2 ;; --base-cpu) BASE_CPU="$2"; shift 2 ;;
  *) echo '{"level":"ERROR","msg":"unknown arg"}'; exit 2 ;;
esac; done
log() { printf '{"time":"%s","app":"%s","action":"%s","result":"%s"}\n' "$(date -Is)" "$APP" "$1" "$2"; }
if [[ "$DRY_RUN" == "1" ]]; then log "cpu_sample" "DRY_RUN"; log "p95_sample" "DRY_RUN"; exit 0; fi
CPU=$(ps -o %cpu= -p "$PID" | awk '{printf "%.1f",$1}')
P95="<从Grafana API 查询 P95，示例占位>"
DELTA_CPU=$(awk -v a="$CPU" -v b="$BASE_CPU" 'BEGIN{print a-b}')
log "cpu" "now=${CPU}% base=${BASE_CPU}% delta=${DELTA_CPU}pp"
if awk -v d="$DELTA_CPU" 'BEGIN{exit !(d>5)}'; then log "cpu_threshold" "FAIL"; exit 1; fi
if awk -v d="$P95" -v b="$BASE_P95" 'BEGIN{exit !(d>b*1.1)}'; then
  log "p95_threshold" "FAIL"; exit 1; fi
log "overhead" "OK"; exit 0
```

说明：`--dry-run` 仅打印将采样项；JSON 日志含时间/应用/动作/结果；幂等；任一红线超阈退出码 1。

### 附录 C：参考

- 上位规范：`00-SOP编制规范.md`
- 关联 SOP：SOP-MON-006（日志采集，trace_id 关联）、SOP-MON-009（OAP 高可用）、SOP-MON-010（APM 指标告警规则）

---

## 修订记录

| 版本 | 日期 | 修改人 | 修改说明 |
|---|---|---|---|
| v1.0 | 2026-12-29 | lead | 初版发布 |
