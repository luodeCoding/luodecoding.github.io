---
title: MCP 用不起时：一个输入中立的 UI 还原度核验器
date: 2026-12-01 15:36:00
tags:
  - AI
  - MCP
  - UI还原度
  - Harness
  - 工程实践
categories: 技术分享
---

> 一篇关于「把 UI 还原度的判断，从昂贵的采集端里拆出来」的实践记录。
> 上一篇讲我用蓝湖 MCP + Lookin MCP 搭了「设计稿 → 代码 → 真机验证」的闭环。这一篇讲闭环里最容易被忽略、却最该独立的一层——**核验器本身**：当设计平台的 MCP 要付费席位、当运行端工具跑不起来时，怎么用一个不依赖任何平台、不会撒谎的离线工具，把「这个 UI 到底还原没还原」判清楚，并且支持一轮一轮改、一轮一轮复验。文章讲两件事：为什么核验器要和采集端解耦，以及「不撒谎」这三个字在代码里到底是怎么落地的。

## 一、先接上一篇：闭环成了，但采集端是有代价的

上一篇《从 MCP 到 Harness》里，两套 harness 各管一端：

| | 蓝湖 MCP（lanhu-harness） | Lookin MCP（lookin-harness） |
|---|---|---|
| 管什么 | 设计源头：需求文档、设计稿识别 | 运行端：真机/模拟器实时视图层级 |
| 解决什么 | AI 读得懂需求、看得见设计 | AI 验得了实现、对得上真机 |

闭环是通的。但真正天天用下来，会发现**采集端本身是有门槛、有成本的**：

- **设计平台的 MCP 越来越贵。** 以 Figma 为例，官方帮助中心写得很直白：桌面版 MCP server「需要一个 Dev 或 Full 席位，且账号在 Professional / Education / Organization / Government / Enterprise 付费计划上」；远程 MCP 往草稿外写内容还要 Full 席位。免费的 Starter 计划用不了。换句话说，「让 AI 直接读设计稿」这件事，在很多团队里是要先掏钱买席位的。
- **运行端工具要「活着」才能用。** Lookin 那条链路，要 Lookin.app 起着、App 集成了 LookinServer 的 Debug 包、真机或模拟器在前台——任何一环没到位，`get_hierarchy` 就拿不到数据。上一篇里那四个坑（代理劫持、有状态会话、先开 IDE 后开 Lookin、后台假死）全是采集端的脆弱性。
- **不是每个项目都配齐这两端。** 有的项目设计稿在 MasterGo、有的在蓝湖、有的干脆只有一张标注图；运行端可能是 iOS、可能是 Web、可能根本没有可驱动的运行时。

于是问题来了：**「判断 UI 还原没还原」这件事，难道必须绑死在某个付费 MCP、某个活着的运行时上吗？**

不必须。判断需要的只是两组数：设计期望值、运行实测值。这两组数从哪来，可以是付费 MCP，也可以是 XCTest / Appium / Playwright 采的视图树，可以是设计软件导出的 JSON / tokens，甚至可以是人拿尺子量的、对着截图人工核的。**采集方式千差万别，但「拿期望值和实测值做诚实比对」这一层，完全可以独立出来，做成项目无关、平台无关、零依赖的离线工具。**

这就是 `ui-fidelity` 的定位。

## 二、核验器只做三件事，其余一律不做

`ui-fidelity` 是一个输入中立的 UI 还原度核验器。它只做三件事：**定义检查、核验证据、产出报告**。

README 第一屏就把边界划死了：

- 不读取 MasterGo / Figma / 蓝湖，不调用任何设计平台 MCP；
- 不连接 Lookin，不启动模拟器，不截图，不驱动 App；
- 不依赖第三方 Python 包，不做网络请求。

设计值和实测值从哪来，由使用者自己决定。工具只接收**已经取到的值**。

这一层和上一篇的 harness 是什么关系？一张表说清：

