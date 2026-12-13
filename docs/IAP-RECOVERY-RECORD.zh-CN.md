# iScreenBar（CR26）IAP 引导模式卡死：纯软件根治修复与逆向确证记录

> 撰写日期：2026-12-13（本地）
> 关联报告：[IAP-STUCK-INVESTIGATION.zh-CN.md](IAP-STUCK-INVESTIGATION.zh-CN.md) · [PROTOCOL.zh-CN.md](PROTOCOL.zh-CN.md)
> 设备信息：BenQ iScreenBar（型号 CR26 / P/N 96-05-00009-G），SN `779619D40000`
> 最终状态：**已通过纯软件方式彻底根治**，灯体脱离主机独立冷启动与全部触摸按键功能恢复出厂状态。

---

## 1. 摘要与修复结论

- **背景**：承接 [IAP-STUCK-INVESTIGATION.zh-CN.md](IAP-STUCK-INVESTIGATION.zh-CN.md)（2026-12-12 报告），此前因 2026-12-06 协议实验中向正常态设备发送了 `0x25`（`01 F0 25 04 19`），导致灯体此后每次断电冷启动均停留在 `iScreenBar IAP` 引导模式、触摸按键全失效、脱离 Mac 纯电源无法点亮。原报告在未逆向 `0xA2–0xA5/0xA7` 细节的情况下，曾判断「软件层面无已知通路，仅剩官方售后或拆机 SWD」。
- **突破与确证**：2026-12-13 通过外部协议指纹检索 + 直接反汇编官方 App（`com.benq.cr26` v1.0.7 arm64 切片）机器码，100% 实锤该设备 IAP 协议为 **雅特力（ArteryTek）AT32 官方应用笔记 AN0007《AT32 IAP using the USB HID》**（V2.0.2）标准协议。
- **根治动作**：在停用后台常驻自研 App、确认灯体处于 `iScreenBar IAP` 引导模式后，先发只读查询 `5A A7 08 00 20 00` 实锤协议与真实 APP 基址 `0x08004000`，随后发送单条空 payload 结束指令 **`5A A4`**（`IAP_CMD_FINISH` / `.sendEnd`），设备返回 `5A A4 FF 00`（ACK）并成功将启动完成标志写回非易失存储。
- **验收结果**：彻底拔除 USB-C 线断电 >5 秒，直连 iPhone 充电头（纯电源、不连电脑）上电后，灯体正常点亮，电源、亮度±、色温±等全部触摸按键恢复响应，原有设置完好保留，**零拆机、零售后、零数据丢失完成根治**。

---

## 2. 核心突破与对原调查报告的 3 处关键纠错

### 2.1 协议归属确证
通过协议指纹交叉检索（`0x5AA0–0x5AA7` 大端命令字 + `0xFF00` ACK / `0x00FF` NACK + 64 字节无 ReportID HID 报文），并反向排除其他主流 MCU 厂商（STM32 / GD32 / Holtek / NXP / Nuvoton / WCH 等）后，确认该协议唯一吻合 **雅特力 AT32 AN0007《AT32 IAP using the USB HID》**。

### 2.2 对原调查报告的 3 处纠错

| 项目 | 原调查报告推断（2026-12-12） | 本次机器码与实机确证（2026-12-13） |
|---|---|---|
| **1. 标志位极性** | 推断 `0x25` 在 Flash 中**置位**了滞留标志，必须靠擦除 APP 顺带清除 | **极性相反**：Bootloader 末扇区出厂保存 `IAP_UPGRADE_COMPLETE_FLAG` 魔数；`0x25` / `0x5AA0` **擦除了该标志**；`0x5AA6` 只跳转不写标志；真正写回该标志的指令是 **`0x5AA4`（`sendEnd`）** |
| **2. IAP 命令表** | 误将 `0xA1` 记为 `getAppAddress`；将 `0xA2–0xA5` 笼统归为擦写/校验；`0xA7` 未知 | `0xA1` 为 `beginDownload`（本就只回 ACK `5A A1 FF 00`）；`0xA2` 为 `setAddress`（非擦除）；`0xA3` 为 `sendData`；`0xA4` 为 `sendEnd`（空 payload）；`0xA5` 为 `crcVerify`；`0xA7` 才是 `getAppAddress`；**协议中不存在独立擦除命令** |
| **3. 真实 APP 基址** | 依据 `5A A6 08 00 20 00` 推测应用区从 `0x08002000` 起（8 KB Bootloader） | `5A A7` 实机回包返回 `08 00 40 00`，真实应用起始地址为 **`0x08004000`**（AN0007 默认 16 KB Bootloader 偏移）。此前传 `0x08002000` 能成功跳回，是因为 Bootloader 内部按自身宏配置地址执行跳转 |

