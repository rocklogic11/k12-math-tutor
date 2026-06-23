# k12-math-tutor

面向中国大陆 K12 数学与小学奥数辅导的 Codex Skill。

这个 skill 用于识别和讲解中小学数学、奥数题，尤其适合从图片或 PDF 中读取题目后，输出家长能讲、学生能看懂的分步解题过程。当前版本沉淀了多批奥数老师手写解法样本，重点保留老师课堂常用的判型方式、列式习惯和检查方法。

## 主要功能

- 自动判断题型：遇到混合题时，先根据关键词和结构判断题型，再选择对应解法。
- 分步讲解：按知识点、公式、主方法、验证方法、交叉验证、答案、易错提醒输出。
- 小学生友好表达：避免 LaTeX 源码式表达，优先使用中文说明、Unicode 符号和清晰分数格式。
- 支持输出物要求：适合生成 HTML 和 Word 版本，便于打印和家长讲解。
- 内置奥数专题方法：裂项计算、整数裂项、余数、不定方程、完全平方数、行程、工程、牛吃草、浓度、经济、计数、几何模型等。

## 已覆盖题型

- 计算与数论：分数裂项、整数裂项、整体约分、余数问题、不定方程、约数个数、完全平方数/立方数、反序数。
- 应用题：行程问题、比例法解行程、工程问题、牛吃草问题、浓度问题、经济问题、时钟问题、钟表快慢。
- 计数与操作：模运算分组选取、抽屉/计数、正难则反、容斥、棋盘染色不变量、循环操作周期模拟。
- 几何：风筝模型、燕尾模型、相似形、圆与扇形、勾股定理与弦图、长方体与正方体、圆柱与圆锥、正多边形份数法。

## 仓库结构

```text
.
├── SKILL.md
├── references/
│   ├── geometry_strategy.md
│   ├── k12_formulas.md
│   └── output_format.md
├── README.md
├── CHANGELOG.md
└── VERSION
```

## 安装方式

### Windows PowerShell

```powershell
git clone https://github.com/rocklogic11/k12-math-tutor.git
New-Item -ItemType Directory -Force "$env:USERPROFILE\.codex\skills\k12-math-tutor"
Copy-Item -Recurse -Force ".\k12-math-tutor\SKILL.md", ".\k12-math-tutor\references" "$env:USERPROFILE\.codex\skills\k12-math-tutor\"
```

### macOS / Linux

```bash
git clone https://github.com/rocklogic11/k12-math-tutor.git
mkdir -p ~/.codex/skills/k12-math-tutor
cp -R k12-math-tutor/SKILL.md k12-math-tutor/references ~/.codex/skills/k12-math-tutor/
```

安装后重新打开 Codex，或开启新会话，skill 会出现在可用 skills 列表中。

## 使用方式

可以直接向 Codex 提问：

```text
请使用 k12-math-tutor 解答这张图片中的奥数题。
```

也可以给出混合题：

```text
这些题需要你先判断题型，然后一步一步解答。
```

## 版本管理

- 当前版本：`v0.1.0`
- 版本号记录在 `VERSION`。
- 变更记录见 `CHANGELOG.md`。
- 后续更新流程：本地更新 skill 后，提交 Git commit，并打新 tag，例如 `v0.2.0`。

## 说明

这个仓库目前公开用于学习、调用和持续迭代。许可证尚未单独指定；如需正式开源授权，请由仓库所有者后续添加 LICENSE 文件。
