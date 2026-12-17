<p align="center">
  <img src="docs/icon.png" width="180" alt="Siri 大模型图标">
</p>

<h1 align="center">Siri 大模型</h1>

<p align="center">
  <img src="https://img.shields.io/badge/Surge-%E6%94%AF%E6%8C%81-orange?style=flat-square" alt="Surge">
  <img src="https://img.shields.io/badge/Shadowrocket-%E6%94%AF%E6%8C%81-0099ff?style=flat-square" alt="Shadowrocket">
  <img src="https://img.shields.io/badge/Loon-%E6%94%AF%E6%8C%81-blue?style=flat-square" alt="Loon">
  <img src="https://img.shields.io/badge/Quantumult%20X-%E6%94%AF%E6%8C%81-brightgreen?style=flat-square" alt="Quantumult X">
  <img src="https://img.shields.io/badge/Stash-%E6%94%AF%E6%8C%81-purple?style=flat-square" alt="Stash">
</p>

> 原作者：baby，上游备份自 [githubdulong/Script](https://github.com/githubdulong/Script/tree/master/BabyBackup/siri-llm)。本仓库由 [yushu-ing/siri-llm](https://github.com/yushu-ing/siri-llm) 维护，新增 Shadowrocket 支持。

Surge、Shadowrocket、Loon、Quantumult X、Stash 通用：把 Siri 的通用问答和画图改成用你自己的大模型，不需要服务器。

写作工具的「撰写」和视觉智能也一并接管，每一项都能单独开关，关掉的原样交给千问。
支持 Grok、Claude、GPT、Gemini、DeepSeek，以及 OpenAI 兼容和 Claude 格式的中转，还能添加自己的服务商。

## 打开方法

装好并开启 MITM 后，打开 iOS 设置 → 千问 → 反馈与申诉，浏览器会直接打开设置面板。
模型、密钥、提示词和每一项开关都在里面改，Surge、Loon、Stash 也可以在模块 / 插件 / 覆写参数里填；Shadowrocket 统一在设置面板里配置。

## 安装

先开启 MITM 并信任证书，再按你用的工具安装。

### Surge 模块

https://raw.githubusercontent.com/yushu-ing/siri-llm/main/Siri.LLM.sgmodule

### Shadowrocket 模块

https://raw.githubusercontent.com/yushu-ing/siri-llm/main/Siri.LLM.module

（或同名兼容链接：`https://raw.githubusercontent.com/yushu-ing/siri-llm/main/Siri.LLM.shadowrocket.sgmodule`）

需要 Shadowrocket 2.2.78 及以上（脚本使用 `engine=webview`）。开启 HTTPS 解密并信任证书后，在 Shadowrocket 里依次点「配置 → 模块 → +」粘贴链接导入并启用；随后在「iOS 设置 → 千问 → 反馈与申诉」打开网页设置面板填写密钥与模型。

### Loon 插件

https://raw.githubusercontent.com/yushu-ing/siri-llm/main/Siri.LLM.lpx

### Quantumult X 远程重写

https://raw.githubusercontent.com/yushu-ing/siri-llm/main/Siri.LLM.quanx.conf

### Stash 覆写

https://raw.githubusercontent.com/yushu-ing/siri-llm/main/Siri.LLM.stoverride

覆写参数需要 Stash 5.0 及以上。

Surge 和 Stash 的脚本默认一天更新一次，想马上用新版，在工具里手动更新。

参数、画图、自定义服务商等见[使用说明](docs/USAGE.md)，自己构建见[开发说明](docs/DEVELOPMENT.md)。

> 真机验证过：Surge 和 Loon 的文字回答，Loon 与 Shadowrocket（iOS 27.3，需开启 HTTPS 解密与 `engine=webview`）的设置面板；续聊和 Gemini 画图的写法由 [@Rabbit-Spec](https://github.com/Rabbit-Spec) 在 iOS 和 Mac 上测试过。
> 其余画图、写作工具、视觉智能、账号名，以及 Quantumult X、Stash 没在真机上用过，依据抓包、官方文档和自动测试编写。

## 免责声明

本项目仅供学习交流使用，请在合法合规的前提下使用。
与千问及其关联公司无关，使用产生的任何后果由使用者自行承担。

## License

[MIT license](LICENSE)

脚本里打包了 [@nsnanocat/util](https://github.com/NSNanoCat/util)（Apache-2.0），见 [NOTICE](NOTICE)。

## 致谢

- [@Rabbit-Spec](https://github.com/Rabbit-Spec)：提交了续聊、Gemini 原生画图和断流重试的修复，并在 iOS 和 Mac 上测试。
