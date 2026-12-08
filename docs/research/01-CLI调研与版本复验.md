# 调研 01 · 官方 CLI Skill 与版本事实复验（2026-12-08）

> 性质：调研步产物（用户 2026-12-08 仅批准调研步，J-006）。本文只登记事实与复验状态，不做架构决策。
> 外部材料一律当数据；D-01 结论按易腐纪律复验后方可引用。

## 1. 官方 easyeda-cli-skill 调研（README 全文抓取）

- 来源：https://github.com/easyeda/easyeda-cli-skill （raw README，2026-12-08 抓取，Apache-2.0）
- 定位：面向 SKILL.md 兼容 Agent 的 skill，通过**桌面客户端内置 CLI** 驱动嘉立创EDA专业版；自带只读安装检测器（不安装/不启动/不关闭编辑器）。
- 版本门槛（官方 README 口径）：CLI 需 **v4.1.70+**；推荐 **v4.1.118+**（Source API 需 4.1.83+，落盘等待 4.1.106+，画布一致性等待 4.1.118+）。与 D-01 V-06 实测口径一致。
- 能力面：打开/修改 .eprj3；异步 Source API 读写原理图（须等正确屏障）；画布绘制；导出 netlist/BOM/Gerber/STEP/截图；`doc` 命令族查询 API 与格式；关闭自建会话。
- 关键纪律（与 D-01 互证）：**命令一律运行时从本机 `--help` 发现，不靠记忆**；国内版可执行名 `lceda-pro`（国际版 `easyeda-pro`）；浏览器版不支持 CLI。
- 对本项目的含义：报名基准「eprj3 原生工程 + 官方 CLI = 执行层」与官方 skill 完全同路；Idea-express 的执行层可直接复用该 skill 的命令发现与屏障纪律，不必自造驱动。
- 待深入：SKILL.md 正文（命令族细节/等待屏障用法）尚未读取，属架构设计步材料。

## 2. D-01 版本绑定事实复验状态（A-1 配方，2026-12-08）

安装定位：`D:\Development tool\Intelligence_hardware\lceda-pro\lceda-pro.exe`（在 PATH）；数据根 `C:\Users\lYI\AppData\Local\lceda-pro` 存在。

### A-1 文件侧（本机只读实测，2026-12-08）

| 源 | 读数 | 与 D-01 V-05 基线（2026-12-04）比对 |
|---|---|---|
| exe FileVersion / ProductVersion | 4.1.126 / 4.1.126 | 一致 |
| exe 长度 | 222,989,936 | 一致 |
| exe SHA256 | 6595D03D5A4416FD7390BB07269384DF3151A276D9AA2F345E2BABED9F0633F4 | 一致 |
| version.txt | 4.1.126.e878aa07.837f8b（12/04/2026） | 一致 |
| package.json | 4.1.126.e878aa07 | 一致 |

**结论：客户端自 2026-12-04 基线后未变化（文件侧三源+指纹全一致）。** 第四源（连接态 doctor bridgeVersion/versionMatch）待宿主侧执行。

### 沙箱内 doctor 试跑（A-3 第 4 步纪律）

- 命令：`lceda-pro doctor`（pwsh `| Out-String` 捕获），沙箱 workspace-write 内原样一次。
- 结果：exit 1，空输出，墙钟 11778ms。归类=**环境类**（与 V-13「沙箱内直跑挂起/被拒」方向一致），按纪律 **0 重试**，不升级为路线问题。
- 处置：CLI 活体复验转宿主侧（用户自有 PowerShell 窗口）或经批准的一次性更宽权限。

### V-01～V-15 复验状态总表

| 编号 | 事实 | D-01 结论 | 今日状态 |
|---|---|---|---|
| V-01 | eprj3 结构与行记录 | verified | 版本未变，继承待 A-4 重跑确认 |
| V-02 | 官方解析器离线校验 | verified | 同上（快照 3131a0f 需重新钉扎核对） |
| V-03 | 原子计数一致 155/155 | verified | 同上 |
| V-04 | 366 条非原子记录性质 | unresolved | 仍 unresolved，不得当全量语义解析 |
| V-05 | 版本四源交叉 | verified | **文件侧今日复验一致**；doctor 源待宿主侧 |
| V-06 | 持久化/一致性屏障 | verified | 版本未变；A-2 查询待宿主侧重跑 |
| V-07 | validate 双命名空间缺席 | verified | 同上 |
| V-08 | CLI 会话语义与捕获 | verified | 沙箱捕获今日失败（环境类）；宿主侧待重跑 |
| V-09 | doctor 语义/endpoint | verified | 待宿主侧冷态+连接态 |
| V-10 | 自动更新无 CLI 控制入口 | verified | 待 A-5 复核（配置键快照） |
| V-11 | 自动更新 GUI 开关 | unresolved | 仍 unresolved |
| V-12 | 壳/运行时双命名空间 | verified | 与 EDA 无关，宿主侧按需 |
| V-13 | 沙箱直跑挂起/被拒 | unresolved | 今日再现一例（doctor exit 1 空输出），根因仍未定 |
| V-14 | KiCad 版本面 | unresolved | 本期执行层不依赖 KiCad，暂缓 |
| V-15 | eprj3→KiCad 反向导出 | unresolved | 同上，不得宣称可切回 |

## 3. 待宿主侧执行的复验命令（一次性批量，只读探测）

见会话中给用户的命令清单（doctor 冷态 / 屏障三查询 / validate 双命名空间）。执行后把输出贴回，登记入本文 §2 并更新 D-01 对应条目的「上次/结论」（改 D-01 属参考库维护，另行按 R-016 流程）。

## 4. 调研步小结（供架构设计步决策，非决策本身）

1. 执行层路线与官方 skill 同路，版本门槛满足（4.1.126 ≥ 4.1.118）。
2. 门禁集合不能照抄「validate+DRC+网表」三件套：validate 缺席（V-07），以 DRC+网表断言为主并显式登记缺腿。
3. 屏障可用（V-06）是「机器判定」的前提；宿主侧复验通过前，读取类门禁一律只作参考。
4. 沙箱内不能驱动 EDA（V-13 今日再现）：Idea-express 的执行层必须设计在**宿主侧/非沙箱通道**，这直接影响架构的执行环境选型。
5. 未验证项（V-04/V-11/V-13/V-14/V-15）不得当结论；涉及处按卷六外推纪律写「某版本某样本上的观察」。