# PXID WordPress 官网 — Figma 设计框架规划

> 基于 www.pxid.com 现有官网 + 本地项目文件内容整理，面向 WordPress CMS 落地

---

## 一、信息架构 (Sitemap)

```
PXID 官网
├── 首页 (Home)
├── 产品中心 (Products)
│   ├── E-Bikes 电动自行车
│   │   ├── MANTIS P6 (胖胎 · 750W/1200W · UL 2849)
│   │   ├── PXID-P5 (全地形 · 胖胎 · 智能APP)
│   │   ├── LIGHT-P4 (轻量城市)
│   │   ├── LIGHT-P2 (轻量城市 · 250W)
│   │   └── VOLCON (折叠)
│   ├── E-Motorcycles 电动摩托车
│   │   ├── MOTA-Z3 (高性能 · 双电机 · 红点奖)
│   │   ├── PX-4 (城市 · 2000W · 80km/h)
│   │   ├── MOTA-Z1 (越野)
│   │   └── M2 (电动摩托)
│   ├── E-Scooters 电动滑板车
│   │   ├── BESTRIDE F1 (座驾式 · 500W)
│   │   ├── BESTRIDE PRO F2
│   │   ├── BESTRIDE PRO W2
│   │   ├── URBAN P3 (舒适 · GPS)
│   │   └── URBAN P1 (轻量)
│   └── ODM Electric Moped (电动助力车)
├── ODM 服务 (ODM Services)
│   ├── 01 产品设计 (Product Design)
│   ├── 02 结构设计 (Structural Design)
│   ├── 03 电控系统设计 (Electrical Control System)
│   ├── 04 工程原型开发 (Prototype Development)
│   ├── 05 模具设计制造 (Mold Design & Fabrication)
│   ├── 06 车架制造 (Frame Manufacturing)
│   ├── 07 涂装线 (Paint & Coating)
│   ├── 08 测试质检 (Testing & Quality)
│   └── 09 量产 (Mass Production)
├── 新闻动态 (News / Blog)
│   ├── 行业洞察 (Industry Insight)
│   ├── 展会新闻 (Exhibition News)
│   ├── 获奖资讯 (Award-winning News)
│   ├── 新品发布 (New Product)
│   └── 公司动态 (Events About PXID)
├── 关于我们 (About Us)
│   ├── 公司简介
│   ├── 工厂介绍
│   ├── 发展历程 (Timeline 2013-2026)
│   ├── 资质认证 (Certifications)
│   ├── 荣誉奖项 (Awards)
│   └── 全球布局 (Global Footprint)
├── 联系我们 / 获取报价 (Get Quote)
│   ├── 报价表单 (Quote Form)
│   ├── 联系方式 (Contact Info)
│   └── 工厂参观预约 (Factory Tour)
└── 页脚 (Footer)
    ├── 快速链接
    ├── 产品分类
    ├── 联系方式
    ├── 社交媒体
    └── 合规信息
```

---

## 二、全局组件 (Global Components)

### 2.1 导航栏 (Navbar)
- **布局**: 固定顶部，Logo 左侧 + 导航链接 + CTA 按钮
- **Logo**: PXID 品牌图标 + "PXID" 文字 + "OEM/ODM Manufacturer" 副标题
- **导航项**: Home / Products (下拉) / ODM Services / News / About Us / **Get Quote** (CTA按钮高亮)
- **Products 下拉菜单**: 三列卡片式
  - E-Bikes 列 (MANTIS P6, P5, LIGHT-P4, LIGHT-P2, VOLCON)
  - E-Motorcycles 列 (MOTA-Z3, PX-4, MOTA-Z1, M2)
  - E-Scooters 列 (BESTRIDE F1, PRO F2, PRO W2, URBAN P3, URBAN P1)
- **辅助功能**: 语言切换 (EN/中文) / 配色切换 (蓝/绿)
- **移动端**: 汉堡菜单 → 全屏面板 → 图标列表
- **滚动行为**: 滚动后 Navbar 背景加深 + 收窄高度

### 2.2 页脚 (Footer)
- **四列布局**:
  - 品牌区: Logo + 公司简介
  - 快速链接: Home / Products / ODM / About / News / Contact
  - 产品分类: E-Bikes / E-Motorcycles / E-Scooters / ODM Solutions
  - 联系方式: Email / Phone / WhatsApp / 微信公众号 / 阿里巴巴国际站
