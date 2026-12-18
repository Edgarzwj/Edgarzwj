# Retry one failed export

By Edgar · original fictional example for the public gallery.

**Task.** Recover one failed file from a three-file export on desktop. Start with two files ready and one failed.

| Version | Action tried | Observed result |
| --- | --- | --- |
| A · batch retry | Choose **Retry all**. | All three rows re-enter processing, including the two completed exports. |
| B · individual retry | Choose **Retry Spring index.csv** on its failed row. | Only that file re-enters processing. The ready files stay available. |

**Recommendation.** Use individual retry for a partial failure. The prototype covers desktop recovery of a single file. A failed batch with no completed rows needs its own comparison.

[Project overview](../../README.md)
