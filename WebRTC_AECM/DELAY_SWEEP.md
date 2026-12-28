# delay_sweep 使用说明

`src/delay_sweep.c` 是一个**延时捕获范围实测工具**：固定远端语料和回声路径参数，只改变回声的真实延时，对比"给延时提示"与"完全不给提示"两种条件下 AECM 的 ERLE，量化内部延时估计器的自恢复能力。

本文档对应代码版本以仓库内 `src/delay_sweep.c` 为准。

## 1. 它回答什么问题

README「已知限制」第一条：`msInSndCardBuf` 需要外部提供初值，AECM 不是完全盲估。这留下两个工程上必须搞清楚的问题：

1. **外部完全不给提示（`msInSndCardBuf = 0`），AECM 还能不能工作？**
2. **如果能，真实延时在多大范围内它能自己恢复？超出范围后掉多少？**

这直接关系到嵌入式集成方案：如果内部估计器覆盖范围够用，系统里就可以省掉"精确测量播放+采集缓冲延时"这条链路；如果不够，就必须保证外部提示的精度，或者把真实延时控制在可捕获范围内。

`aecm_test` 里的 `farend_st_delay_blind` 场景只验证了单点（真实延时 80ms、提示 0ms，ERLE 16.79 dB，见 README 实测表）。`delay_sweep` 把这个单点实验扩展成**系统扫描**：15 个延时点从 0ms 扫到 600ms，每个点跑两遍，画出能力边界。

先分清两个关键量，后面所有对照都围绕它们：

| 概念 | 含义 | 谁决定 |
|---|---|---|
| `trueDelayMs` | 信号里回声**真实**延多久 | 实验制造（bulkDelay） |
| `msInSndCardBuf` | **告诉** AECM 延时是多少 | 外部提示（hintMs） |

两者可以相同也可以不同——blind 就是真实延时 d、提示给 0；hinted 就是两者都给 d。

## 2. 实验设计

### 2.1 对照逻辑

每个真实延时点 d 跑两遍 AECM，除提示外所有输入完全相同：

| 条件 | `msInSndCardBuf` | 含义 |
|---|---|---|
| blind | 0 | 完全不给提示，全靠内部延时估计器 |
| hinted | d（真实延时） | 模拟"外部给对了"，作为该点的有利条件参照（不是绝对理论上界，见 13.1） |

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
- **各延时点的 mic 差异只是回声平移**：已对照 `synth.c` 核实——`genRoomIR` 的 h 形状只由种子、rt60、directGain 决定，bulkDelay 只存在 `ir.bulkDelay` 字段里、卷积时才作为整体偏移，不改变 h；噪声种子也固定。所以换延时点时房间反射和噪声序列完全不变，mic 的差异 = 回声整体平移 + 大延时下的尾部截断。"房间脉冲响应可能随延时参数变化"的担心在这份代码里不成立。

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

概念上可以理解为 out ≈ mic − 估计出的回声，但这只是示意：AECM 实际做的是频域抑制增益加舒适噪声，不是逐样本减法，残余回声和噪声都留在输出里。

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

1. **ERLE 天花板约 30 dB**。麦克风能量 = 回声 + 噪声，AECM 消的是回声，底噪大体保留（舒适噪声还会补噪）。回声即使被完全消除，能量比也只剩 SNR 决定的约 30 dB（精确上限公式见 12.1）。所以看到 25~30 dB 就应视为"接近全消"，不要期待 40、50 dB。这也是"含噪口径"的 ERLE，不是纯回声抑制量，严格口径见 13.2。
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

## 11. 逐行讲解

下文的 L 数字对应 `src/delay_sweep.c` 的行号。连续几行完成同一件事的合并讲，空行不单独列。建议阅读顺序：先看 11.6 的 main 了解整体流程，再回头看 buildPair 和 measureErle。

### 11.1 文件头与包含（L1–L24）

- **L1–L14**：文件头注释，交代目的（实测延时捕获范围）、做法（blind/hinted 对照）、用法和"ERLE 只在远端单讲有意义"的前提。
- **L16** `#include <math.h>`：给 L47 的 `pow` 用（噪声定标算 10 的幂）。
- **L17** `#include <stdio.h>`：`printf` / `fprintf` / `fflush`。
- **L18** `#include <stdlib.h>`：`malloc` / `free`，以及命令行解析用的 `atoi` / `atof`。
- **L19** `#include <string.h>`：`strcmp`，比较命令行参数。
- **L21–L24**：四个工程头文件——`aecm_runner.h`（`runAecm`、`AecmOptions`）、`metrics.h`（`erleDb`）、`synth.h`（信号合成全套）、`wavio.h`（包含了但全文没用，见第 10 节）。

