# K12 数学输出格式规范

本文件规定 `k12-math-tutor` 生成 HTML 和 Word 解答文件时的版式标准。解题思路、题型判断和方法选择以 `SKILL.md` 中的奥数方法库为准；本文件只管最终交付样式。

## 核心原则

1. 面向家长讲解和学生自学，先清楚，再美观。
2. 原题图片必须保留并嵌入 HTML/Word。
3. 多题合并为一份 HTML 和一份 Word。
4. 页面紧凑，适合 A4 打印，不做大面积留白。
5. 禁止 LaTeX 原码出现在可见内容中，例如 `\frac`、`\sqrt`、`$...$`。
6. HTML 中的数学分数必须使用上下结构分数线，不使用裸斜线分数。

## 每题固定结构

每道题按以下顺序输出：

1. 题号 + 题型标签，例如“第 1 题｜余数问题”。
2. 原题文字。
3. 原题图片。
4. 涉及知识点。
5. 方法一：主解法，继承本 skill 总结的老师常用奥数解法。
6. 方法二/独立验证：必须与方法一有明显区别；不适合第二种完整解法时，做数值、代入、反推或枚举验证。
7. 交叉验证：明确说明两种结果一致。
8. 答案。
9. 易错提醒。
10. 家长讲解提示或一句话总结。

## HTML 标准

### 文件组织

- HTML 文件命名：`{题目来源或主题}_解答.html`
- 图片放在同级 `assets/` 目录，例如：

```text
输出目录/
  期中复习_解答.html
  assets/
    problem_1.png
    problem_2.png
```

- HTML 使用相对路径引用图片：`assets/problem_1.png`。

### 分数写法

HTML 中所有公式、答案、表格里的分数必须写成 `.frac`：

```html
<span class="frac"><span class="num">24</span><span class="den">73</span></span>
```

复杂分子、分母也使用同一结构：

```html
<span class="frac"><span class="num">400</span><span class="den">11</span></span>
<span class="frac"><span class="num">1 × 2 × 3</span><span class="den">4 × 5</span></span>
```

禁止在关键公式和答案中出现 `1/2`、`24/73`、`(a+b)/(c+d)` 这类裸斜线分数。普通说明文字中如必须表达比例，可以写“甲、乙之比为 7:5”。

### HTML 模板骨架

