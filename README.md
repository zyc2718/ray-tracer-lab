# 极简光线追踪实验室

基于 WebGL + React + TypeScript 的实时光线追踪与阴影生成演示页面，在浏览器中实时渲染多个球体场景，可交互式调整光源、材质与环境光参数。

## 技术栈

- React 19 + Vite 6 + TypeScript
- WebGL（手写顶点 / 片元着色器）
- requestAnimationFrame 渲染循环

## 功能

- 实时渲染多个球体，支持反射率材质
- 可调光源位置、光源颜色、环境光强度、阴影强度
- 侧边栏参数面板，修改后渲染实时响应
- 自适应画布，窗口缩放保持视图

## 目录结构

```
├── components/
│   ├── RayTracer.tsx    # WebGL 画布与渲染循环
│   └── Sidebar.tsx      # 参数控制面板
├── services/
│   └── shaderService.ts # 顶点 / 片元着色器
├── constants.tsx        # 初始场景配置
├── types.ts             # 场景与配置类型定义
├── App.tsx
└── index.tsx
```

## 本地运行

```bash
npm install
npm run dev
```

## 说明

图形学练习项目，着色器与场景为教学演示用途。
