# startup-sadahaq-

Startup site

Synced automatically from the live server by `gh_app_sync.py`. This file is regenerated on every sync.

| Field | Value |
|---|---|
| Host | `het` |
| Domains | `startup.sadahaq.org` |
| Last sync | see latest commit date |

## Sources on the server

| Server path | Repo path |
|---|---|
| `/var/www/startup.sadahaq.org` | `/` |

## Environment

Secrets are not in this repo. Required variable names (values live in the server `.env`):

- none found

## Run / deploy from Kiro (web or mobile)

```bash
ssh het
# live code: /var/www/startup.sadahaq.org
# re-sync this repo from the live server:
python3 /root/gh-sync/gh_app_sync.py --host het --only startup-sadahaq-
```

Not included: .env files, keys, databases, media (audio/video), archives, uploads, node_modules, files over 20 MB. Code changes pushed here are not auto-deployed; copy them to the server path above and restart the unit.
