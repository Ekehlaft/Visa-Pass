# 护照办理服务系统 - SPEC.md

## 1. Concept & Vision

**护照通** —— 一款以用户为中心的国家级护照办理智能助手。设计语言融合政府服务的权威感与现代数字产品的易用性，以"安全、专业、高效、温暖"为核心理念。整体视觉呈现：深邃蓝色调传递信任与权威，辅以金色点缀强调官方与尊贵，界面清晰有序如同精心设计的政务大厅。

## 2. Design Language

### 2.1 Aesthetic Direction
**政务蓝金风格** —— 融合国家级服务的权威感与现代数字产品的简洁易用。深蓝主色调象征安全与信任，金色点缀传递官方与尊贵气质，大量留白与清晰的信息层级让复杂的办理流程变得轻松易懂。

### 2.2 Color Palette
```css
--primary: #1E3A5F;        /* 深海蓝 - 主色调，权威可信 */
--primary-light: #2D5A8E;   /* 浅蓝 - 悬停状态 */
--primary-dark: #0F1F33;    /* 深蓝 - 强调背景 */
--accent: #C9A962;          /* 皇室金 - 点缀，官方感 */
--accent-light: #E5D4A1;    /* 浅金 - 次要强调 */
--success: #10B981;          /* 翠绿 - 校验通过 */
--warning: #F59E0B;         /* 琥珀 - 提醒注意 */
--error: #EF4444;           /* 正红 - 错误提示 */
--bg-primary: #F8FAFC;      /* 主背景 - 浅灰白 */
--bg-secondary: #FFFFFF;    /* 卡片背景 */
--bg-dark: #0F172A;         /* 深色背景 */
--text-primary: #1E293B;    /* 主文字 */
--text-secondary: #64748B;  /* 次要文字 */
--text-muted: #94A3B8;      /* 占位文字 */
--border: #E2E8F0;          /* 边框色 */
```

### 2.3 Typography
- **标题字体**: `"Noto Serif SC", "Source Han Serif CN", serif` —— 宋体风格传递正式感
- **正文字体**: `"Noto Sans SC", "Source Han Sans CN", -apple-system, sans-serif` —— 清晰易读
- **数字/代码**: `"JetBrains Mono", "SF Mono", monospace` —— 身份证号、日期等

### 2.4 Spatial System
- 基础单位: 4px
- 间距层级: 4, 8, 12, 16, 24, 32, 48, 64, 96px
- 卡片圆角: 12px
- 按钮圆角: 8px
- 输入框圆角: 6px

### 2.5 Motion Philosophy
- **入场动画**: fade-up + scale，时长 400ms，ease-out
- **交互反馈**: 150ms 快速响应
- **状态转换**: 300ms 平滑过渡
- **进度指示**: 流动的金色光效，暗示流程推进
- **校验反馈**: 成功时柔和的绿色脉冲，错误时轻微的红色震动

### 2.6 Visual Assets
- **图标库**: Lucide Icons（线条风格，统一 1.5px stroke）
- **装饰元素**: 几何线条纹理、国徽元素抽象化、流动的蓝色渐变
- **插图风格**: 简约扁平，几何化人物轮廓，蓝金配色
- **国家元素**: 巧妙融入华表、天安门简化轮廓等权威符号

## 3. Layout & Structure

### 3.1 页面架构

```
┌─────────────────────────────────────────────────────────────┐
│  Header: Logo + 导航 + 进度指示器                             │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  Hero Section: 智能助手引导 + 核心价值主张                    │
│                                                             │
├─────────────────────────────────────────────────────────────┤
│  Main Content Area (根据用户选择动态切换)                     │
│  ┌─────────────────┐  ┌──────────────────────────────────┐  │
│  │                 │  │                                  │  │
│  │  功能侧边导航    │  │  主内容区                         │  │
│  │  - 信息校验     │  │  - 表单/向导/知识库               │  │
│  │  - 资料准备     │  │                                  │  │
│  │  - 表单填写     │  │                                  │  │
│  │  - 知识库       │  │                                  │  │
│  │                 │  │                                  │  │
│  └─────────────────┘  └──────────────────────────────────┘  │
├─────────────────────────────────────────────────────────────┤
│  Footer: 免责声明 + 官方链接 + 版权                           │
└─────────────────────────────────────────────────────────────┘
```

### 3.2 核心页面流程

1. **首页/引导页**: 快速入口 + 服务介绍 + 办理须知
2. **信息校验页**: 智能表单 → 实时校验 → 合规修正建议
3. **资料准备页**: 场景选择 → 材料清单 → 下载模板
4. **表单填写页**: 引导式表单 → 智能填充 → 预览导出
5. **知识库页**: 分类检索 → FAQ → 政策解读

### 3.3 Responsive Strategy
- Desktop (≥1280px): 双栏布局，侧边导航固定
- Tablet (768-1279px): 单栏，顶部 Tab 导航
- Mobile (<768px): 单栏，底部固定功能入口

## 4. Features & Interactions

### 4.1 护照申请信息智能校验系统

