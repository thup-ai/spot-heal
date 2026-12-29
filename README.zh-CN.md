# `@thup-ai/spot-heal`

**零依赖纯 TypeScript 4K 污点修复画笔与仿制图章像素引擎（Telea FMM + Criminisi 纹理合成 + 暖启动红黑 SOR 泊松融合），可直接运行于浏览器、Web Worker、Node.js 与 Bun。**

[English](./README.md) · [简体中文](./README.zh-CN.md) · [在 THUP.AI 工作台在线体验](https://thup.ai/zh) · [影像工程技术笔记](https://github.com/thup-ai/imaging-engineering/blob/main/README.zh-CN.md)

![@thup-ai/spot-heal 1:1 实测对比](./assets/spot-heal-demo.jpg)

---

## 核心算法特性

抽离自 **[THUP.AI](https://thup.ai)** 网页工作台本地实用工具，**零 DOM 依赖、零 WASM、零第三方 npm 依赖**：

1. **微小尘点与发丝划痕（`maxInscribedRadius <= 5 px`）**：
   - 采用 **Telea 快速行进法（FMM, 2004）** 并叠加周边匹配的胶片单色颗粒，避免修完留下塑料平滑斑点；
2. **中大面积污点与长条划痕（`maxInscribedRadius > 5 px`）**：
   - **紧凑斑块**：两阶段由粗到精的局部环形 collar-SSD 供体搜索 + 平滑区早停；
   - **长条划痕 / 边缘涂抹**：受 Criminisi 启发的洋葱皮优先纹理合成（等照度线优先，完整延续直线、条纹与衣领结构）；
   - **无缝光影融合**：双层粗细网格暖启动 **红黑 SOR 泊松求解器**（$\Delta u = \mathrm{div}(\nabla \text{donor})$）配合图像/透明边缘 Neumann 边界条件，零黑边光晕；
3. **仿制图章（Clone Stamp）**：
   - 支持 `normal`（羽化直接复制）与 `heal`（基于采样偏移的泊松无缝融合）双模式；
4. **4K 级实时性能**：局部 ROI 裁剪执行，4K `r = 180` 污点仅约 `~40 ms`，`500 × 500` 大面积涂抹仅 `~170–210 ms`。

---

## 运行单测与构建

```bash
bun test
bun run build
```

---

## 协议

[MIT](./LICENSE) — 由 **[THUP.AI](https://thup.ai)** 开源。欢迎前往 **[https://thup.ai](https://thup.ai)** 在线体验完整 4K 老照片修复与本地精修工作台。
