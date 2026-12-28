# delay_sweep 使用说明

`src/delay_sweep.c` 是一个**延时捕获范围实测工具**：固定远端语料和回声路径参数，只改变回声的真实延时，对比"给延时提示"与"完全不给提示"两种条件下 AECM 的 ERLE，量化内部延时估计器的自恢复能力。

本文档对应代码版本以仓库内 `src/delay_sweep.c` 为准。

## 1. 它回答什么问题

README「已知限制」第一条：`msInSndCardBuf` 需要外部提供初值，AECM 不是完全盲估。这留下两个工程上必须搞清楚的问题：

1. **外部完全不给提示（`msInSndCardBuf = 0`），AECM 还能不能工作？**
2. **如果能，真实延时在多大范围内它能自己恢复？超出范围后掉多少？**

这直接关系到嵌入式集成方案：如果内部估计器覆盖范围够用，系统里就可以省掉"精确测量播放+采集缓冲延时"这条链路；如果不够，就必须保证外部提示的精度，或者把真实延时控制在可捕获范围内。

`aecm_test` 里的 `farend_st_delay_blind` 场景只验证了单点（真实延时 80ms、提示 0ms，ERLE 16.79 dB，见 README 实测表）。`delay_sweep` 把这个单点实验扩展成**系统扫描**：15 个延时点从 0ms 扫到 600ms，每个点跑两遍，画出能力边界。

## 2. 实验设计

### 2.1 对照逻辑

每个真实延时点 d 跑两遍 AECM，除提示外所有输入完全相同：

| 条件 | `msInSndCardBuf` | 含义 |
|---|---|---|
| blind | 0 | 完全不给提示，全靠内部延时估计器 |
| hinted | d（真实延时） | 模拟"外部给对了"，作为该点的上界参照 |

输出表格的最后一列 `diff dB = hinted − blind`，判读规则：

- **blind ≈ hinted（diff 接近 0）**：内部估计器在该延时下完成了自恢复，外部提示可有可无；
- **blind 明显低于 hinted（diff 大）**：延时超出内部估计器能力，外部提示在这个区间是必需的；
- **blind 和 hinted 都低**：瓶颈不在延时，而在别处（如混响超出 64 抽头线性滤波器的覆盖），该点对"延时结论"没有区分度。

### 2.2 控制变量的几个刻意选择

代码顶部四个常量都是为"让差异只来自延时"服务的：

| 常量 | 值 | 为什么这么定 |
|---|---|---|
| `kRt60` | 0.08 s | 小腔体短混响。AECM 线性滤波器只有 64 抽头（16kHz 下约 4ms），混响一重效果就掉，会污染"延时"这个单一变量的结论 |
| `kDirectGain` | 0.5 | 直达声增益，固定回声强度量级 |
| `kNoiseSnrDb` | 30 dB | 麦克风底噪相对回声的信噪比，同时决定了 ERLE 的天花板（见 5.3） |
| `kSkipSeconds` | 2.0 s | 计算 ERLE 时跳过前 2 秒，避开启动收敛段（`CONV_LEN` 启动期 + 延时估计收敛） |

另外两处关键控制：

- **固定随机种子 `kSeed = 5000`**：所有延时点用同一段远端类语音、同一组房间反射和噪声实现，点与点之间的差异只来自延时本身。
- **全程远端单讲**：麦克风里只有回声和噪声，没有近端语音。ERLE 是能量比，输出里本来就该有近端语音时这个比值没有意义（把近端压掉反而 ERLE 更高），所以本工具刻意不构造双讲。

## 3. 信号合成链路（buildPair）

`buildPair()` 在内存里合成一对 `(farend, mic)`，不落盘、不读 WAV。流程：

```
genSpeechLike(sr, seconds, seed=5000, f0=120Hz)   类语音远端信号
        │  scaleToPeak → 峰值 8000（int16 满幅 32767，约 -12 dBFS，留足余量防削波）
        ▼
delaySamp = trueDelayMs * sr / 1000               毫秒延时换算成采样数
        │
genRoomIR(sr, seed+7, RT60=80ms, delaySamp, 0.5)  房间脉冲响应
        │  直达声 0.5 + 6 个早期反射（2~30ms 随机位置、随机正负）
        │  + 10ms 起指数衰减的晚期混响，IR 总长 250ms
        ▼
convolve(far, ir.h, ir.bulkDelay)                 回声 = 远端 ⊛ IR，整体右移 delaySamp
        │
makeWhiteNoise(seed+13) → scaleToRms              白噪声按回声 RMS / 10^(30/20) 定标
        ▼
mic[n] = echo[n] + noise[n]                       麦克风信号
        │
toInt16(far), toInt16(mic)                        转 int16 交给 AECM
```

