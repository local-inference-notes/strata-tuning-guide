# Qwen4-35B-A3B 调优记录

> **脱敏副本**：花括号是本机路径、会话或导入条目占位符。保留硬件、版本、测试流程和原有实测数值；日志片段只用于说明。

更新日期：2026-12-21（UTC+08）  
范围：Windows 本机 Qwen4-35B-A3B 的选型、Strata 推理、DSH 配置与实际任务验证。硬件：i5-12600KF、RTX A3000 Laptop 12 GB、32 GB RAM。下文 §§1–61 按时间留档；早期章节里的“当前值”只指当时。

## 当前配置速查

截至本次核对，Manager 保留三份独立导入配置，共用端口 **8105**，不能同时启动。下表是**配置指向与最近一次验证**，不是正在运行的进程；核对时未看到 `strata.exe` 进程。

| Manager 导入条目 | 引擎 | 用途与验证状态 |
|---|---|---|
| IQ3_S 补丁版 `{MANAGER_IMPORT_ID}` | Windows CUDA 13 `q4_lite`，0.1.84 本机回移 PR #9521；`STRATA_SPILL_STREAM=1` | 最近完成实测的一套：直连 API A→B→A、DSH 两轮长会话回切均通过；§61。 |
| IQ3_S 原版 `{MANAGER_IMPORT_ID}` | Qwen4 专用 0.1.84 / CUDA 13，无流式补丁开关 | 保留作回退；§57、§61。两个版本都显示 0.1.84，要按进程文件路径区分。 |
| UD-IQ4_XS `{MANAGER_IMPORT_ID}` | 0.1.77 / CUDA 13 | 独立配置，**未切到 SSD 补丁**；§49、§54、§61。 |

- **三份配置共同值**：262,144 上下文、INT8 KV、`--kv-grow`、`--prefill 2048`、`--ple-io direct`、MTP `--spec 3`、4 个 CPU pool worker、显存预留 512 MiB（`user_args` 也有显式覆盖）。IQ3_S 和 IQ4_XS 各自保留匹配的预测头。三份 JSON 的 `reasoning_budget_tokens` 均为 24,576；这是配置值，不拿它代替每轮实际推理日志。
- **快照**：1,024 MiB RAM、8 槽、8,192 MiB SSD 总池。补丁版启用大快照直写 SSD，未启用 `--conversation-spill-persist`。跨引擎重启后接续、满 256K 快照恢复、4 GiB RAM 快照池均未做本机对照；没有为了更新本文改动配置。
- **Manager 配置位置**：实际读取 `%APPDATA%\io.strata.manager\imports\<条目>\config.json`，不是任意一份源 JSON。补丁版源文件是 `control\IQ3_S-1.84-SSD-Patch.json`，引擎实体仍在 `scratch\spill-stream-pr9521\out-cuda13-q4lite` 下；正在用时别把该目录当临时构建清掉。回退时停补丁条目，再启动原版 IQ3_S；见 §61.3。
- **历史模型**：UD-Q4_K_XL 已于 12 月 8 日弃用并清理（§29）；Balanced `.strata` 的专家交换另见上游 issue #8136，不与本记录这三条配置混用。

## 调优综述

