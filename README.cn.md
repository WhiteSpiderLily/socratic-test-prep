# 考试刷题

刷题 —— 提供苏格拉底式引导、错因记录与可复用的题库，全部以纯 Markdown 文件存于本地磁盘。

## 技能一览

| 技能 | 作用 |
|------|------|
| `socratic-problem-solving` | 逐题引导推理，绝不提前给出答案。四级提示梯度递进，只有在用户说出 `I give up` 后才给出完整推导。 |
| `mistake-log` | 记录思维盲点与可迁移的突破信号。字段精简，填写快速，适合面试前回顾。 |
| `question-bank` | 收藏值得反复重做的题目。随机抽题，并把路径交给 `socratic-problem-solving` 重做一轮。 |

所有数据都存放在当前工作目录下的 `.test-prep/`：

```
.test-prep/
├── mistake-log/      # YYYY-MM-DD-<topic-slug>.md
└── question-bank/    # YYYY-MM-DD-<topic-slug>.md
```

无数据库、无脚本、无网络请求。只有你完全掌控的 Markdown 文件。

## 安装方式

把本 `test-prep` 目录（含 `skills/` 的那个文件夹）复制到项目的 skills 目录中：

```bash
# Claude Code
cp -r /path/to/test-prep/skills/* /path/to/project/.claude/skills/

# Or any agent harness that reads .agents/skills/
cp -r /path/to/test-prep/skills/* /path/to/project/.agents/skills/
```

安装后，确认你的框架已识别这三个技能（如在 Claude Code 中会出现在技能列表里）。

## 场景与使用示例

### 1. 带提示地练习一道题，且不提前给答案

粘贴一道题（或指向题库中的某个文件），请求苏格拉底式辅导。

```
$socratic-problem-solving
[在此粘贴题目]
```

也可以直接指向已保存的文件：

```
$socratic-problem-solving
/Users/you/project/.test-prep/question-bank/2026-06-14-conditional-expectation.md
```

流程：
1. 技能只复述题目（忽略文件中已嵌入的答案）。
2. 你来尝试。它每次只回复一个引导性问题。
3. 提示等级只在卡壳时才升级：**方向提示 → 具体线索 → 第一步操作 → 放弃模式**。
4. 仅在你想要完整推导时说 `I give up`。

### 2. 记录刚做完的题目中的思维盲点

在当前对话中解完题（或刚突破卡壳）后：

```
$mistake-log add
```

技能会按固定模板起草一条记录：

```markdown
## 2026-06-14 | Approach | Conditional expectation

**Problem**:
...

**Blind spot**:
...

**Breakthrough signal**:
When seeing ..., first think of ...

**Ask myself next time**:
...
```

回复 `yes` 写入、`edit` 修改、`skip` 丢弃。

### 3. 收藏一道值得重做的题目

```
$question-bank add
```

从当前对话抽取最近的题目与答案，起草：

```markdown
## Probability | Conditional probability

**Problem**:
...

**Answer**:
...

**Source**: (可选)
```

回复 `y` 写入、`e` 修改、`s` 跳过。

### 4. 从题库随机抽一道题

```
$question-bank random
```

可选过滤参数：

```
$question-bank random --path ./other-bank
$question-bank random --topic martingales
```

返回一行指向已保存文件的路径，例如：

```
Use socratic-problem-solving with this file path: /abs/path/.test-prep/question-bank/2026-06-14-ost-stopping.md
```

把该路径交给 `$socratic-problem-solving` 重做一轮。