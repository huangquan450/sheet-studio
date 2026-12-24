# 本地表格工坊（Sheet Studio）· 免费纯本地 Excel / CSV 按列拆表工具

- **在线免费使用（不限行数、零上传）**：https://huangquan450.github.io/sheet-studio/
- **官方创作者主页（爱发电 · 获取 ¥69 离线完整版）**：https://afdian.com/a/careerkit2026

## 核心特点
- **硬核隐私边界**：页头锁定 `connect-src 'none'`，所有 `.xlsx` / `.xls` / `.csv` 解析与导出完全在浏览器本地完成，绝不上传服务器。
- **数据完整性保护**：自动识别 UTF-8 / GB18030 中文编码，保护前导零（如工号 `000812`）与 18 位身份证号文本格式，使用定点数做拆分前后行数与金额守恒核验。
- **免费版 vs ¥69 永久离线完整版**：
  - 免费版不限行数，支持单文件按列拆表、完整预览、守恒核验、逐个下载；
  - ¥69 离线完整版支持一键 ZIP 打包全部拆表结果、多表批量智能合并（列乱序对齐 + 来源标记 + 按主键去重）、跨表主键差异对比（重复主键告警 + 导出 4-Sheet Excel 差异报告）以及规则本地复用。

## 开源许可说明
本工具内联打包的第三方组件许可详见 [THIRD_PARTY_LICENSES.txt](THIRD_PARTY_LICENSES.txt)（SheetJS CE 0.18.5 Apache-2.0、Papa Parse 5.4.1 MIT、fflate 0.8.2 MIT）。