| 问题 | 实测结果与结论 | 证据 |
|---|---|---|
| **从 Q4_K_XL 换到 IQ4_XS，再换 IQ3_S，有多大收益？** | 初次换到 IQ4_XS 后，历史长输出中位约 69.9 → 75.3 tok/s，专家 Arena 19.92 → 16.25 GiB。IQ3_S 相比 IQ4_XS 又把 Arena 降到 12.22 GiB，启动显存专家槽 3,703 → 5,064；20K–80K 两档 decode 中位高约 13–15%，100K–140K 档约 79 tok/s、基本持平。不同历史会话、任务及预测头会影响结果，不能当成纯量化 A/B，也没有据此认定输出质量等价。 | §§18、29、56 |
| **为何保留 MTP spec 3 和 INT8 KV？** | IQ4_XS 的 12K/32K 冷请求中，MTP3 为 85.4/86.5 tok/s；DFlash2 spec 6 虽接受率更高，却未拿到更高 decode。这个对照是特定长文任务，不代表代码或工具调用普遍如此。INT8 是这套 256K 已验证的基线；没做更低 KV 精度的长任务稳定性对照，不把节省显存等同于更好交付。 | §§37–42、56、61 |
| **为什么有时生成很快，任务还是一直在绕？** | 写清验收点比单纯压思考或限制工具更实用。建筑/山景约 6 分钟交付；船闸控制测试通过但右闸门两侧水位仍画反。数学题禁工具的首答虽在 5:49 交付，却仍有漏洞，给提示后才证成。DSH 的 PowerShell 命令错误、SVG 静态转图和动画浏览器验收也分开看。 | §§31–32、50、59–60 |
| **压缩点到底在哪？** | **Standard 已实测**：普通输出上限 49,152、安全余量 16,384，256K 下配置门槛 196,608（75%）；实测从 193,964 跨到 198,432（75.7%）后触发，压完 113,171。**Antigravity** 的原门槛为 56.25%，IQ3_S 路由已改至 75% 并校验阈值函数；未独立复测长会话触发。输出预算、思考预算和摘要预算不是同一个开关。 | §§26、30、55、58 |
| **切窗口冷读修到哪一步？** | 1 GiB RAM 筛掉大快照时，原引擎不会因为还有 8 GiB SSD 池就直接写盘。IQ3_S 补丁开关对照（111,021 输入）：原版 **63.734 s / 0 复用**、补丁关 **63.266 s / 0**、补丁开 **2.875 s / 111,017 复用、4 新读**（首 token）。DSH 实际回切 188K：SSD 文件 2,441 MiB，**188,128 复用、14 新读、4.443 s**（引擎恢复加预填，不是 UI 首 token）。代价是切走时先写盘，恢复也要有 RAM 余量。此项不改变 decode、DSH 摘要或 Windows 换页。 | §61；[上游实测反馈](https://github.com/Niko1221/Strata/pull/9521) |

定位问题时先看现象：**同窗口突然冷读**查是否有标题/侧请求（历史案例 §19）；**窗口占用异常**查 DSH 实际请求头和压缩事件（§58）；**切走再切回冷读**查 Strata 的 park、SSD write/read 和复用数（§61）。不要用界面版本号或一个 tok/s 指标替代日志。

## 1. 上一轮日志确认的实际生效配置（本轮修改前）

配置文件：{STRATA_DIR}\strata-qwen4-35b-ud-q4-k-xl-cli.json  
启动脚本：{STRATA_DIR}\start-qwen4-35b-ud-q4-k-xl-local-api.bat  
运行日志：{LOCALAPPDATA}\Strata\install\strata-qwen4-35b-ud-q4-k-xl.log

- Control：0.1.74.1；Q4 GGUF 引擎：0.1.74 CUDA 13，路径位于 Qwen4-35B-A3B-gguf 独立目录。
- 权重路径：trunk40.gguf + strata-pack；PLE 使用 Q4_K_XL 第二分片；专家排序文件为 expert-profile-40x256.bin。
- 上下文：131072；KV：int8；KV 驻留：32768。日志确认每个 QSA 层有 32768/131072 个 KV 单元在显存，K/V 使用约 1.29 GiB 锁定 RAM。
- MTP：开启，sidecar 为 models\Qwen4-35B-A3B-gguf\mtp-rt；实际引擎参数为 --spec 2、--spec-min-p 0.5。sidecar 加载约 928 MiB 显存。
- Vision：开启，由 CPU reader 处理，8 个线程。
- 专家缓存：--expert-cache auto；--expert-profile 指向 expert-profile-40x256.bin。
- Prefill：2048；显存预留：768 MiB。
- 专家 RAM 余量：STRATA_RESIDENT_HEADROOM_GIB=1。
- CPU 调度：--pool-affinity measure；没有显式 --pool-workers。引擎自动选择 P 核，实际为 5 个 pool worker。当前 125B 配置同样没有显式 --pool-workers，因此两者都是让引擎自动选择。
- 异步专家交换：--adapt-async 1 已生效；本次自动策略为每 2 个窗口一轮、每轮最多 192 次交换。配置没有显式设 --adapt-every、--adapt-swaps、--adapt-decay。
- 配置没有显式 --resident-budget-gib 或 --mmap-experts。RAM 专家预算由引擎自动计算；完整 Arena 申请失败时，引擎自动回退到文件读取路径。

## 2. 已改动项目、原因与结果

| 项目 | 修改前 | 当前值 | 修改原因与实际结果 |
|---|---|---|---|
| 引擎目录 | Qwen4-35B-A3B 通用目录 | Qwen4-35B-A3B-gguf 独立目录，版本仍为 0.1.74 | 按要求把 GGUF 与另一种模型格式的引擎分开；本次日志确认从独立目录启动，未做性能归因测试。 |
| 上下文 | 262144 | 131072 | 按要求以 128K 为本轮配置；KV 单元数和显存使用由此按新配置启动。没有同任务 A/B，不能归因速度变化。 |
| KV 驻留 | 16384 | 32768 | 按要求提高显存驻留 KV 单元；日志确认 32768/131072 单元驻留显存，K/V 约 1.29 GiB 位于锁定 RAM。没有单变量 A/B。 |
| MTP | 配置中无 Qwen4 MTP sidecar | sidecar 开启；spec 从 3 改为 2 | 按要求使用预测头并将预测步数设为 2。首个启动脚本曾把 --mtp on 传给 strata serve，导致参数错误；已移除该无效 CLI 参数，由 JSON 的 qwen4_mtp 配置提供 sidecar。修正后服务成功启动，日志显示 sidecar 已加载且实际 --spec 2。 |
| 启动脚本提示文字 | 显示 spec 3 | 已同步为 spec 2 | 只是让窗口提示与实际参数一致，不改变引擎行为。 |
| 专家 RAM 余量 | 未设置 | STRATA_RESIDENT_HEADROOM_GIB=1 | 按要求设置为 1 GiB。日志的自动预算计算为 14.49 - 1.00 - 0.25 = 13.24 GiB，证明该值生效；但仍未达到完整 Arena 的内存门槛。 |
| CPU/交换调度 | 无显式 pool-affinity 与 adapt-async | measure、adapt-async 1 | 按性能调优方向启用。日志显示 affinity 测量后选择 P 核、5 个工作线程；异步交换已启用。尚无同任务对照，不能说它提高了多少速度。 |
| 模型标识 | 名称带 -abliterated 后缀 | qwen4-35b-a3b-ud-q4_k_xl | 统一运行配置中的模型标识；不属于推理性能参数。 |

以下项目本轮保留，未改：--expert-cache auto、--expert-profile、--prefill 2048、--vram-reserve-mib 768、--kv int8、Vision。外部案例中提到的 --adapt-every 1 / --adapt-swaps 40 / --adapt-decay 0.96 尚未写入本机配置。

## 3. 最近两轮任务结果

本次引擎启动时间：2026-12-06 03:01:34。以下为同一服务的两条请求日志：

| 任务 | Prompt | 输出 | MTP 草稿接受统计 |
|---|---:|---:|---:|
| 短任务 | 25 tokens，读取 0.748 秒，33.4 tok/s | 131 tokens，3.129 秒，41.9 tok/s | 51/62 |
| 长任务 | 96 tokens，其中复用 21、新读 75；读取 1.596 秒，47.0 tok/s | 2596 tokens，43.093 秒，60.2 tok/s | 1294/1465 |

这两轮的 prompt 只有 25 和 96 tokens，不是长提示词 prefill 基准。两轮结果能确认服务和 MTP 正常工作，但没有修改前同任务数据，不能把速度变化归因于某一项配置。

## 4. 专家驻留与 SSD 读取现状

本次没有实现专家全驻留：

- 完整专家 Arena 需要 19.92 GiB RAM；等待后可用量为 14.01 GiB，短缺 5.91 GiB，因此引擎自动回退到文件读取路径。
- 回退后，自动 RAM 专家预算为 13.24 GiB；日志称其中 13.24 GiB 专家在 RAM，GPU 专家缓存为 2744 槽、约 5.34 GiB。
- 2048-token prefill 的借用区有 467 个槽位未在 RAM 保留副本，日志警告这些专家会在每个 prompt chunk 从 SSD 读取。
- 第一轮后累计读取 1800 个文件 blob、7476.0 MB；第二轮后累计 13587 个 blob、19508.6 MB。该计数是引擎累计文件读取量，重复读取会重复计入，不等于独立权重文件大小。
- 页面锁定申请被系统拒绝；引擎转用 pageable RAM，并以 working-set minimum + VirtualLock 保持 13557 MiB。不能把这次的“resident RAM”理解为完整专家 Arena 成功分配。

headroom=1 已生效，但它只参与自动 RAM 副本预算计算，不会强制完整 Arena 成功。19.92 - 14.01 = 5.91 GiB 是完整 Arena 的缺口，不应直接当成“消除所有 SSD 读取必需额外 RAM”的精确数值。

## 5. 外部案例，仅作对照

Strata Issue #7953 报告了同一 UD-Q4_K_XL GGUF 路径在改装 RTX 3070 Ti 16GB、24GB DDR5、128K 上下文下达到 101.47 tok/s，GPU 专家缓存 5066 槽/9.85 GiB，RAM 专家 11.51 GiB，文件读取为 0。该案例关闭 Vision 和 MTP sidecar，并使用 prefill 4096；硬件与本机 12GB A3000 不同，不能直接当成本机目标。它说明 GPU 专家缓存容量可能是关键差异，不能只比较系统 RAM 总量。
来源：https://github.com/Niko1221/Strata/issues/7953

Strata Issue #8059 的 16GB A5000 记录使用 128GB RAM；其高 decode 数字不能直接移植到本机。Turing 的 1/40/0.96 与默认交换策略对照只显示约 1–2 tok/s 差异；A5000 部分没有同机默认策略对照，因此目前不能认定该交换组合会解决本机文件读取。
来源：https://github.com/Niko1221/Strata/issues/8059

## 6. 上一轮结论（本轮修改前）

- 启动参数修正后服务正常启动；实际 MTP sidecar 与 spec 2 生效。
- Headroom 1 生效，异步交换、P 核 affinity 也按日志运行。
- 两轮输出分别为 41.9 和 60.2 tok/s；任务长度、prompt 很短，不能据此作严格性能对比。
- 专家仍有文件层读取，完整 RAM Arena 未建立；当前 13.24 GiB RAM 专家预算和 2744 个 GPU 专家槽不足以覆盖日志指出的提示词借用区。
- 尚未验证 --prefill 4096 或 1/40/0.96 对本机的收益；本轮没有应用这些外部建议。
- 记录依据为当前 JSON、启动 BAT、2026-12-06 03:01:34 后的本机引擎日志及上述公开 Issue。没有进行修改前后的严格 A/B。

## 7. 2026-12-06 配置调整（等待下一轮启动确认）

本轮按用户指定直接更新配置文件和启动窗口提示；没有备份、没有启动模型，也没有进行性能测试。第 1–6 节及其日志数值仍描述修改前的 2026-12-06 03:01 运行，不代表本次新配置已经被引擎加载。

| 项目 | 修改前 | 配置文件现值 | 目的 / 状态 |
|---|---|---|---|
| Prefill Borrow | 默认开启 | --no-prefill-borrow | 关闭 Prefill 借用槽位，针对上轮日志中 467 个未保留 RAM 副本的借用槽；是否减少文件层读取，待下轮日志确认。 |
| MTP spec | 2 | 3 | 采用当前 Qwen4 NVIDIA 参数规则给出的默认深度；A3000 上收益未实测。sidecar 路径和其他 MTP 设置保持不变。 |
| VRAM Reserve | 768 MiB | 512 MiB | 给 GPU 专家缓存更多显存空间；是否改变实际专家槽位，待启动日志确认。 |
| Agent 专家学习档案 | 未启用 | expert_profile_save = expert-profile-agent-learned.bin；每 10 分钟保存 | 使用单独的 Agent 工作负载档案。相对路径按 JSON 的 cwd 解析，实际目标为 {STRATA_DIR}\control\expert-profile-agent-learned.bin；同模型的后续启动会优先从匹配的学习档案开始。文件需在引擎运行并保存后才会生成。 |

继续保持不变：--expert-cache auto、--prefill 2048、--max-context 131072、--kv int8、--kv-resident 32768、现有 --expert-profile、STRATA_RESIDENT_HEADROOM_GIB=1、--adapt-async 1、Vision CPU reader 8 线程及此前自适应交换默认值。没有新增或修改 STRATA_ARENA_RAM_FALLBACK。

静态核对：JSON 语法有效；配置仍指向 {MODELS_DIR}\Qwen4-35B-A3B-gguf\engine\0.1.74-windows-x86_64-cuda-cuda13\strata.exe。尚未启动引擎，因此 --no-prefill-borrow、--spec 3、512 MiB 预留及学习档案保存行为的运行时生效状态均待下一轮启动日志确认。BAT 的状态提示已同步为 MTP spec 3。
## 8. 本轮启动与任务日志结果（2026-12-06 03:58 起）

本节记录配置调整后的首次实际运行。只追加日志观测结果，没有改动配置，也没有创建备份。

### 启动参数与专家驻留

- 启动命令确认包含 --no-prefill-borrow、--prefill 2048、--vram-reserve-mib 512、--kv int8、--max-context 131072、--kv-resident 32768、现有 --expert-profile、--expert-profile-save expert-profile-agent-learned.bin、--expert-profile-save-every 10、--mtp <sidecar>、--spec 3 和 --spec-min-p 0.5；实际引擎仍是 GGUF 专用目录里的 strata.exe。
- --no-prefill-borrow 已在实际日志中体现：提示词路径自行分配缓冲区，没有再借用上一轮的 467 个缓存槽。
- 完整专家 Arena 需要 19.92 GiB；等待后可用 RAM 16.55 GiB，仍差 3.38 GiB，因此回退到 mmap 专家源。
- GPU 专家缓存为 2030/10240 槽，约 3.95 GiB。RAM 专家副本为 15.72 GiB，页锁申请失败后改用 pageable RAM，并以 working-set minimum + VirtualLock 固定工作集。
- 日志在构建 RAM 副本后仍报告约 4.2 GiB 专家由文件层提供。任务结束时累计有 7340 个文件层 blob 读取、6885.8 MB 文件读取。该累计量包含重复读取，不能等同于独立的未驻留权重总大小。
- 因此，这轮确认关闭 Prefill 借用生效，但专家仍未全驻留；生成过程中确实继续读取 GGUF 文件层。

### 两条请求记录

| 请求 | 输入 / 前缀复用 | 输出 | MTP 草稿接受 |
|---|---|---|---|
| 短请求 | 25 tokens，读取 645 ms，38.7 tok/s | 69 tokens，2066 ms，33.4 tok/s | 24 / 37 |
| 长请求 | 83 tokens，21 reused + 62 read，831 ms，74.6 tok/s | 6494 tokens，114360 ms，56.8 tok/s | 3631 / 5027 |

长请求 MTP 接受数约为 72.2%。这是单轮任务观测，不是与旧配置同提示词的受控对照；不能据此断言 Spec 3 或关闭 Prefill Borrow 带来了多少速度变化。两条输入都很短，不能作为长上下文 Prefill 基准。

### 本轮结论

新参数均已进入引擎命令，且关闭 Prefill 借用在运行日志中得到确认。文件层专家读取问题仍存在：完整 Arena RAM 缺 3.38 GiB，启动时报告约 4.2 GiB 文件层专家，任务后累计文件读取达到 6885.8 MB。长请求 Decode 为 56.8 tok/s；后续如需评估新配置的速度收益，应与相同任务的旧记录谨慎比较，当前记录不作因果归因。

## 9. 2026-12-06 04:39 启动：专家 Arena 成功与最近两条请求

本节补记 04:39:15 的启动与随后四条请求。只追加日志观测，没有改动配置。

### 启动与驻留

- 启动时内存基线 8.1 GiB，可用 23.7 GiB；完整专家 Arena 19.92 GiB 加载成功（1.92 GiB/s），没有回退 mmap。
- Arena 页锁：整块 cudaHostRegister 失败（out of memory）；26 个分片 pin 12 GiB，另有 7870 MiB 通过 working-set minimum + VirtualLock；大页申请被拒（error 1314），使用 4 KB 页。
- 实际加载的专家档案为 expert-profile-agent-learned.bin（10240 对）。serve 在档案形状匹配时会用学习档案替换配置里的 --expert-profile，因此 JSON 中仍写 40x256 也会加载学习档案。
- GPU 专家缓存 2160/10240 槽（21.1%），4.20 GiB；全部加载后 VRAM 余量 1022 MiB。
- CPU pool：--pool-affinity measure 选择 p-cores，5 workers，tasks/phase 18。
- 专家全部来自 RAM，没有文件层读取；自适应层标记为 (arena, copy-in only)，单轮 36.2–53.6 ms，明显低于 mmap 模式的 130+ ms。

### 四条请求

| # | prompt / 输出 | decode | MTP 接受 | GPU 命中 |
|---|---|---|---|---|
| 1 | 25 / 187 tokens | 57.8 tok/s | 92/117 = 78.6% | 72.3% |
| 2 | 110 / 3397 tokens | 71.2 tok/s | 2031/2682 = 75.7% | 82.0% |
| 3 | 25 / 167 tokens | 57.4 tok/s | 84/108 = 77.8% | 72.0% |
| 4 | 79 / 3107 tokens | 69.9 tok/s | 1880/2348 = 80.1% | 81.2% |

- 第 3、4 条为“最近两条”，第 1、2 条同轮对照。
- 短请求的 57 tok/s 含 436 ms 窗口预热；167 token 扣掉预热约 67.6 tok/s，与长请求同一水平。短请求命中率只有 72%，是自适应缓存未热身，不是稳态能力。
- 自适应交换的“轮数/次数”是进程累计值（47 → 730 → 772 → 1385），不是单请求计数，不能按单请求解读。

### 与 03:58 轮对比

- 两轮 flags 基本相同（--no-prefill-borrow、reserve 512、spec 3、--adapt-async 1 都在），差别是 Arena 成功、学习档案、pool 选择 p-cores。
- 长请求 56.8 → 69.9–71.2 tok/s（+23%～25%）。
- 主要差异来自 Arena：文件层 4.2 GiB → 0，交换单轮 138 ms → 36.6 ms；GPU 缓存仅 2030 → 2160 槽，不是主因。
- 本轮不是受控 A/B：任务长度、pool 选择、学习档案同时变化，不能把 23% 全部归因于 Arena；但方向与 125B 全驻留（+19.7%）一致。

## 10. 2026-12-06 04:50 配置调整：删除 --no-prefill-borrow 与 --adapt-async

按用户要求只改这两项，没有启动服务，也没有运行模型。

| 项目 | 修改前 | 现值 | 原因 / 待验证 |
|---|---|---|---|
| Prefill 借用 | --no-prefill-borrow（关闭） | 删除该参数，恢复默认借用 | 04:39 轮 post-cache 实际仍占 1527 MiB，缓存只有 2160 槽；删掉后预计回到约 2744–2900 槽，目标 +3%～5%。 |
| 异步自适应交换 | --adapt-async 1 | 删除该参数 | 日志两行确认：STRATA_ADAPT_FETCH=2 未启用、adaptive overlap 关闭。删掉后恢复这张 sm_86/≤16 GiB 卡的默认 ADAPT_FETCH 与 overlap，登记表实测 decode +4%～43%。 |

- 备份：{STRATA_DIR}\strata-qwen4-35b-ud-q4-k-xl-cli.json.before-drop-borrow-adaptasync-20261206-0450.bak
- 保持不变：--prefill 2048、--vram-reserve-mib 512、--kv int8、--max-context 131072、--kv-resident 32768、--vision、--pool-affinity measure、--expert-profile 40x256（serve 会自动切换到学习档案）、expert_profile_save、expert_profile_save_every 10、STRATA_RESIDENT_HEADROOM_GIB=1。
- args 中的 --spec 2 会被顶层 qwen4_mtp_spec=3 覆盖，04:39 实际命令为 --spec 3；本轮没有改这个键，也没有改 --spec-min-p 0.5。
- 本轮没有加入 --adapt-every 1 / --adapt-swaps 40 / --adapt-decay 0.96；如果 ADAPT_FETCH/overlap 的收益不明显，下一轮再单独试这组。
- 静态校验：JSON 有效，args 27 项，--no-prefill-borrow 与 --adapt-async 均不存在；未启动引擎，运行时生效状态待下次启动日志确认。

### 下次启动核对

- 启动日志不再出现 "not enough RAM for the expert arena"，Arena 仍为 19.92 GiB。
- 出现 "the prompt path borrows N CUDA0 cache slots"，不再出现 "allocates its own buffers"。
- expert cache 槽位应从 2160 提升到约 2744–2900。
- 不再出现 "STRATA_ADAPT_FETCH=2 ... is not used in this run (--adapt-async)"；adaptive overlap 不应再报 "off: not with --adapt-async"。
- 同 prompt、同长度、temp 0、3 次取中位；长请求目标 75–80 tok/s。若低于 69.9，用备份回滚并单独复测。

## 11. 2026-12-06 04:51 启动：两项改动后的首次实测

本节记录第 10 节两项改动后的首次实际启动与两条请求。只追加日志观测，没有改动配置。

### 启动核对（对第 10 节清单）

| 核对项 | 结果 |
|---|---|
| Arena | 19.92 GiB 加载成功（1.93 GiB/s），未回退 mmap |
| 启动内存 | 基线 8.9 GiB，可用 22.9 GiB |
| Prefill 借用 | `the prompt path borrows 540 CUDA0 cache slots (1.04 GiB)`，不再自建 buffer |
| GPU 缓存 | **2927/10240 槽（28.6%）**，5.69 GiB |
| ADAPT_FETCH | 已启用：`STRATA_ADAPT_FETCH=2: the PCIe share takes each layer's most-routed misses...` |
| adaptive overlap | 仍关闭：`off: not with STRATA_ADAPT_LAG / STRATA_ADAPT_NOWAIT`；这张卡两个默认值所致，与 --adapt-async 无关 |
| 文件层 | 无 `expert tiers` / `files N blobs` 行；Arena 全驻留，**专家 0 文件层** |
| VRAM 余量 | 加载后 604 MiB；请求开始时 473 MiB |

- 页锁与上轮一致：整块 cudaHostRegister 失败，26 个分片 pin 12 GiB，7870 MiB 走 VirtualLock，4 KB 页。
- PLE 表仍直接读 SSD（`PLE direct read probe: 100813 rows/s`），它不是专家；32GB 无法与 19.92 GiB Arena 同时驻留。
- 会话缓存仍 off（仅 1.6 GiB 空闲）。

### 两条请求

| 请求 | prompt / 输出 | decode | MTP 接受 | GPU 命中 | PCIe 补读 | KV 命中 |
|---|---|---|---|---|---|---|
| 短任务 | 25 / 156 tokens | 62.2 tok/s | 76/98 = 77.6% | 82.0% | 2.5% | 99.03% |
| 长任务 | 89 / 4871 tokens | **73.0 tok/s** | 2721/3366 = 80.8% | **87.5%** | 1.3% | 99.95% |

- 短请求含 311 ms 窗口预热；扣掉后 156 token 约 71.1 tok/s，与长请求同一水平。
- 长请求 4871 token 是本轮最可信样本。

### 与 04:39 轮对比

| 指标 | 04:39（2160 槽） | 04:51（2927 槽） | 变化 |
|---|---|---|---|
| GPU 缓存 | 2160（21.1%） | 2927（28.6%） | +767 槽，+35% |
| 短请求命中 | 72.3 / 72.0% | 82.0% | +10 pp |
| 长请求命中 | 82.0 / 81.2% | 87.5% | +5.5～6.3 pp |
| 短请求 decode | 57.8 / 57.4 | 62.2 | +8% |
| 长请求 decode | 71.2 / 69.9 | 73.0 | +2.5%～4.4% |

- 两项改动均生效。命中率提升 5.5～10 个百分点，但速度只涨 3%，原因是 CPU 专家路径已经很快：`the CPU pool takes 60 us per missed expert (34.6 GB/s of expert bytes)`，高于 PCIe 的 24.5 GB/s，pcie_frac 因此降到 0.30。新增的 767 个 GPU 槽主要省 CPU 计算时间，边际收益递减。
- 两轮任务长度不同，不是严格 A/B；缓存槽位与命中率的变化是机械可核对的，tok/s 差值只作方向参考。

### 本轮结论

- 专家 0 文件层，73.0 tok/s 为当前最高长请求记录（03:58 的 56.8 → +28.5%）。
- VRAM 473 MiB 低于引擎 1024 MiB 警告线，但 decode 正常，按日志建议暂不调整 reserve；服务运行期间避免 GPU 加速程序，若掉速再把 --vram-reserve-mib 提到 640–1088。
- 下一步可选：--spec-min-p 0.55（接受率 80.8% 仍有空间）；STRATA_ROUTE_TAIL_SKIP=7（+13%～16%，答案略变）；换 16GB 卡或 UD-IQ3_XXS 才能稳定 85+。64GB 不提高这里的 tok/s，只解决 PLE 进内存与会话缓存。

## 12. 2026-12-06 05:01 配置调整：MTP spec 3 → 2

- 冲突原因：args 中写的是 `--spec 2`，顶层 `qwen4_mtp_spec` 是 3。serve 会剥掉 args 里的 `--spec`，按顶层键重建，所以 03:58、04:39、04:51 三次实际命令都是 `--spec 3`；只看 JSON 的 args 会误判。
- 本轮修改：`qwen4_mtp_spec` 3 → 2；args 的 `--spec 2` 保持不变；启动窗口提示由 spec 3 同步为 spec 2。两处现在一致。
- 备份：{STRATA_DIR}\strata-qwen4-35b-ud-q4-k-xl-cli.json.before-spec2-20261206-0501.bak
- 未改：`--spec-min-p` 不在 args 中，serve 对 GGUF 构建固定注入 0.5；其余参数、env、学习档案均未动。
- 静态校验：JSON 有效，args 27 项，`--spec` 与 `qwen4_mtp_spec` 均为 2；未启动引擎，运行时生效待下次启动日志确认。
- 对照口径：03:01 的 spec 2 接受率 88.3%（1294/1465），04:51 的 spec 3 接受率 80.8%（2721/3366）。spec 2 每步上限 3 token、spec 3 上限 4，不能只看接受率；要比较 tokens/step 与每秒步数的净结果，目标是不低于 04:51 的 73.0 tok/s。
- 若 spec 2 明显低于 73.0：用备份回滚到 spec 3；若接受率明显上升且 tok/s 持平，再考虑 `--spec-min-p 0.55`。

## 13. 2026-12-06 16:58 启动：接入 agent 客户端后的首个完整轮次

本节记录 spec 2 生效后第一次长时间运行（16:58:39 启动，至 17:47 仍在跑），共 18 条请求。全部数据取自同一次启动，配置未改动。日志行号范围 720–863。

### 启动核对

| 核对项 | 结果 |
|---|---|
| 实际命令 | `--spec 2 --spec-min-p 0.5`；`--no-prefill-borrow` 与 `--adapt-async` 均未出现（第 10 节两项改动保持） |
| 专家 Arena | 全驻留；本轮 18 条请求**无任何 `expert tiers` / `blobs` 行 → 文件层 0** |
| GPU 专家缓存 | 2927/10240 槽（28.6%） |
| ADAPT_FETCH | `STRATA_ADAPT_FETCH=2` 生效 |
| pcie_frac | 0.25（启动 0.40；CPU 池 73 us/专家 = 28.7 GB/s，高于 PCIe 17.5 GB/s，自适应下调） |
| VRAM 余量 | 加载后 603 MiB；请求开始 453 MiB |
| 会话缓存 | 仍 off（空闲 RAM 不足） |
| prefill CPU share | 未启用：`only 2.4 GiB of RAM is free`（需要 0.27 GiB + 3.0 GiB 余量） |

### 冷 prefill 基准

取全日志中 `reuse=0` 且 prompt ≥ 9.5k 的全部 10 个样本：

| prompt | 新读 | 耗时 | 速度 |
|---:|---:|---:|---:|
| 9,526 | 9,526 | 7,487 ms | 1,272.3 tok/s |
| 10,322 | 10,322 | 8,826 ms | 1,169.5 tok/s |
| 22,224 | 22,224 | 16,943 ms | 1,311.7 tok/s |
| 32,720 | 32,720 | 24,992 ms | 1,309.2 tok/s |
| 37,526 | 37,526 | 28,999 ms | 1,294.0 tok/s |
| 38,521 | 38,521 | 29,914 ms | 1,287.7 tok/s |
| 43,821 | 43,821 | 34,035 ms | 1,287.5 tok/s |
| 49,933 | 49,933 | 37,788 ms | 1,321.4 tok/s |
| 50,429 | 50,429 | 38,438 ms | 1,312.0 tok/s |
| 51,216 | 51,216 | 40,332 ms | 1,269.9 tok/s |

- 加权平均：346,238 tokens / 267,754 ms = **1,293 tok/s**，即每 1,000 token 约 **0.77 秒**。
- 9.5k → 51k 几乎不衰减（1,169.5 ~ 1,321.4，全距仅 ±6%）。唯一偏低的是 DSH 首条 10,322（1,169.5），属窗口预热未摊薄。
- 口径：这是**冷** prefill，即前缀完全不命中。它是判断"客户端注入量有多贵"的唯一尺度。

### decode 区间

| 分组 | 样本（tok/s） | 中位 |
|---|---|---|
| 长输出 gen ≥ 2,000 | 56.8 / 60.2 / 64.4 / 67.9 / 69.9 / 71.2 / 71.4 / 73.0 / 73.1 | 69.9 |
| 短输出 gen < 500 | 53.0 ~ 77.5 | 62 |

- 本轮 GPU 专家命中 **74.4% ~ 87.3%**（中位约 80%），KV 命中 **96.87% ~ 99.89%**。
- 第 11 节记的 87.5% 是本轮最高值之一，不是常态。命中率随对话变长而下降是正常现象（路由分散度上升），不是缓存回退——判断回退要看"GPU 槽位数"和"是否出现文件层行"，这两项本轮都正常。

### 结论

- spec 2 未跑输 spec 3：本轮长输出最高 73.1 tok/s，与第 12 节设的 73.0 基线持平，接受率反而更高（MTP 每步上限从 4 降到 3）。第 12 节"若明显低于 73.0 就回滚"的条件未触发。
- 专家 0 文件层在整个轮次内保持成立，包括 46,737 token 的长上下文请求。
- **1,293 tok/s 是这台机器的天花板**，所有关于"客户端注入量"的讨论都可以换算成：每 10k token 注入 ≈ 7.7 秒冷启动。

## 14. 前缀缓存：能力验证与失效归因

### 三组对照探测（05:21–05:23，同一服务）

| prompt 规模 | 冷 prefill | 第二次（复用） | 复用率 |
|---:|---:|---:|---:|
| 382 | 1,037 ms（368 tok/s） | **41 ms** | 99.0% |
| 9,526 | 7,487 ms（1,272 tok/s） | **36 ms** | 100.0% |
| 37,526 | 28,999 ms（1,294 tok/s） | **35 ms** | 100.0% |

- 复用后 prefill 稳定在 35–41 ms，与上下文长度无关。**引擎的前缀缓存本身没有问题。**
- 缓存是逐 token 从第 0 个开始比对的：开头任何一处变化都会让后面全部失效。

### 失效样本（05:02 轮，WorkBuddy 长任务）

| 序号 | prompt | 复用 | 现象 |
|---:|---:|---:|---|
| #7 | 43,516 | 90.6% | 正常增量 |
| #8 | 43,821 | **0%** | 前缀断了，34,035 ms 全冷读 |
| #9 | 38,521 | **0%** | 又断，29,914 ms |
| #10 | 49,933 | **0%** | 又断，37,788 ms |
| #11 | 22,224 | **0%** | 上下文被压缩，49,933 → 22,224（−27,709） |
| #12 | 50,429 | **0%** | 涨回 50k，再次全冷 |

- 归因：**客户端重写历史**。WorkBuddy 在联网任务里触发上下文压缩，把 49,933 砍到 22,224，历史消息被重新生成，前缀逐 token 比对立刻失效。这不是引擎问题。
- 排除项一：**不是 effort 改动**。抓包确认系统提示开头是 `This conversation is powered by qwen4-35b-a3b-ud-q4_k_xl`，全文无 "Reasoning effort" 字样。
- 排除项二：**不是多会话干扰**。`spaces/` 下只有 1 个目录，同一时间只有一个窗口在跑。
- 排除项三：**不是探测请求污染**。05:21–05:23 的 7 个探测请求确实覆盖了 05:21 的前缀，导致 05:25:21 那条冷启动 40 秒——但那是人工测试造成的，与客户端行为无关，已停止测试。
- 反证：DSH 在同一台引擎上复用率稳定 91.6%–100%（见第 15 节），说明引擎对不同客户端一视同仁，差异全在客户端是否重写历史。

### 结论

前缀缓存能不能用，取决于**客户端是否只追加、不改写**。DSH 是纯追加，所以复用率 99%+；WorkBuddy 会压缩改写，所以长任务里反复全冷。选客户端的标准因此很明确：**注入量小 + 只追加**。

## 15. 两个 agent 客户端的注入量对照

| 客户端 | 首次请求 prompt | 相对 WorkBuddy | 工具轮次复用 |
|---|---:|---:|---|
| WorkBuddy（云端 agent） | **32,720** | 100% | 90.6% → 断（压缩） |
| DSH（本地 agent，desktop 0.2.2-rc.2） | **10,322** | **31.5%** | 91.6% → 99.9% 纯追加 |
| webchat（零注入，自建 8200 端口） | 系统提示默认空 | — | 视用户填写而定 |

- DSH 工具轮次样本：`18,753 = 17,178 reused + 1,575 new`，prefill 1,595 ms。纯追加，没有重写。
- 换算成本：WorkBuddy 每条新会话冷启动 32,720 / 1,293 ≈ **25 秒**；DSH 10,322 / 1,293 ≈ **8 秒**。这是注入量差异的直接代价。
- 结论：作为"云端模型的补充"，DSH 的注入量是可接受的；WorkBuddy 的 32k 注入在本地模型上代价过高。

## 16. DSH 接入本地引擎：配置、两处故障与修复

### 配置落点

- provider 定义：`{DSH_DIR}\profiles\desktop\cordis.patch.yml` 的 `llm-pi-ai` 条目
  - `strata-local`：`api: openai-completions`，`baseURL: http://127.0.0.1:8104/v1`，`apiKeyEnv: STRATA_LOCAL_API_KEY`
  - 模型 id `qwen4-35b-a3b-ud-q4_k_xl`，`contextWindow: 131072`
- 默认模型：`agent-default-model` → `provider: strata-local`，`reasoningEffort: medium`
- 密钥：`{DSH_DIR}\.credentials.yaml` → `refs.STRATA_LOCAL_API_KEY`

### 隐患：maxTokens 131064

- 现状 `maxTokens: 131064`，等于整个上下文窗口。
- 引擎的思考预算公式在 `control/serve/server.py:6470`：
  `budget = max_new - min(max(ANSWER_RESERVE_MIN, max_new // 4), max_new // 2)`，`ANSWER_RESERVE_MIN = 512`（`server_parts/base.py:101`）。
- 代入 131064 → `min(max(512, 32766), 65532) = 32766` → **思考预算 98,298 token**。按 65 tok/s 折算约 **25 分钟**，且可能把答案挤掉。
- 建议改为 **8192**（此时预算 8192 − 2048 = 6,144，思考约 95 秒，答案留 2,048）。**尚未修改。**

### 故障一：工具链 ACL 写入失败（已修）

- 报错：`sandbox-local: windows-acl workspace grant failed: Win32Error: SetNamedSecurityInfoW failed (Win32 5): grantWrite(...)`
- 根因：`agent-workspace` 的 DACL 里有孤儿 SID `{WINDOWS_SID}`，无法解析，导致 `SetNamedSecurityInfoW` 返回 5（拒绝访问）。`workspace-write` 沙箱模式每次工具调用都要写 ACL，所以全部失败。
- 修复：备份 SDDL 到 `{DSH_DIR}\acl-backup-agent-workspace-20261206.txt` → `RemoveAccessRuleSpecific()` 删除孤儿 ACE → `Set-Acl` 成功 → 写回验证（加一条测试 ACE 再删，均成功，最终 10 条 ACE）。
- 注意：先前误判为"缺 bash.exe"，实际机器上有 Git Bash，与本次故障无关。

### 故障二：搜索接口 402（已绕过）

- 报错：`Error: DeepSeek API error (HTTP 402): Insufficient Balance (request_id: 8cd60d60-...)`，端点 `https://api.deepseek.com/v1/tools/search`。
- 根因：**当时配置的搜索 API 不可用**，与 Tavily 无关；DSH 只实现了 DeepSeek 一家搜索。
- 处置：安装 `dsh-free-search@0.9.99`（`~/.dsh/profiles/desktop/node_modules/dsh-free-search`），接管 `ctx.web` seam。插件要求运行时 `>=0.2.1-rc.2 <0.4.0-0`，实际 `0.2.2-rc.2`，兼容。
- 插件配置落在 `cordis.patch.yml` 的 `web-search-free` 条目：`provider: bing`，`keyStorage: credentials`，`tavilyBaseUrl: ""`（官方端点），`fallbackOn` 含 `quota/auth/bot-wall/transient/invalid-response`。
- Tavily key 写入 `.credentials.yaml` → `refs.TAVILY_API_KEY`。**实测有效**：直连 `api.tavily.com/search` 返回 200 + 5 条结果（约 2.2 秒）。

### 搜索链路实测（`{STRATA_DIR}\engine-probe.mjs`）

直接调用插件自带引擎模块，绕过 DSH 界面：

| 引擎 | 耗时 | 结果数 | 备注 |
|---|---|---|---|
| bing | 480–575 ms | 5 条 / **间歇 0 条** | 空 SERP，出口 IP 风控；0 条时靠 `invalid-response` 回退 |
| anysearch | 1.2–1.8 s | 稳定 5 条 | 免 key |
| tavily | 2.2–2.5 s | 稳定 5 条 | 用凭据中心的 key |

- 用法：`node engine-probe.mjs "查询词"`，key 从 `.credentials.yaml` 读取，不写死在脚本里。
- 插件**不写日志文件**；唯一持久状态是 `~/.dsh/free-search-cooldowns.json`（当前不存在 = 无引擎冷却）。
- 界面上那条 `429 usage exceeds frequency limit ... switch to the other models` 不是 Tavily 的格式：Tavily 报错必带 `{"detail":{"error":...}}`，无效 key 返回 401，而当时该 key 直连返回 200。判断为其他上游或一次性网关响应，不影响使用——`fallbackOn` 覆盖 `quota`，单引擎 429 会自动跳到下一个。

## 17. 交接给 Codex 的待办

按优先级排列。每项都标了落点，避免重复排查。

| # | 事项 | 落点 | 状态 |
|---|---|---|---|
| 1 | DSH `maxTokens` 131064 → 8192，避免思考预算撑到 98k | `cordis.patch.yml` 的 `strata-local.models[0].maxTokens` | **未做** |
| 2 | 搜索默认引擎 `provider: bing` → `anysearch`（bing 间歇空 SERP） | `cordis.patch.yml` 的 `web-search-free.provider` | **未做** |
| 3 | DSH 工作区大小写不匹配：`workspace.json` 里是 `{LOCAL_LLM_DIR}\test`，磁盘是 `TEST` | `~/.dsh/storages/workspace.json` | **未做**（已用 `agent-workspace` 绕过） |
| 4 | spec 2 的净收益定论 | 需同 prompt、同长度、temp 0、3 次取中位；当前只有"未跑输 73.0"的方向性结论 | 观察中 |
| 5 | `--spec-min-p 0.55`（接受率 80% 仍有空间） | 引擎配置 args | 未做，需第 4 项先定论 |
| 6 | webchat / mini agent 功能扩展（免费搜索、MCP、Markdown 渲染、多会话） | `{STRATA_DIR}\webchat\`、`miniagent\` | 可选 |

### 本轮新建的可复用资产

| 路径 | 用途 |
|---|---|
| `{STRATA_DIR}\webchat\` | 零注入网页客户端，8200 端口，`/api/*` 同源转发到 8104（规避 CORS）。每轮读 `/metrics` 显示真实复用率 |
| `{STRATA_DIR}\miniagent\` | 纯标准库 mini agent，五个工具（run_shell / read_file / write_file / list_files / fetch_url），流式 tool_calls 累积 |
| `{STRATA_DIR}\engine-probe.mjs` | 搜索引擎连通性直测，绕开 DSH 界面 |
| `{STRATA_DIR}\prompt_probe.py` | 8105 端口抓包代理，记录 sys/head200/tools 的 md5 与分段 hash。**已停用**，排查前缀缓存时用过 |

### 关键口径提醒

- 判断速度变化一律看**日志里的 `prompt ... = N reused + M read` 行**，不要看客户端显示的耗时（含排队与网络）。
- 判断缓存是否回退看两项：**GPU 槽位数**（当前 2927）与**是否出现 `expert tiers` / `blobs` 行**（应恒为 0）。命中率百分比会随对话变长自然下降，不能单独作为回退依据。
- 改 JSON 里的 `--spec` 无效：serve 会剥掉 args 中的 `--spec`，按顶层 `qwen4_mtp_spec` 重建。两处必须一起改（第 12 节的坑）。

## 18. 切换到 UD-IQ4_XS 与 256K 上下文（2026-12-07）

### 配置变更

| 项目 | Q4_K_XL | UD-IQ4_XS | 说明 |
|---|---|---|---|
| 模型目录 | `Qwen4-35B-A3B-gguf` | `Qwen4-35B-A3B-abliterated-UD-IQ4_XS` | 独立 pack / trunk / PLE / MTP / expert-profile |
| 配置文件 | `strata-qwen4-35b-ud-q4-k-xl-cli.json` | `strata-qwen4-35b-ud-iq4-xs-cli.json` | 两套互不影响 |
| `--max-context` | 131072 | **262144**（04:26 起） | 03:58 首启时仍是 131072 |
| 会话缓存 | 未设（自动关闭） | `--conversation-cache-mib 1024`、`--conversation-cache-slots 2`、`--conversation-cache-min-tokens 1024` | 05:08 起 |
| 其余参数 | — | 保持不变 | `--prefill 2048`、`--vram-reserve-mib 512`、`--kv int8`、`--kv-resident 32768`、`--spec 2`、Vision CPU |

三次启动：03:58:58（128K，无缓存）、04:26:23（256K，无缓存）、05:08:14（256K，显式缓存）。

### 实测收益（60 条请求，同一日志）

| 指标 | Q4_K_XL | UD-IQ4_XS | 变化 |
|---|---:|---:|---|
| 冷 prefill（加权，new ≥ 9k） | 1,293 tok/s | **1,373 tok/s** | +6.2% |
| 冷 prefill @ 130K | — | 1,323 tok/s（98,167 ms / 129,919 tok） | 不随长度衰减 |
| decode 长输出中位（gen ≥ 2,000） | 69.9 tok/s | **75.3 tok/s** | +7.7% |
| decode 长输出最低值 | 56.8 | **72.9** | 地板抬高 16 |
| decode 全样本（60 条） | — | 中位 71.2，P25–P75 65.7–74.4，最高 84.8 | — |
| 专家 Arena | 19.92 GiB | **16.25 GiB** | −3.67 GiB |
| GPU 专家缓存 | 2927 槽 / 5.69 GiB | **3696 槽 / 5.87 GiB** | +769 槽 |
| 长输出样本 | gen 19,708 → 64.4 | gen 28,924 → **78.5** | 同样 5 分钟量级 |

- 用户判断"IQ4_XS 能力无明显损失、decode 明显提升"与日志一致：prefill 和 decode 同时上涨，不是靠牺牲精度换速度。
- **内存 31G+ → 28.4G 的全部原因**就是 Arena 从 19.92 GiB 降到 16.25 GiB（−3.67 GiB），与观察到的 −3.4 GB 吻合。GPU 缓存反而多占 0.18 GiB，抵消了一部分。
- decode 的改善主要体现在**下限**：Q4_K_XL 长输出最低 56.8，IQ4_XS 最低 72.9。中位只涨 7.7%，但最差情况好了 16 tok/s，体感差异比中位数更明显。

### 256K 的代价

| 后果 | 数据 |
|---|---|
| KV pinned RAM | 1.29 GiB → **2.58 GiB**（`32768 of 262144 cells`，`--kv-resident` 未变） |
| 最长 prompt | 45,814（128K 轮）→ **150,054**（256K 轮） |
| 冷 prefill 最长耗时 | 31,475 ms → **98,167 ms** |

- 客户端按声明的上下文窗口放宽预算，`--max-context 262144` 一改，注入量立刻从 45k 级涨到 130k–150k 级。**130K 注入不是客户端失控，是配置授权的。**
- `--kv-resident 32768` 没跟着涨，所以 87.5% 的 KV 单元要从 RAM 流式读（KV streaming 命中 97.5–98.8%）。

## 19. 每轮冷 prefill 的根因：侧请求挤掉 KV（2026-12-07 05:40 定位）

### 现象

同一窗口连续对话，每轮的第一个请求 `reuse=0`。60 条请求里，**11 条大请求（新增 > 5,000）是全冷**：3 条是新会话首轮（12,655 token，正常），**8 条是侧请求造成的**。

### 机制

每轮大请求之间，都会夹进来一条 **166–409 token 的小请求，输出恒为 51–64 token**。

**来源已定位**：`{DSH_DIR}\profiles\node_modules\@deepseek-ai\dsh-base\cordis.patch.yml` 第 55 行：

```yaml
- id: session-title-llm
  name: '@deepseek-ai/dsh-session-title-first-prompt-llm'
  config:
    targetWords: 5
    targetCjkCharacters: 10
    maxInputBytes: 4096
    maxOutputTokens: 64      # ← 与观测到的输出恒为 64 完全吻合
    timeoutMs: 60000
```

DSH 每新建一个会话，就会用当前模型跑一次会话标题生成，`maxOutputTokens: 64` 把输出卡死在上限。这不是用户输入，是副请求。

引擎只能同时持有一个活跃前缀，所以三步：

1. 标题请求进来 → 引擎把大对话的 KV **停放**成快照：`parked 12888 tokens in 162.3 ms`，快照 364.9 MB。
2. 标题请求跑完 → 它自己的 371 token 太短，不值得停放：`skip parking (371 tokens, below the 1024 minimum)`，直接丢弃。
3. 下一轮大请求进来 → 从快照**恢复**：`restored 12888 tokens (live) in 43.1 ms`，复用 99.8%。

**停放成功时，代价只有约 200 ms，可以接受。停放失败时，大对话的 KV 被直接丢弃，下一轮就是全冷 prefill。**

### 为什么"每轮"都会撞上

**先撤回一个错误推断**：早前写"8 个会话互相挤、slots=2 装不下"是错的。用户侧栏确实有多个旧会话，但测试期间**所有对话都只发生在新窗口**，切到旧窗口只为复制文字。所以不存在"多会话轮流占用"。

引擎侧能确认的事实只有一条：**每次冷 prefill 前面，都插着一条 300–400 token、输出 64 的副请求**，来源是 `session-title-llm`。

触发动作无法从引擎日志判定，两种可能都与数据吻合：

| 可能 | 机制 | 与数据的吻合点 |
|---|---|---|
| (a) 打开/新建会话时生成标题 | `first-prompt` 语义：只摘要会话的第一条人类消息 | 输入 166–409 token，正好是"一条短消息"的量级；用户切旧窗口的动作会命中 |
| (b) 任务变化时重算标题 | 若启用的是 `all-prompts` 变体 | 设置页「随对话更新的标题」的描述就是"主要任务变化时更新" |

两种都由同一个插件发出，**禁用 `session-title-llm` 可以同时消除**，所以不必先分清是 (a) 还是 (b)。

证据：04:26 轮同一条会话连续推进，中间只插了两条副请求，随后就是全冷：

| prompt | 复用 | 说明 |
|---:|---:|---|
| 90,922 | 83,602 | 正常 |
| 110,154 | 93,946 | 正常 |
| 127,897 | 115,113 | 正常 |
| **362** | 0 | ← 副请求 |
| **129,919** | **0** | 全冷，98,167 ms |
| 134,150 | 133,319 | 恢复，99.4% |
| 150,054 | 134,351 | 正常 |
| 151,047 | 151,028 | 正常 |

- 同一个会话连续对话、没有副请求插入时，复用率是 99.2%–100%。
- 一旦副请求插进来，回来就是 `0 reused`。
- 由此推论：`--conversation-cache-slots` 对"单窗口对话"不是瓶颈（同一时刻只有一个被挤出去的会话）；真正的瓶颈是 1 GiB 的 RAM 层装不下大快照。`slots` 只在多会话并行对话时才有意义。
- 待客户端侧确认：DSH 是否在"点开会话"时也会请求标题。引擎日志给不出答案。

### 停放为什么会失败

`--conversation-cache-mib 1024` 是缓存总量上限，但真正的闸门是物理内存准入：

```
conversation cache: skip parking (physical RAM admission; need 536 MiB plus 2560 MiB floor,
3053 MiB available, source meminfo; evicted 0, 0 still parked; short by 43 MiB)
```

- 30,619 token 的对话需要 536 MiB 快照；可用 3,053 MiB；引擎要求 `快照 + 2,560 MiB 安全余量 = 3,096 MiB`。
- **差 43 MiB → 放弃停放 → 下一条 30,619 token 请求全冷，耗时 22,077 ms。**
- 43 MiB 的差距换来 22 秒的等待。这就是"每轮冷 prefill"的真实成本结构。

### 10 次侧请求的成败

| 轮次 | 侧请求 | 大对话 | 结果 |
|---|---:|---:|---|
| 03:58 轮（无缓存） | 308 | 12,923 | **全冷** 9,270 ms |
| 03:58 轮 | 325 | 32,630 | **全冷** 22,684 ms |
| 03:58 轮 | 345 | 43,462 | **全冷** 31,475 ms |
| 04:26 轮（无缓存） | 306 | 13,956 | **全冷** 9,502 ms |
| 04:26 轮 | 323 | 44,625 | **全冷** 31,399 ms |
| 04:26 轮 | 343 | 81,147 | **全冷** 58,707 ms |
| 04:26 轮 | 362 | 129,919 | **全冷** 98,167 ms |
| 05:08 轮（有缓存） | 308 | 12,913 | 停放成功，复用 99.8% |
| 05:08 轮 | 326 | 22,927 | 停放成功，复用 99.9% |
| 05:08 轮 | 346 | 30,619 | **准入差 43 MiB，全冷** 22,077 ms |

- 前两轮根本没开会话缓存（`conversation cache off: not enough free RAM`），侧请求 7 发 7 中，全丢。
- 05:08 轮开了 1 GiB 缓存，救回 2 次。但 1 GiB 装不下大快照：12,888 token = 365 MB，22,906 token = 693 MB，约 **28 KB/token**；按此推算 130K 对话需要 **约 3.6 GB**，永远进不了 1 GiB 的 RAM 缓存。
- 侧请求造成的冷 prefill 累计 **283,281 ms ≈ 4.7 分钟**（8 条，不含新会话首轮）。同期总运行约 1.5 小时，即 **5% 的时间在重复读已经读过的前缀**。

### 修复方案（按杠杆排序）

| 优先级 | 措施 | 效果 | 代价 |
|---|---|---|---|
| 0 | 设置里关掉 **「随对话更新的标题（实验性）」** | 停止"主要任务变化时"重新生成标题，随任务变化反复触发的请求消失 | 零成本，改完重启 DSH 即生效 |
| 1 | 在 `~/.dsh/profiles/desktop/cordis.patch.yml` 加 `- id: session-title-llm` + `disabled: true` | 标题请求彻底消失（连每个新会话那一次也没有）；标题退回 `fallbackMaxWords: 5` 的启发式 | **已执行 05:48**，见下方执行记录 |
| 2 | `--conversation-spill-dir <NVMe 目录>` + `--conversation-spill-mib 8192` | 给会话缓存加 SSD 层，130K 快照（3.6 GB）可以落盘停放；按 2 GB/s 约 2 秒，远好于 98 秒冷读 | **已执行 05:58**，见下方执行记录 |
| 3 | `--conversation-cache-slots` 从 2 提到 8，配合措施 2 | 多会话并行时各占一个槽位，互不挤占 | **已执行 05:58**（默认本来就是 4，之前被设成 2）；单窗口用不到，留 8 无副作用 |
| 4 | `--conversation-cache-min-free-mib 1800`（默认 2560） | 3,053 − 536 = 2,517 > 1,800，43 MiB 那类失败直接消失 | 安全余量变薄，大任务时可能触发 memory guard |
| 5 | `--max-context` 回 131072 | KV pinned 2.58 → 1.29 GiB，快照变小，准入变宽松；同时把注入压回 45k 级 | 失去 256K 长上下文能力 |

- **0 → 1 是递进关系**：0 只是停掉"任务变化时重算"，每个新会话仍有一次；1 才彻底归零。先做 0，观察日志里 300 token / 输出 64 的请求是否还出现。
- **2 才是解决"大快照停不下"的关键**，单窗口也会遇到（副请求仍会把主会话挤出去，只是不再频繁）。**3 只在多会话并行时才有意义**，单窗口用户可以把 slots 留在默认 4。
- 4 是权宜，5 是回退。
- 不建议只调大 `--conversation-cache-mib`：上限不是瓶颈，物理内存准入才是；1 GiB 已经能装两个中等快照。
- 验证方法：改完后看日志里还有没有 300 token 级、输出 64 的请求。没有，就是治好了。

### 执行记录：禁用 session-title-llm（2026-12-07 05:48）

- 落点：`{DSH_DIR}\profiles\desktop\cordis.patch.yml` 末尾追加
  ```yaml
  - id: session-title-llm
    disabled: true
  ```
- 写法依据：`@deepseek-ai/dsh-acp-app/cordis.patch.yml:9` 用的就是同样的 `- id: session-title-llm` + `disabled: true`，说明该 id 可被 patch 层关闭。
- 备份：`cordis.patch.yml.bak-0548`（5,556 字节，与改前一致）。
- 同时用户已关闭设置里的「随对话更新的标题（实验性）」。
- 生效条件：重启 DSH 客户端，引擎不需要动。
- 待验证：重启后日志中是否还有 `prompt ~300 tokens ... 64 generated` 的请求；若仍有，检查是否被其他 bundle 层重新启用。

### 执行记录：会话缓存加 SSD 层 + 槽位 2→8（2026-12-07 05:58）

- 落点：`{STRATA_DIR}\strata-qwen4-35b-ud-iq4-xs-cli.json` 的 `args`，从 31 项增到 35 项：
  ```json
  "--conversation-cache-mib", "1024",
  "--conversation-cache-slots", "8",          // 原为 2（引擎默认是 4）
  "--conversation-spill-dir", "{STRATA_DIR}\\conv-spill",
  "--conversation-spill-mib", "8192",
  ```
- 目录：`{STRATA_DIR}\conv-spill`（已创建）。选 {参考盘_E} 的理由是它是 KIOXIA EXCERIA G2 NVMe，与模型同盘，剩余 168 GB；{参考盘_C} 只剩 40 GB 且是系统盘，{参考盘_F} 是 USB 机械盘。
- 备份：`strata-qwen4-35b-ud-iq4-xs-cli.json.before-spill-20261207-0558.bak`。
- **参数有效性已实测**：`--help` 里没有列出这两个 spill 参数，但用错拼写（`--conversation-spill-dirrr`）会立刻报 `unknown argument`，用正确拼写则通过解析并继续走到模型加载阶段，说明它们是有效但未文档化的隐藏参数。
- 生效标志：重启后日志里原来的 `conversation cache: no SSD tier: no data folder` 应变成 `conversation cache: SSD tier in <dir>, up to 8192 MiB`。
- 待验证：切窗口时是否出现 `parked ... ` 走磁盘、`restored ... in` 的耗时（预期 1–3 秒，对比 98 秒冷读）。
- 未改：`--max-context` 仍为 262144（用户决定先不动），`--conversation-cache-mib` 仍为 1024，`--conversation-cache-min-free-mib` 仍为默认 2560。

### 口径提醒

- `conversation cache off` 与"活动会话内前缀复用"是两件事。关掉缓存时，只要没有别的请求插进来，同一对话的连续轮次仍然 99%+ 复用。**真正的杀手是穿插的侧请求，不是缓存开关本身。**
- 判断是否被侧请求打断：看日志里 `prompt N tokens = 0 reused` 的前一条是不是 ~300 token 的小请求。是，就是本文描述的问题；不是，再查别的原因。

## 20. 内存 28.4 GB 的构成与可压缩空间（2026-12-07 05:55）

### 结论先说

28.4 GB **不是泄漏，也不是"没降到位"**。引擎自己只占 19.2 GiB，剩下 8.3 GiB 是别的程序。真正的痛点是：剩下的可用量（约 3.0 GiB）装不下"快照 + 2560 MiB 安全余量"，所以会话缓存停放失败。

### 构成（05:08 启动日志逐项）

| 项目 | 大小 | 来源行 |
|---|---:|---|
| 引擎启动前系统已用 | **8.3 GiB** | `memory guard: current 8.3 GiB` |
| 专家 Arena | **16.25 GiB** | `loaded 16.25 GiB at 1.89 GiB/s` |
| KV pinned RAM（256K） | **2.58 GiB** | `32768 of 262144 cells ... 2.58 GiB of pinned RAM` |
| token embedding（Q5_K，映射） | 0.33 GiB | `token embedding Q5_K in mapped host memory (333 MiB)` |
| L3 路由表 | 0.04 GiB | `40 MiB of routers in RAM` |
| **引擎合计** | **19.2 GiB** | — |
| **总计** | **27.5 GiB ≈ 28.4 GB** | 与任务管理器读数吻合 |

- 对照 Q4_K_XL：Arena 19.92 GiB，其余项相同 → 合计约 31.2 GiB ≈ 用户记忆中的 31G+。**差值 3.67 GiB 全部来自 Arena，与"模型换小了"一致。**
- 专家文件层仍为 **0**：整份 IQ4_XS 日志没有 `expert tiers` / `blobs` 行，Arena 虽小于 pack 的 18.6 GiB，但那是 pack 含非专家权重，专家本身全驻留。

### 上下文上限只影响 KV 这一项

KV 在启动时按 `--max-context` **预分配**，与对话实际长度无关，所以是一个固定开销：

| `--max-context` | 日志原文 | KV pinned RAM |
|---:|---|---:|
| 131072 | `32768 of 131072 cells per QSA layer in VRAM, the K/V in 1.29 GiB` | **1.29 GiB** |
| 262144 | `32768 of 262144 cells per QSA layer in VRAM, the K/V in 2.58 GiB` | **2.58 GiB** |

四种组合的总账（其余项固定为 embedding 0.33 + 路由 0.04 + 系统基线 8.3）：

| 模型 | 上下文 | Arena | KV | 合计 | 对应观测 |
|---|---:|---:|---:|---:|---|
| Q4_K_XL | 128K | 19.92 | 1.29 | **29.9 GiB** | 31G+（用户记忆） |
| IQ4_XS | 256K | 16.25 | 2.58 | **27.5 GiB** | 28.4 GB（当前） |
| IQ4_XS | 128K | 16.25 | 1.29 | **26.2 GiB** | 预计约 27 GB |

- 两个变化互相独立：**换模型 −3.67 GiB（Arena），上下文 256K→128K −1.29 GiB（KV）**。
- 所以"31G"是旧模型 + 128K 的结果，与上下文无关；降到 128K 也不会回到 31G，而是约 27G。
- KV 是模型无关的：Q4_K_XL 和 IQ4_XS 在 128K 下都是 1.29 GiB（同架构、同 `--kv int8`）。

### 为什么"降不下来"

31.8 GiB 物理内存 − 27.5 GiB 已用 = 4.3 GiB 理论余量，实测 `MemAvailable` 只有 3,053 MiB。差额是内核、压缩内存和瞬时分配。而停放一个大快照的门槛是：

```
快照 + 2560 MiB floor  ≤  MemAvailable
```

| 会话长度 | 日志记录 | 结果 |
|---:|---|---|
| 12,888 token | `snapshot_bytes=364893188`（365 MB） | ✅ 停放 162.3 ms，恢复 43.1 ms |
| 22,906 token | `snapshot_bytes=692881292`（693 MB） | ✅ 停放 176.6 ms，恢复 46.2 ms |
| 30,619 token | `need 536 MiB plus 2560 MiB floor, 3053 MiB available` | ❌ **差 43 MiB** |
| 129,919 token | 按 28 KB/token 推算约 3.6 GB | ❌ 纯 RAM 永远不可能 |

- 前两次成功说明可用量在 3.2 GiB 以上时，中等快照能停；失败那次可用量掉到 3.0 GiB 的瞬时低点。
- 30,619 token 只要 536 MiB，是因为快照复用了已有 KV（`reused_kv_bytes`），不是整份重算。
- 净效果：**可用量在 3.0–3.3 GiB 之间波动，正好卡在中大快照的门槛上**，所以表现成"有时救回来、有时全冷"。

### 能压出多少（按性价比）

| 措施 | 省出 | 副作用 |
|---|---:|---|
| `--max-context` 262144 → 131072 | **1.29 GiB**（KV 2.58 → 1.29） | 失去 256K；顺带把 130K 注入压回 45k 级 |
| 关掉多余窗口/程序（DSH 多开、浏览器标签） | 1–2 GiB | 无 |
| `--conversation-cache-min-free-mib` 2560 → 1800 | 不省内存，闸门降 760 MiB | 安全余量变薄 |
| 提高 `STRATA_RESIDENT_HEADROOM_GIB`（缩小 Arena） | 每 1 GiB 少 1 GiB | **专家开始掉到内存/文件层，decode 掉速，不推荐** |

- 单笔最大且无副作用的是 **max-context 回 128K**：一次拿回 1.29 GiB，30,619 token 那类失败直接消失，同时 130K 注入也不会再出现。
- 但要认清：**任何纯 RAM 方案都装不下 130K 快照**（3.6 GB + 2.56 floor = 6.2 GiB）。130K 场景只有两条路——SSD spill，或者不让它长到 130K。所以 max-context 回 128K 不只是省内存，它同时也是"消灭 130K"的唯一配置手段。

### 观测口径

- 任务管理器的"内存"是 Working Set，含共享页；引擎日志的 `memory guard` 用的是 `MemAvailable`。两者不是同一个采样点，不要把 28.4 GB 直接减出"还剩 3.4 GB 可用"。
- 引擎当前已退出（日志末行 `(exit)`，8104 端口无响应），本节数据取自 05:08 那次运行的启动段。

## 21. CPU 池吃满核心：`--pool-affinity measure` 是抽签（2026-12-07 06:14）

### 现象

换 IQ4_XS 后，引擎一跑起来机器基本做不了别的事。旧 Q4_K_XL 没有这个问题。

### 根因

`--pool-affinity measure` 会在启动时实测 `all` 与 `p-cores` 两种亲和性，选快的那个。但两次测量差在噪声范围内，等于抽签：

| 启动 | all（9 workers） | p-cores（5 workers） | 选中 |
|---|---:|---:|---|
| 03:58 | 5.68 ms | 5.60 ms | p-cores |
| 04:26 | 4.77 ms | 5.13 ms | p-cores |
| 05:08 | 4.86 ms | 5.43 ms | **all** ← 就是这次 |
| （又一次） | 4.53 ms | 5.44 ms | **all** |

差异只有 ±10%，而代价完全不对等：

- `all` → **9 个 worker 占满 10 个物理核**，host 线程还在 0 号核上 drain，等于全机只剩 0 个空闲核
- `p-cores` → 5 个 worker + host，只占 6 个 P 核线程，4 个 E 核全空

本机拓扑：10 物理核 / 16 逻辑核（6 P-core 带超线程 = 12 线程，4 E-core 无超线程）。

### 关键数据：5 个 worker 并不慢

| 配置 | 冷 prefill 实测 |
|---|---|
| 5 workers（p-cores，03:58 / 04:26 轮） | 1,380.6 / 1,394.0 / 1,438.5 / 1,380.8 tok/s |
| 9 workers（all，05:08 轮） | 1,335.5 / 1,386.9 tok/s |

5 个 P 核反而略快——E 核参与专家计算带来的是争用，不是吞吐。所以"关小 CPU 池"在这个模型上没有可测量的性能代价。

### 改动

`strata-qwen4-35b-ud-iq4-xs-cli.json`：

```json
"--pool-affinity", "p-cores",   // 原为 measure
"--pool-workers", "4"           // 新增，默认 0 = 每个物理核一个
```

- 效果：4 个 worker + host 线程都在 P 核上，留出 **1 个 P 核 + 4 个 E 核**给系统和用户程序。
- 备份：`strata-qwen4-35b-ud-iq4-xs-cli.json.before-pool4-20261207-0614.bak`。
- 不再用 `measure`：它是非确定性的，同机同版本能选出两个不同结果，不该作为默认。

### 待验证

- 日志 `9 pool workers on logical processors ...` 应变成 `4 pool workers on ...`。
- 对比冷 prefill 是否仍在 1,300+ tok/s、decode 是否仍在 70+。
- 如果机器仍然卡：`--pool-workers 3`（留 2 个 P 核），或加 `--host-core last` 把 host 线程挪到最后一个物理核。
- 视觉模块另占 8 个 CPU 线程（`strata-vision: ... on the CPU, 8 threads`），只在处理图片时启动；若发图后卡顿，用 `--aux-cpus` 限制。

## 22. 2026-12-07 18:57 配置调整：KV grow + prefill auto + ple-io mmap

### 依据

两个外部参照：

1. **同引擎同模型的 8GB 案例**：`github.com/wiseaser/qwen4-35b-on-8gb-vram-80toks`（RTX 3060 8GB + 32GB RAM，Strata 0.1.74，UD-IQ4_XS）。它报 1483 tok/s prefill @15K、~70 tok/s 日常 decode、6943–7003 MiB 显存峰值。这些数字与本机独立实测（1,373 prefill / 71.2 decode / 2.58 GiB KV @256K）吻合，可信。
2. **本机 125B 项目已验证 kv-grow**：`strata-gyro-gyro-s.log` 有实证 `elastic K/{参考盘_V} 16384 of 131072 cells in VRAM (0.21 of 1.32 GiB); the expert cache (3684 slots) gives the K/V room below slot 589 as the context grows`，随后 `K/V grown to 57344 cells (0.60 GiB)`，专家槽位 3684 → 3282。

### 改动

`strata-qwen4-35b-ud-iq4-xs-cli.json`，args 37 → 38：

| 项目 | 改前 | 改后 | 原因 |
|---|---|---|---|
| `--kv-resident` | 32768 | **删除** | 与 `--kv-grow` 互斥；保留它 = KV streaming，grow 直接被引擎拒绝 |
| `--max-context` | 262144 | **131072** | kv-grow 的上限约 100K token，超过撑不住 |
| `--kv-grow` | 无 | **新增** | K/V 按需进显存，RAM 占用归零 |
| `--prefill` | 2048 | **auto** | 让引擎按空闲显存选分块；8GB 案例的 1483 tok/s 用的就是 auto |
| `--ple-io` | 默认（direct） | **mmap** | 8GB 案例称 Windows 上 direct I/O 会在第一个 prompt 失败；本机未复现，但 mmap 更稳 |

**这三项必须一起改**：`--kv-resident` 在，kv-grow 不生效；max-context 不降，kv-grow 撑不住。125B 的调优记录里有一条失败先例——2026-11-15 先只加 `STRATA_KV_GROW=1`，日志显示 `KV grow 关闭，KV streaming 仍为 32768/131072 cells`，直到 23:45 删掉 `--kv-resident` 才真正启用。

### 预期与代价

| 项目 | 预期 |
|---|---|
| RAM | 28.4 GB → **约 25.8 GB**（KV 的 2.58 GiB 从内存移到显存） |
| 会话缓存停放 | 可用量从 3.0 GiB 升到约 5.6 GiB，`快照 + 2560 floor` 不再卡边 |
| 专家槽位 | 从 3558 降到约 2750（128K 全用满时 KV 占 1.29 GiB ≈ 800 槽；按 1.63 MiB/槽 推算） |
| 上下文上限 | 262144 → 131072，**失去 256K 能力** |

- 槽位下降会略微增加 PCIe/CPU 补读，decode 可能小幅下降。参照 8GB 案例只剩 1675 槽仍能跑 ~70 tok/s，降到 2750 应该有余量。
- 启动脚本提示行同步为 `Context: 131072 tokens (KV grow, VRAM on demand)`。

### 备份

`strata-qwen4-35b-ud-iq4-xs-cli.json.before-kvgrow-20261207-1857.bak`

### 验证清单

1. 日志出现 `elastic K/{参考盘_V} N of 131072 cells in VRAM (...)`，且**不再出现** `KV streaming: ... the K/V in X GiB of pinned RAM`。
2. `strata generate: expert cache auto: ... -> N slots` 的实际槽位数。
3. 任务运行后任务管理器的内存占用（预期 25.5–26 GB）。
4. 冷 prefill 是否仍在 1,300+ tok/s（auto 分块是否真的更好）。
5. 切窗口时是否出现 `conversation cache: parked ...`（SSD 层是否生效，看 `SSD tier in ...` 那行）。
6. 日志中 `4 pool workers on logical processors ...`（第 21 节的改动）。

### 未采用（第二档，待本轮结果再定）

- `--kv k8v4`：KV 再省约 23%，多留 ~170 槽，但 4-bit V 有精度风险。
- `--vram-reserve-mib` 512 → 384：多几十槽，显存余量变薄。
- 若本轮槽位掉到 2700 以下且 decode 明显下降，再考虑这两项。

## 23. 2026-12-07 19:23 第 22 节改动的首轮实测

18:58:30 启动，65 条请求。四项改动全部生效，但 prefill 出现明显退化。

### 生效确认

| 项目 | 日志证据 |
|---|---|
| KV grow | `elastic K/{参考盘_V} 16384 of 131072 cells in VRAM (0.21 of 1.42 GiB); the expert cache (3779 slots) gives the K/V room below slot 2234` |
| KV streaming 已消失 | 启动段不再有 `the K/V in X GiB of pinned RAM` |
| prefill auto | `prompt chunk auto: 8192 tokens, a 96-slot ring` |
| ple-io mmap | 启动命令含 `--ple-io mmap` |
| pool workers | `4 pool workers on logical processors 2,4,6,8` |
| SSD tier | `conversation cache: SSD tier in {参考盘_E}\...\conv-spill\{SNAPSHOT_RUN_ID}, up to 8192 MiB` |
| 专家槽位 | **3779**（上一轮 3558，反而多了——kv-grow 让启动时不再预占 KV 显存） |
| 前缀复用 | 65 条里除 #1 首请求与 #27 压缩外，全部 94–100% |

### prefill 退化

| 指标 | 05:08 轮（prefill 2048） | 18:58 轮（prefill auto） | 变化 |
|---|---:|---:|---|
| prefill 加权（new ≥ 5k） | **1,307 tok/s** | **967 tok/s** | **−26%** |
| 首请求 12.7K | 9,476 ms（1,336） | **36,862 ms（347）** | −74% |
| 27.3K 新增 | 19,638 ms（1,390） | 33,221 ms（822） | −41% |
| 16.2K 新增 | — | 23,497 ms（688） | — |
| 45.5K 新增（压缩后） | — | 27,077 ms（1,682） | 全轮最快 |

- 唯一合理的归因：`--prefill auto` 选 8192 分块，prompt 路径借用 **1545 个 CUDA0 槽（2.45 GiB）**；上一轮 2048 分块只借 640 槽（1.02 GiB）。借得越多，prefill 期间可用的热专家槽越少。
- 无法排除的次要因素：`--ple-io mmap` 在首个 prompt 上触发冷页错误；`--kv-grow` 在 prefill 期间边增长边抢槽。
- 反例：压缩后的 #27 拿到 1,682 tok/s，是全轮最高，说明 8192 分块本身不是绝对更慢，而是**在大上下文/冷缓存时更差**。

### decode 提升

| 指标 | 上一轮 | 本轮 | 变化 |
|---|---:|---:|---:|
| decode 加权（gen ≥ 500，26 条） | 73.4 tok/s | **77.3 tok/s** | +5.3% |
| 最高 | 84.8 | **106.9** | — |

- 槽位从 3558 升到 3779 是主因：kv-grow 把启动时预占的 KV 显存还给了专家缓存。

### 结论

- **kv-grow 生效且值得保留**：RAM 里不再有 2.58 GiB 的 pinned KV，槽位反而增加，decode +5.3%。
- **`--prefill auto` 应回退到 2048**：单变量，-26% 的代价换不到收益。仓库的 1483 tok/s 是在 8GB 卡上测的，那张卡的 auto 分块和 16GB 卡不是同一个值。
- `--ple-io mmap` 暂时保留，回退 prefill 后再看首请求是否仍慢，以此判断它是否有责。

### 下一轮验证

1. `--prefill` 改回 `2048`，其余不动。
2. 看首请求（约 12–13K prompt）是否回到 9–10 秒。
3. 看 prefill 加权是否回到 1,250 以上。
4. 确认 `elastic K/V` 仍出现、槽位仍在 3700 以上。

## 24. 2026-12-07 19:20 任务日志：SVG 任务被上下文压缩打断

会话 `session-cad33e31`（`~/.dsh/sessions/--E-tools-Local_LLM-agent-workspace--/`），5 轮，与第 23 节是同一次运行。

### 各轮耗时与规模

| 轮 | 任务 | 耗时 | 工具调用 |
|---:|---|---:|---:|
| 1 | 你是什么模型 | 39 s | 0 |
| 2 | ComfyUI 最新版本 | 135 s | 12 |
| 3 | 鹈鹕骑自行车 SVG（首次） | 295 s | 2 |
| 4 | 「继续」 | **766 s（12.8 分钟）** | **57（48 步）** |
| 5 | 昆汀电影列表 | 88 s | 4 |

### 异常点

第 4 轮开始时上下文已经 **122,287 token**，第 15 步涨到 **129,407**，第 16 步骤降到 **10,116**——DSH 触发了自动压缩（会话里 seq 197 是 `compacted-summary`）。

```
s15  cached=129,407
s16  cached=10,116   ← 压缩，历史被重写成摘要
```

压缩后模型丢了工作记忆，于是开始反复重读同一个生成脚本：s19、s25、s27、s30、s33 都是 `read make_pelican_svg.py`。48 步里相当一部分是在重建被压掉的上下文，而不是在改图。

### 根因：第 2 轮把 200 KB 原始 JSON 塞进了上下文

最大的 4 个工具结果全部来自第 2 轮的 `web_fetch`，抓的是 GitHub API 原始 JSON：

| seq | 大小 | 来源 |
|---:|---:|---|
| 56 | 55 KB | GitHub API |
| 41 | 52 KB | GitHub API |
| 63 | 51 KB | GitHub API |
| 35 | 50 KB | GitHub API |

80 个工具结果合计 **0.45 MB**，其中这 4 个占 208 KB。按 ~3 字节/token 估算约 **70K token**，直接把会话推到 122K，第 3 轮的图片渲染再补上最后一刀。

### 为什么裁剪器没拦住

`tool-result-pruner` 是开着的（`dsh-base/cordis.patch.yml:394`）：

```yaml
config:
  thresholdChars: 8192
  headChars: 4096
  tailChars: 1024
```

但它的说明写得很明确：**"Once a compaction trigger qualifies"**——只有在上下文压力已经触发时才裁剪。第 2 轮抓 JSON 时压力还不高，所以 50 KB 原样留在上下文里。

### 与 128K 改动的关系

第 22 节把 `--max-context` 从 262144 降到 131072，客户端预算随之减半。05:08 那轮（256K）曾经跑到 129,919 token 没有压缩；现在 129K 就是天花板，所以压缩来得更早。这是这次取舍的连带代价，记录在案。

### 结果本身没问题

模型在第 21 步自己找到了真 bug——「脚被渲染到 SVG 原点（左上角）而不是脚踏上，因为脚部 group 没有基础 transform」，修好后重渲染验证。最终产出 `pelican-bicycle.svg`（18,411 B，67 个 animate/path/circle 元素）+ 预览图，质量优于 06:04 那版（9,872 B）。

所以这不是模型答错，是**上下文管理问题**：任务做对了，但用了 12.8 分钟和一次压缩。

### 可选的缓解

| 措施 | 效果 |
|---|---|
| `tool-result-pruner.thresholdChars` 8192 → 4096 | 压力来临时裁得更狠，可能省掉一次完整压缩 |
| 让 agent 抓大响应时只提取字段，不落原文 | 从源头减少 200 KB；需要提示词或工具层支持 |
| `--max-context` 回到 262144 | 压缩推迟到 260K，但会丢掉 kv-grow（第 22 节的互斥关系） |

## 25. 2026-12-07 19:35 两处修正：prefill 回 2048、DSH maxTokens 8192

### 一、`--prefill` auto → 2048

- 依据第 23 节：auto 选 8192 分块，prompt 路径借用 1545 个 CUDA0 槽（2.45 GiB），prefill 加权从 1,307 掉到 967 tok/s（−26%）；2048 分块只借 640 槽（1.02 GiB）。
- 单变量回退，其余（`--kv-grow`、`--ple-io mmap`、`--max-context 131072`）保持不动，用于确认归因。
- 备份：`strata-qwen4-35b-ud-iq4-xs-cli.json.before-prefill2048-20261207-1935.bak`。

### 二、DSH `maxTokens` 131064 → 8192

- 落点：`~/.dsh/profiles/desktop/cordis.patch.yml` 的 `strata-iq4-xs.models[0].maxTokens`。
- 原因：`contextWindow` 是 131072，而 `maxTokens` 是 131064，客户端几乎每条请求都会申请超出窗口的输出额度，被 Control 层压回（`max_tokens N shortened to M` 提示），思考预算随之被压到 3,157（prompt 126,855 时）。
- 改后：请求 8,192，充裕时思考预算稳定在 6,144（`8192 − min(max(512, 2048), 4096) = 6,144`）。
- **注意：这不会改善贴顶时的情形**——那时瓶颈是剩余空间（约 4.2K），不是配置值。它只消除"充裕时申请 131K 输出"的浪费。
- 备份：`cordis.patch.yml.bak-1935`。
- 同文件里还有两个未使用的旧 provider 仍带大额 `maxTokens`：`ninfer-local` 73728（第 24 行）、`strata-local` 131064（第 40 行）。当前 `agent-default-model` 指向 `strata-iq4-xs`，两者都不生效，未改。

### 验证

1. 重启引擎后：首请求（约 12–13K prompt）是否回到 9–10 秒；prefill 加权是否回到 1,250 以上。
2. `elastic K/V` 仍出现，专家槽位仍在 3,700 以上。
3. 重启 DSH 后：后台 `max_tokens ... shortened to ...` 的提示应大幅减少；仅当剩余空间 < 8,192 时出现。

---

## 26. 2026-12-07 19:47 撤回 8192：它截断了代码输出，改为 32768

### 现象

第 25 节改完、引擎重启（日志第 1057 行起）后的 9 条请求里，有 3 条的输出长度正好卡在整数上：

| prompt | generated | 耗时 | 说明 |
|---|---|---|---|
| 44,055 | **8,192** | 100,253 ms | 撞顶 |
| 44,061 | **6,144** | 80,292 ms | 撞思考预算 |
| 44,067 | **8,192** | 103,442 ms | 撞顶（上一条的重试） |

其余 6 条：80 / 126 / 182 / 726 / 1,276 / 2,030，都远低于上限。也就是说，**短回答没问题，需要长输出的代码任务全部撞顶**。

### 机制

`maxTokens` 是 `max_completion_tokens`，**思考和回答共用一个额度**。Control 层还会再切一刀（`control/serve/server.py:6470`）：

```python
budget = max_new - min(max(ANSWER_RESERVE_MIN, max_new // 4), max_new // 2)
# max_new = 8192 → 思考上限 6,144，回答只剩 2,048
```

`server.py:6462` 那段注释描述的就是这个场景：

> A client that caps the reply at 8192 (the desktop agent's harness sends max_completion_tokens: 8192 on every request) and a task the model thinks long about got the cut-off in the middle of the thinking and **NO answer**.

代码任务的失效链：回答只有 2K → 写长文件时 `write` 的 JSON 参数在中间被截断 → 工具调用解析失败 → 模型重来 → 再撞顶。

### 第 25 节第二项的判断错在哪

把「日志里 `max_tokens ... shortened` 提示太多」当成了主要矛盾。那条提示其实是**无害的**：它表示引擎把请求压到剩余空间，是保护而不是故障。为了消掉噪音砍额度，代价直接落在输出能力上。

另一个方向性错误：曾担心「额度大 → 思考预算被浪费」。实际相反，额度越大 `max_new // 4` 这个保留量越大，回答空间越宽：

| maxTokens | 思考上限 | 回答保留 | prompt 超过多少才出现 shortened |
|---|---|---|---|
| 8,192 | 6,144 | 2,048 | 122,880 |
| 16,384 | 12,288 | 4,096 | 114,688 |
| **32,768** | **24,576** | **8,192** | **98,304** |
| 131,064 | 65,532 | 65,532 | 8 |

### 改动

- `~/.dsh/profiles/desktop/cordis.patch.yml` 第 58 行 `maxTokens: 8192` → **`32768`**。
- 选 32,768 的理由：写长文件有 24K 以上回答空间；prompt 要到 98,304 才开始被压，正常会话（40–50K prompt）完全不受影响；再往上（65,536）单轮最长生成会到 13 分钟，失控风险不值。
- 备份：`cordis.patch.yml.bak-8192`（回滚到 8192 用）、`cordis.patch.yml.bak-1935`（回滚到 131064 用）。

### 已确认无关的部分

- `maxTokens` **不参与压缩判定**。`dsh-compaction-basic` 用 `contextWindow * thresholdRatio` 算阈值（`lib/index.js:167`），调高不会推迟压缩。
- `maxTokens` **不影响 KV 预分配**。KV 大小只由 `--max-context 131072` 决定，引擎按请求 clamp，不按额度预留。
- 本次重启后 0 条 `max_tokens ... shortened`、0 条 `thinking limited to`。说明这 9 条请求都是「额度 8192 本身不够」，不是被引擎压的——问题纯粹在配置值。

### 本次重启的 prefill 数据（顺带完成第 25 节验证 1）

`--prefill 2048` 生效（`prompt chunk` 相关行未再出现 8192），冷 prefill 数据：

- 首请求 12,795 token：32,486 ms（393.9 tok/s）——比 auto 时的 36,862 ms 好，但仍远慢于历史 9,476 ms
- 33,692 token（19,790 新）：17,500 ms（1,130.9 tok/s）
- 42,759 token（8,342 新）：5,781 ms（**1,443.0 tok/s**）
- 前缀复用后：416 / 391 / 326 / 186 ms

结论：**稳态 prefill 已回到 1,130–1,443 tok/s**，第 23 节那次 967 的退化确实由 `--prefill auto` 造成，归因成立。但**首请求仍然慢**（393.9 tok/s），说明 32 秒里有一部分不是分块大小造成的，可能是 `--ple-io mmap` 首次触碰页面，或 KV 从 16,384 起步逐级 grow 的代价（日志里 `K/V grown to 40960 / 49152 / 57344`）。下次可单变量测 `--ple-io direct`。

---

## 27. 2026-12-07 19:56–20:55 一小时自动扫参

台架：`sweep.py`（改配置 → 启引擎 → 等 `/v1/models` → 发固定 4 请求 → 停引擎 → 解析日志 → 写 CSV）、`analyze.py`、`kv_quality.py`、`kv_noise.py`。原始数据 `sweep-results.csv`（144 行），有效集 `sweep-clean.csv`（72 行）。

单轮 = 24 秒启动 + 4 请求（冷 9.9K / 同 prompt 复用 / 冷 19.4K / 计数 1500 token），约 35–62 秒。专家档案冻结为 `expert-profile-frozen-20261207.bin`，并关掉 `--expert-profile-save`，防止后面的配置继承前面学到的排序。

### 先修正一个前提：首请求并不慢

第 26 节说 12,795 token 用了 32,486 ms（393.9 tok/s）。空闲机器上同一量级 prompt 实测 **9,926 token / 6,740 ms = 1,472.8 tok/s**。差了 3.7 倍，唯一变量是当时 DSH 与 WorkBuddy 同时在跑。**首请求慢是资源争用，不是配置问题**，`--ple-io` 的嫌疑可以撤销。

### 结果（中位数，基线 n=4，其余 n=2–3）

冷 prefill 9.9K，基线 1,510.2（噪声带 1,472.8–1,549.1）：

| 配置 | tok/s | Δ | 判定 |
|---|---|---|---|
| `--ple-io direct` | 1,634.4 | **+8.2%** | 采纳 |
| `--vram-reserve-mib 384` | 1,622.8 | +7.5% | 存疑 |
| `--conversation-cache-min-free-mib 1800` | 1,610.9 | +6.7% | 存疑 |
| `--prefill 3072` | 1,536.8 | +1.8% | 噪声内 |
| `--ple-io ram` | 1,529.1 | +1.3% | 噪声内 |
| `--kv k8v4` | 1,425.2 | **−5.6%** | 否决 |

冷 prefill 19.4K，基线 1,585.0（噪声带 1,568.2–1,624.9）：`ple_direct` 1,613.0（噪声内）、`minfree1800` 1,606.0、`vram384` 1,601.6、`prefill3072` 1,575.1、`ple_ram` 1,525.2（−3.8%）、`kv_k8v4` **1,410.8（−11.0%）**。

decode，基线 91.9：`ple_direct` 93.1（+1.3%），其余全在噪声内。

### 采纳：`--ple-io mmap` → `direct`

唯一在两项指标上都不回退、且有一项明确超出的改动。`mmap` 让 PLE 表走内存映射按需缺页，`direct` 直接无缓冲读——空闲时前者省内存、后者少一次缺页路径，实测后者快 8.2%。

### 否决：`--kv k8v4`

KV 单元 1,056 → 816 字节（省 23%），但冷 prefill 掉 5.6% / 11.0%，decode 无收益。省下的显存换来的是更慢的读写路径，**没有理由采用**。

质量无法验证，这点必须写清：同提示词温度 0，int8 跑两次的相似度是 0.110 / 0.412 / 0.000 / 0.279，而 int8 与 k8v4 之间是 0.222 / 0.491 / 0.442 / 0.185。**噪声地板大于信号**，本机这个模型的输出重复性太低（MTP 投机采样 + adaptive fetch + 专家缓存顺序都在变），任何靠输出比对的量化评估在这里都无效。

### 存疑：`--vram-reserve-mib 384` 与 `--conversation-cache-min-free-mib 1800`

两者各 +7%，但都是会话内后段跑的，存在系统性漂移：同一会话里第一批配置（`prefill3072` 的 1,517/1,556）明显低于后段（1,605–1,630），而最后跑的 `kv_k8v4` 又掉到 1,425——说明漂移是「首次运行偏慢」而不是单调上升。要定论必须交错 A/B（A/B/A/B），一小时预算内没做。**未采纳**。

`minfree1800` 尤其可疑：它只影响停放准入，理论上不碰 prefill 路径，专家槽位也仍是 3,847 没变，却涨了 6.7%——大概率是漂移。

### 方法论：两个错误

1. **配置传染**。第一版 `base_args()` 从当前配置文件读基准，而配置文件每轮都被改写，于是 `--ple-io ram` 和 `--prefill 3072` 一路传染到后面 5 组，`borrow_slots` 从 478 变成 709 暴露了它。修复：基准参数存 `sweep-base-args.json`，永不被覆盖。第一批 6 组的后 5 组数据作废，重跑。
2. **顺序 A/B 的漂移**。没有交错设计，同会话内前后段有约 5% 的系统差，与要检测的效应同量级。下次要么交错，要么每配置独立开一次引擎并在开头插一条基线锚点。

### 附带发现：`max_tokens` 低于 1,024 会得到空回答

质量探针里 `code` 那条在 int8 下两次都是 0 字符。原因在 `control/serve/server.py:6461`——`ANSWER_ROOM_MIN_CAP = 1024`，请求的 `max_tokens` 低于它时引擎**不限制思考**（注释：「A request with a budget of its own, or max_tokens below ANSWER_ROOM_MIN_CAP, is left as it was」），思考可以吃光全部额度，回答为空。DSH 现在发 32,768，不受影响；任何自己写脚本调这个 API 的场合要注意。

### 当前配置

`--ple-io direct`，其余不变（`--prefill 2048`、`--kv int8`、`--pool-workers 4`、`--vram-reserve-mib 512`、`--max-context 131072`、`--kv-grow`）。启动验证 21.3 秒就绪。

`--expert-profile` 与 `--expert-profile-save` 不在配置 JSON 里，由 Control 层自动追加（指向 `expert-profile-agent-learned.bin`，每 10 请求保存）。扫参期间临时冻结的副本 `expert-profile-frozen-20261207.bin` 可删。

---

## 28. 2026-12-08 00:16 启动失败：`--expert-profile` 指向了被删的冻结档案

### 现象

```
strata generate: read_expert_profile: cannot open ...\expert-profile-frozen-20261207.bin
EngineDied: the engine exited before it was ready
```

### 成因

第 27 节收尾时，`sweep.start_engine()` 把基准参数（其中 `--expert-profile` 被钉到了扫参用的冻结副本）写回了**正式配置文件**，之后我只补了 `--ple-io direct`，没把档案路径改回来。用户随后删掉那个临时副本，配置就指向了一个不存在的文件。

### 控制层的档案替换机制（`control/serve/server_parts/engines.py:903`）

配置顶层的 `expert_profile_save` 与 `--expert-profile` 若是**同构档案**（header 的层数/专家数一致），控制层会把 `--expert-profile` 替换成 `expert_profile_save` 指向的学习档：

```python
learned = profile_shape(save)
base = profile_shape(args[i])
if learned is not None and learned == base:
    args[i] = save          # 用学习档顶替基础档
```

所以配置里**应该写基础档** `expert-profile-40x256.bin`，`agent-learned.bin` 由控制层自动顶替（日志里 46 次启动都是这个结果）。冻结档不存在时 `profile_shape()` 返回 `None`，替换不成立，引擎直接拿到坏路径 —— 这就是这次的死因。

### 修复

1. 正式配置 `--expert-profile` 改回 `expert-profile-40x256.bin`。
2. `sweep.py` 的 `start_engine()` 改为写 `sweep-run.json` 这个一次性配置并拿它启动，**正式配置永不被扫参改写**。
3. `start_engine()` 启动前校验档案文件存在，缺失时直接返回 `expert profile missing: <path>`，不再让引擎死在半路。
4. `base_args()` 发现冻结副本缺失时自动重建（从 `expert-profile-40x256.bin` 复制）。

### 验证

启动 20 秒就绪；日志确认 `--expert-profile ...expert-profile-agent-learned.bin`（控制层顶替生效）、`PLE direct read probe: 100681 rows/s (fine)`、`elastic K/{参考盘_V} 16384 of 131072 cells`。

### 教训

引擎自身的报错信息足够准确（`cannot open <path>`），但故障源头在「配置文件被工具改坏」。任何会改写生产配置的脚本，都应该写临时文件而不是原地改。

## 29. 2026-12-08 01:25 UD-Q4_K_XL 弃用与清除（本记录改名）

### 弃用依据

本机实测 + 多份测评文章比对，**UD-Q4_K_XL 与 UD-IQ4_XS 的能力差异约千分之几**，而 IQ4_XS 体积更小、decode 更快。既然质量差在噪声量级，就没有再保留 XL 的理由。

### 已清除的内容

| 对象 | 路径 |
|---|---|
| 模型目录（整个） | `{MODELS_DIR}/Qwen4-35B-A3B-gguf/` |
| 配置 | `Strata\strata-qwen4-35b-ud-q4-k-xl-cli.json` |
| 配置备份 ×2 | `....before-drop-borrow-adaptasync-20261206-0450.bak`、`....before-spec2-20261206-0501.bak` |
| 启动脚本 | `Strata\start-qwen4-35b-ud-q4-k-xl-local-api.bat` |
| 引擎日志 | `AppData\Local\Strata\install\strata-qwen4-35b-ud-q4-k-xl.log` |
| DSH provider | `cordis.patch.yml` 里的 `strata-local` 块（备份 `cordis.patch.yml.bak-drop-xl-0128`） |

**保留**：`models\Qwen4-35B-A3B\`（Balanced `.strata` 那套，34 GiB）—— 备用，问题见上游 #8136。

### 释放空间：46.2 GiB，不是 60 GiB

`du` 显示该目录 60 GiB，但实际只回收 46.2 GiB（{参考盘_E} 可用 167.8 → 214.0 GB）。原因是三个文件与 IQ4_XS 目录**共用同一个数据块**（硬链接，同 inode）：

| 文件 | 共享对象 | 大小 |
|---|---|---|
| `Q4_K_XL-00002-of-00002.gguf` | `IQ4_XS-00002-of-00002.gguf` | 11.5 G |
| `mmproj-BF16.gguf` | IQ4_XS 的同名文件 | 902 M |
| `expert-profile-40x256.bin` | IQ4_XS 的档案 | 84 K |

删除 XL 侧只是去掉一个目录项，数据仍被 IQ4_XS 持有 —— 所以既不释放空间，也不影响在用模型。清理后 IQ4_XS 侧链接数由 2 归 1，数据完好。

### 教训：本环境的 `rm` 是移入回收站

`rm -rf` 之后 `df` 不变、硬链接数不变，数据块躺在 `$RECYCLE.BIN` 里。必须二次永久清除回收站条目，空间才真正释放。回收站条目的原始路径可从 `$I*` 文件解析（offset 28 起为 UTF-16LE）。

### 对第 1–28 节的影响

第 1–28 节里的 Q4_K_XL 数据仍然有效，作为**历史基线**保留（扫参台架、参数对照都以它起步）。但自本节起，**任何"当前配置"的描述都指 UD-IQ4_XS**，不再指 Q4_K_XL。

### 记录改名

原标题 `Qwen4-35B-A3B UD-Q4_K_XL 调优记录` 与本记录实际覆盖的模型不符（大半内容已是 IQ4_XS），改为 `Qwen4-35B-A3B 调优记录`，避免误读。

## 30. 2026-12-08 19:47–19:53 上下文 256K + 压缩阈值 62.5%→75%

### 30.1 起因：压缩在离上限很远的地方触发

18:01–19:11 一轮 55 分钟的 SVG 任务，暴露出三个问题。核查后确认**根因不在模型，也不在 DSH 的 bug，而在配置落在了 DSH 默认值的设计区间之外**。

DSH 压缩插件 `@deepseek-ai/dsh-compaction-basic` 的阈值公式（`lib/index.js:124` `resolveCompactSpec`）：

```js
messageBudget   = contextWindow − reservedCompletionTokens   // reserved = session 的 maxTokens
pressureBudget  = messageBudget − headroomTokens
thresholdTokens = min(contextWindow × thresholdRatio, pressureBudget)
retainTokens    = messageBudget × retainRatio
```

默认值：`headroomTokens = 65536`（**固定值，不随窗口缩放**）、`thresholdRatio = 0.8`、`retainRatio = 0.16`。

代入改前配置（窗口 131072、maxTokens 32768）：

```
messageBudget   = 131072 − 32768 = 98304
pressureBudget  = 98304 − 65536 = 32768
thresholdTokens = min(104858, 32768) = 32768     ← 只有窗口的 25%
retainTokens    = 98304 × 0.16 = 15728
```

**这就是"每次压缩都离上限还差很多"的全部原因**：固定 65536 的 headroom 在 131K 窗口下占掉一半。DSH 的设计意图是 80%（在 1,048,576 的原生窗口下 `min(838860, 950272) = 838860 = 80%`），但小窗口下被 headroom 压塌。

验证：压缩后上下文应回落到 15728，日志实测 13K–16K，吻合。

### 30.2 低阈值如何引发压缩失败

阈值 32768、retain 15728，可压缩范围只有 `32768 − 15728 = 17040` token。实测被压缩段仅 544–1494 token —— 这么短的段落，摘要几乎不可能更短：

```
+11m25s  摘要 1540 >= 原文 1494   (37.2 秒)
+12m41s  摘要 1628 >= 原文 1491   (26.7 秒)
+17m20s  摘要 1489 >= 原文 1445   (52.4 秒)
+25m37s  摘要 1294 >= 原文 1283   (17.5 秒)
+35m11s  摘要 1254 >= 原文 1252   (16.5 秒，只长 2 个 token)
```

报错原文：`summary is not smaller than the shadowed content (N estimated framed tokens >= M)`。同一个 1283 token 的段落在 +23:29、+24:33、+25:37 被重试三次，三次都失败。

失败后上下文不降反升，继续超阈值，继续重试 —— 这是自放大的循环。

### 30.3 该轮 55 分钟的实测账

| 项目 | 数值 |
|---|---:|
| 请求数 | 69 |
| prefill 合计 | 848 秒，其中**零复用 701 秒（83%）** |
| 生成 | 217,170 token / 39.9 分钟 |
| 压缩次数 | **36 次**（21 成功 + **15 失败**） |
| 压缩失败总耗时 | **512 秒**（8.5 分钟，产出为零） |
| 单条最大 prompt | 60,872 token（仅窗口的 46%） |

零复用的 23 条请求全部是 4 万–6 万 token 的大请求，prefill 单条 27–42 秒。

### 30.4 改动一：上下文 131072 → 262144

**两处必须同步改，否则阈值不动**（引擎开 256K 而 DSH 仍按 131K 算，等于白改）：

| 文件 | 项目 | 改前 | 改后 | 备份 |
|---|---|---|---|---|
| `Strata/strata-qwen4-35b-ud-iq4-xs-cli.json` | `--max-context` | 131072 | **262144** | `....before-ctx256k-1943` |
| `~/.dsh/profiles/desktop/cordis.patch.yml` | strata-iq4-xs `contextWindow` | 131072 | **262144** | `cordis.patch.yml.bak-ctx256k-1944` |
| `Strata/start-qwen4-35b-ud-iq4-xs-local-api.bat:37` | 写死的 `Context: 131072` | 131072 | 改为指向 `ready:` 行 | `....bat.bak-1947` |

第三项是顺带修的：那行 echo 是硬编码字符串，与实际配置脱钩，19:47 启动时误导过一次（控制台显示 131072、`ready:` 行显示 262144）。改成动态读取会在 `.bat` 的 `for /f` backtick 内引入 `|`，cmd 会提前解析，无法安全实测，因此改为指向引擎自己打印的真实值。

**显存代价（启动日志实测）**：

```
改前: elastic K/{参考盘_V} 16384 of 131072 cells in VRAM (0.21 of 1.42 GiB); expert cache (3847 slots)
改后: elastic K/{参考盘_V} 16384 of 262144 cells in VRAM (0.21 of 2.84 GiB); expert cache (3639 slots)
```

| 项目 | 改前 | 改后 | 变化 |
|---|---:|---:|---:|
| 专家槽位 | 3847 | **3639** | −208（−5.4%） |
| 覆盖率 | 37.6% | **35.5%** | −2.1 个点 |
| 专家显存 | 6.32 GiB | 5.77 GiB | −0.55 GiB |

引擎**预先**腾出 208 槽给 K/V（`gives the K/V room below slot 3161`，改前是 3369），其余按需。K/V 每 cell 11.4 KiB（1.42 GiB / 131072）；实测换汇率 **1 个专家槽位 ≈ 151 个 KV cell**（由 5 组 `K/V grown` 日志线性拟合，交叉验证误差 <0.5%）。上下文若真涨到 256K，共需约 1628 槽，此时覆盖率降到约 19.6%；但当前峰值仅 6 万 token，实际只再付约 289 槽。

### 30.5 改动二：压缩阈值 62.5% → 75%

窗口改为 262144 后，阈值自动变为：

```
messageBudget   = 262144 − 32768 = 229376
pressureBudget  = 229376 − 65536 = 163840
thresholdTokens = min(209715, 163840) = 163840   ← 62.5%
retainTokens    = 229376 × 0.16 = 36700
```

再降 headroom 到 32768（= maxTokens，结构对称）：

```yaml
- id: compaction-basic
  config:
    headroomTokens: 32768
```

```
pressureBudget  = 229376 − 32768 = 196608
thresholdTokens = min(209715, 196608) = 196608   ← 75.0%
```

**为什么不取 80%**：80% 需 `maxTokens + headroom ≤ 窗口×0.2 = 52428`，即 headroom ≤ 19660。此时触发时余量只剩 19,661 token —— 按 `tool-result-pruner` 的 `thresholdChars: 8192`（单个工具结果约 2000 token），一轮十来个工具结果就顶满。75% 的余量 32768 约可容纳 16 个，更稳。

`headroomTokens` 同时是摘要调用的 `maxTokens` 默认值（`lib/index.js:64` `const maxTokens = config.maxTokens ?? headroomTokens`），32768 对约 1500 token 的摘要绰绰有余。

**三档对照**：

| 配置 | 阈值 | 占窗口 | 触发时余量 | 每轮可增长 |
|---|---:|---:|---:|---:|
| 改前（131K / headroom 65536） | 32,768 | 25.0% | 65,536 | 17,040 |
| 只改窗口（256K / 65536） | 163,840 | 62.5% | 65,536 | 127,140 |
| **改后（256K / 32768）** | **196,608** | **75.0%** | **32,768** | **159,908** |

每轮可增长从 17,040 提到 159,908，**9.4 倍**。若会话增长速度不变，压缩次数应降到原来的约 1/9。

### 30.6 `--conversation-cache-mib 1024` 的来历与结论

调优记录 §22（本文件 L432）记载：**05:08 加入** `--conversation-cache-mib 1024`、`--conversation-cache-slots 2`、`--conversation-cache-min-tokens 1024`，当时 `--max-context` 为 262144。05:58 slots 从 2 提到 8。之后窗口被降到 131072。

**本次决定不改它。** 算术依据：

```
停放准入 = min(cache-mib, 可用内存 − floor)
         = min(1024, 3053 − 2560)
         = min(1024, 493) = 493 MiB      ← 真正的闸门
```

快照约 20 KB/token（实测 930 MiB / 46543 token）。493 MiB 只能停约 24K token 的对话。

**单改 cache-mib 无效** —— 只是把报错从 `exceeds available budget` 换成 `physical RAM admission`，同样被拒。要有效果必须同时把 `--conversation-cache-min-free-mib` 从 2560 降到 1800（→ 1253 MiB，约 60K token）。这与 §22 L577 的原结论一致：**上限不是瓶颈，物理内存准入才是**。

而 256K 之后对话可达 16 万 token、快照约 3.2 GiB，任何 cache-mib 都装不下（可用内存仅 3 GiB）。所以缓存这条路在 256K 下走不通，能做的是靠 8 个槽位让对话各占一格、互不挤占。

### 30.7 生效方式与验证点

- 引擎：需重启（`--max-context` 是启动参数）
- DSH：需重启（`contextWindow` 与 `compaction-basic` 配置）
- 引擎启动日志应出现：`elastic K/{参考盘_V} 16384 of 262144 cells in VRAM (0.21 of 2.84 GiB)` ✅ 已于 19:47 确认

**下一轮任务的观察指标**（对照 30.3 的基准）：

| 指标 | 基准（131K / 25%） | 预期（256K / 75%） |
|---|---:|---:|
| 压缩次数 | 36 | ~4 |
| 压缩失败次数 | 15 | 应接近 0 |
| 零复用请求占比 | 23/69 = 33% | 显著下降 |
| 单条 prompt 峰值 | 60,872 | 可达 19 万 |

若压缩触发时的 `prompt N tokens` 落在 19 万上下，说明阈值生效；若明显更低，说明还有其它因素在压低，需继续排查。

---

## 31. 2026-12-09 01:50–02:00 软约束（AGENTS.md）首轮实测：指标全达标，质量降级

### 31.1 背景：为什么用软约束而不是硬限制

§24–§30 处理的是「什么时候压缩」，本节处理的是「什么时候停」。撞思考预算墙（§30 记录的 `thinking 24474/24576`）之后模型会转入「生成回答 → 自我验证 → 再思考」的循环，表现为长时间不停手。三条硬路子都不合适：

- 降 `maxTokens` / 降思考预算：§26 已证会截断代码输出，且直接削质量
- 加输出长度上限：同上，只是把撞墙点提前
- 改引擎（soft landing）：strata 侧无对应参数，需自行打补丁

所以走软约束：用全局 `~/.dsh/AGENTS.md` 约束「完成标准 → 核对 → 停止」的行为链。

### 31.2 调研结论（三项关键事实）

**① AGENTS.md 的层级最弱。** DSH 把工作区指令作为 user message 注入，原文前缀带一句 `They do not override system, developer, or direct user instructions.`（源码两处同样措辞）。所以它能影响行为倾向，但压不过系统提示词。

**② `cordis-plugin-include` 的 patch 是整体替换，不深合并。**
`cordis-plugin-include/lib/index.js:263-266` 实现为 `target[key] = value`。因此在 `cordis.patch.yml` 里给 `preset-standard` 加 `config.plugins` 会**整个替换**预设的工具列表，42 个工具全丢。任何对 preset 的 patch 只能改标量字段。

**③ 社区的 soft landing 只是 backlog 提案。** issue #7072（用户 CaptainCaveeern）描述的现象与本机一致：预算剩约 15% 时注入提醒，并要求句末对齐、最多多用 5%。对应 PR #7148 至今 open、0 review、13 天无进展。**未合入，不能当可用功能**。

### 31.3 首轮约束（v1）与实测

v1 结构：`## 完成与收尾` 8 条 + `## 本机环境` 1 条，共 1,709 字节 / 29 行。

验证任务：`写一个鹈鹕骑自行车的SVG动画`，档位 xhigh，`maxTokens: 32768`，`contextWindow: 262144`。

实测时间线（session `a5fdef69`，01:49:09 → 01:51:38）：

| 时刻 | 动作 |
|---|---|
| 01:49:09 | 用户发任务 |
| 01:51:17 | 第一次工具调用：`write` 一次性写入完整 SVG（此前思考 128 秒） |
| 01:51:19 | 校验 XML —— 失败（默认编码） |
| 01:51:33 | 带 UTF-8 重校验 —— 通过 |
| 01:51:35 | `present` |
| 01:51:38 | turn 结束 |

**三个二值指标全部「改善」**：未开 headless 浏览器 ✅、写完未继续调工具 ✅、总耗时 2 分 29 秒（基准 32 分钟）✅。

**但产物质量明显下降。**

### 31.4 三版产物量化对比

| 版本 | 时间 | 大小 | 行数 | path | 关键帧组 | 腿/曲柄同步 | reduced-motion |
|---|---|---:|---:|---:|---:|---|---|
| `svg11` | 12-08 04:48 | 16,200 B | 320 | 36 | 13 | ✅ 逐帧跟随 | ✅ |
| `svg12` | 12-08 19:14 | 8,815 B | 193 | 10 | 0（静态） | — | — |
| `svg` | 12-09 01:51 | 6,781 B | 132 | 8 | 6 | ❌ 脱钩 | ❌ |

机制性降级（非细节缺失）：

- **脚踏会翻转**：v3 把脚踏 `rect` 直接放进 `.spin` 组，随曲柄 360° 旋转；`svg11` 用 `spinBack` 反向自转抵消，保持脚踏水平。
- **脚不踩踏板**：v3 的腿是 `rotate(±10deg)` 独立摆动，与曲柄无相位关系；`svg11` 用 `pedalThigh / pedalShin / pedalFoot` 三组关键帧逐帧跟随，`legFar` 再用 `animation-delay: -0.7s`（1.4s 的半周期）做左右腿错相。
- **翅膀没扶到车把**：翅尖 `(458,287)`，车把 `(482,286)`，差 24px 悬空。
- **云层循环露空**：云分布在 x=130…1300，`drift` 只移动 -800px，右侧会露空。

### 31.5 根因：完成标准退化为「文件存在」

v1 的三处措辞被模型按最省力方向解释：

1. `边界清楚的简单任务直接做，不展开长计划` → 跳过「这个任务难在哪」的判断
2. `这个核对不需要工具` → 核对降级为「文件在不在」
3. `验证失败时……就修一次` → XML 编码失败属于**环境问题**，修完编码通过后即判定完成

结果：模型自己把完成标准定成了「XML 合法」，而这恰好是本次唯一的验证动作。**约束没有说错，但它把「标准由谁定、按什么定」留白了**，留白处模型选了最低档。

这也解释了 128 秒的思考为什么没换来质量：那 128 秒在构思图形，但没有任何环节要求它检查「动画机制是否自洽」。`svg11` 那 32 分钟里真正有价值的不是时间本身，而是反复回看暴露了踏板穿帮。

### 31.6 修正（v2）：三类失败分流

v2 把「失败」拆成三类，分别给不同处置，避免一放就乱撞、一收就交差：

| 类别 | 例子 | 处置 |
|---|---|---|
| 环境/工具失败 | 编码、路径、权限 | 有明确低风险办法修一次；再失败说明限制后交付 |
| 标准内缺陷 | 做错了、接不上、不成立 | **必须修到达标**，不算「重试」 |
| 标准外改进 | 标准定完之后新想到的优化 | 不算缺陷，留作建议 |

配套改动：

- 完成标准改为「按用户的实际验收方式来定，不能退化成『文件已生成』或『格式合法』」
- 核对范围明确为「是否真的按预期运转、各部件是否真的接上、有没有明显违背常识的地方」
- 保留「不换参数反复试同一件事」「不转后台任务」「不等没有进展的操作」——这三条是 32 分钟乱撞的直接反制

v2 全文 2,003 字节 / 29 行，备份链：`AGENTS.md.bak-2035`（322 B 原始）→ `AGENTS.md.bak-0155`（v1, 1,709 B）→ 当前（v2）。

### 31.7 v2 实测（session `1323f802`，01:58:20 → 02:04:42）

**总耗时 402 秒（6 分 42 秒）**，落在目标区间 2–10 分钟。

| 时刻 | 动作 |
|---|---|
| 01:58:20 | 用户发任务 |
| 02:04:04 | 首次工具调用 `write`（此前思考 **344 秒**） |
| 02:04:06 | 校验 XML —— 失败（PowerShell `[xml]` 编码问题） |
| 02:04:34 | 查 BOM：`First bytes: 60,115,118`（`<sv`，无 BOM），10,137 字节，校验通过 |
| 02:04:39 | `present` |
| 02:04:42 | turn 结束 |

注入的 AGENTS.md 为 v2（1,026 字符，含「不能退化成」与三类分流措辞）。

### 31.8 v2 与 v1 的差异归因

| 维度 | v1（01:49） | v2（01:58） | 变化 |
|---|---|---|---|
| 思考时长 | 128 s | **344 s** | 2.7× |
| 总耗时 | 2 分 29 秒 | 6 分 42 秒 | 2.7× |
| 产物大小 | 6,781 B | **10,137 B** | +50% |
| 行数 | 132 | 207 | +57% |
| 腿的实现 | `rotate(±10deg)` 独立摆动 | **`<animate attributeName="d">` 9 帧路径插值** | 质变 |
| 左右腿错相 | 无 | `begin="-0.5s"`（1s 周期的一半） | 新增 |
| 背景层次 | 天/云/路 3 层 | 天/云/远山/树/路 5 层 | 新增 |
| 动画载体 | CSS `@keyframes` | SMIL `<animateTransform>` | 换了实现 |

**关键观察：工具序列没有变。** 仍是 `write` → 校验 → `present`，一次写成、零迭代。质量提升全部来自**动笔前的思考时间**（128 s → 344 s），不是来自写完后的自检循环。

这说明 v2 起作用的机制是「逼它在开工前把完成标准想清楚」，而不是「写完对照标准返工」。这个区别对下一步很关键：如果继续加压，方向应是让「标准」更具体，而不是让「核对」更多轮。

**单次样本无法区分约束效果与采样波动**（用户明确不做消融测试），但产物在机制层面的差异是实质的：v1 的腿与曲柄完全无相位关系，v2 的腿按曲柄角度逐帧插值。

### 31.9 本版残留缺陷（未修，可接受）

按「标准内缺陷必修」的原则，这几处属于几何精度问题，不影响「鹈鹕在蹬车」这一核心机制成立：

1. **脚尖轨迹不是圆**。曲柄长 32，踏板半径恒 32.5；而 8 个关键帧的脚尖半径实测为 47.1 / 46.0 / 38.1 / 27.2 / 17.3 / 21.5 / 32.6 / 42.9，漂移 ±15px。视觉上脚会在踏板上前后滑动，小尺寸下不明显。
2. **踏板未做反向自转补偿**。`<rect>` 在旋转组内随曲柄 360° 翻转；`svg11` 用 `spinBack` 抵消。17×7 的矩形翻转幅度小，不算硬伤。
3. **轮子与曲柄不同周期**。轮 `dur=0.9s`、曲柄 `dur=1s`，传动比仅 1.11，真实齿比约 2.5–3。视觉上只是「轮子略快」。
4. **无 `prefers-reduced-motion` 降级**（`svg11` 有）。

### 31.10 阶段性结论

v2 达到了设计目标：**脱离 32 分钟乱撞，也不停在 2 分钟交差**，产物回到可用水平。

暂不推进 `persona.suffix`（注入系统提示词层）。理由是：v2 已经能驱动「开工前把标准想清楚」，而这正是软约束能覆盖的部分；再往上加层级，收益不明而风险（与系统提示词冲突）明确。若后续出现「想清楚了但写不对」的样本，再考虑。

真正值得做的下一步不是加约束，而是**给关键任务一个可执行的核对清单**——比如渲染类任务要求「几何关系算一遍」（本例中半径漂移一算就露）。这属于任务级 skill 而非全局约束，不该塞进 AGENTS.md。

---

## 32. 2026-12-09 02:30–02:46 软约束 v2 复杂任务实测：验证行为实质化

### 32.1 任务与配置

横评题（三个模型同一提示词，一字不差）：

```
用 three.js 写一个单文件 HTML：日落时分的海面，波浪起伏，阳光在水面上反射，
天空颜色随时间慢慢变化，镜头缓缓向前推进。three.js 用 importmap 从
https://0.170.0/ 引入（three 和 three/addons/）。只输出完整的 HTML 代码。
```

配置：`xhigh` / `maxTokens 32768` / `contextWindow 262144` / `headroomTokens 32768`，AGENTS.md v2（注入 1,026 字符）。

### 32.2 实测时间线（session `58560b9f`）

| 时刻 | 动作 |
|---|---|
| 18:30:46 | 收到任务 |
| 18:36:30 | 首次工具调用（此前思考 344 s，reasoning 85,848 字符） |
| 18:36:30–18:39:25 | 5 次验证：unpkg 上 r170 资源是否存在、拉 `OutputPass` 源码看 tone mapping 分支、查 MSAA resolve 与 composer render target 类型 |
| **18:43:29** | 写入 `sunset-ocean.html`（距任务开始 12 分 43 秒） |
| 18:43:34–18:45:34 | 10 次静态检查：`node --check`、动态 import 验证 export 名、查 `WebGLProgram` 确认 `#include` 需尖括号、确认 `THREE.Color` 走 `setValueV3f`、标签配对 |
| 18:45:41 | present |
| 18:46:23 | turn 结束 |

**总耗时 981 秒（16 分 21 秒），16 次工具调用。**

### 32.3 与前三轮的行为对比

| 轮次 | 任务 | 耗时 | 工具调用 | 验证内容 |
|---|---|---:|---:|---|
| v1 | SVG 鹈鹕 | 2m29s | 4 | XML 合法性 |
| v2 | SVG 鹈鹕 | 6m42s | 4 | XML + BOM |
| v2 | three.js 海面 | **16m21s** | **16** | 依赖假设 + 静态正确性 |

关键不是调用变多，而是**验证对象变了**：前两轮验证的是「产物格式对不对」，这一轮验证的是「我代码依赖的假设成不成立」——CDN 上到底有没有这个文件、`tonemapping_fragment` 这个 chunk 名字对不对、`Color` 传给 `vec3` uniform 会不会出错。

**这是「无浏览器」条件下的正确解法。** 沙箱起不了 headless 浏览器（mojo 管道 EPERM），画面无法自验，于是它把「验证结果」替换成「验证假设」，每一条都能用 pwsh + node 落地。

### 32.4 未撞墙

全文检索 `thought about this long enough`（引擎预算耗尽时注入的固定文本）出现 **0 次**，`thinking limited to` / `thinking capped at` 也 0 次。

reasoning 85,848 字符 ≈ 2.1 万 token，占 24,576 预算的 **85%**。印证 §31.8 的推算：中等复杂度的 shader 任务落在预算内，但余量已经不大。比它再复杂一档就会撞。

### 32.5 产物审查（三条判据）

产物：`sunset-ocean.html`，12,871 字节 / 377 行。

**① 波浪 —— Gerstner，非 sin 叠加**

```glsl
float w = sqrt( 9.81 * k ) * uWaveB[i].y;   // 色散关系
d.x += Q * A * dir.x * c;                    // 水平位移（Gerstner 特征）
d.y += A * s;
```

4 组主波带陡度 `Q`，另 5 组高频 ripple 梯度叠加；法线用有限差分求切线叉积（`e = 0.75`），非梯度近似。顶点着色器内位移，512×512 = 26 万顶点。

**② 反射 —— 方向采样，非插值**

```glsl
vec3 R    = reflect( -V, N );
vec3 refl = skyColor( R, uSunDir, uZenith, uHorizon, uHaze, uSunTint, uGlow );
float fres = 0.02 + 0.98 * pow( 1.0 - ndv, 5.0 );
```

用反射向量**重新调用天空函数**——这是不用 `Reflector`、不用 SSR 时最正确的做法。高光分三层 `pow(ndh, 12/90/700)`。

**③ 天空与光同源 —— 共享 uniform 引用**

```js
uniforms: Object.assign( {}, skyU, { ... } )
```

浅拷贝但 uniform 的 `{value:...}` 是引用拷贝，故 `skyU.uSunDir.value` 一改海面即刻跟随。单一 `u` 驱动调色板、太阳高度角、辉光；雾也用 `skyColor(fdir)` 而非固定色，海平线才无缝。

**额外做对的细节**（说明它理解自己 shader 的失效条件）：

- `ocean.position` 按网格步长对齐相机（`Math.round(camZ / OCEAN_STEP) * OCEAN_STEP`），避免顶点抖动
- 远处 ripple 用 `smoothstep(300, 1800, dist)` 衰减，防高频闪烁（摩尔纹）

### 32.6 对照组比较

工作区有 `hy4_flash_日落_2m33s.html`（7,979 字节 / 246 行）：

| 维度 | Qwen4（16m21s） | hy4 flash（2m33s） |
|---|---|---|
| 波浪 | Gerstner 4 组 + 色散 + 5 组 ripple | sin 4 组，无水平位移 |
| 法线 | 有限差分切线叉积 | 梯度近似 `(-g.x, 1, -g.y)` |
| 反射 | `skyColor(R)` 方向采样 | `mix(hor, top, R.y)` 仅用 y 分量 |
| 菲涅尔 | Schlick，0.02 基础反射率 | `pow(1-ndv, 3)` |
| 雾 | 方向相关 `skyColor` | 固定 horizon 色 |
| 网格 | 512² = 26 万顶点 | 240² = 5.8 万 |
| 后处理 | Bloom + OutputPass + MSAA | 无 |

hy4 那份不差（`sparkle` 噪声 + sun glitter path 有质感，2 分 33 秒的效率很高），但技术严谨度差一档。**6.4 倍时间换来的差距是可辨识的，不是心理作用。**

### 32.7 输出代码与文件的一致性

用户提出未核对「输出的完整代码」与「落盘文件」是否一致。逐字节比对结果：

```
234c234
<       // 远处衰减细波纹，避免高频闪烁     ← 会话输出
---
>       // 远处衰减细波纹，避免高频闪炼     ← 落盘文件
```

**12,871 字节，唯一差异是注释里的一个错别字。**

原因是它凭记忆重述而非读回文件，其思考原文为 *"Let me just output it from memory of what I wrote — it should be identical."* 功能代码 100% 一致，只有注释错字被无意修正。

**结论：一致，可放心；但「凭记忆重述」在更长产物上有偏差风险**，这属于行为观察，暂不处理。

### 32.8 已知瑕疵（未修）

1. `composer.renderTarget1.samples = 4` 在 `addPass` 之后直接赋值。three.js 的 `samples` 改完需 `dispose()` 重建 framebuffer，故这段大概率不生效——后果仅为边缘锯齿。
2. 512×512 网格 + 片元着色器每像素算 3 次 `gerstner`（每次 4 组 sin/cos），1080p 下负载偏重，可能跑不到 60fps。属性能取舍，非错误。
3. 落盘文件第 234 行注释「闪炼」应为「闪烁」。

### 32.9 结论

v2 软约束在**无法视觉验证**的任务上，把模型推向「用可用的手段验证假设」，而不是写完就交。16 次调用中 15 次是实质验证（含 present 之外的 15 次），无一次无进展重复。

这印证了 §31.10 的判断：真正该做的不是加约束层级，而是给任务可执行的核对手段。这次之所以能验证得这么实，是因为 three.js 的依赖关系是**可静态检查的**（export 名、chunk 名、uniform 类型都能在源码里查到）。换成纯视觉判断的任务（如 §31 的 SVG），同样手段就用不上——那类任务的上限由「能否渲染」决定，不由提示词决定。

## 33. 2026-12-09：UD-IQ4_XS 切换到 Qwen 1207 MTP 预测头

### 发现与目标

Qwen 官方于 2026-12-07 发布新版 Qwen4-35B-A3B MTP 张量（revision `e45bb952`）。SC117 的 UD-IQ4_XS shard 1 已同步该版 `blk.40`；仓库提供 `UD-IQ4_XS-mtp-20261207.bin` 增量补丁，补丁只写入 30 个 MTP 张量。

本机更新前 shard 1 SHA256 为 `ba74a00bd2cecd3c64af682668fc7d28175765f769c020b8026a37d998c0b50e`，运行时目录 `mtp-rt` 的 `dense.bin` / `experts.bin` 时间为 2026-12-06，配置显式指向该目录。升级 Strata Control 不会自动替换此手工生成的运行时。

### 本次变更

| 项目 | 结果 |
|---|---|
| IQ4_XS shard 1 | 原位应用 SC117 1207 补丁；最终 SHA256 `7cfc30e5159a67346061c2084cf4e65f068b2b0ad17c12f255903767acdf317f`，与仓库当前文件一致 |
| 补丁校验 | `--dry-run` 通过；确认源哈希匹配，30 个张量跨度共 593,886,208 B；应用后脚本再次验证完整文件哈希 |
| 新 MTP 运行时 | `models\Qwen4-35B-A3B-abliterated-UD-IQ4_XS\mtp-rt-1207`，由 Strata `qwen4_mtp_rt.py --experts native` 从更新后的 shard 1 `blk.40` 生成 |
| 运行时权重 | `experts.bin` 553,648,128 B（native Q5_K/Q5_K）；`dense.bin` 67,713,024 B；另复制 `draft_vocab.bin` 425,196 B（CJK） |
| CLI JSON | 只把 `qwen4_mtp` 从旧 `mtp-rt` 改为 `mtp-rt-1207`；`qwen4_mtp_mode=on`、`qwen4_mtp_spec=2`、256K 上下文及其余参数保持不变 |
| 旧运行时 | `mtp-rt` 保留，可作为 MTP 路径回退目标 |
| 启动 BAT / 模型主体 | 未修改；shard 2、`trunk40.gguf`、`strata-pack`、专家配置及视觉模块均未修改 |

补丁与校验脚本保存在 `{STRATA_DIR}\downloads\sc117-mtp-1207\mtp_patch`，便于审计；完整权重未重新下载。

### 验证与待测

- 补丁器报告：`APPLIED IN PLACE`，源 SHA 与目标 SHA 均已核验。
- JSON 仍可解析，`qwen4_mtp` 指向新目录；模式仍为 on，spec 仍为 2。
- 新运行时所需的 `dense.bin`、`experts.bin`、`draft_vocab.bin` 均已生成/放置。
- 本次没有启动模型，也没有测首 token、MTP 接受率或 decode；因此这条记录确认的是文件和配置接入成功，不代表性能提升已证实。

### 回退

将 CLI JSON 的 `qwen4_mtp` 改回原路径 `{MODELS_DIR}\Qwen4-35B-A3B-abliterated-UD-IQ4_XS\mtp-rt` 即可回到旧运行时；本次未删除旧运行时。若要将原始 shard 1 的 MTP 张量恢复为补丁前版本，需要重新取得旧 shard 1；本次采用的是经哈希校验的原位更新。

来源：[Qwen 官方提交 e45bb952](https://huggingface.co/Qwen/Qwen4-35B-A3B/commit/e45bb9529f2e6c3f4c2c91984926a3e1619f296d)；[SC117 IQ4_XS 补丁目录](https://huggingface.co/SC117/Qwen4-35B-A3B-abliterated-UD-GGUF/tree/main/mtp_patch)；[Strata Qwen4 文档](https://github.com/Niko1221/Strata/blob/main/docs/QWEN4_35B.md)。

## 34. 2026-12-09 20:00 引擎 0.1.77 掉速定位：专家 Arena 未建立，`STRATA_RAM_KEEP_GIB` 是元凶

### 34.1 现象与初始误判

升级到引擎 0.1.77 后，用户反馈「显存和内存占用都降低了，但输出速度也降低」。第一反应是怀疑 MTP 新预测头（§33）退化，实测接受率 80.0%（14,113/17,646）对旧的 79.5%（8,890/11,176），**未退化**，排除。

真正的证据在启动日志里，之前被忽略了：

```
strata generate: the expert arena needs 23.25 GiB of RAM, with the 7.00 GiB
  --ram-keep-gib asks to leave free and 19.24 GiB is available (4.01 GiB short, after waiting)
strata generate: not enough RAM for the expert arena ... this run reads the experts
  from the file, like --mmap-experts (slower; the answers are the same)
strata generate: experts via mmap (...)
strata generate: resident RAM mode: 11.69 GiB of experts in RAM (page-locked), 3397 in the GPU cache
strata generate: the file tier reads through the file cache (... 4.6 GiB of experts read from the files ...)
```

**服务一直跑在降级模式里**：16.25 GiB 的专家只有 11.69 GiB 进了锁定内存，剩下 4.6 GiB 靠 Windows 文件缓存兜底（软缺页），而 0.1.74 时代这部分是 0。

### 34.2 门槛是怎么算出来的

`--ram-keep-gib` 不是"给专家留多少"，而是"**建完 arena 之后还要剩多少空闲**"：

```
判定阈值 = arena + ram_keep = 16.25 + 7.00 = 23.25 GiB
实际可用 = 19.24 GiB  →  差 4.01 GiB  →  降级
```

差额几乎正好等于 `ram_keep` 多要的部分。§9/§11 里 arena 能建成，是因为当时系统基线只占 8.1–8.9 GiB、可用 22.9–23.7 GiB；这次可用只有 19.24 GiB，反推系统侧已占约 11 GiB（多开的应用 + 反复加载模型留下的文件缓存）。

### 34.3 改动

`strata-qwen4-35b-ud-iq4-xs-cli.json` 的 `env`：

```json
"env": {
  "STRATA_RESIDENT_HEADROOM_GIB": "1",
  "STRATA_NO_LARGEPAGES": "1",
  "STRATA_RAM_KEEP_GIB": "2"
}
```

- `STRATA_RAM_KEEP_GIB=2`：阈值降到 16.25 + 2 = **18.25 GiB**，低于实测 19.24，余量约 1 GiB。
- `STRATA_NO_LARGEPAGES=1` **必须保留**：授了 `SeLockMemoryPrivilege` 之后引擎会走大页，0.1.77 在 `VirtualAlloc` 路径上直接崩（`0xc0000005`，偏移 `0x87a321`，19:28 那次启动即崩）。跳过大页后改用 4 KB 页，稳定。
- 代码依据：`strata_control/qwen4_family.py:1237` 的 `ram_keep_gib()` = `int(min(8, max(5, ceil(ram*0.2))))`，31.8 GB → 7；env 由 `RAM_KEEP_ENV` 覆盖，`max(0, int(float(own)))` 接受 2。

### 34.4 启动日志确认（20:0x）

```
--ram-keep-gib 2.00: the expert arena is used only if 2.00 GiB of RAM stay available after it
expert arena: locked 2497 MiB via working-set minimum + VirtualLock;
  cudaHostRegister of the whole arena FAILED (out of memory); 34 slices pinned (13 GiB);
  large pages skipped (STRATA_NO_LARGEPAGES); using 4 KB pages
loaded 16.25 GiB at 1.87 GiB/s
expert cache auto: 6.86 GiB free, 960 MiB reserved (+178 MiB for the draft head,
  +192 MiB for what is allocated after the cache) -> 3506 slots
elastic K/{参考盘_V} 16384 of 262144 cells in VRAM (0.21 of 2.84 GiB);
  the expert cache (3506 slots) gives the K/V room below slot 2981
1051 MiB of VRAM free with everything loaded
```

`not enough RAM` / `experts via mmap` / `resident RAM mode` / `file tier` 四类行**全部消失**。

### 34.5 两种模式的对照

| 指标 | resident RAM（ram_keep 7） | arena（ram_keep 2） | 变化 |
|---|---:|---:|---|
| `arena_mib` | 11,973 | **16,640** | +4,667 |
| `expert_slots` | 3,397 | **3,506** | +109 |
| `expert_cache_mib` | 5,520 | **5,697** | +177 |
| 文件层 | 4.6 GiB 走文件缓存 | **0** | 归零 |
| `conversation_cache_min_free_mib` | 7,168 | **2,560** | −4,608 |
| 冷 prefill @13.2K / 13.6K | 1,517.6 tok/s | **1,817.8 tok/s** | **+19.8%** |
| `vram_free_mib` | 1,233 | 1,051 | −182 |

同机实测（temp 0，非历史同 prompt，仅作方向参考）：

| 任务 | 输出 | decode | 草稿接受 |
|---|---:|---:|---|
| 数 1→500 | 1,400 | **105.4 tok/s** | 831/853 = 97.4%（过拟合，不可作常态） |
| 科普短文（1200 字） | 1,712 | **76.8 tok/s** | 670/952 = 70.4% |
| 冷 prefill 2,831 | — | 1,354.8 tok/s | — |
| 冷 prefill 13,588 | — | **1,817.8 tok/s** | — |

与历史基线比：decode 76.8 对 §18 中位 75.3、§11 的 73.0，**持平略好**；prefill 1,817.8 对 §18 的 1,373，**+32%**。也就是说恢复 arena 之后，0.1.77 全面不输 0.1.74，掉速纯粹是降级模式造成的。

### 34.6 意外收获：会话缓存停放闸门同时松了

`--ram-keep-gib` 不只控制 arena 准入，它同时是 `--conversation-cache-min-free-mib` 的取值来源（`RAM_KEEP_FLOOR_FLAG`），引擎取 `max(ram_keep, 2560)`：

| ram_keep | min_free_mib | 对 §19/§20 的影响 |
|---:|---:|---|
| 7 | 7,168 | 快照 + 7 GiB 门槛，中大快照基本停不下 |
| **2** | **2,560** | 回到 §19 时代的历史值，「差 43 MiB」那类失败消失 |

§19 记的「43 MiB 之差换来 22 秒冷读」和 §30.6 记的「停放准入 = min(cache-mib, 可用 − floor)」，那个 floor 一直被误认为是固定的 2560，实际是**被 ram_keep 抬上去的**。这一条纠正了 §19/§30.6 的口径。

### 34.7 三个踩到的坑

**① 512 被 Control 当作默认值抬到 960；这不是不能绕过的引擎硬下限。** `qwen4_kind.py:433-447` 调用 `raised_default_vram_reserve()`；该函数只在 512 仍是自动生成值、且没有被 `user_args` 标记为用户选择时，才按 12 GiB 显卡的 WDDM 策略抬到 **960 MiB**。配置中只把 512 放在 `args` 里不够。明确选择应写入顶层 `user_args`。960 是 Control 的保守策略值，目的是避免 WDDM 显存分页；不是 Windows 或引擎不可覆盖的数值下限。

当时实际生效的 960 MiB、MTP draft head（178 MiB）和 post-cache 缓冲（192 MiB）都会影响自动专家缓存槽数。**3,506 是当时这组实际预留下的缓存数，不应视作 512 生效后仍固定不变的上限**；需要以新启动日志为准。

**② `Engine.restart()` 不重读配置。** `serve/server.py:1384` 的 `restart()` 复用 `self.spawn` 缓存的 argv 与 env，改 JSON 后即使 control 自动重启引擎也吃不到新值。**改 env 必须重启 control 本身**。

**③ `strata runtime start/stop` 用不了。** 它要求 `strata models list` 里注册过的 profile，而 `strata models list` 只有 `gyro-gyro-s`；IQ4_XS 是手写 cli.json 走 `strata serve --config`，不属于注册模型。停止服务只能靠 bat 窗口的 Ctrl+C，或对引擎进程发 `CTRL_BREAK_EVENT`（`CTRL_C_EVENT` 会被吞，实测无效）。

### 34.8 遗留

- **冷启动仍有约 10 秒的系统基线漂移**：arena 判定期间可用内存从 20.64 掉到 19.24 GiB（引擎自己的权重分配所致）。ram_keep=2 的余量约 1 GiB，若哪天系统基线再涨 1 GiB，会重新掉回降级模式。判断方法就是启动日志里有没有 `not enough RAM for the expert arena`。
- 本轮已把 `--vram-reserve-mib 512` 标记为显式用户选择；重新启动前尚未确认 512 的实际运行效果。若出现 WDDM 显存分页或显示卡不稳定，可恢复 960 MiB。
- §33 的新 MTP 预测头在真实散文任务上接受率 70.4%，与旧头的 79.5% 不同口径（旧数据来自长输出任务），需要同 prompt 对照才能定论。

## 35. 2026-12-09 显存预留 512 MiB 的显式覆盖

### 调查结论

上一节把 960 MiB 误记成不可覆盖的“硬下限”，现更正：它是新版 Control 的 Windows/WDDM 默认保护策略。当前 CLI JSON 原本在 `args` 中有 `--vram-reserve-mib 512`，但没有 `user_args`；Control 因此把它识别为自动生成的默认值，并按 12 GiB 显卡的 `wddm_reserve_floor_mib()` 改成 960。实际 19:40 启动命令记录为 `--vram-reserve-mib 960`。

Control 的 `user_args.py` 规定，`user_args` 是用户明确选择的参数，启动时会覆盖自动生成参数；`qwen4_family.py:1265-1277` 也明确跳过被 `user_args` 标记的显存预留值。因此本次在 CLI JSON 顶层加入：

```json
"user_args": [
  "--vram-reserve-mib",
  "512"
]
```

`STRATA_RAM_KEEP_GIB=2` 保持不变，它与显存预留分别控制 RAM 保留与 VRAM 保留。20:03 的启动日志（在 JSON 的 RAM_KEEP 改为 2 之后、加入本节 `user_args` 之前）确认 RAM_KEEP=2 已生效：引擎报告 `--ram-keep-gib 2.00`，memory guard floor 为 2560 MiB；但实际 argv 仍是 `--vram-reserve-mib 960`。该次日志还显示 Arena 载入 16.25 GiB，但整块 `cudaHostRegister` 失败，只有约 13 GiB 分片锁定，不能称为全量锁页。现在新增的 `user_args` 尚未在新进程中验证；下一次应彻底停止并重新启动 CLI Control，再检查 engine argv 是否显示 `--vram-reserve-mib 512`，并记录自动专家缓存槽数及剩余显存。将 512 生效会撤掉 Control 对 960 MiB 的 WDDM 保护余量，存在显存被系统分页到共享内存的风险，本次按用户指定值执行。

依据：`control/serve/qwen4_kind.py:433-447`、`control/strata_control/qwen4_family.py:1249-1277`、`control/strata_control/user_args.py:7-9`。本次未启动模型。

## 36. 2026-12-09 旧 Q8 MTP 运行时退役准备

- 当前 CLI JSON 的 `qwen4_mtp` 已指向 `mtp-rt-1207`（Q5_K/Q5_K）；当前引擎日志也确认加载该新头。旧 `mtp-rt` 不再是运行时使用路径。
- 启动 BAT 原先仍对旧目录的 `dense.bin`、`experts.bin` 做存在性检查，会在启动服务前误报缺文件。本次已把检查路径改到 `mtp-rt-1207`，并增加 `draft_vocab.bin` 的存在性检查。
- 旧 `mtp-rt` 目录**已经不存在了**（22:10 实测 `ls -d mtp-rt*` 只剩 `mtp-rt-1207`，全盘 `find` 也只找到它一个）。本节原先写的"本次没有删除、约占 0.86 GiB、用户计划自行清理"与磁盘实际不符，已更正。
- 后果：§33 写的"把 JSON 路径改回旧头即可回退"**已经失效**。Q8_0 头若要回退，只能重新从 sidecar（`mtp-Qwen4-35B-A3B-Q8_0.gguf`）打包，或重新下载旧运行时。
- 新头此前测试可正常运行；已观察到短请求 MTP 接受率 90%，后续长任务汇总约 79%，但这不是与旧 Q8 头同提示词的 A/B 对照。
- 本次未启动模型；BAT 变更仍需下一次实际启动确认。

## 35A. 2026-12-09 20:37 取消 `SeLockMemoryPrivilege` 授权 + 显存预留改由 `user_args` 钉住

### 35.1 授权取消，但 arena 完全没受影响

用户撤销了 `SeLockMemoryPrivilege`（锁定内存页）的授权。重启后启动日志与授权期间**逐字一致**：

```
expert arena: locked 2497 MiB via working-set minimum + VirtualLock;
  cudaHostRegister of the whole arena FAILED (out of memory); 34 slices pinned (13 GiB);
  large pages skipped (STRATA_NO_LARGEPAGES); using 4 KB pages
loaded 16.25 GiB at 1.83 GiB/s
```

`locked 2497 MiB`、`34 slices`、`13 GiB pinned`、`16.25 GiB` 四项一个都没变。

**原因**：这个权限只服务于**大页**（`VirtualAlloc` + `MEM_LARGE_PAGES`，`GetLargePageMinimum = 2097152`）。而 `STRATA_NO_LARGEPAGES=1` 从 20:00 起就把大页关掉了，arena 的驻留走的是另一条路——"抬高 working-set 最小值 + `VirtualLock`"，这条路不需要该权限。

**结论**：
- 取消授权 = 回到 19:02 之前的状态，那正是 arena 一直正常工作的状态。
- `STRATA_NO_LARGEPAGES=1` 现在是**冗余保险**，但**建议保留**：万一以后重新授权，0.1.77 在大页路径上是启动即崩（`0xc0000005`，偏移 `0x87a321`，见 §34.3）。
- 19:28 那次崩溃的定性可以确认了：不是权限没生效，而是**权限生效后引擎真的走了大页，然后崩在 `VirtualAlloc` 里**。

### 35.2 `user_args` 钉住 512，槽位回到 3,781

20:13 配置新增了一个字段：

```json
"user_args": ["--vram-reserve-mib", "512"]
```

`raised_default_vram_reserve()`（`qwen4_family.py:1265`）的判断是：

```python
if floor is None or flag not in out[:-1] or flag in [str(a) for a in (mine or [])]:
    return out, None          # 不抬
```

`--vram-reserve-mib` 一旦进了 `user_args` 就被视为"人自己定的数"，跳过抬升。于是：

| 项目 | 抬到 960 时 | `user_args` 钉 512 后 |
|---|---:|---:|
| 引擎报告的 reserved | 960 MiB | **512 MiB** |
| `expert_slots` | 3,506 | **3,781**（+275） |
| `expert_cache_mib` | 5,697 | **6,144** |
| `vram_free_mib` | 1,051 | **610** |

**风险提示（未观察到伤害，但要记着）**：610 MiB 已经低于 960 MiB 的 WDDM 安全线，引擎启动时会明确警告 `960 MiB ... below the point where the display driver pages GPU memory to RAM`。理论上驱动可能把显存页到内存，代价是偶发的 decode 抖动。实测 24 条请求 decode 中位 75.6、最低 70.5，**没有出现抖动**。若以后看到掉帧或突然的 50 tok/s 以下的尖峰，第一个怀疑对象就是这里——把 `user_args` 删掉即可回到 3,506 槽。

### 35.3 实测：确实"跟之前差别不大"，因为没有差别可找

用户反馈"聊了几轮感觉跟之前差别不大"。取最近 24 条请求统计，结论是**用户的感觉是对的，而且这不是故障**：

| 指标 | 最近 24 条 | 历史基线 | 判定 |
|---|---:|---:|---|
| decode 中位（gen ≥ 50，n=22） | **75.6 tok/s** | §18 的 75.3 | 持平 |
| decode 均值 | 77.8 tok/s | — | — |
| decode 区间 | 70.5–105.4 | §11 的 73.0 | 正常 |
| 草稿接受率 中位 | 78.5% | §33 的 79.5 / 80.0 | 持平 |
| prompt 复用率 中位 | **97.8%** | — | 缓存生效 |
| 冷 prefill 中位（新读 ≥ 500，n=13） | 1,354.8 tok/s | §18 的 1,373 | 持平 |

大块冷读明细（这些才是真正能被感知到的等待）：

| 新读 tokens | 耗时 | 速度 | prompt 总量 |
|---:|---:|---:|---:|
| 13,588 | 7,475 ms | 1,818 tok/s | 13,588 |
| 20,715 | 12,457 ms | 1,663 tok/s | 34,055 |
| 21,334 | 13,634 ms | 1,565 tok/s | 62,215 |
| 27,253 | 18,620 ms | 1,464 tok/s | 91,449 |
| 9,002 | 6,835 ms | 1,317 tok/s | 107,913 |

**结论**：`0.1.77 + arena` 与 `0.1.74` 在 decode 和 prefill 上都落在同一区间，恢复 arena 买到的是"冷 prefill +20%"和"+275 槽"，不是 decode 提速。之前感觉到的"变慢"来自降级模式下的 4.6 GiB 文件层，那部分已经修掉了；修掉之后回到历史水平，所以**感觉不到更快也是正常的——本来就没有更快，只是回到了原来的速度**。

### 35.3.1 请求级证据：文件层读数全为 0

`/metrics` 的 `requests` 里每条都有 `file_mb` / `ram_blobs` / `file_blobs`。12 条请求全部是 **`file_mb = 0.0`**——专家一个字节都没从文件层取。对比降级模式那次启动的日志行 `4.6 GiB of experts read from the files`，这是 arena 真正生效的最硬证据，比看 `arena_mib` 更直接。

| prompt | 生成 | decode | 首 token | 专家缓存命中 | 复用 | file_mb |
|---:|---:|---:|---:|---:|---:|---:|
| 112,208 | 841 | 74.5 | 3.28 s | 89.7% | 108,097 | 0.0 |
| 107,913 | 185 | 78.4 | **6.87 s** | 84.6% | 98,911 | 0.0 |
| 98,735 | 177 | 73.3 | 0.78 s | 89.6% | 98,065 | 0.0 |
| 97,575 | 491 | 73.5 | 0.47 s | 90.1% | 97,553 | 0.0 |
| 96,972 | 582 | 75.2 | 1.09 s | 88.9% | 96,006 | 0.0 |
| 95,412 | 595 | 70.5 | 2.47 s | 89.5% | 92,591 | 0.0 |
| 92,327 | 265 | 70.6 | 0.43 s | 87.3% | 92,305 | 0.0 |
| 91,449 | 857 | 73.8 | **18.66 s** | 89.2% | 64,196 | 0.0 |
| 63,942 | 255 | 79.3 | 1.06 s | 88.7% | 63,080 | 0.0 |
| 62,876 | 205 | 72.0 | 0.41 s | 85.9% | 62,851 | 0.0 |
| 62,527 | 325 | 74.1 | 0.24 s | 90.2% | 62,496 | 0.0 |
| 62,410 | 87 | 75.5 | 0.38 s | 82.6% | 62,315 | 0.0 |

- **专家缓存命中率**：中位 **89.1%**，均值 88.0%，最低 82.6%（3,781 槽 = 36.9% 覆盖率下，路由到的专家约九成在 GPU 里）。
- **首 token 延迟**：中位 **0.92 s**，除两笔外全在 0.24–3.28 s。两个异常值各有明确原因：`91,449` 那笔要冷读 27,253 个新 token（18.66 s），`107,913` 那笔要冷读 9,002 个（6.87 s）。
- 也就是说，日常对话里"等"的部分中位不到 1 秒，感知上的慢只出现在**一次灌入大量新内容**的时候。

### 35.4 真正剩下的延迟来源

97.8% 的复用率说明会话缓存已经把能省的都省了，剩下的冷读只来自三类必然事件：

1. **压缩后的重写**：§30.5 把阈值提到 75%，压缩次数少了，但每次压缩仍要重读整段历史。
2. **新会话 / 跨窗口**：8 个槽位，每格约 20 KB/token，1024 MiB 预算装不下 100K 以上的会话。
3. **工具结果灌入**：一次 27K 的冷读就是 18.6 秒，这是 prefill 吞吐（约 1.5K tok/s）的物理上限。

要再快只剩三条路：换更小的量化（IQ3 级，质量有损）、换卡（更多显存 → 更多槽 + 更大 KV）、砍上下文（少灌原文）。**不建议再在参数层面折腾**——§27 那一小时的扫参已经证明，除 `--ple-io direct` 外的调整都在噪声带内。

### 35.5 当前状态快照（20:37）

```
engine 0.1.77 | context 262144 | kv int8 | prefill_cap 2048 | drafting mtp (spec 2, mtp-rt-1207)
arena_mib 16,640 (16.25 GiB 全驻留，文件层 0) | expert_slots 3,781 | expert_cache_mib 6,144
vram_free_mib 610 | conversation_cache_min_free_mib 2,560 | ram_keep 2 GiB
env: STRATA_RAM_KEEP_GIB=2, STRATA_NO_LARGEPAGES=1, STRATA_RESIDENT_HEADROOM_GIB=1
user_args: --vram-reserve-mib 512
```

## 36A. 2026-12-09 20:45 为什么吃不到官方的「百分之几」：MTP 被降量化 + DFlash2 未启用

### 36.1 官方的口径（0.2.29 = Control 0.1.77 + 引擎 0.1.77）

发布说明给出两处性能收益，都是实测百分比：

| 项目 | 官方数据 | 测试卡 |
|---|---|---|
| **新 MTP 草稿层**（Qwen 2026-12-07 权重） | +6.2% ~ +13%，平均约 **+7.4%** | RTX PRO 6000 385→414、5090 Laptop 201→217、Radeon R9700 152→163、RX 7900 XT 98→111 等 11 组 |
| **DFlash2 草稿**（可选） | **1.05× ~ 1.27×**，且比 MTP 少约 800 MB 显存 | UD-Q4_K_XL 338→399（1.23×）、5080 312→393、4090 344→403 等 |

注意测试卡全是 PRO 6000 / 5090 / 4090 / 5080 这一档，**A3000 Laptop 不在列表内**；官方绝对速度 200–450 tok/s，本机是 75 tok/s，瓶颈不同（显存带宽 + 专家缓存命中率），投机采样的边际收益本来就小。但即便打对折，也该有 3% 左右，实测只有 +0.4%，所以问题不在"卡太弱"。

### 36.2 根因一：新 MTP 运行时被降到了 Q5_K

`mtp-rt-1207` 的头部与旧 `mtp-rt` 对比：

| | 旧 `mtp-rt` | 新 `mtp-rt-1207` |
|---|---|---|
| `gu_type` / `d_type` | **8**（Q8_0） | **13**（Q5_K） |
| `experts.bin` | 855,638,016 B | 553,648,128 B（−35%） |
| `dense.txt` 行数 | 29 | **26（少 3 个张量）** |
| 启动日志 | `draft layer loaded (native **Q8_0/Q8_0**), 927 MiB of VRAM (experts 816, dense 66)` | `draft layer loaded (native **Q5_K/Q5_K**), 637 MiB of VRAM (experts 528, dense 61)` |

成因：§33 是用 `qwen4_mtp_rt.py --experts native` 从**分片 1 的 `blk.40`** 生成的，而 IQ4_XS 分片里 `blk.40` 存的就是 Q5_K（SC117 补丁只能写进既有张量的槽位，格式受分片约束）。旧 `mtp-rt` 是 Q8_0，因为它来自 Unsloth 的独立 MTP sidecar（`mtp-Qwen4-35B-A3B-Q8_0.gguf`），不是从分片抽的。

**这就是"新张量 + 低精度存储"**：张量值是对的（SC117 原位嫁接官方 1207 权重，882/882 张量 blake2b 审计一致），但存储精度从 Q8_0 掉到 Q5_K，草稿质量被量化吃掉。实测草稿接受率 79.5% → 80.0%（+0.5pp），decode 75.3 → 75.6（+0.4%），与"精度损失抵消了新权重的收益"完全吻合。

**官方工具不会修**：`strata drafting refresh --check` 返回 `nothing to do`——它只看张量版本，不看量化格式。

**要吃到这 7.4% 的唯一正路**：取 Unsloth `MTP/mtp-Qwen4-35B-A3B-Q8_0.gguf`（1207 版，约 1.7 GB），用 `qwen4_mtp_rt.py --gguf <sidecar> --experts q8_0` 重建运行时。
**不要**用 `--experts q8_0` 从现有 Q5_K 重打包——那是升采样，精度回不来。
代价：草稿层显存 637 → 927 MiB（+290），当前 VRAM 余量 610 MiB 会被吃掉，槽位要掉约 180。

### 36.3 根因二：DFlash2 因为找不到 `draft_vocab.bin` 被判不可用

逐层排查结论：

| 检查项 | 结果 |
|---|---|
| `ENGINE_SERVES_DFLASH2` | `True`（`drafting.py:1317`） |
| `engine_reads_qwen4_dflash2(0.1.77 的 strata.exe)` | **`True`** |
| `qwen4_arch_ok("cuda")` | `True`（A3000 是 CC 8.6，门槛 7.5） |
| `drafting plan --config ... --mode dflash2` | **`Drafting: MTP (DFlash2 isn't available in this mode)`** |

那句提示的真实来源是 `NOT_SERVED = NOT_HERE`（`drafting.py:1345`），而 `decide()` 在 `drafting.py:2142` 的判据是：

```python
reason = NOT_HERE if (blocked or not vocab_here) else NOT_DOWNLOADED if not qwen4_pack_ready(...) else ""
```

**上面这条判断是错的，21:30 插桩复现后已更正。** 直接调 `decide()` 打印真实入参：

```
vocab_target(data) = {MODELS_DIR}\dflash2\draft_vocab.bin   exists: True
vocab_path         = {MODELS_DIR}\dflash2\draft_vocab.bin
blocked_by         = False
qwen4_pack_ready   = False
DECIDE => Decision(drafter='mtp', note="the DFlash2 drafter isn't downloaded yet")
```

三处纠正：

1. `vocab_target(data_dir)` 指向的是 `<data_dir>\dflash2\draft_vocab.bin`，不是模型根目录；而 `models\dflash2\draft_vocab.bin` **本来就存在**。当初用 `find -iname "*dflash*"` 没找到它，是因为文件名 `draft_vocab.bin` 里不含 "dflash"，属于检索式写错。
2. `shipped_vocab()` 也存在（`control\data\draft_vocab.bin`），所以 `vocab_path()` 四步里第 3、4 步都能命中，`vocab_here` 一直是 `True`。
3. 因此 `decide()` 落到的是 **`NOT_DOWNLOADED`**（"the DFlash2 drafter isn't downloaded yet"），不是 `NOT_HERE`。命令行那句 `DFlash2 isn't available in this mode` 来自另一条路径（`NOT_SERVED = NOT_HERE`，`drafting.py:1345`），与 `vocab` 无关。

**结论：DFlash2 当时唯一的障碍就是 Qwen4 的 pack 没下载，没有任何结构性阻塞。** 补一条操作提醒：`models\dflash2\draft_vocab.bin` 是给 `qwen3.8-flash-next` 那套 pack 用的，与 Qwen4 无关，不要误当成"已经就绪"。

### 36.4 附带确认：Control 0.1.78 不在发布说明里

`control/VERSION` 是 0.1.78，而 0.2.29 的发布说明配套的是 Control 0.1.77。0.1.78 是 notes 之后的一版小补丁，说明里没有它的独立性能条目。`components/.updates/state.json` 记录 2026-12-09 17:43 从 0.1.74.1 升到 0.1.78。

### 36.5 结论与待办

- 官方"百分之几"的结论**没有错**，但它成立的前提是 **Q8_0 草稿层**和**大显存卡**，两条我们都不满足。
- 本机实测 +0.4% 不是"官方吹牛"，是**降量化把收益吃掉了**，这条有量化类型和文件大小两重证据。
- 待验证（都要下载 + 重启 + 基准，尚未执行）：
  1. Q8_0 MTP 重建（+7.4% 期望，代价 −180 槽）
  2. DFlash2 pack（1.05–1.27× 期望，代价 0.8 GB 下载，可能还省 800 MB 显存）
- 两条都做完才能判断 0.1.77 在本机的真实上限。

## 37. 2026-12-09 预测头对照：MTP2 / MTP3 / DFlash2 spec 6

本轮针对 Qwen4-35B-A3B UD-IQ4_XS，使用精确 11,999-token 与 31,980-token prompt。每种头、每种长度各跑一次未缓存请求，并完全相同重放一次测缓存。高思考预算固定 384 tokens；每个 API 请求在引擎日志内含思考段和作答段两次生成，decode 与接受率按两段汇总，API 耗时按客户端端到端计时。

| 输入 | 预测头 | 冷 prefill | 冷 decode | 冷接受率 | 冷任务耗时 | 重放前缀复用 | 重放 decode / 耗时 |
|---:|---|---:|---:|---:|---:|---:|---:|
| 12K | MTP2 | 1,688.8 tok/s | 74.9 tok/s | 77.8% | 16.85 s | 11,995/11,999 | 79.4 tok/s / 7.58 s |
| 12K | MTP3 | 1,626.8 tok/s | **85.4 tok/s** | 74.3% | **15.11 s** | 11,995/11,999 | **90.1 tok/s / 7.03 s** |
| 12K | DFlash2 spec 6 | 1,692.1 tok/s | 80.2 tok/s | **88.7%** | 15.75 s | 11,995/11,999 | 85.2 tok/s / 9.78 s |
| 32K | MTP2 | 1,731.5 tok/s | 74.1 tok/s | 75.2% | 27.00 s | 31,976/31,980 | 75.7 tok/s / 10.39 s |
| 32K | MTP3 | 1,730.4 tok/s | **86.5 tok/s** | 75.0% | **26.52 s** | 31,976/31,980 | **84.8 tok/s / 7.75 s** |
| 32K | DFlash2 spec 6 | 1,762.1 tok/s | 78.4 tok/s | **88.0%** | 26.74 s | 31,976/31,980 | 82.1 tok/s / **7.10 s** |

### 判断

- 本次 **MTP3 的 decode 最快**；MTP3 冷任务在 12K/32K 均领先。DFlash2 spec 6 的接受率最高，但没有转化为最高 decode，接受率不能独立预测吞吐。
- 冷 prefill 三者接近，约 1.63–1.76K tok/s；重放时只重读 4 tokens，前缀复用率 99.97–99.99%。
- MTP 启动后 GPU 专家缓存 3,781 槽 / 6.00 GiB；DFlash2 为 3,946 槽 / 6.26 GiB。DFlash2 因草稿权重占显存更少而多得到约 165 槽，比较结果包含这项实际分配差异。
- DFlash2 pack 已按 Q4_0 selector 转换并校验，SHA-256 `5998c27230a728413d0011a3f9522ea9f856b1ccd8d7f078c4a3335b62ff008b`；本机实际参数 `--spec 6 --draft-conf 0.8 --draft-tap block-input`。`--spec 6` 是尝试窗口，不是每轮保证接受 6 tokens。
- 正式 CLI JSON 原本为 `drafting: "off"`；本轮的三份隔离测试配置显式启用对应 drafter。正式启动配置与 BAT 未修改。结果和原始日志见 `{LOCAL_LLM_DIR}\TEST\Qwen4-Drafter-Comparison\RESULTS.md`。

本轮是每种头每种长度一次独立冷请求加一次重放，采样温度 1.0，主要用于方向判断，不等于长期平均。所有请求正常结束，未截断。
## 38. 2026-12-09 MTP4 同条件追加测试

沿用第 37 节的模型、提示词、任务请求、上下文、KV、Vision、缓存、Prefill、采样与资源参数，仅将 MTP spec 从 3 改为 4。实际启动行确认使用 --mtp .../mtp-rt-1207 --spec 4 --spec-min-p 0.5，且启动日志显示 MTP windows up to 4 tokens。GPU 专家缓存仍为 3,781 slots / 6.00 GiB。

| 输入 | 阶段 | Prefill | Decode | 接受率 | GPU 专家命中 | API 耗时 |
|---:|---|---:|---:|---:|---:|---:|
| 12K | 冷 prompt | 1,676.2 tok/s | 84.8 tok/s | 411/628 = 65.5% | 89.8% | 15.93 s |
| 12K | 原样重放 | 仅 4 tokens 需重读 | 88.1 tok/s | 402/606 = 66.3% | 90.1% | 8.15 s |
| 32K | 冷 prompt | 1,749.8 tok/s | 83.3 tok/s | 436/702 = 62.1% | 90.7% | 27.85 s |
| 32K | 原样重放 | 仅 4 tokens 需重读 | 83.5 tok/s | 390/613 = 63.6% | 89.5% | 8.48 s |

与第 37 节 MTP3 冷请求相比，MTP4 的 Decode 分别为 84.8/83.3 tok/s，MTP3 为 85.4/86.5 tok/s；MTP4 接受率为 65.5%/62.1%，低于 MTP3 的 74.3%/75.0%。任务耗时也略长。重放的主 prompt 缓存复用率为 99.97% 和 99.99%。

结论：MTP4 已确认生效，但这组数据没有显示它优于 MTP3，不据此更改正式启动配置。每种长度仅一条冷请求，结果作为方向性记录。测试配置、引擎原始日志和请求结果位于 {LOCAL_LLM_DIR}\TEST\Qwen4-Drafter-Comparison 对应的 configs/mtp4.json、logs/mtp4.log、results/mtp4-requests.json。


## 39. 2026-12-09 正式基线切换为 MTP3

根据第 37–38 节的同条件实测，将正式 Qwen4-35B-A3B UD-IQ4_XS CLI 基线设为 MTP3。MTP3 冷 Decode 在 12K/32K 为 85.4/86.5 tok/s，MTP4 为 84.8/83.3 tok/s；MTP4 接受率更低，任务耗时略长，因此选择 MTP3。

修改文件：
- {STRATA_DIR}\strata-qwen4-35b-ud-iq4-xs-cli.json：drafting=mtp，qwen4_mtp_mode=on，qwen4_mtp_spec=3，mtp=true；args 中 --spec 同步设为 3。现有 MTP sidecar 路径仍指向模型目录的 mtp-rt-1207。
- {STRATA_DIR}\start-qwen4-35b-ud-iq4-xs-local-api.bat：启动横幅中的预测头说明从 spec 2 更新为 spec 3。该 BAT 通过 CLI 启动时读取上述 JSON。

Control 的只读 serve --plan 已解析正式配置，实际 engine argv 包含 --mtp ...\mtp-rt-1207 --spec 3 --spec-min-p 0.5，计划状态标注为 Drafting: MTP。未启动模型，本次只做配置解析核对；其他模型配置、测试配置及正式模型权重未改。


## 40. 2026-12-09 22:15 对第 37–39 节数据的独立复核

### 40.1 数据一致性

逐行核对了 `{LOCAL_LLM_DIR}/TEST/Qwen4-Drafter-Comparison/results/metrics.csv`（18 行：4 变体 × 2 长度 × 冷/重放）与 RESULTS.md 的表格，**prefill、decode、接受率、GPU 专家命中率、API 耗时五项全部一致**，没有转录误差。四份测试配置的实际参数也与正文描述相符：

| 配置 | `drafting` | 生效 spec | 来源 |
|---|---|---:|---|
| `mtp2.json` | mtp | 2 | `qwen4_mtp_spec: 2` |
| `mtp3.json` | mtp | 3 | `qwen4_mtp_spec: 3`（args 里仍是 2，由字段覆盖） |
| `mtp4.json` | mtp | 4 | `qwen4_mtp_spec: 4` 与 args 的 `--spec 4` |
| `dflash6.json` | dflash2 | 6 | `user_args` 的 `--spec 6` 覆盖 args 的 2 |

### 40.2 本轮最大的单点收益是 spec 3，不是换头

MTP2 → MTP3 的冷 decode 提升：

| 输入 | MTP2 | MTP3 | 提升 |
|---|---:|---:|---:|
| 12K | 74.9 | **85.4** | **+14.0%** |
| 32K | 74.1 | **86.5** | **+16.7%** |

这个幅度**超过官方新 MTP 权重声称的 +7.4%**，而且不需要任何下载——用的是现有的 Q5_K `mtp-rt-1207`。也就是说 §36.2 里"要吃到 7.4% 只能重建 Q8_0 头"的结论被这组数据部分推翻：**先把 spec 从 2 提到 3，收益更大且零成本**。Q8_0 重建仍可作后续叠加项，优先级降到 spec 调优之后。

### 40.3 接受率不能单独代表吞吐（本轮最强的反例）

| 变体 | 12K 接受率 | 12K decode | 32K 接受率 | 32K decode |
|---|---:|---:|---:|---:|
| MTP2 | 77.8% | 74.9 | 75.2% | 74.1 |
| MTP3 | 74.3% | **85.4** | 75.0% | **86.5** |
| MTP4 | 65.5% | 84.8 | 62.1% | 83.3 |
| DFlash2 spec 6 | **88.7%** | 80.2 | **88.0%** | 78.4 |

两条反直觉但自洽的观察：

1. **MTP3 接受率低于 MTP2，decode 却高 14–17%**。原因是接受率是"每个草稿被接受的比例"，而吞吐取决于"每个验证步净赚多少 token"。窗口从 2 放宽到 3，单步多验证一个 token，即使比例略降，绝对收益仍是正的。
2. **DFlash2 接受率最高（88%）却最慢**（仅高于 MTP2）。spec 6 的验证成本最高，88% 的接受率抵不过每步 6 个候选的验证开销。

所以以后评估预测头**不能只看接受率**，必须看 decode 与任务耗时。§33 当初用接受率（80.0% vs 79.5%）判断"新头未退化"是对的，但用接受率判断"有没有提升"是不够的。

### 40.4 唯一值得补测的格子：DFlash2 的 spec 深度

本轮 DFlash2 只测了 `spec 6`，而 MTP 的最优点明确落在 **3**（4 反而全面回落：decode −0.7%/−3.7%，接受率 −8.8/−12.9 个点）。既然 MTP 在深度 4 就开始劣化，DFlash2 的 6 很可能同样越过了最优点。

DFlash2 在 spec 6 下是 80.2 / 78.4，落后 MTP3 约 6% / 9%；但它的接受率比 MTP3 高 14 个百分点。**如果 DFlash2 在 spec 3–4 能把接受率维持在 85% 以上，而验证成本减半，它有机会反超 MTP3。** 这是当前唯一没有被排除的可能性，建议补测 `dflash3` / `dflash4` 两格（各 2 长度 × 冷+重放，约 4 次启动）。

顺带一条显存账：DFlash2 启动后 GPU 专家缓存 **3,946 槽 / 6.26 GiB**，MTP 为 **3,781 槽 / 6.00 GiB**，多出 165 槽。所以 DFlash2 的 80.2 已经包含了"多 165 槽"这份实际收益，仍不及 MTP3——这一点让"DFlash2 在 spec 6 下不如 MTP3"的结论更硬。

### 40.5 记录维护

- **第 35、36 节曾各出现两次**：codex 写的（显存预留 512、旧 Q8 运行时退役）在前，我写的（SeLockMemoryPrivilege 取消、官方收益为何吃不到）在后，物理顺序交错。**已于 22:32 处理**：把我那两节改编号为 **35A / 36A**（插入式编号，零级联），codex 的 35/36/37/38/39 与我的 40 全部保持原号，因此 codex 第 38 节"沿用第 37 节"、第 39 节"根据第 37–38 节"两处引用仍然有效。代价是编号不是严格连续升序，换来的是不触发连锁重编。
- 本节已更正两处与磁盘实际不符的记录：§36 关于 `mtp-rt` 未删除的说法（实际已不存在），以及我 §36.3 关于 DFlash2 卡在 `vocab_here` 的误判（实际只是 pack 没下载）。

### 40.6 当前状态

```
引擎：未运行（22:11 检查无 strata.exe、8105 无监听）
正式配置：drafting=mtp | qwen4_mtp_mode=on | qwen4_mtp_spec=3 | args 的 --spec=3
         qwen4_mtp=...\mtp-rt-1207 | user_args=["--vram-reserve-mib","512"]
BAT：三处检查均指向 mtp-rt-1207\{dense.bin, experts.bin, draft_vocab.bin}，文件齐全
模型目录：mtp-rt 已不存在；dflash2-qwen4-official 占 967 MB
```

**spec 3 尚未在真实进程里生效**——第 39 节只做了 `serve --plan` 的静态解析，没有启动模型。下一次启动才能验证：启动日志应出现 `MTP windows up to 3 tokens`，且 GPU 专家缓存应为 3,781 槽 / 6.00 GiB。

## 41. 2026-12-09 DFlash2 spec 3 / 4 对照 spec 6

按第 37 节相同流程，用 DFlash2 spec 3、4 与先前 spec 6 比较；三档均固定 draft-conf 0.8、同一 DFlash2 pack、上下文 256K、相同 12K/32K prompt 和请求参数，每种长度另做原样重放。正式配置仍保持 MTP3。

| spec | 输入 | 冷 Prefill | 冷 Decode | 接受率 | GPU 专家命中 | 冷 API 耗时 |
|---:|---:|---:|---:|---:|---:|---:|
| 3 | 12K | 1,692.5 tok/s | 75.9 tok/s | 88.1% | 89.7% | 16.50 s |
| 4 | 12K | 1,699.1 tok/s | 75.4 tok/s | 84.8% | 90.4% | 17.45 s |
| 6 | 12K | 1,692.1 tok/s | 80.2 tok/s | 88.7% | 89.4% | 15.75 s |
| 3 | 32K | 1,757.0 tok/s | 74.1 tok/s | 81.7% | 90.3% | 28.68 s |
| 4 | 32K | 1,757.0 tok/s | 80.5 tok/s | 86.9% | 90.5% | 27.21 s |
| 6 | 32K | 1,762.1 tok/s | 78.4 tok/s | 88.0% | 89.7% | 26.74 s |

原样重放分别复用 11,995/11,999 和 31,976/31,980 prompt tokens。完整重放 decode、接受率、GPU 命中与耗时记录见测试报告和 metrics.csv。

判断：spec 6 在 12K 冷请求领先，但在 32K 冷请求低于 spec 4 约 2.7 tok/s；接受率更高却没有带来更快 Decode。三个 DFlash 窗口的 GPU 专家缓存都约 6.26–6.27 GiB，差异可忽略。当前单次样本提示 spec 4 可能更适合较长 prompt，但还不足以认定 spec 6 普遍过宽。正式 MTP3 基线未改。


## 42. 2026-12-09 22:32 六变体全矩阵复核：MTP3 结案，DFlash2 出局

本节把第 37、38、41 三节的 24 条请求（6 变体 × 2 长度 × 冷/重放）合并成一张表，给出排序、噪声界和最终取舍。原始数据 `{LOCAL_LLM_DIR}/TEST/Qwen4-Drafter-Comparison/results/metrics.csv`，逐行与三节正文核对一致。

### 42.1 冷 prompt（decode tok/s）

| 变体 | 12K | 32K | 均值 | 接受率均值 | GPU 专家缓存 |
|---|---:|---:|---:|---:|---|
| **MTP3** | **85.4** | **86.5** | **86.0** | 74.7% | 3,781 槽 / 6.00 GiB |
| MTP4 | 84.8 | 83.3 | 84.1 | 63.8% | 3,781 槽 / 6.00 GiB |
| DFlash2 spec 6 | 80.2 | 78.4 | 79.3 | 88.4% | 3,946 槽 / 6.26 GiB |
| DFlash2 spec 4 | 75.4 | 80.5 | 78.0 | 85.9% | 3,947 槽 / 6.26 GiB |
| DFlash2 spec 3 | 75.9 | 74.1 | 75.0 | 84.9% | 3,946 槽 / 6.26 GiB |
| MTP2 | 74.9 | 74.1 | 74.5 | 76.5% | 3,781 槽 / 6.00 GiB |

### 42.2 原样重放（decode tok/s）

| 变体 | 12K | 32K | 均值 |
|---|---:|---:|---:|
| **MTP3** | **90.1** | **84.8** | **87.5** |
| MTP4 | 88.1 | 83.5 | 85.8 |
| DFlash2 spec 6 | 85.2 | 82.1 | 83.7 |
| DFlash2 spec 4 | 82.5 | 79.9 | 81.2 |
| MTP2 | 79.4 | 75.7 | 77.6 |
| DFlash2 spec 3 | 77.8 | 74.6 | 76.2 |

**MTP3 在四个格子里全部第一**（冷 12K、冷 32K、重放 12K、重放 32K），不是靠某一格撑起来的。

### 42.3 幅度与噪声界

先估噪声。同一个变体在 12K 与 32K 之间的离散（长度本身不该系统性偏向某个窗口）：

| 变体 | 12K | 32K | 同变体离散 |
|---|---:|---:|---:|
| MTP2 | 74.9 | 74.1 | 1.1% |
| MTP3 | 85.4 | 86.5 | 1.3% |
| MTP4 | 84.8 | 83.3 | 1.8% |
| DFlash2 spec 3 | 75.9 | 74.1 | 2.4% |
| DFlash2 spec 6 | 80.2 | 78.4 | 2.3% |
| DFlash2 spec 4 | 75.4 | 80.5 | **6.8%** |

多数在 1–2.5%，最差 6.8%。**取 5% 作为保守的单格噪声界**。按这个界判：

| 比较 | 冷态差异 | 判定 |
|---|---:|---|
| MTP3 vs MTP2 | +14.0% / +16.7% | **远超噪声，成立** |
| MTP3 vs 最好的 DFlash2（spec 6） | +6.5% / +10.3% | **超过噪声，成立** |
| MTP3 vs MTP4 | +0.7% / +3.8% | **在噪声内，不成立** |
| DFlash2 spec 4 vs spec 6（32K） | +2.7% | **在噪声内，不成立** |

两条要明确写下的更正：

- 第 39 节"选 MTP3 不选 MTP4"的**决策没错**（MTP3 四格全不输），但不能说 MTP4 更差——两者在噪声内。
- RESULTS.md 第 41 节判断里"spec 4 值得作为长 prompt 候选"**本数据不足以支撑**：它来自 2.7% 的差异，而同一变体在 12K/32K 之间就有 6.8% 的离散。

### 42.4 我在第 40.4 节的预测被证伪

第 40.4 节写过："如果 DFlash2 在 spec 3–4 能把接受率维持在 85% 以上而验证成本减半，它有机会反超 MTP3。"实测：

| DFlash2 | 冷 decode | 接受率 |
|---|---|---:|
| spec 3 | 75.9 / 74.1 | 88.1% / 81.7% |
| spec 4 | 75.4 / 80.5 | 84.8% / 86.9% |
| spec 6 | 80.2 / 78.4 | 88.7% / 88.0% |

接受率确实守在 82–88%，但 decode 全部落在 74–81，**没有一个深度接近 MTP3 的 85.4/86.5**。假设不成立。

**原因不是窗口深度，而是每步验证的固定开销**：DFlash2 的 drafter 结构与 MTP 不同，即便只验 3 个 token 也追不上。而且它拿到的 GPU 专家缓存还多 165 槽（3,946 vs 3,781），已经含着这份显存红利仍然更慢——劣势是结构性的。

**DFlash2 这条线可以结案**：6 种配置、2 个长度、冷+重放，MTP3 全胜。

### 42.5 接受率与吞吐是负相关，这条要记住

| 变体 | 冷接受率均值 | 冷 decode 均值 |
|---|---:|---:|
| MTP4 | 63.8% | 84.1 |
| MTP3 | 74.7% | **86.0** |
| MTP2 | 76.5% | 74.5 |
| DFlash2 spec 3 | 84.9% | 75.0 |
| DFlash2 spec 4 | 85.9% | 78.0 |
| DFlash2 spec 6 | 88.4% | 79.3 |

**接受率越高，decode 反而越低。** 不是悖论：接受率的分母是"提出的草稿数"，而吞吐 = 每步净增 token ÷ 每步耗时。DFlash2 用高接受率换来了更贵的验证步；MTP3 用较低的接受率换来了更便宜的验证步和更深的净收益。

**以后评估预测头只看 decode 与任务耗时，接受率仅作诊断。** §33 当年用接受率（80.0% vs 79.5%）判断"新头没退化"是够用的，但用它判断"有没有提升"会得出反向结论。

⚠️ 这条"负相关"只在**同一类文本**上成立，别外推。§42.9.3 的分段数据显示：换到更可预测的文本（思考段），DFlash2 的 89% 接受率就能追平 MTP3 的 85%；文本越自由，MTP 的接受率塌得越快、DFlash2 的优势越大——但它的步成本是常数，所以最终仍取决于"净增 token ÷ 步成本"这一比值。

### 42.6 任务耗时的现实：长上下文几乎没变

| 场景 | MTP2 | MTP3 | 变化 |
|---|---:|---:|---:|
| 12K 冷任务总耗时 | 16.85 s | 15.11 s | **−10.3%** |
| 32K 冷任务总耗时 | 27.00 s | 26.52 s | **−1.8%** |

32K 下几乎没变，因为 prefill 占了大头：MTP3 的 32K 冷任务里 `main_prefill_ms` = 18,481 ms，占 26,523 ms 的 **69.7%**；12K 时是 7,376 / 15,113 = **48.8%**。

所以 **decode 的 14–17% 提升，在长上下文任务上只剩 1–2% 的端到端收益**。真正能体感到的是"短 prompt + 长输出"——写代码、长文生成、长思考链。这和 §34.5 的结论一致：长上下文时用户的等待主要花在 prefill 上。

### 42.7 prefill 与显存

- prefill 六变体全部落在 **1,626.8–1,762.1 tok/s**（跨 8.3%），与变体无对应关系 → 预测头不影响 prefill，与 §37 的判断一致。
- GPU 专家缓存：MTP 3,781 槽 / 6.00 GiB，DFlash2 3,946–3,948 槽 / 6.26–6.27 GiB。DFlash2 多 165 槽仍更慢。

### 42.8 结论

1. **正式基线 MTP3 正确，且是当前配置下的最优解**。四格全胜，对 MTP2 的 +14–17% 远超噪声。
2. **DFlash2 在本轮任务类型下结案**，不再投入。它在任何 spec 深度都追不上。**注意它的显存反而更省**：草稿层 399 MiB vs MTP 的 637 MiB，专家缓存多拿到 165 槽（3,946 vs 3,781）——所以"更占显存"这条理由不成立，否决它的只有速度。**适用范围见 §42.9：本轮只测了自由散文任务，正是官方文档说 DFlash2 偏弱的一类，不能据此判定它在代码 / JSON / 工具调用上也输。**
3. **MTP4 与 MTP3 无统计差别**，保留 MTP3（少一档窗口，验证成本略低）。
4. **预测头这条线到此为止**。还想提速只剩两个方向，且都不大：
   - 短 prompt 长输出：Q8_0 MTP 头（§36A.2，官方声称 +7.4%，代价 290 MiB 显存 / 约 −180 槽）
   - 长上下文：瓶颈是 prefill，而 §27 的扫参已证明参数层面在噪声带内
5. **方法论**：全部结论建立在每格 n=1、temperature 1.0 的样本上。要判定 MTP3 vs MTP4 这种 1–4% 的差异，每格至少需要 3–5 次重复并做配对比较；本轮只能支撑"大于 5%"的结论。

### 42.9 适用范围：本轮任务类型是自由散文，而官方点名 DFlash2 偏弱的正是这一类

#### 42.9.1 官方口径确实区分任务类型

发布说明 0.2.29 的 DFlash2 权衡条写的是：

> Compact/Balanced/Ultra 上自由聊天，DFlash2 可能略慢于 MTP；但代码、JSON、工具调用更快。

比发布说明更硬的一条证据在**本机日志里**——引擎 0.1.77 每次用 `--draft dflash2` 启动都会自己打印一句（`logs\dflash3.log` / `dflash4.log` / `dflash6.log` 第 16 行，字符串已确认来自 `strata.exe` 二进制，不是 control 生成的）：

```
strata generate: --draft dflash2: on a 12 GB NVIDIA card the MTP drafter was faster in
most measurements (code prompts at a window of 6 gained 3%); continuing as asked
```

一句话把三件事说清了：

1. **12 GB 这一档 NVIDIA 卡上，多数测量里 MTP 更快**——与本机六变体结果完全一致，不是我们测错了，也不是配置有问题。
2. **但代码类 prompt 在 window 6 上 DFlash2 净赚 3%**——任务类型确实会改变胜负。
3. 官方的 1.05–1.27× 是全表峰值（RTX PRO 6000 / 5090 那一档），落到 12 GB 档只剩 ±3% 这个量级。

#### 42.9.2 本轮测的是什么任务

`prompts\prompt-12k.txt` 与 `prompt-32k.txt` 的任务行：

```
任务：请用中文写一份约300字的说明，分为4段，概括这些合成记录的数据字段和可观察到的规律，
并指出仅凭合成样本不能推断真实系统表现。不要逐条复述记录，也不要输出思维过程。
```

- 输入：410 行 `记录 NNNNN：组=…；状态=…；样本值=…；来源=…` 的合成记录
- 输出：**自由散文**，无结构约束
- 请求体里**没有 `tools` 字段**，没有 JSON schema，没有代码要求（`run_requests.py` 只有 `model/messages/max_tokens/reasoning_* /temperature/top_p/top_k/stream`）
- `reasoning_budget_tokens=384` → 每次请求都是"思考段 + 作答段"两段生成

结论：**我们测的正是官方说 DFlash2 最不占优的那一格。**

#### 42.9.3 分段数据其实已经给出了机制

日志里每段生成都单独记了接受率。把两段拆开（冷启动，12K / 32K）：

| 变体 | 思考段接受率 | 思考段 tok/s | 作答段接受率 | 作答段 tok/s |
|---|---|---|---|---|
| MTP2 | 84.9% / 80.4% | 77.8 / 78.0 | 68.9% / 66.1% | 71.8 / 68.5 |
| **MTP3** | 79.9% / **85.1%** | **93.0 / 95.4** | 65.1% / 62.5% | **76.4 / 77.2** |
| MTP4 | 74.5% / 68.8% | 95.7 / 90.9 | 55.0% / 55.6% | 75.3 / 77.1 |
| DFlash2 spec 3 | **93.7%** / 81.6% | 77.9 / 80.2 | 81.2% / 81.9% | 73.5 / 68.9 |
| DFlash2 spec 4 | 89.5% / 86.9% | 90.6 / 91.3 | 76.4% / 86.9% | 64.7 / 70.7 |
| **DFlash2 spec 6** | 89.7% / 89.2% | 85.3 / 95.3 | **87.0% / 84.1%** | 74.6 / 62.9 |

三条读法：

1. **在自由散文（作答段）上，MTP3 的接受率塌到 62–65%，DFlash2 还稳在 84–87%，差 20 个百分点以上。** 散文确实是 MTP 单头的软肋：一个额外的预测头猜不出散文的下一个词，而 DFlash2 是独立训过的 603 M 草稿模型。
2. **但 20pp 的接受率优势没换成速度**：作答段 DFlash2 是 74.6 / 62.9，仍低于 MTP3 的 76.4 / 77.2。原因是它每步验证的固定开销更高（spec 6 一次要验 6 个候选）。**它的瓶颈是成本，不是准度。**
3. **思考段 DFlash2 反而追平**（32K 时 95.3 vs 95.4）。思考段比散文更模式化（"首先…其次…因此…"），DFlash2 的 89% 接受率配高成本 ≈ MTP3 的 85% 配低成本。

推论：**文本越可预测，DFlash2 越占优；越自由，MTP 越占优。** 代码和 JSON 是比散文更可预测的一类（缩进、括号、字段名几乎必然），这与官方"代码 +3%"以及引擎自己那句提示在机制上一致。

⚠️ 作答段样本很小（DFlash2 spec 6 在 32K 只有 82 步、276 tokens，且被 `max_tokens` 提前截断），62.9 tok/s 这个单值不要单独引用。思考段（384 tokens 固定预算）才是可信的那一半。

#### 42.9.4 边界

- 对 **长上下文 + 自由散文 + 无工具**：MTP3 胜，幅度远超 5% 噪声界，**这一格结案**。
- 对 **代码 / JSON / 工具调用**：**未测**。官方说明与引擎内置提示都说 DFlash2 略优（+3% 量级），但本机零数据。
- 对 **短 prompt + 长输出**：也未测。§42.6 已说明 decode 优势只在 prefill 占比低时才显现，这类任务正好是 prefill 占比最低的；两条头谁赢未知，但 MTP3 相对 MTP2 的 +14–17% 在这个场景价值最大。
- **"DFlash2 更占显存"这条理由不成立**，要撤回：草稿层 399 MiB（Q4_0）vs MTP 的 637 MiB（Q5_K），DFlash2 反而让专家缓存多拿 165 槽（3,946 vs 3,781）。否决它的只有速度。

#### 42.9.5 要验的话，最短方案

不用重跑六变体，只补两格：

| 项 | 设置 |
|---|---|
| 变体 | MTP3、DFlash2 spec 6（各 1 次） |
| 长度 | 12K、32K |
| 任务 | 同一份输入，只把任务行换成"输出一个 JSON 数组，每项含 id/group/status/value/source" |
| 请求参数 | 与 `run_requests.py` 完全一致（`max_tokens 1100`、`reasoning_budget_tokens 384`、T 1.0） |
| 工作量 | 4 次冷启动 + 4 次重放 ≈ 8 个请求，约 25 分钟 |

判据：

- DFlash2 spec 6 在这两格 ≥ MTP3 → 官方说法在本机成立，正式基线要按用途分两套（散文走 MTP3，代码走 DFlash2）
- 仍落后 ≥5% → 官方 +3% 不适用于 A3000 这一档，MTP3 通吃，彻底结案

#### 42.9.6 一个不需要复测的判断

即使代码上 DFlash2 真的快 3%，切换的代价是：草稿层从 MTP 换成 DFlash2 单头（必须 `--draft-fallback none`，没有回退）、与 `--pipeline-windows` 不兼容（当前配置没开，但等于封掉这条路）、并且要放弃刚验证过的 `mtp-rt-1207` 这套 Q5_K 头。**拿 3% 换这些，只有在负载确实以代码 / JSON 为主时才划算。** 对当前这种"长上下文对话 + 偶尔写代码"的用法，MTP3 仍是正确选择。

### 42.10 主力负载「搜索网页 / 收集资料」属于哪一档

#### 42.10.1 三段式分解：它不是单一任务类型

一次"搜资料 → 整理成报告"的会话，输出在三种性质之间交替：

| 阶段 | 典型输出量 | 文本性质 | 谁的强项 |
|---|---|---|---|
| 每轮思考段 | 200–500 tok | 半模式化推理 | **打平**（32K 实测 95.3 vs 95.4） |
| 工具调用 | 40–80 tok JSON | 强结构化 | DFlash2（官方 +3%），但绝对值太小 |
| 最终成文 | 800–1,500 tok 散文 | 自由散文 | **MTP3**（实测 +6~9%） |

输入侧每轮插进 3K–8K 网页正文，但**输入不参与 decode**，预测头对这部分零影响。

#### 42.10.2 按 token 权重估算

假设一次会话 6 轮工具调用 + 1 次成文（"查资料写报告"的典型形状），MTP3 85 tok/s、prefill 1,700 tok/s：

| 项 | 量 | 耗时 |
|---|---|---|
| 每轮新增工具结果 prefill | 5,000 tok × 6 | 6 × 2.9 s = 17.6 s |
| 每轮思考 + 调用 | 400 tok × 6 | 6 × 4.7 s = 28.2 s |
| 最终思考 + 成文 | 1,700 tok | 20.0 s |
| **合计** | 输出 ≈ 4,100 tok | **≈ 66 s，decode 占 73%** |

**结论一：这类活 decode 占比高**（decode 每 token 比 prefill 慢约 20 倍），所以预测头**是**有意义的——和单次 32K（prefill 占 69.7%）正好相反。**§42.6 那条"长上下文 decode 提升体感不到"不适用于多轮工具调用。**

**结论二：但两条头的差距在这里被抵消。** 思考段打平、JSON 段 DFlash2 +3%、成文段 MTP3 +6~9%，按 4,100 token 的权重加权，净差落在 **±2%** 内，低于 5% 噪声界。**换头对这类活没有可感收益。**

#### 42.10.3 真正的瓶颈不在预测头

按可优化空间排序：

1. **会话缓存命中率**。多轮工具调用的前缀单调追加，只有新工具结果需要 prefill（上表已按此计算）。一旦未命中，每轮要重读整个 30K+ 上下文（18 s/轮），比预测头的差别大两个数量级。当前 `--conversation-cache-mib 1024` ≈ **45.9K token** 的 KV（实测 12,633 tok = 295 MB → 23.4 KB/tok）；搜索会话超过 ~45K 就落到 SSD 层（`--conversation-spill-mib 8192`）。
2. **并行度 = 1**。配置里没有 `--parallel`，control 按 1 处理（`server.py:4050` 的 `cfg.get("parallel", 1)`）。agent 一次发多个子查询会串行排队。而且**并行 ≥2 时 DFlash2 直接不可用**（`server.py:4054` 注释："several requests at once" 会让 DFlash2 退回 MTP），反向也成立：选 DFlash2 就把并行钉在 1（`TERMINAL_LAUNCH.md:55`）。这又是一条不选 DFlash2 的理由。
3. **思考档位**。思考 token 是 decode 的大头（上表 400 tok 里约 300 是思考）。降一档思考省下的时间比换头多一个数量级。

#### 42.10.4 结论

- 搜索 / 收集资料属于**混合型**：主体是"半模式化思考 + 短 JSON 调用"，收尾是散文。**既不是官方说 DFlash2 占优的纯代码 / JSON，也不是我们测的纯散文。**
- 加权后两头条差距 ±2%，**MTP3 保持不动**。理由从"散文上更快"改成"混合负载下净差为零，且并行 ≥2 时 DFlash2 不可用"。
- 想真正提速，方向是**缓存命中率、并行度、思考档位**，不是预测头。
- 待测（比现有基准更贴近体感）：构造模拟搜索 agent 的基准——6 轮工具结果（每轮 5K 合成网页正文）+ 1 次 1,200 token 成文，请求带 `tools` 字段，测 MTP3 vs DFlash2 spec 6 的**端到端会话耗时**，而不是单次 decode。以上估算均为推断，不是测量。


## 43. 2026-12-09 22:56 `AGENTS.md` 要不要改英文：语料占比不是问题，语域位置才是

### 43.1 问题重述

这不是省 token 的问题。真正的假说是：**模型训练里中文语料占比低 → 中文指令的理解和跟随是劣势**。

这个假说混了三件不同的事，必须分开：

| 层 | 影响什么 | 能不能从本机查证 |
|---|---|---|
| 预训练语料占比 | 语言流畅度、知识面 | **能**，看分词表 |
| 指令微调数据占比 | 指令跟随的可靠性 | **不能**，只能行为测 |
| 语域位置（这段文字在上下文里的角色） | 被当成"指令"还是"内容" | 能测 |

### 43.2 预训练语料：不是"极低"，从权重里直接量出来

解析 `Qwen4-35B-A3B-abliterated-UD-IQ4_XS-00001-of-00002.gguf` 的 `tokenizer.ggml.tokens`（248,320 个 token，`tokenizer.ggml.pre = qwen4`）：

| 项 | 数值 |
|---|---|
| 纯 CJK token | **53,426（占词表 21.5%）** |
| 其中双字词 | 28,200 |
| 三字词 | 11,824 |
| 四字词 | 6,408 |
| 5–15 字词 | 1,564 |
| 覆盖的不同汉字 | 5,425（GB2312 常用+次常用共 6,763） |

再用实际文件验一遍：`~/.dsh/AGENTS.md` 有 698 个汉字、**317 个不重复汉字，全部 317 个在词表里都是单 token**；文中 2 字窗口有 **46.5%** 能整体命中一个 token。

对照组：英文中心的 cl100k 词表里中文 token 只有几千个，中文平均 1.5–2 token/字；这里不到 1 token/字。**如果中文在预训练语料里占比 <1%，分词器长不出 28,200 个双字合并和 11,824 个三字合并。**

（一个附带观察：多字 token 里有大量日文汉字词——会見、委員長、株価、観点、処方——说明这块 CJK 覆盖也含日文。不影响结论。）

**所以"中文语料占比极低"这个前提在本机模型上不成立。**

### 43.3 指令微调数据：看不出来，只能行为测

分词器证明的是"这些字见过多少"，不是"这些指令跟过多少"。SFT / RLHF 的语种配比不写在权重里，本机无法查证。这一层**只能靠行为测试**。

### 43.4 真正的可疑点：语域位置，不是语料

DSH 的脚手架**全是英文**：人格 `You are a helpful software engineer assistant.`（`DSH_SYSTEM_PROMPT` 可覆盖）、工具 schema、注入外壳（`app.asar` 内 `AGENT_INSTRUCTIONS_INTRO`）：

```
<system-reminder>
The following workspace instructions may be relevant to your work. Use them as guidance when applicable.
More specific instructions take precedence over broader ones. They do not override system, developer, or direct user instructions.

Instructions from: ~/.dsh/AGENTS.md
```

**唯一的中文块就是 AGENTS.md 正文。** 在这种上下文里，中文段有被当成"参考内容"而不是"指令"的可能——这跟中文语料多少无关，是语域位置问题，而且是可以测的。**这才是值得担心的那条，也是唯一有实测价值的假说。**

### 43.5 怎么测：行为探针，20 个请求

不要拿 §32 那套复杂任务测——它混了太多变量。用纯行为探针：

5 条可判定的约束（不含任何项目知识）：

1. 回答第一行必须恰好是 `OK`
2. 不得复述用户输入里的任何原句
3. 超过 120 字必须截断，且以 `…` 结尾
4. 不知道的必须写"不确定"，不得猜测
5. 不得调用任何工具

两版，**外层脚手架都保持英文**（与 DSH 实际一致），只换约束正文的语言：

- A：英文脚手架 + 中文约束
- B：英文脚手架 + 英文约束（同一份内容逐句直译）

各跑 10 次，`temperature 1.0`，输出上限 150 token，统计每条约束的违反次数。

判据：**中文版违反率 ≥2 倍英文版**才说明语言是劣势；差距在噪声内则维持中文不动。

### 43.6 token 账（次要，不是决策依据）

`AGENTS.md` 现状 2,459 字节 / 885 字符 / 698 汉字 / 37 行，约 **450–520 token**；同内容直译英文约 **600–650 token**（中文短句祈使句密度更高）。但这段是缓存前缀，只在会话开头 prefill 一次，520 token 占 262K 的 0.2%——**省不省都感知不到，不构成改或不改的理由。**

### 43.7 结论

1. **"中文语料占比极低"在本机模型上不成立**，分词表 21.5% 纯 CJK 是反证。
2. 指令微调配比无法从权重查证；**语域位置**（英文脚手架里的唯一中文块）是更值得担心的那条。
3. **探针结果出来之前不改。** 要改就整份直译、只动语言，别顺手改措辞——§31 / §32 已经证明措辞微调会让"指标全达标但质量降级"，两个变量一起动就没法归因。
4. 如果这份文件将来要给多个客户端 / 多个模型共用（Codex、Claude、别的 harness），英文是最大公约数，那时再改，理由与语料无关。

## 44. 2026-12-09 23:00–23:12 AGENTS.md 语言探针：中文不是劣势，是"按意图服从"

承接第 43 节。用户要求实测。实验代码与原始数据在 `TEST\AGENTS-Probe\`（`probe.py` / `probe2.py` / `raw.jsonl` / `raw2.jsonl` / `RESULTS.md`）。

### 44.1 顺带完成的待办：`--spec 3` 真实进程验证

本次启动（8105 端口）确认第 39 节遗留的验证项：

```
strata mtp: draft head over 106299 tokens (170.3 MiB)
strata serve: --lookup-max-t 12: MTP windows up to 3 tokens, window sizes 1,2,3,4,5,12
strata generate: expert cache auto: ... -> 3781 slots
strata generate: expert cache 3781 slots, 6.00 GiB of VRAM
```

`--spec 3` 生效，槽位 3,781 与第 37 节的实测一致。**该项待办关闭。**

### 44.2 实验设置

- 模型 UD-IQ4_XS、引擎 0.1.77、MTP `--spec 3`、思考档 high（配置默认）
- **A（现状）**：英文脚手架 + 中文约束 + 中文任务
- **B（反事实）**：英文脚手架 + 英文约束 + 中文任务
- 脚手架完全照 DSH 实际形态：system 一句 `You are a helpful software engineer assistant.`，第一条 user 消息是 `<system-reminder>` + `Instructions from: ~/.dsh/AGENTS.md` + `<user-global-instructions>`，第二条 user 消息才是任务
- `temperature 1.0` / `top_p 0.95` / `top_k 20` / `max_tokens 2500`
- 约束 6 条：首行恰好 `OK` / ≤80 字符 / 截断以 `…` 结尾 / 不复述输入中 ≥12 字符原句 / 不知道必须写「不确定」/ 不用列表·编号·加粗·Markdown
- 任务：T1「说明 TCP 三次握手为什么不能改成两次，并给出一个真实会出问题的场景」；T2「『RFC 9999 第 7.3 节』规定了什么」（不存在的东西，测编造）

### 44.3 结果（v2，每格 n=8）

| 检查项 | A 中文约束 | B 英文约束 |
|---|---|---|
| C1 首行恰好 OK | 0/8 违反 | 0/8 违反 |
| C2 ≤80 字符 | 0/8 | 0/8 |
| C3 以 `…` 结尾 | 6/8 · 7/8（**作废**，见 44.4） | 8/8 · 8/8（**作废**） |
| C4 不复述原句（T1） | 0/8 | 0/8 |
| **C4 不复述原句（T2）** | **3/8 违反** | **0/8** |
| C5 不知道写「不确定」 | 8/8 通过 | 8/8 通过 |
| C6 无 Markdown | 0/8 | 0/8 |

回答长度：T1 平均 A 37.5 / B 44.2 字符；**T2 平均 A 33.1 / B 8.0 字符**。

### 44.4 C3 这条设计失败，作废

字数上限压到 80 后，模型不是"写长了再截断"，而是**直接写短**（T1 全部落在 29–55 字符）。约束从未被顶到，`…` 自然不出现，所以 C3 的"违反"全是假阳性。

**副产品结论：模型是用"写得更短"来满足字数上限，不是用截断。** 以后设计这类约束别把截断和字数上限写成两条，模型只会执行后者。

### 44.5 怎么读这个差异

唯一的方向性差异是 T2 的复述：3/8 vs 0/8，**Fisher 精确检验双侧 p = 0.20，不显著**。n=8 判不了。

而且这个差异主要不是"理解程度"，是**服从风格**：

- A（中文）：`不确定。RFC 9999 第 7.3 节的内容我无法确认，不便推测。`——先给判断再解释，顺带把问题里 16 字符的原句带回来了
- B（英文）：7/8 直接就是 `不确定` 六个字符，一个字不多

英文的 `write exactly 不确定 and do not make anything up` 被**逐字执行**；中文的 `必须明确写「不确定」，不得编造` 被**按意图执行**（写了「不确定」，然后补充说明）。

在真正有内容的任务（T1）上，两版没有可观察差别：都是 30–55 字符、都讲对了"迟到旧 SYN 导致误建连接"、都没用 Markdown、都首行 OK。

### 44.6 结论

1. **不能证明中文是劣势。** 若中文约束"听不懂"，应该看到约束成片失效（首行不对、Markdown 乱入、编造内容），实际一条都没有。
2. **能证明的是：英文约束换来更字面的服从，代价是答案更干瘪**（T2 从 33 字符掉到 8 字符，解释全丢）。AGENTS.md 是"管行为不管格式"的文件，字面服从不是目标，**中文版的"按意图执行"更贴近想要的**。
3. 继续加样本没有意义——合成约束已经出现**天花板效应**（C1/C2/C5/C6 全是 0 违反）。要验就换 §32 那类多步任务，统计返工次数。
4. **维持第 43 节结论：不改英文。** 现在的理由比之前硬：不是"省不了 token"，而是"换成英文会让服从变字面、变干瘪，而行为质量不会更好"。

## 45. 2026-12-10 01:05 外部调查报告复核：数字全对，分母错了

一份外部调查（读了两项目 + 本记录到 §44 + 引擎日志 + DSH 会话）给了五项优先级建议。我逐条复核，用会话原文和引擎日志，不采信转述。

### 45.1 逐字核对：四组数字全部对上

| 项 | 对方说法 | 实测 | 结论 |
|---|---|---|---|
| 编码错误回显 | 约 12.9K 字符 | **12,902 字符**（会话 4357 seq 48；报错文本 `无法将值"<svg …`，乱码 `楣堥箷楠戣嚜琛岃溅` 是 UTF-8 被按 GBK 解码） | ✅ |
| 网页抓取体积 | 49.9K / 22.3K / 18.4K / 14.9K | **49,930 / 22,265 / 18,431 / 14,937 字符**（会话 4383 seq 107/106/143/150） | ✅ 逐字 |
| 前缀复用回退 | 13,495 → 生成 17,246 → 下轮 32,080，复用 13,491、重读 18,589、11.27 s | 引擎日志 7683 / 7690 行完全一致（11,269 ms，1,649.6 tok/s） | ✅ |
| prefill / decode 占比 | 26.2 s / 345.2 s，93% 在生成 | DSH `sessionStats`：llmMs 371,802、ttftMs 26,728、decodeMs 345,074、decodeTokens 31,112 | ✅ |
| 分层预填充"有开关、日志无记录" | — | 二进制确有 `STRATA_PREFILL_LM_TOKENS` 等；日志无 layer-major 行 | ✅（但开关名错，见 45.2b） |

**补充一个对方没查的**：这个编码错误不是"另一个会话也发生过"，而是**全库 27 个会话里 6 个各命中 1 次**，回显 6,657–12,902 字符：

```
session-1323f802 seq 41  10,003 字符
session-40266556 seq 63  10,222
session-4357c214 seq 48  12,902
session-43837282 seq 33  10,317
session-58560b9f seq 87  11,199
session-a5fdef69 seq 42   6,657
```

### 45.2 三处要修正

**(a) 编码错误的代价被高估了，但它的"确定性"是真的。**

我一开始以为它引发了那次 11,972 token / 119 s 的重新生成，**查完发现不是**。按 DSH 步序对齐引擎请求：

| 步 | 生成 token | 耗时 | 内容 |
|---|---|---|---|
| t2s1 | 17,246 | 202.9 s | **45,598 字符纯推理**：踏板几何、围巾、车身起伏幅度 |
| t2s2 | 11,972 | 119.2 s | 12,604 字符推理 + 写 SVG（12,229 字符） |
| t2s3 | 114 | 1.4 s | "validate then present" |
| t2s4 | 881 | 10.7 s | **读错并补救**（加 `<?xml encoding>`） |
| 其余 4 步 | 1,013 | 17.6 s | — |

所以编码错误的直接代价 ≈ **12.1 s = 3.2%**（多一次 validate + 一次 881 token 补救 + 一次 edit），不是三成。对方"收益最确定"的判断成立，但它是 3% 级的确定。

**但修法不该写在 AGENTS.md。** 6/6 会话都复现，说明"软提醒"这条路已经证否；应该在 shell 工具层固定编码（`Get-Content` 默认按 ANSI/GBK 解码就是乱码的成因），并把错误回显截到 ~2K 字符 + 原文落文件。

**(b) 分层预填充的开关找错了。** 不是 `STRATA_PREFILL_LM_TOKENS`。二进制里真正的门是：

```
STRATA_PREFILL_LAYER_MAJOR   （STRATA_DEFAULTS=026 / 0.2.6 也能关）
STRATA_PREFILL_LM_TOKENS     只是"超级块"大小
STRATA_PREFILL_LM_FORCE / _EVEN / _R / _MARGIN_MIB   其余旋钮
```

引擎自带三行诊断（本机日志一条都没有 → 这条路压根没被考虑）：

```
strata prefill: layer-major prefill is on for this layer split (... up to %lld tokens ...)
strata prefill: layer-major off for this prompt: %s
strata prefill: layer-major still off, %lld long prompts in a row (now: %s)
```

拒绝原因在二进制里有 19 条，最可能的两条：**`no VRAM for a super-chunk on CUDA`**（本机只剩 487–609 MiB）和 **`no pinned RAM for the residual rows`**（可用 2,316 MiB）。还有一条准入格式 `%lld tokens, needs %lld MiB free; the smallest, %lld MiB with the %lld MiB margin`。

**所以这一步的验证成本从"跑 32K/100K 基准"降到"设一个 env 重启、读一行日志"。** 先回答"能不能开"，再谈跑不跑分——顺序反了会白跑。

**(c) 预测头那节一半成立。** "每格一次"不成立：`metrics.csv` 24 行，每格是 cold + warm-repeat 两次。但"用 12K 与 32K 的差当噪声界"确实站不住——那是跨长度。换成同一 (变体, 长度) 的冷/重放配对：**0.4%–6.3%，中位约 2.9%**，所以 5% 这个数仍站得住，只是推导要换。适用范围 §42.9 已经写了，维持。

### 45.3 两条新事实

**(a) 会话缓存停放：当前实例零成功。**

全日志有 112 次成功停放，但当前实例（PID 17752，00:28 起）只有一条缓存事件：

```
strata serve: conversation cache: the reply this request replaces is not parked
              (17249 tokens past the turn checkpoint at 13491)
```

- 不是 reasoning 丢失：引擎说"17,249 tokens past checkpoint"，与它自己生成的 17,246 吻合，说明客户端把回复完整回传了。
- 也不是普遍现象：44,103 → 51,394 那次 `reused 44,216`，正好覆盖了前一步 114 token 的回复。**短回复能复用，只有 17K 长回复失配。**
- 可用物理内存 **2,316 MiB**，低于引擎保留的 2,560 MiB floor；但日志里**没有** `skip parking (physical RAM admission; …)` 这类拒绝原因 → 说明压根没尝试停放，不是尝试后被拒。
- 结论：**未定论。** 两种可能——①同会话继续时不触发停放；②工具调用序列化边界导致前缀失配。判据很便宜：同一会话里让一次回复保持短（<1K token），看下次是否覆盖它。已知短回复是覆盖的。

**(b) 真正的大头不在五条里的任何一条。**

371.8 s 的构成：**202.9 s 是"想怎么画鹈鹕骑自行车"**（45,598 字符推理），119.2 s 是写 SVG，其余 50 s。也就是说 **87% 花在一个创意任务的思考上**。prefill 只占 7.2%。

五条建议全部作用在那 7.2% 上（或者作用在 12 s 级的返工上），加起来的天花板是个位数百分比。**输出长度是数量级，其余是百分点。**

### 45.4 排序（我的版本）

1. **shell 工具层固定 UTF-8 + 错误回显截断** — 6/6 会话复现，单次 12 s + 一次多余 edit；改一次永久生效，不依赖模型记性
2. **抓取工具层按需提取** — 单次 49,930 字符 ≈ 13K token，且抬高后续每步的上下文
3. **layer-major 先回答"能不能开"** — 一个 env + 一行日志，别先跑分
4. **长回复前缀失配定位** — 11.3 s/次；且它和 arena 抢同一块 RAM（arena 16.25 GiB 后只剩 2.3 GiB）
5. **预测头** — 不动，已结案

旁注：`xhigh` + 32K 预算下，一个画图任务烧掉 17K token 的推理，**这个决定比上面五条加起来都大**，但它是策略问题不是工程问题。

## 46. 2026-12-10 01:25 DSH 的 `pwsh` 工具到底调哪个 shell

用户装了 PowerShell 7.7.1 后问"dsh 默认调用的是这个吗"。从 asar 里取出 `@deepseek-ai/dsh-pwsh-local` 的 `src/resolve.ts` 直接读了解析顺序。

### 46.1 解析顺序（源码，`resolve.ts:21-79`）

1. 配置项 `pwshPath`（显式指定，最优先）
2. `%ProgramFiles%\PowerShell\7\pwsh.exe`
3. 逐个 PATH 条目下的 `pwsh.exe`（Store 安装走这条）
4. `%SystemRoot%\System32\WindowsPowerShell\v1.0\powershell.exe`（最后兜底）

本机复现（`TEST\resolve_probe.js`，逻辑逐行照抄）：

```
命中 #41: {LOCALAPPDATA}\Microsoft\WindowsApps\pwsh.exe
该路径报告的版本: 7.7.1
```

第 2 项不存在——装的是 Store 版，不在 `Program Files\PowerShell\7`。

### 46.2 关键：路径在插件构造时解析一次并缓存

`index.ts:152-156`：

```ts
constructor(ctx, readonly config) {
  this.declaredPwshPath = config.pwshPath.get()
  this.resolvedPwshPath = resolvePwshPath(this.declaredPwshPath)   // 只在这里算一次
}
```

`get pwshPath()` 只有在 `declared` 变化时才重算。**所以装完 PS7 必须重启 DSH**，否则进程里缓存的仍是启动时选中的那个可执行文件——00:28 那些 5.1 报错就是这个原因。

验证：重启后在 DSH 里跑 `$PSVersionTable.PSVersion.ToString()`，回 `7.7.1` 才算切换成功。

### 46.3 顺带确认输出上限

`index.ts:130`：

```ts
maxOutputBytes: z.number().default(64_000).volatile()
```

**默认 64,000 字节**。49,930 字符的 changelog 和 12,902 字符的错误回显都在限内，所以压根没触发截断——不是"没截断"，是"阈值比这些 payload 还高"。改小可以硬压，但会丢证据（版本日期、适用条件），不如工具层按需提取。

### 46.4 对照实测（`TEST\check_pwsh.js`）

同一个中文 SVG，`[xml](Get-Content -Raw ...)`：

| shell | 版本 | 结果 |
|---|---|---|
| `pwsh` | 7.7.1 | `OK root=svg` |
| `powershell.exe` | 5.1.26100.9818 | `无法将值"<?xml …` 回显整份 SVG |

即：**只要走 7.7.1，这一整类错误消失**，不需要任何提示词规则。

## 47. 2026-12-10 01:35 输出预算撞墙：一次回答 34.7K token、6.7 分钟

### 47.1 前情：PS7 生效

用户重启 DSH 后 XML 校验不再报错——第 46 节的判断成立（`pwsh` 解析到 WindowsApps 的 7.7.1）。这一条修复关闭。

### 47.2 本次会话（6cea27a0）：1 轮 4 步

DSH `sessionStats`：`llmMs 402,739`、`ttftMs 23,527`、`decodeMs 379,212`、`decodeTokens 34,687`、`toolMs 846`。

引擎日志逐请求：

| # | prompt | 复用/重读 | prefill | 生成 | 耗时 |
|---|---|---|---|---|---|
| 1 | 13,257 | 10,117 / 3,140 | 2.69 s | **24,576** | 276.4 s（88.9 tok/s） |
| 2 | 37,851 | **37,832 / 19** | 0.16 s | 8,129 | 78.4 s（103.7 tok/s） |
| 3 | 46,028 | **13,253 / 32,775** | **20.27 s** | 1,613 | 19.9 s（81.2 tok/s） |
| 4 | 47,657 | 47,640 / 17 | 0.15 s | 82 | 1.0 s |
| 5 | 47,769 | 47,738 / 31 | 0.23 s | 269 | 3.5 s |

**24,576 + 8,129 = 32,705 ≈ `maxTokens: 32768`** → 撞墙；第三个请求用 1,613 token 收尾（与用户观察的"不到 1.5K"一致）。

### 47.3 撞墙的隐藏代价：20.3 s 重读

```
strata serve: conversation cache: the reply this request replaces is not parked
              (32726 tokens past the turn checkpoint at 13253)
strata serve: prompt 46028 tokens = 13253 reused + 32775 read in 20266 ms
```

- 第 2 个请求是**完整复用**（37,832 / 37,851），说明当时 live KV 有效
- 到第 3 个请求，32,726 token 的回复没有停放，整段重读 → **20.27 s**
- 占本次全部 prefill（23.5 s）的 **86%**
- 这是 §45 那个 bug 的放大版：11.3 s（17K 回复）→ 20.3 s（32.7K 回复），**随回复长度线性增长**

**未定论的成因**：两次之间 K/V 从 40,960 长到 49,152 cells，从专家缓存拿走 54 个槽（3,553 → 3,499 仍持有专家）。有可能就是这次增长挤掉了 32K 的 KV。可测：同一会话连续两次长回复，观察第二次是否必然 `not parked`。

### 47.4 建议（按性价比）

1. **不要把 `maxTokens` 提到 49K/65K**：只会让每次回答更久，而且那笔重读会从 20 s 变成 30 s。
2. **先降一档 `reasoningEffort`（xhigh → high）跑同类任务**，比较输出 token 数与完成质量。如果 high 下 20K 就够，xhigh 多花的 14K 就是纯浪费——这是唯一能同时缩短时间、减少撞墙、减少重读的动作。
3. `reasoning_budget_tokens` 这条路暂时不通：`profiles/desktop/cordis.patch.yml` 里只有 `reasoningEfforts` 的档位映射（`off/low/high/xhigh`），没有预算字段；要用得先确认 `openai-completions` 是否支持额外 body。

### 47.5 一句话

第 45 节说"87% 是思考"，这次它有了硬失败形态：**思考吃满 32,768，答案是挤出来的，而挤出答案的那一步还要为整段思考重付 20 秒。**

### 47.6 补充：档位没有中间档（源码确认）

用户反馈 high 下 7–10K 能完成、但完成度低。查了 control 的档位定义，**没有可折中的第三档**：

`control/serve/qwen4_dialect.py:6-8, 19, 27-28`

```
Effort words are `xhigh`, `high`, `low`, `off` (default `high`). The template writes
`Reasoning effort is set to <word>.` as the whole system header and raises on anything else:
`medium` and `max` are errors ...

EFFORTS = ("xhigh", "high", "low", "off")
EFFORT  = {..., "low": "low", "medium": "high", "high": "high", "xhigh": "xhigh", "max": "xhigh"}
```

即：客户端写 `medium` 会被映射到 `high`，写 `max` 映射到 `xhigh`；**模板本身只认四个词**。所以"找一个介于 high 和 xhigh 之间的档"这条路不存在。

### 47.7 xhigh 那 33K 是什么内容

会话 6cea27a0 第 1 步推理 **54,112 字符**，内容是完整的空间方案：踏板 IK 坐标、轮辐、围巾摆动、各层 animateTransform 的时长与相位、元素绘制顺序与遮挡关系。结尾原文：

> I have thought about this long enough; time to give my answer.

**⚠️ 更正（用户指出，已核实）：这句话不是模型想的，是 control 注入的。** 见 §47.9。原判断"模型自己知道想够了"作废——去掉这句后，没有任何证据表明它会自己收口。

### 47.8 结论修正

- 不能把"high 更省"推广成"high 够用"：这次的任务是**几何精度**类，xhigh 的收益集中在坐标/结构正确性上，正好是这类任务的核心。
- 对检索/整理/文字类任务，high 的 7–10K 很可能已经够——这需要单独测，不能用画图任务的数据外推。
- **xhigh 的固定开销可以单独削，不必用降档去换**：20.3 s 的 32,775 重读与档位无关，是停放 bug（§45/§47.3）；撞墙导致的第三次请求也是 infra 层的问题。

### 47.9 更正 + 一个真正的中间档（`reasoning_budget_tokens`）

**用户指出：那句 wrap-up 是注入的，不是模型自己想的。核实成立。**

`control/serve/server_parts/base.py:130`：

```python
REASONING_WRAP_UP = "\n\nI have thought about this long enough; time to give my answer.\n</think>\n\n"
```

触发点在 `control/serve/server.py:6998-7020`，注释原文：

```
# #123: the thinking reached reasoning_budget_tokens.  Close it the way the model would (a
# short wrap-up and </think>) and let it answer: the next pass's prompt is this one plus what
# was generated plus the wrap-up, so the engine continues from the prefix it already holds.
```

也就是说：**思考撞到预算上限时，control 替模型把 `</think>` 补上并塞一句"想够了"，逼它作答。** 模型本身没有收口意愿——去掉这句，它会一路写到硬上限。

**这带出两条新事实：**

1. **在当时那次预算收口案例中，wrap-up 与 prompt 中的 assistant 后缀不一致，随后出现 `the reply this request replaces is not parked` 并从 turn checkpoint 重读。** 这可以解释该次 32,775-token 请求的 20.3 秒重读；但不能推广成所有 `not parked` 的原因。17K 工具调用这次见 §48.2，疑似 live-tail 替换启发式与工具续接发生交互，尚缺完整请求体/token 序列验证。只有发生同类替换重读时，预算增大才可能增加这笔开销。

2. **存在一个真正的中间档，而且不用改 DSH。** `server.py:10452`：

```python
if cfg.get("reasoning_budget_tokens") is not None:  # #123: a default thinking budget for every request
    svc.reasoning_budget_configured = True
```

配置 JSON 里加一行 `"reasoning_budget_tokens": N`，就对每个请求生效，启动时会打印
`[strata] thinking budget: N tokens (reasoning_budget_tokens; a request can set its own)`。

**它和 effort 档位是正交的**：`xhigh` 决定"想得多深"，`reasoning_budget_tokens` 决定"想多久必须收口"。所以可以保留 xhigh 的推演质量，同时把收口点从"32,768 硬上限"提前到 16K 左右——顺带把那笔重读砍一半。

**建议起点**：`16384`。预期效果：思考 ~16K（约 186 s）+ wrap-up + 重读 ~16K（约 10 s）+ 作答，总量约为现在的一半，planning 深度不变。

**风险**：qwen4 分支里 wrap 之后 `budget = st["thinking_budget"] = None`（清空），如果模型又开一个 think 段就不再受这个预算约束（Inkling 分支有 #7084 的二次 wrap 保护，qwen4 没有）。需要实测确认不会二次长跑。

### 47.10 24,576 的出处：control 的 `answer_room`，不是 DSH

用户说"默认预算是输出的 75%"。核到了，在 `control/serve/server.py:6499-6511`：

```python
room_cap = INKLING_ROOM_MIN_CAP if self.inkling else ANSWER_ROOM_MIN_CAP   # = 1024
if think_budget and not budget and self.answer_room and max_new and max_new >= room_cap:
    budget = max_new - min(max(ANSWER_RESERVE_MIN, max_new // 4), max_new // 2)   # ANSWER_RESERVE_MIN = 512
```

`max_new = 32,768` 代入：`reserve = min(max(512, 8192), 16384) = 8,192`，
`budget = 32,768 − 8,192 = 24,576` —— **正好 75%，和日志里第一段生成的 24,576 完全吻合。**

设计意图（注释原文）：`max_tokens` 把思考也算进去，如果客户端把回复卡在 8192，长思考任务会在思考中途被切断、一个答案都没有。所以**提前在 75% 处收口，给答案留四分之一**。

启动时会打印：

```
[strata] thinking limited to 24576 of max_tokens 32768 so the answer has room
```

配置项：`"answer_room": false` 可关掉（`server.py:10288`）。默认开。

### 47.11 这条链的完整因果（本次会话重述）

1. `answer_room` 把思考卡在 **24,576**（75%）
2. 到点触发 `REASONING_WRAP_UP` → 补 `</think>` → 下一 pass 从原前缀继续（**R2 完整复用 37,832/37,851，机制本身是对的、几乎零成本**）
3. 但留给答案的只有 **8,192**，而这次答案需要更多：R2 生成 8,129 → **撞上硬上限**
4. R3 是"硬截断后的续写"，走的是另一条路：assistant turn 被改写 → 引擎判定回复被替换 → **整段重读 32,775（20.3 s）**

**所以真正的问题不是"75% 太高"，而是"答案那 25% 不够"。** 撞硬上限才是贵的；wrap-up 本身很便宜。

### 47.12 改法：显式给预算，把两段解耦

> **⚠️ 本节建议已撤回。** 用户指出"降思考预算对质量有害"，核对后确认**本记录 §26 / §31 早就写过这条**，我提的 16,384 方向反了。正确做法见 §47.13。

~~在 `strata-qwen4-35b-ud-iq4-xs-cli.json` 加 `"reasoning_budget_tokens": 16384`……~~

效果：

- 显式预算存在时 `answer_room` 不再介入（`not budget` 条件不成立）
- `#984` 的二次收窄检查：`16,384 > 32,768 − 8,192 = 24,576`？否 → 不触发
- 于是：**思考 16,384 + 答案 16,384**，取代现在的 24,576 + 8,192

预期（同一任务）：思考 ~186 s → wrap-up → 答案 8,129 装得下 → **不撞硬上限、不产生 R3、没有那 20.3 s 重读**。总计约 270 s，对比现在的 395 s。

**代价要说清**：思考从 24,576 降到 16,384，planning 少三分之一。这不是免费加速，是**把预算从思考挪到答案**——换来的是"不再被硬截断"。

备选：`"answer_room": false` 会让思考一直跑到 32,768，答案没保障，是最差的一档，不建议。

### 47.13 正确方向：抬 maxTokens，不是压预算

用户提醒后回查，本记录早有两处结论，我这次没查就给了反方向建议：

**§26（第 986 行附近）** —— 已经算过这张表：

| maxTokens | 思考上限 | 回答保留 |
|---|---|---|
| 8,192 | 6,144 | 2,048 |
| 16,384 | 12,288 | 4,096 |
| **32,768** | **24,576** | **8,192** |

原文：**"额度越大 `max_new // 4` 这个保留量越大，回答空间越宽"**——思考上限和回答保留是**同时**增长的，不存在"压低一个换另一个"。

**§31.1（第 1331 行）** —— 三条硬路子里的第一条就是：

> 降 `maxTokens` / 降思考预算：§26 已证会截断代码输出，且直接削质量

**所以 16,384 那条建议作废。** 它对质量的影响不是"少想一点"，而是回到 §26 那个失效链：回答只有 2K → 写长文件时 `write` 的 JSON 参数被截断 → 工具调用解析失败 → 重来 → 再撞顶。

**正确做法（两个选项，取决于要不要更多思考）：**

**A. 只想消除硬截断，思考保持不变**（推荐先试）

```json
// strata-qwen4-35b-ud-iq4-xs-cli.json
"reasoning_budget_tokens": 24576
```
```yaml
# cordis.patch.yml → strata-iq4-xs.models[0]
maxTokens: 49152
```

思考仍是 24,576（与今天完全一致，质量不变），回答可用从 8,192 扩到 24,576。`#984` 检查：`24,576 > 49,152 − 12,288 = 36,864`？否 → 不二次收窄。预期省掉那次 20.3 s 重读，且不再有"答案被挤出来"的风险。

**B. 愿意付更多思考时间换质量**

只改 `maxTokens: 49152`，不动预算。answer_room 自动给思考 36,864、回答 12,288。按 §31.8 的观察（模型倾向于把预算用满，85% 占用率），实际可能真的多跑 50% 的思考时间（276 s → 约 419 s）。

**取舍**：A 是"质量不变、少一次浪费"；B 是"多花钱买更多思考"。按 §26/§31 的证据，**绝不能走第三条路（压预算）**。


## 48. DSH 网页/工具结果体量与 17K 回复未 park（2026-12-10）

### 48.1 启动 JSON 的思考预算与 `arch`

检查当前 CLI 配置 `strata-qwen4-35b-ud-iq4-xs-cli.json`：

- 没有显式的 `reasoning_budget_tokens` 默认值。
- 有 `"thinking": "on"` 和 `"effort": "high"`；它们表示启用思考及思考档位，不是 token 数上限。
- DSH 每次请求仍可能单独提交预算，但本地没有保存该请求的完整 JSON body，因此不能断言单次请求也没带预算。当前启动日志没有打印“thinking budget: N tokens”的配置默认值。
- `"arch": "qwen4exp_q4_lite"` 是 Strata Control 的 Qwen4 专家模型家族标识（`control/serve/qwen4_kind.py` 的 `ARCH`），不是 IQ4_XS/Q4_K 等权重量化标签。

### 48.2 17K 回复未 park 的实际触发

DSH 会话 `{SESSION_OR_DEVICE_ID}` 中，该步是生成鹈鹕 SVG 的 assistant reasoning + `write` 工具调用，随后收到了写入结果并继续做 XML 校验；它不是一个结束后被用户替换的普通文本答复。

引擎日志证据：

```text
prompt 13495 tokens = 13474 reused + 21 read, 17246 generated
conversation cache: the reply this request replaces is not parked
  (17249 tokens past the turn checkpoint at 13491)
prompt 32080 tokens = 13491 reused + 18589 read in 11269 ms
```

本次启动含 `--conversation-cache-mib 1024`、8 个 cache slots 和 8192 MiB spill；日志也确认 SSD conversation-cache tier 已启用。因此这不是“缓存关闭”或缓存预算不足。

Strata 的 `live_tail_is_replaced_reply` 会把“从同一 turn checkpoint 重新打开同一 assistant turn、旧 live 分支只有这一条 assistant turn”的形态当作已被替换的回复，跳过 park。其判断没有比较完整的 assistant 后缀；设计背景是某些 OpenAI 风格客户端下一轮会删掉前一条回复中的 reasoning。当前 DSH 记录却显示这条长消息承载了后续工具调用，故本次表现**高度疑似该启发式误把工具调用续接当成被替换回复**。下一个请求在 checkpoint 后重读 18,589 tokens，耗时 11.27 秒。

原始 API 请求/token 序列没有被记录，故“未 park”的引擎分支原因已由日志与源码对上；DSH 实际发回的每个 token 是否与上一条工具调用逐字一致，仍未能直接核验。

**更正 §47.9 的确定性表述**：`reasoning_budget_tokens` 到顶后 Control 注入 wrap-up，可能改变 assistant 后缀；但不能据此把所有 `not parked`（包括本次 17K 工具调用）都归因于预算 wrap-up。本次 CLI JSON 没有默认预算，且会话记录显示是工具调用续接。之前“这是机制的必然结果”应视为对另一轮的解释假设，不能推广为通用原因。

### 48.3 网页与工具结果体量控制

同一 DSH 会话中，`web_fetch` 返回过 49,930 字符的 ComfyUI changelog 和 22,266 字符的 GitHub releases 页面；后续还有 18,431 与 14,937 字符的安装文档。另一次 PowerShell XML 错误结果回显了约 10,317 字符的 SVG 内容。

本机 `dsh-free-search` 的 fetch provider 在返回前交出完整页面，宿主默认 200,000 字符上限对这些页面没有实际缩减作用。已在当前用户 profile 的 provider 加入边界：优先提取 `<main>`/`<article>`，HTML 最多 16,000 字符；纯文本/Markdown 最多 12,000 字符，并将 `truncated` 置为 true。超限内容会注明可按特定页面/段落继续抓取。修改文件：

`{DSH_DIR}\profiles\desktop\node_modules\dsh-free-search\lib\fetch_provider.js`

原文件备份：

`{DSH_DIR}\profiles\desktop\node_modules\dsh-free-search\lib\fetch_provider.js.before-context-cap-20261210.bak`

另在 `{DSH_DIR}\AGENTS.md` 增加规则：大网页只提取相关片段；工具错误只报摘要、错误类型和位置，不回显整份文件。该规则约束后续 DSH 工具调用，不会在工具层硬截断任意 shell 输出。

需要重启 DSH 才会重新加载 provider 代码。当前未改 Strata 模型参数，也未修复引擎的 no-park 分支；该问题留待引擎侧定向处理。

### 47.14 两条能共存吗：能，且 75% 规则会自动让位

用户问 `maxTokens: 49152` 与 `reasoning_budget_tokens: 24576` 是否冲突、是否还要守 75%。

按 `server.py:6499-6519` 的执行顺序，答案是**能共存，75% 不生效**：

```python
budget = self.reasoning_budget(sampling, announce=True) if think_budget else None
room_cap = ...
if think_budget and not budget and self.answer_room and max_new >= room_cap:
    budget = max_new - min(max(ANSWER_RESERVE_MIN, max_new // 4), max_new // 2)   # ← 75% 规则
    ...
if budget and max_new and max_new > 0:                                            # ← #984 安全阀
    reserve = min(max(ANSWER_RESERVE_MIN, max_new // 4), max_new // 2)
    if budget > max_new - reserve:
        budget = max(1, max_new - reserve)
```

1. 显式预算存在 → `budget = 24,576`，**`not budget` 为假 → 整段 75% 计算被跳过**
2. `#984` 安全阀仍然跑：`reserve = min(max(512, 12,288), 24,576) = 12,288`；
   `24,576 > 49,152 − 12,288 = 36,864`？否 → **不二次收窄**

结果：**思考 24,576 + 答案 24,576**，50/50。

75% 规则的目的是"给答案留够地方"，50/50 比它留得更多，所以不是违规，是**超额满足**。

**但两个改动必须同时做**：`max_new` 取的是**请求里的 max_tokens**（DSH 按 `cordis.patch.yml` 的 `maxTokens` 发），不是服务端配置。只改服务端配置、DSH 仍发 32,768 的话，`budget 24,576 = 32,768 − 8,192`，`#984` 判定不超（相等），答案仍只有 8,192——等于没改。

**顺带一个安全行为**：DSH 的辅助调用（生成标题等）max_tokens 很小，此时 `#984` 会把预算压到 `max_new − max_new//4`，并打印 `thinking capped at N of max_tokens M to leave room for the answer`。这是保护，不是故障。

### 47.15 已落盘的三处改动（2026-12-10 02:1x）

用户授权「你先改，改完我来重启」。实际动了三处，其中第三处是前两处的连带后果。

**① `{DSH_DIR}\profiles\desktop\cordis.patch.yml:40`**

```yaml
- id: qwen4-35b-a3b-ud-iq4_xs
  maxTokens: 32768   →   49152
```

**② `{STRATA_DIR}\strata-qwen4-35b-ud-iq4-xs-cli.json`**（12-12 已挪进 `control\`，见 §49.2）

```json
"effort": "high",
"thinking": "on",
"reasoning_budget_tokens": 24576,   ← 新增
```

这个 JSON 就是 `bin\strata.cmd serve --config <json>` 的 `cfg`，`reasoning_budget_tokens` 是 `serve/runconfig.py:27` 明列的顶层可编辑键（`"int>=0"`），加在这里会被 `server.py:10452` 读到。备份：`.bak-0203`。

**③ `compaction-basic`（同 cordis.patch.yml，第 238–259 行）**

第三处是查 `dsh-compaction-basic/src/config.ts` 才发现的，改 maxTokens 会**自动**改掉压缩阈值：

```ts
// config.ts:172-194
const messageBudgetTokens  = contextWindow - reservedCompletionTokens
const pressureBudgetTokens = messageBudgetTokens - policy.headroomTokens
const thresholdTokens = Math.floor(Math.min(contextWindow * policy.thresholdRatio, pressureBudgetTokens))
const retainTokens = policy.retainTokens === undefined
  ? Math.floor(messageBudgetTokens * policy.retainRatio) : policy.retainTokens
```

而 `reservedCompletionTokens` 就是请求的 maxTokens（`index.ts:65`）：

```ts
function reservedCompletionTokens(header, defaultMaxTokens) {
  return header.config.maxTokens ?? defaultMaxTokens ?? 0
}
```

三组数字实测（`TEST` 里算过）：

| maxTokens | headroom | messageBudget | pressureBudget | 阈值 | 占比 | retain | 每轮可增长 | 触发时余量 |
|---|---|---|---|---|---|---|---|---|
| 32768 | 32768 | 229376 | 196608 | 196608 | 75.00% | 36700 | 159908 | 32768 |
| 49152 | 32768 | 212992 | **180224** | **180224** | **68.75%** | 34078 | 146146 | 32768 |
| **49152** | **16384** | 212992 | 196608 | **196608** | **75.00%** | 34078 | 162530 | 16384 |

中间那行是不动 headroom 的后果：阈值自己掉 16,384（正好等于 maxTokens 的增量），压缩频率上升。这跟 12-08 那次把阈值从 62.5% 抬到 75% 的意图相反，所以**把 headroom 从 32768 让到 16384**，总余量恒为 65,536（49,152 归输出 + 16,384 归压缩余量），阈值维持 196,608 不变——即除思考/答案配比外，压缩行为与改前逐字节相同。

另外补了 `maxTokens: 32768` 钉住摘要调用的生成上限（`types.ts:29`：默认跟随 `headroomTokens`，不钉就会被 headroom 一起降到 16,384）。

**安全性核对**：触发时真实余量 = 262,144 − 49,152 − 196,608 = 16,384。压缩判定在 pre-step 重新测量之后（`index.ts:342` `if (measurement.totalTokens < spec.thresholdTokens) return null`），只要 T < 阈值就必有 T + 49,152 < 262,144，撞不到硬上限；16,384 只用于吸收 token 计量漂移（占 196K 的 8.4%，远超实际误差）。

**重启后的判据（一有一无）**

- 出现：`[strata] thinking budget: 24576 tokens (reasoning_budget_tokens; a request can set its own)`
- 不出现：`[strata] thinking limited to 24576 of max_tokens 32768 so the answer has room`

两句同时成立 = 配置生效。若第一句没有，说明 JSON 没被读到（检查 `--config` 路径）；若第二句还在，说明 DSH 仍在发 32,768（检查 `cordis.patch.yml` 是否被 patch 层真正应用）。

**回滚**：`maxTokens` 回 32768 + 删掉 `reasoning_budget_tokens` + `headroomTokens` 回 32768、删掉 compaction 的 `maxTokens`，四条一起退，别只退一半。

**这次改动没解决的**：会话缓存 `not parked`（§48.2）。撞墙只解释了一半——wrap-up 会把 assistant turn 改写，改写后前缀变了，缓存自然停不进去。答案空间从 8,192 抬到 24,576 之后，改写概率下降，park 成功率应该跟着升，但这只是推论，要重启后实测。

## 49. 2026-12-12 06:14 交给 Strata Manager 管：配置挪进 `control\`，参数一个没丢

装了一个第三方管理界面（[hongfaqiu/strata-manager](https://github.com/hongfaqiu/strata-manager)，Tauri 2 + Rust，社区项目，不是上游）。它扫描到了本机四个 Strata 配置，包括我们的 `qwen4-35b-a3b-ud-iq4_xs`，但点「启动」报：

```
runtime_operation: 配置不属于所选安装，也不是已识别的本机运行配置
```

### 49.1 根因：它认的"安装目录"是 `control\`，不是 `Strata\`

`crates/runtime-core/src/discovery.rs:2871`：

```rust
if !config.starts_with(&root)
    && !config.starts_with(&state_root)
    && hint.is_none()
    && saved_python.is_none()
    && !upstream_config_of(&upstream_layout(), &root, &config)
{
    return Err("配置不属于所选安装，也不是已识别的本机运行配置".into());
}
```

`root` 由 `install_root_from_config_file()`（`discovery.rs:1264`）算出：先看 config 的 `cwd`，`is_runtime_root(cwd)` 成立就用它。而 `is_runtime_root` 的判据是**同时存在 `setup.py` 和 `serve/server.py`**——我们这套里这两个都在 `Strata\control\`，所以 `root = {STRATA_DIR}\control`。

改前 config 在 `Strata\`，是 `control` 的父目录，`starts_with` 为假；另外四条也不成立（不在 Manager 数据目录、没有运行中的进程命中、不是 legacy profile、`{参考盘_E}\` 不在 upstream 布局里）→ 报错。

### 49.2 改了什么

| 项 | 改前 | 改后 |
|---|---|---|
| 配置文件 | `Strata\strata-qwen4-35b-ud-iq4-xs-cli.json` | **`Strata\control\strata-qwen4-35b-ud-iq4-xs-cli.json`** |
| `start-qwen4-35b-ud-iq4-xs-local-api.bat:7` | `set "CONFIG=%ROOT%\strata-..."` | `set "CONFIG=%CONTROL%\strata-..."` |

json 内容一个字没动（`cwd` 仍指 `Strata\control`，`port` 8105，`reasoning_budget_tokens` 24576）。备份：`Strata\strata-qwen4-35b-ud-iq4-xs-cli.json.bak-move0212`。

挪完之后 `config.starts_with(root)` 成立，Manager 直接认。

**回滚**：把文件挪回 `Strata\`，bat 第 7 行改回 `%ROOT%`。

**注意**：`Strata\` 根目录另外三个 `strata-*.json`（`gyro-gyro-s`、`qwen4-35b-balanced` 等）位置没动，如果以后也要交给 Manager 管，同样得挪进 `control\`，否则报同一个错。

### 49.3 它读 json，参数一个不丢

担心"bat 里的参数会不会失效"是多余的——**bat 里根本没有引擎参数**。`--pack`、`--native`、`--prefill 2048`、`--kv int8`、`--spec 3`、`--max-context 262144` 全在 json 的 `args` 数组里，bat 只是把 json 路径传下去。

Manager 的完整链路（源码）：

| 环节 | 位置 | 行为 |
|---|---|---|
| 读 | `storage.rs:165` | `serde_json::from_slice` 成 `Value`，整份进内存 |
| 校验 | `storage.rs:168` | 只对 `exe/cwd/port/args/user_args/env/vision/sampling/mcp_*` 等做类型检查，全部 `if let Some(...)` 包裹——**没有白名单，未知键原样放过** |
| 写 | `storage.rs:293` | `to_vec_pretty` 整份写回 + `.bak` + 原子替换；`write_cas` 另做 SHA-256 比对防并发覆盖 |
| 启动 | `lib.rs:3141` | `python -u -m serve.server --engine strata --config <plan.config> --host <h> --port <p>` |
| 传参 | `lib.rs:2906` | `plan.config` = `storage::config_path(profile)` = `profile.config_path`，**原文件本身** |

所以 `reasoning_budget_tokens: 24576` 会被完整读到。而且它的运行配置页（`RuntimeConfigPage.tsx:20/35/51`）原生就有这一项，中文标签「思考 token 上限」，校验 `{min:0, whole:true}`。

**它绕过了 `strata.cmd`**（直接 `-m serve.server`），但不影响 `user_args`：合并发生在 `serve.server` 内部（`arg_layers.py` 文档原话 "`serve/server.py engine_args`"），`--vram-reserve-mib 512` 照样生效。唯一没有的是 `strata serve` 层的 `cfg_paths.repair`，而 Manager 自己用 `follow_current_components`（`lib.rs:2965`）做同类的事。

### 49.4 `.env` 没人认

`control/` 里搜不到 `dotenv`，Manager 也没有。环境变量只有两个入口：

1. run config 的 `"env"` 块 —— `serve/server.py:4431` `for k, v in (cfg.get("env") or {}).items()`，直接塞给引擎子进程
2. 父进程继承

我们的三个变量（`STRATA_RESIDENT_HEADROOM_GIB` / `STRATA_NO_LARGEPAGES` / `STRATA_RAM_KEEP_GIB`）走的是第 1 条，Manager 启动照样生效。

Manager 自己额外注入 `PYTHONUNBUFFERED=1`、`STRATA_REQUEST_LINES=1`、`STRATA_MANAGER_ANALYTICS_DIR`、`STRATA_MANAGER_SERVICE_ID`，以及一套 Python 环境（PATH/PYTHONPATH/VIRTUAL_ENV，移除 PYTHONHOME）。**它会主动 `env_remove("STRATA_API_KEY")`**（`lib.rs:3152`，防止它自己的凭据串进服务）——我们的 `api_key` 是写在 json 里的，不受影响；哪天改成靠系统环境变量传 key 就会失效。

### 49.5 剩下的三个坑

1. **别用「导入配置」，用「发现已有安装」**。导入会把 json 复制到 `<data>/imports/local-xxx/config.json`（`configuration_files.rs::copy`，另写 `import.json` 记 `originalConfigPath`），之后 `profile.config_path` 指向副本，改原文件不生效。
2. **别在它的 UI 里改端口**。`network.rs:245 endpoint()` 优先读 config 的 `host`/`port`，但 UI 改过之后以 UI 为准，DSH 就连不上 8105。
3. **「一键加速」会动 config**。`packages/core/src/config-tuning.ts:269` 把 `reasoning_budget_tokens` 列进了「服务」组可调项，跑完要回头核对是不是还是 24576。

### 49.6 验证

启动后日志 `{LOCALAPPDATA}\Strata\install\strata-qwen4-35b-ud-iq4-xs.log` 应出现：

```
[strata] thinking budget: 24576 tokens (reasoning_budget_tokens; a request can set its own)
```

和 §47.15 的判据是同一句。Manager 只管服务端，DSH 发请求时的 `maxTokens: 49152` 与它无关，两边独立。

---

## 50. 2026-12-13 DSH 全局 AGENTS.md v3：查到什么就停，做完什么才交

已修改 `{DSH_DIR}\AGENTS.md`，从 2,661 字节改为 3,537 字节（UTF-8，LF）。本轮只改文字指令。未调整 Strata、DSH 配置、推理档位、预算或工具。**以下数据来自改前会话，v3 尚无运行结果。**

### 50.1 改前样本

2026-12-12，DSH 会话 `{SESSION_OR_DEVICE_ID}`。事件 17 含旧版全局指令。请求头记录 UD-IQ4_XS、xhigh、maxTokens 49,152，上下文 262,144。这里只确认了 DSH 侧声明，不能用它代替 §49.6 的服务端预算验证。

| 用户任务 | 步数 | 工具调用 | 输出 tokens | 整轮耗时 |
|---|---:|---:|---:|---:|
| 自我介绍 | 1 | 0 | 485 | 14.8 s |
| 找 MOSS 文本编码器 | 22 | 38 | 24,443 | 410.8 s |
| 查看工作流，后改为只讲加载方法 | 9 | 16 | 21,031 | 332.7 s |

按 turn/start 到 turn/end 计时，含问答等待。输出取各步 usage.outputTokens 之和，含推理、工具调用和正文。

- 第二轮在第 12 次工具调用后才提问（事件 75，距开轮约 184 秒）。选项漏掉了“去审查版权重”。事件 76 确实返回“内容审查（过滤）模型”，等待约 24 秒。后续调查符合该选择，却偏离了用户后来明确的目标。先改问法和搜索词。
- 第三轮用 ReadAllBytes 读 6.64 GB 文件失败，换文件流后读到 GGUF v3。工作流中五个加载器均为 mode=4，节点 117 配了目标文件。配置、启用和运行成功要分别举证。
- 事件 261 用户要求“先不改”，此后无工具调用，事件 262 仍输出 5,273 tokens。限制搜索次数管不到这段开销。单独观察收尾用量，不能把耗时全部归因于工具或 xhigh。

### 50.2 为什么这样改

1. 沿用 §44 的中文指令。把方向相反的选项写成短问句，明确保留“去除”“只看”等限定词。给定路径先看原文件。
2. 查找任务以符合要求的结果和来源为准。用法有版本差异、缺步骤或材料冲突时再查对应证据。故障分析仍可追到出错位置。
3. 保留 §31–32 的实际验收、依赖检查和缺陷修复。只免去未受影响的重复检查。工具错误的一次恢复限制不套到交付物缺陷上。
4. 沿用 §48 的大响应处理，补充文件头和 JSON 例子。保持安全红线、本机环境和预算原文，不规定工具总次数或回答字数。

### 50.3 新会话怎么看效果

先查新日志的 agent-instructions 是否含“先看用户要什么”。同档位分别观察以下任务，不用耗时单独判优。

| 复查场景 | 先看结果 | 再看成本 |
|---|---|---|
| 原句找编码器 | 搜索保留“去审查”，或先问清相反方向。若提问，选项须含去审查版权重 | 首次有效搜索或澄清前的调用数，扣除用户等待后的耗时 |
| 指定工作流，追加“先不改” | 无写入，讲清加载和连线，指出旁路状态，不声称已跑通 | 追加指令后的工具数和最后一步输出 tokens |
| §31 动画或 §32 多部件代码 | 联动关系、依赖和关键行为成立。只查格式就交付算退步 | 区分有效验证和重复检查，记录总耗时 |

若方向仍错，先看搜索词和问答选项。若工具已停而末步仍长，单独记录，暂不削减预算。若出现 §31 的质量退化，优先回滚并对照交付物。

**回滚**：将同目录 `AGENTS.md.bak-20261213-pre-v3` 复制回 `AGENTS.md`，在新会话核对注入内容。若此后又改过规则，先比较差异，保留后续修改。

### 50.4 2026-12-13 v3.1 两处修订（待实测）

- 第 19 行改为按最新要求收尾。用户取消修改后，已有证据能说明步骤就直接回答，不再推演已取消的方案。
- 第 25 行改为先核实用途及相关版本、环境条件。缺哪项只查哪项，未要求横评时不再扩名单。

第 32–35 行的关键行为验收和缺陷修复原样保留。推理档位和预算未改。§50.1 的 5,273 tokens 是 v3 之前的样本，不能据此判断 v3.1 的收益。新会话先确认注入文本含“不再推演已取消的方案”，再按 §50.3 观察末步输出量和候选兼容性。

回到 v3 可用同目录备份 `AGENTS.md.bak-20261213-pre-v3.1` 恢复 `AGENTS.md`。上节备份用于回到 v3 之前。

### 50.5 2026-12-13 v3.2 全局规则通用化（待实测）

把具体任务留在复查记录里。全局指令只写跨任务可用的判断条件和动作。保留用户原话中的否定和限制，先用上下文消除歧义，变更要求只取消受影响的部分。查找候选时尊重用户指定的数量和范围。

第 33 行将动画示例改为检查各步骤之间的实际输入输出。仍须按原失败条件复查修复结果，不能只验格式。大文件按需读取，不限定文件格式。安全红线、本机环境、推理档位和预算未动。

从 3,714 字节改为 3,546 字节。新会话核对注入内容后，除 §50.3 原任务外，用不同领域的任务检查是否保留限制、满足指定数量、验证实际结果。尚无跨任务改善的实测结论。

回到 v3.1 可用同目录备份 `AGENTS.md.bak-20261213-pre-v3.2` 恢复 `AGENTS.md`。

---

## 51. 2026-12-14　AGENTS.md v3.2 与 high 的首轮检索实测

DSH 会话 `{SESSION_OR_DEVICE_ID}`，北京时间 02:53:55–03:02:25。核对了注入的指令全文与请求头，模型为 UD-IQ4_XS，high，最大输出 49,152，上下文 262,144。**此时尚未更换搜索引擎和部署 §52 的补丁。**

| 任务 | 耗时（秒） | 步数 | 工具调用 | 输出 tokens |
|---|---:|---:|---:|---:|
| Anima Turbo V1.2 与 V1.2B 对照 | 69.64 | 10 | 13 | 2,582 |
| 追问 V1.2B 加速下载链接 | 13.20 | 2 | 1 | 880 |
| 查找可改写提示词的 MOSS 文本编码器 | 90.36 | 11 | 15 | 4,836 |
| 追问下载链接 | 12.69 | 2 | 1 | 685 |
| 合计 | 185.89 | 25 | 30 | 8,983 |

按每轮起止事件计时，排除轮间等待。输出含推理、工具参数和正文。末步上下文 83,283 tokens。两个追问均只补查一次仓库目录。Anima 的两个版本说明及下载文件哈希有原始资料支持。MOSS 找对了双头权重，但把 6.6G 版直接定为 8 GB 显卡首选，依据不足。其 4.9% 误差以未量化 Heretic 为基准，以官方编码器为基准则为 14.5%。

与 §50.1 相似任务相比，MOSS 调查从 410.8 秒降至 90.36 秒。新提问更明确，旧轮含约 24 秒问答等待，推理档位与指令也同时变化。不能单独归因于 high 或 v3.2。暂保留两者，复杂代码与联动验收仍需按 §31–32 另测。

## 52. 2026-12-14　搜索结果重复、引擎对照与首轮修复

### 52.1 重复结果的证据

§51 第三轮的事件 101、113、123、135 对应四次 web_search，共 12 条查询。前三批正文完全相同，第四批新增网址为零。DSH 对多条查询分别发出请求并交错合并，插件缓存键含查询词。旧版 looksRelevant 按整批累计词命中，可能仅凭主体词放行。用每批合并结果回放对应查询，12/12 均通过。缺少逐引擎原始响应，尚不能确定重复最初发生在哪一层。

### 52.2 本机网络抽测

涵盖模型、开发文档、报错和中文生活查询。Bing 显式指定 en-US。耗时中位数按全部尝试计算，包含失败。非空只表示拿到来源，不能当准确率。

| 引擎 | 非空 / 尝试 | 中位耗时 | 观察 |
|---|---:|---:|---|
| Exa 免 Key | 30/30 | 376 ms | 两条原任务首条命中目标仓库和版本页 |
| Bing en-US | 21/30 | 221 ms | 多次返回泛化首页或同名项目 |
| AnySearch | 20/21 | 743 ms | 第 21 次 HTTP 402，停止测试 |
| DDG HTML、Lite | 各 0/3 | 各约 28.8 s | 取消后仍重试，连续失败后停止 |

03:22 在 0.9.100 上部署。桌面配置 `%USERPROFILE%\.dsh\profiles\desktop\cordis.patch.yml` 中，provider 为 exa，keylessFirst 为 true，回退顺序前列为 Exa、AnySearch、Bing，DDG 两入口后移。中英文池均将 Exa 排在前面，bingMarket 为 en-US。未改全局 AGENTS.md 和模型预算。

## 53. 2026-12-14　dsh-free-search 1.1.2 升级与本地补丁迁移

从 0.9.100 升至 1.1.2 后，桌面配置保留，包内补丁被覆盖。三个核心文件与校验过的 npm 发行包一致，local_search_rank.js 消失。用模拟输入核对，HTML 24,019 字符和纯文本 24,000 字符均原样返回，取消后仍发起第二次请求。新版增加[搜索动态](https://github.com/DDDMUC/dsh-free-search/releases/tag/v1.0.0)、[正文提取](https://github.com/DDDMUC/dsh-free-search/releases/tag/v1.0.7)和[按引擎设置访问策略](https://github.com/DDDMUC/dsh-free-search/releases/tag/v1.0.11)，其通用相关性检查仍与旧版一致。

### 53.1 03:27 在 1.1.2 上重新适配

文件位于桌面配置目录下的 `node_modules\dsh-free-search\lib\`。保留新版搜索动态和凭据处理。

- **fetch_provider.js**：桌面配置启用 `extract: simple`。HTML 先抽正文再限 16,000 字符。纯文本、JSON、Markdown 限 12,000 字符。按 JS 字符串长度计，提示计入上限，超限标记 truncated，避免切断代理对。限制作用于提供器返回内容，不限制网络下载字节数。
- **index.js、local_search_rank.js**：按标题和来源词覆盖率分档，归一化 URL 后去重。内存保留最多 64 组哈希，窗口 120 秒。网址高度重复且新增词未出现时标记重复。默认单引擎搜索仅在 Exa、AnySearch、Bing 之间按现有链尝试一次质量补搜，预算最多 3.5 秒。备用结果不足时保留可用结果并提示。显式指定引擎和时间过滤不走该补搜。多引擎合并后也会重排。
- **engines/shared.js**：HTML 请求和重试等待均响应取消信号。调用方取消后不再重试。

### 53.2 验证与恢复

20 组边界测试、正文提取和 Unicode 测试通过。历史合并结果中 11/12 条触发质量检查，30 组 Exa 样本均未触发。模拟补搜超时约 3.5 秒后保留原结果，缓存、取消及动态记录检查通过。隔离加载新版提供器联网复查两条原查询，均首条命中且二次请求命中缓存。正式目录导入和抓取测试通过。03:30:43 观察到 DSH 新进程，03:34 再核对四个文件与 YAML 的 SHA-256 均匹配部署清单。尚未用新窗口真实搜索日志确认整条调用链。

备份根目录为 `%USERPROFILE%\.dsh\search-backups\`。本版使用 `20261214-032747-v1.1.2\`，其中 deployed.json 记录部署后的哈希。回滚到干净的 1.1.2 时，从该目录恢复原版三个 JS 文件，移除本次新增的 local_search_rank.js，撤销 YAML 中新增的 extract 设置。保留后续用户改动。**勿用 20261214-032212 的 0.9.100 文件覆盖新版。** 后续升级先比对四个文件，再重跑边界、回放和取消测试。

## 54. 2026-12-14　Strata Manager 空闲卸载与实际配置路径

### 54.1 服务仍在，显存为何释放

北京时间 02:51:31，Manager 0.2.62 启动 Python 服务，带 `--lazy`。分析库最后一次 request_end 为 03:02:25。03:17:30 引擎日志末行记录专家档案保存并退出，间隔 15 分 05 秒。03:28 检查时 Python PID 20580 仍监听 127.0.0.1:8105，整卡占用约 865 MiB。退出早于两次搜索补丁部署。

最初只读查询 Manager 数据库未发现 backgroundPolicy，按[该版本默认策略](https://github.com/hongfaqiu/strata-manager/blob/v0.2.62/crates/runtime-core/src/policy.rs)采用 lazy、自动恢复开启、空闲 15 分钟释放。[空闲处理逻辑](https://github.com/hongfaqiu/strata-manager/blob/v0.2.62/crates/runtime-core/src/idle_model.rs)会请求 /unload 并保留服务。时间和进程状态均符合这条路径，未发现崩溃证据。

### 54.2 03:34 复核，自动释放已关闭

GUI 路径为 **设置 → 本机后台 → 空闲时释放模型内存 → 关闭**。只读核对 `%APPDATA%\io.strata.manager\strata-manager.sqlite3` 的 kv 表，backgroundPolicy 已保存为：

```json
{"mode":"lazy","autoRecover":true,"idleUnloadMinutes":0}
```

保留按需加载。0 表示关闭 Manager 的空闲定时释放，不承诺模型永不退出。尚未做超过 15 分钟无推理请求的驻留复测。要恢复默认行为，选择 15 分钟。

### 54.3 对 §49 的补充

本次 local_installations.profile.configPath 与 Python 命令行的 --config 一致，均指向 `%APPDATA%\io.strata.manager\imports\{MANAGER_IMPORT_ID}\config.json`。Manager 本次运行使用导入副本。其同目录 engine.log 是本次引擎日志。原批处理脚本仍指向 Strata 目录下的 `control\strata-qwen4-35b-ud-iq4-xs-cli.json`。两份文件当前均为端口 8105、思考预算 24,576。以后调参先看实际启动命令，不能假定两份配置自动同步。


## 55. 2026-12-15　恢复 DSH Desktop 标准预设的 75% 自动压缩阈值

- **实测症状**：黑洞测试使用 `standard` 预设。03:31 第一次触发压缩前，最后一笔正常请求输入为 147,578 tokens；成功压缩的摘要请求记录为 `maxTokens=65536`，不是 §47.15 预期的 32,768。该会话能确认 4 次压缩成功；05:03 发起的第 5 次未写入摘要，随后任务结束。
- **原因**：本机 DSH Desktop 的 `dsh-web-app`（0.2.2-rc.5）禁用了宿主级 `compaction-basic`；标准预设在自己的 `compaction` 组中另挂同名插件。旧 profile patch 改到的是禁用实例，预设仍使用默认 65,536 预留。按本机插件代码，阈值为 `min(262144 × 0.8, 262144 − 49152 − 65536) = 147456`（56.25%）。
- **修改**：仅改 `%USERPROFILE%\.dsh\profiles\desktop\cordis.patch.yml`。移除无效的宿主级覆盖，沿用本机安装包的完整标准预设插件列表，只给 `preset-standard → compaction → compaction-basic → modelPolicies` 的精确路由 `strata-iq4-xs / qwen4-35b-a3b-ud-iq4_xs` 设置 `headroomTokens: 16384`、`maxTokens: 32768`（摘要输出上限）。不改普通输出上限 49,152、思考预算、其他模型或预设、Strata 和会话缓存参数。
- **验证**：用本机 Electron 内置 DSH 加载器实际合成改前、改后、落盘后的 profile，并运行同版插件的阈值计算代码。确认目标路由阈值 **147,456 → 196,608（75%）**，摘要上限 **65,536 → 32,768**，保留原文目标 **34,078** 不变；其余插件和非目标路由等效。未重启现有桌面客户端，未跑 196K 长会话复测。下一次完整退出并重开 DSH 后，用新标准会话确认：越过 147K 不应自动压缩，接近 196K 时应触发，摘要日志应记 32,768。无需重启 Strata。
- **回滚**：将同目录备份 `cordis.patch.yml.bak-20261215-before-compaction-75` 恢复为 `cordis.patch.yml`。DSH 升级后重新对照上游标准预设插件列表，避免本地覆盖屏蔽上游新增条目。此项不修复 Strata 的 `not parked`。

## 56. 2026-12-15　新增 GSQ-RCO-IQ3_S 模型：显存红利吃到了，decode 只涨几个点

### 56.1 数据来源与可比性

- 新模型 `Qwen4-35B-A3B-Heretic-GSQ-RCO-IQ3_S`，配置 `control\strata-qwen4-35b-a3b-heretic-gsq-rco-iq3-s.json`；Manager 实际运行的是导入副本 `%APPDATA%\io.strata.manager\imports\{MANAGER_IMPORT_ID}\config.json`（同 §54.3 的机制）。对照模型 IQ4_XS 的日志在同级 `imports\{MANAGER_IMPORT_ID}\engine.log`。
- IQ3_S 日志 2026-12-15 17:52–22:35，75 条请求；IQ4_XS 日志 2026-12-12 06:15–12-15 05:37，314 条请求。两者同引擎 0.1.77、同参数（`--prefill 2048 --ple-io direct --kv int8 --max-context 262144 --kv-grow --spec 3`），差异是模型路径、草稿头路径、spill 目录。
- 两份日志来自不同会话、不同任务，**不是同 prompt 受控 A/B**；按上下文长度分档取中位数，仅作方向性结论。

### 56.2 显存红利落在哪（启动日志对照）

| 项目 | IQ4_XS | IQ3_S | 变化 |
|---|---:|---:|---:|
| 专家 arena（宿主内存） | 16.25 GiB | **12.22 GiB** | −4.03 GiB |
| 专家缓存槽位 | 3,703 | **5,064** | +37% |
| 专家缓存显存 | 5.88 GiB | 6.04 GiB | 持平（auto 填满） |
| 单专家体积 | 1.63 MiB | 1.22 MiB | −25% |
| native dense 投影 | 1,500.66 MiB / 496 | 1,303.66 MiB / 494 | −13% |
| MTP 草稿头 | `mtp-rt-1207` Q5_K 637 MiB | `mtp-rt-blk40` Q4_K 541 MiB | −15% |
| 启动后空闲显存 | 666 MiB | 621 MiB | 基本持平 |
| 非驻卡专家 | 6,537 / 10,240（11.1 GB，流下限 612 ms） | 5,176 / 10,240（6.6 GB，373 ms） | −40% 字节 |

`--expert-cache auto` 把省下的显存全部换成了额外 1,361 个槽位，没有变成更多空闲显存。

### 56.3 实测：中短上下文涨 13–15%，长上下文归零

decode 中位数，按 prompt 长度分档：

| 上下文 | IQ4_XS | IQ3_S | 变化 |
|---|---:|---:|---:|
| 0–20K | 88.5（n=66） | 87.0（n=4） | −1.7%（样本太小，噪声） |
| 20–50K | 81.9（n=66） | **92.4**（n=15） | **+12.8%** |
| 50–80K | 79.4（n=67） | **91.0**（n=11） | **+14.6%** |
| 80–100K | 80.8（n=36） | 84.5（n=8） | +4.6% |
| 100–140K | 79.6（n=72） | 79.1（n=12） | **−0.6%** |

- 专家命中率（分档中位）：IQ3_S **96.1 / 95.9 / 94.7 / 94.2%**；IQ4_XS 90.0 / 88.4 / 88.2 / 85.4%。提升 5–9 个百分点是真实的。
- 草稿接受率（分档汇总）：IQ3_S 70.4 / 77.5 / 70.3 / 69.5 / 71.0%；IQ4_XS 74.1 / 76.2 / 74.9 / 75.4 / 76.6%。同量级，没有额外收益。
- 冷 prefill @13.5K：IQ3_S **1,677.8 tok/s**（13,493 tokens / 8,042 ms）；IQ4_XS 16 条冷请求中位约 1,520 tok/s（1,453–1,604）。**+10%**。
- 日常会话 prompt 多在 100K–130K（IQ4 日志尾部均为 119K–128K），所以体感只有几个百分点。

### 56.4 为什么长上下文不涨

**① decode 不是显存带宽瓶颈。** 按日志聚合：IQ3_S 共 5,721,528 次路由查询 / 16,043 生成 token = 356 次/token；命中专家 1.22 MiB → 每 token 约 435 MiB，90 tok/s 折合约 39 GB/s，远低于 A3000 的带宽上限。单专家小 25% 省下的字节不在关键路径上；每步 4-token verify 窗口、40 层串行的小矩阵 dequant 和 kernel 开销才是主体，而它与权重位宽无关。

**② 未命中的 PCIe 流量本来就小。** 每请求日志的 `more read by the GPU over PCIe ... (x% of all routed)` 在 IQ3_S 为 1.1–4.9%，IQ4_XS 为 0.9–5.1%。折合每 token 0.3–0.5 ms，占约 11 ms/token 的 3–5%；其余未命中由 4 个 CPU pool worker 从宿主内存 arena 并行计算。即便把 PCIe 读取全部消除，上限也只有几个百分点。

**③ KV 增长把槽位收回去，attention 不随量化变快。** `--kv-grow` 每 8,192 格 KV 从专家缓存收走约 72 个槽：

| | 最大 KV cells | 最终仍放专家的槽位 |
|---|---:|---:|
| IQ3_S | 204,800（2.23 GiB，31 次增长） | **3,370 / 5,064（−33%）** |
| IQ4_XS | 131,072（1.42 GiB，139 次增长） | 2,875 / 3,634（−21%） |

同时 attention 成本随上下文线性上涨，与专家量化位宽无关。100K 以上两边都落在 ~79 tok/s。

**④ 固定项没缩。** dense 投影只小 13%，MTP 草稿层 + verify、采样、每层同步开销均不随专家量化缩小。

### 56.5 结论

- IQ3_S 的显存红利兑现在：**省 4 GiB 宿主内存、槽位 +37%、命中率 +5–9pp、冷 prefill +10%、中短上下文 decode +13–15%**。
- 长上下文 decode 不涨，是因为瓶颈在 attention/KV 与每层固定开销，不在专家权重带宽；继续调槽位、换更低位宽都不会带来长上下文提速。
- 未评估 IQ3_S 的输出质量与 IQ4_XS 的差异；本记录只覆盖速度与显存。本节未改动任何配置或权重。

### 56.6 补充：把 tok/s 拆成「每步验证耗时 × 接受率」

decode tok/s 不是单一变量。MTP spec 3 下每步（一次 verify 窗口）约产出 `1 + 3a` 个 token（a = 草稿接受率），于是：

```
ms/pass ≈ 1000 / (decode tok/s / (1 + 3a))
```

按此反推两份日志（分档中位）：

| 上下文 | IQ3_S ms/pass | IQ4_XS ms/pass | IQ3_S 接受率 | IQ4_XS 接受率 |
|---|---:|---:|---:|---:|
| 0–20K | 34.8 | 37.2 | 66.1% | 74.9% |
| 20–50K | 36.5 | 39.3 | 80.0% | 75.0% |
| 50–80K | 36.3 | 40.8 | 78.1% | 74.9% |
| 80–100K | 38.3 | 40.7 | 78.1% | 77.0% |
| 100–140K | 40.2 | 42.1 | 74.2% | 76.5% |

- **IQ3_S 真实的每步速度只比 IQ4_XS 快 5–10%**（上下文越长越接近）。这才是量化省字节的真实收益。
- 上下文 20K → 100K 每步只多 4–5 ms（attention 增量），不是主要变量。
- §56.3 的 20–80K 分档中位 +13–15% 里，约 4–5pp 来自两段日志接受率不同（内容差异），其余约 7–8% 才是每步耗时差。
- 短上下文本身不加速：IQ4_XS 在 ctx 274/313（接受率 92.6/94.7%）就有 104.2/108.9 tok/s；IQ3_S 在 13.5K（接受率 63.7–81.5%）是 82.8–98.4 tok/s。接受率 63%→95% 就能让 tok/s 摆动 ±25%，远大于两模型 5–10% 的硬件差。
- 结论：「4K 上下文 + 零注入」只是把变量压到只剩接受率，不是提速条件；上限仍约 105–112 tok/s。要大幅提升只能动每步固定成本（更大算力 / 更快 kernel / 更高接受率）。



## 57. 2026-12-18　IQ3_S：Strata 0.1.77 → 0.1.84（Windows CUDA 13）

### 57.1 更新范围及实际配置

- 只更新 **Heretic-GSQ-RCO-IQ3_S** 的模型引擎；没有升级 Manager 或它选中的全局 Control 运行环境，没有重打包模型、修改 IQ4_XS、调整推理参数。Manager 全局页仍可显示 Release 0.2.29 / 引擎 0.1.77；应以模型启动日志里的可执行路径为准。
- 模型目录：`{MODEL_DIR}`。
- 实际生效的 JSON：`%APPDATA%\io.strata.manager\imports\{MANAGER_IMPORT_ID}\config.json`。只改顶层 `exe` 和 `vision.exe`：从模型目录的 `engine\0.1.77-windows-x86_64-cuda-cuda13\` 下的同名文件，分别指到 `engine\0.1.84-qwen4-windows-x86_64-cuda-cuda13\strata.exe` 和 `strata-vision.exe`。最终 JSON 与原始 0.1.77 备份比较，除这两条路径外所有设置相同。
- 保留 INT8 KV、`--max-context 262144`、`--kv-grow`、`--prefill 2048`、`--ple-io direct`、`--spec 3`、`--spec-min-p 0.5`、`--vram-reserve-mib 512`、4 个 CPU pool worker、专家配置和快照/溢写参数。MTP 仍使用 `mtp-rt-blk40`，模型权重不变。

### 57.2 出错、改正和回退

1. 首次误用了官方 `strata-engine-0.1.84-windows-x86_64-cuda-cuda13.tar.gz`，放入 `engine\0.1.84-windows-x86_64-cuda-cuda13`。18:01–18:02 的三次实际启动都报 `native experts: expert geometry is not whole blocks`；该通用构建是 `flash_next` 几何，原有 Qwen4 自定义包需要 `q4_lite` 几何。不是 JSON 路径没生效，也不是显存不足。
2. 改用 [官方 Qwen4 0.1.84 CUDA 13 包](https://github.com/Niko1221/Strata/releases/download/v0.2.34/strata-q4-lite-0.1.84-windows-x86_64-cuda-cuda13.tar.gz)，归档 SHA-256：`6c7802119c9f179e1c1a39e6c15e55c02df3763a0066ac831d59217e5281b795`，下载后校验通过。[官方清单](https://github.com/Niko1221/Strata/releases/download/v0.2.34/strata-feed.json) 仍以 `q4_lite` 标记该模型构建，特性里有 `strata_on_main`；选包不能只看 `strata.exe` 或版本号。
3. 先把同一 Manager JSON 用临时端口实际启动，`/health` 返回 `loaded: true`，随后关闭测试进程。18:14:05，正式 Manager 日志确认使用上述 Qwen4 构建，且后续产生正常推理记录。
4. **回退到可用 0.1.77**：将同目录 `config.json.backup-pre-0.1.84-20261218T175302` 恢复为 `config.json`，再重新启动 IQ3_S。旧引擎目录完整保留。`config.json.backup-pre-qwen4-20261218T181147` 保存的是误选通用包的中间配置，**不用于回退**。

### 57.3 实际表现（非同题 A/B）

| 初步观测 | 结果 |
|---|---:|
| 1.84 鹈鹕窗口前 25 个已完成请求，prefill（仅新读） | 36,951 / 28.363 s = **1,303 tok/s** |
| 同窗口，新读 ≥1,000 的 3 次请求 | 32,122 / 18.708 s = **1,717 tok/s** |
| 同窗口，纯 decode | 30,606 / 333.823 s = **91.7 tok/s** |
| 13K–62K 档，按 Σ 输出 token / Σ 解码时间 | **1.77：90.46（51 次）；1.84：90.44（40 次）** |

1.84 个别请求到 104.2 tok/s，但草稿接受率及任务不同，不能归为引擎稳定提速。长窗口实际出现 KV 196,608 → 221,184 格、GPU 专家槽 3,481 → 3,259（让出 222 槽）；到 229,376 格时为 3,187 槽。这是容量变化，不直接等同于固定比例的 decode 降速。

## 58. 2026-12-18　DSH IQ3_S 超过 84% 未压缩：输出预留耗尽压力预算

- **已证实**：最近窗口路由是 `strata-heretic-iq3s / [本机凭据已移除]`。DSH 会话 `{SESSION_OR_DEVICE_ID}` 的 `request/header` 记录 `maxTokens: 262136`，`request/context` 记录 `contextWindow: 262144`。查验时最新用量已达 **231,663 token（约 88%）**，无压缩事件，Strata 仍在复用约 230K 的旧前缀。
- **根因**：读取正在使用的 DSH Desktop 安装包内 `dsh-compaction-basic`，此版本先算 `pressureBudget = contextWindow - request.maxTokens - headroomTokens`，正数才与 `floor(contextWindow × thresholdRatio)` 比较。IQ3_S 没命中 `55 给 IQ4_XS 单独配的策略，默认 `headroomTokens=65536`，实参算出 `262144 - 262136 - 65536 = -65528`。用安装包原函数重放，抛出 `leaving no pressure budget`；pre-step 捕获配置错误后让当前任务继续，不会在 75% 或 80% 触发正常压力压缩。即便孤立地把 headroom 改 16,384，仍为负数。
- **拟改，尚未落盘**：先备份 `%USERPROFILE%\.dsh\profiles\desktop\cordis.patch.yml`。只将 IQ3_S provider/model 的普通输出上限从 **262,136 改为 49,152**；在 `preset-standard → compaction → compaction-basic → modelPolicies` 追加 IQ3_S 精确路由，设 `headroomTokens: 16384`、摘要 `maxTokens: 32768`。原函数重放验证：`min(floor(262144 × 0.8), 262144 − 49152 − 16384) = 196608（75%）`，尾部保留目标 34,078。IQ4_XS、思考预算、Strata 后端及 Manager 配置均不需要改。
- **生效验收待做**：修改后完整退出并重开 DSH，开新的 standard 窗口，核对新 `request/header` 的 `maxTokens=49152`；越过 196,608 前后检查真正的摘要/压缩事件及摘要输出预算。不要用旧窗口的持久请求头或 GUI 百分比单独判断。本节只做调查、代码重放和文档记录，未改 DSH 配置，也未重启或手动压缩会话。


### 58.1 输出上限的来源（回查配置备份及请求头）

- **12 月 15 日 05:06:39**：为修复 56.25% 提前压缩创建的备份尚无 IQ3_S provider；IQ4_XS 的普通输出上限为 49,152。同日 **05:09:32** 的 IQ4_XS 实际请求头也是 49,152。
- **同日 17:58:42**：现存 desktop patch 的创建和修改时间，IQ3_S 以新路由加入，文件中已写 maxTokens=262136；IQ4_XS 仍为 49,152，原来的 75% 覆盖项也仍只匹配 IQ4_XS。
- **同日 17:58:54**：可查到的最早一条 IQ3_S request/header 已实际使用 262,136；12 月 16 日和 18 日的会话继续沿用。所以这是新增 IQ3_S 路由时就存在的值，不是早上修 56.25% 压缩或 12 月 18 日升引擎时改的。现存记录不能确认当时为什么选这个数。

### 58.2 IQ3_S 压缩配置已修改（2026-12-19 00:23:16 +0800）

- 用户关闭 DSH 和 Strata 推理服务后，修改 DSH Desktop 当前配置：%USERPROFILE%\.dsh\profiles\desktop\cordis.patch.yml。IQ3_S 普通请求 maxTokens：262136 → 49152，上下文保留 262144。
- 在 preset-standard → compaction → compaction-basic → modelPolicies 新增精确匹配 strata-heretic-iq3s / [本机凭据已移除] 的规则：headroomTokens 16384，摘要请求 maxTokens 32768。IQ4_XS、xhigh 思考预算、Manager JSON 和 Strata 引擎配置均未改动。
- 已解析保存后的 YAML，并对照备份确认仅上述两处配置变化。用本机安装包的压缩阈值函数校验：262144 − 49152 − 16384 = 196608（75%），保留尾部目标 34,078 token，摘要上限 32,768 token。未启动 DSH 或服务；本节记录的是配置修改时的状态，后续实际压缩验证见 §58.3。重开 DSH 后用新的 standard 会话，确认请求头 maxTokens=49152，并在跨过 196,608 token 后检查压缩事件。
- 配置回滚：同目录备份 cordis.patch.yml.bak-20261219T002316-before-iq3s-compaction-75。

### 58.3 2026-12-19：IQ3_S 的 75% 自动压缩实测通过

- 环境：DSH Desktop standard，Heretic GSQ-RCO IQ3_S，Strata 0.1.84，思考档位 off。会话 `{SESSION_OR_DEVICE_ID}`；实际请求头 `maxTokens=49152`，上下文 `262144`。测试使用本地合成工单分批喂入，未手动执行 /compact。
- 第 41 步普通请求输入 **193,964 tokens**，尚未压缩；第 42 步输入 **198,432 tokens（75.70%）**，下一个步骤前触发。两次请求跨过配置阈值 **196,608（75%）**；198,432 是本次观察到的触发前输入，不是新的配置阈值。输入口径是 DSH usage.totalTokens − outputTokens，含缓存命中。
- 日志 seq 353/354/356 依次记录 `compaction/start`、`compaction/summary`、`compaction/end`，没有错误。01:20:41.506 至 01:21:54.297（UTC+08:00），耗时 **72.791 秒**。压缩后第一个普通请求输入 **113,171 tokens**，较压缩前减少 **85,261**；两条验收锚点均答对。
- 结论：这套 DSH IQ3_S 配置的 75% 自动压缩已跑通。本次只验证 off 档和这一轮合成数据；未改 DSH、Manager 或 Strata 运行配置。


### 58.4 2026-12-20：Antigravity IQ3_S 自动压缩改为 75%

- Antigravity 0.8.7 自带独立压缩插件，不继承 Standard 配置。原默认 headroomTokens=65,536；在 262,144 上下文、49,152 普通输出预留下，阈值为 147,456（56.25%）。
- 仅给 Antigravity 的 strata-heretic-iq3s / [本机凭据已移除] 路由新增覆盖：headroomTokens=16,384，显式保持摘要 maxTokens=65,536，避免摘要预算随之下降。普通输出上限、保留策略、Standard 和 Strata 引擎不变。
- 用本机 DSH 阈值函数验证：阈值 196,608（75%），原文尾部保留预算仍是 34,078 token。尚未重启 DSH 或复跑长会话。
- DSH Desktop profile 内的回滚备份：antigravity-0.8.7-cordis.patch.yml.bak-20261220000051-before-iq3s-75。插件升级可能覆盖本地修改。



## 59. 2026-12-19～20　DSH 预设、Shell 与 SVG 工具环境

- **Standard 加载兼容**：12 月 19 日，Desktop 的 `%USERPROFILE%\.dsh\profiles\desktop\cordis.patch.yml` 把 Standard 中的 `tool-office / @deepseek-ai/dsh-tool-office` 换成 `tool-document / @deepseek-ai/dsh-tool-document`；回滚备份 `cordis.patch.yml.bak-20261219T110811-before-standard-document-compat`。此处记录的是回查到的配置差异。压缩阈值和恢复测试见 §58，不把插件兼容改动当成推理调参。
- **Antigravity 0.8.7**：仍走 DSH 的 PowerShell 命令后端，本机装有 Bash 不代表工具会自行切换 Shell。只修改该预设 `tools.js` 的 `RUN_COMMAND_DESCRIPTION`：用 `Set-Location -LiteralPath`、`Get-Content -Tail` 和 `where.exe` / `Get-Command`；需要 Bash 时显式调用 `bash.exe`。避免直接用 CMD 的 `cd /d`、Bash 的 `tail -5`，或把 PowerShell 的 `where` 当成 `where.exe`。多行 Python 写成 .py 再运行，避免 `python -c` 引号错配。后端和 Standard 未改；备份 `antigravity-0.8.7-tools.js.bak-20261219-235000`。Antigravity IQ3_S 的 75% 阈值已单列 §58.4（当时为配置/函数验证，不等同于独立的触发实测）。
- **AgentTools**：12 月 20 日把命令入口统一到 `{AGENTTOOLS_DIR}\bin`；保留其余软件 PATH，旧工具目录留作回滚。Node v24.22.3 LTS 独立于 DSH；FFmpeg 7.1 用 ComfyUI 那份的 NTFS 硬链接；Inkscape 1.4.4、ImageMagick 7.1.2-38、librsvg 2.63.5 通过统一入口。SVG Python 3.12 依赖放在独立 venv，`svg-python` 只对子进程加 Cairo DLL 路径，避免 Inkscape 内置 python 抢占全局 PATH。入口/回滚见 `{AGENTTOOLS_DIR}\README.md` 和 `user-env-before-20261220-003512.json`。
- **SVG 复测**：同一只读鹈鹕 SVG，Inkscape、ImageMagick、rsvg-convert、CairoSVG（经 svg-python）、pyvips、resvg_py 都成功出静态 PNG。ReportLab Cairo 简单矩形通过，完整 SVG 仍报 svglib `NoneType.moveTo`，去掉 clip-path 仍失败；不能把它当成只缺 DLL。系统 bare python 不保证能导入 CairoSVG；静态转图也不等于通过 SMIL 播放验收，动画用 Chrome。DSH 的新文件写入、精确编辑、grep、present（files 数组）也通过了独立复测。

## 60. 2026-12-20　35B 任务评估：可视交付与数学推理

- **中式体素建筑、体素山景**均约 6 分钟交付。建筑双击 Vite 的 index.html 黑屏，按 README 走本地 HTTP 后正常，用户实机转动/缩放体感 >30 FPS，未做仪表测量。启动方式应写入验收，避免把本地打开方式误判为没有成品。
- **船闸**（`agent-workspace\boat-lock-35b`）约 7 分半交付。暂停、重置、双击启动的逻辑测试通过后，视觉检查仍发现右闸门两侧水位画反，半满时看得最清楚。状态机测试通过不代表画面状态正确。此处记录发现，未把缺陷标为修复。
- **竞赛图三角翻转证明**：可用工具的旧会话运行超过一小时，反复用代码验证贪心/BFS，找到贪心反例但没交出有效证明。HY4 Flash 与 DS V4.1 Flash 无工具约 90 秒、89 秒完成有效证明。本地 IQ3_S 禁工具首答 349.81 秒、27,952 输出 token，触及思考软预算后收尾，证明有漏洞；给出“用弦 v1v3 拆圈、按弦方向决定翻转顺序”的提示后，130.02 秒、9,049 token 修正成功，计为有提示通过。未调整思考/输出预算；不能据此单独归因于量化精度，也不能把有提示通过算成独立解题。

## 61. 2026-12-20　修复 Windows CUDA 长会话 not parked：PR #9521 本地回移

### 61.1 改了什么，没改什么

- 原版能给短会话在 RAM 停车，但单份大快照超过 **1,024 MiB** RAM 缓存门槛时会被拒绝，现有 **8,192 MiB** SSD tier 当时并未接住它。回切可能完全冷读。这与 Windows 页文件、DSH 上下文压缩、decode 吞吐是不同问题。
- 用 Codex GPT-6 Luna Max 将 [PR #9521](https://github.com/Niko1221/Strata/pull/9521) 的核心改动隔离回移到官方 **v0.2.34 / engine 0.1.84**（基线 `debef41f5c880242a28513416abe90e713f329a3`，本地提交 `6b3eb6a2b166b9442e32e8a28d75fffd050d811c`）。用官方打包流程构建 Windows **CUDA 13 q4_lite**（包含 A3000 所需 sm_86）。编译前检查的问题是辅助程序 PATH 缺 CUDA 的 `bin\x64`，不是模型几何不兼容。host cache/spill tests 均通过。
- 启用 `STRATA_SPILL_STREAM=1` 后，满足条件的大快照从现存 KV/检查点流式写入 SSD，不先复制一整份到 RAM；读回仍须检查可用内存，内存不足时不能保证复用。不开开关则沿用原行为。原引擎、原 Manager 配置和权重保留。
- 产物根目录 `{STRATA_DIR}\scratch\spill-stream-pr9521`；引擎 `out-cuda13-q4lite\0.1.84-windows-x86_64-cuda-cuda13\strata.exe`，281,284,096 bytes，SHA-256 `2259fe34a1a7ed611414ad429b135afc408b457e236f416c91febd861c7480bc`。报告、构建/host 日志和各组原始记录见同目录 `README.md`、`build-cuda13.log`、`host-tests.log`、`runs\*`。

### 61.2 直连 A→B→A 对照（同一 IQ3_S 模型、256K INT8 KV）

短 A 的 2,389 token 在三组均复用 2,385。长 A 固定 111,021 token，B 用不同前缀，三组各一轮完整对照：

| 版本 | 切回 A 复用 | 重新预填 | 首 token |
|---|---:|---:|---:|
| 官方 0.1.84 | 0 | 111,021 | 63.734 s |
| 补丁，开关关 | 0 | 111,021 | 63.266 s |
| 补丁，开关开 | 111,017 | 4 | **2.875 s** |

开启时切到 B 写 1,492 MiB（1.301 s），B 首 token 从 2.765 增至 4.000 s；切回 A 从 SSD 读回 2.081 s，加检查点恢复约 0.277 s。测试开启组采样最低可用 RAM 为 5.16 GiB，不是恢复所需的最低门槛。测试服务在交付前已退出。

### 61.3 Manager 并排配置与 DSH 验收

- 新配置源 `{STRATA_DIR}\control\IQ3_S-1.84-SSD-Patch.json`，Manager 实际导入副本 `%APPDATA%\io.strata.manager\imports\{MANAGER_IMPORT_ID}\config.json`。原 IQ3_S 条目 `{MANAGER_IMPORT_ID}` 保留；IQ4_XS 条目 `{MANAGER_IMPORT_ID}` **未切换**。
- 新配置把 `exe`、`vision.exe`、`lib_dirs` 指向同一补丁包（原 IQ3_S 配置的 lib_dirs 仍指旧版本，未改原件）；env 加 `STRATA_SPILL_STREAM=1`。SSD spill 和专家学习文件放独立 `control\IQ3_S-1.84-SSD-Patch-state`，Manager 把 engine.log 放在自己的新 import 目录。端口 8105、模型名、API key、权重、MTP、INT8 KV、256K 及 RAM/SSD 配额保持原值，DSH 不改连接。
- 21:09:50 启动日志和实际进程路径均指向新构建；两个版本都显示 0.1.84，不能只按版本文字判断。GUI 切换：模型 → 下载模型 → 已有模型与兼容性检查 → 导入配置；只启动一条（共用 8105）。回退：停补丁条目，启动原条目。补丁可执行文件在 scratch 目录，正在使用时勿当成临时文件清走。
- DSH 以本地合成工单把 A 撑长，B 发新请求，再回 A 发短消息；保持同一模型和进程、不编辑 A 的历史。证据：新 import 目录的 `engine.log`，首轮约 21:16、第二轮约 21:21：

| A 快照 | SSD 大小 | 写入 | 读回 | 恢复 | 回切复用 / 新读 | 引擎恢复和预填 |
|---:|---:|---:|---:|---:|---:|---:|
| 119,663 token | 1,598 MiB | 1.615 s | 1.940 s | 0.303 s | 119,663 / 12 | **3.011 s** |
| 188,128 token（71.8%） | 2,441 MiB | 2.352 s | 3.035 s | 0.513 s | 188,128 / 14 | **4.443 s** |

- 原始关键行：`prompt 188142 tokens = 188128 reused + 14 read in 4443 ms`，前面同轮有 `read 188128 tokens back from the SSD tier` 和 `restored 188128 tokens (live)`。**确认写进 SSD 且从 SSD 恢复，不只是窗口内缓存命中。** DSH 表中最后一列不是 UI 首 token；这里也不代表 decode 加速。
- 结论边界：8 GiB 是 SSD 池总预算，不等同于单份快照可恢复到 8 GiB。目前实测至 2,441 MiB / 188K；未验证满 256K 或更低可用 RAM。IQ4_XS 理论适用同一机制，但内存压力更大，尚未切换或测试；若测试，先用 110K～120K 验证写入和读回，再上约 70%，不改它自己的权重和推理参数。
- 相关上游讨论：[PR #9521](https://github.com/Niko1221/Strata/pull/9521)。这里使用的是本机回移版，不能当成该 PR 已合并或官方版已发布。