### 11.2 实验常量（L26–L29）

```c
static const double kRt60 = 0.08;
static const double kDirectGain = 0.5;
static const double kNoiseSnrDb = 30.0;
static const double kSkipSeconds = 2.0;
```

- **L26**：混响时间 80ms。刻意选小腔体，避免混响超出 64 抽头滤波器覆盖而干扰延时结论（详见 2.2）。
- **L27**：直达声增益 0.5，固定回声强度量级。
- **L28**：回声对底噪信噪比 30dB，同时决定 ERLE 天花板（见 5.3）。
- **L29**：ERLE 统计跳过前 2 秒收敛段。
- 四个都是 `static const`：`static` 给文件作用域变量**内部链接**（仅本翻译单元可见）兼静态存储期；`const` 表示只读。注意在 C 里 `const double` **不是常量表达式**——它是只读变量，不能用在数组长度、case 标签等需要编译期常量的地方，和 `#define` 的文本替换是两回事。

### 11.3 buildPair：合成一对语料（L31–L62）

**L32 注释 + L33–L35 签名**：

```c
static void buildPair(int sr, double seconds, int trueDelayMs, uint32_t seed,
                      int16_t **far16Out, int16_t **mic16Out,
                      size_t *countOut) {
```

前四个是输入（采样率、时长秒、真实延时毫秒、随机种子），后三个是输出参数。输出用二级指针 `int16_t **`，因为数组在函数内部 malloc，要把分配到的地址写回调用方的指针变量。

**L36–L38 生成远端**：

```c
size_t farCount = 0;
double *far = genSpeechLike(sr, seconds, seed, 120.0, &farCount);
scaleToPeak(far, farCount, 8000.0);
```

- **L36**：长度先置 0，由下一行写回。
- **L37**：生成类语音信号，`120.0` 是基频 f0（男声量级）；返回 malloc 的 double 数组，实际长度写入 `farCount`。
- **L38**：峰值归一到 8000，约为 int16 满幅 32767 的 1/4（约 -12 dBFS）。留余量是因为后面卷积会叠加反射、还要加噪声，防止转 int16 时削波。

**L40–L42 回声路径**：

```c
const int delaySamp = trueDelayMs * sr / 1000;
RoomIR ir = genRoomIR(sr, seed + 7u, kRt60, delaySamp, kDirectGain);
double *echo = convolve(far, farCount, ir.h, ir.hCount, ir.bulkDelay);
```

- **L40**：毫秒换采样数。8k/16k 下每毫秒恰好 8/16 个样本，整数运算无截断误差。
- **L41**：生成房间 IR。种子用 `seed + 7u`，让 IR 的随机流与语音的错开——同一条线性同余序列如果复用，两段"随机"数据会相关。`delaySamp` 作为 bulkDelay 存进 `ir`。
- **L42**：线性卷积得到回声，`ir.bulkDelay` 让结果整体右移，输出截断到与远端等长。

**L44–L48 加噪**：

```c
double *noise = makeWhiteNoise(farCount, seed + 13u);
const double echoRms = rms(echo, farCount);
if (echoRms > 1e-9) {
    scaleToRms(noise, farCount, echoRms / pow(10.0, kNoiseSnrDb / 20.0));
}
```

- **L44**：白噪声，种子 `seed + 13u`，同样为了与语音、IR 两条随机流互不相关。
- **L45**：算回声 RMS，作为噪声定标基准。
- **L46**：防回声全零的除零保护，本实验参数下不会触发，属防御式写法。
- **L47**：目标噪声 RMS = 回声 RMS / 10^(30/20) ≈ 回声 RMS / 31.6，即 SNR 30dB。注意指数用 `/20` 而不是 `/10`——这里定标的是幅度（RMS），不是功率。

**L50–L51 合成麦克风信号**：

```c
double *mic = (double *)malloc(farCount * sizeof(double));
for (size_t i = 0; i < farCount; ++i) mic[i] = echo[i] + noise[i];
```

麦克风 = 回声 + 噪声，逐样本相加。没有近端语音——全程远端单讲是 ERLE 有意义的前提。

**L53–L55 输出**：

```c
*far16Out = toInt16(far, farCount, 1.0);
*mic16Out = toInt16(mic, farCount, 1.0);
*countOut = farCount;
```

