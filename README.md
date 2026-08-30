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
```

### `01 固件文件`

| 文件 | 说明 |
| --- | --- |
| `MHI2_CN_AU57x_K1006_2_MU1005_4M0906961EJ.7z` | 国行 A6/A7（AU57x）MIB2 High 固件包 |
| `metainfo2.txt` | 固件元数据 / 校验信息，刷写时需与固件配套 |

固件名解读：

```text
MHI2     _ CN _ AU57x _ K1006_2 _ MU1005 _ 4M0906961EJ
平台       区域  车系     软件版本    MU版本    零件号
```

- `MHI2`：MIB2 High（Harman）
- `CN`：中国区
- `AU57x`：奥迪 A6 / A7 车机线
- `K1006_2`：本仓库对应软件版本
- `MU1005`：MMU / 软件包版本

### `02 M.I.B. - More Incredible Bash`

内含 [M.I.B. More Incredible Bash](https://github.com/Mr-MIBonk/M.I.B._More-Incredible-Bash) **3.7.1**：

```text
M.I.B._More-Incredible-Bash-main-3.7.1.zip
```

M.I.B. 是跑在 Harman MHI2 / MHI2Q 上的 GEM 工具集，常用于补丁、FEC、SVM 修复、CarPlay / Android Auto 相关调整等。

官方文档：

- 项目主页：https://github.com/Mr-MIBonk/M.I.B._More-Incredible-Bash
- 安装 Wiki：https://github.com/Mr-MIBonk/M.I.B._More-Incredible-Bash/wiki/Prepare-M.I.B-SD-card-&-install-M.I.B
- 补充 Wiki：https://mibwiki.one

M.I.B. 上游协议为 **GPL-2.0**。使用该工具时请遵守原项目许可。

### `03 MIB插件`

| 文件 | 说明 |
| --- | --- |
| `20230926_M.I.B_Patches.7z` | 2023-09-26 的 M.I.B. ifs-root / patch 集合 |

补丁必须与当前 **Train + MU** 对应。不要拿别的车系、别的 MU 的 patch 硬套。

### `04 8511地图文件`

| 文件 | 说明 |
| --- | --- |
| `MapDB_CN_8511_15_PDB1.1_2021_ALL_BRANDS.z01` | 国行 8511 地图分卷 1 |
| `MapDB_CN_8511_15_PDB1.1_2021_ALL_BRANDS.z02` | 分卷 2 |
| `MapDB_CN_8511_15_PDB1.1_2021_ALL_BRANDS.z03` | 分卷 3 |

这是 **2021 年国行 8511** 地图，`ALL_BRANDS` 表示多品牌通用数据包。  
地图区域、FEC / SWaP、车机硬件必须匹配，否则导航无法激活或无法完成更新。

分卷下完后，用 7-Zip 一并解压，不要只解其中一个。

## 使用前准备

1. 确认车机是 **MHI2 / MIB2 High**，Train 为 `MHI2_CN_AU57x_*`。
2. 准备一张质量可靠的 **全尺寸 SD 卡**（建议 16GB 及以上）。M.I.B. 官方建议不要用 microSD 转接。
3. 格式化为 **FAT32**。
4. 刷写或更新期间保持发动机运转，或接上稳定外部电源。断电会砖。
5. 先备份原车 FEC、编码、现有固件信息（截图 `Software Update / Versions`）。
6. 大文件请确认下载完整，能正常解压，校验无误后再拷到 SD 卡。

## 推荐操作顺序

1. **核对版本**  
   在车机里确认 Train / MU / 零件号，与本仓库固件一致。
2. **准备 M.I.B. SD 卡**  
   解压 `M.I.B._More-Incredible-Bash-main-3.7.1.zip`，按上游 Wiki 放到 SD 卡根目录。
3. **安装 / 进入 M.I.B.**  
   通过 GEM（绿色工程菜单）安装 Launcher，再进入 M.I.B.。具体按键组合因车型而异，以 [官方 Wiki](https://github.com/Mr-MIBonk/M.I.B._More-Incredible-Bash/wiki) 为准。
4. **固件更新（如需）**  
   将完整固件放到独立 SD 卡，走车机软件更新 / 用户自定义 SWDL。  
   只刷与当前硬件、区域、车系匹配的包。
5. **打补丁（如需）**  
   把与 MU 对应的 patch 放到 M.I.B. 要求的 `patches` 目录后再执行。
6. **更新地图（如需）**  
   解压 8511 地图到地图更新用的 SD 卡，按车机导航更新流程安装。

更完整的 GEM、REM、SWDL、VIM、FEC 说明请看 M.I.B. 上游文档，本仓库只归档文件，不替代原项目说明。

## 当前仓库状态

本仓库于 2026-08-26 发布 A7 版本资源。

请注意：部分大文件目前带有

```text
*.baiduyun.p.downloading
```

后缀，这通常是百度网盘未下载完成的临时文件，**不能直接刷机**。发布前应替换为完整的 `.7z` / `.zip` / 分卷压缩包，并删除：

- `.DS_Store`
- `*.downloading`
- 不完整的网盘占位文件

建议在仓库根目录增加 `.gitignore`：

```gitignore
.DS_Store
*.baiduyun.p.downloading
*.downloading
```

GitHub 对单文件大小也有限制（普通文件 100MB，LFS 另计）。完整固件和地图往往远超限制，更适合用网盘 / Release 外链，README 里放校验值和下载地址。

## 免责声明

- 本仓库仅用于个人学习、备份与研究，不提供商业刷机服务。
- 固件、地图、零件号等版权归 Audi / Volkswagen Group、Harman 及相关供应商所有。
- M.I.B. 工具版权与许可归原作者 [Mr-MIBonk](https://github.com/Mr-MIBonk/M.I.B._More-Incredible-Bash) 及其贡献者。
- 错误的 Train、错误的补丁、更新中断电、劣质 SD 卡都可能导致车机无法启动、导航失效、功能丢失。
- 改装可能影响质保，并在部分地区涉及合规问题。你需自行承担全部风险。
- 作者不对任何车辆损坏、数据丢失、功能异常或法律后果负责。

## 相关项目

- [M.I.B. - More Incredible Bash](https://github.com/Mr-MIBonk/M.I.B._More-Incredible-Bash)
- [MIB Wiki](https://mibwiki.one)
- [MIB Helper](https://mib-helper.com/)

## 许可

本仓库未声明整体许可证。

- `02 M.I.B. - More Incredible Bash` 中的上游工具遵循 **GPL-2.0**。
- 固件与地图为原厂文件归档，不改变原版权归属，也不意味着可以再分发或商用。

如需二次分发，请先自行确认各文件的权利来源。
