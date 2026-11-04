# REST 与 MCP

AiNiee 桌面与自动化客户端共用后端处理服务，覆盖文档、图片、音频和视频任务。本文提供入口与流程概览，完整字段与示例以 [后端接口说明](https://github.com/NEKOparapa/AiNiee/blob/main/Backend/README.md) 和 [MCP 使用说明](https://github.com/NEKOparapa/AiNiee/blob/main/Backend/MCP.md) 为准。

## 启动与连接

源码环境安装后端依赖后，可在项目根目录运行：

```shell
python -m Backend --host 127.0.0.1 --port 3389
```

默认服务地址为 `http://127.0.0.1:3389`，运行后可访问 `/docs` 交互文档和 `/openapi.json`。

所有输入、输出路径指向**后端机器**上的文件，不会通过传入客户端路径自动上传文件。设置 `AINIEE_API_TOKEN` 后，请求需携带 `Authorization: Bearer <令牌>`；监听非本机地址必须设置令牌。

## REST 处理入口

| 类型 | 接口与流程 |
| --- | --- |
| 文档 | `POST /api/v2/read/document` → `POST /api/v2/translate` → `POST /api/v2/write` |
| 图片 | `POST /api/v2/read/image`；完整整图流程使用 `POST /api/v2/image/generate-pipeline` |
| 音频 | `POST /api/v2/read/audio`；完整流程使用 `POST /api/v2/audio/translate` |
| 视频 | `POST /api/v2/read/video`；完整流程使用 `POST /api/v2/video/translate` |

处理接口支持 `Prefer: respond-async`，返回 `202` 与任务信息。使用 `GET /api/jobs/{job_id}` 查询状态，`POST /api/jobs/{job_id}/cancel` 取消；`GET /api/queues` 查看队列。

文档、图片、音频、视频分别使用 `document`、`image`、`audio`、`video` 队列，同类任务串行，不同类可并行。返回 HTTP 200 仍需检查业务 `status` 和报告，确认是否部分失败。

## MCP 工具

MCP 地址为 `http://127.0.0.1:3389/mcp`，传输方式为 **Streamable HTTP**。应用设置中可开关 MCP 并复制连接地址。

| 工具 | 用途 |
| --- | --- |
| `submit_document_translation` | 提交文档翻译 |
| `submit_image_generation` | 提交整图翻译 |
| `submit_audio_translation` | 提交音频转录、翻译与字幕导出 |
| `submit_video_translation` | 提交视频音轨提取、转录、翻译与字幕导出 |
| `get_job` | 查询指定任务；按需包含结果 |
| `list_jobs` | 列出任务，可按队列筛选 |
| `cancel_job` | 取消任务 |
| `get_queues` | 查看各队列 |

提交工具返回任务 ID，通过查询工具获取进度与结果。`request_id` 可用于重复提交处理，字段约束与冲突规则见 [MCP 使用说明](https://github.com/NEKOparapa/AiNiee/blob/main/Backend/MCP.md)。

## 设置与输出

省略可选参数时使用对应接口的默认行为或已保存设置，显式请求参数覆盖本次操作，不修改全局配置。桌面与 API 的默认值可能不同；需要固定输出时，请显式指定格式、内容和目录。

音频 / 视频只向转录服务发送音频，视频默认音轨选择与时间对齐与桌面一致。自动发布包优先使用内置 FFmpeg / ffprobe；源码后端需在 PATH 中准备这两个工具。