几个要点：

- **延时和混响是分开建模的**。`bulkDelay` 模拟的是播放缓冲、声卡、采集缓冲这类**纯延时**（回声路径整体平移），`genRoomIR` 内部生成的是房间冲激响应形状。扫描扫的是前者——这正是实际系统里最难测准、也最容易超范围的部分。
- **类语音信号**由浊音（基频脉冲串过三个共振峰）和清音（噪声过共振峰）按音节交替组成，带停顿，f0 = 120Hz 模拟男声。比白噪声更接近语音的频谱和统计特性，但比真实录音可控、可复现。
- **卷积输出截断到与输入等长**：大延时下回声尾部少量样本被截掉，对整段稳态 ERLE 影响可忽略。
- 两路输出都是 `malloc` 数组，等长，由调用方 `free`。

## 4. 单点测量（measureErle）

`measureErle(sr, seconds, trueDelayMs, hintMs, seed)` 跑一遍完整流程并返回稳态 ERLE：

1. `buildPair` 合成语料；
2. 配置 `AecmOptions`：`echoMode = 3`（默认档）、`cngMode = 1`（舒适噪声开）、`msInSndCardBuf = hintMs`；
3. `runAecm` 整段处理——内部每 10ms 帧先 `WebRtcAecm_BufferFarend` 再 `WebRtcAecm_Process`，每次调用都是全新实例（Create/Init），**点与点之间不携带任何状态**；
4. 跳过前 `kSkipSeconds` 秒，对剩余段计算 ERLE：

$$
\mathrm{ERLE} = 10\log_{10}\frac{\sum_{n}\mathrm{mic}^{2}(n)}{\sum_{n}\mathrm{out}^{2}(n)}
$$

5. 任一步失败返回哨兵值 **-999.0**，表格里看到 -999 就是该点跑挂了，不是"效果极差"。

关于对齐：AECM 输出相对输入有固定 112 样本的固有滞后（16kHz 下 7ms，见 README）。这里做的是**整段能量比**、不做逐样本对齐，7ms 错位对 8 秒量级的能量积分影响可忽略，与 `metrics.c` 里最小二乘分解必须先对齐的要求不同。

## 5. 主扫描模式（默认）

### 5.1 扫描点与理论上限

延时点共 15 个：

```
0, 10, 20, 40, 60, 80, 100, 150, 200, 250, 300, 350, 400, 500, 600  (ms)
```

低段密（0~100ms 步长 10~20ms）、高段疏，重点刻画能力边界附近的下降沿。

理论上限来自 AECM 内部延时估计器的历史长度（`aecm/aecm_defines.h`）：

- `MAX_DELAY = 100` 个块，每块 `PART_LEN = 64` 样本；
- 历史覆盖 100 × 64 = 6400 样本，换算成时间：

$$
T_{\max} = \frac{100 \times 64 \times 1000}{f_{s}}\ \mathrm{ms}
$$

即 **16kHz 下约 400ms，8kHz 下约 800ms**。这是数据结构决定的硬上限，实际可靠捕获范围通常小于它——这正是本工具要实测的。扫描点里 400 / 500 / 600ms 就是压在 16kHz 理论边界附近和之外的探针。

### 5.2 输出格式

程序打印如下表（数值为占位，非实测）：

```
AECM delay capture range measurement
Sample rate 16000 Hz, duration 10.0 s, RT60 80 ms, SNR 30 dB
Internal estimator theoretical limit: MAX_DELAY=100 blocks x 64 samples ~= 400 ms

true delay ms blind(hint 0)  hinted(exact)  diff dB
------------------------------------------------------------
0             xx.xx          xx.xx          xx.xx
10            xx.xx          xx.xx          xx.xx
...
600           xx.xx          xx.xx          xx.xx
```

