# Changelog

本项目遵循“公开 runtime 与私人数据分离”的发布边界。公开变更记录只描述可复用代码、文档、测试和安全边界；不记录个人计划、私有配置、真实健康数据或本机专属路径。

## [Unreleased]

### 2027-01-02 日程、睡眠提醒与后台队列修复

- `nudge schedule`：跨天、跨午夜和全天日程占满所覆盖的每一天，当天已过去的时间不再列出；Calendar 的 AppleScript 备用查询同时取回查询开始前已开始的日程。
- 睡眠提醒级联收窄到同一晚、同一列表：`nudge/sleep_reminders.py`；隔天补记按计划时间判断是哪一晚。
- daemon 执行 `agent.apply` 时逐条记录结果（新表 `command_actions`），中断或 `daemon retry` 后跳过已成功的项；结果不明的报 `ACTION_OUTCOME_UNKNOWN`，不自动重建。
- `mcp serve`、`schedule`、`trainer log` 和 `trainer plan --legacy-llm` 的 `--config` 现在同时切换状态库；此前这些命令的记录写在默认状态目录。
- `nudge log done` 在 action 所属的提醒列表中查找 Apple 提醒，没有列表记录时才用默认列表。

### 2026-12-27 文档整理

- 删除一次性发布预演计划与根目录文档审阅2份：`docs/`。

### 2026-12-20 文档整理

- 合并中文 README 的定时任务配置，将 TODO 中的九月复核依据归档。

### 2026-11-13 本地提醒账本原位改期

- 新增 `state.reschedule_reminder_actions()`：基于旧日期与外部ID快照，在同一事务中更新未结束提醒的日期，保留action ID、状态、反馈及列表；拒绝快照过期、非提醒、结束状态、重复ID及非法日期。
- 该接口只协调本地账本，不修改Apple数据、不新建或迁移数据库；调用方先备份，再协调Apple改期并回读。新增回归覆盖身份保留、批次原子性、状态约束与日期格式，先确认缺少接口时失败，再实现。
- 通用Doctor测试隔离本机凭证诊断，保持专项断言不变，使验证结果不依赖个人机器配置。
- 验证：9项定向回归通过，暂存提交快照的`scripts/verify.sh`完整通过（1019项测试、编译、CLI、打包及运行状态隔离检查）；工作区另含既有未提交回归测试，不混入本次提交。

### 2026-10-30 提醒完成操作安全修复

- 修复 EventKit `complete-id` 已精确命中提醒后误入删除分支的问题；现在与按标题完成操作一样，设置完成状态并保存，不删除提醒。
- 新增离线 Swift 分发回归测试：执行实际生产分支，使用内存中的替身对象与存储计数验证按标题完成、按 ID 完成和显式删除三种操作。测试不连接 EventKit，不读写真实 Apple Reminders。
- 隔离 Doctor 命令测试中的凭证诊断：通用测试夹具同时替换本机凭证状态读取，避免真实配置影响测试结果；凭证诊断专项用例仍使用各自明确的替身，不放宽原有输出检查。
- 验证：先确认 `complete-id` 离线执行误删的回归测试失败；修复后提醒安全定向 28 项、Doctor 18 项通过，`scripts/verify.sh` 完整通过（1013 项测试、编译、CLI、打包与运行状态隔离检查）。

### 2026-09-23 预迁移备份安全性

- `nudge db backup` 和 `backup_database()` 默认不再初始化、迁移或新建源库；旧 schema 可原样备份，源库缺失时直接失败。
- 延用现有只读源库快照与完整性校验：非空 WAL / rollback journal 或备份期间源库发生变化时拒绝输出，避免遗漏未检查点数据。新增 CLI 回归测试覆盖旧 schema、缺失源库和 WAL 拒绝；升级文档订正真正会打开 SQLite 的核验入口。

### 2026-09-22 公私两库合流