| 层 | 干什么 | 谁来干 | 是否依赖外部平台 |
|---|---|---|---|
| 采集层（设计端） | 取期望值 | 蓝湖/Figma MCP、导出 JSON、人工读图 | 是（可能要付费席位） |
| 采集层（运行端） | 取实测值 | Lookin MCP、XCTest、Appium、Playwright、人工测量 | 是（可能要活着的运行时） |
| **核验层** | **比对 + 判结论 + 出整改 + 跨轮追踪** | **ui-fidelity** | **否（纯离线、零依赖）** |

采集层可以换、可以贵、可以暂时跑不起来；核验层不变。把判断从采集里拆出来，好处是：**哪怕这个月买不起 Figma 席位、Lookin 链路又挂了，只要你能用任何办法拿到那两组数，还原度核验照样能跑，而且结论一样诚实。**

规模上它刻意做得很小：核心包约 1900 行 Python（`ui_fidelity/core.py` 1232 行、`cli.py` 321 行、`csv_import.py` 345 行），`pyproject.toml` 里 `dependencies = []`，要求 Python 3.9+。我 grep 过整个包的 import，只有标准库（argparse / base64 / csv / hashlib / html / json / math / re / shutil / struct / sys / zlib / datetime / pathlib），没有任何 socket / urllib / requests——「不做网络请求」不是口号，是 import 层面就断了的。112 个单元测试全绿。

## 三、输入契约：两个 JSON，把「谁说的」刻进证据里

工具只读两个文件：`plan.json`（检查计划）和 `evidence.json`（证据包）。两者都由使用者生成，工具不关心它们来自哪个平台。

```
ui-fidelity/
├── ui_fidelity/        核验核心与 CLI（core / cli / csv_import）
├── schema/             plan / evidence 的 JSON Schema
├── docs/               流程与输入契约
├── examples/           不依赖任何外部工具的示例
└── tests/              核心与 CLI 测试（112 个）
```

`plan.json` 里固定的是「要查什么、期望多少、容差多少、谁确认的映射」：

- **五维加权**：布局 30 / 文字排版 20 / 样式 20 / 文案与金额 15 / 状态表现 15，满分 100。
- **14 条比对规则**：`exact` `number` `frame` `color` `review` `ratio` `gap` `icon-size` `font-family` `alignment` `contains` `non-overlap` `min-size` `text-gap`——从字号、颜色、frame 四元组，到间距、对齐、不重叠、最小点击尺寸都覆盖。
- **每条检查带映射**：`mapping.design_node`（设计侧引用）、`mapping.runtime_node`（运行时引用）、`mapping.confirmed_by`（**谁确认这两个节点是同一个东西**）。
- **场景上下文 9 个键**：platform / width_pt / height_pt / pixel_scale / font_scale / locale / appearance / state / data_id。设备、字体缩放、深浅色、语言、状态、数据 ID 全部锁死。

`evidence.json` 里装的是「实测值 + 截图 + 门禁 + 源码」，而且每一份证据都要自证身份：

| artifact 类型 | 用途 | 硬要求 |
|---|---|---|
| `design` / `prototype` | 期望值来源 | 必须有 revision，且等于 plan 对应版本 |
| `runtime` | 实测值 JSON | 必须有场景、context、build、采集批次、采集时间 |
| `screenshot` | 截图 PNG | 必须有 review（by / note / result） |
| `interaction` | 操作记录 | 门禁使用 |
| `code` | 源码证据 | 必须有仓库相对 source_path |

关键在于**对账机制**：证据的 `build_id`、`source_revision`、`scenario`、`context`、`capture_id` 必须和计划匹配，`captured_at` 必须晚于计划的 `locked_at`；截图 PNG 的像素尺寸必须等于 `width_pt × pixel_scale`（容差 1px）；每份 artifact 的 SHA-256 工具会**重新计算**，和声明值不一致就拒绝使用。证据包还钉死了 `plan_sha256`——计划改了，旧证据立刻作废。

这套契约的意思很直白：**证据不是「一个数」，而是「一个数 + 它是谁、在哪个构建、哪个状态、什么时候、被谁采的」。** 少了任何一项身份，这个数就不配参与验收。

