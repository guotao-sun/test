# synth 使用说明（测试语料合成模块）

`src/synth.{h,c}` 是测试语料合成模块：生成**类语音信号**、**房间脉冲响应**和**白噪声**，并提供卷积与电平定标工具。`aecm_test` 的 6 个场景和 `delay_sweep` 的全部延时点，语料都出自这里。

本文档对应代码版本：`synth.c` 共 180 行，`synth.h` 共 62 行，行号以当前仓库内文件为准。

## 1. 为什么要合成，不用真实录音

这是整个测试工程的方法论基础（`synth.h` 头部注释写明了）：

- **合成数据能拿到真值**。麦克风信号里的回声分量 e(n) 和近端分量 s(n) 是分别生成、再相加的，所以两者都已知。`metrics.c` 的最小二乘分解 `out ≈ g_e·echo + g_s·near` 正是靠这两个真值分量，才能把"回声压掉了多少"和"近端损伤了多少"拆开度量。
- **真实录音做不到**。录到的麦克风信号里回声和近端天然混在一起，无法分离，只能主观听评。
- **可控、可复现**。固定种子后每次生成完全相同的信号；想单独改延时、混响、信噪比中的任何一个变量，改一个参数就行——`delay_sweep` 的对照实验就建立在这上面。

代价是：合成信号不是真语音，结论是机制层面的，不能直接当产品级指标（详见第 9 节）。

## 2. 模块组成一览

| 组件 | 函数 | 作用 |
|---|---|---|
| 随机源 | `rngInit` / `rngNext` / `rngUniform` / `rngRange` / `rngGauss` | 线性同余发生器，固定种子可复现；提供均匀分布和高斯分布 |
| 共振峰滤波器 | `resonatorSet` / `resonatorProcess` | 二阶 IIR 谐振器，模拟声道共振峰 |
| 类语音生成 | `genSpeechLike` | 音节串：浊音脉冲串 / 清音噪声过三个共振峰 |
| 房间模型 | `genRoomIR` / `roomIRFree` | 直达声 + 早期反射 + 指数衰减晚期混响 |
| 卷积 | `convolve` | 时域直接卷积，支持整体纯延时 |
| 电平工具 | `rms` / `scaleToRms` / `scaleToPeak` / `makeWhiteNoise` | 能量定标与白噪声 |

**所有权约定**：所有返回 `double *` 的函数都在内部 malloc/calloc，调用方负责 free；`RoomIR` 用配套的 `roomIRFree` 释放。模块内不做 int16 转换——`toInt16` / `toDouble` 在 `wavio` 模块里，不属于 synth。

## 3. 类语音信号模型（genSpeechLike）

### 3.1 源-滤波器模型

语音产生的经典简化模型：**声门激励（源）→ 声道滤波（滤波器）**。本模块照此实现：

```
浊音（70% 概率）：基频脉冲串 ──┐
                              ├→ 三个并联共振峰 F1/F2/F3（加权 1 / 0.6 / 0.3）→ 音节包络 → 输出
清音（30% 概率）：高斯噪声 ───┘
```

![类语音信号：源-滤波器模型与音节时间结构](assets/synth-speech-model.png)

图：类语音信号的源-滤波器模型与音节时间结构。上半是 genSpeechLike 的生成链路，下半是音节与停顿的排布（对应 3.2 节）。

- **浊音**（元音类）：声带振动产生周期性脉冲，基频 f0 决定音高。这里用占空比 40% 的半正弦脉冲串近似声门激励，再减 0.3 让波形不对称（负基线、正脉冲），更接近声门脉冲的形状；附带的少量直流分量对测试无影响。
- **清音**（摩擦音类）：声带不振动，气流湍流成噪声。这里用高斯白噪声乘 0.5。
- **声道滤波**：三个二阶谐振器并联，中心频率在每个音节内随机取：

| 共振峰 | 频率范围 | 带宽 | 加权 |
|---|---|---|---|
| F1 | 300~800 Hz | 80 Hz | 1.0 |
| F2 | 900~2300 Hz | 110 Hz | 0.6 |
| F3 | 2500~3200 Hz | 160 Hz | 0.3 |