代码真源自本日起**只在本公开仓库**；承载个人数据的私有 fork 不再保留平行代码副本，改为以可编辑安装方式依赖本库。合流按逐文件归属清单执行，只并入去个人语境后对任何使用者都成立的内容。

合流范围：

- 并入提醒通知语义 `notify` 全链路（自然语言解析、`do`、`chat`、`agent apply`、MCP、Apple adapter、action hygiene）：`notify=false` 只登记事项不产生到点通知，否则缺省在到期时间提醒。
- 并入家庭路由 `notification_policy = "prestart_only"`：命中该策略的家庭组事项只保留开始前提醒；配置解析对未知取值显式报错。
- 并入 `nudge feedback weekly-score`（难度 / 恢复 / 睡眠 / 情绪 1–10 主观打分）与其依赖的 `evaluations` 读写函数。
- 并入 `nudge profile build/show`：从本地 action 反馈推导偏好时段与阻塞模式，形成长期画像上下文供 `review --adapt` 使用。
- 并入 `nudge/health_insights.py`：从本地已导入的健康汇总渲染「近 N 天健康数据」段落，接入 `briefing` 与 `review`。
- 并入 `nudge failures --due-soon-minutes`：把临近到期但未完成的 action 纳入主动跟进，不再只报已逾期。
- 并入 `nudge skills schedule`：把 Skill dry-run 结果转成 agent 动作请求，经确认 token 分批写入；与既有 `skills start/status/adapt` 运行时并存，`skills/bridge.py` 补齐公开 dry-run 已支持的 `reminder` 动作类型。
- 并入 LLM 密钥诊断 `SecretsDiagnostic` 与 `doctor` 对明文 `[llm].api_key` 的告警；并入 `apple/common.escape` 对 U+2028 / U+2029 的转义、`apple/calendar.delete_event` 的单条匹配守卫、EventKit `complete-batch` 批量完成。
- 并入 `reminders sync-completed` 的 `human_needed` 分桶与判定原因（`ambiguous` / `missing_due_at` / `missing_completed_at`），并保持既有多列表归属过滤不被跨列表串写。
- 并入测试：私有侧回归用例按被测模块合并进公开 `tests/`，与公开既有用例去重；新增公开依赖清单约束测试。
- 文档回流：架构、命令参考、交互设计、源码模块地图、Skill 契约、Prompt 维护、daemon 回放手册、MCP 安全策略、Apple adapter 调研、部署检查清单回流公开 `docs/`，与既有精简版按主题合并去重；新增中文 `README_CN.md`。

裁决要点：

- `ErrorReport.render()` 保持纯函数，运行日志写入挪到 CLI 输出层。
- Skill 两条落地路线并存（运行时实例化 与 dry-run → agent 确认写入），不二选一。
- EventKit `complete` / `delete` 的 title-only 匹配统一采用「必须恰好 1 条」的严格口径，多匹配拒绝而不是循环修改。
- `reminders sync-completed` 以保守策略为公开默认：没有明确 Apple 完成时间的候选一律进 `human_needed`，不自动写回。
- 公开运行依赖不含 `playwright`（它只服务于私有 fork 的静态站点测试）；`defusedxml` 等合流后实际用到的第三方包已在公开依赖中，并补了一致性测试。
- 「私有 → 公开」导出机制整体作废，改写为 [`docs/PRIVATE_FORK_UPGRADE.md`](docs/PRIVATE_FORK_UPGRADE.md)：私有 fork 以 `pip install -e <公开库路径>` 依赖本库，升级前先 `nudge db backup` 再跑 schema 迁移；已失效的 `.nudge-public-export` 标记文件随之删除。

### Added

- 新增只读命令 `nudge reminders reconcile-missing`，可按日期范围、列表和标题关键词对账本地 `created` / `pending` reminder 与 Apple Reminders 当前状态，并输出 `still_open`、`completed`、`missing` 和 `query_errors`；该命令没有 `--apply`，不写 Apple Reminders，也不改 SQLite。
- 新增 Reminder 对账安全回归测试，覆盖 Apple 缺失、Apple 已完成、Calendar Event 过滤和跨日期维护 action 去重。

