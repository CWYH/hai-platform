# HAI Platform 架构与设计分析

本文档基于当前仓库源码，对 HAI Platform 的整体架构、核心组件关系、任务生命周期、设计思路进行整理，并从面试角度给出常见问题与参考回答。

## 1. 项目定位

HAI Platform 是一个面向 GPU/AI 训练集群的分时调度训练平台。它把用户提交的训练任务、Jupyter 开发容器、任务日志、运行环境、集群资源、用户配额和云端文件同步统一在一个控制平面里管理，并通过 Kubernetes 在计算节点上真正启动训练容器。

从代码结构看，这个仓库主要实现的是平台后端与命令行客户端，前端 Studio 以预构建产物方式集成进镜像。平台既支持 all-in-one 部署，也支持在 Kubernetes 集群中以多个常驻进程协作的方式运行。

核心能力包括：

- 训练任务提交、排队、调度、启动、停止、挂起、恢复和查询。
- Jupyter/服务类开发容器管理，包括 Ingress、NodePort、内建服务和自定义服务。
- 用户、配额、节点、存储挂载、训练镜像和运行环境管理。
- Kubernetes 节点、Pod、Warning Event 的持续监听和状态回写。
- 任务日志、系统日志、监控指标和存储用量采集。
- hai-cli、haienv、haiworkspace 等客户端和插件生态。

## 2. 技术栈概览

| 层次 | 主要技术 | 说明 |
| --- | --- | --- |
| API 服务 | FastAPI、Uvicorn、Swagger UI、Prometheus middleware | 对外提供 operating/query/ugc/monitor 等 HTTP API |
| 调度与后台进程 | Python multiprocessing、Supervisor、Redis、PostgreSQL | 多进程流水线调度，数据库持久化，Redis 做事件与缓存 |
| 集群控制 | Kubernetes Python Client、Leader Election、ConfigMap/StatefulSet/Pod/Service/Ingress | 平台控制 K8s 资源并监听集群状态 |
| 数据访问 | SQLAlchemy、asyncpg、psycopg2、Redis/aioredis | `MarsDB` 封装主从库、同步/异步执行和降级逻辑 |
| 数据处理 | pandas、ujson、cachetools | 调度器以 DataFrame 组织任务、用户、资源视图 |
| 部署 | Dockerfile、supervisord、hai-up、k8s/docker-compose | all-in-one 镜像内置 Redis/PostgreSQL/HAProxy/Studio/后端进程 |
| 客户端 | asyncclick、requests/aiohttp、插件机制 | `hai-cli` 提供任务提交、日志、节点、镜像、artifact 等命令 |

## 3. 顶层目录职责

| 目录/文件 | 职责 |
| --- | --- |
| `api/` | FastAPI 应用、路由注册、鉴权依赖、任务/用户/资源/查询/操作接口 |
| `base_model/` | 纯领域模型定义，如 `BaseTask`、`TrainingTask`、`BasePod`、用户基础模型 |
| `server_model/` | 服务端模型实现层，负责 DB 操作、API 行为、selector、运行时配置、用户能力 |
| `scheduler/`、`scheduler.py` | 调度器框架与默认策略，包含 beater、assigner、matcher、subscriber、monitor |
| `launcher.py` | 接收调度器启动信号，创建 task manager StatefulSet 和任务相关 ConfigMap/Service |
| `experiment_manager/` | 每个任务的 manager 容器逻辑，负责创建训练 Pod、监控运行、处理停止/挂起 |
| `k8s/` | Kubernetes client 封装、重试 API、leader election、pod state 工具 |
| `k8s_watcher/`、`k8s_watcher.py` | 集群状态 watcher，监听节点、Pod、Warning Event，并回写 Redis/DB |
| `roman_parliament/` | Redis 驱动的跨进程档案同步和事件触发机制 |
| `db/`、`db_schemas/` | PostgreSQL/Redis 连接封装和表结构 SQL |
| `conf/`、`one/one_etc/` | 配置加载、默认 core/scheduler/extension 配置、运行时 override 合并 |
| `client/` | `hai-cli` 客户端命令和远程调用模型 |
| `plugins/` | `haienv`、`haiworkspace` 插件及客户端命令 |
| `cloud_storage/` | 云存储/集群文件同步服务，支持上传、下载、状态恢复、审计和指标 |
| `monitor/`、`exporter/` | 监控数据读取与存储用量 Prometheus exporter |
| `marsv2/` | 注入任务容器的脚本和 entrypoint，如日志、镜像校验、Jupyter 扩展启动 |
| `one/`、`Dockerfile` | all-in-one 镜像构建、启动脚本、Supervisor 配置和 hai-up 部署工具 |