double 转 int16（增益 1.0，不再缩放），通过输出参数交出。两路等长，所有权移交调用方。

**L57–L61 清理**：

```c
free(far);
free(echo);
free(noise);
free(mic);
roomIRFree(&ir);
```

四个 double 中间数组全部释放，`roomIRFree` 释放 IR 内部数组。函数返回后只剩两路 int16 数组活着，由调用方 free——所有权边界清晰，无泄漏。

### 11.4 measureErle：单点测量（L64–L100）

**L65–L70 签名与合成**：

```c
static double measureErle(int sr, double seconds, int trueDelayMs, int hintMs,
                          uint32_t seed) {
    int16_t *far16 = NULL;
    int16_t *mic16 = NULL;
    size_t count = 0;
    buildPair(sr, seconds, trueDelayMs, seed, &far16, &mic16, &count);
```

一次测量 = 合成 + 跑 AECM + 算指标。关键在 `trueDelayMs` 和 `hintMs` 是两个独立参数：前者决定信号里回声真实延多久，后者决定告诉 AECM 延多久——对照实验的全部机关就在这两个参数的组合上。

**L72–L76 配置**：

```c
AecmOptions options;
options.sampleRate = sr;
options.msInSndCardBuf = (int16_t)hintMs;
options.echoMode = 3;
options.cngMode = 1;
```

- **L74**：显式转 `int16_t` 匹配 API 字段类型，0~600 远不到溢出。
- **L75–L76**：抑制档位 3（默认）、舒适噪声开。blind/hinted 两条件配置完全相同，唯一差异是 L74 的提示值。

**L78–L84 运行与失败路径**：

```c
int16_t *out = NULL;
size_t outCount = 0;
if (!runAecm(far16, count, mic16, count, &out, &outCount, &options)) {
    free(far16);
    free(mic16);
    return -999.0;
}
```

失败时先释放两路输入再返回哨兵值 -999。`runAecm` 失败时不会分配输出（`*out` 保持 NULL），所以这里不用 free out。为什么用 -999 不用 0：ERLE 以 dB 计，0 dB 是有物理含义的合法结果（没压掉），不能拿来当错误标记；-999 远离任何合法值，一眼可辨。

**L86–L92 计算稳态 ERLE**：

```c
double *outD = toDouble(out, outCount);
double *micD = toDouble(mic16, count);
const size_t skip = (size_t)(kSkipSeconds * sr);
double result = -999.0;
if (outCount > skip) {
    result = erleDb(micD, count, outD, outCount, skip, outCount);
}
```

- **L86–L87**：转回 double，`erleDb` 的接口是 double 数组。
- **L88**：2 秒 × 采样率 = 要跳过的样本数（16k 下 32000）。
- **L89–L90**：输出比收敛段还短就不算，保持 -999。`--seconds` 给得太小（≤2 秒）时所有点都会是 -999，这是参数问题不是算法问题。
- **L91**：对 `[skip, outCount)` 区间算能量比，跳过启动收敛段。

**L94–L99 清理返回**：

```c
free(outD);
free(micD);
free(out);
free(far16);
free(mic16);
return result;
```

五个数组全部释放，返回稳态 ERLE。

### 11.5 runHintSweep：提示敏感度（L102–L119）

**L102–L103 注释**：点明本模式验证的假设——外部提示路径受 `FAR_BUF_LEN=256` 样本的远端缓冲容量限制。

**L105–L110 打印头**：

```c
printf("\n[Hint sensitivity] True delay fixed at %d ms, sweeping msInSndCardBuf\n",
       trueDelayMs);
printf("  farBuf capacity FAR_BUF_LEN=256 samples = %.1f ms @%dHz\n",
       256.0 * 1000.0 / sr, sr);
printf("%-14s %-14s\n", "hint(ms)", "ERLE dB");
printf("------------------------------\n");
```

- **L107–L108**：把 farBuf 容量现场换算成毫秒打出来（16k 下 16.0ms、8k 下 32.0ms），提醒读者提示路径的物理容量就这么大。`256.0` 写死，与 `aecm_defines.h` 的 `FAR_BUF_LEN` 是复制关系。
- **L109**：`%-14s` 左对齐占 14 列，两列表头。

**L112–L118 扫描循环**：

