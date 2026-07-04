---
name: douyin-daily-report
description: 自动采集抖音运营数据，分析账号问题、增长瓶颈和异常波动，并给出解决方案与下一步计划；使用前需在 Codex 中开启 Computer Use 或同类电脑控制能力，并授权访问浏览器和抖音创作者平台；最终生成结构化数据、Markdown 日报和 HTML 报告。
---

# Douyin Daily Report

用于抖音运营日报自动化。它会自动采集抖音运营数据，分析账号问题、增长瓶颈和异常波动，并给出解决方案与下一步计划。使用前需要在 Codex 中开启 Computer Use 或同类电脑控制能力，并授权访问浏览器和抖音创作者平台；运行后会通过固定模板生成稳定的运营分析报告。

目标：

- 采集创作者平台数据
- 对比历史数据
- 生成结构化日报
- 用固定模板渲染 HTML 展示页

默认工作流：

```text
采集数据 -> 写入结构化文件 -> 生成日报分析 -> 渲染 HTML
```

不要直接每天从零重写整份 HTML。

## 输入优先级

优先读取以下材料：

1. 当天结构化数据，例如 `data/daily/YYYY-MM-DD.json`
2. 昨天或近 7 天历史数据
3. 长期方法论文档，例如 `抖音短视频运营.md`
4. 固定 HTML 模板

## 采集规则

- 尽量记录：作品标题、发布时间、播放量、点赞、评论、收藏、转发、完播率、互动率、涨粉贡献、数据更新时间
- 平台未展示的指标必须明确写“平台未显示”
- 遇到扫码、验证码、登录拦截时暂停，并要求人工处理
- 不覆盖仍然有价值的历史数据

## 分析规则

必须回答：

- 今天最好的作品是什么
- 与昨天或近 7 天相比，变化最大的数据是什么
- 是否存在异常波动
- 可能原因是什么
- 明天最值得拍什么
- 哪些数据还要继续观察

建议必须具体，避免空话，例如不要只写“继续优化内容”。

## 输出规则

至少输出三类结果：

1. 结构化数据文件
2. Markdown 日报
3. 渲染后的 HTML 日报

推荐字段：

```json
{
  "date": "",
  "headline": "",
  "summary": "",
  "kpis": {
    "plays_7d": "",
    "engagement_rate": "",
    "followers_delta": "",
    "cover_ctr": "",
    "completion_rate": ""
  },
  "best_video": {
    "title": "",
    "publish_time": "",
    "plays": "",
    "likes": "",
    "comments": "",
    "favorites": "",
    "shares": "",
    "reason": ""
  },
  "signals": [],
  "actions": [],
  "watchlist": []
}
```

## HTML 渲染规则

- 优先复用现有模板
- 默认只替换内容字段，不重构页面
- 不改视觉风格，除非用户明确要求
- 如果模板字段不足，再做最小范围补齐
- 推荐直接维护一个模板文件，例如 `templates/daily-report-template.html`
- 模板中的动态字段统一使用 `{{field_name}}` 占位
- 至少维护一份示例数据，例如 `examples/daily-report.sample.json`
- 分享给他人时，优先同时提供：模板 HTML、示例 JSON、主提示词

## 模板抽象建议

优先抽这三类字段：

1. 每天变化的数据字段
2. 每天变化的结论文案
3. 固定结构中的可替换身份字段

推荐先抽出的字段：

- `report_date`
- `report_time`
- `headline_title`
- `headline_subtitle`
- `account_name`
- `account_handle`
- `mast_subtitle`
- KPI 数值与说明
- `verdict`
- `best_topic_*`
- `bar_*`
- `log_*`
- `footer_*`
- `cta_*`

日志区推荐字段结构：

- `log_1_time`
- `log_1_text`
- `log_1_status`
- `log_2_time`
- `log_2_text`
- `log_2_status`
- `log_3_time`
- `log_3_text`
- `log_3_status`
- `log_4_time`
- `log_4_text`
- `log_4_status`
- `log_5_time`
- `log_5_text`

这样可以保留终端日志的视觉样式，而不是把整行拼成一个不可控字符串。

不要先抽这些：

- 布局结构
- CSS 风格
- 动画节奏
- 卡片顺序

也就是说，先把“内容变量”抽出来，不要把“设计系统”一起变量化。

## 推荐目录

```text
抖音运营/
  assets/
  data/
    daily/
  reports/
  templates/
  output/
  抖音短视频运营.md
```

## 调度建议

```text
08:00 采集数据
08:03 写入 JSON
08:05 生成 Markdown 日报
08:07 渲染 HTML
08:08 通知用户
```

## 成功标准

- 数据可追溯
- 分析有明确判断
- 历史记录没有被误覆盖
- HTML 每天风格稳定
- 用户能一眼看懂“今天发生了什么，明天该做什么”
