# 扬声器调音（ToneCraft）—— 从音频链全息勘察、Dirac 参数地图逆向到耦合根因修复

> 设备：Nothing Phone (3)（A024，代号 Metroid）| 系统：Nothing OS 5.0（Android 17，SDK 37）
> Build：`C5.0-260924-2115` | 内核：`6.6.127-android15-8` | Magisk v31.1 + JingMatrix/Vector（LSPosed）
> 记录日期：2026-11-29 – 2026-11-30
> 状态：✅ **已定稿** —— P1 全息勘察 → P2/P3 试水 → 参数地图 RE → **ToneCraft 终验 7/7 全绿** → **预设系统（默认增强音效 + 用户命名预设 schema v2）** → **耦合深挖（18 组闭环实测 + ARM64 反汇编）** → **P0–P3 修复与 3 次重启零崩溃验收**全部闭环
> 独立开源仓库：[**rtzhang1202/tonecraft**](https://github.com/rtzhang1202/tonecraft)
> 产物 APK：[`release/ToneCraft.apk`](release/ToneCraft.apk)（SHA256：`34fdc2cf60cae0a3522e9caa6a3ada95bd92ee2ff3aaa75267db6aaca5bf5967`）

---

## 一、起源：为什么不是“随便装个均衡器”？

Nothing Phone (3) 搭载双立体声扬声器，但在默认调音下中等音量低频偏薄。常见第三方 EQ App 往往受限于两点：
1. 只能做最外层普通频段增益，无法触碰厂商原生内置在 AudioFlinger Session 0 的 Dirac / AAC DSP 调音引擎；
2. 每次调节音量键或切换前台 App（音乐/视频/游戏），系统后台都会悄悄覆盖原厂音效参数，普通用户调完即失效。

因此本项目目标很明确：**先做只读全息勘察，摸清这台手机真正的底层扬声器调音杠杆，再以零改 `/vendor`、零刷 TFA 固件的安全方式，做出一套「低音可调（头牌）+ 全部可调参数开放 + 滑块实时调整 + 每参数带中文说明」的常驻调音方案。**

---

## 二、P1 音频链全息勘察与 P3 安全试水

对 `/proc/asound`、sysfs、`tinymix`、`dumpsys media.audio_flinger`、`/vendor/etc/audio_effects*.xml` 与系统服务做全量只读勘察后，还原出 Nothing Phone (3) 扬声器完整音频链：

```text
[应用音频流]
   │
   ▼ AudioFlinger Session 0（扬声器恒开）
[Effect ID 11: libAACeffect_NTaidl.so → libMobileAPI_SHARED.so (5.5 MB)]
   │  内含 Dirac PowerSound：PowerEQ / VirtualBass3 / BassEnhancement /
   │  MultiBandCompander / TonalBalance / 4 路 PSLimiter / XDLimiter
   ▼ Session 0 叠加层（ToneCraft 托管）
[Effect ID 19: libdynamicsprocessing.so (AOSP DynamicsProcessing)]
   │  输入预增益 → 5 段 PreEQ → 3 段×9 参 MBC → 10 段 PostEQ → 5 参 Limiter
   ▼ 硬件功放层
[双 NXP TFA9874 / TFA SmartPA 功放 + 硬件振幅/热保护]
```

**P3 试水实证**：
- `TFA Profile` 可在 `speaker/receiver/left/right/calib` 间切换，但不适合作为日常音色杠杆；
- 真正的音色主控在 **Session 0 Effect ID 11（UUID `ae737c63-f2c0-5457-909e-1e940c91b67b`）**，但其存在两处系统自动覆写源头：
  1. `system_server` 内 `NtAudioEffectImpl.j(int)` 每次调音量都强制重写 `key=5`（随音量从 `-1.0` 线性收到 `+1.0`）；
  2. `com.nothing.audioeffect` 内 `DetectSceneService` / `AudioEffectControlService` 按前台 App 轮询改写场景与开关。

---

## 三、参数地图逆向（PARAMETER-MAP RE）

离线提取 `/vendor/lib64/soundfx/libAACeffect_NTaidl.so`、`libMobileAPI_SHARED.so`、`nt-services.jar` 与 `NothingAudioEffectService.apk`，结合 22 点 43.75% 音量闭环顶麦（线性 Ch1）实测，破译出完整明文控制协议：

| Key | 协议含义 / 内部映射 | 有效范围 | 实测声学效果（43.75% 音量） | 说明 |
|---|---|---|---|---|
| **`key=5`** | `Loudness`（内部重映射至 ID 4） | `[-1.0, +1.0]` | **`-1.0` 在 100–200 Hz 释放 `+8.0 dB` 原生低音**，`+1.0` 高频滚降 `-5.9~-9.2 dB` | **头牌低音杠杆**，原厂被音量键锁死，Xposed 解绑后可自由调控 |
| **`key=3`** | `Tonal Balance`（场景连续变形） | `[0.10, 0.40]` | `0.10 音乐` / `0.20 影院` / `0.30 游戏 (+7.2 dB 低频)` / `0.40 语音` | 区间内支持无级插值，但存在隐藏耦合坑（见第五节） |
| **`key=6`** | AAC 全局引擎开关 | `0.0 / 1.0` | 关闭后退回裸喇叭频响（`-3.5 dB` 响度，4 kHz 谐振峰裸露） | 配合 `setEnabled` 同步 Effect ID 11 状态 |
| **`key=1/2`** | Rotation / Stereo Width | `[-1.0, +1.0]` | 返回 `rc=0` 但加密 `mobile.config` 扬声器未接线（无声学变化） | UI 开放并显式标注「本机无效」 |

---

## 四、调音台 ToneCraft 建造与预设系统

独立工程 [`rtzhang1202/tonecraft`](https://github.com/rtzhang1202/tonecraft)（包名 `io.github.rtzhang.tonecraft`）采用 **Xposed 双进程钩子 + Material 3 实时控制面板**：

- **双引擎串联**：`system_server` 侧直接驱动 `NtAudioEffectImpl.f()/g()/i()` 控制原生 Dirac/AAC（规避 Android 17 App 沙箱对隐藏 `AudioEffect.setParameter` 反射的限制，并修复了 App 实例化 `AudioEffect` 抢占 Effect ID 11 `Ctrl` 锁的隐患），同时在 Session 0 托管 AOSP `DynamicsProcessing`（耳机/通话自动旁路）。
- **防覆写双保险**：钩住 `NtAudioEffectImpl.b/j/d/i/h` 与 `com.nothing.audioeffect` 的 `AudioEffectControlService` / `DetectSceneService$Task`，支持随时开关「防系统覆写保护」。
- **预设系统（Schema v2）**：
  - 将用户实调满意参数打包为内置 `assets/default_enhanced.json`（**「默认增强音效」**：`key=5=-0.60, key=3=0.29, PostEQ=[+2.5,+4.5,+6.5,0,-4,-2.5,-0.5,0,0,0], Limiter=-1.5 dB`），作为首次启动默认与「恢复默认」落点，另保留「出厂原声」与四档原厂场景；
  - 横向可滚动预设行尾提供「＋ 保存」M3 对话框（含名称输入 + 当前参数摘要），支持点选加载与长按删除，随 `/data/system/tonecraft.json`（schema v2，向后兼容 v1）原子持久化并支持冷启动重放。

| 主界面与低音头牌 / 耦合体检入口 | 三级限压链可视化与自动余量 | 耦合体检 M3 报告（k3=0.29 安全） | 用户命名预设保存弹窗 |
|---|---|---|---|
| ![主界面](screenshots/01_main_top.png) | ![限压链](screenshots/02_limiter_stack.png) | ![耦合体检](screenshots/03_coupling_audit_safe.png) | ![保存预设](screenshots/04_save_preset_dialog.png) |

---

## 五、耦合深挖与跳变根因（ARM64 反汇编 + 18 组闭环实测）

用户实调时反馈「拖动 `key=3` 时声音会跳变，且怀疑有限压器参与」。通过 18 组 `-22 dBFS` 连续粉噪 / 400 Hz 纯正弦 / `+12 dB + 180 Hz` 突发低频闭环实测与 `libMobileAPI_SHARED.so` 精读，彻底定位四大根因：

1. **`libMobileAPI_SHARED.so` 四路级联 `PSLimiter` 离散清零机理（`0xb5bac..0xb5d24`）**：
   - 引擎内部串联了 4 路独立限压器（`pslimiter` MUSIC / `pslimitercase2` MOVIE / `pslimitercase3` GAME / `pslimitercase4` SPEECH）；
   - **仅当 `key=3` 精确落于 `{0.10, 0.20, 0.30, 0.40} ± 1e-6` 时**，代码才会将另外 3 路阈值置 `0.0f`（旁路）；任意中间值都会跳过清零逻辑，导致多路限压叠加。
2. **`mobile.config` `0.32–0.34` 高频黑洞与 `0.24/0.26` 阶跃**：
   - 即使完全绕过 ToneCraft 直连发送 `AAC_setParameter(3)`，在 **`key=3 = 0.32–0.34`** 仍出现 **`-18` 至 `-27.5 dB` 的 5–16 kHz 高频塌陷**（`0.34→0.36` 猛然反弹 `+20 dB`）；在 `key=5=-1.00` 叠加 `key=3 ∈ [0.24, 0.36]` 时更会引发 **`-10.0 dB` 宽带塌陷**。
3. **`PowerEQ` + TFA9874 1.2–3.2 s 慢收敛泵动**：
   - 单步切 `key=5: 0→-1.0` 后，100–400 Hz 低频在 `0.35–1.5 s` 持续爬升 `+8.2 dB`，随后在 `1.2–3.2 s` 宽带 RMS 被慢速压低 **`-4.4 dB`**。
4. **三级级联限压与 DP `PostEQ` 瞬态尖峰**：
   - Dirac `PSLimiter` → DP `Limiter` → TFA9874 在突发低频下施加 `~12.9 dB` 总压缩；DP `PostEQ` 开关瞬时切 biquad 在 `120 ms` 处产生 **`+5.26 dB / -2.22 dB`** 包络尖峰（`OverrideGuard` 经实测仅 `-0.12 dB`，已排除）。

| 5×5 `key=3 × key=5` 耦合热力图 | `0.32–0.34` 高频黑洞与 PowerEQ 1–3s 漂移 |
|---|---|
| ![耦合热力图](screenshots/05_coupling_grid_5x5.png) | ![黑洞与漂移](screenshots/06_high_notch_and_powereq_drift.png) |

---

## 六、P0–P3 耦合修复与修复前后实测对比

针对四大根因实施 P0–P3 修复并在真机闭环复测：
- **P0 跳变消除**：`key=3` 启用安全吸附（默认绕开 `0.32–0.34` 黑洞与 `0.24/0.26` 阶跃，精确对齐四档 `±1e-6` 净点，保留 `0.29` 安全区）+ `system_server` 独立线程 `110 ms`（5 步×22 ms）斜坡插值下发 + `AAC_setConfig` 磁滞防双跳；
- **P1 限压联动**：低频总负荷 `> 3.5 dB` 自动施加输入预衰减并联动 DP Limiter 阈值（默认增强音效自动生效 `effIn=-2.5 dB / effLim=-2.5 dB`，不改用户滑块原值）+ 三级限压链实时状态卡；
- **P2 泵动缓解与 PostEQ 淡化**：`DP PostEQ` 切换增加 `120 ms`（6 步×20 ms）线性淡化；拖动 `key=5/3` 时显示 1.8 s `PowerEQ 正在自适应收敛...` 药丸提示；
- **P3 耦合 UI**：关键滑块标注耦合关系，新增一键「耦合体检」扫描并给出安全建议。

| `key=3` 步进扫修复前 vs 后（高频黑洞彻底消除） | `key=5` 斜坡泵动（-47%）与 PostEQ 120 ms 淡化 |
|---|---|
| ![key3修复对比](screenshots/07_key3_before_vs_after.png) | ![斜坡与淡化对比](screenshots/08_ramp_and_fade_before_vs_after.png) |

---

## 七、终验结果总表

| 验收维度 | 核心指标 / 观测事实 | 结论 |
|---|---|---|
| **功能与全参数终验** | 四档预设（音乐/影院/游戏/语音）+ `key=6/5/3/2/1` + DP 5 类全参下发回显与扫频实测 + 中文说明全覆盖 | ✅ PASS |
| **持久化与覆写对抗** | `force-stop` + 整机重启 `/data/system/tonecraft.json` 冷启动重放 100% 恢复；音量键与游戏 App 场景切换拦截实证 | ✅ PASS |
| **预设系统（5a）** | 内置「默认增强音效」随 `assets` 打包、启动尊重已有用户态、命名保存/切走切回/长按删除/恢复默认全通 | ✅ PASS |
| **耦合修复（5c）** | `0.32–0.34` 高频黑洞消除（`-23.15 → -6.89 dB`）；`key=5` 泵动 `-4.54 → -2.40 dB`（-47%）；PostEQ 瞬态尖峰 `+5.26 → +1.10 dB` | ✅ PASS |
| **回归与稳定性** | 禁用模块原厂声不变；启用后 3 次完整重启 `system_server` 零 `FATAL EXCEPTION` / 零 `Watchdog`；UI 视觉自审全绿 | ✅ PASS |
