# 依人壹方 HTML 制作规范 v0.1

> **版本**：v0.1（2026-12-17）
> **适用范围**：依人壹方《肠道菌群检测与分析报告》HTML 模板（重点：营养合成代谢章节 P85–P98）
> **核心目标**：PDF 高保真还原 + 企业级语义化标签 + 单文件跨设备可移植

---

## 一、页面整体规格

| 项 | 值 |
|---|---|
| 页面尺寸 | 595.3 × 841.9 pt（A4 竖版），HTML 用 pt 单位直写（等效 794 × 1123px @96dpi） |
| 背景模式 | 无整页背景图；白底 + 局部位图绝对定位铺底 |
| 文字模式 | 逐 span 绝对定位叠加（不使用 flex/grid） |
| 交付形态 | **单文件全量 base64 内联**（拷到任何设备 Chrome 直接打开） |

---

## 二、语义化标签体系（BEM 命名法）

### 2.1 命名约定

- **Block（块）**：独立可复用单元，名词命名（`metab-card` / `advice` / `intro`）
- **Element（元素）**：块内组成部分，块名前缀 + `-` 连接（`metab-gauge` / `metab-res`）
- **Modifier（修饰符）**：状态/变体，独立小类名（`noind` = 不缩进）

### 2.2 类名对照表（PDF 还原版 → 语义化版）

| 用途 | 旧 class（PDF 还原） | 新 class（语义化） | 示例 |
|---|---|---|---|
| 一页容器 | `section.page` | `article.sheet` | `<article class="sheet" id="p91" data-title="维生素B1">` |
| 页眉位图 | `img.layer-img`（高 70.3） | `.pg-hd` | `<img class="pg-hd">` |
| 页脚 | `div.pfooter` | `.pg-ft` | `<div class="pg-ft">第 90 页/共 116 页</div>` |
| 章节大标题 | `span.ph`（20.9pt bold） | `.m-title` | `<h2 class="m-title">维生素 B9</h2>` |
| 结果框底图 | `div.shared-bg` | `.metab-bg` | `<div class="metab-bg">` |
| 检测条图像槽 | `div.slot` + `span.slot-tok` + `span.slot-note` | `.metab-gauge` + `.metab-gauge-tok` + `.metab-gauge-note` | `<div class="metab-gauge">` |
| 结果文案 | `span.ph`（15.7pt 合并句） | `.metab-res` | `<p class="metab-res">…{{ sx.p2vb9.risk\|colA }}。</p>` |
| 状态词 | `span.ph`（正常/偏弱） | `.metab-status` | `<span class="metab-status">正常</span>` |
| 正文段落 | `span.ph`（12pt） | `.m-para` | `<p class="m-para">` |
| 页眉角标分数 | `span.ph`（"100,100"） | `.m-score` | `<span class="m-score">100,100</span>` |

---

## 三、占位符数据契约（与类名解耦）

类名是**版式**契约，占位符是**数据**契约，两者独立——改 class 名时不许顺手改 token 写法。

| 占位符 | 出现位置 | 含义 |
|---|---|---|
| `{{ sxi.{code} }}` | `.metab-gauge` 的 `src` | 检测条图像（TemplateMicrobe 唯一编号） |
| `{{ sx.{code}.risk }}` | `.metab-gauge` 的 `alt` / `data-risk` | 风险数值 |
| `{{ sx.{code}.risk\|colA }}` | `.metab-res` 文案内嵌 | 风险状态词（正常/偏弱/偏低/偏高）+ 着色 |

### 营养合成代谢章节 14 个 code 清单

`p2carbo; p2fat; p2amino; p2ac; p2ppa; p2but; p2vb1; p2vb2; p2vb3; p2vb5; p2vb6; p2vb7; p2vb9; p2vb12`

---

## 四、营养合成代谢章节（P85–P98）图层结构

| 图层 | xref 规律 | 位置（pt） | 性质 |
|---|---|---|---|
| 页眉栏 | 407（14 页同一） | (0.1, -0.3) 595.2 × 70.3 | 位图，含品牌 Logo |
| 检测结果大框 | 615（14 页同一） | (42.5, 138.2) 509.8 × 119.7 | **已替换为白底圆角图**（共享 CSS 变量） |
| 检测条 | p85=617, p86-98=624…708 | (68.0, 158.1) 459.2 × 43.7 | 位图 / 占位符槽 |
| 简介插图 | p85=619, p86-98=626…710 | (42.5, 271~273) 高 141~461 | 位图（文字烘焙在图内，不叠加） |
| 页脚黑条 | 419（14 页同一） | — | **不渲染**（删除黑条，只留页码文字） |