```c
const int hints[] = {0, 20, 50, 100, 150, 200, 300, 400, 500};
const int n = (int)(sizeof(hints) / sizeof(hints[0]));
for (int i = 0; i < n; ++i) {
    const double e = measureErle(sr, seconds, trueDelayMs, hints[i], 5000u);
    printf("%-14d %-14.2f\n", hints[i], e);
    fflush(stdout);
}
```

- **L112**：提示扫描表，从 0 一直给到钳位上限 500ms。
- **L113**：`sizeof(数组)/sizeof(首元素)` 求元素个数的惯用法。
- **L115**：真实延时固定、只变提示；种子写死 `5000u`，与主扫描的 `kSeed` 相同——所以 hint=300 的结果应与主扫描 300ms 点的 hinted 完全一致，可交叉校验。
- **L117**：每行刷一次输出，跑一个点看一个点，重定向到文件时中途终止也不丢已出的行。

### 11.6 main：入口与主扫描（L121–L192）

**L122–L125 默认值**：

```c
int sr = 16000;
double seconds = 10.0;
int hintSweep = 0;
int hintSweepDelay = 300;
```

采样率 16k、每点 10 秒、主扫描模式、hint-sweep 的真实延时默认 300ms。

**L127–L145 命令行解析**：

```c
for (int i = 1; i < argc; ++i) {
    const char *arg = argv[i];
    if (strcmp(arg, "--sr") == 0 && i + 1 < argc) {
        sr = atoi(argv[++i]);
    } else if (strcmp(arg, "--seconds") == 0 && i + 1 < argc) {
        seconds = atof(argv[++i]);
    } else if (strcmp(arg, "--hint-sweep") == 0) {
        hintSweep = 1;
        if (i + 1 < argc && argv[i + 1][0] != '-') {
            hintSweepDelay = atoi(argv[++i]);
        }
    } else {
        printf("Usage: %s [--sr <8000|16000>] [--seconds <sec>] "
               "[--hint-sweep [true delay ms]]\n", argv[0]);
        return 1;
    }
}
```

- **L129/L131**：`i + 1 < argc` 防止越界；`++i` 把参数值一并消费掉。若 `--sr` 是最后一个参数、后面没值，条件不成立会落到 else 打印用法退出。
- **L130/L132**：`atoi` / `atof` 不做校验，非法输入静默变 0。`--sr abc` 会得到 0，被 L147 的白名单拦下；但 `--seconds abc` 得到 0 秒，不会显式报错，只会让所有点返回 -999——这是本工具的一个小坑。
- **L133–L137**：`--hint-sweep` 先置开关；下一个参数存在且不以 `-` 开头才当作延时值消费。所以 `--hint-sweep --sr 8000` 中延时保持默认 300；副作用是负数延时永远传不进来（会被当成选项）。
- **L138–L144**：任何不认识的参数直接打印用法、返回码 1。

**L147–L155 校验与分支**：

```c
if (sr != 8000 && sr != 16000) {
    fprintf(stderr, "Only 8000 / 16000 Hz is supported\n");
    return 1;
}

if (hintSweep) {
    runHintSweep(sr, seconds, hintSweepDelay);
    return 0;
}
```

采样率白名单（AECM 硬限制）；hint-sweep 模式跑完直接返回，不进主扫描。条件 `sr != 8000 && sr != 16000` 读作"既不是 8k 也不是 16k"：sr=8000 时左边为假、sr=16000 时右边为假，都放行；只有 48000 这类两边都真才报错。

**L157–L169 理论上限与表头**：

```c
const int theoryMaxMs = 100 * 64 * 1000 / sr;
```

- **L159**：理论捕获上限按样本数换算：100 块 × 64 样本 × 1000 / 采样率，16k 得 400ms、8k 得 800ms。注意 `100` 和 `64` 是把 `MAX_DELAY`、`PART_LEN` 硬编码复制过来的——如果 AECM 侧改了这两个宏，这里不会跟着变，是一处隐藏耦合。
- **L161–L165**：打印实验参数（采样率、时长、RT60、SNR）和理论上限。
- **L167–L169**：四列表头：真实延时、blind、hinted、diff。

**L171–L176 扫描表与种子**：

```c
const int delaysMs[] = {0,  10, 20,  40,  60,  80,  100, 150,
                        200, 250, 300, 350, 400, 500, 600};
const int count = (int)(sizeof(delaysMs) / sizeof(delaysMs[0]));
const uint32_t kSeed = 5000u;
```

15 个延时点，低段密高段疏；固定种子让所有点共用同一段语音（L175 注释写明了这个意图）。

**L178–L185 主循环**：

