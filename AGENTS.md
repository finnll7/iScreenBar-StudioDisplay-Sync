# iScreenBar 项目纪律（AGENTS.md）

> 本仓库的项目规则，Panda 会话自动加载。与 `docs/PROTOCOL.zh-CN.md`、`docs/IAP-RECOVERY-RECORD.zh-CN.md`、`docs/IAP-STUCK-INVESTIGATION.zh-CN.md` 配套生效。

## HID / 固件红线（2026-12-13 定，长期有效）

1. **永久禁发破坏性命令**——无固件镜像前提下，任何场景、任何工具（probe、App、脚本）都不得发送：
   - 正常态 `01 F0 25 04 19`（cmd 0x25 进入下载模式：擦除 Bootloader 启动完成标志，2026-12-06 卡死事故根因）
   - IAP 态 `5A A0`（enterIAPMode，效果同 0x25）
   - IAP 态 `5A A2`（setAddress）、`5A A3`（sendData）：无镜像写入会破坏应用固件区
   - 安全命令：正常态 0x01/0x03/0x04/0x06/0x07/0x09/0x20/0x21/0x24；IAP 态 `5A A1`（beginDownload，只回 ACK）、`5A A4`（sendEnd，写回启动标志，修复所用）、`5A A6`（jumpToApp）、`5A A7`（getAppAddress，只读）
2. **未知命令先逆向再发送**：对未在 `docs/PROTOCOL.zh-CN.md` 记录的命令字，必须先经官方 App 机器码逆向确认语义，禁止实机试探。
3. **官方 OTA 升级协作**：v0.9.2 起，检测到官方 App（`com.benq.*`）运行时本 App 自动暂停 IAP 跳转自愈，官方流程完成后灯重新枚举为正常模式，本 App 轮询自动恢复接管；手动测试官方 App 时仍建议先 `./scripts/stop.sh`、完成后 `./scripts/start.sh`。
4. **写入节流**：0x03/0x04/0x06/0x07/0x09 等写指令须防抖去重，保护 MCU Flash 断电记忆区擦写寿命。

## 事实速查

- 设备：BenQ iScreenBar（CR26 / P/N 96-05-00009-G），SN `779619D40000`，USB `04A5:2501`；正常模式 Product `iScreenBar`，IAP 模式 `iScreenBar IAP`。
- IAP 协议归属：雅特力（ArteryTek）AT32 AN0007 V2.0.2；真实应用区基址 `0x08004000`（16 KB Bootloader）。
- 事故与修复全记录：`docs/IAP-RECOVERY-RECORD.zh-CN.md`；调查过程：`docs/IAP-STUCK-INVESTIGATION.zh-CN.md`。
