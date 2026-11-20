# 功能支持

所有镜像使用[完整开发板配置](../get-started/build-configuration.md)。

## 可用状态

| 标记 | 含义 |
|---|---|
| 🟢 默认包含 | 默认构建已选择此功能所需的支持；使用时可能仍需配置 |
| 🟡 已实现 | 已有驱动或协议实现 |
| 🟠 开发中 | 集成尚未完成 |
| 🔴 未提供 | 本仓库未提供相应的 ESP32-S31 实现 |

这些标记描述[构建配置](../get-started/build-configuration.md)和驱动支持情况。

## 系统

| 功能 | 可用状态 | 备注 |
|---|---|---|
| Linux、Sv32 MMU 和 flash XIP | 🟢 默认包含 | 按 16 MiB flash 和 16 MiB PSRAM 配置 |
| 双核 SMP | 🟢 默认包含 | 两个 HP hart 均配置为运行 Linux |
| 持久化根文件系统 | 🟢 默认包含 | SquashFS 配合 JFFS2 可写层 |
| 可移动存储与 swap | 🟢 默认包含 | FAT/VFAT、内置 ext4、SD/MMC、USB 存储和 swap |
| 运行时覆盖层 | 🟢 默认包含 | 外设选择、引脚路由和设置保存 |
| CPU 动态调频 | 🟢 默认包含 | 共享的 80、160、240 和 320 MHz 策略 |
| CPU 空闲 | 🟢 默认包含 | 固件辅助的 WFI |
| LP 固件和邮箱 | 🟡 已实现 | remoteproc、PING/PONG、定时器和 GPIO 诊断 |
| Suspend-to-idle | 🟡 已实现 | LP 定时唤醒诊断使用 HP CPU 轮询 |
| 定时深度休眠 | 🟡 已实现 | 定时唤醒使用冷启动路径 |
| 正常关机 | 🟡 已实现 | 不设置定时唤醒；通过外部复位或重新上电启动 |
| Suspend-to-RAM 和 LP GPIO 唤醒 | 🟡 已实现 | 已有定时/GPIO 唤醒路径 |

