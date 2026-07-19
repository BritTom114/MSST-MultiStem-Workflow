# MSST 自动化工作流维护文档

## 1. 文档范围

本文说明以下两个文件如何配合完成 MSST 多模型自动化：

- `auto_enhance.py`：工作流编排、缓存、日志、最终输出管理。
- `inference_enhance.py`：统一执行 MSST 推理，并为 Apollo checkpoint 提供严格加载适配。

原始 `auto.py` 是 V1 版本。当前维护和运行应以 `auto_enhance.py` 为主；增强版保留了 V1 的总体架构，但启用了 Apollo，并新增了 Guitars、Piano、HH、Cymbals、Lead GT、Rhythm GT 六路 Apollo 后处理。

项目目录：

```text
/Users/a666/Developer/Projects/ZFTurbo/Music-Source-Separation-Training
```

## 2. 一句话说明

这套实现把复杂的音频处理过程拆成一张有序依赖图：每个步骤声明“使用哪个模型、输入来自哪里、保留哪些输出”，通用执行器按顺序运行模型、保存缓存，最后再从缓存中挑选并规范命名为 16 条最终音轨。

## 3. 用了什么方法

### 3.1 配置驱动，而不是重复写推理代码

自动化没有为每个模型复制一套加载、推理和保存逻辑，而是使用四层结构：

1. `MODEL_LIBRARY`：登记模型类型、YAML、checkpoint 和运行参数。
2. `WORKFLOW`：声明步骤顺序、上游来源和需要保留的 stem。
3. `run_model()`：所有步骤共用的执行器。
4. `FINAL_OUTPUTS_*`：声明哪些缓存结果属于用户最终需要的音轨。

这样做的含义是：

- 换 checkpoint 时主要改模型注册表。
- 改音频流向时主要改 `WORKFLOW`。
- 改最终名称时主要改 `FINAL_OUTPUTS_*`。
- 不需要为每个新模型重新实现音频读取、分块、重叠混合和设备选择。

### 3.2 复用 MSST 原生推理能力

`auto_enhance.py` 不直接实现神经网络推理，而是统一调用：

```python
from inference_enhance import proc_folder
```

传入的字典与 MSST 命令行参数一致，包括：

- `model_type`
- `config_path`
- `start_check_point`
- `input_folder`
- `store_dir`
- `filename_template`
- `use_tta`
- `bigshifts`
- `extract_instrumental`

MSST 继续负责模型构建、音频读取和重采样、分块推理、overlap 混合、设备选择以及 WAV 写出。

### 3.3 Apollo 只做加载适配，不重写网络

Apollo 与 MSST 中的 Apollo 网络结构能够对应，差异主要在 checkpoint 容器和配置格式。因此 `inference_enhance.py` 增加了 `load_apollo_checkpoint()`，处理以下工作：

1. 使用 `weights_only=True` 读取 checkpoint。
2. 识别根字典、`state_dict`、`state` 或 `model_state_dict` 容器。
3. 从 `BN.0.1.weight` 检查 `feature_dim`。
4. 从 `net.N` 参数键检查网络层数。
5. 执行 `load_state_dict(..., strict=True)`，不允许缺失或多余 tensor。

三个 Apollo 模型的当前结构是：

| 模型 | feature_dim | layer | 用途 |
|---|---:|---:|---|
| Lew VocalV2 | 192 | 6 | HH |
| Lew Universal | 384 | 6 | Guitars、Piano、Cymbals |
| baicai1145 | 384 | 8 | Lead GT、Rhythm GT |

Apollo YAML 的目标 stem 是 `restored`。工作流会把 `restored.wav` 重命名为对应的缓存名，例如 `guitars_final.wav`。

## 4. 具体做了什么

### 4.1 模型注册表

`ModelSpec` 表示一个可运行模型：

| 字段 | 含义 |
|---|---|
| `key` | 工作流内部使用的唯一模型名 |
| `model_type` | 传给 MSST 的模型类型 |
| `config` | YAML 相对路径 |
| `checkpoint` | checkpoint 相对路径 |
| `enabled` | 是否允许工作流使用 |
| `use_tta` | 是否启用测试时增强 |
| `bigshifts` | 循环位移平均次数 |
| `extract_instrumental` | 是否计算 `mix - target` |
| `aliases` | 人类可读的 stem 说明；当前执行映射以 `Step.outputs` 为准 |
| `note` | 模型用途或维护备注 |

Lead/Rhythm Guitar 和 Karaoke gabox 使用 `extract_instrumental=True`：

