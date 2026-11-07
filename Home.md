# 更好的自动化（Better Automations）Class Widgets 2 的功能增强插件，fork 自 [Kryon2025/Class-Widgets-2-Automations](https://github.com/Kryon2025/Class-Widgets-2-Automations) 的 `com.kryon.automations`。改动通过 PR 合入主线（如 PR #2、PR #3）。

## 功能特性

- **自动化规则引擎**：支持多种触发器（上课、下课、上课前 N 秒、定时等）与动作组合
- **上课/下课触发器限定科目**：可指定只在某科目的上课/下课时触发（留空 = 任意课）
- **上课/下课触发器限定当天第几节课**（v3.2.0+，PR #3 新增）：可指定只在当天的第 1~20 节课触发（留空 = 不限），按当天上课条目（含活动）开始时间排序计数
- **编辑面板滚动修复**：新建/编辑自动化的弹窗高度按窗口计算，底部不再被切断（2.2.5 / 2.2.8 修复）
- **横幅滚动修复**：`scroll_text` 横幅文字滚动正常

## 安装

在 Class Widgets 2 的插件市场（自动化广场）搜索「更好的自动化」安装，或将本仓库下载后放入 CW2 的 `data/plugins/` 目录。

## 与上游的关系

- 上游（主线）仓库：[Kryon2025/Class-Widgets-2-Automations](https://github.com/Kryon2025/Class-Widgets-2-Automations) —— 插件的正式发布渠道
- 本仓库（开发）：[orange838/better-automations](https://github.com/orange838/better-automations) —— 日常开发的 fork，改动经 Pull Request 合入上游

## 许可证

MIT，详见 [LICENSE](https://github.com/Kryon2025/Class-Widgets-2-Automations/blob/main/LICENSE)。

---

> 【本页面由 AI 生成】