```html
<!doctype html>
<html lang="zh-CN">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>题目解答</title>
  <style>
    body {
      font-family: "Microsoft YaHei", "PingFang SC", Arial, sans-serif;
      line-height: 1.85;
      color: #222;
      background: #f5f5f5;
      margin: 0;
      padding: 20px;
      font-size: 14px;
    }
    .container {
      max-width: 860px;
      margin: 0 auto;
      background: #fff;
      padding: 28px 34px;
      border-radius: 8px;
      box-shadow: 0 2px 12px rgba(0,0,0,.08);
    }
    h1 {
      text-align: center;
      font-size: 20px;
      margin: 0 0 8px;
      padding-bottom: 12px;
      border-bottom: 2px solid #333;
    }
    .subtitle {
      text-align: center;
      color: #666;
      margin-bottom: 22px;
      font-size: 13px;
    }
    .prob {
      margin-bottom: 28px;
      padding-bottom: 24px;
      border-bottom: 1px dashed #d8d8d8;
    }
    .prob:last-child {
      border-bottom: none;
      margin-bottom: 0;
    }
    .ptitle {
      font-size: 17px;
      font-weight: 700;
      color: #c0392b;
      margin: 0 0 12px;
    }
    .badge {
      display: inline-block;
      font-size: 12px;
      color: #fff;
      background: #c0392b;
      border-radius: 4px;
      padding: 1px 7px;
      margin-left: 6px;
      vertical-align: 1px;
    }
    .stem {
      background: #fdf6e3;
      border-left: 4px solid #f39c12;
      padding: 10px 12px;
      margin: 10px 0 12px;
    }
    .original-image {
      text-align: center;
      margin: 10px 0 14px;
      padding: 8px;
      border: 1px solid #e5e5e5;
      background: #fafafa;
    }
    .original-image img {
      max-width: 100%;
      height: auto;
      display: inline-block;
    }
    .section-label {
      font-weight: 700;
      color: #2c3e50;
      margin-top: 12px;
    }
    .step {
      margin: 6px 0;
      padding-left: 12px;
      border-left: 3px solid #d6eaf8;
    }
    .formula-box {
      background: #f8f9fa;
      border: 1px solid #e1e4e8;
      border-radius: 5px;
      padding: 8px 10px;
      margin: 8px 0;
    }
    .answer-box {
      background: #eafaf1;
      border: 1px solid #58d68d;
      border-radius: 5px;
      padding: 9px 12px;
      margin-top: 10px;
      font-weight: 700;
    }
    .verify {
      background: #eef7ff;
      border: 1px solid #b8dcff;
      border-radius: 5px;
      padding: 8px 10px;
      margin: 8px 0;
    }
    .warning {
      background: #fff4e6;
      border: 1px solid #ffd8a8;
      border-radius: 5px;
      padding: 8px 10px;
      margin-top: 8px;
    }
    .summary {
      color: #555;
      margin-top: 8px;
    }
    .highlight {
      color: #c0392b;
      font-weight: 700;
    }
    .frac {
      display: inline-flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      vertical-align: middle;
      line-height: 1.05;
      margin: 0 2px;
      font-size: .92em;
    }
    .frac .num {
      display: block;
      border-bottom: 1.4px solid #222;
      padding: 0 4px 1px;
    }
    .frac .den {
      display: block;
      padding: 1px 4px 0;
    }
    @media print {
      @page { margin: 12mm; }
      body {
        background: #fff;
        padding: 0;
        font-size: 12px;
      }
      .container {
        max-width: none;
        box-shadow: none;
        border-radius: 0;
        padding: 0;
      }
      h1 { font-size: 18px; }
      .prob {
        margin-bottom: 16px;
        padding-bottom: 14px;
        page-break-inside: auto;
      }
      .stem, .formula-box, .answer-box, .verify, .warning, .original-image {
        break-inside: avoid;
        page-break-inside: avoid;
      }
      .original-image img {
        max-height: 55mm;
      }
    }
  </style>
</head>
<body>
  <main class="container">
    <h1>题目解答</h1>
    <div class="subtitle">K12 奥数讲解版</div>
    <!-- 每题一个 .prob -->
  </main>
</body>
</html>
```

## Word 标准

### 文件组织

- Word 文件命名：`{题目来源或主题}_解答.docx`
- 使用 `python-docx` 生成。
- 原题图片直接嵌入 Word，不只写图片路径。

### 页面设置

- 纸张：A4。
- 页边距：上、下约 1.4cm；左、右约 1.5cm。
- 正文：微软雅黑或等价中文字体，10.5pt。
- 标题：16pt，居中，加粗。
- 每题标题：12pt 左右，加粗，可用深红色。
- 段前段后尽量小，保持打印紧凑。

### Word 分数

优先级如下：

1. 能稳定生成 Word 公式时，使用 OMML 上下结构分数。
2. 工具不方便时，用上下两行文本分数线表示。
3. 不得在最终答案和关键公式里只写难读的裸斜线分数。

Word 中可以在说明性文字里写“比为 7:5”“每小时 50 千米”等普通表达。

### Word 模块样式

- 题干、公式、验证、答案、提醒使用浅色底纹表格或边框段落。
- 图片宽度控制在页面宽度以内，一般不超过 15cm。
- 几何题的辅助线说明必须写入解题步骤；若原图中已有老师手画辅助线，应说明哪些是辅助线。
- 不强制每题另起一页，避免浪费纸张。

## 可见符号规则

| 含义 | 正确写法 | 禁止写法 |
| --- | --- | --- |
| 乘号 | × | `*` |
| 除号 | ÷ | `/` 作为除法 |
| 平方 | x² | `x^2` |
| 立方 | x³ | `x^3` |
| 根号 | √2 | `\sqrt{2}` |
| 圆周率 | π | `pi` |
| 角度 | 30° | `30度` 作为公式单位 |
| 大于等于 | ≥ | `>=` |
| 不等于 | ≠ | `!=` |

## 生成前检查清单

1. 原题图片是否全部嵌入。
2. 每题是否有题型判断、知识点、方法一、验证、答案、易错提醒。
3. HTML 中公式和答案是否全部使用 `.frac` 表示分数。
4. 页面打印预览是否紧凑，是否有明显大空白。
5. Word 是否能打开，图片是否显示，页边距和字体是否适合打印。
6. 两种文件的答案是否一致。