- **底部栏**: 版权信息 + 认证标识 (UL / EN / CE / ISO)

### 2.3 浮动元素
- **WhatsApp 浮动按钮**: 右下角固定
- **返回顶部按钮**: 右下角
- **移动端底部 CTA**: "Get a Quote" 固定底栏

---

## 三、页面框架详细设计

---

### 3.1 首页 (Home)

> 目标: 建立信任 + 展示能力 + 引导转化

| 区块 | 内容 | Figma 框架 |
|------|------|-----------|
| **Hero** | 全屏视频背景 + 品牌 Badge + 主标题 + 副标题 + 双CTA | `1440 x 900` 全宽视频区 |
| **Trust Strip** | 13+年经验 / 40+工程师 / 200+专利 / 200K+产能 / ISO / CE-UL | 水平滚动数据条 |
| **合作品牌** | YADI 雅迪 / AIMA 爱玛 / HIMIWAY / ONEBOT / FREEMILE / WHEELS | 6宫格 Logo 墙 |
| **市场认证** | 欧洲(CE/EN15194/RoHS) + 北美(UL/FCC/CPSC) + 亚太(PSE/CCC/ISO/CB) | 分区卡片式 |
| **核心优势** | 研发(40+人/200+专利) / 自主模具(100%) / 量产(200K+/MES) | 3列大卡片 |
| **产品系列** | E-Bikes / E-Motorcycles / E-Scooters 三大品类 | 3列图文卡片 |
| **明星产品** | MANTIS P6 / MOTA-Z3 / P5 / PX-4 / BESTRIDE F1 横向滚动 | 横向滚动卡片 |
| **工厂实景** | 视频 + 数据(200K+产能/48质检点) + 图文描述 | 视频块 + 展开详情 |
| **制造能力** | 自主研发 / 全自主模具 / T4T6热处理 / 涂装线 / MES品质 / 无反倾销税 | 6宫格图标卡 |
| **研发流程** | 9步流程: 设计→结构→电控→原型→模具→车架→涂装→测试→量产 | 步骤连线图 |
| **合作模式** | OEM制造(50台起) / ODM方案(100台起) / 联合开发 | 3列服务卡片 + MOQ标签 |
| **FAQ** | 6个常见问题手风琴 | 手风琴列表 |
| **全球认可** | Red Dot / iF / G-MARK / Golden Pin / Red Star + 数据 | 奖项卡片 + 统计条 |
| **全球布局** | 深圳(总部) / 淮安(制造) / 汉堡 / 洛杉矶 / 浦那 / 新加坡 | 地图标注式 |
| **底部CTA** | "24小时获取报价" + 按钮 | 全宽深色CTA块 |

**Figma 页面建议**: 首页内容较多，建议在 Figma 中分为 2-3 个 Frame 拼接，每段标注清楚区块名称。总高度约 8000-10000px。

---

### 3.2 产品中心 (Products Listing)

> 目标: 快速找到目标产品 + 品类导航

| 区块 | 内容 | Figma 框架 |
|------|------|-----------|
| **Hero** | 视频背景 + "13 Products · 3 Categories" + 主标题 | 标准Hero |
| **数据条** | 13+产品 / 200+专利 / 200K+产能 / 13年经验 | 水平数据条 |
| **品类导航** | All Products / E-Bikes / E-Motorcycles / E-Scooters 筛选Tab | 粘性Tab栏 |
| **产品网格** | 13款产品卡片 (图片 + 名称 + 规格摘要 + CTA) | 响应式网格 3-4列 |
| **底部CTA** | "Can't find what you need? Custom ODM →" | CTA条 |

**产品卡片设计规范**:
- 图片: 400x260 或 4:3 比例，产品主图
- 信息层: 产品名称 + 核心规格 (如 "750W/1200W · UL 2849")
- 操作: "View Details →" 链接
- Hover: 图片微缩放 + 遮罩 + "View Details" 按钮显现

---

### 3.3 产品详情页 (Product Detail)

> 目标: 展示产品细节 + 激发询盘

适用于所有13款产品，以下为通用模板：

