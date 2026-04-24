# 签证通 - 智能签证办理服务系统

## 项目概述

一站式智能签证办理助手，提供签证信息校验、办理材料准备、申请表填写等全流程服务，覆盖全球热门目的地，操作便捷、安全合规。

## 技术栈

- **Framework**: Next.js 16 (App Router)
- **Core**: React 19
- **Language**: TypeScript 5
- **UI Components**: shadcn/ui (基于 Radix UI)
- **Styling**: Tailwind CSS 4
- **Package Manager**: pnpm

## 目录结构

```
/workspace/projects/
├── src/
│   ├── app/
│   │   ├── api/
│   │   │   ├── validate/route.ts    # 信息校验API
│   │   │   ├── materials/route.ts    # 材料清单API
│   │   │   └── knowledge/route.ts   # 知识库API
│   │   ├── form/page.tsx            # 申请表填写页
│   │   ├── knowledge/page.tsx       # 知识库页
│   │   ├── materials/page.tsx       # 材料准备页
│   │   ├── validate/page.tsx        # 信息校验页
│   │   ├── globals.css              # 全局样式
│   │   ├── layout.tsx               # 根布局
│   │   └── page.tsx                 # 首页
│   ├── components/
│   │   └── ui/                      # shadcn/ui组件库
│   ├── hooks/                       # 自定义Hooks
│   ├── lib/
│   │   ├── knowledge-base.ts        # 签证知识库数据
│   │   ├── materials-database.ts    # 材料清单数据
│   │   ├── utils.ts                  # 工具函数
│   │   └── validators.ts            # 校验器函数
│   └── types/
│       └── index.ts                 # TypeScript类型定义
├── .coze                           # 项目配置
├── package.json                    # 依赖管理
└── tsconfig.json                   # TypeScript配置
```

## 功能模块

### 1. 首页 (/)
- 签证服务入口导航
- 服务流程展示
- 热门目的地推荐

### 2. 信息校验 (/validate)
- 护照号码校验
- 姓名拼音校验
- 手机号码校验
- 邮箱地址校验
- 实时错误提示与智能修正

### 3. 材料准备 (/materials)
- 按签证类型和国家筛选材料清单
- 材料要求详细说明
- 规格与有效期提示

### 4. 申请表填写 (/form)
- 分步骤表单填写
- 实时验证与错误提示
- 自动保存功能
- 表单预览与导出

### 5. 知识库 (/knowledge)
- 签证政策解读
- 办理流程指南
- 材料准备指南
- 常见问题解答
- 官方资源链接

## API接口

### POST /api/validate
校验用户输入的签证相关信息

**请求体:**
```json
{
  "type": "passport" | "name" | "phone" | "address" | "birth_date" | "pinyin" | "email",
  "value": "待校验的值",
  "context": {}
}
```

**响应:**
```json
{
  "valid": true,
  "error": null,
  "suggestion": "智能修正建议",
  "metadata": {}
}
```

### GET /api/materials
获取签证材料清单

**参数:**
- `scenario`: 签证类型 (tourist, business, work, student, family, transit)
- `country`: 目的地国家 (usa, uk, japan, korea, australia, canada, schengen, singapore, thailand, malaysia)

**响应:**
```json
{
  "success": true,
  "data": {
    "scenario": "tourist",
    "country": "usa",
    "countryName": "美国",
    "scenarioName": "旅游签证(B1/B2)",
    "materials": [...]
  }
}
```

### GET /api/knowledge
获取签证知识库内容

**参数:**
- `category`: 知识分类 (policy, process, materials, faq, resources)

**响应:**
```json
{
  "success": true,
  "data": [
    {
      "id": "policy-001",
      "category": "policy",
      "title": "标题",
      "summary": "摘要",
      "content": "详细内容"
    }
  ]
}
```

## 开发命令

```bash
# 安装依赖
pnpm install

# 开发环境
pnpm dev

# 生产构建
pnpm build

# 生产环境
pnpm start
```

## 验证命令

```bash
# 类型检查
pnpm ts-check

# ESLint检查
pnpm lint

# 静态检查
pnpm test
```

## 数据结构

### VisaScenario (签证类型)
- tourist: 旅游签证
- business: 商务签证
- work: 工作签证
- student: 学生签证
- family: 探亲签证
- transit: 过境签证
- journalist: 记者签证
- diplomatic: 外交/公务签证

### DestinationCountry (目的地国家)
- usa, uk, japan, korea, australia, canada
- germany, france, singapore, thailand, malaysia
- vietnam, philippines, indonesia, newzealand, schengen

### KnowledgeCategory (知识分类)
- policy: 签证政策
- process: 办理流程
- materials: 材料指南
- faq: 常见问题
- resources: 官方资源
