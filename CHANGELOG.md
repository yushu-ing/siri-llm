# Changelog

本仓库遵循按时间倒序记录变更，方便人与 AI 快速回溯历史改动与踩坑记录。

## [1.6.2-yushu.2] - 2026-12-17

### 更新内容
- 修复 Shadowrocket 真机实测中设置面板 `POST /siri-llm/api/state` 报「打不开 / 加载失败」的问题：4 条脚本统一启用 `engine=webview`（Shadowrocket 2.2.78+ 支持），并对齐上游 v1.7.0 的 Shadowrocket 模块紧凑写法。
- 同步产出 `Siri.LLM.module` 与 `Siri.LLM.shadowrocket.sgmodule` 两份内容一致的 Shadowrocket 模块文件，兼容旧订阅链接与上游命名。

### 修改内容
- `src/module.mjs`：`renderShadowrocket` 改为 `#!key=value` 紧凑元信息与无空格脚本参数，4 条脚本均加 `engine=webview`、`requires-body=true`、`script-path` 紧跟 `pattern`；移除 `#!arguments` / `#!arguments-desc` 与 `argument=`，配置统一在网页设置面板完成。
- `build.mjs`：新增输出 `Siri.LLM.shadowrocket.sgmodule`（与 `Siri.LLM.module` 同源）。
- `src/platform.mjs` / `src/web-client.mjs`：Shadowrocket 的 `PARAMS`、`FIX_HINT` 与面板「恢复为默认值」文案对齐无模块参数模式。
- `test/platforms.test.mjs` / `test/platform-runtime.test.mjs` / `test/web-client.test.mjs` / `README.md` / `docs/USAGE.md`：更新单元测试断言与真机验证说明。

### 原因与踩坑
- 在 iPhone 17 Pro Max（iOS 27.3）+ Shadowrocket 真机实测发现：之前错误地移除了 `engine=webview`，导致 Shadowrocket 使用默认 JSC 引擎运行 `SiriLLM.web.js` 时 `GET` 页面能打开但 `POST /siri-llm/api/state` 返回失败（「打不开 / 加载失败。」）；加上 `engine=webview` 后设置面板完整可用。
- 真机实测同时发现 Shadowrocket 的「编辑参数」界面会自动隐藏默认值为空串 `""` 的参数（包括全部 `*Key` 密钥字段），因此取消 Shadowrocket 的 `#!arguments`，全部通过「iOS 设置 → 千问 → 反馈与申诉」网页设置面板填写。后续维护切勿删除 Shadowrocket 脚本里的 `engine=webview`。

### 验证方式
- `TZ=Asia/Shanghai SCRIPT_BASE=https://raw.githubusercontent.com/yushu-ing/siri-llm/main/dist npm run build` 成功构建 5 份 `dist/SiriLLM.*.js` 与 6 份客户端配置。
- `npm test` 全部通过（0 fail）。

## [1.6.2-yushu.1] - 2026-12-16

### 更新内容
- 新增 Shadowrocket 专用模块 `Siri.LLM.module` 及构建输出，支持 `#!arguments` 模块参数、`#!openUrl` 直达网页设置面板、4 条 `http-request` 拦截脚本与 `[MITM]`。
- 新增独立公开仓库 `yushu-ing/siri-llm` 托管配置，全部订阅链接、图标路径（动态由 `SCRIPT_BASE` 推导 `docs/icon.png`）与构建产物均指向本仓库 `main` 分支。
- 新增 Shadowrocket 模拟运行环境与自动化单测/打包集成测试。

### 修改内容
- `src/platform.mjs`：将 `Shadowrocket` 加入 `APP` 识别列表，补充模块参数称谓与配置缺失提示文案。
- `src/deps.mjs`：为 `Shadowrocket` 重写 `Storage.removeItem`，通过写入空串 `""` 清理存储项。
- `src/image.mjs`：图片下载二进制检测兼容跨 realm 的 `ArrayBuffer` 与 `ArrayBufferView`。
- `src/web-client.mjs`：补充设置面板在 Shadowrocket 下的「恢复为模块参数」文案与运行环境显示。
- `src/module.mjs` / `build.mjs`：新增 `renderShadowrocket` 生成 `Siri.LLM.module`，恢复按 `SCRIPT_BASE` 自动推导 `docs/icon.png` 图标链接。
- `README.md` / `docs/USAGE.md` / `docs/DEVELOPMENT.md` / `package.json`：更新 Shadowrocket 说明与 `yushu-ing/siri-llm` 订阅地址。

### 原因与踩坑
- `@nsnanocat/util` 的 `Storage.removeItem` 在 `Shadowrocket` 分支直接返回 `false`，不覆写会导致设置面板「恢复为模块参数」和旧图片淘汰静默失效；改写空串可安全释放大体积数据并被所有读取逻辑视为空值。
- Shadowrocket 不支持 Surge 专用的 `[Panel]`（`type=generic`）与 `engine=webview`，因此在 `Siri.LLM.module` 中刻意移除；同时采用 `.module` 原生后缀以兼顾 URL 订阅与 iOS 本地文件导入。
- 跨 JS realm（含 Node `vm` 沙盒与 iOS JSC/WebView 桥接）下 `data instanceof ArrayBuffer` 会误判为 `false`，需用 `Object.prototype.toString.call(data) === "[object ArrayBuffer]"` 判断；后续修改勿改回 `instanceof`。

### 验证方式
- `TZ=Asia/Shanghai SCRIPT_BASE=https://raw.githubusercontent.com/yushu-ing/siri-llm/main/dist npm run build` 成功生成 5 份 `dist/SiriLLM.*.js` 与 5 份客户端配置。
- `npm test` 全部通过（667 pass / 0 fail / 4 skipped）。