| 区块 | 内容 | Figma 框架 |
|------|------|-----------|
| **产品Hero** | 大图/视频 + 产品名称 + 核心卖点Badge + CTA | 全宽大图区 |
| **规格参数** | 电机功率 / 电池 / 续航 / 速度 / 认证 等 | 双列规格表 |
| **产品画廊** | 10-20张产品图 (多角度/细节/使用场景) | 缩略图 + 主图灯箱 |
| **核心卖点** | 3-5个产品特色图文说明 | 图文交替布局 |
| **使用场景** | 城市 / 越野 / 商用等场景图 | 场景卡片 |
| **相关产品** | 同品类推荐 2-4款 | 横向滚动卡片 |
| **底部CTA** | "Request a Quote for This Product" + 表单 | CTA + 联系方式 |

---

### 3.4 ODM 服务 (ODM Services)

> 目标: 展示全流程能力 + 建立专业信任

| 区块 | 内容 | Figma 框架 |
|------|------|-----------|
| **Hero** | 视频背景 + "One-Stop ODM Services" + 描述 | 标准Hero |
| **服务总览** | 9步服务流程横向Tab/卡片导航 | 步骤导航条 |
| **服务详情** | 每个服务的图文详细说明 (草图/3D/CMF/模具/涂装等) | 长图文内容区 |
| **国际奖项** | Red Dot / iF / G-MARK 等获奖作品展示 | 奖项墙 |
| **专利展示** | 专利证书/技术专利说明 | 图文网格 |
| **合作案例** | 合作品牌产品展示 | 案例画廊 |
| **底部CTA** | "Start Your ODM Project" + 联系表单 | CTA块 |

---

### 3.5 新闻动态 (News / Blog)

> 目标: SEO + 行业权威 + 品牌曝光

| 区块 | 内容 | Figma 框架 |
|------|------|-----------|
| **Hero** | 简短Hero + "Electric Mobility Industry Insights" | 半高Hero |
| **分类筛选** | 全部 / 行业洞察 / 展会新闻 / 获奖资讯 / 新品 / 公司动态 | Tab筛选 |
| **文章列表** | 缩略图 + 标题 + 日期 + 摘要 + 分类Tag | 列表/网格布局 |
| **分页** | 1 2 3 ... Next | 标准分页 |

**新闻详情页**:
| 区块 | 内容 |
|------|------|
| 文章头 | 标题 / 日期 / 分类 / 作者 |
| 正文 | 富文本图文混排 |
| 侧边栏 | 最新文章 / 相关文章 / 分类 |
| 底部CTA | 联系我们 |

---

### 3.6 关于我们 (About Us)

> 目标: 建立企业信任 + 展示规模

| 区块 | 内容 | Figma 框架 |
|------|------|-----------|
| **Hero** | 工厂视频 + "Since 2013" + 公司简介 | 标准Hero |
| **数据条** | 13+年 / 200+专利 / 25000m² / 30+国家 | 水平数据条 |
| **工厂介绍** | 25000m²工厂描述 + 设备/产线/产能 | 图文块 |
| **发展历程** | 时间轴 2013-2026 (14个节点) | 垂直时间轴 |
| **资质认证** | UL/CE/EN/ISO/PSE/CCC 等证书 | 认证网格 |
| **荣誉奖项** | Red Dot / iF / G-MARK / Golden Pin / Red Star | 奖项展示 |
| **全球布局** | 深圳/淮安/汉堡/洛杉矶/浦那/新加坡 | 地图+节点 |
| **底部CTA** | "Visit Our Factory" / "Get a Quote" | 双CTA |

---

### 3.7 获取报价 (Get Quote / Contact)

> 目标: 转化询盘 + 降低联系门槛

| 区块 | 内容 | Figma 框架 |
|------|------|-----------|
| **Hero** | 简短标题 + "24小时获取报价" | 半高Hero |
| **表单** | 姓名 / 邮箱 / 电话 / 公司 / 产品兴趣 / 预计数量 / 留言 | 多列表单 |
| **联系信息** | Email / Phone / WhatsApp / 地址 | 联系卡片 |
| **FAQ** | 询盘相关FAQ | 手风琴 |

---

## 四、设计规范建议 (Design System for Figma)

