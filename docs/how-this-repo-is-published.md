# How these guides are published

Notes on why this lives on GitHub, what goes in it, and what stays out.

## Why GitHub

- **Version history:** laws change. Every update is dated and visible in the commit history.
- **Corrections in the open:** readers can open an issue or a pull request.
- **Code next to the guide:** scripts, queries and policies sit beside the explanation.
- **Proof of work:** hiring managers and clients can see real depth, not just a certificate list.

GitHub is the source. Each guide is also shared as:

| Channel | Format |
|---|---|
| LinkedIn | A short post with the key point and a link in the first comment, or a PDF carousel |
| Personal site | A blog version of each guide linking back here |
| Medium, Hashnode or dev.to | Optional cross-post for search reach |

## What goes in

- Guides written in my own words
- Generic scripts, KQL queries, PowerShell, Terraform and policy JSON that work in any lab tenant
- Sample data that is fake or generated
- Checklists and audit test lists

## What stays out

- Client names, tenant IDs, domains, IP ranges or screenshots from client environments
- Anything covered by an NDA or an employer's confidentiality policy
- Secrets, keys, connection strings
- Copied text from paid standards (ISO standards are copyrighted; summarise in your own words)

Before every commit: search for client names, GUIDs and internal domains.

## Licence

Pick a licence before others start reusing the work. A common split:

- Code: MIT licence
- Written guides: Creative Commons Attribution 4.0 (CC BY 4.0)