## 4. 整体架构图

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'background': '#ffffff', 'mainBkg': '#f8fafc', 'primaryColor': '#eef6ff', 'primaryTextColor': '#102033', 'primaryBorderColor': '#6aa6d9', 'lineColor': '#6b7280', 'secondaryColor': '#f6f8fb', 'tertiaryColor': '#fff7ed', 'clusterBkg': '#ffffff', 'clusterBorder': '#cbd5e1', 'fontFamily': 'Inter, Microsoft YaHei, Arial'}}}%%
flowchart LR
    User[用户 / hai-cli / Studio] -->|HTTP API| Haproxy[HAProxy / Service]
    Haproxy --> API[FastAPI API Servers<br/>operating / query / ugc / monitor]

    subgraph ControlPlane[平台控制平面]
        API --> Models[base_model + server_model<br/>Task/User/Pod/Selector/Impl]
        Models --> PG[(PostgreSQL<br/>task_ng / unfinished_task_ng / pod_ng / user / quota / host / storage)]
        Models --> Redis[(Redis<br/>事件 / 缓存 / 状态 / 生命周期信号)]
        Scheduler[Scheduler<br/>Beater -> Assigner -> Matcher -> Subscriber] --> PG
        Scheduler --> Redis
        Parliament[roman_parliament<br/>档案同步 + 触发器] <--> Redis
        Scheduler --> Parliament
        Launcher[Launcher<br/>创建 Manager StatefulSet] --> Parliament
        Launcher --> PG
        Launcher --> K8sAPI[Kubernetes API]
        K8sWatcher[K8s Watcher<br/>Node / Pod / Event] --> K8sAPI
        K8sWatcher --> Redis
        K8sWatcher --> PG
    end

    subgraph Runtime[任务运行时]
        K8sAPI --> Manager[Task Manager StatefulSet<br/>init_manager + supervisord]
        Manager --> WorkerPods[训练/Jupyter Pods<br/>rank0 master + workers]
        Manager --> RuntimeSvc[Service / Ingress / NodePort<br/>Jupyter 与自定义服务]
        WorkerPods --> SharedFS[(共享文件系统<br/>workspace / logs / envs)]
        WorkerPods --> Logs[任务日志 / 系统日志]
    end

    subgraph Aux[辅助服务]
        Cloud[cloud_storage<br/>文件同步 / STS / 审计] --> SharedFS
        Cloud --> ObjectStore[(对象存储)]
        Exporter[exporter / monitor<br/>Prometheus / Influx 数据] --> SharedFS
        Exporter --> API
    end

    API --> Cloud
    API --> Logs