每行一个延时点，每行背后是两次独立的 AECM 全程运行（默认参数下共 15 × 2 = 30 次，每次 10 秒音频）。逐行 `fflush`，可以边跑边看。

### 5.3 读数时的三个注意点

1. **ERLE 天花板约 30 dB**。麦克风能量 = 回声 + 噪声，AECM 消的是回声，底噪大体保留（舒适噪声还会补噪）。回声即使被完全消除，能量比也只剩 SNR 决定的约 30 dB。所以看到 25~30 dB 就应视为"接近全消"，不要期待 40、50 dB。
2. **600ms 点的 hinted 不是真正的"给对了"**。`WebRtcAecm_Process` 会把 `msInSndCardBuf` 钳位到 0~500ms（超出返回警告码 12100，`aecm_runner.c` 把它当警告放行）。因此 16kHz 下 600ms 点的 hinted 实际是"给 500ms 提示"的结果，该行的 diff 解读要打折。500ms 及以内的点不受影响。
3. **提示值内部会加 10ms**。`WebRtcAecm_Process` 对钳位后的提示统一 `+10` 再使用，属于算法自身的偏置，blind 和 hinted 两个条件同样受它影响，不影响对照结论。

## 6. 提示敏感度模式（--hint-sweep）

主扫描回答"真实延时多大时还能自恢复"；`--hint-sweep` 反过来：**固定真实延时，扫描给 AECM 的提示值**，看提示给得不准时结果怎么变。

```
真实延时固定（默认 300ms，可指定）
hint 扫描点：0, 20, 50, 100, 150, 200, 300, 400, 500  (ms)
```

它验证的假设写在代码注释里：**外部提示路径受远端缓冲容量限制**。`FAR_BUF_LEN = 256` 样本（`PART_LEN4`），换算成时间：

| 采样率 | farBuf 容量对应时间 |
|---|---:|
| 16000 Hz | 16.0 ms |
| 8000 Hz | 32.0 ms |

提示的作用本质是设置远端缓冲的读指针位置，而缓冲本身只装得下 16ms（16kHz）的数据——所以"给个几百毫秒的提示"不可能靠缓冲直接实现，大延时必须经过内部延时估计器换算。这个模式的输出能看出：

- hint 从 0 逼近真实值时 ERLE 是否单调改善；
- hint 超过真实值后是否劣化（提示过头等效于把参考信号对错位）;
- 给对提示（hint = 300）与主扫描同点的 hinted 结果应一致（同种子、同参数），可作交叉校验。

每行一次运行，共 9 次。

## 7. 编译与运行

### 7.1 编译

与整个工程一起编译（VS 2022，无需打开 IDE）：

```bat
build.bat Release x64
```

产物：`build\x64\Release\delay_sweep.exe`。也可以打开 `WebRTC_AECM.sln` 单独生成 `delay_sweep` 项目（`src/delay_sweep.vcxproj`）。

### 7.2 命令行参数

```
delay_sweep [--sr <8000|16000>] [--seconds <秒>] [--hint-sweep [真实延时ms]]
```

| 参数 | 默认 | 说明 |
|---|---|---|
| `--sr` | 16000 | 采样率，仅支持 8000 / 16000，其他值直接报错退出 |
| `--seconds` | 10.0 | 每个测量点的语料时长（秒）。加大可让稳态段更充分，代价是运行时间线性增长 |
| `--hint-sweep` | 关 | 开启提示敏感度模式；后面可跟一个不以 `-` 开头的数作为固定真实延时，不跟则用 300ms |
| 其他任意参数 | — | 打印用法并退出（返回码 1） |

### 7.3 典型用法

```bat
cd /d E:\Project_AEC\Workspace\WebRTC_AECM

:: 默认：16kHz、10 秒、主扫描（30 次运行）
build\x64\Release\delay_sweep.exe

:: 8kHz 对照：理论上限翻倍到约 800ms，看边界是否随采样率平移
build\x64\Release\delay_sweep.exe --sr 8000

:: 加长语料，让大延时点收敛更充分
build\x64\Release\delay_sweep.exe --seconds 15

:: 提示敏感度：真实延时固定 300ms
build\x64\Release\delay_sweep.exe --hint-sweep

:: 提示敏感度：真实延时固定 200ms、8kHz
build\x64\Release\delay_sweep.exe --sr 8000 --hint-sweep 200

:: 结果留档
build\x64\Release\delay_sweep.exe > out\delay_sweep_16k.txt
```