### 4.1 配色方案
| 角色 | 色值 | 用途 |
|------|------|------|
| **主色 (品牌蓝)** | `#0052CC` 或 `#1E40AF` | 按钮、链接、强调 |
| **主色备选 (品牌绿)** | `#059669` | 配色切换方案 |
| **深色背景** | `#0A1A2F` | Hero区、Footer |
| **中性灰背景** | `#F8FAFC` | 区块交替背景 |
| **正文文字** | `#1A1A2E` | 标题 |
| **次要文字** | `#6B7280` | 描述文字 |
| **白色** | `#FFFFFF` | 卡片背景 |

### 4.2 字体
| 用途 | 字体 | 字重 |
|------|------|------|
| 英文主字体 | Inter | 400/500/600/700/800/900 |
| 中文 (WordPress端) | 思源黑体 / 阿里巴巴普惠体 | 同上 |
| 数据数字 | Inter / DIN Pro | 700-900 |

### 4.3 间距系统
- 基础单位: `8px`
- 区块间距: `80px - 120px`
- 卡片间距: `24px - 32px`
- 容器宽度: `1200px` (最大)
- 圆角: `8px` (卡片) / `12px` (按钮) / `16px` (大卡片)

### 4.4 Figma Frame 尺寸建议
| 页面 | Frame 宽度 | Frame 高度 |
|------|-----------|-----------|
| Desktop 视图 | `1440px` | 按内容自动 |
| Tablet 视图 | `768px` | 按内容自动 |
| Mobile 视图 | `375px` | 按内容自动 |
| 组件库 Page | `1440px` | N/A |

---

## 五、WordPress 技术映射

| Figma 组件 | WordPress 实现 |
|-----------|---------------|
| Hero 区块 | ACF Hero Field Group (视频/标题/副标题/CTA) |
| Trust Strip | ACF Repeater (数字+标签) |
| 产品卡片网格 | Custom Post Type `product` + ACF Fields |
| 品类筛选 | Custom Taxonomy `product_category` |
| ODM 服务流程 | ACF Flexible Content (9步模块) |
| 新闻列表 | Custom Post Type `news` + Categories |
| 时间轴 | ACF Repeater (年份+事件+图片) |
| FAQ 手风琴 | ACF Repeater (问题+答案) |
| 全球布局地图 | ACF Repeater (城市+角色+坐标) |
| 联系表单 | WPForms / Contact Form 7 / Gravity Forms |
| 多语言 | WPML / Polylang (EN + 中文) |

---

## 六、Figma 文件结构建议

```
PXID Official Website (Figma)
├── 📄 Cover
├── 📄 Design System
│   ├── Colors
│   ├── Typography
│   ├── Spacing & Grid
│   ├── Buttons & Tags
│   ├── Cards (Product / Service / Award / Cert)
│   ├── Navbar & Footer
│   ├── Hero Pattern
│   ├── FAQ Accordion
│   ├── Trust Strip
│   ├── Process Timeline
│   └── Form Elements
├── 📄 Home (Desktop)
├── 📄 Home (Mobile)
├── 📄 Products Listing
├── 📄 Product Detail (Template)
├── 📄 ODM Services
├── 📄 News Listing
├── 📄 News Detail (Template)
├── 📄 About Us
├── 📄 Get Quote / Contact
└── 📄 WordPress Components Map
```

---

## 七、设计要点提醒

1. **B2B 转化导向**: 每个 Section 结尾都应有一个 CTA (Get Quote / Learn More / Contact Us)
2. **信任感建立**: 数据可视化 (13+/40+/200+) 要醒目，认证标识要清晰
3. **产品展示优先**: 产品图片质量是核心，需要多角度 + 场景 + 细节图
4. **SEO 友好**: H1/H2/H3 层级清晰，每个页面只有一个 H1
5. **中英双语**: 所有文案和图片 alt 文本都需要考虑双语切换
6. **移动端优先**: 目标市场包含欧美和东南亚，移动端流量占比高
7. **性能考虑**: Hero 视频需要优化压缩，图片使用 WebP 格式 + Lazy Loading
8. **WordPress 可实现性**: 所有动画效果需考虑 WordPress 端可实现性 (CSS优先，减少JS依赖)

---

*文档版本: v1.0 | 基于 pxid.com + 本地项目文件分析*