```

这张图体现了项目最关键的设计：API 只负责接收用户意图和写入状态；Scheduler 负责“是否能运行”和“分配哪些节点”；Launcher 负责启动 per-task manager；Manager 再把一个任务展开成真正的 K8s Pod/Service/Ingress；Watcher 反向把集群事实同步回平台状态。

## 5. 核心组件关系

### 5.1 API 层

入口文件是 `uvicorn_server.py` 和 `api/app.py`。

`uvicorn_server.py` 根据环境变量 `SERVER` 选择不同服务模块：

- `operating`、`query`、`ugc`、`monitor` 默认进入 `api.register:app`。
- `cloud-storage` 进入 `cloud_storage:app`。
- `log-forest` 进入日志服务模块。

`api/app.py` 统一创建 FastAPI app，并提供：

- 请求日志、慢请求告警、token 脱敏。
- CORS、Prometheus `/metrics`、`/api_server_status`。
- Swagger UI。
- 请求上下文中的用户信息与 token 解析。
- 在 `MODULE_NAME=server` 时注册 `roman_parliament`，让 API worker 能参与跨进程状态同步。

`api/register/implement.py` 按 `REG_SERVERS` 注册路由：

- `operating`：创建/恢复/停止/挂起任务，用户和节点管理，mount point 管理。
- `query`：任务、日志、用户、配额、节点、服务任务查询。
- `ugc`：用户自助能力，如 NodePort、训练镜像、云端文件列表。
- `monitor`：任务性能序列、用户存储列表等监控接口。

API 层的重要特点是“薄控制器”：接口函数多数会调用 `server_model` 的 selector、impl 或 `api/operation` 中的业务流程，而不是在路由层直接拼接所有逻辑。

### 5.2 领域模型与实现层

模型分成两层：

- `base_model/` 定义领域对象的字段和抽象行为，例如 `BaseTask`、`TrainingTask`、`BasePod`。
- `server_model/` 给这些对象绑定具体实现，例如 DB 操作、API 行为、schema 构建、日志读取、用户配额和存储能力。

`BaseTask` 使用 `implement_cls` 绑定实现类，调用时通过 `re_impl()` 切换行为实现。这个设计类似策略模式/桥接模式：同一个任务对象在不同上下文下可以绑定不同实现，例如 API 查询、数据库更新、调度 schema 构建等。

典型例子：

- API 创建任务时，先构造 `BaseTask(AioDbOperationImpl, ...)` 并写入数据库。
- Launcher/Manager 启动任务时，把任务重新绑定到 `AutoTaskSchemaImpl` 或 `AutoTaskSchemaWithDbImpl`，用于构建 K8s Pod schema。
- 停止/挂起等操作会绑定到 `AutoTaskApiImpl`，执行 API 语义的控制逻辑。

Selector 层负责把数据库行转成模型对象，例如 `TrainingTaskSelector` 会按 `chain_id` 聚合任务链，把 `task_ng` 中同一任务链的状态列表、时间列表、stop/suspend code 和 tags 一起装配进 `TrainingTask`。

### 5.3 数据层

数据层由 PostgreSQL 和 Redis 共同承担。

PostgreSQL 是权威状态源，核心表包括：

- `task_ng` / `unfinished_task_ng`：任务链、排队状态、已分配节点、运行配置。
- `pod_ng`：每个 rank/pod 的状态、节点、资源、退出码。
- `user`、`user_group`、`quota`：用户、分组和资源配额。
- `host`：计算节点元数据，如 GPU 数、用途、原始分组、调度 zone、flags。
- `storage`：任务运行时挂载规则。
- `train_environment` / `train_image`：训练环境和镜像信息。
- `task_runtime_config`、`task_tag`、`task_metrics` 等运行时扩展信息。

`db/mars_db.py` 的 `MarsDB` 封装了：

- 同步与异步 SQL 执行。
- primary/secondary 数据库选择。
- query/monitor 服务默认读 secondary。
- secondary 连接异常时临时 fallback 到 primary。
- `remote_apply` 写入模式，用于需要等待从库应用事务的场景。
- 对 SQLAlchemy connection 的 execute patch，使代码统一使用 `%s` 参数风格。

Redis 主要承担轻量状态、通知和缓存：

- `roman_parliament` 的事件 backend。
- manager stop/suspend/control channel。
- `nodes_df_pickle`、`active_pods_name`、`log_forest_watcher_pod_status` 等 watcher 缓存。
- `lifecycle:{task_id}:...` 任务生命周期消息。
- cloud storage 同步任务的 status/progress/param。

### 5.4 调度器

调度器入口是 `scheduler.py`，配置来自 `one/one_etc/scheduler.toml`，组件由配置动态 import 并启动为独立进程。

默认调度流水线如下：

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'background': '#ffffff', 'mainBkg': '#f8fafc', 'primaryColor': '#f0f9ff', 'primaryBorderColor': '#38bdf8', 'lineColor': '#64748b', 'fontFamily': 'Inter, Microsoft YaHei, Arial'}}}%%
flowchart LR
    Beater[Beater<br/>周期采集 DataFrames] --> TrainAssigner[Training FIFOAssigner<br/>quota + priority]
    TrainAssigner --> TrainMatcher[Training FIFOMatcher<br/>节点绑定 + DB apply]
    TrainMatcher --> TrainLog[MatcherLogger]
    TrainMatcher --> BFF[BFF Subscriber]

    Beater --> JupyterAssigner[JupyterAssigner]
    JupyterAssigner --> JupyterMatcher[JupyterMatcher]
    JupyterMatcher --> JupyterLog[MatcherLogger]

    Feedbacker[可选 Feedbacker<br/>修改调度视图] -.-> Beater
    Monitor[Monitor<br/>进程存活 + metrics + global config] -.监控.-> Beater
    Monitor -.监控.-> TrainAssigner
    Monitor -.监控.-> TrainMatcher
    Monitor -.监控.-> JupyterAssigner
    Monitor -.监控.-> JupyterMatcher
```