> ⚠️ 简介框里的文字是位图内文字，**不可再叠加**否则重影。

---

## 五、样式令牌（已写入 `:root`）

| 变量 | 值 | 用途 |
|---|---|---|
| `--color-text-primary` | `#000000` | 标题 / 正文 / 页码 |
| `--color-text-on-color` | `#FFFFFF` | 页眉「100,100」 |
| `--color-status-normal` | `#2495B0` | 结论句「正常」（偏弱 `#DC4442`） |
| `--font-cn` | "Source Han Sans CN","Noto Sans SC","Microsoft YaHei",sans-serif | 中文 |
| `--font-en` | Arial, Helvetica, sans-serif | 英文/数字（SCFA、De Filippo、页码） |

字号档位：**20.9**（页标题）/ **15.7**（结论句）/ **12.0**（正文）/ **8.0**（页脚）；行高 = 字号 × 1.35。

---

## 六、DOM 结构不变的边界（重要）

语义化重构**只改 class 名，不改几何**：

- 所有 `left / top / width / height` 绝对值**原样保留**（PDF 高保真还原的根基）
- 所有 base64 data URI **原样保留**（单文件跨设备）
- 所有 `font-size / color / font-weight` 行内样式**原样保留**（暂不抽 CSS 变量，v2 再做）
- span 数量、img 数量、slot 数量**逐项签名不变**

---

## 七、红线（必须遵守）

| # | 红线 | 违反后果 |
|---|---|---|
| 1 | 简介框位图文字**不得**重复写成 span（会叠字） | 重影，必须回滚 |
| 2 | 软连字符 `U+00AD` 必须替换为普通 `-` | 浏览器不渲染断行符 |
| 3 | 页脚黑条 `xref-419` 不渲染 | 多一个黑条，破坏版式 |
| 4 | 英文/数字 span 单独用 `--font-en` | 并入中文 span 会改变字宽 |
| 5 | 交付态零外链（无 CDN、无 JS、无 `src="bg/"`） | 跨设备打不开 |
| 6 | 两版同源编译（填充版 vs 占位符版几何一致） | 改版验收时无法对照 |
| 7 | 占位符 token 以系统数据契约为准（sx.*/sxi.*） | 渲染端解析失败 |
| 8 | 状态词占位化时必须合并所在句 span（防堆叠） | 两份文本重叠 |
| 9 | 营养合成代谢章节禁用通用名 `layer-img` / `ph` / `slot-tok` / `slot-note` | 语义化体系破坏 |
| 10 | 改 class 名时**不许**顺手改 token 写法 | 版式变更污染数据契约 |
| 11 | 语义化重构必须通过「结构计数签名」校验 | 改坏了看不出来 |

---

## 八、结构计数签名（每次重构后必校）

| 类名 | 填充版计数 | 占位符版计数 | 说明 |
|---|---|---|---|
| `article.sheet` | 14 | 14 | 一页一个 |
| `.pg-hd` | 14 | 14 | 页眉位图 |
| `.pg-ft` | 98 | 98 | 每页 7 个（第/N/页//共/N/页） |
| `.m-title` | 23 | 23 | 含维生素 B{n} 拆分段 |
| `.m-para` | 73 | 73 | 正文段落 |
| `.m-score` | 14 | 14 | "100,100" 角标 |
| `.metab-bg` | 14 | 14 | 结果框白底 |
| `.metab-gauge` | 0 | 14 | 占位符版专属槽位 |
| `.metab-res` | 44 | 14 | 填充版含中间片段；占位符合并为一句 |
| `.metab-status` | 14 | 0 | 占位符版已 token 化 |

> 计数不符 = 重构改坏了，必须回滚。

---

## 九、构建与校验命令

```bash
# 编译三版（填充版 / sx 占位符版 / sxi 占位符版）
python 模板/工作流脚本/gen_p85_p98.py

# 校验：
# 1. 填充版 14 sheet / 42 img / 0 slot
# 2. 占位符版 14 sheet / 28 img / 14 slot
# 3. 通用名残留（ph / page / slot / slot-tok / slot-note / shared-bg / <section）= 0
# 4. base64 结果框只编码一次（CSS 变量复用）
```

---

## 十、版本记录

| 版本 | 日期 | 主要变更 |
|---|---|---|
| v0.1 | 2026-12-17 | 首版；BEM 语义化标签体系落地；结果框白底化（共享 CSS 变量降体积 425KB）；占位符契约解耦；红线 1–11 |
