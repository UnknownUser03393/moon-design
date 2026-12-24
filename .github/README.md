# Moon Design

一个给 Codex 用的视觉设计 Skill。用同一件物体串起产品首页、登录注册和控制台。首页让它演示产品，登录时让它退到表单旁，进入控制台后让它说明一个真实状态。

设计研究来自 [EdMoonlight](https://edmoonlight.online/)。离线样例使用虚构数据，可独立打开。

## 安装

在已登录 GitHub 且有仓库访问权限的电脑上，用 PowerShell 将仓库克隆到 Codex 的技能目录。

```powershell
$codexHome = if ($env:CODEX_HOME) { $env:CODEX_HOME } else { Join-Path $HOME '.codex' }
$skill = Join-Path $codexHome 'skills/moon-design'
gh repo clone UnknownUser03393/moon-design $skill
```

如果已经有同名目录，请先检查它的来源。若它是这个仓库的克隆，运行 `git -C $skill pull --ff-only` 即可更新。

## 试用

在 Codex 对话中输入下面的提示。

> 用 $moon-design 为一款照片筛选工具设计首页和工作台。首页用一组连拍展示选片过程，工作台保留同一组照片作为预览。使用纸白和柿红，兼顾窄屏与减少动态效果。

## 离线样例

克隆后用浏览器打开下列文件，不需要安装前端依赖或启动服务。

| 文件 | 可以尝试的操作 |
|---|---|
| [套印版画](../assets/print-study.html) | 滚动、反向滚动或点击色版，比较三层墨如何叠成画面 |
| [入口与月相图解](../assets/surface-study.html) | 切换表单反馈，拖动剩余天数观察光照变化 |
| [控制台布局检查器](../assets/dashboard-lab.html) | 选取视口与状态，开启「量尺寸」查看组件的几何和样式 |

## 设计资料

从 [SKILL.md](../SKILL.md) 进入。按任务选择 [首页分镜](../references/edmoonlight.md)、[滚动动效](../references/motion.md)、[登录与注册](../references/auth-spec.md)、[控制台](../references/dashboard-spec.md) 或 [断点与实测矩阵](../references/layout-matrix.md)。

[共用视觉系统](../references/visual-system.md) 附带 [CSS 变量](../assets/edmoonlight-tokens.css)。变量只在 `[data-edmoonlight]` 作用域内生效。

![首页六帧构图示意](../references/storyboard.svg)
