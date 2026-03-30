# CTP-Sight 智鉴
## 中国人物画鉴赏推理系统 — 系统说明文档

> **版本** v1.0 · **日期** 2026 年 3 月 · **定位** 桌面优先 Web 应用原型（1440 px）

---

## 目录

1. [项目概述](#1-项目概述)
2. [系统架构总览](#2-系统架构总览)
3. [设计规范与色彩体系](#3-设计规范与色彩体系)
4. [CTP 本体：三层知识结构](#4-ctp-本体三层知识结构)
5. [DAIE 推理框架](#5-daie-推理框架)
6. [功能模块详解](#6-功能模块详解)
7. [证据池架构](#7-证据池架构)
8. [API 接口设计](#8-api-接口设计)
9. [图数据库模式（Neo4j）](#9-图数据库模式neo4j)
10. [系统状态机](#10-系统状态机)
11. [用户操作流程](#11-用户操作流程)
12. [反馈与人机协同机制](#12-反馈与人机协同机制)
13. [技术栈](#13-技术栈)

---

## 1. 项目概述

### 1.1 系统名称与定位

**CTP-Sight**（Chinese Traditional Painting · Sight）是一款面向中国人物画学术鉴赏的智能辅助推理 Web 应用，副标题「**智鉴**」取「以智慧鉴别、以知识推断」之意。

系统的核心任务是实现对中国传统人物画的系统性、可溯源、可解释的计算机辅助鉴赏分析，完整名称为：

> **Ontology-Guided and Evidence-Linked DAIE Reasoning System for Chinese Traditional Painting**
> 本体引导·证据关联的中国人物画 DAIE 推理系统

### 1.2 研究背景

中国人物画鉴赏是一门高度依赖专业知识积累的学科，传统鉴赏实践面临以下挑战：

- **知识碎片化**：鉴赏依据散落于历代画谱、题跋、诗词、方志与近现代学术论文，缺乏系统整合；
- **推理不透明**：专家的鉴定结论往往难以量化、缺乏可共享的推理路径；
- **证据链断裂**：图像视觉特征（服饰、姿态、构图）与文献证据之间的关联缺乏正式桥梁；
- **可扩展性差**：面对大规模数字化馆藏，人工逐件鉴赏效率极低。

CTP-Sight 以**知识本体**为基础，以**知识图谱**为骨架，以 **DAIE 推理框架**为引擎，构建一套可解释、可审计、人机协同的智能鉴赏系统。

### 1.3 目标用户

| 角色 | 使用场景 |
|------|---------|
| **书画学者 / 鉴定专家** | 使用 DAIE 工作台对具体作品进行深度推理，审查、修正 AI 生成的鉴定结论 |
| **博物馆研究员** | 批量处理馆藏数字化档案，建立结构化元数据与知识图谱节点 |
| **美术史研究生** | 学习系统化鉴赏方法，探索本体词汇与历史文献关联 |
| **系统管理员** | 维护知识图谱、审核学者反馈、管理规则库 |

---

## 2. 系统架构总览

```
┌─────────────────────────────────────────────────────────────────┐
│                        Web 前端（React SPA）                     │
│  ┌──────────┐  ┌──────────────┐  ┌───────────────────────────┐  │
│  │  Gallery  │  │  Workspace   │  │      CTP Ontology          │  │
│  │ 作品画廊  │  │  DAIE工作台  │  │      本体浏览器            │  │
│  └──────────┘  └──────────────┘  └───────────────────────────┘  │
│               共享组件：TopNav / Toast / Modal / ResizeHandle      │
└─────────────────────────────┬───────────────────────────────────┘
                              │ REST API（Bearer Token）
┌─────────────────────────────▼───────────────────────────────────┐
│                        API Gateway                               │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────────────┐   │
│  │  Auth Service │  │ Work Service │  │  Evidence Service     │   │
│  └──────────────┘  └──────────────┘  └──────────────────────┘   │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────────────┐   │
│  │ Retrieval Svc │  │ Reasoning Svc│  │  Feedback Service    │   │
│  └──────────────┘  └──────────────┘  └──────────────────────┘   │
└─────────────────────────────┬───────────────────────────────────┘
                              │
        ┌─────────────────────┴─────────────────────┐
        │                                           │
┌───────▼──────────┐                     ┌──────────▼────────────┐
│    Neo4j          │                     │   Vector-DB (Graph-RAG)│
│  知识图谱数据库    │                     │   向量检索数据库       │
│  (Graph Schema)   │ ◄──── 共享节点 ────► │  (embedding indexes)  │
└───────────────────┘                     └───────────────────────┘
```

### 2.1 前端路由结构

```
/                   → 重定向至 /gallery
/login              → 用户登录页
/gallery            → 作品画廊（Artwork Gallery）
/workspace/:workId  → 鉴赏工作台（DAIE Workspace）
/kg                 → 知识图谱浏览器（CTP Ontology / KG Browser）
/review             → 学者审核队列
```

### 2.2 导航结构

顶部导航栏（`TopNav`）居中显示三个功能 Tab，采用小圆角矩形样式（`border-radius: 8px`）：

| Tab 标签 | 路由 | 功能 |
|---------|------|------|
| **Artwork Gallery** | `/gallery` | 作品浏览、筛选、上传 |
| **DAIE** | `/workspace/:id` | 核心推理工作台 |
| **CTP Ontology** | `/kg` | 本体结构与 KG 节点浏览 |

---

## 3. 设计规范与色彩体系

系统采用完整的**五色色彩体系**，以中国传统矿物颜料命名，语义明确、辨识度高：

### 3.1 五色主色

| 色名 | Hex | 语义 / 应用场景 |
|------|-----|----------------|
| **朱砂红** | `#C0392B` | Logo 品牌文字、选中 Tab 图标与文字、主交互按钮、Evidence 身份标识 |
| **铂金** | `#D0BB95` | 模块边界线、选中态边框、Upload 按钮、Search KG 按钮、分隔符 |
| **青金石蓝** | `#1D5FA4` | 画布工具激活态、L1 证据标识、KG 相关可交互元素 |
| **石绿** | `#2D7D5A` | 已验证状态（Verified）、`human` 来源证据徽章 |
| **赭石橙** | `#B5631A` | Insufficient Evidence 警示、低置信度预警 |

### 3.2 辅助色

| 色值 | 应用 |
|------|------|
| `#FAFAF7` 宣纸白 | 内容面板底色 |
| `#F5F2EA` 宣纸米 | 模块标题栏底色 |
| `#E2D9C8` 绢底棕 | 模块边框、分隔线 |
| `#1C1917` 深墨 | 主要文字、模块标题 |

### 3.3 Logo 设计规范

- 英文「CTP_SIGHT」：细衬线字体（Palatino Linotype），`fontWeight: 300`，朱砂红色
- 中文「智鉴」：Noto Serif SC 宋体，朱砂红色
- 竖排品牌字通过固定行高 `36px` 实现横纵向对齐
- 印章内「鉴」字放大至 `23px`，接近充满方形印章框

---

## 4. CTP 本体：三层知识结构

CTP 本体（Chinese Traditional Painting Ontology）是系统全部推理的**知识基础**，采用严格的三层结构，覆盖中国人物画鉴赏的核心维度。

### 4.1 三层结构总览

```
L1 内容层（Content Layer）  ← "What?" — 画了什么？
    │
    └─► L2 形式层（Form Layer）  ← "How?" — 如何表现？
              │
              └─► L3 阐释层（Interpretation Layer）  ← "Why / Meaning?" — 意义何在？
```

---

### 4.2 L1 内容层（Content Layer）

**核心问题**：画中描绘了哪些可视内容？

#### L1-A 人物形象（Figure）

| 子类别 | 受控词汇示例 |
|--------|------------|
| **身份 Identity** | 佛陀、菩萨、宫女、贵妇、文官、士大夫、隐士、农夫、皇帝、贵妃 |
| **服饰 Costume** | 朝帽、幞头、逍遥冠、朝服、道袍、胡服、蕃服、大袖衫 |
| **姿态 Pose** | 盘膝坐、端坐、舞蹈、骑马、对弈、奏乐、礼拜、打坐 |
| **神态 Expression** | 庄重、凝神、忧思、惆怅、喜悦、怡然自得、醉态朦胧 |

#### L1-B 自然景观（Natural Landscape）

| 子类别 | 受控词汇示例 |
|--------|------------|
| **地貌 Landforms** | 山峰、峡谷、悬崖、江河、湖泊、瀑布、溪流 |
| **植物 Flora** | 竹子、松树、梅花、兰花、菊花（君子植物群）；牡丹、石榴（祥瑞群） |
| **动物 Animals** | 龙、凤凰、麒麟、仙鹤（灵瑞群）；马、牛、鸳鸯（高洁人格群） |
| **四时气象 Seasonal** | 春晓、秋月、冬雪；云雾、烟云、旭日、明月 |

#### L1-C 人造环境（Man-made Environment）

| 子类别 | 受控词汇示例 |
|--------|------------|
| **建筑 Architecture** | 宫殿、楼阁（皇家）；佛寺、道观（宗教）；茅舍、草庐（民居） |
| **景观 Landscaping** | 拱桥、石径、假山、亭台、庭院 |
| **家具陈设 Furniture** | 桌案、椅凳、屏风、琴桌、书架 |
| **器物用具 Utensils** | 笔砚书函（文房）；琴笛琵琶（乐器）；茶壶香炉（香茶） |

---

### 4.3 L2 形式层（Form Layer）

**核心问题**：画面如何构成与表现？

#### L2-A 画作布局（Composition）

| 子类别 | 受控词汇示例 |
|--------|------------|
| **画作形制 Format** | 手卷、立轴、册页、折扇、团扇、斗方、屏风、壁画 |
| **构图模式 Mode** | 独像式、叙事式、群像式、全景巨峰式、边角式、装饰平面式 |
| **视觉骨法 Structure** | 三角型、中轴对称、S型、对角线型、环抱型、散点型 |
| **空间气局 Space** | 众星拱月、密不透风、疏可走马、聚散有致、计白当黑 |

#### L2-B 风格与技法（Style & Technique）

| 子类别 | 受控词汇示例 |
|--------|------------|
| **风格类型 Style** | 工笔、写意、兼工带写、白描、没骨 |
| **线描皴法 Line** | 十八描（铁线描、行云流水描、曹衣描等）；皴法（披麻皴、斧劈皴等） |
| **设色技法 Color** | 重彩、青绿、淡彩、浅绛、纯水墨；晕染法、平涂法、积墨法 |
| **水墨技法 Ink** | 焦浓重淡清五墨；浓墨法、破墨法、泼墨法、积墨法 |

---

### 4.4 L3 阐释层（Interpretation Layer）

**核心问题**：作品的叙事主题、审美意境与文化语境是什么？

#### L3-A 主题叙事（Narrative Theme）

| 子类别 | 受控词汇示例 |
|--------|------------|
| **主题类型 Subject** | 文人雅集、仕女行乐、宫廷记事、历史典故、宗教神仙、市井风俗 |
| **具体母题 Motif** | 兰亭雅集、竹林七贤、昭君出塞、木兰从军、清明上河图（场景） |
| **文本溯源 Source** | 诗经、楚辞、唐诗、史记、列女传、搜神记、题跋、画谱 |

#### L3-B 审美意境（Aesthetic Atmosphere）

| 子类别 | 受控词汇示例 |
|--------|------------|
| **宏观意境** | 怡淡超逸、恬淡宁静、萧疏荒寒、威严庄重、欢快愉悦 |
| **人物情绪** | 欣悦安详、凝神沉思、愁容满面、雍容华贵、愤怒威严 |
| **温感体验** | 严寒冰雪、清凉宜人、温暖和熙、酷暑炎热 |
| **听觉通感** | 万籁俱寂、松风万壑、丝竹管弦、战鼓雷鸣 |

#### L3-C 文化语境（Contextual Reasoning）

| 子类别 | 受控词汇示例 |
|--------|------------|
| **社会功用** | 成教助伦、纪功记录（政治教化）；宗教供养、经变法图（宗教祭祀）；祝寿贺喜、雅集共赏（社交礼仪） |
| **义理根基** | 纲常伦理（儒家）；道遥无为（道家）；明心见性（禅宗）；文人自娱（文人修养） |
| **创作意图** | 借古讽今、规谏功谏、寄托志气、畅神自娱、追慕古意、应酬赠答 |

---

## 5. DAIE 推理框架

DAIE 是 CTP-Sight 的**核心推理引擎**，是一套将图像视觉分析与文献知识整合推理的五阶段流水线，完整名称为：

> **D**escribe → **A**nalyze → **I**nterpret (Narrative + Atmosphere) → **E**valuate

### 5.1 阶段总览

```
    图像输入
       │
       ▼
┌──────────────────────────────────────────────────────────┐
│  D Stage  │ Describe 描述                                  │
│           │ 从 L1 证据提取人物、场景的基本视觉事实描述      │
│           │ → 输出：Who / Where / What 三类声明子弹点       │
└─────┬─────┴──────────────────────────────────────────────┘
      │ L1 Evidence ──────────────────────────────────┐
      ▼                                               │
┌──────────────────────────────────────────────────────────┐
│  A Stage  │ Analyze 形式分析                               │
│           │ 从 L2 证据分析构图、笔墨、设色的形式特征       │
│           │ → 输出：Composition / Brush & Ink / Color 声明  │
└─────┬─────┴──────────────────────────────────────────────┘
      │ L2 Evidence ──────────────────────────────────┘
      ▼
┌──────────────────────────────────────────────────────────┐
│  Iₙ Stage │ Interpret-Narrative 叙事主题推断               │
│           │ 综合 L1/L2 + KG 检索 + 规则推理               │
│           │ → 输出：TopK 叙事母题候选列表（含置信度）       │
│           │         KG 命中数 / 触发规则 / 文献来源         │
└─────┬─────┴──────────────────────────────────────────────┘
      │                               ▲
      │                               │ 用户可选择/覆盖候选
      ▼
┌──────────────────────────────────────────────────────────┐
│  Iₐ Stage │ Interpret-Atmosphere 意境推断                  │
│           │ 基于 L2-first / L1-first 策略填充意境槽位       │
│           │ → 输出：OverallAtmosphere / FigureEmotion /     │
│           │         ColorMood / SpatialFeeling 四维意境     │
└─────┬─────┴──────────────────────────────────────────────┘
      │
      ▼
┌──────────────────────────────────────────────────────────┐
│  E Stage  │ Evaluate 鉴定结论                              │
│           │ 综合以上各阶段，输出作品的系统性鉴定评价       │
│           │ → 输出：Attribution / Dating /                  │
│           │         Cultural Significance / Artistic Lineage │
│           │         （含置信度 + Insufficient Evidence 警示） │
└──────────┴──────────────────────────────────────────────┘
```

### 5.2 各阶段详细说明

#### D 阶段 — Describe（描述）

- **输入**：当前分段（Segment）的 L1 证据池
- **核心任务**：以客观语言描述画面中的可观察事实
- **输出结构**（`DBullet`）：

  ```typescript
  interface DBullet {
    id: string;
    category: 'Who' | 'Where' | 'What';
    text: string;         // 描述文字
    evidenceIds: string[]; // 关联 L1 证据 ID
  }
  ```

- **典型输出示例**：
  - `Who`：「画面中央为一文官形象，身着朝服，头戴幞头」
  - `Where`：「场景设于室内，有屏风、琴桌、蜡烛等陈设」
  - `What`：「多位仕女与乐伎围坐，中央人物似为宴席主宾」

#### A 阶段 — Analyze（形式分析）

- **输入**：当前分段的 L2 证据池
- **核心任务**：分析作品的形式技法特征
- **输出结构**（`ABullet`）：

  ```typescript
  interface ABullet {
    id: string;
    category: 'Composition' | 'Brush & Ink' | 'Color';
    text: string;
    evidenceIds: string[];
  }
  ```

- **典型输出示例**：
  - `Composition`：「采用叙事式构图，众星拱月格局，主宾关系明确」
  - `Brush & Ink`：「线描采用铁线描，工整精细，人物衣纹流畅挺拔」
  - `Color`：「重彩设色，青绿为主，金碧辉煌，晕染法层叠丰富」

#### Iₙ 阶段 — Interpret-Narrative（叙事主题推断）

这是 DAIE 中**最核心、最复杂**的推理环节，综合图像证据、知识图谱检索与推理规则，生成叙事母题候选列表。

- **输入**：L1/L2 证据 + KG 检索结果 + 推理规则（`:Rule` 节点）
- **输出结构**（`IMotifCandidate`）：

  ```typescript
  interface IMotifCandidate {
    id: string;
    label: string;          // 母题名称，如「韩熙载夜宴图场景」
    confidence: number;     // 主置信度 0-1
    topK: Array<{ label: string; score: number }>; // TopK 候选排名
    selectedIndex: number;  // 0 = 系统推荐，用户可覆盖
    evidenceIds: string[];  // 支撑 L1/L2 证据
    ruleIds: string[];      // Neo4j 触发规则节点 ID
    kgHits: number;         // KG 支撑节点数量
    textualSourceIds: string[]; // 关联文献来源
    kgNeighborIds: string[];    // KG 邻居节点
    description: string;
  }
  ```

- **推理机制**：
  1. **视觉特征匹配**：将 L1 服饰、姿态、器物等特征与 KG 中的 `:L1Item` 节点做向量相似度匹配
  2. **规则触发**：`:Rule` 节点定义了特征组合模式，如「云冠 + 琵琶 + 宴席 → 韩熙载夜宴场景（Tang-Five Dynasties）」
  3. **文献锚定**：通过 `(L3Item)-[:GROUNDED_IN]->(TextSource)` 将母题与历史文献绑定
  4. **KG 路径验证**：计算从当前作品段到候选 L3 节点的最短路径长度与边权重

#### Iₐ 阶段 — Interpret-Atmosphere（意境推断）

- **四个意境槽位**（`IAtmosphereSlot`）：

  | 槽位 ID | 槽位名称 | 优先策略 |
  |---------|---------|---------|
  | `OverallAtmosphere` | 宏观意境 | L2-first（以形式特征为主） |
  | `FigureEmotion` | 人物情绪 | L1-first（以内容特征为主） |
  | `ColorMood` | 色调情绪 | L2-first |
  | `SpatialFeeling` | 空间感知 | L2-first |

#### E 阶段 — Evaluate（鉴定结论）

- **输出字段**（`EField`）：

  | 字段 | 说明 |
  |------|------|
  | `Attribution` | 作者归属（含置信度与 Insufficient 警示） |
  | `Dating` | 断代（朝代、世纪、具体年代） |
  | `Cultural Significance` | 文化意义与历史地位 |
  | `Artistic Lineage` | 画学师承与流派归属 |

- **置信度警示机制**：
  - 若任一字段 `insufficient: true` → 显示**赭石橙** `#B5631A` 的 "Insufficient Evidence" 徽章
  - `cautionNote` 字段显示具体警示文本（如「现存文献不足以确定作者身份」）

### 5.3 推理规则体系

推理规则以 Neo4j `:Rule` 节点形式存储，结构示意：

```
(:Rule { ruleId: "rule-001", description: "云冠 + 琵琶 → 宫廷娱乐场景 (Tang)" })
  -[:TRIGGERS]→ (:L3Item { label: "宫乐图母题" })
  -[:USES]→ (:L1Item { fieldPath: "Figure.Costume", label: "云冠" })
  -[:USES]→ (:L1Item { fieldPath: "Environment.Utensils", label: "琵琶" })
```

规则类型示例：

| 规则 ID | 触发条件 | 推断结论 |
|---------|---------|---------|
| `rule-001` | 云冠 + 琵琶 + 宴席场景 | 宫廷乐宴场景（唐-五代） |
| `rule-012` | 铁线描 + 重彩 + 皇家建筑 | 宫廷院体画风格 |
| `rule-023` | 盘膝坐 + 古琴 + 松石 | 文人雅集母题 |
| `rule-041` | 胡服 + 番帽 + 骆驼 | 丝路题材（唐代） |

---

## 6. 功能模块详解

### 6.1 Artwork Gallery（作品画廊）

Gallery 页面是系统的**入口与作品管理界面**，提供浏览、筛选、搜索与上传功能。

#### 6.1.1 布局结构

```
┌─────────────────────────────────────────────────────────┐
│  TopNav（Artwork Gallery | DAIE | CTP Ontology）         │
├──────────────┬──────────────────────────────────────────┤
│  筛选侧栏    │  主内容区                                  │
│  w=280px     │  ┌──────────────────────────────────────┐ │
│              │  │ 面包屑导航                             │ │
│ ● 朝代 Dynasty│  │ Artwork Gallery 标题  [结果数] [视图] │ │
│   魏晋南北朝  │  │                      [Upload Artwork] │ │
│   隋唐        │  ├──────────────────────────────────────┤ │
│   宋 (59)     │  │                                      │ │
│   元 (42)     │  │  ┌───┐ ┌───┐ ┌───┐ ┌───┐  均等网格 │ │
│   明 (67)     │  │  │   │ │   │ │   │ │   │  (h-48)  │ │
│   清 (89)     │  │  └───┘ └───┘ └───┘ └───┘          │ │
│              │  │  grid-cols-2/3/4（响应式）            │ │
│ ● 主题 Theme  │  │                                      │ │
│ ● 风格 Style  │  │                                      │ │
│──────────────│  └──────────────────────────────────────┘ │
│ 搜索框        │  分页控件                                  │
└──────────────┴──────────────────────────────────────────┘
```

#### 6.1.2 筛选维度

| 维度 | 选项（含条目数） |
|------|----------------|
| **朝代 Dynasty** | 魏晋南北朝(12)、隋唐(28)、五代十国(15)、辽金(8)、宋(59)、元(42)、明(67)、清(89)、近现代(34) |
| **主题 Theme** | 文人雅集(23)、仕女行乐(18)、宫廷记事(15)、历史典故(31)、宗教神仙(27)、市井风俗(19) |
| **风格 Style** | 工笔(45)、写意(52)、兼工带写(28)、白描(16)、没骨(12) |

#### 6.1.3 作品卡片（ArtworkCard）

每张卡片统一图片高度（`h-48 = 192px`），结构从上到下：

1. **图片区**：`object-cover` 填充；左上角「作品类型」黑底白字标签；右上角 Featured 铂金标签（如有）；hover 显示「Open Workspace →」覆盖层
2. **信息区**：作品英文全称（截断）+ 作者 | 朝代（年代）；标签群（最多显示 2 个）；分隔线；浏览数 + 学者头像组 + 收藏图标

#### 6.1.4 Upload Artwork 弹窗

点击右上角 **Upload Artwork**（铂金色底）按钮，弹出上传对话框：

| 字段 | 类型 | 说明 |
|------|------|------|
| **Image** | 图片上传区 | 支持点击选择或拖放；预览已选图片；支持 PNG/JPG/TIFF，最大 50MB |
| **Artwork Title** | 文本输入 | 作品英文或中文名称 |
| **Artist** | 文本输入 | 作者姓名 |
| **Dynasty** | 下拉选择 | 从标准朝代列表选择（魏晋南北朝至近现代） |
| **Medium** | 文本输入 | 媒材，如「Ink on silk」 |
| **Collection** | 文本输入 | 收藏机构或个人 |
| **Location** | 文本输入 | 物理位置或外部 URI |

弹窗底部操作：**Cancel**（描边按钮）| **Upload Artwork**（铂金 `#D0BB95` 底色）

---

### 6.2 DAIE Workspace（鉴赏推理工作台）

Workspace 是系统的**核心操作界面**，承载所有推理交互。

#### 6.2.1 整体布局

```
┌─────────────────────────────────────────────────────────────────┐
│  TopNav                                                          │
├──────────────────────────────────────────┬──────────────────────┤
│  左栏（ArtworkCanvas + EvidencePool）    │  右栏（DAIEPanel）   │
│  可水平 resize（ResizeHandle）           │  可水平 resize       │
│                                          │                      │
│  ┌────────────────────────────────────┐  │  ┌────────────────┐  │
│  │  ARTWORK 标题栏（40px）            │  │  │  DAIE 标题栏   │  │
│  │  ← [作品名] | 作者 | 朝代    工具栏│  │  │  [Run DAIE ▶] │  │
│  ├────────────────────────────────────┤  │  ├────────────────┤  │
│  │  ArtworkCanvas（画布主视口）        │  │  │  D Stage 折叠  │  │
│  │  - 图像缩放/平移                   │  │  │  A Stage 折叠  │  │
│  │  - 证据 bbox 叠加框                │  │  │  Iₙ Stage 折叠 │  │
│  │  - 实体追踪标签                    │  │  │  Iₐ Stage 折叠 │  │
│  ├────────────────────────────────────┤  │  │  E Stage 折叠  │  │
│  │  手卷缩略图条（Handscroll模式）     │  │  └────────────────┘  │
│  ├────────────────────────────────────┤  │                      │
│  │  EVIDENCE POOL 标题栏（折叠/展开） │  │                      │
│  │  L1 / L2 / Text / KG Tab          │  │                      │
│  └────────────────────────────────────┘  │                      │
└──────────────────────────────────────────┴──────────────────────┘
```

#### 6.2.2 画布工具栏（ARTWORK 标题栏右端）

工具横向排列于标题行右侧，通过铂金竖线分组：

```
[Zoom Tool] [Pan Tool]  |  [Zoom In] [Zoom Out] [Reset]  |  [Highlight]  100%
```

| 工具 | 功能 | 激活态颜色 |
|------|------|-----------|
| Zoom Tool（放大镜） | 切换为缩放模式，滚轮缩放图像 | 青金石蓝 `#1D5FA4` |
| Pan Tool（手型） | 切换为平移模式，拖拽移动图像 | 青金石蓝 `#1D5FA4` |
| Zoom In | 放大 25% | - |
| Zoom Out | 缩小 25% | - |
| Reset | 重置为 100% 居中 | - |
| Highlight（高亮笔） | 开启/关闭证据 bbox 叠加框 | 青金石蓝 `#1D5FA4` |
| 缩放百分比 | 当前缩放比例显示（不可交互） | 铂金米色底 |

#### 6.2.3 画布视图模式

| 模式 | 触发条件 | 特性 |
|------|---------|------|
| `single` | 作品类型为单幅 | 完整图像显示于画布 |
| `handscroll` | 作品类型为手卷，且有多段 | 底部出现分段缩略图条，可逐段切换；进度条指示当前位置 |

**手卷分段导航条**（底部 Thumbnail Strip）：
- 分段进度条（青金石蓝填充动画）
- 上/下段按钮
- 各段缩略图（`h-12 w-[72px]`，选中态铂金边框 + 缩放效果）
- **Track Entities** 切换按钮：开启后在画布中显示实体追踪标签（如「Han Xizai」「Pipa Player」等）

#### 6.2.4 证据叠加层（Evidence Overlays）

当某个 `EvidenceChip` 被选中或高亮模式开启时，在画布图像上显示 bbox 矩形框：

| 状态 | 边框颜色 | 背景 | 阴影 |
|------|---------|------|------|
| 选中证据 | 朱砂红 `#C0392B` | `#C0392B/15` | 朱砂红辉光 |
| 高亮未选中 | 青金石蓝 `#1D5FA4/70` | `#1D5FA4/8` | - |

矩形框左上角显示浮动标签（层级：字段路径：标签（置信度%））。

#### 6.2.5 DAIEPanel（推理面板）

右侧 DAIEPanel 采用可折叠 SectionAccordion 布局，每个 Stage 对应一个折叠区：

- **Section 标题行**：「D | Describe」等阶段标识 + 状态胶囊（灰色小圆角，显示声明数量或状态注释）+ 折叠箭头
- **D Stage 展开区**：Who/Where/What 声明列表，每条声明附证据引用徽章
- **A Stage 展开区**：Composition/Brush & Ink/Color 分析声明
- **Iₙ Stage 展开区**：叙事母题候选卡片，含 TopK 排名条形图、KG 命中数、触发规则标签、文献溯源链接；用户可点击切换选中候选（触发 E 阶段重算）
- **Iₐ Stage 展开区**：四个意境槽位及其候选列表
- **E Stage 展开区**：鉴定结论字段列表，含置信度进度条与 Insufficient Evidence 警示

---

### 6.3 Evidence Pool（证据池）

证据池是 DAIE 推理的**原材料仓库**，位于 Workspace 左栏下方，可上下折叠。

#### 6.3.1 四个 Tab

| Tab | 内容 | 证据来源 |
|-----|------|---------|
| **L1 Evidence** | 内容层视觉观察证据，按 fieldPath 分组（Figure.Identity / Figure.Costume / Figure.Pose / Figure.Expression / Environment / Landscape） | 视觉模型自动提取 |
| **L2 Evidence** | 形式层技法分析证据（Composition / Technique.Brushwork / Technique.Color） | 视觉模型自动提取 |
| **Textual Sources** | 历史文献来源（诗、目录、题跋、学术论著），含相关度分数与 KG 节点链接 | KG 图谱检索 |
| **KG Neighbors** | 知识图谱邻居节点（相似作品、相关文段、图像模式），含余弦相似度分数 | 向量检索 + 图遍历 |

#### 6.3.2 证据来源徽章（Source Badge）

| 来源代码 | 标签 | 颜色语义 |
|---------|------|---------|
| `auto` | AUTO | 青金石蓝（AI 自动） |
| `human` | HUMAN | 石绿（人工确认） |
| `kg` | KG | 紫色（知识图谱） |
| `rule` | RULE | 琥珀（规则触发） |

#### 6.3.3 证据芯片（EvidenceChip）交互

- **单击芯片**：选中该证据 → 画布上对应 bbox 高亮（朱砂红框）；DAIEPanel 中引用该证据的声明联动高亮
- **再次单击**：取消选中
- **Search KG 按钮**（铂金 `#D0BB95` 底）：触发对当前作品 KG 节点的扩展搜索

---

### 6.4 CTP Ontology Browser（本体浏览器）

独立于 Workspace 的本体知识浏览页面，提供三层本体结构的可视化探索：

- **层选择器**：L1 内容层 / L2 形式层 / L3 阐释层 Tab 切换
- **类别列表**：每层的顶级类别（如 L1-Figure、L1-Landscape、L1-Environment）
- **子类别展开**：点击类别展开子类别与受控词汇
- **词汇检索**：全文搜索本体词汇
- **KG 节点跳转**：点击词汇可跳转至对应 KG 节点的详情页

---

## 7. 证据池架构

### 7.1 EvidenceChip 数据结构

```typescript
interface EvidenceChip {
  id: string;
  layer: 'L1' | 'L2';
  fieldPath: string;       // 本体路径，如 "Figure.Identity"、"Technique.Brushwork"
  label: string;           // 人可读标签
  confidence: number;      // 置信度 0-1
  source: 'auto' | 'human' | 'kg' | 'rule';
  usedByClaimsCount: number; // 被多少条 DAIE 声明引用
  bbox?: { x: number; y: number; w: number; h: number }; // 图像区域百分比坐标
  regionRef?: string;      // "<segId>:<x>,<y>,<w>,<h>"
  segmentId?: string;      // 关联的手卷分段 ID
  description: string;     // 详细描述（用于工具提示）
}
```

### 7.2 证据与 DAIE 声明的关联关系

```
EvidenceChip (L1/L2)
    │
    ├─── evidenceIds ──► DBullet (D Stage 声明)
    ├─── evidenceIds ──► ABullet (A Stage 声明)
    ├─── evidenceIds ──► IMotifCandidate (Iₙ Stage 候选)
    ├─── evidenceIds ──► IAtmosphereCandidate (Iₐ Stage 候选)
    └─── evidenceIds ──► EField (E Stage 鉴定结论)
```

证据 chip 被高亮/选中时，所有引用该证据的声明和候选项在 DAIEPanel 中同步高亮，形成**全链路可追溯**的证据链。

---

## 8. API 接口设计

系统后端为微服务架构，前端通过统一 API Gateway 访问，采用 Bearer Token 鉴权。

### 8.1 接口总览

| 接口 | 方法 | 路径 | 功能 |
|------|------|------|------|
| 提取候选证据 | POST | `/api/work/:workId/extractCandidates?seg=<segId>` | 触发视觉模型 + KG 检索，返回 L1/L2 证据候选 |
| 检索上下文 | POST | `/api/work/:workId/retrieve?stage=<stage>&seg=<segId>` | 图遍历 + 向量检索，返回文献与 KG 邻居 |
| 执行 DAIE | POST | `/api/work/:workId/runDAIE?seg=<segId>` | 完整 DAIE 推理流水线，返回 DAIEReport |
| 更新候选选择 | POST | `/api/claim/:claimId/selectCandidate` | 用户选择 Iₙ 候选，触发 E 阶段重算 |
| 提交反馈 | POST | `/api/feedback` | 提交学者修正/确认/建议 |

### 8.2 DAIE 推理流水线调用序列

```
用户点击 [Run DAIE ▶]
    │
    ├─ 1. POST /extractCandidates  → DAIERunState: "extracting"
    │      返回 L1Evidence[], L2Evidence[]
    │      → DAIERunState: "candidates_ready"
    │
    ├─ 2. POST /retrieve           → DAIERunState: "retrieving"
    │      返回 neighbors[], textSources[], cooccurrenceStats[]
    │
    └─ 3. POST /runDAIE            → DAIERunState: "running_DAIE"
           返回 DAIEReport
           → DAIERunState: "report_ready"
```

### 8.3 主要响应数据结构

#### DAIEReport（完整推理报告）

```typescript
interface DAIEReport {
  workId: string;
  seg: string;
  timestamp: string;   // ISO 8601
  D: { bullets: ClaimBullet[] };
  A: { bullets: ClaimBullet[] };
  I_n: {
    claims: NarrativeClaim[];
    selectedIndex: number;
  };
  I_a: {
    claimsBySlot: Record<string, AtmosphereCandidate[]>;
    slots: AtmosphereSlot[];
  };
  E: { claims: EvaluationClaim[] };
}
```

---

## 9. 图数据库模式（Neo4j）

### 9.1 节点类型

| 节点标签 | 主要属性 | 说明 |
|---------|---------|------|
| `:Work` | `workId, title, dynasty?, type` | 作品主节点 |
| `:Segment` | `segId, order, workId` | 手卷分段或单幅作品主段 |
| `:L1Item` | `fieldPath, label` | L1 内容层本体词汇实例 |
| `:L2Item` | `fieldPath, label` | L2 形式层本体词汇实例 |
| `:L3Item` | `branch, slot, label` | L3 阐释层候选（Narrative/Atmosphere/Context） |
| `:TextSource` | `title, sourceType, uri?` | 文献来源节点 |
| `:Rule` | `ruleId, description` | 推理规则节点 |

### 9.2 关系类型

| 关系 | 起点 → 终点 | 属性 | 语义 |
|------|-----------|------|------|
| `HAS_SEGMENT` | Work → Segment | - | 作品含有分段 |
| `HAS_L1` | Segment → L1Item | `confidence, regionRef?` | 分段包含 L1 证据 |
| `HAS_L2` | Segment → L2Item | `confidence, regionRef?` | 分段包含 L2 证据 |
| `SUPPORTED_BY` | L3Item → L1Item/L2Item | - | 阐释结论被证据支撑 |
| `GROUNDED_IN` | L3Item → TextSource | - | 阐释结论有文献依据 |
| `TRIGGERS` | Rule → L3Item | - | 规则触发某 L3 候选 |
| `USES` | Rule → L1Item/L2Item | - | 规则使用特定证据特征 |
| `SIMILAR_TO` | Segment → Segment | `score` | 图像相似（KNN，可选） |

### 9.3 向量数据库索引

| 索引名称 | 向量来源 | 用途 |
|---------|---------|------|
| `segment_embedding` | 图像/patch 嵌入（每个 Segment） | 图像相似度检索 |
| `evidence_embedding` | L1/L2 描述文本嵌入 | 证据语义匹配 |
| `textsource_embedding` | 文献内容文本嵌入 | 文献相关度检索 |

---

## 10. 系统状态机

DAIE 推理过程由前端状态机（`DAIERunState`）精确管理：

```
idle
  │ 点击 [Run DAIE]
  ▼
extracting          ← POST /extractCandidates 进行中
  │ 成功
  ▼
candidates_ready    ← L1/L2 证据已填充至 Evidence Pool
  │ 自动进入
  ▼
retrieving          ← POST /retrieve 进行中
  │ 成功
  ▼
running_DAIE        ← POST /runDAIE 进行中
  │ 成功
  ▼
report_ready        ← DAIEReport 完整呈现
  │ 用户浏览
  ▼
inspecting          ← 用户正在查看/选择候选
  │ 用户点击编辑
  ▼
editing             ← 用户正在修改某条声明
  │ 用户提交修改
  ▼
resubmitting        ← POST /runDAIE（带修改上下文）重算

错误分支（可从任意活跃状态进入）：
  retrieval_failed      ← 网络/Neo4j 查询错误
  insufficient_evidence ← 证据数量低于最低阈值
  low_confidence        ← 检索后 Top-1 置信度 < 0.50
```

---

## 11. 用户操作流程

### 11.1 标准鉴赏流程

```
1. 登录系统（/login）
   └─ Bearer Token 颁发，记录学者身份

2. 画廊浏览（/gallery）
   ├─ 按朝代/主题/风格筛选
   ├─ 搜索作品名称或作者
   └─ 点击卡片 → 进入 Workspace

3. 准备阶段（Workspace 初始化）
   ├─ 确认作品信息（标题、作者、朝代、材质）
   ├─ 选择查看模式（单幅 / 手卷分段）
   └─ 手动浏览图像（缩放、平移、高亮工具）

4. 证据提取与推理（DAIE 执行）
   ├─ 点击 [Run DAIE ▶]
   ├─ 等待 extractCandidates（L1/L2 证据自动填充 Evidence Pool）
   ├─ 等待 retrieve（文献与 KG 邻居填充）
   └─ 等待 runDAIE（DAIEReport 生成，DAIEPanel 填充）

5. 审查推理结果
   ├─ 逐阶段展开 DAIEPanel（D→A→Iₙ→Iₐ→E）
   ├─ 点击证据 Chip → 画布高亮对应区域，验证视觉锚点
   ├─ 在 Iₙ Stage 选择/更换叙事母题候选 → E 阶段自动重算
   └─ 检查 E Stage 中的 Insufficient Evidence 警示

6. 学者干预与反馈
   ├─ 确认（confirm）或移除（remove）证据
   ├─ 驳斥（reject）某条声明并添加注释
   ├─ 建议新规则（suggest_rule）
   └─ 提交 → 进入 Scholar Review Queue

7. 导出报告（可选）
   └─ 下载 DAIEReport（JSON / PDF）
```

### 11.2 手卷分段鉴赏流程

1. 在 Gallery 选择手卷作品（类型为 `Handscroll`）
2. Workspace 自动切换至 `handscroll` 模式，底部显示分段缩略图条
3. 通过缩略图/前后按钮切换当前活跃分段（`currentSegmentIndex`）
4. 每个分段独立执行 DAIE 推理（`seg` 参数随段变化）
5. 开启 **Track Entities** 追踪跨段人物（彩色标签显示实体身份）
6. 各段推理结果汇总，形成完整手卷叙事解读

---

## 12. 反馈与人机协同机制

CTP-Sight 的核心设计哲学是**人机协同**：AI 提供可解释的候选推断，学者进行审查、修正与知识贡献，形成持续迭代的知识积累循环。

### 12.1 反馈动作类型

| 动作类型 | 触发场景 | 后端处理 |
|---------|---------|---------|
| `confirm_evidence` | 学者确认某 AI 提取的证据为正确 | 提升该 L1/L2Item 的 confidence 权重 |
| `remove_evidence` | 学者认为某证据为误识别 | 从当前 Segment 的 evidence 列表移除 |
| `reject_claim` | 驳斥某条 DAIE 声明（附注释） | 触发重新推理；记录否定案例 |
| `approve_claim` | 确认某条声明正确 | 强化该推理路径的规则权重 |
| `suggest_rule` | 学者发现新的特征-母题关联规律 | 创建待审核 `:Rule` 候选节点 |
| `flag_low_confidence` | 标记系统置信度偏高但实际不确定的结论 | 调整阈值参数 |

### 12.2 Scholar Review Queue

所有反馈进入 `/review` 页面的审核队列，由高级鉴定专家批准：
- 批准的规则建议 → 自动添加为 `:Rule` 节点进入 KG
- 批准的证据确认 → 对应 `source` 字段从 `auto` 升级为 `human`
- 积累的反馈数据形成持续学习的训练集

---

## 13. 技术栈

### 13.1 前端

| 类别 | 技术选型 | 版本 / 说明 |
|------|---------|-----------|
| 框架 | React | 18.x，函数组件 + Hooks |
| 语言 | TypeScript | 严格模式 |
| 样式 | Tailwind CSS | v4.0，配合 `theme.css` 自定义 Token |
| 路由 | react-router | Data Mode（`createBrowserRouter`），非 react-router-dom |
| 动画 | motion/react | `import { motion } from 'motion/react'` |
| 图标 | lucide-react | 统一图标库 |
| 组件库 | Radix UI | 无障碍基础组件 |
| 布局辅助 | clsx | 条件类名合并 |
| 构建工具 | Vite | 快速热更新 + figma:asset 虚拟模块支持 |

### 13.2 后端（目标架构）

| 类别 | 技术选型 | 说明 |
|------|---------|------|
| 图数据库 | Neo4j | 知识图谱主存储；Cypher 查询 |
| 向量数据库 | Pinecone / Weaviate | 图像/文本 embedding 检索（Graph-RAG） |
| API 网关 | REST (JSON) | Bearer Token 鉴权 |
| 视觉模型 | 自定义 CNN / ViT | patch embedding 提取，L1/L2 候选识别 |
| 推理引擎 | 自定义 DAIE Orchestrator | 串联 D/A/Iₙ/Iₐ/E 五阶段管道 |

### 13.3 前端目录结构

```
src/app/
├── App.tsx               ← RouterProvider 入口
├── routes.tsx            ← createBrowserRouter 路由配置
├── api/
│   ├── types.ts          ← 后端 API 类型定义（唯一真实来源）
│   └── mockApi.ts        ← 开发期 Mock API 实现
├── data/
│   ├── wsTypes.ts        ← Workspace 运行时类型（re-export api/types）
│   ├── wsData.ts         ← Mock WorkspaceData 数据
│   ├── ontologyData.ts   ← CTP 三层本体完整数据
│   └── mock.ts           ← 其他 Mock 数据
├── pages/
│   ├── Gallery.tsx       ← 作品画廊页
│   ├── Workspace.tsx     ← DAIE 工作台页
│   ├── KGBrowser.tsx     ← 本体/KG 浏览页
│   ├── Login.tsx         ← 登录页
│   └── Review.tsx        ← 学者审核页
├── components/
│   ├── TopNav.tsx        ← 全局顶部导航
│   └── workspace/
│       ├── ArtworkCanvas.tsx      ← 画布主视口
│       ├── DAIEPanel.tsx          ← DAIE 推理面板
│       ├── EvidencePool.tsx       ← 证据池
│       ├── EvidenceChipBadge.tsx  ← 证据芯片徽章
│       ├── WorkspaceHeader.tsx    ← 工作台顶部栏
│       ├── StateBar.tsx           ← 状态机状态条
│       ├── RetrievalSettingsModal.tsx ← 检索设置弹窗
│       ├── DevSpecModal.tsx       ← 开发规格弹窗
│       ├── ResizeHandle.tsx       ← 拖拽调整大小手柄
│       └── ToastStack.tsx         ← 消息通知堆栈
└── styles/
    ├── theme.css          ← 自定义 CSS Token
    └── fonts.css          ← 字体导入（Palatino Linotype / Noto Serif SC）
```

---

*文档由 CTP-Sight 研究组编写 · © 2026 · 保留所有权利*

*DAIE Framework for Chinese Traditional Painting Connoisseurship*
