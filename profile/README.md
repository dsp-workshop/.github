# DSP Workshop · 戴森工坊

> Browser-based 3D factory & blueprint designer and open-source TypeScript toolkit for *Dyson Sphere Program* (aligned with game version **`0.10.35.29659`**).
>
> 面向《戴森球计划》的浏览器端 3D 工厂与蓝图设计器及开源 TypeScript 工具链（对齐游戏版本 **`0.10.35.29659`**）。

**Web Designer / 在线设计器**: **[https://dspws.net](https://dspws.net)**

---

## Repositories · 仓库矩阵

| Repository | Package | License | Description / 简介 |
| --- | --- | --- | --- |
| [`dsp-workshop/blueprint`](https://github.com/dsp-workshop/blueprint) | `@dspws/blueprint` | MIT | Zero-dependency native DSP blueprint text/binary codec, GZip, `MD5F`, and zero-decompression header rewriter.<br>零依赖戴森球原生蓝图编解码、GZip、`MD5F` 与无解压头部重写库。 |
| [`dsp-workshop/catalog`](https://github.com/dsp-workshop/catalog) | `@dspws/catalog` | MIT | Zero-dependency frozen static game catalog (items, prefabs, recipes, signal icons, tones, palettes, build menu).<br>零依赖游戏静态数据目录（物品、预制体、配方、信号图标、音色、调色板与建造栏）。 |
| [`dsp-workshop/core`](https://github.com/dsp-workshop/core) | `@dspws/core` | MIT | Dense SoA factory topology engine, 26 native placement/collision/latitude diagnostics, binary snapshots, and lossless blueprint projection.<br>工厂拓扑引擎、26 项原版碰撞/规则/纬度诊断、二进制快照与无损蓝图投影。 |
| [`dsp-workshop/website`](https://github.com/dsp-workshop/website) | — | Docs & Issues | User guides, interaction design docs, and public issue tracker for [dspws.net](https://dspws.net).<br>在线设计器的功能说明、交互设计文档与公开问题反馈入口。 |

---

## Architecture · 依赖关系

```mermaid
flowchart LR
  BP["@dspws/blueprint<br/>Native Codec & Header Rewriter"] --> CORE["@dspws/core<br/>Topology, Diagnostics & Projection"]
  CAT["@dspws/catalog<br/>Game Items, Prefabs & Recipes"] --> CORE
  CORE --> WEB["DSP Workshop Web Designer<br/>https://dspws.net"]
```

- **Strict one-way dependency graph**: `@dspws/blueprint` and `@dspws/catalog` have zero runtime dependencies; `@dspws/core` builds on their public contracts and runs identically in Node.js (`>=22`), browsers, and Web Workers.
- **Type-checked public specs**: Each open-source library maintains a pure `.d.ts` contract verified in CI against its implementation.

---

## Agent Skills · AI 编程助手技能

Each open-source library bundles a `SKILL.md` under `skills/` (published with the npm package and installable directly via [`skills`](https://skills.sh)):

```bash
npx skills add dsp-workshop/blueprint
npx skills add dsp-workshop/catalog
npx skills add dsp-workshop/core
```

---

## Feedback & Issues · 问题反馈与建议

- Web designer bugs & feature requests: [Open an issue in `dsp-workshop/website`](https://github.com/dsp-workshop/website/issues)
- Library bugs or API proposals: open an issue directly in [`blueprint`](https://github.com/dsp-workshop/blueprint/issues), [`catalog`](https://github.com/dsp-workshop/catalog/issues), or [`core`](https://github.com/dsp-workshop/core/issues).
- Direct contact / 商务与版权联系: [contact@dspws.net](mailto:contact@dspws.net)

---

## Disclaimer · 版权声明

*DSP Workshop* is an independent third-party community project. *Dyson Sphere Program* and all related game data and icon assets are the property of **Youthcat Studio** (柚子猫工作室).
