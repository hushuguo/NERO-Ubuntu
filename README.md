# NERO 七轴机械臂 · Ubuntu 便携版

[下载完整便携包](https://github.com/hushuguo/NERO-Ubuntu/releases/download/v2026.12.28/NERO-Ubuntu-linux-x86_64.zip) · [阅读中文说明书](docs/NERO-Ubuntu.pdf) · [查看版本与校验文件](https://github.com/hushuguo/NERO-Ubuntu/releases/tag/v2026.12.28)

请下载 **Releases** 里的 `NERO-Ubuntu-linux-x86_64.zip`。完整包包含项目源码、Python 3.11 离线环境、依赖、机械臂 SDK、示例和 PDF、HTML 两种说明书。仓库首页的 **Code → Download ZIP** 仅用于获取说明文档。

## 首次使用

在 Ubuntu x86_64 桌面完整解压便携包，进入 `NERO-Ubuntu` 文件夹，右键打开终端。

```bash
bash run.sh start
```

打开 [离线模拟页](http://127.0.0.1:8777/)，点击“刷新状态”。看到 J1 到 J7 及采样时间即表示模拟服务已就绪。第一次体验无需接机械臂、联网或填写密钥。

| 入口 | 模式 | 作用 |
| --- | --- | --- |
| [8777](http://127.0.0.1:8777/) | 离线模拟 | 查看虚拟机械臂，使用本地模拟 GPT 查询状态 |
| [8778](http://127.0.0.1:8778/) | 实机只读 | 从 can0 接收七轴反馈 |
| [8787](http://127.0.0.1:8787/) | DeepSeek 模拟 | 用中文操控模拟关节与模拟夹爪 |
| [8788](http://127.0.0.1:8788/) | DeepSeek 只读 | 用中文查询实机状态 |

后两个入口需另行运行 `bash deepseek.sh start`。请在 Ubuntu 桌面弹出的密码框输入自己的 DeepSeek API 密钥。非思考模式已开启，中文请求可能计费。请勿把密钥粘贴到网页或提交到 GitHub。

**本版网页不执行实机抓取。** 实机页仅接收状态。相机定位和夹爪中心尚未验收，手动测得的七轴活动范围不能替代电机保护。

## 检查与退出

运行 `bash run.sh check` 进行离线自检。交接前确认服务无人共用，再停止自己启动的服务。

```bash
bash deepseek.sh stop
bash run.sh stop
```

[中文说明书 PDF](docs/NERO-Ubuntu.pdf) 包含截图、CAN 配置、限位表、WebSocket 示例和故障排查。[离线 HTML 版](docs/NERO-Ubuntu.html) 下载后可在浏览器打开并复制命令。