这三个频段大致对应真实语音的前三个共振峰分布范围（F1 与开口度相关、F2 与舌位前后相关），带宽取典型量级。每音节随机取值，等效于"不同元音"。

### 3.2 音节结构

- 开头留 80ms 静音（t 从 0.08 起）。
- 每个音节时长 0.12~0.34 秒随机，70% 概率浊音、30% 清音。
- 音节内基频 f0 = f0Base × U(0.85, 1.2)，再叠加 5Hz、±2% 的颤音（vibrato），模拟自然语音的音高微抖。`f0Base` 区分说话人：男声约 110~130Hz，女声约 190~230Hz。
- 音节两端用半正弦包络 `sin(π·i/n)` 淡入淡出，避免边界突变产生咔哒声。
- 音节间停顿 0.04~0.22 秒随机；音节起点距结尾至少 0.5 秒（最长音节 0.34 秒，故尾部静音至少约 0.16 秒）。按均值估算占空比约六成——有活跃段也有停顿，这对 AECM 的 VAD、双讲检测、延时估计才是像样的输入。

### 3.3 为什么不用白噪声当语料

白噪声频谱平坦、统计平稳，自适应滤波器在这种输入下收敛最快、效果最好，会**高估** AECM 对真实语音的表现。类语音有谐波结构、共振峰、能量起伏和停顿，更接近算法实际要处理的信号。但注意一个反面教训（README 记录过）：类语音的基频周期性会让互相关在基频整数倍处出现次峰，**做延时标定要换白噪声**，否则可能锁到错误滞后上。

## 4. 谐振器的数学（resonatorSet / resonatorProcess）

二阶 IIR 差分方程：

$$
y(n) = b_{0} x(n) + a_{1} y(n-1) + a_{2} y(n-2)
$$

系数由极点位置决定。设中心频率 fc、带宽 B、采样率 fs，极点半径与系数为：

$$
r = e^{-\pi B / f_{s}},\qquad a_{1} = 2r\cos(2\pi f_{c} / f_{s}),\qquad a_{2} = -r^{2},\qquad b_{0} = 1 - r
$$

- 一对共轭极点位于半径 r、角度 ±2π·fc/fs 处：角度决定谐振频率，半径决定衰减速度。
- 带宽 B 与半径的关系来自极点的指数衰减包络：每样本衰减 r，对应半功率带宽约 B Hz。B 越宽，r 越小，谐振越钝、拖尾越短。
- `b0 = 1 - r` 是简化的增益归一，让不同带宽的谐振器输出量级大致可比，不是精确的峰值归一。
- `resonatorProcess` 每次处理一个样本，更新 y1/y2 两个历史状态——这是标准的直接 II 型转置结构的简化写法（只有反馈节，无零点）。

## 5. 房间脉冲响应模型（genRoomIR）

IR 总长固定 250ms，由三部分**叠加**而成（注意都是 `+=`，前 30ms 内三部分可能重叠相加）：

| 部分 | 位置 | 幅度 | 说明 |
|---|---|---|---|
| 直达声 | h[0] | directGain | 参考时刻的直达路径 |
| 6 个早期反射 | 2~30ms 随机 | directGain × U(0.2, 0.6) × 随机正负 | 墙面一次/二次反射的粗略模拟，正负号模拟反射相位翻转 |
| 晚期混响 | 10ms 起至 250ms | 0.15 × directGain × 指数衰减包络 × 高斯噪声 | 统计混响尾 |

晚期混响的衰减包络按 RT60 定义构造：RT60 是声能衰减 60dB 所需时间，对应**幅度**降到 1/1000。每样本衰减因子取

$$
d = e^{-6.9078 / (T_{60} f_{s})}
$$

其中 6.9078 ≈ ln 1000。经过 T60 × fs 个样本后包络恰好乘到 exp(-6.9078) ≈ 0.001，即 -60dB——这就是代码里 `decay = exp(-6.9078 / (rt60 * sampleRate))` 的来历。

两个容易误解的点：

