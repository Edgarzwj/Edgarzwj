# Product Design Gallery · 产品设计评审板

By Edgar

[Browse the case gallery](cases/) · [Contribute a case to Edgar](CONTRIBUTING.md)

**Where to get the skill** · Agensi listing pending. This page will link directly to the product and show its price if a paid edition launches.

**GitHub hosts this preview only.** A paid edition is planned for Agensi.

Compare two versions of one task, record what changed, and give your team a check they can repeat. A good review can turn on a detail that disappears by the time you see the final screen.

## One export failed. What happens to the other two?

Two files are ready. A third, `Spring index.csv`, failed. You need one of the completed files while the CSV retries.

Here is what happened in two versions of an offline prototype using fictional files.

| Action | Files processing during retry | Files still ready |
| --- | ---: | ---: |
| Retry all | 3 | 0 |
| Retry the failed file | 1 | **2** |

**Recommendation** — Put the retry action on the failed row. The user can recover the CSV while the two completed files stay ready.

**Check it in the product** — Retry one failed file. While it is still processing, open both completed files. Check that each download works and that neither file reenters the queue.

<details>
<summary>中文介绍 · 重试一个失败的文件，另外两份还能用吗？</summary>

三份文件中只有一份导出失败。点「全部重试」，三份文件都回到处理中。点失败行的「重试」，另外两份仍显示就绪。针对这次任务，建议把重试放在失败的文件旁边。

同事验收时，在重试还没结束前分别打开另外两份文件，核对它们能否正常下载。这样就能看出两版操作对已完成文件的影响。

以上是虚构文件的原型示例。GitHub 仅展示案例，付费版计划通过 Agensi 发布。

</details>

## How I review a decision

I use Codex to build the comparison and ask Claude Code to predict which items each button will affect. Then I try the actions and compare the prediction with what actually happens.
