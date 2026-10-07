# Seer 前端样式技术路线 / 知识地图

## 1. MVP 阶段 —— 当前

**目标：快速完成产品，不追求设计体系。**

```
Next.js
  ↓
Tailwind CSS
  ↓
基础 CSS / Flexbox / Responsive
  ↓
完成 MVP 页面
```

技术选择：

- **Tailwind CSS**：主要用于页面布局和常规样式
- **原生 CSS**：遇到 Tailwind 不方便表达的特殊样式再使用
- 暂不引入大型 UI 组件库
- 暂不设计 Design System
- 暂不抽象复杂的 UI 基础设施

需要掌握的基础知识：

```
HTML 语义
CSS
├── Box Model
├── display
├── Flexbox
├── Grid
├── position
├── width / height
├── margin / padding
└── Responsive

Tailwind CSS
└── 常用 Utility Class
```

---

## 2. 产品逐渐稳定

**触发条件：页面和组件开始重复。**

```
Tailwind
   ↓
抽取可复用 React Component
   ↓
Button / Input / Card / Modal / Table ...
```

目标：

- 减少重复代码
- 保持相同组件的视觉和行为一致
- 不急着建立完整设计体系

---

## 3. 产品规模扩大

**触发条件：多个页面、多个组件开始出现视觉不统一。**

开始引入：

### Design Tokens

统一：

```
Colors
Spacing
Typography
Border Radius
Shadow
Breakpoints
```

例如：

```
spacing-sm
spacing-md
color-primary
radius-md
```

---

## 4. 成熟阶段

**触发条件：产品拥有大量页面和组件，需要长期维护。**

逐渐形成：

```
Design System
│
├── Design Tokens
├── Components
├── Layout Rules
├── Typography
├── Interaction Rules
└── Accessibility Rules
```

这时候再考虑是否引入/完善：

- UI Component Library
- Storybook
- 更完整的 Design System
- 更严格的视觉规范

---

## 总路线

```
现在
│
├── Next.js
├── Tailwind CSS
├── 基础 CSS
└── Flexbox / Responsive
        ↓
     MVP
        ↓
可复用 React Components
        ↓
   Design Tokens
        ↓
   Design System
        ↓
成熟产品 UI 基础设施
```

### 当前阶段原则

> **先把 UI 做出来 → 出现重复再抽象 → 出现统一性问题再建立规范 → 产品规模真正需要时再建设 Design System。**

**Seer 当前只需要走第一阶段。**