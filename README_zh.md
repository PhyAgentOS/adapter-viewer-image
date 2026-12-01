# Image Viewer

[English](README.md) | [简体中文](README_zh.md)

补丁版 `2.1.4` 包含当前锁定的 Quinn 依赖修复（`quinn-proto 0.11.19`、`quinn-udp 0.5.16`）。 本版仍对应 Forge 2.x / Dora 1.x。相对 1.x，Forge 2.x 属于 **BREAKING CHANGE**；对接节点前须对齐 Forge 库、节点及 Dora 版本。

## 节点接口与接线

将配置的 Dora 图像输入显示在本地窗口，支持原始图像和压缩图像。接线时将输入名与 dataflow 中的图像流对应起来。

| 运行入口 | 输入 | 输出 | 常见上游类型 | 常见下游类型 |
| --- | --- | --- | --- | --- |
| `image_viewer` | `image` (示例) | — | 传感器 / 仿真器 | 本地窗口 |

命令定义 · [Cargo.toml](Cargo.toml) (`image_viewer`)

端口定义 · [config.rs](src/config.rs) · [main.rs](src/main.rs)

示例接线

- [examples/dora_image_stream/dataflow.yaml](examples/dora_image_stream/dataflow.yaml) — `camera/image` → `image_viewer/image`

### Endpoint 注册与 Tool 映射

本仓节点通过 Dora 端口接入，未注册 Forge ToolEndpoint。

### 版本适用范围

