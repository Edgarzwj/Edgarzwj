# Product Design Gallery

By Edgar · A preview of the design review skill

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

## How I review a decision

I use Codex to build the comparison and ask Claude Code to predict which items each button will affect. Then I try the actions and compare the prediction with what actually happens.

**Availability** — A paid edition is planned for Agensi. The product link and price will appear here when published.