- **bulkDelay 不在 h 里**。纯延时（播放缓冲、声卡路径）单独存在 `ir.bulkDelay` 字段，卷积时才作为整体偏移加上。房间形状和纯延时分离，`delay_sweep` 才能只扫延时不动混响。
- **rt60 只控制晚期混响**。直达声和早期反射的幅度不随 rt60 变；把 rt60 从 80ms 调到 350ms，变的是混响尾的长度和能量，不是整个 IR 的缩放。

这不是物理声学仿真（没有镜像源法、没有频率相关吸收），只是统计形状上像房间 IR 的测试信号。

![房间 IR 三部分叠加与 bulkDelay 分离](assets/synth-room-ir.png)

图：房间 IR 的三部分叠加（dB 刻度）。直达声在 h[0]，早期反射在 2~30ms，晚期混响从 10ms 起按 RT60 包络指数衰减；bulkDelay 不在 h 里，卷积时才加整体偏移。

## 6. 卷积与电平工具

### 6.1 convolve

时域直接卷积，输出 calloc 成与输入等长：

$$
y(n) = \sum_{k} h(k) x(n - k - D)
$$

（D 为 bulkDelay，求和范围受输出长度截断。）实现上外层遍历 h、内层遍历 x，跳过 h 中的零抽头（IR 前 10ms 除直达和反射外基本是零，能省一点）。复杂度 O(xCount × hCount)，10 秒 16kHz 语料约 16 万样本 × 4000 抽头，离线测试可接受，没必要上 FFT 卷积。

三个行为约定：

- **输出截断到与输入等长**：`n + offset >= xCount` 的尾部回声直接丢弃。大延时下丢的样本多一点，对整段稳态指标影响可忽略。
- **bulkDelay 必须非负**：代码把它强转 `size_t` 参与偏移，负值会回绕，行为未定义，调用方要保证。
- 分配失败返回 NULL。

### 6.2 电平工具

- `rms`：整段均方根，空数组返回 0。
- `scaleToRms`：把信号 RMS 定标到目标值；当前 RMS < 1e-12 时直接跳过（防除零）。用于按 SNR 定标噪声。
- `scaleToPeak`：把峰值定标到目标值，同样有 1e-12 保护。用于远端信号压到 8000 防削波。
- `makeWhiteNoise`：单位方差高斯白噪声 N(0,1)，定标交给 `scaleToRms`。

### 6.3 随机源的两个实现细节

- **线性同余（LCG）**：`state = state × 1664525 + 1013904223`（Numerical Recipes 经典常数），uint32 自然溢出即模 2^32。质量一般但完全可复现，测试够用，不适合当通用随机源。
- **取高位**：`rngUniform` 用 `state >> 8` 取高 24 位再除 2^24。LCG 的低位周期性强（最低位周期只有 2），直接用低位质量差，取高位是标准做法。
- **Box-Muller 高斯**：一对均匀随机数 u1、u2 变换出一个正态样本 `sqrt(-2·ln u1)·cos(2π·u2)`；u1 钳到 1e-12 防 log(0)。sin 分支的另一个正态样本被丢弃——每次只取一个，实现简单，代价是多消耗一倍均匀随机数，对测试无所谓。

## 7. 调用示例

合成一对"远端单讲、真实延时 100ms"的语料（`delay_sweep` 中 `buildPair` 的简化版）：

```c
#include "synth.h"

size_t count = 0;
double *far = genSpeechLike(16000, 10.0, 5000u, 120.0, &count);
scaleToPeak(far, count, 8000.0);

int delaySamp = 100 * 16000 / 1000;
RoomIR ir = genRoomIR(16000, 5007u, 0.08, delaySamp, 0.5);
double *echo = convolve(far, count, ir.h, ir.hCount, ir.bulkDelay);

double *noise = makeWhiteNoise(count, 5013u);
double echoRms = rms(echo, count);
if (echoRms > 1e-9) {
    scaleToRms(noise, count, echoRms / pow(10.0, 30.0 / 20.0));
}

/* mic = echo + noise，随后转 int16 交给 AECM（toInt16 在 wavio 模块） */

free(far);
free(echo);
free(noise);
roomIRFree(&ir);
```

种子错开（5000 / 5007 / 5013）是为了让语音、IR、噪声三条随机流互不相关；同一条 LCG 序列复用会让"随机"数据之间出现相关性。