## 四、「不撒谎」是怎么写进代码的：我做了 8 组对抗测试

核验器最难的不是「把两个数相减」，而是**在各种取巧、缺漏、篡改面前，都不给出一个虚假的「通过」**。README 立了三条硬规则，我没有只看文档，而是逐条构造对抗输入真跑了一遍。下面每条都是实测退出码 + 工具原话。

**规则一：覆盖率不能自报。**
`coverage.covered` 必须等于 checks 里实际引用的去重设计节点数。我把声明值篡改成 50（实际只查了 5 个节点）：

```
退出码 2 · error: "coverage.covered 与 checks 实际引用不一致: 声明 50，实际 5"
```

直接判输入错误。你没法靠「谎报一个好看的覆盖率」蒙混。

**规则二：能力不足必须 unknown，不能静默通过。**
每条检查声明 `requires`（需要哪些证据能力），每份证据声明 `provides`（实际能提供哪些）。我把 runtime 证据的 provides 砍到只剩 `frame`：

```
退出码 3 · verdict=incomplete
逐项 reason: "证据 runtime 未声明所需能力: layout / typography / style / content / state"
```

缺能力的检查全部判「未验证」，结论是「证据不足」，而不是「通过」。**「没采到」永远不会被解释成「没问题」。**

**规则三：缺截图 / 缺门禁，即使数值全过也只能 limited。**
三个官方示例（手工数值、截图区域、多状态）数值都符合，但因为没有交互门禁，结论一律是：

```
verdict=limited · assessment=pass · 退出码 5
```

`limited` 不是通过。它的含义是「已检查的部分符合，但证据层级不足以称为完整验收」。示例 README 里专门写了一句：这是刻意的，工具不会把「部分证据」说成完整通过。

三条硬规则之外，我又加了 5 组对抗，全部被挡：

| 对抗手法 | 实测结果 | 工具原话 / 行为 |
|---|---|---|
| 篡改实测值、保留旧 SHA | 退出码 3 incomplete | reason: "runtime 内容为空或 SHA-256 不匹配"（重算哈希拒绝） |
| 采完证据后偷改 plan 权重 | 退出码 2 | "证据包引用的计划已变化；不能检查后改权重或场景" |
| 把演示数据混进真实验收 | 退出码 3 | "runtime 是演示数据，不能用于实际验收" |
| 计划声明 gates_required=false 却跑 --strict | 退出码 2 | "严格模式要求交互门禁，当前计划声明 gates_required=false" |
| 全部通过但覆盖率 5.6% < 阈值 50%，加 --fail-on-coverage | 退出码 3 incomplete | 即使全过，低覆盖照样判证据不足 |

最后一条尤其关键：**「全过」和「查全了」是两件事。** 只查了 5% 的节点就算每一项都符合，也不能说这个页面还原了——`--fail-on-coverage` 会把这种「以偏概全」直接打回证据不足。

退出码一共 6 档，每一档都有明确语义，CI 里可以直接拿来做门禁：

| 码 | 含义 |
|---|---|
| 0 | 通过（完整证据） |
| 1 | 有差异或门禁失败 |
| 2 | 输入无效 |
| 3 | 证据不足 |
| 4 | 仅演示数据 |
| 5 | 有限验证（缺截图/门禁，或计划声明了受限证据） |

还有一个细节值得说：报告 HTML 带了 `Content-Security-Policy: default-src 'none'; img-src data:`——截图以 data URI 内嵌，报告本身不加载任何外部资源。一个离线核验器，连产出的报告都不给网络留口子。

## 五、多次绘制：旧证据不能证明「这次修好了」

用户场景里最实际的一条是「多次绘制」——AI 一轮一轮改 UI，每改一版都要重新核验。这里最大的陷阱是：**拿上一轮的旧证据，声称这一轮修好了。**

`ui-fidelity` 用跨轮问题清单（`--ledger issue-ledger.json`）把这件事管死。我构造了一个两轮 demo 真跑：

