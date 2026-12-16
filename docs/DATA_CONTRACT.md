# 数据契约（analysis → sandbox → HTML）

面向 Agent 与脚本：字段叫什么、落在哪、谁消费。

---

## 三轴定稿（全项目统一）

| 展示轴 | 内部键 | 分数键 | Three.js | 叙事视觉层 |
|--------|--------|--------|----------|------------|
| X 结构稳定性 | vitality / X | `xScore` | X | X 结构带 `threads` |
| Y 商业转化重力 | commercial / Y | `yScore` | Y（竖） | Y 沉积场 `zDeposit` |
| Z 情感共鸣活性 | resonance / Z | `zScore` | Z（深） | Z 共振流 `particles` |

内部简称：命(X) / 钱(Y) / 名(Z) — **仅内部注释，对用户只说展示轴名。**

---

## analysis.json（算分输出）

由 Agent + `prompts/score_content.system.md` 或 `content_parser` 规则引擎产出。

**v1 用户输入：必须是单个对象（一条帖）。** 不要输出 JSON 数组。仓库内案例包的多点数组仅用于展示 merge。

### 证据不足（v1 阶段 2 · 拆分策略）

| 场景 | `status` | 说明 |
|------|----------|------|
| **帖文也无法评**（无主题/正文过短） | `insufficient_evidence` | 格式 B，**无** `coordinates`（见 prompt 格式 B） |
| **帖文可评 X/Y，Z 缺评论场** | `success` | 格式 A **部分轴**：可评轴正常打分；不足轴 **`score: 0`** + 见下表 |

**单轴字段（`coordinates.X` / `Y` / `Z`）：**

| 字段 | 取值 | 说明 |
|------|------|------|
| `score` | 整数 0–100 | 证据不足时 **必须为 0**（禁止 `null`） |
| `evidence_status` | `ok` \| `insufficient_evidence` | 省略视为 `ok` |
| `detail` | 字符串 | 证据不足时须含 **「证据待补充」** 及原因；可评轴为口语依据句 |
| `visual` / `label` | 同既有 | 不足轴按 **score=0** 映射 visual |

**元信息（可选）：** `analysis_meta.pending_axes` 为待补证据轴列表（如 `["Z"]`）。

**格式 B（整包失败）** 仍由 `sandbox_bridge` 拒绝转沙盘；**部分轴 success** 可正常渲染，沙盘 i 提示含 `axis_evidence_pending`。

规则引擎：`scripts/comment_evidence.py` · 写轴：`axis_model.mark_axis_insufficient_evidence`。

### 度量一致（0–100）

- 每条内容 **独立** 产出 `coordinates.X/Y/Z.score`，整数 **0–100**
- **不存在**把 A 帖与 B 帖 XYZ「相加、平均、合并」成一组用户分数的规范
- 一致性的含义：**同一套展示轴定义 + 同一 prompt rubric** 评不同帖，使 76 与 72 可比较
- 系列/多点沙盘：各锚点 **各保留自己的三分**；空间位置由 `scores_to_position` 映射，叙事层默认只跟 `points[0]`

### 评论样本（非全量）

- 算分输入为**用户粘贴或案例包中的脱敏评论样本**，代表评论场**类型分布**，**不代表**帖子下全部评论的统计结论
- 样本构成会影响 **Z 情感**（表扬/玩梗占比）与 **X 结构**（追问、争议是否入样）；换一批样本，三分可能变化
- Agent 不得在 `insight` 中暗示已分析「全部评论」或「所有粉丝」；若样本明显偏斜，应提醒用户补样或在洞察中点明局限

### 评分来源与校准元数据

新生成的正式结果应包含 `analysis_meta.scoring`：

| 字段 | 示例 | 说明 |
|---|---|---|
| `score_source` | `agent_semantic_v1` | 正式 Agent 评分；规则演示使用 `rule_demo_v1`；已有分数重放使用 `mechanical_replay_v1` |
| `rubric_version` | `aransee-calibration-v1` | 实际采用的量表版本 |
| `model_id` | `gpt-...` | 实际评分模型；未知写 `unknown` |
| `sample_size` | `10` | 本次实际读取的真实评论数量 |
| `sample_mix` | `["praise", "question"]` | 样本包含的评论类型 |
| `repeat_runs` | `5` | 相同输入的独立评分次数 |
| `stability` | `stable` | `not_assessed`、`stable`、`review` 或 `unstable` |

所有新生成的 `status=success` 结果都必须包含该字段；禁止只保存分数而不记录来源。历史文件如果没有按当前量表重评，应标记为旧版结果。

```json
{
  "status": "success",
  "analysis_meta": {
    "title": "...",
    "vibe_tag": "...",
    "pending_axes": ["Z"],
    "scoring": {
      "score_source": "agent_semantic_v1",
      "rubric_version": "aransee-calibration-v1",
      "model_id": "unknown",
      "sample_size": 0,
      "sample_mix": [],
      "repeat_runs": 1,
      "stability": "not_assessed"
    }
  },
  "coordinates": {
    "X": { "score": 0, "visual": "...", "label": "结构稳定性", "detail": "...", "evidence_status": "ok" },
    "Y": { "score": 0, "visual": "...", "label": "商业转化重力", "detail": "...", "evidence_status": "ok" },
    "Z": { "score": 0, "visual": "...", "label": "情感共鸣活性", "detail": "证据待补充：…", "evidence_status": "insufficient_evidence" }
  },
  "render_params": { "material": "...", "lighting": "...", "deformation_scale": 1.0 },
  "insight": {
    "headline": "内容空间诊断",
    "summary": "总述",
    "points": ["分点1", "分点2", "分点3"],
    "conclusion": "收束",
    "next_step": "下一步 1–2 句",
    "implication": "兼容旧字段",
    "insight_brief": "简版摘要"
  }
}
```

---

## sandbox.json（`aransee.sandbox.v1`）

`sandbox_bridge.py` 将 analysis 转为 `points[]` + `meta`。

### meta 常用字段

| 字段 | 来源 | 用途 |
|------|------|------|
| `display_axes` | bridge | 图例文案 |
| `insight_card` | `sim_roi_presets.py` 或 Agent | 右侧内容诊断卡（总分总） |
| `credibility_card` | `sim_roi_presets.py` | 左下 i 提示（短句） |
| `sim_roi_presets` | `sim_roi_presets.py` | 策略滑块就近匹配 `roi_hint` |

离线缓存文件（同目录，便于 diff）：

- `insight_card.json`
- `credibility_card.json`
- `sim_roi_presets.json`

---

## 渲染管道（完整开发仓 · 非公开 Skill）

公开 Skill 安装后 **只产出 `analysis.json`**。下列命令仅在完整本地开发仓 `AranSee-v3` 内可用（`scripts/` 未随公开 Skill 发布）：

```bash
python scripts/pipeline.py json --input .../analysis.json --output-dir .../output
```

公开仓用户：用 README [在线试玩](../README.md#在线试玩) 或 `docs/demos/` 中的**预烘焙 HTML** 理解沙盘形态；**不要**在公开 clone 里运行上述命令。详见 [`release/github/MANIFEST.md`](../release/github/MANIFEST.md)。

---

## 视觉参数

分数 → 运动学由完整开发仓内 `sandbox_renderer.py` 的 `DATA_NARRATIVE` / `compute*Kinematics` 驱动，**不经过 LLM**（公开 Skill 包不含渲染器与 `docs/VISUAL_ARCHITECTURE.md`）。
