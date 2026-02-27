# ljg-skill-calendar

macOS 日历助手 — 一个 Claude Code Skill，通过 AppleScript 读写 macOS 原生日历。

## 功能

- **查询日程**：自然语言查询（"下周安排"、"明天日程"、"这周有什么事"）
- **添加事件**：从文本或图片中提取事件信息，写入日历
- **智能日期推断**：支持相对日期（"明天"、"下周三"）和多种格式（"3.4"、"3/4"、"3月4号"）
- **图片识别**：从聊天截图、海报、邮件截图中 OCR 提取事件详情
- **安全日期构造**：AppleScript 逐字段赋值，杜绝 locale 引发的日期解析错误

## 安装

```bash
/plugin marketplace add lijigang/ljg-skill-calendar
/plugin install ljg-calendar
```

## 使用

```
# 查询
/ljg-calendar 下周有什么安排
/ljg-calendar 明天日程

# 写入
/ljg-calendar 明天下午3点开会，在望京SOHO
/ljg-calendar 加到日历 [附带截图]
```

## 输出示例

查询：

| 日期 | 类型 | 事项 | 时间 | 地点 |
|------|------|------|------|------|
| 周二 3/3 | 节日 | 元宵节 | 全天 | — |
| 周三 3/4 | 聚餐 | 团队聚餐 | 19:00–21:00 | 798 |

写入：

```
已添加：3/4 19:00–21:00 — 团队聚餐 @ 798
```

## 设计原则

- AppleScript 日期构造禁止字符串解析，必须从 `current date` 逐字段赋值（year → month → day）
- 默认写入 iCloud「个人」日历，支持指定其他日历
- 信息明确时直接执行，模糊时才向用户确认
- osascript 后台执行，前端只展示格式化结果

## License

MIT
