---
name: layer-attribution-regression
description: 用于测试已有脚本。运行前与用户确认待测脚本、输入、三个用例和运行影响，执行后根据实际输出报告结果。
---

# 已有脚本的测试

## 1. 确认待测脚本

从用户本次指定的脚本开始，核对脚本路径、运行入口和待验证的行为。用户尚未指定脚本，或有多个候选脚本时，先询问用户。需要新增或修改测试文件时，把拟改动的文件列入确认范围。

## 2. 确认输入和三个用例

按本次约定的输入方式设计三个用例。对每个用例，列出输入文件、每份文件的样本数、与其他用例的关键差异和通过条件。脚本没有文件输入时，记录实际使用的输入和数量。根据脚本的预期行为选择正常、边界或异常输入。可从一组正常输入出发，为两个负例各改变一项条件，便于确认触发了哪个检查。

## 3. 确认运行影响

运行前说明会读取、写入或覆盖哪些文件，以及是否会产生网络请求或改动外部数据。用独立的临时目录或测试环境隔离会写入的结果。把脚本、用例和运行影响一起交给用户确认，确认后再编写测试和执行。

## 4. 实际运行并记录

优先使用项目已有的测试方式，运行实际脚本或调用它的正常入口。记录实际命令、退出码、原始输出和每个用例的结果。三个用例都实际执行并达到各自的通过条件时，才报告全部通过。预期拒绝输入的用例应核对具体错误及约定的结果状态。没有运行的用例标注“未验证”并说明原因。若新增或修改了测试代码，附上相应文件或差异。

## 5. 遇到意外失败先报告

先保留失败输出，告诉用户哪个用例失败、预期和实际结果有什么差异，以及运行产生了哪些影响。需要修改待测脚本、改变已确认的输入规模或更换验收标准时，说明理由并请用户确认新的范围。复测时区分首次失败和复测结果。

## 参考来源

- 借鉴先执行验证、再依据本次证据报告结果的做法。[Superpowers `verification-before-completion`](https://github.com/obra/superpowers/blob/main/skills/verification-before-completion/SKILL.md) · [MIT 许可证](https://github.com/obra/superpowers/blob/main/LICENSE)
- 借鉴用固定测试数据覆盖正常和异常行为的做法。[JakubMikolajek `python-testing`](https://github.com/JakubMikolajek/codex-skills-collection/blob/main/skills/python-testing/SKILL.md) · [MIT 许可证](https://github.com/JakubMikolajek/codex-skills-collection/blob/main/LICENSE)
