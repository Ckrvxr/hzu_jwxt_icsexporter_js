# 惠州学院教务系统课程表导出助手 (HZU JWXT ICS Exporter)

解析惠州学院教务系统（正方教务系统）课程表页面，一键导出为标准 `.ics` 日历文件，可导入 iPhone 日历、Google Calendar、Outlook 等第三方日历 App。

## 功能

- 在课程表页面自动添加「将导出课表为 .ics」按钮
- 选择学期起始日期后，生成包含课程名称、时间、地点、教师、考核方式的日历事件
- 自动添加每周第 N 周标记事件（方便对照）
- 支持单/双周排课规则

## 使用

1. 安装 Tampermonkey 等用户脚本管理器
2. 将 `hzu_jwxt_icsexporter.js` 添加为新建脚本
3. 访问 `jwxt.hzu.edu.cn` 并进入课程表页面，点击导出按钮即可

## 许可证

Apache-2.0 license

核心逻辑参考 [31415926535x](https://github.com/31415926535x) 的原有实现。