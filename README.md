# audi-MIB-ROM

奥迪 MIB2 High（MHI2）车机 ROM / 工具归档。

当前发布版本面向 **Audi A7**，适配 **A7 50 TFSI（V6 3.0T，EA837）** 国行车机。  
仓库描述：Audi car ROM files for flashing Audi M.I.B.

> 刷机、改机有变砖风险。操作前请确认 Train、MU、零件号完全匹配，并保证电瓶电压稳定。

## 适配范围

| 项目 | 说明 |
| --- | --- |
| 车型 | Audi A7（AU57x 系列，含 A6 / A7 同平台车机） |
| 动力参考 | A7 50 TFSI，V6 3.0T，EA837 |
| 车机平台 | MIB2 High / MHI2（Harman） |
| 区域 | 国行 `CN` |
| 固件 Train | `MHI2_CN_AU57x_K1006_2` |
| MU | `MU1005` |
| 零件号示例 | `4M0906961EJ` |
| 地图规格 | `8511` 国行地图（2021，`MapDB_CN_8511_15_PDB1.1`） |

**不要**把本仓库文件刷到 MIB1、MIB2 Standard、MIB3，或其他 Train（如 `AU37x`、`AUG22`、`ER`/`US`/`JP`）上。Train 不匹配极易变砖。

确认方式：长按 `MENU` 进入 `Software Update / Versions`，核对 **Train**、**MU**、零件号。

## 目录结构

```text
audi-MIB-ROM/
├── 01 固件文件/          # 国行 MHI2 固件与 metainfo
├── 02 M.I.B. - More Incredible Bash/  # M.I.B. 3.7.1 工具包
├── 03 MIB插件/           # M.I.B. Patch 补丁包
├── 04 8511地图文件/      # 国行 8511 导航地图分卷
└── README.md