![合成流水线与真值数据流](assets/synth-pipeline.png)

图：合成流水线与真值数据流（以远端单讲为例，双讲再加近端 v 支路）。红、绿虚线是真值分量：只进 metrics 做分解，不进 AECM。

## 8. 逐行讲解（synth.c，L1–L180）

L 数字对应 `synth.c` 行号，连续几行完成同一件事的合并讲，空行不单独列。

### 8.1 包含（L1–L4）

**本节干什么**：引三个头文件——自己的接口、数学函数、内存分配；没有函数体。

- **L1** `#include "synth.h"`：自己的接口声明。
- **L3** `#include <math.h>`：`exp` / `cos` / `sin` / `sqrt` / `log` / `fabs`。
- **L4** `#include <stdlib.h>`：`malloc` / `calloc` / `free`。

### 8.2 随机源（L6–L28）

**本节干什么**：一条可复现的随机流，五个函数层层加工：种子 → 原始整数 → 均匀 → 区间 → 正态。

**rngInit——设随机种子**：把种子写进 LCG 状态，决定整条随机流的起点；同种子复现同序列。

```c
void rngInit(Rng *rng, uint32_t seed) {
    rng->state = seed ? seed : 1u;
}
```

- **L6–L8**：初始化状态。种子为 0 时换成 1——防御式写法，LCG 其实不怕 0，但避免"全零状态"的直觉疑虑。

**rngNext——推进一步**：LCG 迭代一次，产出下一个原始 uint32 随机整数，是一切随机数的来源。

```c
uint32_t rngNext(Rng *rng) {
    rng->state = rng->state * 1664525u + 1013904223u;
    return rng->state;
}
```

- **L10–L13**：LCG 迭代，uint32 乘法加法自然溢出等价于模 2^32，无未定义行为（无符号溢出是良定义的）。

**rngUniform——均匀随机数**：取原始整数高 24 位归一到 [0,1)，是区间映射和正态变换的基础。

```c
double rngUniform(Rng *rng) {
    return (double)(rngNext(rng) >> 8) / 16777216.0;
}
```

- **L15–L17**：右移 8 位取高 24 位，除以 2^24 = 16777216，得到 [0, 1) 均匀分布。取高位避开 LCG 低位的短周期。

**rngRange——区间随机数**：把均匀随机数线性映射到 [lo,hi)，"在某范围内随机取一个"全靠它。

```c
double rngRange(Rng *rng, double lo, double hi) {
    return lo + (hi - lo) * rngUniform(rng);
}
```

- **L19–L21**：线性映射到 [lo, hi)。

**rngGauss——正态（高斯）随机数**：Box-Muller 把两个均匀随机数变成一个标准正态 N(0,1) 样本；噪声和混响尾用它。

```c
double rngGauss(Rng *rng) {
    double u1 = rngUniform(rng);
    const double u2 = rngUniform(rng);
    if (u1 < 1e-12) u1 = 1e-12;
    return sqrt(-2.0 * log(u1)) * cos(2.0 * AECMTEST_PI * u2);
}
```

- **L23–L28**：Box-Muller 变换。L26 把 u1 钳到 1e-12，防止 u1 恰好为 0 时 log 发散；只用 cos 分支，sin 分支的正态样本丢弃。返回标准正态 N(0,1)。

### 8.3 谐振器（L30–L44）

**本节干什么**：一个二阶 IIR 谐振器（共振峰滤波器），两个函数分工：定系数、逐样本滤波。

**resonatorSet——定系数（调谐）**：由中心频率、带宽、采样率算出 a1/a2/b0 并清零历史状态，相当于把二阶谐振滤波器调到指定共振峰。

```c
void resonatorSet(Resonator *r, double fc, double bandwidth, int sampleRate) {
    const double rad = exp(-AECMTEST_PI * bandwidth / sampleRate);
    r->a1 = 2.0 * rad * cos(2.0 * AECMTEST_PI * fc / sampleRate);
    r->a2 = -rad * rad;
    r->b0 = 1.0 - rad;
    r->y1 = 0.0;
    r->y2 = 0.0;
}
```

