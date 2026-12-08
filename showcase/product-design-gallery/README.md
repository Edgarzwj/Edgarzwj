# Product Design Gallery

By Edgar

[Browse the case gallery](cases/) · [Contribute a case to Edgar](CONTRIBUTING.md)

**Where to get the skill** · Agensi listing pending. This page will link directly to the product and show its price if a paid edition launches.

A team reviewing an interaction can compare two versions side by side, record what happened and tie its decision to a specific version and task. The example below comes from an offline prototype with fictional files.

## What should happen when one of three exports fails?

Two files are ready. The third, `Spring index.csv`, failed. The user wants to recover that file and keep the completed exports available.

| Version | Action | Observed result |
| --- | --- | --- |
| Batch retry | Choose **Retry all** | All three files return to processing, including the two that had finished. |
| File retry | Choose **Retry Spring index.csv** | Only the failed file returns to processing. The two completed files stay ready. |

For recovery of one failed file on desktop, the second interaction preserves completed work. A reviewer can record that conclusion against this version, then evaluate a separate failure of the entire batch on its own evidence.
