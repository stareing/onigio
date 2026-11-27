# GitHub and Hugging Face trends on onigio.com

Onigio runs its own monitor of open-source activity and publishes it for free.

## GitHub trends

[onigio.com/apps/trending](https://onigio.com/apps/trending)

- Tracks every public GitHub repository with at least 50 stars: about 868,000 repositories as of November 2026.
- Records each repository's star count once a day, and computes 1-, 7- and 30-day star growth (current stars minus the snapshot from that many days ago).
- Groups repositories by domain, topic, language and the words in their descriptions, to show which areas are heating up.
- Flags repositories that look like star farming instead of silently dropping them, and excludes forks from the counts.
- Reads the public GitHub event stream every hour for pushes, stars, forks, pull requests, issues and releases, and shows a live feed of what is happening right now.
- For the 300 fastest-growing repositories it also shows weekly commit activity.

Known limits: 7-day growth is only known for repositories that have at least two snapshots, the event stream has no "repository created" events, and commit counts cover only those 300 repositories.

## Hugging Face trends

[onigio.com/apps/trending/huggingface](https://onigio.com/apps/trending/huggingface): models and datasets on the Hugging Face Hub, refreshed every 30 minutes, with download counts.

## Open-source tool radar

[onigio.com/apps/tools](https://onigio.com/apps/tools): MCP servers, Skills and CLI tools collected from the official MCP registry and GitHub. Entries are not reviewed by hand.

## Using the numbers

You may quote the numbers with a link back to the page they came from. Please give the "as of" date: growth figures are computed from daily snapshots and can lag a day or more.