- **L31**：极点半径 r = exp(-π·B/fs)，带宽越宽半径越小、衰减越快（推导见第 4 节）。
- **L32**：a1 = 2r·cos(2π·fc/fs)，极点角度决定谐振频率。
- **L33**：a2 = -r²，注意负号——差分方程里是 `+ a2·y2`，负号藏在系数里。
- **L34**：b0 = 1 - r，简化增益归一。
- **L35–L36**：清零两个历史状态，每个音节换共振峰时从零状态重新开始。

**resonatorProcess——逐样本滤波**：喂一个样本、按差分方程算一个输出并滚动历史状态，是滤波的执行体。

```c
double resonatorProcess(Resonator *r, double x) {
    const double y = r->b0 * x + r->a1 * r->y1 + r->a2 * r->y2;
    r->y2 = r->y1;
    r->y1 = y;
    return y;
}
```

- **L40**：差分方程 y(n) = b0·x(n) + a1·y(n-1) + a2·y(n-2)。
- **L41–L42**：历史状态滚动更新，先移 y2 再存 y1，顺序不能反。

### 8.4 genSpeechLike（L46–L95）

**作用**：生成指定秒数、指定采样率的类语音 double 数组——浊音脉冲串/清音噪声过三个共振峰的音节串，带包络和停顿；远端与近端语音都出自它。

**L46–L55 初始化**：

```c
double *genSpeechLike(int sampleRate, double seconds, uint32_t seed,
                      double f0Base, size_t *outCount) {
    Rng rng;
    rngInit(&rng, seed);
    const size_t count = (size_t)(sampleRate * seconds);
    double *out = (double *)calloc(count, sizeof(double));
    if (out == NULL) {
        *outCount = 0;
        return NULL;
    }
```

- **L50**：总样本数 = 采样率 × 秒数。
- **L51**：calloc 清零——输出是"静音底"，音节往上加。
- **L52–L55**：分配失败时把长度写 0 并返回 NULL，调用方据 `*outCount` 可判断。

**L57–L63 音节循环骨架**：

```c
double t = 0.08;
while (t < seconds - 0.5) {
    const double duration = rngRange(&rng, 0.12, 0.34);
    const int voiced = rngUniform(&rng) < 0.7;
    const int n = (int)(duration * sampleRate);
    const int start = (int)(t * sampleRate);
    if (start + n >= (int)count) break;
```

- **L57**：时间游标从 80ms 起，开头留静音。
- **L58**：音节起点距结尾至少 0.5 秒，给最长 0.34 秒的音节留出收尾余量，不生成贴边的音节。
- **L59**：音节时长 0.12~0.34 秒随机。
- **L60**：70% 概率浊音。
- **L61–L62**：时长和起点换算成样本索引。
- **L63**：越界保护，放不下整个音节就收工。

**L65–L69 每音节参数**：

```c
const double f0 = f0Base * rngRange(&rng, 0.85, 1.2);
Resonator f1, f2, f3;
resonatorSet(&f1, rngRange(&rng, 300.0, 800.0), 80.0, sampleRate);
resonatorSet(&f2, rngRange(&rng, 900.0, 2300.0), 110.0, sampleRate);
resonatorSet(&f3, rngRange(&rng, 2500.0, 3200.0), 160.0, sampleRate);
```

- **L65**：基频在 f0Base 的 85%~120% 内随机，音节间音高有变化。
- **L66–L69**：三个共振峰每音节随机取中心频率（频段见 3.1 表），带宽固定 80/110/160Hz。谐振器在栈上，每音节重建、状态清零。

**L71–L90 逐样本合成**：

```c
double phase = 0.0;
for (int i = 0; i < n; ++i) {
    double source;
    if (voiced) {
        phase += f0 * (1.0 + 0.02 * sin(2.0 * AECMTEST_PI * 5.0 * i /
                                        sampleRate)) /
                 sampleRate;
        if (phase >= 1.0) phase -= 1.0;
        source = (phase < 0.4) ? sin(AECMTEST_PI * phase / 0.4) : 0.0;
        source -= 0.3;
    } else {
        source = rngGauss(&rng) * 0.5;
    }
```