**第一轮**：价格字号期望 14pt，实测 16pt（差 2pt，容差 0）。

```
退出码 1 · verdict=fail · 已确认得分 80/100（文字排版维度丢 20）
ledger: open 1
整改任务 UI-0cba545f8e90 · P1 · investigate
  findings: "差值 2 pt；容差 0 pt"
  next_action: "先补证据和定位，再生成整改建议；不要猜测修改"
  requires_user_authorization: true
```

注意整改任务的状态是 `investigate`（待排查），不是「可以直接改」。工具列了一串 gaps：缺原因分析、缺复现步骤、缺源码定位……**证据不齐时，它拒绝给出「ready_for_review」的整改建议，更不自动改代码。**

**第二轮**：把字号改回 14pt，用**新构建 build-43、新采集批次**重新采证据。

```
退出码 5 · verdict=limited · assessment=pass · 已确认得分 100/100
ledger: verified 1 · open 0
issue 历史: [(build-42, open, fail), (build-43, verified, limited)]
resolution: automatic_verification — "same issue checks passed in a new audit"
```

同一个问题 ID（`UI-` + 标题与键的 SHA 前 12 位）跨轮稳定，状态从 open 翻成 verified，靠的是**新构建上的新证据**，不是上一轮的残留。清单状态一共六种：`open / needs_evidence / verified / regressed / retired / deferred`。其中 `regressed` 专门抓「上一轮已 verified、这一轮又 different」的回归——改着改着把原来对的改坏了，会被单独标出来。

整改任务这一侧也卡得很严：只有提供了源码证据、并通过核对的任务才会给 `ready_for_review`；`investigate`（证据不齐）和 `out_of_scope`（既有问题、本次范围外）一律禁止套用修改。`repair_tasks.json` 里写着一句执行契约：

> 「本文件是核验数据与建议，不是执行授权……只允许经复核授权的 ready_for_review 任务进入修改。」

这就是「多次绘制」能放心跑的前提：**每一轮都要新证据，每一个整改都要人授权，工具自己绝不越界改业务代码。**

## 六、不想手写 JSON？一张 CSV 检查表就够

手写 plan/evidence 两个 JSON 门槛不低，所以工具给了 `import-csv`：一张检查表直接生成两个文件。多状态页面用一张表就能表达：

```csv
scenario,state,check,dimension,rule,expected,actual,unit,tolerance
main,default,price_font,typography,number,14,14,pt,0
active,active,price_font,typography,number,14,13.6,pt,0.5
```

每个 `scenario` 自动拆成独立的 design/runtime 证据；加 `screenshot` 列可以逐场景给截图；加 `region` 列会在报告截图上画框——**绿=符合，红=差异，黄=未验证**。规则还能按期望值类型自动推断（数字→number、四元数组→frame、#hex→color）。

另有 `doctor` 子命令，只检查本地输入完整性，**不探活任何外部工具**——这跟上一篇 Lookin 那个要五步链路自检的 doctor 是相反的设计：核验器根本没有外部链路可探，它的 doctor 只问「你这两个 JSON 自身齐不齐」。

## 七、实测踩坑与诚实的边界

按「写文章即审计」的习惯，我把整个包跑了一遍（112 测试、3 示例、8 组对抗、2 轮 ledger），也顺手记了几处漂移和**这套方法真正的边界**。后者更重要——只写光鲜面是不诚实的。

**先说审计发现的两处小漂移（低风险，登记待拍板，未擅自改作者的仓）：**

1. `core.py` 末尾 argparse 的 epilog 写着「参考 demo.py 生成带水印的完整输入样例」，但仓里并没有 `demo.py`，实际样例生成器是 `examples/build_examples.py`。文档指向了一个不存在的文件。
2. `core.py` 里还留着一个旧的 `main()`（约 1209 行起），而真正的 CLI 入口是 `cli.py:main`（`__main__.py` 导入的是后者）。core 里那份是历史遗留，和现行 CLI 的退出码/参数已经不完全一致，容易误导读源码的人。