### Changed

- Python 解释器解析从静默回落改为显式报错：新增可 source 的 `scripts/lib/python_env.sh`，由 `bin/nudge` 与 `scripts/verify.sh` 共用。`.venv` 目录存在但解释器缺失、悬空或不可执行时直接报错退出并打印软链接的最终目标路径与修复方式，不再静默回落到缺少项目依赖的系统 `python3`；完全没有 `.venv` 时仍按原有方式回落，显式设置 `NUDGE_PYTHON` 的行为不变。
- 同步状态目录与解释器解析的文档口径：`docs/configuration.md` 与 `docs/architecture.md` 补充说明「报错发生在真正访问状态库时而非 CLI 启动时」，`CONTRIBUTING.md` 的依赖指引改为 `requirements-dev.txt`（`scripts/verify.sh` 会调用需要打包工具的 `scripts/check_package.sh`），并说明三级解释器解析规则。
- 重构 `TODO.md`：合并 2026-09-04 / 09-05 两次独立只读审阅的发现并逐条复核去重，按 P0/P1/P2 重排，补入 2026-09-08 的复核证据表（353 测试通过、docs audit errors 0、未配置状态目录时 CLI import 期 traceback、`.venv` 解释器悬空）；2026-06-20 / 07-04 / 07-05 三批历史审查脉络迁至 `docs/archive/reviews-2026-06-20-to-2026-07-05.md`，`docs audit` 的 `DOCS_TODO_HISTORY` 告警随之消解（warnings 6 → 5）。
- `get_habit_streaks()` 的最新习惯记录查询改为按习惯分组取最大日期后 join 回原表，不再使用 tuple `IN (SELECT MAX(...))` 形式；行为不变，降低后续 habit 历史增长后的查询计划风险。
- 拆分运行时与开发依赖：`requirements.txt` 只保留运行时依赖，新增 `requirements-dev.txt` 组合运行时依赖、pytest 与 packaging 检查所需工具；GitHub Actions 和非 macOS 评估文档改用 dev requirements，避免 bootstrap/runtime 安装混入测试工具。
- Reminder EventKit helper 新增按“列表 + 标题 + 到期分钟”唯一匹配的正文替换能力；更新时保留既有 `Nudge-ID`、URL、通知、到期时间和完成状态，拒绝 0 条或多条匹配，供已确认计划在不删除重建 Reminder 的情况下同步上下文。
- 新增 `nudge reminders backfill-lists`：默认只读地为升级前 `reminder_list IS NULL` 的 open reminder action 生成列表归属候选；EventKit 新增包含已完成与未完成 Reminder 的 `all-due` 只读查询模式，真实回填必须统一确认、创建并校验 SQLite 备份，再以候选快照复核和单事务条件更新仅写入本地列表字段。
- Reminder 列表归属回填已通过公开运行库完整验证与真实本机配置只读 Dogfood；dry-run 未创建备份且主数据库修改时间未变化。命令层静态边界不持有 Apple Reminder 创建、完成、删除或外部 ID 修改能力，整个流程不修改 Apple 数据。
- 新增 `nudge feedback interview`：按范围选取逾期 action，以固定核心题和最多 3 个可选 GPT 追问收集结构化反馈；高风险分组不预选且可关闭 GPT，失败自动降级为核心题，最终以单个 SQLite 事务统一写入且不调用 Apple adapter。
- `reminders sync-completed` 与 `daily sync` 支持重复传入 `--list`，也可从 `[reminders].sync_lists` 读取有序、去重的多列表配置；JSON 输出保留逐列表结果。
- Reminder action 新增目标列表持久化字段，现有 SQLite 会在初始化时自动补列；旧 action 保持兼容。

