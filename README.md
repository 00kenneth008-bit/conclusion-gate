# Conclusion Gate — 结论先过审

## 中文

**是什么**：一个给 AI agent 用的流程 skill。凡是「失败原因」的结论、且结论会让人动手（改密码、换配置、重注册、删数据），发出前必须先过这一关。

**解决什么痛点**：agent 自己诊断、自己下结论时，假设会带着结论走，文字规矩拦不住。典型事故：没跑诊断就断言「密码错」，用户白改两次密码。本 skill 用结构解决：证据和结论分离，确定性预检先行，再让新鲜上下文（最好是不同模型）只看原始证据独立判断。

**怎么用**：把 `SKILL.md` 放进你的 agent 的 skill 目录，或把内容并入系统提示。触发条件、七个步骤、清单类输出的另一道门都在文件里。

**示例**：
- 坏：页面能打开、按钮在位 → 「证实了是 IP 被拦」。这是必要非充分条件，措辞超过了证据。
- 好：「可能是 IP 被拦，待换网络实测验证」；或跑区分性测试拿到结果本身再说。

## English

**What it is**: A process skill for AI agents. Before stating any
failure-cause conclusion that would send someone to do work — change a
password, edit config, re-register, delete data — the conclusion must
pass this gate.

**The pain it solves**: When an agent diagnoses and concludes in the same
context, its hypothesis travels with the conclusion and written rules
don't stop it. Classic incident: declaring "wrong password" without
running the verbose diagnostic, sending the user to change it twice for
nothing. The fix is structural: separate evidence from conclusion, run a
deterministic pre-check, then let a fresh context (ideally a different
model) judge the raw evidence alone.

**How to use**: Drop `SKILL.md` into your agent's skills directory, or
merge it into your system prompt. Triggers, the seven steps, and the
separate gate for checklist outputs are all in the file.

**Example**:
- Bad: page loads, button present → "confirmed: IP is blocked."
  Necessary is not sufficient; the wording outruns the evidence.
- Good: "possibly IP-blocked, pending a test from another network" — or
  run the discriminating test and report the outcome itself.

## License

MIT. Feedback welcome via issues — especially cases where the gate
passed a bad conclusion or blocked a good one.
