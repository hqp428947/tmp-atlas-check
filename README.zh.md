# TMP Atlas Check 静态字库缺字检查

[在线体验示例](https://hqp428947.github.io/tmp-atlas-check/) · [下载单文件工具](https://github.com/hqp428947/tmp-atlas-check/releases/latest/download/TMP-Atlas-Check.html)，用现代桌面浏览器打开。在线版由 GitHub Pages 提供页面，检查过程不联网，游戏文案和字库留在本机。首次打开显示演示数据，右上角可切换语言。

1. 选择 UTF-8 CSV 或 TSV。第一列为唯一键，其他列名不能重复。取消勾选 ID、备注和使用其他字体的语言。
2. 选择文本序列化的 TMP 静态字体 .asset。按实际配置同时选中回退字体。第一个文件视为主字体，缺字按并集合计。不同字体组合分开检查。
3. 点击「检查字库覆盖」，导出包含键名、语言、缺字和码点的 CSV。把缺字 TXT 合并进原清单，保留历史字符和运行时变量用字。用 Font Asset Creator 的 Characters from File 重建后复查，再进游戏验证。
4. 用 demo/dialog.csv 搭配 menu.asset 应缺四字，同时选 extra.asset 后缺两字，单选 fixed.asset 后无缺字。演示字库只供本工具测试，不能导入 Unity。

仅核对 Unicode 与有效的非零字形索引。表格上限 8 MiB，字库合计 96 MiB。大文件可能让页面暂时卡顿。动态字体、自动回退链、纹理、排版、复杂塑形和运行时替换不在检查范围内。标签过滤为近似处理，普通空格计入检查，换行、制表符及部分零宽字符和变体选择符忽略。空白单元格单独计数。

[提交反馈](https://github.com/hqp428947/tmp-atlas-check/issues/new/choose)时请只用虚构示例，避免公开项目资源、报告或客户资料。独立开发，与 Unity 无隶属关系。开发过程中使用了生成式 AI。使用范围见 LICENSE.txt。
