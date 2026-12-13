![Tianheng Zhao，医疗 AI 与软件工程，澳大利亚悉尼](cover.svg)

我是 **Tianheng Zhao**，在<strong>悉尼科技大学（UTS）</strong>攻读研究型硕士，研究如何评估 AI 生成的医学报告。我也用 Python、JavaScript 和 C++ 开发数据处理工具、决策辅助软件和实时模拟系统。

[软件与数据](#软件与数据) · [学术研究](#学术研究) · [游戏与优化算法](#游戏与优化算法) · [English](https://github.com/Aatorx11)

## 软件与数据

### [悉尼公寓估价](https://github.com/Aatorx11/microburbs-task5)

我在 Microburbs 黑客松团队中参与了数据清洗、特征提取和聚类方案设计，并与队友共同撰写了[技术报告](https://github.com/machiyuan03/history-aware-apartment-valuation-hackathon-2026#technical-report)。[团队贡献者名单](https://github.com/machiyuan03/history-aware-apartment-valuation-hackathon-2026/blob/main/CONTRIBUTORS.md)

个人仓库展示了我用 JavaScript 编写的历史数据筛选和估价程序。一套公寓在 7 月成交，9 月才公开成交价。给 8 月底的房产估价时，程序必须排除这笔交易。[集成测试](https://github.com/Aatorx11/microburbs-task5/blob/main/policy.test.mjs)展示了这条规则如何影响最终估价。

| 项目 | 技术 | 我解决的问题 |
| --- | --- | --- |
| [多智能体任务协调](https://github.com/Aatorx11/agent-coordination) | Python、SQLite | 派发前先记录任务。回执丢失时，先核实任务是否完成，避免重复执行。 |
| [Council 评审流程](https://github.com/Aatorx11/council-workflow) | Python | 分开记录评审意见、议长决定和纪要批准。重复提交同一次批准，只保存一份纪要。 |
| [桌面悬浮入口](https://github.com/Aatorx11/desktop-companion) | JavaScript、Electron | 拖动时鼠标移出按钮也能继续操作。按钮淡出后不再拦截点击，重新打开编辑器时保留草稿。 |

## 学术研究

### [生成报告的修改校验](https://github.com/Aatorx11/report-edit-validation)

一份修改记录能否解释报告里的每一处变化？我用原文和修改记录重新生成报告，遇到位置不明确或范围重叠的修改就暂停处理。[Python 示例](https://github.com/Aatorx11/report-edit-validation/blob/main/demo.py)使用虚构的天文台检查记录，演示如何发现未经记录的改动。即使每一处修改都有记录，内容是否符合事实仍然需要复核。

## 游戏与优化算法

| 项目 | 技术 | 代码展示的内容 |
| --- | --- | --- |
| [远征配装室](https://github.com/Aatorx11/loadout-optimizer) | Python、NumPy | 分批搜索符合限制的装备组合，保留那些提高一项属性就得牺牲另一项的方案。用 300 组随机输入逐一对照穷举结果。 |
| [Stillwater](https://github.com/Aatorx11/stillwater) | C++20 | 按固定时间间隔推进钓鱼模拟，检验不同帧率下的渔获是否一致。 |
| [Blade / Ascent](https://github.com/Aatorx11/blade-ascent) | C++20 | 让预警范围和碰撞判定使用同一套几何数据，检查靠近墙面和立柱时的移动边界。 |
| [珠宝加工模拟](https://github.com/Aatorx11/jewellery-simulator) | JavaScript | 分开计算加工费、材料损耗和成品价值，避免因重量减少而重复扣减价值。 |
| [配对规则引擎](https://github.com/Aatorx11/pairing-engine) | JavaScript | 用虚构植物演示如何按规则判断后代，也可以指定目标后代，反向查找可用的配对。 |
| [界面草图编辑器](https://github.com/Aatorx11/stillwater/tree/main/ui-sketch) | JavaScript | 缩放时固定鼠标指向的画板位置，点击重叠图形时优先选中最上层。 |

<details>
<summary>Stillwater 的 Windows 原型画面</summary>

![Stillwater 湖边场景与实时水下观察窗口](stillwater.webp)

水下画面直接读取决定渔获的模拟状态。公开的 C++ 模块可以脱离 Unreal Engine 单独运行。

</details>

每个仓库都包含核心代码和测试运行说明。我使用 AI 编程工具辅助开发和测试。
