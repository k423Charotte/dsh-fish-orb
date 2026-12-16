# dsh-fish-orb · 小肥鱼球

> **页面右下角的悬浮球：点一下，选个会话，写一句话，派过去。**
> 它一直待在 DSH 页面里 —— 不占桌面、不做跨应用置顶，也不碰系统级钩子（Web 插件做不到，所以不做）。

![球在 DSH 页面右下角](docs/images/ball-in-page.png)

## 你会看到什么

装上、重启、按 F5 之后：

1. **页面右下角多了一个小球** —— 可以拖动，松手会贴边吸附，不会跑出屏幕。
2. **点它展开面板** —— 选一个正在运行的会话，写一句话，回车就派过去。
3. **派完关上面板**，那个会话就在后台开始干活；任务有结果时，球上会冒一个红点。

![面板](docs/images/panel.png)

> 面板里的「球大小」「球的图片」「定时任务」都可以就地调 —— 改完立刻生效。

## 它能做什么

| 能力 | 状态 |
| --- | --- |
| 页面内常驻小球，**可拖动**、松手**贴边吸附**，边缘不跑出视口 | ✅ |
| 位置 + 大小**可自主调节**（44–120px），刷新/重启后不变 | ✅ |
| 球的样貌可换成**你自己的图**（jpg / png / webp，≤2MB） | ✅ |
| 点球展开面板，`Esc` 关闭，靠边自动反向展开 | ✅ |
| 面板里选**目标会话**（标注「运行中」/「未打开」） | ✅ |
| 发一句话 → **真投递**进目标会话 | ✅ |
| **定时任务**（每隔 N 分钟 / 每天 HH:MM），到点自动派发 | ✅ |
| **选中文字** → 浮出工具条：搜索 / 发到悬浮框 | ✅ |
| **右键会话行** → 设为派发目标 / 复制标题 / 复制 id | ✅ |
| 目标会话没打开或没选 → **明确报错**（不静默失败） | ✅ |
| 面板关着时收到新任务 → 球上**未读小红点** | ✅ |
| 会话 AI 的**真实回答**回流到球上 | ❌ 未做（需要读会话消息流） |

## 安装

```bash
dsh plugin --profile web add dsh-fish-orb
```

装完**重启一次 DSH**（Host 半要重启才进组合），然后页面按 **F5**。

<details>
<summary>装不上？展开排查</summary>

**没有 `dsh` 命令行（桌面端常见）**

桌面端默认不带 CLI。改成这两步：

```powershell
cd $env:TEMP
npm i dsh-fish-orb --registry=https://registry.npmjs.org/
```

然后在 DSH 的会话里（创造模式 / cordis 预设）调用：

```text
plugin_manager  action: install_bundle  target: <上面那个 node_modules\dsh-fish-orb 的绝对路径>
```

看返回的 `application` 字段，`applied` 才算生效 —— 别拿"终端没报错"当成功。

**想装自己改的版本**

```powershell
git clone https://github.com/k423Charotte/dsh-fish-orb.git $env:TEMP\dsh-fish-orb
```

`install_bundle` 的 target 指向 `$env:TEMP\dsh-fish-orb\packages\dsh-fish-orb`。

**卸载**

```text
plugin_manager  action: remove_bundle  target: dsh-fish-orb
```

</details>

## 用法

1. **拖动**：按住球移动，松手保存。位移 < 4px 算点击（不会误触展开）；靠近边缘松手会吸附
2. **打开面板**：轻点球（再点一次或 `Esc` 关闭）
3. **选会话**：只有标了「运行中」的会话**能收到派发**（DSH 里没打开的会话派不出去）
4. **发送**：`Enter` 发送，`Shift+Enter` 换行
5. **调大小**：面板里的「球大小」滑块（44–120px，默认 64）
6. **换图片**：面板 →「选择图片」→「恢复默认」回到 🐟
7. **定时任务**：面板底部「定时任务」折叠区 → 写一句话 + 选「每隔 N 分钟」或「每天 HH:MM」→ 添加
8. **划词**：选中页面任意文字 → 选区上方浮出「搜索」「发到悬浮框里」
9. **右键会话行**：侧栏某个会话上右键 → 设为派发目标 / 复制标题 / 复制 id

### 把球换成你自己的图

面板里「选择图片」上传即可（jpg / png / webp，≤2MB）。下面这张就是换过的一张：

![换过图的球](docs/images/ball-avatar.jpg)

## 数据存在哪

`%USERPROFILE%\.dsh\.fish-orb-state.json`（其他系统是 `$DSH_HOME/.fish-orb-state.json`）

- **任务与定时记录都是临时的**：DSH 重启时清空 `tasks`（`schedules` 保留），面板里也有「清空」按钮
- 写入是**原子写**（临时名 + 独占 + fsync），写盘失败不抛异常
- 文件坏了会**自愈**（字段缺失/越界补默认值）
- `tasks` 只留最近 20 条，`result` 截断到 400 字

字段级的完整结构见 **[docs/DEVELOPMENT.md](docs/DEVELOPMENT.md)**（状态文件 schema、Host 半接口表、自检命令都在那儿）。

## 插件详情页（0.1.4）

装好之后，在 **设置 → 插件** 里点「小肥鱼球」，会多出一个中文详情页（源码 `docs/DETAIL.md`）。里面集中写了三件 README 没说透的事：

1. **完整的能 / 不能能力表**（含「会话 AI 的真实回答不会回流」这条明确标 ❌）
2. **为什么它只能待在页面里** —— Web 插件跑在浏览器里，没有跨应用置顶、不碰系统钩子
3. **和刷B站 / 刷抖音值班表的关系** —— 三个插件底层是同一个动作（`agent.followup`），共享同一条教训（`createUserMessage` 必须补 `role`，否则会话永久损坏）

0.1.4 **只补了这页文档，没有代码变更** —— 从 0.1.3 升上来，功能上完全一样。

## 已知限制

- 只有**正在运行**的会话能收到派发
- 只在 **Windows + DSH 0.3.0-rc.3** 上验证过（0.2.x 时验过早期版本）
- 会话标题取不到时退到显示**工作目录名**
- 孤儿会话（磁盘有、工作区索引里没有）**不会**出现在下拉里 —— 这是故意的，否则会看到一堆"不存在的会话"

## 开发

```bash
node tools/smoke-test.mjs   # 离线冒烟测试，不碰真实状态文件
```

踩坑清单（24 条，每条都有根因和取证）、接口表、状态文件 schema 见 **[docs/DEVELOPMENT.md](docs/DEVELOPMENT.md)**。最值得先看的四条：

- `createUserMessage` 缺 `role` 会**永久污染会话**
- `source.kind` **不能**是 `"plugin"`
- `ctx.get('webServer')` 可能还没就绪 → 要二次探测
- 磁盘会话 ≠ 侧边栏会话（孤儿会话）

## 许可

MIT
