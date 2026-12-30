# Quectel Pi H1 QuecThing SDK

QuecThing SDK 为 Quectel Pi H1 上的 Linux C 应用提供移远云接入能力，支持设备认证、MQTT over TLS 连接、物模型属性上报、属性查询和控制指令处理。

仓库包含 OpenCPU 示例、平台适配代码、预编译库 `libqthsdk.a`、运行依赖和 AArch64 工具链。可直接在 Quectel Pi H1 上编译应用，无需重新构建系统镜像。

## 快速开始

在 Quectel Pi H1 的 Linux 终端中执行以下操作。开发板需通过以太网接入互联网，并已安装 Git、GNU Make、tar 和 gzip。

随包工具链和动态库适用于 AArch64，要求 glibc 2.38 或更高版本。可使用 `uname -m` 和 `getconf GNU_LIBC_VERSION` 检查系统架构与 glibc 版本。

### 1. 获取源码

克隆 [QPi-QTH-SDK 仓库](https://github.com/Quectel-Pi/QPi-QTH-SDK) 并进入工程根目录。

```sh
git clone https://github.com/Quectel-Pi/QPi-QTH-SDK.git
cd QPi-QTH-SDK
```

### 2. 配置示例

在开发者中心根据实际应用需求创建或选择产品，获取 ProductKey 和 ProductSecret。本示例使用以太网（MQTT）接入移远云，数据格式为物模型（TSL）。使用 Linux 已建立的以太网连接时，按下表修改本地工程。

| 文件 | 配置项 | 设置 |
| --- | --- | --- |
| [qthsdk_config.h](qthsdk/platform/qthsdk_config.h) | `CONFIG_CLOUD_ENABLE_NETWORK`、`CONFIG_CLOUD_ENABLE_ADAPTER` | 均设为 `0` |
| [Ql_iotMain.c](qth_app/Ql_iotMain.c) | `DEMO_PK`、`DEMO_PS` | 在 `CONFIG_CLOUD_ENABLE_DMPTYPE` 为 `1` 的分支中分别填写 ProductKey 和 ProductSecret |

> **注意**  
> 完成产品凭据和网络配置后，即可编译运行示例，验证设备能否上线。示例在每次连接成功时会自动上报一次开关状态（默认功能 ID `1`，类型 `BOOL`）。  
> 验证属性上报时，请核对产品已发布的物模型。若功能 ID 或数据类型不一致，请调整应用中的属性 ID 和编码函数，重新编译并运行。详见[接入指南](docs/connect-to-quecthing.md)。

### 3. 编译并运行

[makefile](makefile) 使用 `/opt/gcc/.qth-tc-installed` 判断随包工具链是否已安装。若 `/opt/gcc` 已存在但缺少该标记，执行 make 可能覆盖目录中的文件，请先确认目录用途。

若 `/opt/gcc` 不存在，请在工程根目录执行以下命令。首次编译需要 sudo 权限安装工具链，第二条命令将构建目录的所有权交还当前用户。

```sh
sudo make OPEN
sudo chown -R "$(id -u):$(id -g)" .output
```

若已安装工具链（`/opt/gcc/.qth-tc-installed` 已存在），请在工程根目录执行以下命令。修改配置或源码后，也使用此命令重新编译。

```sh
make clean && make OPEN
```

`make clean` 会删除 `.output/` 目录中的旧编译产物。清理成功后，`make OPEN` 会重新生成 OpenCPU 应用。

编译成功后，在工程根目录启动示例。

```sh
./.output/qth_linux.bin
```

日志出现 `recv dev event, event:2, result:0` 表示设备已连接移远云。可在开发者中心的设备详情页查看属性上报记录。按 `Ctrl+C` 退出。

> OpenCPU 应用使用 `OPEN` 目标。直接执行 `make` 会编译 `AT` 目标。两个目标使用相同的输出文件名。

## 工程结构

| 路径 | 说明 |
| --- | --- |
| [main_oc.c](main_oc.c) | OpenCPU 应用入口，调用 `qthsdk_main()` |
| [qth_app/](qth_app/) | 示例应用、事件回调及业务逻辑 |
| [qthsdk/cloud/](qthsdk/cloud/) | 云连接、设备管理和数据收发接口 |
| [qthsdk/kernel/](qthsdk/kernel/) | 物模型数据编码、日志等基础接口 |
| [qthsdk/platform/](qthsdk/platform/) | 功能配置与 Linux 平台适配 |
| [qthsdk/extdeps/](qthsdk/extdeps/) | 编译和运行所需的第三方依赖 |
| [mbedtls/](mbedtls/) | TLS 实现 |
| [tools/](tools/) | 板端编译工具链 |

## 应用开发

在 [Ql_iotMain.c](qth_app/Ql_iotMain.c) 中，`qth_main()` 负责初始化 SDK、设置产品信息和注册回调。应用通过以下回调处理云端交互。

| 回调 | 用途 |
| --- | --- |
| `devEventCb()` | 处理设备事件，例如连接成功后上报当前状态 |
| `sendCb()` | 根据数据包编号确认发送结果 |
| `ttlvRecvCb()` | 处理平台下发的属性写入请求 |
| `ttlvReqCb()` | 响应平台的属性查询请求 |

新增 C 源文件时，将相对于工程根目录的文件路径加入 [qth_app/makefile.mk](qth_app/makefile.mk) 的 `SOURCE_FILES`。属性编码和上报接口分别见 [quos_ttlv.h](qthsdk/kernel/quos_ttlv.h) 和 [qth_bus.h](qthsdk/cloud/common/qth_bus.h)，错误码见 [qth_errorCode.h](qthsdk/cloud/qth_errorCode.h)。

## 部署注意事项

- 保留 `.output/` 与 `qthsdk/extdeps/` 的相对位置，以便程序加载动态库。
- 在同一工作目录启动应用，保留该设备的 `qth_config.bin` 和 `qth_config_BAK.bin`。请勿跨设备复制认证文件。
- 仅在本地填写产品凭据。提交代码前检查源码变更，避免提交密钥、编译产物、设备配置和敏感日志。

# 技术支持与贡献

如在使用过程中遇到问题，欢迎在 [移远官方论坛](https://forumschinese.quectel.com/c/quectel-pi/58) 提交技术咨询，我们的技术支持团队将为您提供帮助。

欢迎提交 Issue 反馈问题或 Pull Request 贡献代码改进！
