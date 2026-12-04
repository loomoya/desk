# Loomoya Desk

[English](./README.md) | **中文**

> **已冻结 / 实验性：不再提供安装包。**
>
> 这条线仅作保留，日常使用请走 CLI 或 IDE：
>
> - `npm i -g loomoya-cli && loomoya ui . --open` —— 浏览器里的本地控制台
> - [loomoya/ide](https://github.com/loomoya/ide) —— 旗舰桌面 IDE
>
> 后续不再发版、不做签名、不补自动更新。源码保留在 Loomoya monorepo 的
> `desktop/` 目录，仅作记录。

桌面端曾把本地控制台包装成一个独立应用：启动后只绑 `127.0.0.1`，摄取报告、资产评审、
执行与基准都在本机跑，不联网也能用。判断逻辑只有一份，在 CLI 里，桌面端只负责启动与呈现。

## 当前形态

| 平台 | 状态 |
| --- | --- |
| macOS | 已冻结 —— 本地最后构建 0.2.4，不对外分发 |
| Windows / Linux | 已冻结 —— 不对外分发 |

## 替代方式

```bash
npm i -g loomoya-cli
loomoya desktop .          # 生成可双击启动的启动器
loomoya ui . --open        # 或直接起本地控制台并打开浏览器
```

## 相关仓库

| | |
| --- | --- |
| CLI | https://github.com/loomoya/cli |
| 编辑器扩展与 LSP | https://github.com/loomoya/ide |
| 云端 | https://github.com/loomoya/cloud |

## 反馈

- 本仓库已冻结、不再主动维护，Issue 可能不会回复。
- 安全问题：**不要开公开 Issue**，见 [SECURITY.md](./SECURITY.md)
