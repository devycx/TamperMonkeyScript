# TamperMonkeyScript

一个基于 Vite + pnpm monorepo 的油猴脚本集合，集中构建并发布百度、微博、B 站等站点优化脚本与公共库。

```mermaid
flowchart LR
  SRC[scripts-vite/ + scripts/<br/>Vue 3 + TypeScript] --> V[Vite 构建<br/>vite.utils.mts]
  LIB[lib/ 公共库<br/>DOMUtils / Qmsg / Utils / pops] --> V
  COMP[script-components/] --> V
  V --> DIST[dist/*.user.js]
  DIST --> MGR[Tampermonkey / ScriptCat]
  MGR --> SITES[百度 / 微博 / B站 / 抖音 / ...]
  CLI[scripts-cli/ 发布工具] --> DIST
```