- **L71**：相位累加器，每周期 [0,1)。
- **L76–L78**：相位步进 = 瞬时频率/fs；瞬时频率带 5Hz、±2% 的正弦颤音，i 是音节内样本序号。
- **L79**：相位回绕，形成周期为 1/f0 的脉冲串。
- **L80**：占空比 40% 的半正弦脉冲——相位前 40% 输出半个正弦拱，其余为 0。
- **L81**：整体减 0.3，波形变成"负基线 + 正脉冲"的不对称形状，更接近声门激励；附带少量直流，影响可忽略。
- **L83**：清音分支：高斯噪声 × 0.5。

```c
    const double y = resonatorProcess(&f1, source) +
                     0.6 * resonatorProcess(&f2, source) +
                     0.3 * resonatorProcess(&f3, source);
    const double envelope = sin(AECMTEST_PI * (double)i / n);
    out[(size_t)(start + i)] += y * envelope;
}
```

- **L85–L87**：同一个激励喂三个并联谐振器，按 1 / 0.6 / 0.3 加权求和——高频共振峰能量递减，符合语音频谱趋势。
- **L88**：半正弦音节包络，i=0 和 i=n-1 附近趋零，两端平滑淡入淡出。
- **L89**：叠加到输出的对应位置（`+=`，虽然音节不重叠，写法上保持可叠加）。

**L91–L94 推进与返回**：

```c
    t += duration + rngRange(&rng, 0.04, 0.22);
}
*outCount = count;
return out;
```

- **L91**：时间游标推进"音节时长 + 随机停顿"，停顿 40~220ms。
- **L93–L94**：写回长度，交出数组所有权。

### 8.5 genRoomIR（L97–L126）

**作用**：生成 250ms 的房间脉冲响应（直达 + 早期反射 + 晚期混响），纯延时单独存 bulkDelay 字段；供 convolve 当"房间"用。

```c
RoomIR genRoomIR(int sampleRate, uint32_t seed, double rt60,
                 int bulkDelaySamples, double directGain) {
    Rng rng;
    rngInit(&rng, seed);
    const int length = (int)(0.25 * sampleRate);  // 250ms

    RoomIR ir;
    ir.bulkDelay = bulkDelaySamples;
    ir.hCount = (size_t)length;
    ir.h = (double *)calloc(ir.hCount, sizeof(double));
    ir.h[0] = directGain;
```

- **L101**：IR 长度固定 250ms，不随 rt60 变——rt60 大于 250ms 时混响尾被这个窗口截断。
- **L104**：纯延时单独存字段，不揉进 h（见第 5 节）。
- **L106**：calloc 清零，后面三部分都往上加。
- **L107**：直达声放在 h[0]，幅度 directGain。

```c
for (int i = 0; i < 6; ++i) {
    const int pos = (int)(rngRange(&rng, 0.002, 0.03) * sampleRate);
    if (pos < length) {
        ir.h[(size_t)pos] += directGain * rngRange(&rng, 0.2, 0.6) *
                             (rngUniform(&rng) < 0.5 ? -1.0 : 1.0);
    }
}
```

- **L109–L115**：6 个早期反射。位置 2~30ms 随机；幅度 = 直达 × U(0.2, 0.6)，符号随机正负（模拟反射相位翻转）；`+=` 意味着两个反射撞在同一位置时幅度叠加。L111 的越界判断在 250ms 窗口下必然成立，属防御式写法。

```c
const double decay = exp(-6.9078 / (rt60 * sampleRate));
const double amplitude = directGain * 0.15;
double gain = 1.0;
for (int i = (int)(0.01 * sampleRate); i < length; ++i) {
    ir.h[(size_t)i] += amplitude * gain * rngGauss(&rng);
    gain *= decay;
}
return ir;
```

- **L118**：每样本衰减因子，6.9078 ≈ ln 1000，保证 rt60 秒后包络恰好 -60dB（推导见第 5 节）。
- **L119**：晚期混响初始幅度 = 直达的 15%。
- **L120–L124**：从 10ms 起，每个样本加"包络 × 高斯噪声"，包络逐样本乘 decay 指数衰减。高斯噪声让混响尾呈扩散场统计特性。
- **L125**：按值返回结构体（浅拷贝），内部数组所有权随结构体移交，用 `roomIRFree` 释放。

