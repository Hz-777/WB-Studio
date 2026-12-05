# WB Studio

Western Blot 条带定量分析工具（macOS / Windows）

> 医学博士开发的 WB 定量软件：全中文、本地运行、图片不出电脑。

## 功能

- 自动检测条带 / 区域检测 / 手动微调
- 积分灰度定量 + 内参归一化自动配对 + 内参 CV 诊断与校正
- 统计分析：单次统计 / 重复实验合并（均值±SD 柱状图，对照组=1）
- 统计检验 P 值：vs 对照组 / 自定义两两比较 / 成对 t 检验，自动 Holm-Bonferroni 校正；≥3 组 ANOVA + Tukey-Kramer 事后检验
- 投稿拼图：多 panel 一键排版，300 DPI PNG / TIFF / SVG
- qPCR ΔΔCt 分析（v0.4.8 新增）：粘贴 Ct 表 → 多内参几何平均 → fold 与统计检验一键出图
- 导出：统计CSV / 当前蛋白 / 汇总 / 标注图 / SVG / PNG
- 支持 16-bit 图像（自动缩放处理）
- 完全本地运行，数据不出本机

## 下载

> 最新版：v0.4.8（2026-12-05），请到右侧 **Releases** 下载

| 平台 | 文件 |
|---|---|
| macOS（M1/M2/M3/M4 芯片） | WB Studio-0.4.8-arm64.dmg（双击打开，拖入 Applications） |
| macOS（Intel） | WB Studio-0.4.8.dmg |
| Windows 10/11（64 位） | WB Studio Setup 0.4.8.exe（双击安装，无需配环境） |

> 国内下载慢的话，复制下载链接，把 `github.com` 换成 `ghproxy.com/https://github.com` 再访问。
>
> macOS：首次打开提示「无法验证开发者」时，右键点 app → 打开 → 确认即可。
>
> Windows：安装时提示「Windows 已保护你的电脑」→ 点「更多信息 → 仍要运行」（软件未购买代码签名证书，属正常现象）。

## 激活

软件为授权制（一码一机）。安装后运行 `mac_get` 获取本机 MAC 地址，发送给管理员获取专属激活码。

## 算法说明

定量算法（条带检测、积分灰度、背景扣除、内参归一化）实现参考 ImageJ、scikit-image 等标准图像分析方法，与本实验室 WB 定量流程对照验证。统计图表配色采用 Wong 2011 色盲友好色板；qPCR 定量遵循 Livak & Schmittgen 2001 与 Vandesompele 2002 多内参归一化方法。

## 反馈


使用问题欢迎反馈，后续版本持续更新。