---

## 3. 官方 App（`com.benq.cr26` v1.0.7 arm64）机器码逆向证据

对官方 App 主二进制（Mach-O universal binary，arm64 切片）进行反汇编与 Swift 元数据提取，关键证据如下：

### 3.1 枚举反射与命令编码
- **`__swift5_reflstr` 提取的 `IAPCommandType` 全部 8 个枚举名**（按序 0–7）：
  `enterIAPMode`、`beginDownload`、`setAddress`、`sendData`、`sendEnd`、`crcVerify`、`jumpToApp`、`getAppAddress`。
- **`sendIAPCommand` 组包指令**（`0x10001aaa8–0x10001aab4`）：
  ```arm64
  mov  w8, #0x5a          ; byte[0] 固定为 0x5A
  strb w8, [x0, #0x20]
  sub  w8, w21, #0x60     ; byte[1] = (enumIndex - 0x60) & 0xFF = (enumIndex + 0xA0) & 0xFF
  strb w8, [x0, #0x21]
  ```
- **`IAPResponse.parse` 应答解析**（`0x10000a768`）：
  - 校验 `len >= 4`、`byte[0] == 0x5A`、`byte[1] ∈ [0xA0, 0xA7]`；
  - 校验 **`byte[2] == 0xFF && byte[3] == 0x00`** 判定 `isAck = true`，其余为 NACK；
  - `byte[4...]` 作为附加数据返回。

### 3.2 完整 8 条命令与工厂函数/调用点对照表

| 枚举序号 | Swift 枚举名 | 报文帧头 | Payload 格式（机器码证实） | 工厂函数 / 关键调用点 |
|---|---|---|---|---|
| `0` | `.enterIAPMode` | `5A A0` | 无（空数组） | 调用点 `0x10001cbd4` |
| `1` | `.beginDownload` | `5A A1` | 无（空数组） | 调用点 `0x10001d080` / `0x10001f2f0` |
| `2` | `.setAddress` | `5A A2` | 4B 大端地址 | 工厂 `0x10000a5a8`，调用点 `0x10001d788` / `0x10001e4bc` |
| `3` | `.sendData` | `5A A3` | 分包数据（2 KB 块，末尾 Padding） | `sendDataPackets`（`0x1000214f8–0x100022374`） |
| **`4`** | **`.sendEnd`** | **`5A A4`** | **无（`__swiftEmptyArrayStorage`）** | **调用点 `0x10001e710` / `0x10001e738`（返回后直连 `0x10001e7bc`）** |
| `5` | `.crcVerify` | `5A A5` | 4B 大端地址 + 2B 大端块数 `0x0002` | 工厂 `0x10000a614`，调用点 `0x10001fe28` / `0x1000202f0`（由 `0x10001d4d0` / `0x10001e1c4` 调入） |
| `6` | `.jumpToApp` | `5A A6` | 4B 大端地址 | 工厂 `0x10000a690`，调用点 `0x10001ea48`（`waitForResponse = false`） |
| **`7`** | **`.getAppAddress`** | **`5A A7`** | **4B 大端地址（如 `08 00 20 00`）** | **工厂 `0x10000a6fc`，调用点 `0x10001ce24` / `0x10001ee44` / `0x10001efd8`** |

### 3.3 `uploadFirmware` 完整顺序与 `5A A4` 安全性证明
官方 App 的完整升级流程为：
`5A A0`（进 IAP，等 2 秒；失败吞错继续）→ 可选 `5A A7`（校验 APP 地址）→ `5A A1`（开始下载）→ 循环 `5A A2` + `5A A3`（写 2 KB 块）→ **`5A A5`（按 2 KB 块读回 Flash 做 CRC 校验）** → **`5A A4`（空 payload 收尾）** → `5A A6`（跳转执行）。

关键证明：由于 `5A A5`（CRC 校验）在 `5A A4` **之前**已经完成对 Flash 数据的校验，因此 `5A A4` 绝不负责擦除 APP 区，它在 Bootloader 中的核心职责就是刷出剩余缓存（0 字节时跳过）并向标志扇区写入 `IAP_UPGRADE_COMPLETE_FLAG`。

---