调度器的核心数据结构是 `TickData`，里面包含：

- `task_df`：待运行/运行中的任务视图。
- `user_df`：用户、配额、权限视图。
- `resource_df`：节点资源视图。
- `metrics`、`extra_data`、`valid` 和 `seq`。

调度流程：

1. `Beater` 每隔配置的毫秒数采集任务、用户、资源 DataFrame。
2. `Assigner` 根据 quota、priority、任务类型和资源组判断哪些任务理论上可运行。
3. `Matcher` 选择具体节点，写回 `unfinished_task_ng`，把 queued 任务改为 scheduled，并写入 `assigned_nodes`、CPU、内存、GPU 等资源。
4. `Matcher` 通过 `roman_parliament.add_archive_for_senators(LauncherTaskTrigger, data)` 发送启动信号。
5. `Monitor` 监控调度各进程是否活着、是否持续产出 tick，并集中收集 metrics。

这个设计使调度策略可以配置替换。默认 training 策略是 FIFO：先按 quota 过滤，再按 `custom_rank`、`first_id` 和 priority 排序，最后按 group 的可用节点数选择任务。

### 5.5 roman_parliament 事件与档案机制

`roman_parliament/` 是这个项目里比较特殊的基础设施。它不是普通消息队列封装，而是一个“跨进程档案同步 + 属性 hook + trigger”的机制。

关键概念：

- senator：核心常驻进程，如 scheduler、launcher、server、k8swatcher。
- mass：围绕某个任务临时加入的进程，如 manager 内的检查进程。
- archive：被注册进本地 `archive_dict` 的对象，例如某个 `TrainingTask`。
- trigger：当收到事件时，按 trigger 从数据库加载对象并注册为 archive。
- attr hook：对 archive 属性写入做拦截和同步。

调度器用它通知 launcher：`Matcher` 不直接调用 launcher，而是广播 `LauncherTaskTrigger`。每个 launcher 根据 `LAUNCHER_COUNT` 和 `REPLICA_RANK` 只处理分配给自己的 task id，从而支持多副本分片启动。

### 5.6 Launcher 与任务 Manager

`launcher.py` 是调度结果到 Kubernetes 运行时之间的桥。

Launcher 启动后会：

- 注册 `LauncherTaskTrigger`。
- 周期获取节点 flags 和 schedule zone。
- 监听 `roman_parliament.archive_dict` 中新增的 `TrainingTask`。
- 对新任务插入 `pod_ng` 记录。
- 创建 per-task manager StatefulSet。
- 创建 manager 的 headless service。
- 创建任务配置 ConfigMap：`override.toml`、`marsv2/scripts`、`marsv2/entrypoints`。

每个任务的 manager 是一个 StatefulSet，包含：

- `init_manager` init container：构建并创建实际训练/Jupyter Pod、Service、Ingress、NodePort、rank 启动脚本 ConfigMap。
- `manager` 主容器：用 supervisord 启动多个监控/控制进程。

`experiment_manager/supervisord.conf` 里常驻的进程包括：

- `check_logs`：检查任务日志和超时失败信息。
- `check_resource_released`：确认资源释放并停止 manager。
- `check_running`：跟踪 Pod 运行状态、处理停止信号。
- `check_unschedulable`：处理 K8s 无法调度情况。
- `client_responder`：响应任务容器侧客户端通信。
- `stop_func`、`suspend_func`：执行停止和挂起流程。

Manager 是任务运行时的本地控制器。平台没有让 Scheduler 直接创建训练 Pod，而是让 Launcher 只创建 Manager，再由 Manager 展开具体 Pod。这样可以把调度决策、任务启动细节和运行期控制隔离开。

### 5.7 Kubernetes Watcher

`k8s_watcher.py` 通过 ConfigMapLock 做 leader election，同一时刻只有 leader 负责监听集群状态。它启动三个 watcher：

