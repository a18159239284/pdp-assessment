# pdp-assessment

> PDP 行为风格测评报告生成器 —— 问卷 + 答卷 → 单文件 HTML 报告（三图模型 + 能量压力 + 五型动物）

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Python 3.8+](https://img.shields.io/badge/python-3.8+-blue.svg)](https://www.python.org/)
[![Single-file report](https://img.shields.io/badge/output-single--HTML-orange.svg)]()

输入一份 PDP 问卷 + 一份答卷，输出**单个 HTML 报告**，包含：
- **三图模型**：自然本我 / 角色中的我 / 他人眼中的我（五因子雷达图叠加）
- **能量与压力分析**：能量风格、能量水平、精力损耗、满意度
- **类型识别**：老虎 / 孔雀 / 考拉 / 猫头鹰 / 变色龙（含混合型）
- **个性化解读**：优势、短板、时代化建议

---

## ✨ 特点

- ✅ **零依赖**运行：纯 Python 标准库生成 HTML
- ✅ **自包含报告**：单 HTML 文件，图表内嵌 SVG，离线可分享
- ✅ **可定制题库**：内置高考生版默认题库，可替换成任意问卷
- ✅ **时代化解读**：内置 2026 年背景建议，常模可调
- ✅ **批量友好**：一份脚本一次处理多份答卷

---

## 🚀 快速开始

```bash
git clone https://github.com/a18159239284/pdp-assessment.git
cd pdp-assessment

# 跑示例：高考生小明答卷
python scripts/generate_report.py \
    --questionnaire references/default-questionnaire.md \
    --answers examples/sample-answers.json \
    --norm references/norm-data.json \
    --output report.html
```

打开 `report.html` 即可看到完整报告。无浏览器依赖、无 CDN、无网络请求。

---

## 📊 报告样例

```
┌─────────────────────────────────────────────┐
│  PDP 行为风格测评报告                        │
│  测试对象：小明 · 2026 年 8 月               │
├─────────────────────────────────────────────┤
│  ☰ 三图模型（自然本我 / 角色中的我 / 他人看）│
│  ☰ 能量与压力分析                            │
│  ☰ 类型识别：老虎型（主）+ 孔雀型（副）       │
│  ☰ 优势 / 短板 / 行动建议                    │
└─────────────────────────────────────────────┘
```

可视化示例见 [`examples/sample-report.html`](examples/sample-report.html)。

---

## 📥 输入格式

### 1. 问卷（Markdown / plain text）

最小结构：**Part 1（自然状态）** + **Part 2（角色 / 压力状态）**，每部分 30 题，每题 5 档量表（不/略微/一般/比较/非常 → 1–5 分）。

### 2. 答卷（JSON）

```json
{
  "name": "小明",
  "date": "2026-08-15",
  "part1": [4, 3, 5, 2, 4, ...],
  "part2": [3, 4, 2, 5, 3, ...]
}
```

每部分 30 个整数。

### 3. 常模（JSON，可选）

```json
{
  "tiger":    {"mean": 12.0, "std": 3.5},
  "peacock":  {"mean": 13.0, "std": 4.0},
  "koala":    {"mean": 11.0, "std": 3.0},
  "owl":      {"mean": 10.0, "std": 3.5},
  "chameleon":{"mean": 9.0,  "std": 2.5}
}
```

省略则使用内置默认常模。

---

## 📁 目录结构

```
pdp-assessment/
├── SKILL.md                     # 完整技能说明（含触发词、输入校验）
├── scripts/
│   ├── generate_report.py       # 主入口
│   └── scoring.py               # 5 因子打分 + 类型识别
├── templates/
│   └── report-template.html     # 单文件 HTML 模板
├── references/
│   ├── pdp-theory.md            # 理论背景
│   ├── default-questionnaire.md # 默认高考生版题库
│   ├── factor-mapping.json      # 题目 → 因子映射
│   ├── norm-data.json           # 默认常模
│   └── context-2026.md          # 时代化解读背景
├── examples/
│   ├── sample-input.md
│   ├── sample-answers.json
│   ├── sample-scores.json
│   └── sample-report.html
└── LICENSE
```

---

## ⚖️ 商标声明

PDP（行为特质动态衡量系统）相关理论来自公共领域与公开心理学文献。
本项目是基于公开理论模型的**独立实现**，与任何商业 PDP 测评机构无关。
如用于商业测评服务，请自行确认当地法规与商标合规。

---

## 📄 License

MIT — 见 [LICENSE](LICENSE)。
