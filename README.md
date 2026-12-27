# Codex 额度哨兵｜Codex Usage & Reset Monitor

Track Codex usage limits, spending pace, and reset signals to plan your next tasks.

Codex 周额度该省着用，还是可以猛猛蹬？这个 Skill 把剩余额度、最近用得多快、离正常重置还有多久，以及公共临时重置信号放到一起看，帮你安排接下来怎么用。今天能不能开大任务，要不要留点额度过周末，社区喊重置了自己到账没，都能查明白，不用对着百分比猜。

## 哪些时候问它

- **开重任务之前**：“我今晚想跑个大任务，现在能不能猛猛蹬？”结合剩余额度和消耗速度，看看跑完之后还够不够用。
- **周中用得有点猛**：“才周三就用了大半，后面几天怎么安排？”估算照当前速度会不会提前见底，再给出该加速还是收着用的建议。
- **社区传出重置消息**：“大家说 Tibo 又发额度了，看看消息新不新，我这里到账没有。”把消息来源、时间和自己的 Usage 分开核对。
- **手里还有备用重置**：“我还有几个 reset，最近哪个要过期？”把数量、到期时间和当前额度摆在一起，方便你决定什么时候用。

默认给出“猛猛蹬、可以加速蹬、稳着蹬、收着蹬、先别赌”五档建议，附上数字和来源。风声可以参考，还没到账的额度不提前花。

## 它会检查什么

- 通过本机 `codex app-server` 读取接近 7 天窗口的 Codex 周额度。
- 读取 Codex Resets 的 active watch、最近重置和原始证据链接，并分别检查接口新鲜度与事件有效期。
- 结合近期消耗速度、距正常重置时间和安全储备，计算保守的安全余量。
- 单独展示 banked reset 数量与最近到期时间，但默认不替你决定何时使用。
- 将结果翻译成一条行动建议，同时保留可审计的数字与来源状态。

## 安装

Claude Code：

```bash
mkdir -p ~/.claude/skills
git clone https://github.com/ruodou233/codex-reset-watch.git ~/.claude/skills/codex-reset-watch
```

Codex：

```bash
mkdir -p ~/.agents/skills
git clone https://github.com/ruodou233/codex-reset-watch.git ~/.agents/skills/codex-reset-watch
```

也可以 `npx skills add ruodou233/codex-reset-watch -g`；其他 skill 见 [agentops-skills](https://github.com/ruodou233/agentops-skills) 目录。

安装后可以直接问：

> 检查一下我的 Codex 周额度，现在能不能猛猛蹬？

也可以直接运行：

```bash
python3 scripts/resetwatch.py check
```

机器可读输出：

```bash
python3 scripts/resetwatch.py check --json
```

本机额度自动读取失败时，可以手动提供：

```bash
python3 scripts/resetwatch.py check \
  --weekly-used 42 \
  --weekly-reset-at 2026-07-29T01:00:00+08:00
```

## 输出示例

```text
收着蹬｜先松油门，别让额度提前下班
今天怎么用：只跑今天非做不可的重任务，其余先排队；至少留住 25.0% 的安全垫。
为什么：照当前速度，额度可能比正常周重置更早见底。

重置风声：偏弱（34%）｜按你的到账折扣剩 25.5%，不当额度花
公共哨兵：还没等到可信口供。别把 Tibo 的心情当你的预算。
```

实际数字会随账户额度、使用速度与公共信号变化。

## 依赖与平台边界

- 运行脚本只需要 Python 3.10+ 标准库。
- 自动读取本机额度需要可用的 Codex CLI；没有时仍可使用手动参数。
- 自动读取以 macOS/Linux 为主要验证环境；Windows 的子进程管道兼容性未实测，失败时使用手动参数。
- 公共信号来自第三方网站，不是 OpenAI 官方 SLA，也不是统计校准概率。
- `Tibo 已宣布` 不等于每个套餐、账户和额度桶都已经到账；最终以自己的 Usage 状态为准。
- 本地历史只保存额度百分比、窗口时间与采样时间，不读取聊天、提示词、浏览器 Cookie 或 Codex 凭据。

## 如何验证

```bash
python3 -m unittest scripts/test_resetwatch.py
python3 -m py_compile scripts/resetwatch.py
```

测试覆盖周窗口选择、active watch 有效期、公共信号降级、banked reset 展示、五档文案及百分比格式。保守模型与数据源边界见 [`references/methodology.md`](references/methodology.md) 和 [`references/sources.md`](references/sources.md)。

## License

MIT

<!-- skill-support -->
<a id="skill-help"></a>

## 联系与反馈

> 我在用[错误乱码](https://github.com/ruodou233#找到我)免费分享的「[Codex 额度哨兵](https://github.com/ruodou233/codex-reset-watch)」。有建议、需要帮助，或者想定制新功能，都可以让 AI 帮你[反馈](https://github.com/ruodou233/codex-reset-watch/issues/new)或提交 PR。

<details>
<summary>联系方式和更新设置</summary>

小红书「错误乱码」 · 微信公众号「能工智人错误乱码」 · B 站「若逗道人」

模型或外部服务可能另行收费。

[版本](https://github.com/ruodou233/codex-reset-watch/tags) · [更新说明](https://github.com/ruodou233/codex-reset-watch/releases)　发现新版时，助手会简述变化，问你要不要更新。平时不额外提示版本。想自动检查，可以告诉助手“以后用时帮我查新版”。说“不再提示和检查”即可关闭。支持 Python 3.9+ 的助手可在技能目录运行 `python3 -I scripts/skill_update.py --online`，读取 GitHub 公开版本清单，缓存 24 小时。GitHub 能看到请求来源。脚本不上传对话或本地文件，也不自动安装。

</details>
<!-- /skill-support -->
