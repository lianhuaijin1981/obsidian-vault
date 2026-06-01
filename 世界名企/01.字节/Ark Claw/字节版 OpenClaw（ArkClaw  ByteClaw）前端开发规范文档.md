# 字节版 OpenClaw（ArkClaw / ByteClaw）前端开发规范文档

**版本**：V1.0

**适用项目**：ArkClaw 公有云控制台、ByteClaw 私有化控制台、飞书插件前端

**技术栈**：React 18 + TypeScript + TailwindCSS / CSS Modules + React Router + Axios + Zustand + ESLint + Prettier

**规范依据**：字节跳动前端工程规范、火山引擎企业级前端规范

---

## 1 工程结构规范

### 1.1 目录结构

plaintext

```
src/
├── api/               # 接口请求封装、模块接口
├── assets/            # 静态资源（图片、svg、字体）
├── components/        # 公共组件
│   ├── common/        # 基础组件（Button、Input、Table 等）
│   ├── business/      # 业务组件（SkillCard、TaskLog、ChatBubble 等）
├── config/            # 全局配置（环境、枚举、常量）
├── hooks/             # 自定义 Hooks
├── layouts/           # 布局组件（BaseLayout、Sidebar、Header）
├── pages/             # 页面组件
├── router/            # 路由配置、路由守卫
├── store/             # 全局状态（Zustand）
├── styles/            # 全局样式、主题、变量
├── types/             # TS 类型定义
├── utils/             # 工具函数
├── App.tsx
├── main.tsx
```

### 1.2 文件命名规范

- 组件文件：**大驼峰 PascalCase**
    
    `SkillCard.tsx`、`ChatPanel.tsx`
- 工具 / 配置 / 接口：**小驼峰 camelCase**
    
    `request.ts`、`formatDate.ts`
- 样式文件：与组件同名
    
    `SkillCard.module.css`
- 枚举 / 常量：**全大写 + 下划线**
    
    `TASK_STATUS.ts`、`API_SUCCESS_CODE.ts`

---

## 2 编码规范

### 2.1 语言规范

- 强制使用 **TypeScript**，禁止隐式 any
- 接口统一使用 `interface`，类型别名使用 `type`
- 禁止使用 `var`，统一使用 `const` / `let`
- 优先使用箭头函数、可选链、空值合并、解构赋值

### 2.2 注释规范

- 文件头部必须标注：用途、作者、创建时间
- 函数 / 复杂逻辑必须添加 JSDoc 注释
- 常量、枚举必须添加注释说明含义
- 关键业务逻辑添加行内注释

示例：

ts

```
/**
 * 获取技能列表
 * @param params 查询参数
 * @returns 技能列表数据
 */
export const getSkillList = async (params: QueryParams) => {
  return request.get('/skill/list', { params });
};
```

### 2.3 导入规范

- 导入顺序：第三方库 → 公共组件 → 工具 → 样式
- 同一模块导入合并，禁止分散导入
- 使用 `@` 别名简化路径：

ts

```
import { Button } from '@/components/common/Button';
```

---

## 3 组件开发规范

### 3.1 组件编写原则

- 函数组件 + Hooks，禁止 class 组件
- 组件拆分粒度合理，单一职责
- Props 必须定义 TS 接口，必填 / 可选明确
- Props 过多时使用对象结构
- 禁止在组件内写复杂业务逻辑，抽为 Hooks

### 3.2 Props 规范

- Props 命名使用小驼峰
- 布尔值以 `is`/`can`/`has` 开头
- 事件回调以 `on` 开头：`onSuccess`、`onClose`
- 默认值使用 `defaultProps` 或参数默认值

### 3.3 状态管理规范

- 全局状态：Zustand
    
    - 用户信息、权限、全局设置、模型配置
    
- 局部状态：`useState` / `useReducer`
- 服务端状态：`useQuery`（可选）
- 禁止多层 Props 透传，使用 Context 或状态管理

---

## 4 样式规范

### 4.1 样式方案

- 主框架：**TailwindCSS**
- 组件局部样式：**CSS Modules**
- 全局样式：`src/styles/global.css`
- 主题切换：CSS 变量 + 类名控制（light/dark）

### 4.2 样式规则

- 严格遵循 **8px 栅格体系**，所有间距、尺寸为 8 的倍数
- 颜色统一使用变量：`--color-primary`、`--color-success`
- 禁止行内样式，禁止！important
- 深色模式样式统一维护，不散落页面
- 圆角统一：`--radius-md: 8px`、`--radius-lg: 12px`

### 4.3 类名命名

- 小驼峰命名
- 业务模块前缀：`.chatBubble`、`.skillCard`
- 状态类：`.isActive`、`.isDisabled`、`.isLoading`

---

## 5 API & 请求规范

### 5.1 请求封装