**输入字段**:
- 姓名（中文/拼音自动转换）
- 性别
- 出生日期
- 身份证号（18位校验）
- 户籍地址
- 居住地址
- 紧急联系人
- 职业信息
- 护照类型选择

**校验规则**:
- 身份证格式校验（行政区划+生日+顺序码+校验码）
- 年龄限制（16岁以下需监护人）
- 姓名拼音自动转换（符合 ITU-T 标准）
- 地址规范性检查（省市区街道格式）
- 手机号格式校验
- 照片规格校验提示

**交互行为**:
- 输入时实时校验（防抖 300ms）
- 错误：红色边框 + 震动 + 具体错误提示
- 警告：橙色边框 + 黄色警示图标
- 正确：绿色勾选 + 柔和脉冲动画
- 提供一键修正建议

### 4.2 全场景办理资料准备辅助

**办理场景分类**:
1. 首次申请（16岁以上本人）
2. 首次申请（未满16岁）
3. 到期换发
4. 损毁补发
5. 丢失补发
6. 加注办理（姓名、曾用名、出生地）
7. 异地办理
8. 加急办理

**材料清单智能生成**:
- 根据场景自动列出所需材料
- 支持/不支持的材料状态标注
- 材料要求详细说明（规格、份数、有效期）
- 官方表格模板下载链接
- 示例图片展示正确格式

### 4.3 官方表单智能填写与实时纠错

**表单系统**:
- 中国公民普通护照申请表 (CPT301)
- 监护人同意书（未满16岁）
- 护照加注申请表
- 异地办理补充材料声明

**智能功能**:
- 基础信息自动填充（姓名、身份证等）
- 拼音自动生成
- 日期智能格式化
- 地址编码自动匹配
- 必填项高亮提示
- 已填内容本地缓存（防丢失）

**纠错机制**:
- 填写时实时校验格式
- 提交前完整检查
- 生成问题报告及修改建议
- 支持导出 PDF 草稿供人工核对

### 4.4 护照办理知识库

**知识库结构**:
```
├── 办理政策
│   ├── 最新政策动态
│   ├── 办理条件与资格
│   ├── 费用标准
│   └── 时限说明
├── 办理流程
│   ├── 线上预约
│   ├── 现场办理
│   ├── 取证方式
│   └── 进度查询
├── 材料指南
│   ├── 基础材料清单
│   ├── 特殊材料说明
│   ├── 照片要求
│   └── 表格填写规范
├── 常见问题
│   ├── 基础类 (20+)
│   ├── 材料类 (30+)
│   ├── 流程类 (25+)
│   └── 特殊情况 (15+)
└── 官方资源
    ├── 各省市出入境大厅地址
    ├── 官方网站链接
    └── 客服热线汇总
```

**交互设计**:
- 智能搜索（支持口语化提问）
- FAQ 折叠展开
- 相关问题推荐
- 一键复制重要信息

## 5. Component Inventory

### 5.1 Header 组件
- **默认**: 深蓝背景，白色 Logo，白色导航文字
- **滚动**: 增加阴影，背景色加深
- **移动端**: 汉堡菜单，点击展开侧滑导航

### 5.2 Navigation Sidebar
- **默认**: 白色背景，蓝色图标，灰色文字
- **悬停**: 浅蓝背景，图标颜色加深
- **激活**: 左侧金色竖条，蓝色背景，蓝色文字
- **禁用**: 灰色图标和文字

### 5.3 Form Input
- **默认**: 白色背景，灰色边框，圆角 6px
- **聚焦**: 蓝色边框，轻微阴影
- **正确**: 绿色边框，右侧绿色勾选图标
- **错误**: 红色边框，右侧红色叉号，下方错误提示
- **警告**: 橙色边框，右侧橙色感叹号
- **禁用**: 灰色背景，降低透明度

### 5.4 Button 组件
- **Primary**: 深海蓝背景，白色文字，悬停变亮
- **Secondary**: 白色背景，蓝色边框和文字
- **Accent**: 皇室金背景，深色文字（用于重要操作）
- **Ghost**: 透明背景，蓝色文字，悬停浅蓝背景
- **Disabled**: 降低透明度，禁用光标
- **Loading**: 显示旋转加载器，禁止点击

### 5.5 Card 组件
- **默认**: 白色背景，轻微阴影，12px 圆角
- **悬停**: 阴影加深，轻微上移 (translateY -2px)
- **激活**: 左侧蓝色边框

### 5.6 Progress Stepper
- **已完成**: 金色圆形，金色连接线
- **进行中**: 蓝色圆形，脉冲动画，蓝色连接线
- **未完成**: 灰色圆形，灰色虚线连接线

### 5.7 Alert/Toast
- **Success**: 绿色左边框，绿色图标，浅绿背景
- **Warning**: 橙色左边框，橙色图标，浅橙背景
- **Error**: 红色左边框，红色图标，浅红背景
- **Info**: 蓝色左边框，蓝色图标，浅蓝背景

### 5.8 Knowledge Card
- **默认**: 白色背景，蓝色标题，灰色描述
- **悬停**: 轻微阴影，显示"查看详情"按钮
- **展开**: 平滑高度过渡，显示完整内容

