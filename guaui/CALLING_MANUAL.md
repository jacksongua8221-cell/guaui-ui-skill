# Guaui 调用手册

## 调用命令

```text
$ui
```

## 最短用法

```text
$ui 加上你的想法
```

例子：

```text
$ui 做一个企业级 AI 官网，先出预览方向，不要太有 AI 味
```

```text
$ui 做一个医疗 App 首页，参考 Mobbin，风格干净可信
```

```text
$ui 重做这个后台页面，提高信息密度和表格可读性
```

## 给 Agent 的快速接入提示

```text
使用 $ui 作为 UI 架构工作流。先判断界面类型，再选择参考来源，优先用 Product Design / Stitch 出预览，用户确认后再实现。网站参考 Saaspo / Craftwork，组件参考 21st.dev，App 和小程序参考 Mobbin。完成后检查是否有 AI 味、是否适配移动端、按钮文字是否溢出、状态是否完整。
```

## 安装方式

推荐双击包根目录里的：

```text
GuauiSkillInstaller.exe
```

点击“一键迁移到 Codex 技能目录”即可。

手动安装时，把 `guaui` 文件夹放到：

```text
C:\Users\你的用户名\.codex\skills\guaui
```

如果 Codex 没有识别 `$ui`，重启 Codex 后再试。