| 分支 | 运行环境 | 对应版本源码 |
| --- | --- | --- |
| `master` | Forge 2.x | [Cargo.toml](Cargo.toml) · [接口实现](src/main.rs) |
| `stable/1.x` | Forge 1.x | [Cargo.toml](https://github.com/PhyAgentOS/adapter-viewer-image/blob/be6484de7a63b336e0490b5363eca918860265c1/Cargo.toml) · [接口实现](https://github.com/PhyAgentOS/adapter-viewer-image/blob/be6484de7a63b336e0490b5363eca918860265c1/src/main.rs) |

默认分支增加了 Forge 2 图像链示例与对应的输入缓冲处理。

## BREAKING CHANGE：Forge 2.x / Dora 1.x 迁移

本次从 Forge 1.x / Dora 0.4.x 升级需要协同部署。节点对接前必须对齐 Forge 包、Dora CLI/coordinator/daemon、本节点及上下游节点的版本；不支持在 Forge 1.x 部署中只替换单个节点。可执行产物也需要使用匹配环境重新构建和部署。仍使用旧技术栈的部署请保留在 `stable/1.x`。

本轮验证的 Python 基线为 `forge-msgs==2.1.0`、`Pillow==13.0.0`、`forge-common==2.1.0`、按需使用的 `forge-robot` / `forge-policy` / `forge-kinematics` / `forge-tool` 为 `2.0.0`，以及 `dora-rs==1.0.1`。同时遵守本仓库的 Python 和 SDK 平台要求。Forge 各包族独立发布，无需强行使用同一个版本号。Rust 节点继续使用已发布的 `forge_msgs` crate `2.0.0` 和 Dora `1.0.1`；Python Msgs `2.1.0` 不要求升级到尚未发布的 Rust `2.1.0`。消息命名空间 `forge_msgs.v1` 保持不变。

这里的 breaking change 指旧技术栈的部署迁移，不代表真机、真实模型或长时间运行已完成验收。实际测试和未完成项见[本轮验证报告](migration/msgs-2.1.0-report.json)。

独立的 Rust/Dora 实时图像查看工具，基于 `eframe`/`egui` 显示一路或多路图像流。

当前版本：`2.1.2`。

## 支持范围

- 输入 `forge_msgs.Image`：`rgb8`、`bgr8`、`mono8`、`16UC1`、`32FC1`。
- 输入 `forge_msgs.CompressedImage`：JPEG、PNG（使用受资源限制的 `image` 解码器）。
- 兼容 legacy raw bytes，可在配置中指定宽、高、通道数及 BGR 排列。
- 每路输入创建独立窗口，关闭某一路窗口后，本次运行会忽略该路后续帧。
- Viewer 内置 latest-only：接收线程在解码前按 input 覆盖旧的待处理帧，独立解码线程只取每路最新帧；UI mailbox 仍只保留每路最新待显示帧，不依赖 Dora 队列配置。
- 双渲染后端：默认 WGPU（Linux 通常走 Vulkan），可切换到 Glow/OpenGL。

## 项目结构

```text
image_viewer/
├── Cargo.toml
├── Cargo.lock
├── LICENSE
├── CHANGELOG.md
├── CONTRIBUTING.md
├── RELEASING.md
├── config/
│   └── viewer.example.yaml
├── examples/
│   └── dora_image_stream/
├── scripts/
│   └── package_release.sh
├── src/
│   ├── config.rs
│   ├── input_size.rs
│   ├── latest.rs
│   ├── observability.rs
│   └── main.rs
└── tests/
    └── delivery_paths.rs
```

Cargo package 名为 `forge-tools-image-viewer`，交付二进制名保持为 `image_viewer`，因此现有 Dora dataflow 可继续使用：

```yaml
path: image_viewer
```

## 环境要求

- Rust 1.97.1 或更新的 stable 工具链。
- Dora 运行环境。
- 能访问 crates.io 以获取 `Cargo.lock` 固定的公开依赖；准备好 Cargo 缓存后可使用 `--offline` 构建。
- Linux x86_64 或 ARM64/aarch64 桌面环境：X11 或 Wayland。
- WGPU 模式需要可用的 Vulkan/图形驱动；Glow 模式需要可用的 OpenGL/GLX/EGL 驱动。

Ubuntu/Debian 构建环境可安装：

```bash
sudo apt install binutils build-essential file pkg-config libx11-dev libxkbcommon-dev \
  libwayland-dev libgl1-mesa-dev libvulkan1
```

使用 NVIDIA GPU 时还需要与当前内核匹配的 NVIDIA 驱动。`nvidia-smi` 失败通常表示驱动层不可用，并非 Viewer 图像解码问题。

## 编译

在项目根目录执行。

开发构建：

```bash
cargo build --locked --bin image_viewer
```

产物：

```text
target/debug/image_viewer
```

Release 构建：

```bash
cargo build --release --locked --bin image_viewer
```

产物：

```text
target/release/image_viewer
```

安装到当前用户的 `PATH`：

```bash
install -Dm755 target/release/image_viewer ~/.local/bin/image_viewer
```

## 打包交付

执行标准打包脚本。未设置 `TARGET` 时默认构建 Linux x86_64：

```bash
bash scripts/package_release.sh
```

在 Linux ARM64/aarch64 主机上构建 ARM64 产物：

```bash
TARGET=aarch64-unknown-linux-gnu bash scripts/package_release.sh
```

脚本仅接受 `x86_64-unknown-linux-gnu` 和 `aarch64-unknown-linux-gnu`，使用锁文件进行 release 构建，清理旧 `dist/` 内容，并且只生成用户二进制：

```text
dist/image_viewer
```

安装该二进制：

```bash
install -Dm755 dist/image_viewer ~/.local/bin/image_viewer
```

两种架构的产物都是动态链接的 Linux 二进制。官方发布工作流在对应架构的原生 runner 上使用 Ubuntu 20.04 容器构建，发布基线为 glibc 2.31；部署系统需要兼容 glibc 2.31，并提供产物所需的动态库、X11/Wayland、Vulkan/OpenGL 驱动及 Dora 运行环境。动态依赖不会打入归档，通常包括系统 C/C++ 运行库、X11/Wayland 与 `libxkbcommon`，以及所选渲染后端使用的 Vulkan loader 或 OpenGL/EGL 库；具体清单以目标机器上的 `ldd dist/image_viewer` 为准。打包脚本使用 `file`、`readelf` 验证目标架构；发布前还需检查 `RPATH`/`RUNPATH`、`ldd` 报告的缺失动态库及最高 GLIBC 符号要求。

## 配置

推荐从交付示例复制：

```bash
cp config/viewer.example.yaml image_viewer.yaml
image_viewer --config image_viewer.yaml
```

配置文件查找顺序：

1. CLI：`--config /path/to/image_viewer.yaml`
2. 环境变量：`IMAGE_VIEWER_CONFIG=/path/to/image_viewer.yaml`
3. 内置默认配置

显式传入的 CLI 或环境变量配置路径不存在、不可读、YAML 非法或包含未知字段时，程序会直接报错，不会静默回退到默认配置。宽、高、通道数、重复 input 等非法值也会在 Dora 初始化前被拒绝。

示例：

```yaml
# 为空或省略时显示除 tick 外的所有输入。
images:
  - image/top
  - image/wrist

# wgpu（默认）或 glow。
renderer: wgpu

# 仅用于 legacy raw bytes。
width: 640
height: 480
channels: 3
bgr: false
```

CLI 参数可通过 `image_viewer --help` 查看：

- `--version`：输出 `image_viewer` 版本并退出。
- `--config <PATH>`：配置文件路径。
- `--input-id <ID>`：临时只显示指定 input。
- `--width <W>`、`--height <H>`、`--channels <C>`：显式覆盖 legacy raw bytes 尺寸/通道参数，包括覆盖成默认值 `640/480/3`。
- `--bgr`：强制将 legacy 三通道输入按 BGR 解码。
- `--renderer <wgpu|glow>`：临时覆盖 YAML 中的渲染后端。

渲染后端优先级：

```text
--renderer > YAML renderer > wgpu
```

## 可选延迟观测

仅 `FORGE_OBSERVABILITY=1` 启用。Viewer 在 Dora INPUT 到达后、过滤/解码/mailbox
之前读取 Forge v1 metadata，统计 `forge_hop_latency_seconds` 和
`forge_e2e_latency_seconds`。计数包含之后被过滤或解码失败的 INPUT，不能当作显示帧数。
没有 metadata 的旧发送端仍可用，只记录 `missing_context`，不伪造零延迟。

- 摄像头和 Viewer 均需开启；摄像头以本次 publish 为 origin，因此直连时 hop 与 E2E 相同。
- 观测不包含相机采集到 publish 的时间，也不包含 Viewer 的解码、排队、纹理更新或物理显示。
- 每 5 秒在独立线程向 stdout 输出区间聚合和有界诊断，输入停止时仍输出空区间。
- 指标名称遵循 seconds 约定，但本地文本的 `sum_ns/min_ns/max_ns/le_ns` 明确使用纳秒；
  平均毫秒为 `sum_ns / count / 1_000_000`。桶是累积上界，不能从中声称精确 P99。
- 退出时尝试导出最后区间，最多等待 250 ms；慢/断开的日志读取端可能导致日志丢失。
  这不是可靠持久化 exporter，也没有端到端性能预算保证。
- 默认关闭，不创建观测线程、不读取观测时钟。该开关不影响 Arrow schema 和业务处理。

本项目依赖 crates.io 上的 `forgelab_common >=2.1.0,<3`，`Cargo.lock` 固定具体版本，
不需要本地 Common 源码或 patch。无论是否启用运行时观测，都使用相同构建方式：

```bash
cargo build --locked --bin image_viewer
cargo test --locked
cargo clippy --locked --all-targets --all-features -- -D warnings
```

实际 dataflow 的观测配置见
[`examples/dora_image_stream/README.md`](examples/dora_image_stream/README.md#延迟观测)。

## 资源限制

为避免异常消息导致整数溢出、无界内存分配或过量原生窗口，运行时执行以下限制：

- 单边最大 `8192` 像素，且总像素数不超过 `33,554,432`。
- 原始图像数据最大 `128 MiB`；压缩输入最大 `64 MiB`。
- 解码前最多 `16` 路待处理帧，每路一帧，可见 Arrow backing buffers 的估算总量上限 `256 MiB`；同一消息中的共享分配去重计量。外部 allocator 的隐藏容量不可知，因此这不是精确 RSS 上限。正在解码的一帧独立于待处理预算。
- JPEG/PNG 解码器分配预算最大 `128 MiB`。
- 每个进程最多接受 `16` 个成功解码的不同 input ID，ID 最长 `256` 字节。
- 待显示 RGB mailbox 总量不超过 `256 MiB`，现存纹理总量不超过 `67,108,864` 像素。
- legacy raw bytes 仅接受 `1` 或 `3` 通道，数据长度必须与配置完全一致。

超出限制的帧会被拒绝；同一路 input 的首个解码错误会写入标准错误。

## Dora 示例

`examples/dora_image_stream/` 提供 `usb_camera -> image_viewer` 联调链路。先构建本项目 debug 二进制，并确保独立的 `usb_camera` 二进制位于 `PATH`：

```bash
cargo build --locked --bin image_viewer
cd examples/dora_image_stream
dora run dataflow.yaml
```

根据设备修改 `camera.yaml`。该示例固定引用 `target/debug/image_viewer`；release 部署建议将 dataflow 中的 path 改为已安装到 `PATH` 的 `image_viewer`。

### Latest-only 预览策略

预览优先显示新画面，不保证每帧都被处理。Viewer 自身实现两级有界缓存：

```text
Dora INPUT → 接收/观测 → 每路最新未解码帧 → 独立解码线程 → 每路最新 RGB 帧 → UI
```

接收线程不做 JPEG/PNG 解码，按 input ID 覆盖待处理帧。解码线程每次只取一个输入；
其他输入仍保留在队列中，可以继续被新帧覆盖。替换不改变该输入的排队位置，因此高频一路
不会饿死已在等待的其他路。正在解码的一帧不会被强制取消。

此前只有解码后的 mailbox 是 latest-only，接收线程还同步解码，旧消息因而积压在 Dora
队列里。现在 latest-only 是 Viewer 的固有行为，使用普通 `image: camera/image` 映射即可，
无需 `queue_size`/`queue_policy`，也与 `FORGE_OBSERVABILITY` 开关无关。

正常停止时丢弃未解码帧、唤醒解码线程，并尽力打印累计 `replaced_before_decode`。
观测的 hop/E2E 仍止于接收边界，不包含新增的解码前等待、解码或显示时间；更低的 hop
不等于更高的解码 FPS，也不等于同样低的屏幕延迟。该策略不适用于完整逐帧录制。
Dora 自身仍有传输缓冲；如果接收线程本身也处理不过来，Viewer 无法消除上游积压。

在其他 dataflow 中使用：

```yaml
nodes:
  - id: image_viewer
    path: image_viewer
    inputs:
      image/top: camera_top/image
      image/wrist: camera_wrist/image
    args: --config image_viewer.yaml
```

## 渲染后端与故障排查

默认 WGPU 初始化失败时可切换到 OpenGL：

```bash
image_viewer --renderer glow
```

诊断硬件 OpenGL 驱动问题时可临时使用 Mesa 软件渲染：

```bash
LIBGL_ALWAYS_SOFTWARE=1 image_viewer --renderer glow
```

如果 NVIDIA 驱动整体失效，WGPU 与 Glow 都可能无法启动，应先检查：

```bash
nvidia-smi
journalctl -k -b | grep -Ei 'nvrm|xid|nvidia'
```

## 测试与交付检查

无需摄像头的测试：

```bash
cargo test --locked
```

格式、静态检查与依赖审计：

```bash
cargo fmt --check
cargo clippy --all-targets --locked -- -D warnings
cargo audit
```

`tests/delivery_paths.rs` 会校验严格 CLI 行为、配置、示例、打包脚本及稳定的 package/binary 名称，避免交付路径在重构时意外失效。

## 已知限制

- 必须运行在可创建原生窗口的桌面会话中；纯 headless 环境不会自动降级为无界面 sink。
- 同一进程内不能通过再次调用 `eframe::run_native` 自动重建 `winit` EventLoop，因此后端 fallback 由配置或 CLI 显式选择。
- legacy raw bytes 的数据长度必须与 `width * height * channels` 完全一致。
- 后台 Dora 接收由 Dora event stream 驱动；进程退出时，操作系统负责终止仍阻塞在接收调用中的后台线程。

## 许可证

本项目由 X-ERA 以 Apache License 2.0 发布，完整文本见 `LICENSE`。依赖许可证在依赖变更和发布 review 中审计；项目许可证与源码材料由仓库及 GitHub 自动生成的 source archive 提供。


## Forge 2 / Dora 1 迁移

目标版本：`2.1.3`，当前为待验收改动。首轮验证组合使用 Dora 1.0.1、Rust Msgs 2.0.0 / Python Msgs 2.1.0、Common 2.1.0；依赖与构建工具以提交的锁文件为准。原有消息规范继续使用 `forge_msgs.v1`。

本轮要求：检查所有示例最终 YAML，使用 `dora validate <dataflow.yaml>` 验证，并实际执行消息往返。相机取流、资源释放和异常退出须分别验收；高吞吐图像链预热后连续测试至少 4 小时，覆盖慢消费者、扇出、退出与重启，记录实际内存占用。无硬件单测不能替代设备验收。

最终发布归档须先在声明支持的平台完成验收，记录源码与归档、可执行文件校验值；通过后发布同一份包，重建后重新验收。Linux 发布包仍需 Linux 验证，其他平台的开发测试不代表其已通过。

新增无硬件测试夹具，见 [图像链说明](examples/forge2_image_chain/README_zh.md)。测试运行器包含 adapter-forge-gateway，检查两路 WebSocket 图像并保留 Dora 运行日志。Dora 工作线程和解码线程失败会使进程返回失败。

## 分版本发布

**发布规则（强制）：** 合并版本/锁文件修改 → 在已审查提交上创建 annotated 版本标签 → 从该标签精确构建 → 校验产物 → 发布。禁止使用移动分支、未打标签的提交构建 Release，禁止覆盖已发布标签。

| 维护线 | 源码 | 节点/包版本 | 运行时 |
| --- | --- | --- | --- |
| Forge 1.x | `stable/1.x` | `1.x`，标签 `v1.X.Y` | Forge 1.x / Dora 0.4.x |
| Forge 2.x | `master` | `2.x`，标签 `v2.X.Y` | Forge 2.x / Dora 1.x |

**旧版版本号统一：** `stable/1.x` 原为 0.x 的节点以 **1.0.0** 发布，保留 Forge 1.x / Dora 0.4.x 依赖与运行行为。已有 1.x 版本保留。节点/包主版本与 Forge 兼容线一致，不再接受 0.x 发布标签。

两条线均从 `master` 运行 **Build versioned release**。先将版本和锁文件修改通过 PR 合并至对应源码分支，再在已审查提交上创建未占用的 **annotated** 标签，标签必须匹配包元数据。禁止移动已有标签或复用已发布版本。工作流使用自身已审查的发布工具与精确标签源码，旧标签无需包含新发布脚本。

```bash
# 替换为已存在、已审查、未发布且与源码元数据一致的标签。
TAG=v1.X.Y
gh workflow run release.yml --ref master -f release_line=1.x -f tag="$TAG"
TAG=v2.X.Y
gh workflow run release.yml --ref master -f release_line=2.x -f tag="$TAG"
```

流水线校验标签类型、源码提交、分支归属、源码版本及锁定的 Forge/Dora 兼容性；构建源码归档及项目支持的 wheel/sdist，检查 Python 分发元数据与 SHA-256，并创建或附加至 **GitHub Release 草稿**。不覆盖已发布 Release 或产物；发布前检查全部构建结果与验收依据。该流程不发布节点包至 PyPI。

设置 `build_binaries=true` 复用已有 Ubuntu 20.04 二进制工作流，保留原架构、CLI 和归档校验。也可直接运行 `build-ubuntu20.yml`，传入 `ref`、`version`、`release_line`；`ref` 必须为 annotated 标签，不能为移动分支。仅在所有选定任务通过后附加二进制产物。

源码归档保留标签中的文件；外部 SDK/submodule、模型下载与现场配置仍是独立前置条件。依赖或 SDK 构建失败不能视为发布验收通过。构建成功不代表单节点或串联 `dora run`、真机、真实模型、长稳态或回滚验收通过；每条验收链必须包含相同兼容线的 `adapter-forge-gateway`。Forge 2.x 属于 **breaking change**，整个部署的 Forge 库、节点版本与 Dora 必须对齐；1.x 保留在维护分支。

## 依赖维护

Cargo.lock 使用 quinn-proto 0.11.19 和 quinn-udp 0.5.16，修复已报告的 QUIC 漏洞。RustSec 审计继续启用，消息与设备接口保持不变。