- Lead/Rhythm 模型原生目标是 `Lead`。
- `instrumental = 输入混音 - Lead`，在当前图中作为 Rhythm/Back Guitar 输入。
- gabox 保留 `karaoke` 作为最终 Lead Vocal。

### 4.2 通用执行器

`run_model()` 对每个步骤执行相同流程：

1. 根据 model key 查找 `ModelSpec`。
2. 在 `--resume` 模式下检查步骤缓存。
3. 检查模型是否启用以及 YAML/checkpoint 是否存在。
4. 将上游音频软链接或复制到步骤的 `_input` 目录。
5. 调用 `inference_enhance.proc_folder()`。
6. 按 `Step.outputs` 查找 MSST 原生 stem。
7. 重命名为工作流缓存名。
8. 删除该步骤未声明保留的其他音频 stem。
9. 写入 `manifest.json` 并记录耗时。

例如：

```python
Step(
    "guitars_unisr",
    "apollo_lew_universal",
    "sw_logic:guitars",
    {"guitars_final": "restored"},
)
```

含义是：

- 步骤名：`guitars_unisr`
- 使用模型：`apollo_lew_universal`
- 输入：`sw_logic` 步骤产生的 `guitars`
- Apollo 原生输出：`restored.wav`
- 缓存中的规范名称：`guitars_final.wav`

### 4.3 有序依赖图

`WORKFLOW` 是一个有顺序的 `Step` 列表。`input_from` 有两种形式：

- `source`：直接使用原始混音。
- `step_name:stem_name`：使用前面某个步骤的缓存输出。

步骤必须位于其上游步骤之后，否则 `resolve_input()` 找不到缓存文件。

## 5. 当前完整 Workflow

```mermaid
flowchart LR
    MIX["Original Mix"]
    SW["SW Logic 6 Stem"]
    STR["Gilliaaan Strings"]
    FV6["voc_fv6"]
    FV10["inst_fv10"]
    D5["MDX23C Drum 5 Stem"]
    LR["Lead/Rhythm Guitar"]
    KG["Karaoke giantlab"]
    KB["Karaoke gabox"]
    LU["Apollo Lew Universal"]
    LV["Apollo Lew VocalV2"]
    BC["Apollo baicai1145"]

    MIX --> SW
    MIX --> STR
    MIX --> FV6
    MIX --> FV10

    SW -->|Drums| D5
    SW -->|Piano| LU
    SW -->|Guitars| LU
    SW -->|Guitars| LR

    D5 -->|HH| LV
    D5 -->|Cymbals| LU
    LR -->|Lead| BC
    LR -->|instrumental| BC

    FV6 -->|Vocal Bus| KG
    FV6 -->|Vocal Bus| KB
```

必须保持的语义：

- `voc_fv6` 使用原始混音，不使用 SW Logic Vocal。
- `inst_fv10` 使用原始混音。
- Gilliaaan Strings 使用原始混音。
- SW Logic Vocal 不进入最终工作流。
- Others 直接使用 SW Logic Others，不经过 Strings 或 Apollo。
- SW Logic Guitars 同时分叉：一路进入 Lew Universal 形成总 Guitars；另一路进入 Lead/Rhythm 拆分。
- Lead GT 与 Rhythm GT 分别进入 baicai1145。

## 6. 16条最终输出

### 6.1 Apollo 开启

当前默认 `--Post_Restortion on`，执行 14 个模型步骤，输出 16 类：

| 最终文件 | 来源和经过模型 |
|---|---|
| `kick_final.wav` | Mix → SW Logic Drums → MDX23C Kick |
| `snare_final.wav` | Mix → SW Logic Drums → MDX23C Snare |
| `toms_final.wav` | Mix → SW Logic Drums → MDX23C Toms |
| `hh_final.wav` | Mix → SW Logic Drums → MDX23C HH → Lew VocalV2 |
| `cymbals_final.wav` | Mix → SW Logic Drums → MDX23C Cymbals → Lew Universal |
| `piano_final.wav` | Mix → SW Logic Piano → Lew Universal |
| `guitars_final.wav` | Mix → SW Logic Guitars → Lew Universal |
| `lead_gt_final.wav` | Mix → SW Logic Guitars → Lead/Rhythm Lead → baicai1145 |
| `rhythm_gt_final.wav` | Mix → SW Logic Guitars → Lead/Rhythm instrumental → baicai1145 |
| `others_final.wav` | Mix → SW Logic Others |
| `bass_final.wav` | Mix → SW Logic Bass |
| `strings_final.wav` | 原始 Mix → Gilliaaan Strings |
| `instrument_final.wav` | 原始 Mix → inst_fv10 other |
| `vocal_bus_final.wav` | 原始 Mix → voc_fv6 Vocals |
| `back_vocal_final.wav` | Vocal Bus → Karaoke giantlab backing_vocal |
| `lead_vocal_final.wav` | Vocal Bus → Karaoke gabox karaoke |

