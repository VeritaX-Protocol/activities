# activities

🌐 **English** · [Español](README.es.md)

Mirror of the activity of the **VeritaX-Protocol** organization. Every commit of every public repository of the organization is replicated here, 1 to 1, as an empty commit:

- message: `repo - original subject` (first line of the message only; commits made before 5 Nov 2026 use the format `[repo] subject`);
- author and date: those of the original commit;
- body: `Source: VeritaX-Protocol/repo@sha`, which avoids duplicates.

It lets tools that read only one repository (such as Apex) see the activity of the whole organization by pointing at this one.

## How it is updated

The [`sync`](.github/workflows/sync.yml) workflow runs every 30 minutes (and by hand with *Run workflow*). It runs [`scripts/sync.sh`](scripts/sync.sh), which creates the missing commits and ends with a check: per repo, the mirrors must be at least as many as the commits of the original.

Rules: `activities` does not mirror itself; only public repos are mirrored; new repos join on their own.

**Updating right away:** GitHub often delays scheduled workflows (in practice they run every 4 to 6 hours, not every 30 minutes), so a new commit can take a while to show up here. When you need it reflected at once, run *Run workflow* (*Actions* tab → `sync` → *Run workflow*) or, from the terminal, `gh workflow run sync.yml`. This starts the sync immediately instead of waiting for the next scheduled run.

Local: `scripts/sync.sh` (needs an authenticated `gh`) or `scripts/sync.sh verificar`.