- 基于 Axios 封装统一 `request`
- 统一处理：token、超时、错误、重复请求、loading
- 响应格式：

ts

```
interface ApiResponse<T = any> {
  code: number;
  message: string;
  data: T;
  requestId?: string;
}
```

### 5.2 接口规范

- 接口按模块拆分文件：`api/skill.ts`、`api/task.ts`
- 所有接口参数、返回值必须定义 TS 类型
- 错误码统一处理：
    
    - `200`：成功
    - `401`：登录过期 → 跳转登录
    - `403`：无权限 → 提示 + 埋点上报
    - `50x`：服务异常 → 统一提示
    

### 5.3 请求行为规范

- 提交类请求增加防抖，默认 300ms
- 列表查询增加防抖，默认 500ms
- 弱网环境自动重试 1 次
- 大文件上传使用分片上传

---

## 6 路由与权限规范

### 6.1 路由规范

- 使用 React Router 6
- 路由懒加载：`React.lazy` + `Suspense`
- 路由配置集中管理：`router/index.tsx`
- 面包屑通过路由 meta 自动生成

### 6.2 权限控制

- 路由级权限：路由守卫判断权限码
- 按钮级权限：指令 `v-auth`（或封装组件 `AuthButton`）
- 无权限表现：按钮隐藏 / 置灰 + hover 提示
- 权限码统一枚举管理：

ts

```
export enum Permission {
  SKILL_VIEW = 'skill:view',
  SKILL_EDIT = 'skill:edit',
  SKILL_DELETE = 'skill:delete',
}
```

---

## 7 交互与反馈规范

### 7.1 加载状态

- 页面级：骨架屏
- 模块级：局部 loading
- 按钮级：loading 状态
- 禁止无意义全局 loading

### 7.2 反馈提示

- 成功：message.success
- 警告：message.warning
- 错误：message.error
- 操作确认：使用 Modal.confirm
- 提示停留时长：默认 2s，可手动关闭

### 7.3 异常处理

- 网络异常：重试按钮 + 友好提示
- 空数据：空状态插画 + 引导操作
- 无权限：403 页面 + 申请入口
- 系统错误：500 页面 + 日志上报

---

## 8 表单与表格规范

### 8.1 表单

- 统一使用 Form 组件 + 校验规则
- 输入防抖：500ms
- 提交前自动校验
- 复杂表单项折叠 / 分步
- 错误提示在输入框下方，不弹窗

### 8.2 表格

- 固定表头，支持横向滚动
- 行 hover 高亮
- 操作列最多展示 2 个按钮，更多放入下拉
- 分页统一：pageNo + pageSize
- 支持：筛选、排序、搜索、导出

---

## 9 埋点与监控规范

### 9.1 埋点规范（字节内部标准）

- 页面曝光：`page_view`
- 点击事件：`button_click`
- 模块曝光：`module_expose`
- 任务执行：`task_execute`、`task_success`、`task_fail`
- 异常上报：`error_report`

### 9.2 监控规范

- API 异常自动上报
- 白屏、崩溃、卡顿上报
- 请求耗时、性能指标上报
- 用户行为日志不包含敏感信息

---

## 10 性能优化规范

- 图片使用 WebP，懒加载
- 大列表使用虚拟列表
- 组件合理使用 `memo`、`useMemo`、`useCallback`
- 打包拆包：路由懒加载、第三方依赖分包
- 禁止在 render 中定义函数、创建对象
- 禁用 console.log 生产环境，统一使用 logger

---

## 11 构建与部署规范

### 11.1 环境

- `.env.development`：开发
- `.env.test`：测试
- `.env.production`：生产
- 环境变量以 `VITE_` 开头

### 11.2 构建

- 生产构建开启压缩、图片压缩、去除 console
- 打包分析：禁止冗余包、重复依赖
- 构建产物统一放在 `dist`

### 11.3 部署

- 私有化部署：静态资源 + Nginx 配置
- 公有云：CDN 加速
- 版本号规范：`主版本.次版本.迭代版本`
    
    如：`1.0.0`、`1.2.1`

---

## 12 代码检查与格式化

- ESLint：代码质量检查
- Prettier：格式化
- Husky + lint-staged：提交前校验
- 禁止跳过校验直接提交代码

---

## 13 飞书插件前端特殊规范

- 遵循飞书开放平台组件规范
- 尺寸适配：375px / 768px
- 不使用复杂动画
- 主题跟随飞书明暗模式
- 通信使用飞书 JS SDK 统一封装
- 权限申请遵循飞书开放平台规则

---

## 14 交付物

- 可构建运行的前端工程
- 统一组件库与工具函数
- 类型定义文件
- API 接口封装
- 权限与路由配置
- 埋点与监控接入
- 多环境配置文件
- 部署文档与 Nginx 配置示例