### Fixed

- 状态目录未显式配置时不再让整个 CLI 在 import 期抛未捕获 `RuntimeError`：`resolve_state_dir()` 改抛 `StateDirNotConfiguredError`（仍是 `RuntimeError` 子类，既有调用方兼容），`STATE_DIR` 在缺配置时退化为拒绝一切文件系统访问的占位路径，CLI 顶层将其转成可读的 `click.ClickException`。`--help`、`docs audit` 等不访问状态库的命令恢复正常（exit 0、无 traceback），访问状态库的命令仍然 fail-closed 并保留三条修复指引，绝不回退到源码树 `.nudge/` 或 XDG 默认目录。新增无状态目录场景的回归测试，补上此前被 `verify.sh` / CI 预置 `NUDGE_STATE_DIR` 遮蔽的盲区。
- 早晚报通知投递失败不再被静默丢弃：`briefing --notify` 的正文通道与 daemon 健康告警通道均接住 `notify()` 的 `(ok, raw)` 返回值，失败时写一条 `runtime_log` WARN 并在 stderr 给出可见提示与权限排查指引，两条通道的失败可区分。此前通知权限被撤销或 osascript 报错时命令仍以 0 退出，且 daemon 健康告警本身正是经该路径推送，等于告警通道会静默失效。
- `run_applescript` 补齐 `FileNotFoundError` 与 `OSError` 捕获，返回 `(False, "osascript unavailable: ...")` 而非抛出未包装异常，与同库 `apple/calendar.py`、`apple/clock.py` 的处理口径一致，符合 `docs/non-macos.md` 承诺的非 macOS 可安全评估。
- 修复 Apple Reminder 已从未完成列表消失、但没有可匹配 `completionDate` 时被误判为已完成的问题；缺失项现在继续保留为未完成，只有明确匹配 Apple 完成记录的 action 才进入完成候选。
- 修复失败可见性报告把已经过去的 Calendar Event 当成逾期待办的问题；Calendar Event 不再进入 `pending_overdue`。
- 修复文档审计维护 action 只按目标日期去重的问题；已有未关闭维护 action 会跨日期复用，避免历史维护债重复生成。
- 修复 `nudge dogfood weekly --save --json` 在 JSON 输出时提前返回、导致 Markdown 周报未保存的问题；现在 `--save` 和 `--export-json` 的副作用会先执行，再输出 JSON。
- `load_config()` 现在尊重 `NUDGE_CONFIG` 环境变量；根命令阶段初始化 Brain/LLM 时会读取同一份私有配置，避免 `doctor --config` 已通过但 `review weekly --adapt` 仍落到默认配置或错误环境 key。
- agent dry-run confirmation secret 读取时会拒绝空文件；若首次创建在写入前崩溃残留 0 字节文件，下次会以同目录临时文件 + `os.replace` 原子重建非空 secret，并保持 `0600` 权限，避免空 HMAC 密钥。
- Skills dry-run 在 `preferred_days` 少于 `sessions_per_week` 时，会把同日多节 session 从首选时间起按前一节结束时间顺延，不再生成同日同一时刻重叠动作；Reminder 输出同步使用错开的 due date。
- `ErrorReport.render()` 现在只负责纯文本格式化，不再隐式写 runtime JSONL 日志，避免测试、预览或重复渲染时产生额外落盘副作用。
- `resolve_state_dir()` 在缺少 `NUDGE_STATE_DIR` 和 `[state].dir` 时改为 fail-closed 报错，不再静默回退到源码树 `.nudge/` 或 XDG 默认目录，避免 stale / 空 SQLite 被误当作权威状态库。
- `all-due` EventKit 读取改用严格、无损的结构化 JSON；标题和列表名中的前后空格、tab 与换行不再被传输层改写，任何畸形输出或字段都会使整次查询失败，避免丢弃异常行后把重复 Reminder 误判为唯一候选。其它 EventKit 读取模式继续兼容原 TSV 输出。
- Reminder 列表回填的 immutable 只读快照和未初始化备份现在也拒绝非空 SQLite rollback journal，并在关键读取/备份边界复核数据库、WAL、SHM 与 journal 身份；未初始化备份以 `mode=ro&immutable=1` 打开源库，避免隐式 recovery。
- 修复结构化反馈访谈的复核问题：家庭列表及常见付款/出行标题现在保守进入高风险组；10 秒调用显式关闭 provider SDK 内建重试；最终确认页展示完整 GPT 答案与风险/Reminder/睡眠派生上下文；选择题拒绝 0、负数及越界编号；非法最终 payload 使用稳定 schema 错误且整批零写入。
- 隔离 pytest 与项目验证的可变状态：测试模块导入前以及 `scripts/verify.sh` 全流程都会把 `NUDGE_STATE_DIR` 指向退出后清理的临时目录，避免继承用户主状态路径后写入测试 action、日志或 evaluation。
- 修复指定某个 Reminders 列表同步或执行 ID backfill 时，已知属于其它列表的本地 action 仍会进入当前列表候选的问题；睡眠派生完成也改为使用每条 action 自己保存的目标列表。升级前未记录列表的旧 action 仍保持兼容，但必须命中明确的 Apple 完成记录；dry-run / apply 均不再把“目标列表中不存在”当作完成证据。
- 修复 `nudge doctor` 读取 `[reminders].sync_lists` 时把整个数组当作单个列表名而触发 `unhashable type: list` 的问题；doctor 现会展平、去重并同时保留按用途配置的单列表。

