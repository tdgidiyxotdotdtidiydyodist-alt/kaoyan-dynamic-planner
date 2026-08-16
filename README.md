# kaoyan-dynamic-planner

一个面向中国考研备考的动态规划 Skill。它不会只生成一份静态日程，而是根据每日真实进度、正确率、剩余任务与可用时间，持续倒推最低任务量、判断进度状态并重排后续计划。

## 它能做什么

- 将院校、专业、考试日期和目标分拆成可计数任务包
- 明确判断各科处于超前、正常、落后或高风险
- 根据最近 3—7 个同类任务样本重估速度和工期
- 对欠账执行保留、合并、拆分、替换或删除，而不是全部顺延
- 输出带有科目、具体任务、时长、优先级和完成标准的每日计划
- 在招生目录、专业课大纲、报名节点或政治阶段要求可能变化时联网核验
- 把 Skill 规则与个人备考数据分开，避免把隐私提交到 GitHub

## 仓库结构

```text
skills/kaoyan-dynamic-planner/
├── SKILL.md
├── agents/openai.yaml
└── assets/starter/
    ├── 考研总目标.md
    ├── 当前进度.md
    ├── 每日汇报模板.md
    ├── 动态计划.md
    ├── 复盘记录.md
    ├── 长期路线.md
    └── 备考情报.md
```

## 安装

### 方法一：让 Skill Installer 从 GitHub 安装

在 Codex 中调用 `$skill-installer`，然后输入：

```text
请从这个 GitHub 仓库安装 kaoyan-dynamic-planner：
https://github.com/tdgidiyxotdotdtidiydyodist-alt/kaoyan-dynamic-planner/tree/main/skills/kaoyan-dynamic-planner
```

### 方法二：手动安装

把 `skills/kaoyan-dynamic-planner` 整个文件夹复制到：

- 用户级：`$HOME/.agents/skills/kaoyan-dynamic-planner`
- 项目级：`项目根目录/.agents/skills/kaoyan-dynamic-planner`

若安装后没有出现，重启 Codex。

## 第一次使用

在 Codex 中输入：

```text
Use $kaoyan-dynamic-planner to 初始化我的考研动态计划。未知字段先标待填写，不要阻塞第一版计划。
```

Skill 会在当前工作区创建 `kaoyan-plan/`，把空白模板复制进去。随后补充你已经知道的信息，例如：

```text
目标院校：待定
报考专业：机械专硕
考试届别：27考研
数学目前进度：基础课第5讲
英语：已背约__词
政治：未开始
专业课：未开始
明天可用：假期全天可安排
```

## 每日使用

每天晚上直接调用 Skill 并粘贴简报：

```text
Use $kaoyan-dynamic-planner to 处理今天的汇报并安排明天。

日期：
今天总有效学习：__小时
数学：学到第__讲；配套题__道，对__道；用时__
英语：复习__词，抽查认出__词；新背__词；阅读__篇，对__题；用时__
专业课：书名《__》；学到第__章/节；做题__道，对__道；用时__
政治：学了__模块；选择题__道，对__道；用时__
没完成：
主要卡点或错因：
状态：1—5分；睡眠__小时
明天可用时间：
```

你也可以不用模板，直接用自然语言汇报。每 7 天输入：

```text
Use $kaoyan-dynamic-planner to 做本周复盘，重估各科速度、正确率、预计工期和未来7天配额。
```

## 隐私边界

这个仓库只包含通用规则和空白模板。个人运行数据默认保存在 `kaoyan-plan/`，仓库的 `.gitignore` 已忽略该目录。公开 Fork 或提交 PR 前，仍建议搜索姓名、学校、手机号、邮箱、绝对路径和实际学习记录。

## 重要说明

- 招生专业、科目代码、参考书、大纲和时间节点必须以教育部、研招网和目标院校当年官方信息为准。
- 本 Skill 是规划和复盘工具，不保证录取结果，也不替代课程教师、院校官方通知或专业咨询。
- 默认不以牺牲睡眠作为补欠方案，不通过羞辱、恐吓或不可能完成的加量制造紧迫感。

## License

[MIT](LICENSE)
