# WB Studio

Western Blot 条带定量分析工具（macOS / Windows）

> 医学博士开发的 WB 定量软件：全中文、本地运行、图片不出电脑。

## 功能

- 自动检测条带 / 区域检测 / 手动微调
- 积分灰度定量 + 内参归一化自动配对
- 统计分析：单次统计 / 重复实验合并（均值±SD 柱状图，对照组=1）
- 统计检验 P 值：vs 对照组（单样本 t）/ 自定义两两比较（独立样本 t）
- 导出：统计CSV（均值±SD）/ 当前蛋白 / 汇总 / 标注图 / SVG / PNG
- 支持 16-bit 图像（自动缩放处理）

## 下载

> 最新版：v0.4.3（2026-08-09）

请到右侧 **Releases** 下载对应版本：

| 平台 | 文件 |
|---|---|
| macOS（M1/M2/M3 芯片） | WB Studio-Mac-arm64.dmg（双击打开，拖入 Applications） |
| macOS（Intel） | WB Studio-Mac-x64.dmg |
| Windows | WB Studio Setup 0.4.3.exe |

> 国内下载慢的话，复制下载链接，把 `github.com` 换成 `ghproxy.com/https://github.com` 再访问。
>
> macOS：首次打开提示「无法验证开发者」时，右键点 app → 打开 → 确认即可。
>
> Windows：安装后提示「未知发布者」→ 点「更多信息 → 仍要运行」（软件未签名，属正常现象）。

## 激活

软件为授权制（一码一机）。安装后运行 `mac_get` 获取本机 MAC 地址，发送给管理员获取专属激活码。

## 算法说明

定量算法（条带检测、积分灰度、背景扣除、内参归一化）实现参考 ImageJ、scikit-image 等标准图像分析方法，与本实验室 WB 定量流程对照验证。

## 反馈


使用问题欢迎反馈，后续版本持续更新。
