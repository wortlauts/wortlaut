# Wortlaut

Wortlaut ("exact wording") is a search engine over German Bundestag speeches: type a word or a sentence and see where, when and by whom it was said before.

This repository is the **meta repo**. It holds the overview, the brand assets and a VS Code workspace. The code lives in separate repos under the [`wortlauts`](https://github.com/wortlauts) organisation.

> Live: the speeches of legislative periods 19 to 21 are searchable with highlights, filters and a trend chart.

## Repositories

| Repo | Content | Technology |
| --- | --- | --- |
| `wortlaut` (this repo) | overview, brand assets, workspace | Markdown |
| `wortlaut-indexer` | load protocols, parse, write to Elasticsearch, own the index template and document schema | .NET CLI |
| `wortlaut-api` | search, trend and speaker endpoints, OpenAPI contract | .NET web API |
| `wortlaut-frontend` | search, trend chart, speech detail | Next.js |
| `wortlaut-infra` | local and production stack | Docker Compose |

Only the indexer writes to Elasticsearch, the API only reads, and the frontend talks only to the API.

## Brand

Logos, icons, colours, fonts and usage rules are in [brand](brand), see [brand/README.md](brand/README.md).

## Working on all repos at once

Clone the repos as siblings into one folder and open `wortlaut/wortlaut.code-workspace` in VS Code:

```text
<workspace>/
  wortlaut/            this repo
  wortlaut-indexer/
  wortlaut-api/
  wortlaut-frontend/
  wortlaut-infra/
```

The workspace file lists only the repos that exist; add a folder entry when you clone another repo.

## Data and legal notes

Source data are the official plenary protocols of the Bundestag, which are official works and not protected by copyright (section 5 UrhG). Bundestag audio and video are only ever linked, never hosted. The protocols come from the [Bundestag open data page](https://www.bundestag.de/services/opendata).

## Licence

Code and documentation are released under the [MIT licence](LICENSE). The brand assets in [brand](brand) (logo, symbol, icons, social images and the overview) are copyright 2026 doc.void, all rights reserved, and are not part of the MIT licence. The fonts keep their SIL Open Font License 1.1.

## Language

Everything technical (repo names, code, routes, JSON fields, commits, issues, READMEs) is in English. Only the user interface is German.
