# NOTICE

本仓库的 `skills/product-flow/SKILL.md` 是把若干公开方法论与开源实现合成的一份作业流程。

**明确声明：正文为自主撰写，未逐字复制任何来源的文本。** 下列来源提供的是结构、术语与交互形式层面的启发，各自的权利归其原作者。

## 构成来源

### 1. obra/superpowers

- 作者：Jesse Vincent (obra) 及贡献者
- 仓库：https://github.com/obra/superpowers
- 许可：MIT
- 提供：实现计划的结构、TDD 的 RED-GREEN-REFACTOR 纪律、代码审查与验证的收尾节奏、子代理逐任务执行的编排方式，以及「先想清楚再动手」的整体取向。
- 边界：本仓库不包含 Superpowers 的任何技能文件。需要时请从上游获取，本技能仅在 SKILL.md 中指名引用其技能名称作为可选依赖。

### 2. Kiro spec 工作流

- 提供方：AWS Kiro
- 文档：https://kiro.dev/docs/specs/
- 提供：requirements → design → tasks → implementation 的四段切分，以及「需求先于设计、设计先于任务」的强制顺序。
- 边界：仅借用阶段划分这一思想，未使用其模板文本或工具。

### 3. Double Diamond

- 提供方：Design Council（英国设计委员会）
- 文档：https://www.designcouncil.org.uk/our-resources/the-double-diamond/
- 提供：discover → define → develop → deliver 的双菱形结构，即「先把问题空间发想清楚并收敛成问题定义，再发想并收敛成方案」。
- 边界：仅采用其前后两段的顺序逻辑，未使用其图示或原文。

### 4. ISO/IEC/IEEE 12207

- 提供方：ISO / IEC / IEEE
- 标准页：https://www.iso.org/standard/90219.html
- 提供：软件生命周期覆盖范围——从构想、开发，到运维、维护、退役，而不止于「开发完成」。
- 边界：仅作为「流程要覆盖到维护阶段」的依据引用，本仓库不包含该标准的任何条文。

### 5. 社区 grilling 类技能

- 参考对象：`zeroes-ones/Skills` 中的 `grilling` 技能、`m1nga/grilling`
- 提供：「一次只问一个问题」「每题附带推荐答案」「走完决策分支再定稿」的交互形式。
- 边界：**未采用其正文。** 其中一份实现经阅读后判定为模板化程度过高（大量重复段落与无出处的成本数字），因此只取交互形式这一层，正文重写。

### 6. DeepSeek Harness

- 仓库：https://github.com/deepseek-ai/deepseek-harness
- 提供：技能加载机制、`disable-model-invocation` 与 `user-invocable` 的调用策略开关、`ask_user_question` 交互工具。
- 边界：本技能是该平台的技能包，不含其源代码。

## 关于「经验合成」的说明

本技能最初由两段内容组成——一段负责前期需求拷问，一段负责后期实现编排——现合并为单一入口。合并的依据是：两段的分界点在于「spec 是否已经定稿」，而这是同一条流程上的一个检查点，不是两个独立工具。

流程六步的划分不是任何单一来源的原创，是上述三套方法论（Kiro 的四段、Double Diamond 的两段、12207 的生命周期）在「个人或小团队用 AI 做产品」这一场景下的收敛结果。任何一步的论证都可以追溯到上列来源之一。

## 免责

方法论本身不保证产出质量。本技能提供的是顺序与检查点，不是正确性证明。作者不对使用本技能产生的任何项目结果承担责任。

## 若您认为此处存在未标注的归属

请通过仓库的 Issue 联系，说明具体来源与依据，会及时补充或移除相应内容。
