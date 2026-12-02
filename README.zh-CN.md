# Loomoya Desk

[English](./README.md) | **中文**

> 桌面端：可双击启动的本地应用。

桌面端把本地控制台包装成一个独立应用：启动后只绑 `127.0.0.1`，摄取报告、资产评审、
执行与基准都在本机跑，不联网也能用。判断逻辑只有一份，在 CLI 里，桌面端只负责启动与呈现。

## 当前形态

| 平台 | 状态 |
| --- | --- |
| macOS | 提供构建产物 |
| Windows / Linux | 暂无，欢迎在 Issues 说明你的使用场景 |

也可以不开应用，直接用命令行生成启动器：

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

- 安装、启动、窗口与打包问题：在本仓库开 Issue
- 安全问题：**不要开公开 Issue**，见 [SECURITY.md](./SECURITY.md)