```c
for (int k = 0; k < count; ++k) {
    const int d = delaysMs[k];
    const double blind = measureErle(sr, seconds, d, 0, kSeed);
    const double hinted = measureErle(sr, seconds, d, d, kSeed);
    printf("%-12d %-14.2f %-14.2f %-10.2f\n", d, blind, hinted,
           hinted - blind);
    fflush(stdout);
}
```

- **L180–L181**：同一个 d、同一个种子跑两遍，唯一区别是提示给 0 还是给 d。两次调用各自独立 Create/Init AECM，互不携带状态。
- **L182–L183**：第四列 `hinted - blind` 现算现打，就是表格里的 diff dB。
- **L184**：逐行刷新。

**L187–L191 收尾**：

```c
printf("\nNotes:\n");
printf("  blind  = msInSndCardBuf = 0, relies entirely on the internal delay estimator\n");
printf("  hinted = msInSndCardBuf = true delay, used as the upper-bound reference\n");
printf("  close values mean the internal estimator self-recovers; a large gap means the delay exceeds its capability\n");
return 0;
```

打印三行判读说明（blind/hinted 定义、diff 的含义），正常退出返回 0。

## 12. 基础概念速览

供第一次接触回声消除的读者，已熟悉可跳过。

### 12.1 ERLE：回声抑制量

全称 Echo Return Loss Enhancement，处理前后能量比取对数：

$$
\mathrm{ERLE} = 10\log_{10}\frac{E_{\mathrm{before}}}{E_{\mathrm{after}}}
$$

dB 与能量倍数的对应：

| ERLE | 输出能量降到输入的 |
|---|---|
| 0 dB | 1（没压） |
| 10 dB | 1/10 |
| 20 dB | 1/100 |
| 30 dB | 1/1000 |

只在远端单讲时有意义（输出里本该没有近端语音）。本实验 mic 含噪声，所以这是"含噪口径"的 ERLE。回声被完全消除、输出只剩噪声时的精确上限：

$$
\mathrm{ERLE}_{\max} = 10\log_{10}(1 + 10^{\mathrm{SNR}_{\mathrm{dB}}/10}) \approx 30.0\ \mathrm{dB}
$$

SNR = 30dB 代入即 10log10(1001)。严格纯回声口径的做法见 13.2。

### 12.2 RMS 与 SNR

RMS（均方根）衡量一段信号的有效幅度：

$$
\mathrm{RMS} = \sqrt{\frac{1}{N}\sum_{i=0}^{N-1} x^{2}(i)}
$$

SNR 用幅度比表示（功率比取 10log，幅度比取 20log）：

$$
\mathrm{SNR}_{\mathrm{dB}} = 20\log_{10}\frac{\mathrm{RMS}_{\mathrm{echo}}}{\mathrm{RMS}_{\mathrm{noise}}}
$$

反推噪声定标目标，就是 buildPair L47 那行代码：

$$
\mathrm{RMS}_{\mathrm{noise}} = \frac{\mathrm{RMS}_{\mathrm{echo}}}{10^{\mathrm{SNR}_{\mathrm{dB}}/20}}
$$

30dB 对应噪声幅度约为回声的 3.16%。例：回声 RMS 1000 → 噪声 RMS 31.6。

### 12.3 收敛：为什么跳前 2 秒

AECM 的线性滤波器是自适应的：启动时系数尚未适配回声路径，需要一段数据才收敛；延时估计器同样要积累历史才能锁定。时间轴：

```
0s           ~2s                     10s
|-- 启动收敛 --|------- 稳态统计 -------|
   不计入 ERLE        erleDb 的 [skip, end)
```

把收敛段算进去会拉低稳态指标，混淆"算法能力"和"启动速度"两件事。

### 12.4 卷积：回声是怎么来的

回声不是远端信号简单乘个系数，而是经过房间路径的卷积：

$$
\mathrm{echo}(n) = \sum_{k} h(k) \mathrm{far}(n-k)
$$

h 是房间脉冲响应（直达 + 反射 + 混响），卷积把每个历史样本按 h 加权叠加——这就是"回声拖尾"的来源。bulkDelay 再整体平移，模拟缓冲/声卡路径的纯延时。注意卷积不是逐点乘法。

## 13. 方法论：怎样下结论才可靠

### 13.1 hinted 不是绝对理论上界

hinted 只是"外部提示给对了"的有利条件参照，仍受 AECM 内部机制约束：