### 6.2 Apollo 关闭

`--Post_Restortion off` 会过滤所有 model key 以 `apollo_` 开头的步骤，执行 8 个步骤，但仍输出相同的 16 类：

- HH、Cymbals、Piano、Guitars 直接使用 Apollo 前的原始 stem。
- Lead GT、Rhythm GT 使用 Lead/Rhythm 模型的原始结果。
- 其他十类与 Apollo 开启模式相同。

这保证上下游工具不需要因为 Apollo 开关而改变预期文件列表。

## 7. 缓存是什么意思

缓存目录：

```text
Cache/<song>/<step>/
Cache/<song>/manifest.json
```

每个步骤只保存后续流程需要的 stem。缓存的作用是：

- 长流程中断后可以继续。
- 已完成的昂贵模型不必重复运行。
- 每个中间结果都有明确的步骤归属。

`--resume` 只有在以下条件全部成立时才应使用：

- 输入歌曲完全相同。
- `auto_enhance.py` 的图没有改变。
- 模型 YAML 和 checkpoint 没有改变。
- 缓存来自增强版的同一套步骤命名。

当前 `complete()` 主要根据输出文件是否存在判断缓存命中，不会重新计算输入音频、YAML 或 checkpoint 哈希。因此改图、换模型或复用 V1 测试缓存后，不要使用 `--resume`；应使用新歌曲名、移走对应歌曲缓存，或从无缓存状态运行。

## 8. 日志是什么意思

每次运行同时输出终端日志和日期日志文件：

```text
Log/YYYY-MM-DD/<song>_HHMMSS.log
```

日志包含：

- 原始歌曲路径
- Apollo 开关状态
- 总阶段数
- 当前阶段序号
- step key
- model key 和 model type
- 输入来源
- 模型耗时
- 缓存命中
- 最终缓存文件名

发生错误时，先查看日志中最后一个 `start` 但没有 `complete` 的步骤。

## 9. 最终导出是什么意思

`FINAL_OUTPUTS_WITH_APOLLO` 和 `FINAL_OUTPUTS_WITHOUT_APOLLO` 是用户交付清单，不是执行图。

映射格式：

```python
"step_name:cache_stem": "final_filename_without_extension"
```

例如：

```python
"guitars_unisr:guitars_final": "guitars_final"
```

最终写入：

```text
Final_Output/<song>/guitars_final.wav
```

中间缓存名可以改变，但若最终映射不更新，导出就会失败。新增或删除最终类别时，Apollo 开启和关闭两张表应同步修改，并检查数量与名称唯一性。

## 10. 命令用法

进入项目并激活环境：

```bash
cd /Users/a666/Developer/Projects/ZFTurbo/Music-Source-Separation-Training
conda activate MSSt-ZF
```

查看模型登记：

```bash
python auto_enhance.py --list-models
```

只检查计划，不运行推理：

```bash
python auto_enhance.py --dry-run --Post_Restortion on /absolute/path/song.wav
```

正常运行，启用 Apollo：

```bash
python auto_enhance.py --Post_Restortion on /absolute/path/song.wav
```

关闭 Apollo：

```bash
python auto_enhance.py --Post_Restortion off /absolute/path/song.wav
```

确认缓存与当前代码完全匹配后继续：

```bash
python auto_enhance.py --resume --Post_Restortion on /absolute/path/song.wav
```

## 11. 如何更换模型

1. 将 YAML 和 checkpoint 放入稳定的 `ModelFile/<folder>/`。
2. 检查 YAML 中的 `training.instruments` 和 `target_instrument`。
3. 在 `MODEL_LIBRARY` 新增或修改 `ModelSpec`。
4. 确认 `model_type` 能被 `utils/settings.py` 识别。
5. 在 `WORKFLOW` 的 `outputs` 中使用模型真实输出 stem 名，大小写必须正确。
6. 使用 `--list-models` 和 `--dry-run` 检查路径与图。
7. 换模型后不要直接复用旧步骤缓存。
8. 用短音频确认真实输出文件存在，再运行完整歌曲。

Apollo 还需要额外检查：

- checkpoint 容器可被适配器识别。
- YAML `feature_dim` 和 `layer` 与 checkpoint 一致。
- 严格加载成功。
- 原生输出 stem 是 `restored`。