## [0.5.1] - 2026-07-05

### Added

- 新增 Skills runtime 接线：`skills start/status/adapt` 可创建本地 plan instance、materialize week actions，并通过 SQLite 追踪进度。
- `trainer plan/status` 默认统一到内置 `strength-basics-12w` Skill runtime；旧 LLM 周计划保留为 `trainer plan --legacy-llm`。
- `nudge log --metric key=value` 支持记录数值/结构化指标，供 Skills adaptation 使用。
- 新增 MCP/agent 可选本地 token 认证：`[security.local_auth]` 可保护 `agent apply/status`、MCP `apply_apple_actions/report_action_status` 与 daemon 队列执行路径。
- 新增开源基础设施：`CONTRIBUTING.md`、`SECURITY.md`、`CODE_OF_CONDUCT.md`、GitHub Actions verify workflow、issue/PR 模板。
- 新增文档：命令参考、配置参考、架构与数据流文档、LLM provider 选择指南、非 macOS 评估指南、示例库、PyPI 发布 checklist。
- 新增示例：自然语言 dry-run、agent apply 请求、MCP JSON-RPC 调用、自定义 Skill YAML 模板。
- `nudge schedule` 支持按时长过滤空档、JSON 输出，以及显式 `--book --slot` 创建 Calendar event。
- 新增安全/回归测试：LLM JSON fence 解析、Health XML 安全与每日汇总校验、local auth、SQLite 初始化/迁移、AppleScript escape 契约、Reminder AppleScript fallback 同名安全、Skills JSONLogic 规则校验。
- 新增离线 packaging 检查脚本，构建并检查 wheel/sdist 是否包含 Swift/YAML 包数据，且不包含 tests、私有配置、本地数据库或 Health export。

### Changed

