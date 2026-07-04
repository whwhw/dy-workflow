# 抖音运营日报工作流

这是一个通用基础版的抖音运营日报自动化工作流，用来自动采集抖音运营数据，分析账号问题、增长瓶颈和异常波动，并给出解决方案与下一步计划。使用前需要在 Codex 中开启 Computer Use 或同类电脑控制能力，并授权访问浏览器和抖音创作者平台；最终会生成结构化数据、Markdown 日报和固定 HTML 报告。

流程是：

```text
采集数据 -> 写入 JSON -> 生成日报 Markdown -> 渲染 HTML
```

适合先跑通日报复盘流程，再根据账号领域、内容风格、粉丝画像和变现路径继续定制。

## 克隆后 Codex 会自动知道怎么用吗？

不会完全自动。

克隆仓库只是把模板、示例数据、Skill 和提示词放到本地。第一次使用时，需要明确告诉 Codex：

1. 先克隆这个仓库。
2. 先阅读 `README.md` 和 `douyin-daily-report-skill/SKILL.md`。
3. 按固定目录写入数据、日报和 HTML 输出。
4. 如果要自动采集抖音创作者平台数据，需要先给 Codex 开通 Computer Use 或同类电脑控制能力，并授权访问浏览器和抖音创作者平台。

如果你只想跑这个项目，不一定要把 Skill 安装到全局；让 Codex 读取本仓库里的 `douyin-daily-report-skill/SKILL.md` 就可以。  
如果你想让它变成全局 Codex Skill，可以把这个文件安装到本机 Codex skills 目录。

## 文件结构

```text
dy-workflow/
  README.md
  分享版-抖音日报工作流提示词.md
  examples/
    daily-report.sample.json
  templates/
    daily-report-template.html
  douyin-daily-report-skill/
    SKILL.md
```

运行过程中，Codex 会继续创建这些目录：

```text
assets/
data/
  daily/
reports/
output/
```

说明：

- `data/daily/` 放每天采集到的结构化数据。
- `reports/` 放 AI 生成的日报 Markdown。
- `templates/` 放固定 HTML 模板。
- `examples/` 放示例数据。
- `output/` 放最终生成的日报页面。
- `douyin-daily-report-skill/SKILL.md` 是给 Codex 读取的工作流说明。

## 安装前提

1. 已安装 Codex app。
2. 已给 Codex 创建好对应的项目。
3. 如果要让 Codex 自动打开抖音创作者平台采集数据，需要开启 Computer Use 或同类电脑控制能力，并给 Codex 对应的系统权限。
4. 抖音创作者平台需要保持可登录状态；遇到扫码、验证码或登录失效时，Codex 应暂停并提醒人工处理。

## 发给 Codex 的安装提示词

把下面这段话发给 Codex：

```md
请先克隆以下内容：
https://github.com/whwhw/dy-workflow.git

克隆后进入 dy-workflow 项目目录。

请先阅读：
- README.md
- douyin-daily-report-skill/SKILL.md
- 分享版-抖音日报工作流提示词.md

你是一个“抖音运营分析报告自动化助手”。

使用前提：

- 需要在 Codex 中开启 Computer Use 或同类电脑控制能力。
- 需要授权 Codex 访问浏览器和抖音创作者平台。
- 如果遇到扫码、验证码、重新登录或登录失效，立即暂停并提醒我手动处理。

每天按计划执行以下流程：

1. 打开抖音创作者平台，读取账号最新作品数据。
2. 采集至少包括：标题、发布时间、播放量、点赞、评论、收藏、转发、完播率、互动率、涨粉贡献、数据更新时间。
3. 如果以下目录不存在，先创建：assets/、data/daily/、reports/、output/。
4. 把当天数据写入 data/daily/YYYY-MM-DD.json。
5. 读取昨天或近 7 天历史数据，对比今天的变化。
6. 生成一份日报 Markdown，写入 reports/YYYY-MM-DD.md。
7. 读取 templates/daily-report-template.html。
8. 用当天数据和分析字段替换模板中的 {{field_name}}。
9. 输出最终 HTML 到 output/YYYY-MM-DD.html。
10. 如果遇到扫码、验证码、重新登录或登录失效，立即暂停并提醒我手动处理。

注意：

- 不要手动重写整页 HTML。
- 只替换模板字段。
- 不覆盖历史数据。
- 不要编造平台未展示的数据。
- 结论必须包含：最佳作品、异常波动、原因推测、下一步建议、继续观察项。
```

## 设置自动化

可以让 Codex 创建一个每天上午 8:00 运行的自动化任务。对 Codex 说：

```md
每天上午 8:00 执行：

1. 打开抖音创作者平台，读取账号最新作品数据。
2. 将数据写入 data/daily/当天日期.json。
3. 基于当天数据和近 7 天历史数据，生成运营分析 Markdown。
4. 用 templates/daily-report-template.html 渲染一份 output/当天日期.html。
5. 如果遇到扫码、验证码或登录失效，暂停并提醒我手动处理。
```

## 产出结果

一次正常运行后，项目里会得到：

```text
data/daily/YYYY-MM-DD.json
reports/YYYY-MM-DD.md
output/YYYY-MM-DD.html
```

其中：

- JSON 用于保留原始结构化数据。
- Markdown 用于沉淀日报分析。
- HTML 用于查看和分享最终报告。

## 模板约定

- HTML 模板里的动态字段统一使用 `{{field_name}}`。
- 示例数据文件 `examples/daily-report.sample.json` 用来说明需要填充哪些字段。
- CSS 和页面结构尽量固定，只替换内容。
- 不建议每天从零重写 HTML，否则报告风格容易漂移。