- `NodeListWatcher`：读取 K8s Node，并结合 DB `host` 表生成 `nodes_df_pickle` 写入 Redis，供调度器读取。
- `PodListWatcher`：维护 active pod 列表，记录任务 Pod 退出码，发现 terminating pod 后更新 `pod_ng` 状态。
- `EventListWatcher`：监听 Warning event，把任务启动失败、kubelet fail 类消息写入 `lifecycle:{task_id}:task_event`。

它是 Kubernetes 事实状态进入平台控制平面的主通道。调度器不直接 watch K8s，而是读取 watcher 汇总后的资源视图。

### 5.8 Cloud Storage、Monitor 与 Exporter

`cloud_storage/` 提供文件同步服务，支持：

- 获取对象存储 STS token。
- 列出 bucket/cluster 文件。
- 从对象存储同步到集群共享文件系统。
- 从集群同步到对象存储。
- 删除集群文件。
- 同步任务进度、失败恢复、审计和 Prometheus 指标。

`exporter/storage_usage.py` 是存储用量 exporter。它加载 `exporter/storage` 下注册的 collector，把存储指标暴露为 Prometheus `/metrics`，后续可由 InfluxDB/monitor 读取并展示。

### 5.9 Client 与插件

`client/hfai_cli.py` 使用 asyncclick 组织命令，核心命令包括：

- `init`：初始化 token 和 server 地址。
- `python` / `bash` / `exec`：提交训练或交互任务。
- `status`、`list`、`logs`、`describe`、`stop`、`ssh`。
- `nodes`、`images`、`artifact`、`whoami`。

插件机制会扫描 `PLUGIN_LIST`，把 `haienv`、`haiworkspace` 等插件命令挂到 `hai-cli` 下。这说明平台把运行环境管理、工作区同步等扩展能力放在插件层，而不是全部塞进核心 CLI。

## 6. 任务生命周期

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'background': '#ffffff', 'actorBkg': '#f8fafc', 'actorBorder': '#60a5fa', 'activationBkgColor': '#eff6ff', 'activationBorderColor': '#60a5fa', 'sequenceNumberColor': '#334155', 'fontFamily': 'Inter, Microsoft YaHei, Arial'}}}%%
sequenceDiagram
    autonumber
    participant U as hai-cli / Studio
    participant API as FastAPI operating
    participant DB as PostgreSQL
    participant S as Scheduler
    participant R as Redis / roman_parliament
    participant L as Launcher
    participant M as Task Manager
    participant K as Kubernetes
    participant W as K8s Watcher

    U->>API: 提交 TaskSchema(version=2)
    API->>API: 参数、权限、配额、镜像、服务配置校验
    API->>DB: 写入 task_ng / unfinished_task_ng(queue_status=queued)
    S->>DB: Beater 拉取任务/用户/资源视图
    S->>S: Assigner 判断 quota 与优先级
    S->>S: Matcher 选择节点与资源
    S->>DB: queue_status=scheduled, 写 assigned_nodes/resources
    S->>R: 发送 LauncherTaskTrigger(task_id -> launcher shard)
    L->>R: 订阅到属于自己的 task archive
    L->>DB: 插入 pod_ng(created)
    L->>K: 创建 Manager StatefulSet / Service / ConfigMap
    K->>M: 启动 init_manager
    M->>DB: 查询任务、用户、挂载、运行环境
    M->>K: 创建训练/Jupyter Pod、Service、Ingress、NodePort
    W->>K: Watch Node / Pod / Event
    W->>DB: 更新 pod 状态、退出码
    W->>R: 写 active pods、nodes_df、lifecycle event
    M->>R: 监听 stop/suspend/control channel
    U->>API: 查询日志、状态、停止/挂起/恢复
