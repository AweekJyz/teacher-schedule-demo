# 我的课表 · 演示

[打开在线演示](https://aweekjyz.github.io/teacher-schedule-demo/)

教师排课、学生档案、晚托费用、课包消课和收入统计的一体化演示。样例是虚构的，课次随当前日期生成。

- 在「课表」切换周课表、月课表和全部排课。点选具体课程可以编辑或调课。
- 在「课包消课」查看示例课包、登记消课及推算的用完日期。
- 在「学生课表」选择学生后，可将课表或档案导出为长图。
- 在「设置 → 数据管理」可以导出本机演示数据或恢复样例。

这是单文件前端。可以直接打开 `index.html`，无需安装依赖。演示编辑保存在当前浏览器。GitHub Pages 从 `main` 分支根目录发布。

长图导出使用 [html2canvas 1.4.1](https://github.com/niklasvh/html2canvas/tree/v1.4.1)，其 MIT 许可见 [LICENSE-html2canvas.txt](LICENSE-html2canvas.txt)。
