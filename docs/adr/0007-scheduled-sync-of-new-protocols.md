# 0007: Scheduled sync of new protocols and a central log

Date: 2026-11-28
Status: accepted

## Context

The index holds the legislative periods 19 to 21, loaded by hand with the `download` and `import` commands. The Bundestag publishes a new protocol after each session and corrects protocols in the weeks afterwards. The index should follow without manual work, on a host that has no memory to spare (see [ADR 0005](0005-first-deployment-on-a-raspberry-pi.md)).

The Open Data page has no API for the protocol list. Its file lists are loaded from an undocumented endpoint (`/ajax/filterlist/...?offset=n`), which the `download` command already uses. An entry carries the file name (period and session), a title with the date and the URL. The URL contains a blob id that changes with every revision, but the listing has no status or version, and the XML root does not always have one either.

The owner also wants to see what the sync did (how many speeches are in the index per period, how many imports failed, how many speeches were added, updated or removed) and wants one central log for the whole system.

## Decision

- **A `sync` command in the indexer** reads the list of one legislative period (default: the current one), fetches protocols straight from the Bundestag and imports them without keeping XML files. The HTTP source sits behind an interface, so the command is tested without network.
- **Change detection needs no new field.** A protocol is fetched when its session is not in the index yet, or when it is one of the newest `n` sessions (default 10), because corrections happen shortly after a session. The importer then writes only speeches whose content hash changed, so an unchanged protocol writes nothing. `--all` checks every protocol of the period, and `--from` and `--to` check a date range, for repairs and backfills. A daily run is about a dozen list requests plus one request per checked protocol, one second apart.
- **A blocked or incomplete list is an error.** The Bundestag page has a bot protection. During development, repeated full runs from one machine (about a thousand requests in an hour and a half) made it redirect every request to a challenge page. The command never works around this. It fails when the list is empty, when it has fewer protocols than the page announces, or when a request returns an error, so a block cannot look like "nothing new".
- **A protocol is the truth for its session.** Speeches of that session that are no longer in the protocol are deleted, unless the protocol contains no speech at all, which more likely means a broken file.
- **One broken protocol does not stop the run.** It is reported, the others are imported, and the command exits with an error at the end.
- **A daily timer on the host runs the job** as the `indexer` service of the production Compose stack (profile `jobs`). The timer units live in `wortlaut-infra` and are installed by `deploy.sh`, so a merged change rolls out like any other revision.
- **Results go to one central log in Elasticsearch**, the data stream `wortlaut-logs`, with ECS-style common fields (`@timestamp`, `service.name`, `log.level`, `event.action`, `event.outcome`, `message`). The sync writes an event per protocol and per run, including counts of speeches added, updated and removed and the reason of a failure. The template, one year of retention and the write permission of the indexer user are set up by `wortlaut-infra` on every deployment, so the other services can use the same stream later. A log that cannot be written never fails an import.
- **Dashboards are code.** Two Kibana dashboards (speeches in the index; sync results and all log events) are kept in `wortlaut-infra` as exported saved objects and imported on every deployment.
- **Airflow stays postponed.** The sync is one idempotent command with a clear exit status, so it can later become an Airflow task without changes to the indexer.

## Consequences

- A run downloads about ten protocols (10 MB) and takes under a minute. The container is limited to 512 MB.
- A correction of a protocol that is older than the newest ten sessions is only picked up by a run with `--all` or with `--from` and `--to`. If the host IP is ever challenged by the Bundestag, the daily run fails visibly and picks up after the block is lifted.
- A session without any speech is fetched again on every run, which is cheap and rare.
- The listing endpoint can change without notice. The command fails loudly then, and the importer for local files keeps working.
- The API and the frontend do not write to the central log yet. That needs a log shipper, which is a separate step. Fields that other services need are added to the template in `wortlaut-infra`.
- Dashboards in Kibana are overwritten by the file in the repo on every deployment. Changes are made in Kibana, exported and committed.
- A failed run is visible in the log, in the dashboards and in the status file on the host, but not on GitHub.
