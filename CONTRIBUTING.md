# Contributing

Thanks for helping keep this list current. PQC moves fast, and stale entries are worse than missing ones.

## What belongs here
- **Standards and drafts** (NIST, IETF, ISO, ETSI and others).
- **Government and regulator guidance**, and sector guidance (finance, telecom, health).
- **Significant deployments** by major platforms, protocols and open-source projects.
- **Research**: peer-reviewed papers, preprints from credible authors, and serious engineering write-ups.
- **Open-source libraries and tools** with a track record.

## What doesn't
- Commercial product marketing, webinars or gated content.
- Unsourced claims, or news coverage when a primary source exists (link the primary source and add coverage only if it adds analysis).
- Duplicates.

## Format
```
- [Title](URL) - Short description. Organization/Author. Mon DD, YYYY.
```
- Put entries in the right section, **newest first** in dated lists, alphabetical otherwise.
- Use the source's own status words (*Final*, *Proposed Standard*, *Informational*, *Draft*).
- Mark items from the last 90 days with **[NEW]**, and remove the marker from items older than 90 days.

## Keeping "Latest Advancements" current
When something significant happens (a final standard, a major policy deadline, a large deployment, a notable cryptanalysis or quantum resource-estimate result):
1. Add it to the relevant section of [README.md](README.md).
2. Add a row to [docs/latest-advancements.md](docs/latest-advancements.md) under the right month.
3. If it is one of the most important items of the month, add it to the **Latest Advancements** summary at the top of the README.
4. Update the quick-reference guides if it changes a deadline, a size, a status or a support matrix.
5. Bump the **Last reviewed** date on the pages you touched.

## Link checks
Check links with [lychee](https://github.com/lycheeverse/lychee) before opening a pull request:
```bash
lychee --accept 200,206,403,429 '**/*.md'
```
Some government sites block automated checkers; those are listed in [.lycheeignore](.lycheeignore).

## Submitting
- **Pull requests** are preferred.
- **Issues** are welcome if you're unsure where something fits, or to report a stale or broken link.