- 提示被钳位到 0~500ms（600ms 点实际按 500 处理，见 5.3）；
- 钳位后内部统一 +10ms 偏置；
- `msInSndCardBuf` 名义上是"声卡缓冲延时"，不是完整声学路径延时；实验把它当总延时提示用，内部还会叠加自己的估计；
- 提示路径本身可能受 farBuf 容量限制（待验证假设，正是 `--hint-sweep` 要回答的）。

所以 diff 大说明"内部估计不如外部提示"，不能直接换算成"距离理论最优差多少"。

### 13.2 ERLE 的口径：含噪 vs 纯回声

本实验 mic = echo + noise，`erleDb` 算的是处理前后总能量比：噪声进了分子也留在分母，天花板被 SNR 压到约 30dB。要严格的纯回声抑制量，需要：

- 保留合成时的 echo 真值分量（synth 分开生成再相加，拿得到）；
- 用 `metrics` 的最小二乘分解取回声增益 g_e（先做滞后对齐）；
- 注意 **mic − out 不是纯残余回声**：噪声、舒适噪声、非线性压制都混在里面，直接相减会歪曲结论。

`aecm_test` 的双讲场景用的就是分解口径；`delay_sweep` 选能量比是为了简单、快、可横向比较。`erleDb` 内部是否分帧、如何处理静音段，以 `metrics.c` 实现为准，本文未逐行核对。

### 13.3 判定标准与重复实验

- **先定阈值再跑**：例如"diff ≤ 3dB 视为自恢复"，避免看完数据再挑标准。
- **单种子单时长只是线索**：换几个种子、换时长重复，边界位置稳定才算结论。
- 固定种子保证的是"同一套语料下可比"，不是"结论对任意语料成立"。
- 各延时点的 mic 差异只是回声平移 + 尾部截断（IR 形状与噪声序列不随延时变，已对照 `synth.c` 核实，见 2.2），所以横向比较是干净的。

## 14. 内部机制：已核实与待深入

### 14.1 已经从源码核实的

| 事实 | 出处 |
|---|---|
| `msInSndCardBuf` 钳位 0~500ms，超出返回 12100 警告 | `echo_control_mobile.c` 的 WebRtcAecm_Process |
| 钳位后统一 +10ms | 同上 |
| 延时估计用于设置 farBuf 读指针（knownDelay） | `WebRtcAecm_EstBufDelay` 函数注释 |
| `FAR_BUF_LEN = PART_LEN4 = 256` 样本 | `aecm_defines.h` |
| `MAX_DELAY = 100` 块，历史 `far_history[65×100]` | `aecm_defines.h` / README 内存节 |

### 14.2 还没核实、需要继续读的

1. **提示如何参与估计**：knownDelay 与延时估计器输出如何合成、提示是否只是搜索起点——读 `echo_control_mobile.c` 的 EstBufDelay / DelayComp 全文。
2. **FAR_BUF_LEN 是否构成提示路径硬限制**：256 样本只是缓冲容量，不能直接推出"提示最大 16/32ms"；要看 farBuf 读写逻辑，再用 `--hint-sweep` 实测互相印证。
3. **估计器的搜索策略**：`delay_estimator.c` 如何锁定延时、为什么实际捕获范围小于 6400 样本的理论历史长度。

### 14.3 下一步阅读路线

想真正回答"AECM 能自动捕获多大延时"，实验框架已经够用，接下来按这条链读内部源码：

```
WebRtcAecm_Process        msInSndCardBuf 入口：钳位、+10
  → WebRtcAecm_EstBufDelay  knownDelay：提示 → farBuf 读指针
  → WebRtcAecm_DelayComp    缓冲 stuffing
  → delay_estimator.c       延时估计：MAX_DELAY 历史如何搜索
```

三处串起来，才能解释"为什么能自恢复、理论多远、实际为什么更短"。

### 14.4 整体执行流程

```
main
 ├─ 解析参数 / 校验采样率
 ├─ --hint-sweep ? ── 是 → runHintSweep（固定真实延时，扫 hint）→ 退出
 └─ 否：主扫描
     for d in delaysMs:
         blind  = measureErle(d, hint=0)
         hinted = measureErle(d, hint=d)
         打印 d / blind / hinted / diff

measureErle
 ├─ buildPair：genSpeechLike → scaleToPeak → genRoomIR → convolve
 │             → makeWhiteNoise → scaleToRms → mic=echo+noise → toInt16
 ├─ runAecm：每 10ms 帧 BufferFarend → Process
 └─ erleDb：跳前 2s，算稳态能量比
```