```

## 7. 部署与运行模型

all-in-one 模式由 `Dockerfile`、`one/entrypoint.sh` 和 `one/supervisord.conf` 组织。

镜像中内置：

- Python 3.8、Kubernetes client、kubectl、supervisor、haproxy。
- Redis、PostgreSQL。
- HAI 后端源码和 hai-cli wheel。
- Studio 二进制和 Jupyter 扩展。

启动时大致流程：

1. 给训练/Jupyter 节点打 Kubernetes label。
2. 启动 Redis 和 PostgreSQL，并执行 `init.sql` 初始化 schema 和基础数据。
3. 拷贝 `core.toml`、`scheduler.toml`、`extension.toml`，再通过 `override.toml` 覆盖部署环境差异。
4. 启动 HAProxy。
5. 用 Supervisor 启动 `k8swatcher`、`launcher`、`scheduler`、query/operating/ugc/monitor server 和 Studio。

配置加载由 `conf/proj_conf/default.py` 完成，按顺序合并：

1. `core.toml`
2. `scheduler.toml`
3. `extension.toml`
4. `override.toml`

这个顺序让镜像提供默认配置，部署时只需要用 `override.toml` 覆盖数据库地址、命名空间、manager 节点、共享文件系统、Ingress 域名、训练镜像等环境相关信息。

## 8. 设计思路总结

### 8.1 控制平面与运行平面分离

API、Scheduler、Launcher、Watcher 属于控制平面；训练/Jupyter Pod 属于运行平面。控制平面只表达意图和维护状态，运行平面由 Kubernetes 承载。

这种分离让任务容器可以失败、重启、被删除，而平台仍能通过 DB、Redis 和 watcher 重建状态认知。

### 8.2 数据库状态机驱动

任务最核心的状态存在 PostgreSQL：queued、scheduled、finished，以及 pod created/running/succeeded/failed 等状态。Scheduler 修改 DB 状态代表调度决策落地；Watcher/Manager 再根据真实运行情况回写。

好处是可查询、可恢复、可审计。即使某个进程重启，也可以从数据库和 Redis 中恢复任务视图。

### 8.3 Redis 做事件与快速状态通道

Redis 没有替代数据库成为权威状态源，而是用于：

- 跨进程事件广播。
- 运行期控制 channel。
- watcher 生成的高频资源缓存。
- 文件同步进度和生命周期消息。

这种设计降低数据库压力，也减少 API/Scheduler/Manager 之间的直接耦合。

### 8.4 调度策略插件化

Scheduler 组件由配置文件动态加载，`Beater`、`Assigner`、`Matcher`、`Subscriber` 通过 `ProcessConnection` 传递 `TickData`。新增调度策略通常可以新增 assigner/matcher 并修改 `scheduler.toml`，不必改主进程框架。

### 8.5 每任务 Manager 模式

每个任务都有自己的 Manager StatefulSet。它是任务级控制器，负责创建 rank Pod、服务暴露、日志/运行/资源释放检查、stop/suspend 等细节。

相比由全局进程直接管理所有训练 Pod，这个模式的优势是：

- 任务启动细节被封装在任务局部。
- 任务生命周期控制更容易隔离。
- Manager 崩溃可由 K8s/Supervisor 重启。
- 任务资源通过 owner reference 归属到 Manager，便于清理。

代价是每个任务会额外创建 manager 资源，系统复杂度和调试路径更长。

### 8.6 以 Kubernetes 为底座，但不把业务完全交给 K8s

平台使用 K8s 创建 Pod/Service/Ingress/ConfigMap/StatefulSet，但调度决策主要由自研 Scheduler 完成。K8s 主要负责容器生命周期、资源声明和服务发现，平台自己掌握用户 quota、任务优先级、节点分组、Jupyter 共享/独占等业务策略。

这适合 AI 训练平台，因为 GPU 资源、队列公平性、优先级、抢占/挂起和任务链语义通常超出通用 K8s scheduler 的默认能力。

### 8.7 可恢复与幂等设计

代码里有多处恢复和幂等处理：

- Launcher 创建 manager 时处理 K8s 409 conflict。
- `insert_pods` 捕获 duplicate，避免多个 launcher 重复启动同一任务。
- Scheduler 对长时间 scheduled 但未启动的任务做 re-signal。
- K8s Watcher 使用 leader election 防止多实例重复写状态。
- `MarsDB` 在 secondary 异常时 fallback primary。
- Cloud storage 服务启动时恢复 running sync 任务。

这些设计说明系统预期运行在分布式、长时间、进程会重启、K8s API 会暂时失败的环境中。

## 9. 架构风险与可改进点

- SQL 较多直接分散在业务代码中，复杂查询性能和安全边界需要持续 review。
- `roman_parliament` 概念强但学习成本高，新人需要理解 archive/trigger/mass/senator 才能排查调度到启动链路。
- 调度器依赖 pandas DataFrame 做全局视图，表达能力强，但大规模任务/节点下需要关注内存和 tick 延迟。
- Manager 通过多个 supervisor 子进程协作，故障定位需要同时看 manager 日志、Redis lifecycle、pod 状态和 DB 状态。
- all-in-one 镜像集成了数据库、Redis、服务端、Studio 和训练环境，部署简单，但生产环境应更关注组件拆分、持久化、备份和权限最小化。
- 部分进程在停止路径里使用杀进程方式退出，运维层需要配合 K8s lifecycle 和日志留存策略。

## 10. 面试视角：可能被问到的问题与参考回答

### Q1：这个系统的核心架构是什么？

它是一个基于 Kubernetes 的 AI 训练平台控制平面。用户通过 hai-cli 或 Studio 调 API 创建任务；API 把任务写入 PostgreSQL；Scheduler 周期读取任务、用户和节点视图，做 quota/优先级/节点分配；Launcher 收到调度结果后创建每任务 Manager；Manager 再创建真实训练/Jupyter Pod；K8s Watcher 持续把集群真实状态回写给平台。

### Q2：为什么不直接让 API 创建训练 Pod？

API 只负责接收意图和写入状态，避免把请求链路和长生命周期任务绑定在一起。训练任务创建涉及调度、资源分配、ConfigMap、Service、Ingress、日志、失败恢复等复杂流程，放到 Scheduler/Launcher/Manager 里异步处理，可以提高可靠性，也便于重试和恢复。

### Q3：Scheduler、Launcher、Manager 分别负责什么？

Scheduler 负责决策：哪些任务能运行、分配哪些节点和资源。Launcher 负责把 scheduled 任务变成一个 K8s manager StatefulSet，并初始化任务级配置。Manager 负责任务局部编排：创建训练 Pod、服务暴露、运行监控、停止/挂起和资源释放。

### Q4：PostgreSQL 和 Redis 的分工是什么？

PostgreSQL 是权威状态源，保存任务、用户、配额、Pod、节点、挂载、镜像等持久化数据。Redis 是事件和快速状态通道，用于 `roman_parliament` 广播、manager 控制 channel、watcher 缓存、生命周期消息和同步进度。

### Q5：调度器为什么用 Beater/Assigner/Matcher 这种流水线？

它把采集、筛选、节点绑定和结果订阅拆开。Beater 统一构造任务/用户/资源视图；Assigner 处理 quota 和优先级；Matcher 选择具体节点并写 DB；Subscriber 做日志或外部通知。这让调度策略可插拔，也降低单个模块复杂度。

### Q6：默认训练调度策略是什么？

默认是简单 FIFO 策略。`FIFOAssigner` 先按用户 quota、priority 和 group 过滤任务，再结合 group 内 Ready 节点数量判断哪些任务可运行。`FIFOMatcher` 从可用节点中选择具体节点，为新任务写入 `assigned_nodes`、CPU、内存和 GPU，然后把 queued 改为 scheduled。

### Q7：如何保证多个 launcher 不会重复启动同一个任务？

启动信号会按 `task_id % LAUNCHER_COUNT` 分片到某个 launcher；Launcher 插入 `pod_ng` 时也会处理 duplicate；创建 K8s 资源时对 409 conflict 做幂等处理。因此即使发生重复信号，也能尽量避免重复创建任务运行时。

### Q8：K8s Watcher 的价值是什么？

它把 Kubernetes 的事实状态同步到平台：节点 Ready/NotReady、资源、节点标签、Pod 存活、退出码、Warning Event 等。Scheduler 和 Manager 不需要各自直接 watch K8s，而是消费 watcher 生成的统一状态和 DB 回写。

### Q9：任务日志和运行状态从哪里来？

训练 Pod 把日志写到共享文件系统的任务日志目录，API/任务模型通过日志工具读取。运行状态一部分来自 Manager 的检查进程，一部分来自 K8s Watcher 对 Pod 状态和退出码的同步，最终体现在 DB、Redis lifecycle key 和查询 API 中。

### Q10：为什么需要每个任务一个 Manager？

因为任务启动和运行控制有很多任务局部状态：rank 脚本、挂载、服务、Ingress、sidecar、stop/suspend、日志检查、资源释放等。每任务 Manager 可以把这些逻辑封装起来，避免全局控制器承担所有细节，也方便通过 owner reference 清理任务资源。

### Q11：这个系统如何处理失败恢复？

主要靠 DB 状态机、Redis 事件、K8s owner reference、Supervisor 和 watcher。Scheduler 会 re-signal 长时间 scheduled 但未启动的任务；Launcher 对重复资源创建做幂等；Manager 子进程由 supervisor 重启；Watcher leader election 避免多实例冲突；数据库读从库失败会 fallback 到主库；文件同步服务启动时会恢复 running 任务。

### Q12：`base_model` 和 `server_model` 为什么分开？

`base_model` 描述领域对象和抽象行为，不绑定具体存储或 API 语义；`server_model` 提供服务端实现，例如 DB 操作、schema 构建、日志读取、用户配额等。这样同一个 `TrainingTask` 可以在不同场景绑定不同 impl，降低模型对象和基础设施的耦合。

### Q13：`roman_parliament` 的作用是什么？

它是一个基于 Redis 的跨进程对象档案和事件同步机制。Scheduler、Launcher、Server、K8sWatcher 等作为 senator 注册；某些 manager 进程作为 mass 加入；通过 trigger 创建 archive，通过 attr hook 同步属性变化。调度器用它把任务启动信号广播给 launcher。

### Q14：如果要新增一种调度策略，应该改哪里？

新增 assigner/matcher 模块，实现 `process_schedule()` 或 `process_match()`，再在 `scheduler.toml` 中配置类路径和 relations。必要时扩展 Beater 的 DataFrame 字段或新增 feedbacker/subscriber。应避免直接改 `scheduler.py` 主框架。

### Q15：如果要排查“任务一直排队不启动”，你会怎么看？

先查 API 创建任务是否成功、`unfinished_task_ng.queue_status` 是否为 queued；再看用户 quota、priority、group、host 表和 `nodes_df_pickle` 是否有 Ready 节点；然后看 Scheduler 日志中 assign/match 结果；如果已 scheduled，再看 launcher 是否收到 `LauncherTaskTrigger`、是否创建 manager、`pod_ng` 是否插入；最后看 K8s event 和 manager 日志。

### Q16：如果任务已经 scheduled 但 Pod 没起来，可能是什么问题？

可能是 Launcher 没收到或没处理启动信号，manager StatefulSet 创建失败，ConfigMap/Service 创建失败，训练镜像无效，节点 selector/资源请求不满足，K8s 调度失败，或者 init_manager 在构建 pod schema 时失败。排查重点是 launcher 日志、manager init 日志、K8s event、`pod_ng`、`lifecycle:{task_id}:task_event`。

### Q17：这个系统的可扩展性瓶颈可能在哪里？

可能包括 Scheduler 每 tick 读取和处理大 DataFrame 的开销，PostgreSQL 中任务链聚合查询压力，Redis 中高频状态 key 和事件广播压力，K8s API watch/list 的吞吐，Manager 数量随任务数量增长带来的资源开销，以及日志/共享文件系统 I/O 压力。

### Q18：生产环境部署时最需要关注什么？

需要关注 PostgreSQL/Redis 持久化和备份、K8s RBAC 最小权限、共享文件系统可靠性、manager/launcher/scheduler 的副本和日志留存、Ingress/NodePort 安全边界、用户 token 和 access token 管理、训练镜像来源可信度，以及 all-in-one 模式下组件故障域过大的问题。

### Q19：这个平台与直接使用 Kubernetes Job 有什么区别？

Kubernetes Job 只提供通用批任务能力，而这个平台额外提供用户 quota、优先级队列、分时调度、训练任务链、Jupyter 服务、日志聚合、运行环境、共享存储挂载、云端同步、任务级 stop/suspend/resume 等 AI 平台语义。

### Q20：你认为这个项目最核心的工程设计是什么？

最核心的是“数据库状态机 + 调度流水线 + 每任务 Manager + K8s watcher 回写”的闭环。API 写入用户意图，Scheduler 决策，Launcher/Manager 执行，Watcher 反馈事实状态，所有关键状态回到 DB/Redis。这个闭环让系统能在复杂分布式环境中持续推进任务生命周期。
