# 适用于 ChatGPT 的 ACE Music 任务查看器

> **ACE Music 的新版 ChatGPT / Codex 插件**由 AceMusicMCP 分发，使用 OAuth 连接音乐和任务工具。原来的 Apps SDK 任务查看器、组件及专用启动器保存在 v0.2.0。 [新版发行页](https://github.com/AceDataCloud/AceMusicMCP/releases/tag/openai-ace-music-2026.1207.0) · [下载插件 ZIP](https://github.com/AceDataCloud/AceMusicMCP/releases/download/openai-ace-music-2026.1207.0/ace-music-2026.1207.0.zip) · [使用说明](https://github.com/AceDataCloud/AceMusicMCP/tree/main/openai)

此安装包仅包含 ACE Music 的只读工具与结果组件。用户通过自己的 OAuth 授权查询已有任务、查看已完成音轨的标题和时长，并用原任务 ID 刷新状态。部分失败时保留成功的音轨。

先安装 Python 3.12+、Git 和 Node.js 22+，检出固定源码并构建：

```sh
git clone --recurse-submodules https://github.com/AceDataCloud/ACEMusicChatGPT.git
cd ACEMusicChatGPT
python3 scripts/package.py --output dist/acemusic-chatgpt.tar.gz
```

构建命令会输出归档的 SHA-256，安装步骤与 OAuth、可信任务查询服务所需环境变量见 [INSTALL.md](INSTALL.md)。此仓库使用固定提交的共享 Apps SDK 实现。ChatGPT 应用目录收录和生产授权服务需要另外部署与审核。