两个采样率各跑一遍主扫描是有价值的对照：如果捕获边界按采样率成比例平移（16k 约 400ms ↔ 8k 约 800ms），说明边界确实由 `MAX_DELAY × PART_LEN` 的样本数决定，而不是某个按毫秒写死的逻辑。

## 8. 关键常量速查

工具侧（`delay_sweep.c`）：

| 常量 | 值 | 作用 |
|---|---|---|
| `kRt60` | 0.08 s | 房间混响时间 |
| `kDirectGain` | 0.5 | 直达声增益 |
| `kNoiseSnrDb` | 30 dB | 回声对底噪信噪比 |
| `kSkipSeconds` | 2.0 s | ERLE 统计跳过的收敛段 |
| `kSeed` | 5000 | 固定种子（IR 用 seed+7，噪声用 seed+13） |
| `delaysMs[]` | 0~600ms 共 15 点 | 主扫描真实延时表 |
| `hints[]` | 0~500ms 共 9 点 | 提示敏感度扫描表 |
| `echoMode / cngMode` | 3 / 1 | AECM 抑制档位与舒适噪声 |
| 失败哨兵 | -999.0 | 表格中出现即该点运行失败 |

AECM 侧（与本实验直接相关的内部参数）：

| 常量 / 行为 | 值 | 出处 |
|---|---|---|
| `PART_LEN` | 64 样本 | `aecm_defines.h`，频域分区长度 |
| `MAX_DELAY` | 100 块 | 延时估计器历史长度 → 理论上限 6400 样本 |
| `FAR_BUF_LEN` | 256 样本 | 远端缓冲容量 → 16ms@16k / 32ms@8k |
| 提示钳位 | 0~500 ms | `echo_control_mobile.c`，超出返回 12100 警告 |
| 提示偏置 | 钳位后 +10 ms | 同上 |
| 固有滞后 | 112 样本 | 输出相对输入，7ms@16k / 14ms@8k（README 标定） |

## 9. 局限与边界

如实说明这个工具测不到什么：

- **合成语料，不是真实录音**。类语音 + 合成 IR 的结论是机制层面的（估计器覆盖范围、边界位置），不能直接当产品级指标。真实设备的扬声器非线性、时钟漂移都不在模型里。
- **延时全程恒定**。不测延时突变、缓漂、播放/采集时钟不同步这些动态场景。
- **只测远端单讲**。双讲下延时误差与双讲检测耦合的行为（吞字）不归它管，那是 `aecm_test` 双讲场景的事。
- **ERLE 上限约 30 dB**（SNR 决定），高分段分辨力有限。
- **600ms 点 hinted 被钳位到 500ms**，该行对照不严格（见 5.3）。
- 每个测量点独立初始化 AECM 实例，测的是"冷启动后能否收敛到该延时"，不是"运行中延时跳变后能否跟踪"。

## 10. 与其他工具的关系

| 工具 | 定位 | 与 delay_sweep 的关系 |
|---|---|---|
| `aecm_test.exe` | 6 场景综合测试 + 功能验证 | 其中 `farend_st_delay_blind` 是单点延时实验；delay_sweep 是它的系统化扫描版 |
| `aecm_cli.exe` | 处理任意真实 WAV 对 | 用 delay_sweep 摸清边界后，拿真实录音在边界内外各验一组 |
| `aecm_runner.{h,c}` | AECM 薄封装 | 三者共用的运行入口，本工具的 echoMode/cngMode/提示都经它传入 |
| `synth.{h,c}` | 语料合成 | 提供类语音、房间 IR、卷积、定标 |
| `metrics.{h,c}` | 度量 | 本工具只用其中的 `erleDb`（整段能量比），不用双讲分解那套 |

依赖说明：`delay_sweep.c` 包含了 `wavio.h` 但实际未调用任何 WAV 读写——本工具全程内存合成，不产生任何音频文件，只向标准输出打印表格。