### 5.9 Modal/Dialog
- **背景**: 半透明黑色遮罩 (rgba(0,0,0,0.5))
- **容器**: 白色背景，居中显示，最大宽度 600px
- **动画**: 淡入 + 从底部滑入

### 5.10 Tooltip
- **样式**: 深色背景 (rgba(30,58,95,0.95))，白色文字
- **动画**: 淡入 + 轻微缩放
- **位置**: 自动计算避免溢出

## 6. Technical Approach

### 6.1 技术栈
- **Framework**: Next.js 15 (App Router)
- **Language**: TypeScript 5
- **Styling**: Tailwind CSS 4
- **UI Components**: shadcn/ui (基于 Radix UI)
- **Icons**: Lucide React
- **Form Handling**: React Hook Form + Zod
- **State Management**: React Context + useReducer
- **Animation**: Framer Motion

### 6.2 项目结构
```
src/
├── app/
│   ├── layout.tsx          # 根布局
│   ├── page.tsx            # 首页
│   ├── validate/
│   │   └── page.tsx        # 信息校验页
│   ├── materials/
│   │   └── page.tsx        # 资料准备页
│   ├── form/
│   │   └── page.tsx        # 表单填写页
│   ├── knowledge/
│   │   └── page.tsx        # 知识库页
│   └── api/
│       ├── validate/
│       │   └── route.ts    # 校验API
│       ├── materials/
│       │   └── route.ts    # 材料清单API
│       └── knowledge/
│           └── route.ts    # 知识库API
├── components/
│   ├── ui/                 # shadcn/ui 组件
│   ├── layout/            # 布局组件
│   ├── validate/           # 校验相关组件
│   ├── materials/          # 材料相关组件
│   ├── form/               # 表单相关组件
│   └── knowledge/          # 知识库组件
├── lib/
│   ├── utils.ts            # 工具函数
│   ├── validators.ts       # 校验规则
│   └── knowledge-base.ts   # 知识库数据
├── hooks/
│   └── use-validation.ts   # 校验Hook
└── types/
    └── index.ts            # 类型定义
```

### 6.3 API Design

**POST /api/validate**
```typescript
// Request
{
  type: "id_card" | "name" | "phone" | "address",
  value: string,
  context?: object
}

// Response
{
  valid: boolean,
  error?: {
    code: string,
    message: string,
    suggestion?: string
  },
  corrected?: string,
  metadata?: object
}
```

**POST /api/materials**
```typescript
// Request
{
  scenario: string,
  personalInfo?: object
}

// Response
{
  scenario: string,
  materials: Array<{
    id: string,
    name: string,
    required: boolean,
    description: string,
    spec?: object,
    template?: string
  }>
}
```

**GET /api/knowledge**
```typescript
// Query
?category=string&keyword=string&limit=number

// Response
{
  items: Array<{
    id: string,
    category: string,
    title: string,
    content: string,
    tags: string[]
  }>,
  total: number
}
```

### 6.4 Data Models

**UserApplication**
```typescript
{
  id: string,
  basicInfo: {
    name: string,
    namePinyin: string,
    gender: "male" | "female",
    birthDate: string,
    idCard: string,
    nationality: "CHN",
    ethnicity?: string
  },
  address: {
    household: Address,
    residence: Address
  },
  contact: {
    phone: string,
    email?: string,
    emergencyContact: EmergencyContact
  },
  passport: {
    type: "ordinary" | "diplomatic" | "service",
    applyType: "new" | "renew" | "replace" | "lost",
    reason?: string
  },
  metadata: {
    createdAt: string,
    updatedAt: string,
    status: "draft" | "validated" | "submitted"
  }
}
```

### 6.5 Validation Rules Engine

**身份证校验算法**:
1. 长度校验 (18位)
2. 格式校验 (6+8+3+1)
3. 行政区划校验 (前6位)
4. 生日格式校验 (第7-14位)
5. 顺序码校验 (第15-17位)
6. 校验码计算 (第18位)

**姓名拼音转换规则**:
1. 姓在前，名在后
2. 姓全拼，名首字母大写
3. 多音字自动识别
4. 少数民族姓名特殊处理

### 6.6 知识库数据结构

**KnowledgeArticle**
```typescript
{
  id: string,
  category: "policy" | "process" | "materials" | "faq" | "resources",
  subcategory?: string,
  title: string,
  content: string,
  summary?: string,
  tags: string[],
  relatedIds: string[],
  officialUrl?: string,
  updatedAt: string,
  viewCount: number
}
```

## 7. Accessibility & Security

### 7.1 Accessibility
- 完整的 ARIA 标签
- 键盘导航支持
- 屏幕阅读器优化
- 足够的颜色对比度
- 焦点状态清晰可见

### 7.2 Security
- 所有用户输入经过严格校验
- XSS 防护
- CSRF 令牌
- 数据不持久化存储（仅内存）
- 隐私信息脱敏显示

### 7.3 Disclaimer
页面底部显示官方声明：
"本工具仅提供辅助信息，最终办理结果以出入境管理部门为准"