### 8.6 roomIRFree（L128–L132）

**作用**：genRoomIR 的配套清理函数——释放 h 数组、指针置 NULL、长度清零；重复调用无害，防悬垂指针。

```c
void roomIRFree(RoomIR *ir) {
    free(ir->h);
    ir->h = NULL;
    ir->hCount = 0;
}
```

释放内部数组并把指针置 NULL、长度清零——重复调用 free(NULL) 无害，防悬垂指针误用。

### 8.7 convolve（L134–L146）

**作用**：卷积出回声——把 x 经过 h 并加 bulkDelay 整体偏移，输出与输入等长、尾部截断；"让语音过房间"的就是它。

```c
double *convolve(const double *x, size_t xCount, const double *h, size_t hCount,
                 int bulkDelay) {
    double *y = (double *)calloc(xCount, sizeof(double));
    if (y == NULL) return NULL;
    for (size_t k = 0; k < hCount; ++k) {
        if (h[k] == 0.0) continue;
        const size_t offset = k + (size_t)bulkDelay;
        for (size_t n = 0; n + offset < xCount && n < xCount; ++n) {
            y[n + offset] += h[k] * x[n];
        }
    }
    return y;
}
```

- **L136**：输出与输入等长、清零。
- **L139**：跳过零抽头。IR 前 10ms 除直达和反射外全是零，这一跳能省掉一部分乘法。
- **L140**：该抽头的总偏移 = 抽头序号 + 纯延时。`(size_t)bulkDelay` 假定非负，负值回绕、行为未定义——接口约定，代码不设防。
- **L141**：`n + offset < xCount` 保证不越输出界（超出部分即被截断的回声尾）；`n < xCount` 在前者成立且 offset ≥ 0 时必然成立，冗余的防御条件。
- **L142**：乘累加。外层 h、内层 x 的写法对 h 稀疏时友好，且内层对 x、y 都是顺序访问，缓存友好。

### 8.8 电平工具（L148–L180）

**本节干什么**：电平尺子和噪声源——量能量、按 RMS 定标、按峰值定标、产白噪声，四个函数。

**rms——量能量**：整段均方根，反映整体能量电平，是两个定标函数的基准尺子。

```c
double rms(const double *x, size_t count) {
    if (count == 0) return 0.0;
    double sum = 0.0;
    for (size_t i = 0; i < count; ++i) sum += x[i] * x[i];
    return sqrt(sum / (double)count);
}
```

- **L148–L153**：均方根定义式，空数组保护。

**scaleToRms——按 RMS 定标**：整体乘增益把信号缩放到目标 RMS；按 SNR 定标噪声用它。

```c
void scaleToRms(double *x, size_t count, double target) {
    const double current = rms(x, count);
    if (current < 1e-12) return;
    const double gain = target / current;
    for (size_t i = 0; i < count; ++i) x[i] *= gain;
}
```

- **L155–L160**：先量当前 RMS，再整体乘 `target/current`。近零信号直接跳过，防除零放大出天文数字。

**scaleToPeak——按峰值定标**：整体乘增益把信号缩放到目标峰值；远端压到 8000 防削波用它。

```c
void scaleToPeak(double *x, size_t count, double peak) {
    double maxAbs = 0.0;
    for (size_t i = 0; i < count; ++i) {
        const double a = fabs(x[i]);
        if (a > maxAbs) maxAbs = a;
    }
    if (maxAbs < 1e-12) return;
    const double gain = peak / maxAbs;
    for (size_t i = 0; i < count; ++i) x[i] *= gain;
}
```

- **L162–L171**：与 scaleToRms 同构，只是基准换成绝对值峰值。注意定标后峰值恰为 peak，无余量——所以调用方给的 peak（如 8000）本身就要留好削波余量。

**makeWhiteNoise——产白噪声**：逐样本生成单位方差高斯白噪声，幅度定标留给调用方用 scaleToRms 做。

```c
double *makeWhiteNoise(size_t count, uint32_t seed) {
    Rng rng;
    rngInit(&rng, seed);
    double *out = (double *)malloc(count * sizeof(double));
    if (out == NULL) return NULL;
    for (size_t i = 0; i < count; ++i) out[i] = rngGauss(&rng);
    return out;
}
```

