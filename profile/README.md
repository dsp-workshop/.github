# DSP Workshop

> Browser-based 3D factory & blueprint designer and open-source TypeScript toolkit for *Dyson Sphere Program* (aligned with game version **`0.10.35.29659`**).

**Web Designer**: **[https://dspws.net](https://dspws.net)**

---

## Repositories

| Repository | Package | License | Description |
| --- | --- | --- | --- |
| [`dsp-workshop/blueprint`](https://github.com/dsp-workshop/blueprint) | `@dspws/blueprint` | MIT | Zero-dependency native DSP blueprint text/binary codec, GZip, `MD5F`, and zero-decompression header rewriter. |
| [`dsp-workshop/catalog`](https://github.com/dsp-workshop/catalog) | `@dspws/catalog` | MIT | Zero-dependency frozen static game catalog (items, prefabs, recipes, signal icons, tones, palettes, build menu). |
| [`dsp-workshop/core`](https://github.com/dsp-workshop/core) | `@dspws/core` | MIT | Dense SoA factory topology engine, 26 native placement/collision/latitude diagnostics, binary snapshots, and lossless blueprint projection. |
| [`dsp-workshop/website`](https://github.com/dsp-workshop/website) | — | Docs & Issues | User guides, shortcut reference, and public issue tracker for [dspws.net](https://dspws.net). |

---

## Architecture

```mermaid
flowchart LR
  BP["@dspws/blueprint<br/>Native Codec & Header Rewriter"] --> CORE["@dspws/core<br/>Topology, Diagnostics & Projection"]
  CAT["@dspws/catalog<br/>Game Items, Prefabs & Recipes"] --> CORE
  CORE --> WEB["DSP Workshop Web Designer<br/>https://dspws.net"]
```

- One-way dependency graph: `@dspws/blueprint` and `@dspws/catalog` have zero runtime dependencies; `@dspws/core` builds on their public contracts and runs identically in Node.js (`>=22`), browsers, and Web Workers.
- Type-checked public specs: each open-source library maintains a pure `.d.ts` contract verified in CI against its implementation.

---

## Agent Skills

Each open-source library bundles a `SKILL.md` under `skills/` (published with the npm package and installable directly via [`skills`](https://skills.sh)):

```bash
npx skills add dsp-workshop/blueprint
npx skills add dsp-workshop/catalog
npx skills add dsp-workshop/core
```

---

## Feedback & Issues

- Web designer bugs & feature requests: [Open an issue in `dsp-workshop/website`](https://github.com/dsp-workshop/website/issues)
- Library bugs or API proposals: open an issue directly in [`blueprint`](https://github.com/dsp-workshop/blueprint/issues), [`catalog`](https://github.com/dsp-workshop/catalog/issues), or [`core`](https://github.com/dsp-workshop/core/issues).
- Direct contact: [contact@dspws.net](mailto:contact@dspws.net)

---

## Disclaimer

*DSP Workshop* is an independent third-party community project. *Dyson Sphere Program* and all related game data and icon assets are the property of **Youthcat Studio**.