## 12. 如何新增一条链路

以新增 Guitars Apollo 为例：

1. 确认上游已有 `sw_logic:guitars`。
2. 确认 Lew Universal 已在 `MODEL_LIBRARY` 登记。
3. 在上游之后加入一个唯一的 `Step`：

```python
Step("guitars_unisr", "apollo_lew_universal", "sw_logic:guitars",
     {"guitars_final": "restored"})
```

4. Apollo 开启映射加入：

```python
"guitars_unisr:guitars_final": "guitars_final"
```

5. Apollo 关闭映射加入 raw fallback：

```python
"sw_logic:guitars": "guitars_final"
```

6. 验证现有 Lead/Rhythm 步骤仍读取 `sw_logic:guitars`，确保新增的是并行分支而不是改写原链路。

## 13. 维护时不要破坏的规则

- 不要把 `voc_fv6` 输入改成 SW Logic Vocal。
- 不要把 `inst_fv10` 输入改成某个中间 stem。
- 不要重新加入 SW Logic Vocal 最终输出。
- 不要让 Others 经过 Strings。
- 不要取消 Lead/Rhythm 模型的 `extract_instrumental=True`。
- 不要把 Apollo 原生 stem 写成旧占位名 `result`；当前是 `restored`。
- 不要只修改 Apollo 开启的最终输出表而忘记关闭模式。
- 不要在未验证缓存身份时使用 `--resume`。
- 不要把 dry-run 或短片段测试描述为完整歌曲生产验证。

## 14. 常见错误定位

### 模型路径不存在

症状：运行前 `ensure_workflow_ready()` 报 config 或 checkpoint 不存在。

处理：检查 `ModelSpec` 中相对路径、文件名大小写和实际目录。

### 找不到输出 stem

症状：`Expected one output stem ...`。

处理：检查 YAML 的 `training.instruments`、`target_instrument` 和 `Step.outputs` 右侧原生 stem 名。

### Apollo config/checkpoint mismatch

症状：报 `feature_dim` 或 `layer` 不匹配。

处理：检查 checkpoint tensor 结构，不要只根据 YAML 文件名猜参数。

### 程序完成但没有预期音频

处理：查看该步骤日志、stage 目录和 `_input`；确认输入能被 librosa 读取，并实际检查输出文件，不能只看退出码。

### 输出来自旧流程

症状：文件存在，但模型链或时间戳不符合当前运行。

处理：检查 `manifest.json`，停止使用 `--resume`，隔离或移走同名歌曲的旧缓存后重跑。

### 运行非常慢

Apollo 在 CPU 上可能明显慢于歌曲时长。先用短片段做加载和接线验证；完整速度需要在实际设备上测量。

## 15. 修改后的验证清单

每次维护后至少检查：

- [ ] `auto.py` 和 `inference_enhance.py` 是否被意外修改。
- [ ] Python 语法和模块导入是否通过。
- [ ] 所有 model key 都在 `MODEL_LIBRARY` 中。
- [ ] 所有 YAML/checkpoint 路径存在。
- [ ] 每个 `input_from` 都引用更早步骤的真实缓存 stem。
- [ ] 模型原生 stem 与 `Step.outputs` 右侧名称一致。
- [ ] Apollo 使用 `restored`。
- [ ] Apollo on/off 两张最终映射均为 16 项。
- [ ] 两张映射的最终文件名均唯一。
- [ ] `--dry-run --Post_Restortion off` 为 8 个阶段。
- [ ] `--dry-run --Post_Restortion on` 为 14 个阶段。
- [ ] Guitars 和 Lead/Rhythm 是并行分支。
- [ ] 新测试不误用 V1 缓存。
- [ ] 短音频真实推理生成预期 stem。
- [ ] 完整歌曲运行后逐一检查 16 个最终 WAV。

## 16. 当前验证边界

当前已经确认：

- 工作流语法、依赖顺序和 Apollo on/off 结构正确。
- 两种模式均有 16 个唯一最终映射。
- 三个 Apollo checkpoint 均通过严格加载。
- Apollo `restored.wav` 到各规范缓存名的接线通过。

当前尚不能据此宣称：

- 所有模型已在完整真实歌曲上端到端运行成功。
- 当前硬件上的完整歌曲处理速度达到生产要求。
- CUDA 或 MPS 路径已经验证。
- 每一条最终 stem 的听感质量已经人工验收。

生产验收应使用一首新的真实歌曲、不复用 V1 缓存，运行 Apollo on/off 所需模式，并检查 16 个最终文件的数量、名称、采样率、声道、时长、有限数值和听感。