## 4. 实机修复执行过程与完整日志回包

### 4.1 首次尝试踩坑记录（19:53–19:55）
首次执行 `./probe iap` 时，设备返回的并不是 64 字节 IAP 报文，而是 33 字节正常模式报文：
- 19:53 执行 `5A A7 08 00 20 00` → 收到 `len=33: 02 E1 08 05 EF 01 ...` 与每 ~2.25 秒一次的 `02 E1 20 0D 32 01 31 88 0D DE 4A 0D DE 4A ...`；
- 19:55 执行 `5A A4` → 收到 `len=33: 02 E1 00 05 E8 02 ...` 与同样的 `02 E1 20 0D ...`。
- **原因**：LaunchAgent `local.qiu.iScreenBarStudioSync` 仍在后台自动拉起自研 App，并在灯体插入的 2 秒内抢先发送了 `5A A6` 将其跳回正常模式。

### 4.2 停服后正式修复（19:59–20:05）
1. **停止自研 App 与 LaunchAgent**：运行 `./scripts/stop.sh` 卸载守护进程，拔掉灯体电源后重新插回电脑，确认灯体熄灭且触摸按键无响应（稳态停留在 `iScreenBar IAP`）。
2. **Step 1 只读验证（19:59:29）**：
   ```text
   SEND-IAP len=64: 5A A7 08 00 20 00 00 00 00 00 00 00… result=0x0
   19:59:29.666 INPUT len=64: 5A A7 FF 00 08 00 40 00 00 00 00 00 00 00 00 00 ...
   ```
   - `FF 00` = ACK，返还真实应用区基址 **`0x08004000`**。
3. **Step 2 写回启动标志（19:59:38）**：
   ```text
   SEND-IAP len=64: 5A A4 00 00 00 00 00 00 00 00 00 00… result=0x0
   19:59:38.992 INPUT len=64: 5A A4 FF 00 08 00 40 00 00 00 00 00 00 00 00 00 ...
   ```
   - 直接返回 `5A A4 FF 00`（ACK）；字节 4–7 仍保留上次应答的 `08 00 40 00`，进一步印证雅特力 `hid_iap_user.c` 复用静态应答缓冲区的实现特征。
4. **Step 3 终极冷启动验收（20:05）**：
   - 未发送 `5A A6`，直接彻底拔除灯体 USB-C 线断电 >5 秒；
   - 直连 iPhone 充电头（纯电源、无任何主机连接）；
   - 按灯体上的电源键、亮度±、色温±：**灯正常点亮，全部触摸按键恢复响应**。

---

## 5. 自研 App（`iScreenBar.app`）安全性审计与后续运维清单

对仓库 `Sources/main.swift` 中全部 `IOHIDDeviceSetReport` 调用点（`LampController`）的审计结果：
- **日常指令集**：正常运行时仅发送 `0x01`（自动感光）、`0x03`（色温）、`0x04`（亮度）、`0x06`（入座检测）、`0x07`（电源）、`0x09`（视频模式）及 `0x20`（只读状态查询），以及 IAP 异常态下的 `5A A6` 跳转兜底。
- **结论**：代码中**不含任何 `0x25` 或 `0x5AA0 / 0x5AA2 / 0x5AA3` 调用**，自研 App 不改动即可持续安全使用，不会再次触发 IAP 卡死。

### 后续运维注意事项
1. **官方 OTA 升级前先停自研 App**：将来若 BenQ 推送新固件、需使用官方 App 升级时，务必先运行 `./scripts/stop.sh`（防止自研 App 检测到 `iScreenBar IAP` 后抢发 `5A A6` 中断刷机），升级完成后再运行 `./scripts/start.sh` 恢复。
2. **禁止在无固件包时触发 IAP 写命令**：绝对禁止再次发送正常态 `0x25` 以及 IAP 态 `5A A0`、`5A A2`、`5A A3`。
3. **调光写入节流**：后续开发平滑过渡或自动调光功能时，注意对写入指令（`0x03/0x04/0x06/0x07/0x09`）做好防抖与去重，保护 MCU 内部 Flash 断电记忆区的擦写寿命。
4. **可选代码对齐**：`Sources/main.swift` 中 `requestIAPFirmwareRecovery` 的跳转地址目前为 `[0x5A, 0xA6, 0x08, 0x00, 0x20, 0x00]`，虽实测不影响跳转，但可在后续正常发版时顺手对齐为真实应用基址 `0x08004000`（`08 00 40 00`）。