Linux、LP 固件和 OpenSBI 使用一致的休眠协议定义。命令和唤醒源设置见
[电源管理](../api-guides/power-management.md)。源码参考：
[Linux 休眠结构](https://github.com/GrieferPig/linux-esp32-s31/blob/v6.18-esp32-s31/include/linux/soc/espressif/esp32s31-lp-protocol.h)、
[OpenSBI 检查](https://github.com/GrieferPig/opensbi-esp32-s31/blob/v1.9-esp32-s31/platform/generic/espressif/esp32s31/services.c)。

## 无线

| 功能 | 可用状态 | 备注 |
|---|---|---|
| Wi-Fi STA | 🟢 默认包含 | mac80211/cfg80211 单 STA；`iw`、`wpa_supplicant` |
| 蓝牙 | 🟢 默认包含 | BTstack 配合直接 HCI；另有 Linux HCI 前端可选 |
| AP、AP+STA 和受保护 AP | 🔴 未提供 | 当前 SoftMAC 前端不公开这些模式 |
| 软件监听 | 🟠 开发中 | 共用 STA 过滤接收路径，不是完整混杂捕获 |
| 企业认证 | 🟠 开发中 | 没有 EAP 厂商凭据接口 |
| 活动 Wi-Fi 挂起 | 🔴 未提供 | 接口运行时返回 `EBUSY`，没有活动连接恢复实现 |

提供的根文件系统使用 BTstack。尝试使用 BlueZ 还需要选择 Linux HCI 前端，
并修改 rootfs 软件包及 post-build 设置：当前 post-build 脚本会删除 BlueZ、
D-Bus 及相关库文件。仅选择 BlueZ 软件包并不足够。见 [post-build 删除规则](https://github.com/GrieferPig/esp32-s31-linux/blob/main/buildroot-external/board/esp32-s31/post-build.sh)。

可用的配置方式见 [Wi-Fi 与蓝牙](../api-reference/radio/index.md)和
[进阶 Wi-Fi](../api-guides/wifi-advanced.md)。

## 外设

| 功能 | 可用状态 | 备注 |
|---|---|---|
| GPIO 和 UART0 控制台 | 🟢 默认包含 | GPIO 字符设备及 UART0 控制台 |
| 可选 UART | 🟡 已实现 | UART1/2 路由及 UART3 DMA；预置 UART3 HIL 用例使用内部回环 |
| I2C0/I2C1 | 🟡 已实现 | 已实现长传输分批处理 |
| GPSPI2/GPSPI3 主机 | 🟡 已实现 | 8 位字；数据线设置取决于控制器及所选设备 |
| GPSPI 目标端 | 🟡 已实现 | DMA 传输最长 4096 字节 |
| I2S/TDM | 🟡 已实现 | 播放/采集和可配置帧格式；预置覆盖层使用外部 BCLK/WS |
| SD/MMC | 🟡 已实现 | 插槽接线和总线宽度由覆盖层选择 |
| 以太网 | 🟡 已实现 | 需要匹配的外部 PHY 配置和接线 |
| USB gadget | 🟡 已实现 | 标准内核包含 ACM/ECM configfs 支持；运行时需选择功能；不在标准 HIL 测试范围内 |
| USB 主机 | 🟢 默认包含 | 默认选择主机控制器及存储支持 |
| AHB/AXI GDMA | 🟡 已实现 | 两个 DMA 提供者均已内置，由相应外设驱动使用 |
| 定时器、PWM 和脉冲计数器 | 🟡 已实现 | 每个定时器组的定时器 1 为 CPU 空闲功能保留 |
| 模拟和传感器模块 | 🟡 已实现 | ADC、DAC、触摸和比较器通过 IIO 提供接口；温度通过 hwmon 提供接口 |
| 看门狗、NVMEM、RNG 和加密 | 🟡 已实现 | 已接入各自的 Linux 子系统 |
| TWAI/CAN | 🟡 已实现 | 已有 SocketCAN 绑定和覆盖层 |
| RMT | 🔴 未提供 | 仓库中没有 ESP32-S31 的驱动或设备树节点 |

配置方法见[使用外设](../user-guides/peripherals.md)，API 设置和传输限制见
[外设参考](../api-reference/peripherals/index.md)，默认 GPIO 分配见
[模组和开发板](../hw-reference/modules-and-boards.md)。
[覆盖层目录](overlay-catalog.md)列出可选控制器。

## ESP32-P4 rev1.3

以下结果适用于连接 5 英寸 Raspberry Pi Touch Display 2 的 Waveshare ESP32-P4-WIFI6-DEV-KIT。使用 `make TARGET=esp32p4 p4-linux` 构建 Linux 和 Buildroot，再用 `p4-fit` 打包原生 U-Boot。P4 镜像不依赖 ESP-IDF。冷启动测试使用 EN 硬复位。

| 功能 | 板上验证 |
|---|---|
| U-Boot、Linux 和 Buildroot | 多次 EN 冷启动经默认 USB Serial/JTAG 控制台进入双核 Linux shell。文件、管道和 tmpfs 测试通过，16 KiB 控制台输出逐字节一致。重编的 SPL 和 U-Boot proper 通过 64 KiB PSRAM 交接区加载 65,281 字节 DTB 并进入 shell |
| I²C1、MIPI DSI 和 GT911 | 先前已在 GPIO7/GPIO8 验证 720×1280 RGB565 帧缓冲、扫描中断、GT911 和背光。之后两轮 EN 测试中，借用 I3C 的旧式 I²C 模式读取面板 MCU 的 ID，0x45 在发出寄存器号前就返回地址 NACK。GT911 和 ES8311 在同一引脚应答，先前通过的镜像也复现了故障。这些启动中，帧缓冲和触摸驱动因依赖设备未就绪而延迟探测。 独立 ESP-IDF 固件使用硬件 I²C1 在 GPIO7/GPIO8 上以 100 kHz 复测，两次 EN 复位后 0x45 均未应答。同总线的 GT911 和 ES8311 均应答，ES8311 ID 寄存器返回 0x83。重新上电后，0x45 成功绑定面板控制驱动，帧缓冲读出 1,843,200 字节，背光可调并恢复原值，两秒内扫描中断增加 120 次。再次 EN 复位后 GT911 仍能注册，但配置和触摸寄存器读写有超时，6 秒采样内未收到触摸事件。 |
| I²C0 | 测试设备树把原 GPIO7/GPIO8 路由到 HP I²C0。32 次组合传输均读到 GT911 ID，并读出 ES8311 的两字节 ID。空地址返回 ENXIO，紧接的 GT911 传输通过。IRQ44 共触发 36 次 |
| LP I²C | GPIO7/GPIO8 以 100 kHz 在两次 EN 硬复位后分别通过 32 次 GT911 读取、ES8311 ID、NACK 恢复，以及 15、16、17、32、40 字节 GT911 读取。16 字节 FIFO 满时须设置硬件 NACK 才会完成 STOP。标准设备树选择 HP I²C1 |
| microSD 和 USB 2.0 高速主机 | 分别识别 SD 卡和经集线器连接的 U 盘，每个设备独立重复读取 1 MiB，散列一致。两次 EN 硬复位后，4 位 microSD 均协商为 40 MHz 高速模式。同一组 32 MiB 缓冲读取从 20 MHz 时的 9.11 MiB/s 提升到 17.79–17.80 MiB/s，4 KiB 随机读取延迟中位数从 0.99 降到 0.77 ms。两次各 16 MiB 读取的散列与 20 MHz 基线一致。插槽 1 的枚举时钟仍为 400 kHz，随后仍为 20 MHz。 USB 高速主机使用同一个集线器和 U 盘对照了缓冲 DMA 和描述符 DMA。128 KiB 请求的 32 MiB 缓冲读分别为 12.07 和 12.09 MiB/s，两轮 16 MiB 哈希一致。两种模式空闲时均收到约 8,000 次主机中断每秒。缓冲 DMA 下解绑外接集线器后，两秒内的主机中断从 16,298 次降到零；重新绑定后 U 盘读取回归通过。 |
| USB 2.0 全速设备 | 测试设备树把调试接口设为固定设备角色，Windows 枚举为 COM12。两次 EN 复位和一次 gadget 解绑再绑定之后，双向各 8,193 字节的校验均一致。恢复默认设备树后，USB Serial/JTAG 和高速 USB 存储回归通过。全速主机模式尚未实测 |
| RMII 以太网 | 默认集成镜像两次 EN 硬复位后均协商为 100 Mbps 全双工并取得 IPv4 DHCP 租约。每次发送 32 个 1,472 字节请求均完整回包。另一次发送 70 个同尺寸请求时并行读取 microSD 和 U 盘各 3 MiB，收发错误和丢包计数均为零。EMAC 使用 64 KiB 独立 SRAM 池。JTAG 读到 RX/TX 描述符基址 0x4ff04000/0x4ff05000，缓冲区地址 0x4ff08000/0x4ff0c000，确认了地址转换。通用保留内存检查把 CPU 别名与 DMA 地址范围比较，启动时仍会提示地址越界。早期镜像也通过了 IPv6 和 PTP 时钟测试。 |
| I²S 和 ES8311 | I²S0、I²S1 和 I²S2 均通过 48 kHz 麦克风采集和 codec 全双工数字回环测试，播放和采集各 47,872 帧。默认使用 I²S0，I²S1 和 I²S2 通过各自的测试设备树使用同一组 codec 引脚。扬声器输出尚未实测 |
| 定时器组看门狗、PCNT 和 AHB GDMA | 两个看门狗分别通过启动、喂狗和解除。PCNT 实测 SDIO CLK 和 CMD 边沿。GDMA 音频传输及 SRAM、PSRAM 各一次 1 KiB 按字节验证通过。两轮内核 dmatest 各完成 16 次随机偏移复制，均零失败 |
| AXI GDMA | 三组通道各完成 SRAM 和 PSRAM 的 1 KiB 复制，以及 PSRAM 的 1 KiB 填充。逐字节比较均通过，三路 RX 中断均触发。内核 dmatest 的 16 次随机偏移复制全部通过。外设触发传输尚未实测 |
| 2D-DMA | 两次 EN 复位后，两组通道均通过 SRAM 和 PSRAM 的连续及跨行 DMAengine 传输。32 KiB PSRAM 复制及目标行间空隙逐字节验证通过，每组收到四次 RX 完成中断。内核 dmatest 的 16 次随机偏移复制全部通过 |
| GPSPI2 和 GPSPI3 | 两路 PIO 主控分别在 P6 GPIO21 做矩阵回环，每路两次 EN 复位均通过 72 次逐字节验证。覆盖四种 SPI 模式、100 kHz 至 2 MHz 和 1 至 127 字节长度。每轮触发 96 次 SPI 中断。外接设备和 DMA 尚未实测 |
| LP-SPI | 两次 EN 复位后，主控在 GPIO3 通过低功耗矩阵回环各完成 72 次逐字节验证，覆盖四种模式和 100 kHz 至 2 MHz。每轮触发 96 次 LP-SPI 中断。低功耗引脚路由调整后，LP I²C 的不同长度读取和 NACK 恢复再次通过 |
| HP UART1 至 UART4 | 四路 PIO 串口分别通过 GPIO3 矩阵回环，在 1,200 至 921,600 波特率下各收发 5,702 字节，termios 回读、逐字节比较和传输时长均通过。UART4 在第二次 EN 复位后复测通过。默认控制台仍为 USB Serial/JTAG |
| LP UART | 两次 EN 复位后，GPIO3 低功耗矩阵回环都在 9,600、115,200 和 921,600 波特率下收发 5,605 字节且逐字节一致。termios 回读和传输时长与设定波特率相符。JTAG 确认 XTAL/2 时钟源和 GPIO3 路由，HP UART4 回归也通过 |
| 片上温度传感器 | hwmon 读取约 37.8°C。调低告警阈值触发一次硬件中断，恢复阈值后告警清除 |
| LEDC PWM | 通过设备树选择 GPIO3 作为通道 0 输出并用 PCNT 实测约 999 Hz。25%、75%、0%、100% 和关闭输出通过。可选输出配置不占用默认引脚 |
| 电机控制 PWM | 两组各实测 1 kHz 和 25% 占空比，硬件捕获分别返回 1 ms 和 250 μs。验证了独立开关同一计时器的一对输出 |
| RMT 脉冲收发 | 镜像内置的 LIRC 驱动经 GPIO3 回环读回全部 5 段脉冲，时长与设定完全一致。默认设备树保留该引脚 |
| AES 和 SHA | 13 个硬件已知答案测试全部通过，覆盖 7 种 SHA、交错哈希状态，以及 AES-128/256 的 ECB、CBC 和 CTR |
| TWAI 经典 CAN | 三个控制器均经 GPIO3 自收回环，通过 500、125 和 10 kbit/s 的标准帧、扩展帧和远程帧测试。每个控制器发送、接收各 9 帧，错误计数为零。外部收发器及总线待验证 |
| RSA 和 ECC | RSA-2048/4096 的加密结果与独立测试向量一致，解密成功。P-256 ECDH 公钥和共享密钥正确，并拒绝无效对端点 |
| 定时器组计数器 | 四个 54 位通道均通过最大值装载、越界检查、1 MHz 递增以及 500 kHz 递减回绕测试。两路看门狗的 ioctl 测试也通过。四路中断均通过 Counter 字符设备上报单次及 80 ms 周期报警，事件携带当前计数值。解除报警后无后续事件。 |
| RTC 计数器 | EN 硬复位后成功读取单个 48 位计数器。默认 RC 慢时钟连续三次实测约 125.4 kHz。JTAG 确认了两组硬件快照和已开启的寄存器时钟 |
| LP SAR ADC | 两次 EN 硬复位后，IIO 均识别 ADC1 的四路排针输入。经共享模拟 I2C 主控载入 eFuse 偏移后，GPIO23 弱下拉为 27–37，弱上拉为 4095。解绑再绑定后偏移重新载入，弱下拉为 42–55。温度传感器阈值报警也通过。ADC2 和电压换算尚未实测 |
| HP SAR ADC | 两次 EN 硬复位后，ADC1 的单路、三路、四路配置均通过 AHB DMA 以约 1 kHz 采集超过 2,000 帧 IIO 数据。GPIO23 弱下拉读数为 0–24，弱上拉为 4095。两轮各收到 66 次 RX 中断。停止 HP 采集后，LP 单次读取恢复正常。 |
| 像素处理加速器 | 两次 EN 硬复位后，原生 V4L2 RGB565 通过了最高 640×480 的 90° 旋转、水平和垂直镜像以及 2 倍和 1.5 倍缩放。交替运行 SRM 与内存拷贝时，两组 2D DMA 的连续和跨行拷贝均通过。使用两条 DMA 通道做寄存器级验证，RGB565 矩形填充均通过。720×1280 V4L2 测试分配第二张图像时遇到连续 PSRAM 不足。混合模式尚未实测。 |
| UHCI UART DMA | UART4 可选设备树把 AHB GDMA 通道对 2 分配给 UHCI，并保留低功耗 ADC 单次读取。GPIO3 回环每次打开分别收发 22,099 字节，覆盖 1,200 至 921,600 波特率，其中 16,397 字节的连续传输跨越了 RX 环形缓冲区。最终测试连续两次打开，累计收到 38 次 RX 和 34 次 TX DMA 中断。标准设备树保留高性能 ADC 缓冲采集。外部串口设备和 UART0–3 的 DMA 路径尚未实测。 |
| I3C 主控 | GPIO4/5 可选设备树注册了纯 I3C 总线，空总线的 RSTDAA、DISEC 和 ENTDAA 共收到三次硬件响应。在 GPIO7/8 的旧式 I²C 模式下，两次 EN 硬复位均通过 32 次 GT911 组合读、ES8311 两个 ID 寄存器、最长 128 字节 FIFO 读取以及地址 NACK 后恢复。每轮探测后收到 43 次传输中断。原生目标枚举及 SDR 数据传输尚未实测。 |
| PARLIO | 使用专用设备树做 GPIO 矩阵回环，两次 EN 硬复位后均通过用户态 DMAengine 帧测试。覆盖 1 MHz 下的 1、2、4 位总线、最长 4,096 字节的帧、单独发送、接收时钟超时后的恢复，以及持有文件描述符时解绑再绑定。SDMMC 在 CPU1 处理了中断，PARLIO TX 中断迁到 CPU1 后帧测试也通过。恢复默认设备树后复测通过 HP ADC1 和两种存储设备。外部对端及 8、16 位布线待验证。 |
| JPEG 解码器 | 默认内核通过 V4L2 mem2mem 提供 JPEG OUTPUT 和 GREY CAPTURE。两次 EN 硬复位后逐点验证了 16×16、32×24、320×240 和 1024×1024 基线灰度图，也覆盖了未对齐的扫描段起始偏移。编码尺寸和实际帧内容不一致时，驱动返回空的错误缓冲区，同一队列的下一帧恢复正常。JPEG 和 PPA 的用户态测试并行运行通过。寄存器级测试模块验证了两组 2D-DMA、JPEG DONE 和 DMA EOF 中断及缓冲区边界。彩色解码和编码仍待移植。 |
| ESP-Hosted C6 | 失败的探测中功能 1 未就绪。卡接受 IOE=0x02，随后读取 IOR=0x00。独立的 ESP-IDF 主机在 1 位 400 kHz 下复现了这两个值。同一接线上，GPIO 发送只读 CMD52 在重新初始化后收到了 CRC 正确的 R5，两轮未写 IOE 的对照分别在 41 ms 和 62 ms 处观察到超时。62 ms 时，GPIO 和 MMC 主控发送 CMD5 也均超时。P4 端 GPIO54 仍为高，空闲时钟仍有跳变。C6 端固件状态和供电电压尚未测得。原理图显示 C6 的 BOOT 和 UART 接至 P2。重新上电后，Linux 枚举出 0092:6666 和 0092:7777 两个功能，默认 ESP-Hosted 驱动探测两者均超时。随后 EN 复位在卡初始化阶段出现超时和 CRC 错误，重新扫描控制器后未枚举出任何 SDIO 功能。运行时用旧版 ESP-Hosted-FG 提交 47a14ad 做对照，定时器调用已适配 Linux 6.18。重新扫描后 FG 绑定功能 1，读回 IOE=0x02 和 IOR=0x02，并成功发送 OPEN_DATA_PATH。随后读到 INTx=0x02，包长度、状态寄存器和 credit token 都为零。未收到 FG 初始化事件，也未出现控制设备、网络端口或蓝牙 HCI。恢复默认 NG 后，在同一张已枚举的卡上探测两个功能均返回 EINVAL。Wi‑Fi 和 Windows 蓝牙对端尚未验证。 |

### P4 以太网发送性能

SRAM 发送环只有 8 项，原先的发送完成中断间隔是 25 帧。队列可能在产生完成中断前停下，只能等 5 ms 的定时器回收描述符。P4 驱动现在每发送 4 帧请求一次完成中断。短突发仍由定时器处理，SRAM 发送环大小保持 8 项。

同一次 EN 硬复位后，按 4、25、4 帧间隔做 MAC 内部回环对照。每轮发送 4,096 帧，每帧负载 1,500 字节，内容全部匹配且无重复。25 帧配置为 15.39 Mbps，延迟 p95 为 16.78 ms。4 帧配置为 39.22–39.35 Mbps，延迟 p95 为 3.35 ms。这是在同一个 MAC 上同时收发的本地测量。

经相同路由到 Windows Wi-Fi peer，8 MiB TCP 发送实测从 13.17 提升到 46.91 Mbps，接收从 33.31 提升到 43.23 Mbps。发送期间两核合计 CPU 占用从 3.53% 升到 22.22%，最低可用内存从 7,972 KiB 降到 7,924 KiB。另一次默认配置测试测得发送 31.41 Mbps、接收 44.50 Mbps。对照期间以太网收发错误和丢包计数无增量。

两次 EN 硬复位后均通过 DHCP 和满 MTU 的 ping 测试。第二次启动时并行缓冲读取 microSD 和 U 盘各 64 MiB，分别达到 15.25 和 8.40 MiB/s。发往以太网网关的 100 个请求全部返回，错误和丢包计数无增量。两种存储设备独立读取 16 MiB 的哈希与基线一致。

### P4 存储性能与 USB 自动挂起

40 MHz microSD 以 128 KiB 请求缓冲读取 256 MiB，持续吞吐为 18.04 MiB/s，两核合计 CPU 占用为 42.64%。可用内存从 8,944 KiB 降至最低 7,420 KiB，释放读缓冲区和页缓存后回到 8,908 KiB。 使用启用运行时电源管理的镜像做同板对照，USB 活动与挂起时，microSD 分别为 18.05 和 18.12 MiB/s，两核合计 CPU 占用分别为 43.45% 和 29.79%。另一次 USB 挂起时测得 18.12 MiB/s 和 29.65%。

USB 高速主机使用总线挂起和时钟门控。采用控制器部分掉电时，恢复过程读到了设备模式，外接集线器随后断开。P4 使用时钟门控后，集线器和 U 盘保持连接；两者挂起后，两秒采样窗口内主机中断计数不变，总线活动时约为每秒 8,000 次。

USB 存储需要显式启用自动挂起。复测端口 `1-1.3` 上的 `sda` 时，先核对 USB 设备路径和 `/sys/class/block/sda/device` 指向的 SCSI 设备。将 SCSI 设备的 `power/autosuspend_delay_ms` 设为 2000，再将两个设备的 `power/control` 都设为 `auto`。等根集线器、外接集线器、USB 设备和 SCSI 磁盘的 `power/runtime_status` 都显示 `suspended`，在 `/proc/interrupts` 采样主机中断计数，再重新打开磁盘读取 4 KiB。重复三轮空闲和读取，比较读回内容。将两个设备的控制值设回 `on` 可测得总线活动时的访问延迟。两次 EN 硬复位后各完成三轮唤醒，4 KiB 样本内容一致。打开设备并读取共耗时 2.7–3.4 ms，挂起后则为 136–148 ms。U 盘一次和 microSD 两次各读取 16 MiB，SHA-256 均与基线一致。集线器从挂起状态出发，在读取两个存储设备各 3 MiB 的同时向以太网网关发送 70 个请求，全部收到回包，接口错误和丢包计数无增量。默认存储策略保持磁盘活动。
更重的负载下，两路存储同时计算散列并运行以太网流量时出现一次 no-MMU 分配失败。bFLT 进程请求连续的 512 KiB，系统虽有约 7.4 MiB 空闲内存，伙伴分配器却没有可用的 512 KiB 连续块。另一次读取 64 MiB microSD 后，启动 BusyBox applet 时也复现了相同失败，当时约有 9.1 MiB 空闲。USB 挂起时，以每次 256 KiB 读取 64 MiB，缓冲 pread 为 18.00 MiB/s、两核合计 CPU 占用约 39.5%，splice 经管道送往 /dev/null 为 18.19 MiB/s、约 17.8%。两者块请求数相差一个，吞吐接近 40 MHz 四位总线的上限。


Waveshare Touch Display 2 设备树原先为固件横屏旋转预留 900 KiB，为 OV5647 摄像头预留 3 MiB。原生 DSI 直接扫描竖屏帧缓冲，这块板没有接 OV5647。释放这两处未使用的预留后，启动时 Linux 可用内存从 18,364 增至 22,336 KiB。实际使用的帧缓冲、USB 与以太网 DMA 内存和 SD 时钟配置继续生效。

两次 EN 硬复位后均完成四轮各 64 MiB 的 microSD 读取和 32 次 BusyBox applet 启动，随后在向以太网网关发包的同时，分别对 microSD 和 U 盘的 16 MiB 数据并行计算 SHA-256。两轮散列均与基线一致，每轮 80 个请求全部返回，第二轮确认接口错误和丢包计数无增量。旧设备树下相同负载复现了 bFLT 的 order-7 连续内存分配失败。缩小内存分组和启用分配器防碎片策略的两项对照也复现了失败。两次测试均在面板未运行时读取 U 盘 64 MiB，旧设备树和释放内存后的设备树分别达到 11.77 和 12.02 MiB/s。此前间歇出现的面板 0x45 NACK 在两份设备树下均有复现。

## 测试

项目提供主机检查与开发板/对端测试程序。HIL 的 `usb-drive` 覆盖 USB 主机存储，不代表 gadget 或全部 USB 类别均受支持。命令、夹具及结果收集见[HIL 测试](../contribute/testing-hil.md)。

验收记录应包含镜像/提交标识、开发板和模组版本、接线、传输设置、命令、PASS/FAIL/SKIP 结果，以及恢复和清理证据。无线数据传输须记录对端，休眠结论须记录唤醒原因及电流。

### Flash 与持久化存储

当前布局的 persist 为 2120 KiB，内核和 rootfs 各为 6 MiB，没有 HIL 临时分区。固件更新应使用同布局的完整匹配集；更换布局先备份并重新安装。

发生 NOR 或 JFFS2 错误时，请保存完整启动日志、镜像标识和触发操作。`esp32s31-flash: ROM ... failed` 与 `S31 overlay: failed to mount persist as JFFS2` 分别指向 Flash 操作和 persist 挂载失败。根文件系统处于只读恢复环境时，不能承诺设置会保存。排查方法见[调试](../api-guides/debugging.md)。