- **L173–L180**：单位方差高斯白噪声。这里用 malloc 而非 calloc，因为每个元素都会被写入，清零是浪费。幅度定标交给调用方用 `scaleToRms` 做。

## 9. 逐行讲解（synth.h，L1–L62）

头文件以声明和注释为主，按块讲：

- **L1–L6**：模块定位注释——合成语料的动机是拿真值分量做分解度量，真实录音只能听评。
- **L7–L8 / L62**：包含卫士 `AECMTEST_SYNTH_H`，防重复包含。
- **L10–L11**：`<stddef.h>` 提供 `size_t`，`<stdint.h>` 提供 `uint32_t` / `int16_t`。
- **L13**：`AECMTEST_PI` 宏，π 的 double 精度字面量。自带宏而不用 `M_PI`——`M_PI` 不是标准 C，MSVC 默认不定义，自带最省事。
- **L15–L18**：`Rng` 结构体，只有一个 uint32 状态——LCG 的全部状态就是这个数，所以传种子即可完全复现。
- **L20–L24**：五个随机函数声明。`rngUniform` 注释标明值域 [0, 1)。
- **L26–L30**：`Resonator` 结构体：三个系数 a1/a2/b0 + 两个历史状态 y1/y2。系数与状态放一起，一个结构体就是一个完整的滤波器实例。
- **L32–L33**：设置系数（含清零状态）与逐样本处理。
- **L35–L40**：`genSpeechLike` 声明。注释交代模型（浊音脉冲串/清音噪声 + 三共振峰 + 停顿）、f0Base 的男女声参考范围、malloc/free 所有权约定。
- **L42–L47**：`RoomIR` 结构体：h 数组 + 长度 + bulkDelay。注释明确 h 用 `roomIRFree` 释放、bulkDelay 是"播放到采集的整体延时"。
- **L49–L51**：生成与释放函数声明。
- **L53–L55**：`convolve` 声明，注释写明"输出截断到与输入等长"。
- **L57–L60**：四个电平/噪声工具声明。

## 10. 局限与注意点

- **不是真语音**。没有音素级频谱细节、没有协同发音，共振峰只在三个固定频段内随机。适合机制验证（收敛、延时捕获、抑制量级），不能替代真实录音做最终验收。
- **基频周期性是双刃剑**。像语音，但会让互相关出现基频整数倍的次峰——延时/滞后标定要用白噪声（README 记录过锁到 -826 样本错误滞后的教训）。
- **IR 是统计模型不是声学仿真**。rt60 只控制晚期混响包络；IR 窗口固定 250ms，rt60 再大尾巴也被截断；早期反射不随 rt60 衰减。
- **convolve 的两个约定**：bulkDelay 必须非负（负值回绕未定义）；输出尾部截断，长延时下少量回声样本被丢弃。
- **分配失败返回 NULL**：`genSpeechLike` / `convolve` / `makeWhiteNoise` 都会返回 NULL，但 `delay_sweep` 的 `buildPair` 没有判空——测试工具假定内存充足，真 OOM 会直接崩溃。自己复用时建议补判空。
- **LCG 只用于可复现测试**，不是高质量随机源；`rngGauss` 丢弃 Box-Muller 的另一半输出，效率换简单。
- **模块边界**：int16 转换（`toInt16` / `toDouble`）在 `wavio`，不在本模块；合成输出全是 double 数组。

## 11. 与其他模块的关系

| 使用方 | 用到的 synth 能力 |
|---|---|
| `delay_sweep.c` | 全套：genSpeechLike、genRoomIR、convolve、makeWhiteNoise、scaleToPeak、scaleToRms、rms |
| `aecm_test.c` | 全套；6 个场景的语料（含双讲场景的近端真值分量）均由本模块合成，见 README 语料说明 |
| `metrics.c` | 不直接调用 synth，但最小二乘分解的 echo/near 真值分量正是 synth 分开生成再相加的产物 |
| `wavio.{h,c}` | 互补模块：synth 管生成（double），wavio 管 int16 转换与 WAV 读写 |