这两处都不影响核验正确性，属于文档/遗留代码层面，建议作者顺手清一下。

**再说这套方法没解决的骨头（这才是该写进正文的）：**

- **输入中立 ≠ 零成本取数。** 核验器把「判断」解耦了，但「拿到实测值」这件事的成本一点没少。不买 Figma 席位、Lookin 又跑不起来时，你要么人工拿尺子量、对着截图核（费人力），要么自己搭 XCTest / Appium / Playwright 采集器（费工程）。**它省的是「判断层的重复造轮子和平台绑定」，不是「采集本身」。** 指望装个它就凭空有了实测值，是误解。
- **覆盖率的分母仍是自报的。** 工具能校验「covered 等于实际引用的节点数」，但「设计稿一共有多少节点」（`design_nodes`）这个分母来自使用者。没有真实设计源时，你少报分母就能把覆盖率做得好看——工具无法凭空知道设计的完整性。这是输入中立必须付出的代价：它信任你给的分母，只帮你把「分子」钉死。
- **映射对不对，工具不裁决。** `mapping.confirmed_by` 是一个人的断言：「我确认设计节点 A 和运行时节点 B 是同一个东西」。映射错了，比对再精确也是错的。工具刻意不自动裁决设计/原型冲突（`conflict: true` 直接判未验证），把这个判断留给人。
- **这不是像素比对。** 截图走的是 `review` 规则——人工给出 pass/different 并署名，工具把结论落成可追溯记录，**不会用截图相似度替代判断**。想要逐像素 diff 的人会发现它不干这个。
- **它还很新。** v0.1.0、单 commit、示例都是合成的。112 个测试和 8 组对抗证明的是「核验逻辑自身严密」，还没在真实迭代里大规模复测过。把「逻辑严密」当成「实战验证过」，是两回事。

## 八、沉淀下来的设计原则

接上一篇那五条 harness 原则，这个核验器又补了三条，都是「判断层」特有的：

1. **判断与采集解耦。** 核验器只吃「已经取到的值」，不碰任何平台。采集端可以贵、可以挂、可以换，判断层不动。
2. **诚实优先于好看。** 覆盖率不能自报、能力不足判 unknown、缺证据降 limited、演示数据挡在验收外、低覆盖即使全过也打回——宁可给一个难看的「证据不足」，不给一个虚假的「通过」。
3. **工具算差异，人做裁决。** 映射要人确认、冲突不自动裁决、整改要人授权、业务代码绝不自动改。核验器刻意把「判断责任」留在人这一侧——它能算清差了多少，但「这算不算问题、要不要改、谁来负责」不是它该替人决定的。

第三条和上一篇的落点是一致的：AI 负责采集与生成，人负责裁决与授权。核验器把这条边界写成了代码——`requires_user_authorization: true`、`execution_contract` 里那句「不是执行授权」，都是同一个意思。

## 写在最后

上一篇解决的是「怎么把 MCP 用好」，这一篇解决的是「MCP 用不起、或者不想被它绑死时，判断层怎么独立活下来」。

方向是明确的：采集端的 MCP 生态会越来越丰富、也越来越贵；但「拿两组数做诚实比对」这一层，值得做成项目无关、平台无关、零依赖的离线工具，让它不随任何一家平台的席位政策起伏。`ui-fidelity` 现在还在打磨——真实迭代的大规模复测、采集端的更多适配示例、把上面两处文档漂移清掉，这些收尾没做完，所以**暂时不打算封装发布**。等坑填得差不多，大概率会整理共享出来，欢迎拍砖。

---

*（文中项目信息已脱敏。ui-fidelity 为作者自研的输入中立 UI 还原度核验器；Figma MCP 席位要求引自 Figma 官方帮助中心「Guide to the Figma MCP server」与官方 Pricing 页，核对日期 2026-12-01。文中所有退出码、错误原话、得分与 ledger 状态均为本机真跑实测，非文档转抄。未包含任何私密配置、凭据或内网路径。）*