- LLM JSON 解析支持 fenced JSON、前后说明文字，以及正文内首个 JSON object/list 提取。
- SQLite 状态层按 `DB_PATH` 缓存 schema 初始化，并为 actions 常用查询列添加索引。
- 睡眠 action 完成后的后续睡眠提醒 auto-skip 改为同一 SQLite 连接/事务内批量更新，避免逐条重新打开写连接。
- legacy `state.json` 迁移改为事务写入；提交成功后再归档，归档失败会记录 `archive_pending` 并在下次初始化重试。
- `config.example.toml` 补齐公开安全的脱敏示例，覆盖 `[family]`、`[user]`、`[calendars]`、`[reminders]` 与 `[security.local_auth]`。
- README 增加命令、配置、架构、示例入口、Capability Map,并区分当前源码安装与未来 PyPI/pipx 安装路径。
- Health 每日汇总解析会跳过负值、明显异常值与未知单位,并对同一导出内完全重复的 XML Record 按稳定 key 去重。
- Skills JSONLogic validation 会校验 `missing` / `missing_some` 的危险路径与参数形状,避免 schema 校验通过但运行时才失败。
- 默认状态目录与配置文件不再以包安装目录为锚:未显式配置时状态库默认落 `$XDG_DATA_HOME/nudge`(回退 `~/.local/share/nudge`),配置默认搜索源码树 `config.toml` 后回退 `$XDG_CONFIG_HOME/nudge/config.toml`;已存在的源码树 `.nudge` 目录仍沿用(向后兼容,不迁移既有数据)。修正 pip/pipx 安装后可能把 SQLite 写进 `site-packages` 的问题。
- `pyproject.toml` 增加 `classifiers` 与 `[project.urls]`(Homepage/Repository/Issues/Changelog),完善 PyPI 项目页元数据;本地已通过 `twine check` 与干净 venv 的 wheel 安装预演(尚未上传 TestPyPI/正式 PyPI)。
- CLI JSON 序列化去重:`error_to_json`、`action_summary`、`scheduled_at` 三个共享 helper 统一到 `nudge/json_contract.py` 作单一契约源,`do`/`agent`/`mcp` 不再各自维护副本(纯内部重构,输出契约不变)。

### Fixed

- 修复 MCP 可选本地认证在收到非 ASCII `auth_token` 时抛 `TypeError` 打崩 stdio 服务的问题(`hmac.compare_digest` 改按 bytes 比较,仍恒定时间);MCP 主循环现对单条请求的意外异常做隔离,返回 JSON-RPC internal error 而非中断整个服务。
- Health JSON 导入路径对 weight/body_fat 补上与 XML 路径一致的范围校验(体重 1.0–500.0 kg、体脂 0.0–100.0 %),越界值丢弃而非写入 `health_daily_summary`,消除 JSON 与 XML 导入的数据质量差异。
- `docs/non-macos.md` 的 `skills dry-run` 示例补上必需的 `--context`,并新增 `examples/skills/context.example.json`,使非 macOS/CI 用户照抄即可跑通。
- 修复 `test_verify_script` 在存在 `.venv` 时递归自调用导致超时的缺陷:显式经 `NUDGE_PYTHON` 指定测试解释器。

### Security

- Apple Health XML 解析改用 `defusedxml`，并增加 XML entry size 上限，降低实体膨胀/超大输入风险。
- agent dry-run confirmation secret 改为 `O_CREAT|O_EXCL` 原子创建，创建权限为 `0600`，并发创建输掉时读取已有 secret，不覆盖。
- AppleScript `escape` 的当前防注入契约已通过离线测试固定；Notes 正文路径确认先 HTML 化，不直接把原始多行正文交给 `escape`。

### Notes

- 真实 Apple 写入仍需要 macOS 和相应 App 权限；非 Mac 用户可使用文档审计、JSON/YAML 示例、纯逻辑测试和 dry-run/解析-only 路径评估项目。
- 本版本已完成 PyPI 发布准备文档与本地 packaging 验证入口，但仍没有发布到 PyPI/Homebrew；安装路径仍以源码仓库和本地 bootstrap 脚本为主。

## [0.5.0 and earlier]

- 公开仓库初始 runtime 基线：CLI、Apple adapters、SQLite state、daemon、MCP wrapper、Health/daily/review/trainer/skills 基础模块。
- 历史变更未完整记录；后续发布从 `0.5.1` 起维护本文件。
