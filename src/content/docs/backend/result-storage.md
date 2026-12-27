---
title: Result Storage
description: How result pages are kept in an S3 bucket as Zarr arrays, and read by the browser with signed links.
---

Result pages are not kept in PostgreSQL. Each page is a **Zarr v3 array** in an S3 bucket, the `garage` service of
`docker-compose.yml` on a deployment. The database keeps only the page's name, dimension and where it is stored. The
browser fetches the pages straight from the bucket with **signed links**, so result data passes neither through
PostgreSQL nor through Flask.

| Code | Role |
|---|---|
| `yaptide/persistence/result_storage.py` | S3 client, keys, put, read, delete, signed links |
| `yaptide/batch/result_format.py` | Zarr v3 writer and reader for one page (standard library only, numpy and zstandard when present) |
| `PageObjectModel` in `yaptide/persistence/models.py` | Where a page is: key, size, format |
| `page_content`, `store_results` in `yaptide/routes/common_sim_routes.py` | `GET /results` and `POST /results` |
| `nginx.conf`, `/yaptide-results/` | The browser's way to the bucket |
| `yaptide/admin/db_manage.py` | Moving pages stored before the bucket, and back |

## Configuration

A bucket is required: Flask does not start without these settings (`docker-compose.yml` sets them from `.env`).

| Variable | Description |
|---|---|
| `RESULTS_S3_BUCKET` | Bucket name, `yaptide-results` in compose |
| `RESULTS_S3_ENDPOINT` | Where Flask reaches the bucket, `http://garage:3900` in compose |
| `RESULTS_S3_ACCESS_KEY`, `RESULTS_S3_SECRET_KEY` | Keys of the bucket |
| `RESULTS_S3_PUBLIC_ENDPOINT` | Optional: address the browser's links are signed for; default `BACKEND_EXTERNAL_URL` |
| `RESULTS_S3_REGION` | Optional: region the requests are signed for; default `garage` |

On a deployment, Garage creates the bucket and the key on its first start from `RESULTS_S3_ACCESS_KEY`,
`RESULTS_S3_SECRET_KEY` and `GARAGE_RPC_SECRET`, see [Docker Deployment](/for_developers/backend/docker-deployment/#result-storage).
Another S3 server can hold the pages instead, see [External S3](#external-s3).

## External S3

Any S3-compatible server can hold the pages instead of Garage, e.g. Cyfronet's
`https://s3p.cloud.cyfronet.pl`. No code changes: Flask gets other `RESULTS_S3_*` values and the bucket gets a CORS
rule. Flask then writes the pages straight to that server, and the browser fetches them from it with links signed for
its address. Nginx's `/yaptide-results/` route and Garage are no longer used for pages.

1. **Keys and bucket.** Get an access key pair for the server (on Cyfronet: the S3 portal, *Credentials*, team and
   data center; generating a new pair for the same team and data center invalidates the previous one). Create an
   empty bucket, e.g. with Python in the `yaptide_flask` container
   (`docker exec -it -e AK=... -e SK=... yaptide_flask python`):

   ```python
   import os, boto3
   s3 = boto3.client("s3", endpoint_url="https://s3p.cloud.cyfronet.pl", region_name="us-east-1",
                     aws_access_key_id=os.environ["AK"], aws_secret_access_key=os.environ["SK"])
   s3.create_bucket(Bucket="my-yaptide-results")
   ```

2. **CORS.** The browser now reads the bucket from another origin, so the bucket must allow the UI's origin (the
   address the UI is served from, not the backend's). The UI needs the CORS headers also on `404`, which it gets for
   a page without values (no `c/0`); S3 servers that apply CORS rules add them to errors as well (Ceph RGW, as on
   Cyfronet, does).

   ```python
   s3.put_bucket_cors(Bucket="my-yaptide-results", CORSConfiguration={"CORSRules": [{
       "AllowedOrigins": ["https://yaptide.example.org"],
       "AllowedMethods": ["GET", "HEAD"],
       "AllowedHeaders": ["*"],
       "ExposeHeaders": ["Content-Length", "Content-Encoding"],
       "MaxAgeSeconds": 86400,
   }]})
   ```

3. **Flask's settings.** Put the keys into `.env` under their own names and override the `yaptide_flask` service's
   environment in `docker-compose.override.yml`. Keep the `RESULTS_S3_*` lines of `.env`: the `garage` service still
   reads them, and compose does not start without them.

   ```yaml
   services:
     yaptide_flask:
       environment:
         - RESULTS_S3_BUCKET=my-yaptide-results
         - RESULTS_S3_ENDPOINT=https://s3p.cloud.cyfronet.pl
         - RESULTS_S3_PUBLIC_ENDPOINT=https://s3p.cloud.cyfronet.pl
         - RESULTS_S3_REGION=us-east-1
         - RESULTS_S3_ACCESS_KEY=${EXT_S3_ACCESS_KEY}
         - RESULTS_S3_SECRET_KEY=${EXT_S3_SECRET_KEY}
   ```

   `RESULTS_S3_PUBLIC_ENDPOINT` must be set: without it the links are signed for `BACKEND_EXTERNAL_URL`, i.e. for
   nginx and Garage. `RESULTS_S3_REGION` is the region the server expects in signatures (`us-east-1` for Ceph RGW).
   Check with `docker compose config` that only `yaptide_flask` got the new values.

4. **Restart Flask** only: `docker compose up -d --no-deps yaptide_flask`.

To check the bucket before the switch, run `put_page_files`, `get_page_files`, `stored_matches` and
`page_file_urls` of `yaptide.persistence.result_storage` in the container with these settings passed by `-e`, then
`curl -H "Origin: <UI origin>"` the signed links: `zarr.json` answers `200`, a missing `c/0` answers `404`, both with
`Access-Control-Allow-Origin`.

Things to know:

- **Pages already stored stay in Garage.** The database points at their keys, but Flask now signs links to the new
  server, which answers `404` (`NoSuchKey`) for them: older simulations are listed but show no results. Copy their
  objects over (same keys, e.g. with rclone) to keep them, or start with an empty bucket for new simulations only.
- **`scripts/backup.sh` backs up Garage**, not the external bucket: it reaches the results bucket inside the
  `yaptide_garage` container's network. Back the external bucket up on the server's side.
- **Garage keeps running**, unused, and needs its keys in `.env`.
- **Rollback:** remove the `yaptide_flask` block from the override and run `docker compose up -d --no-deps
  yaptide_flask`; pages stored meanwhile stay only in the external bucket.

### Cyfronet Object Storage

PLGrid users can keep the pages in [Cyfronet's object storage](https://guide.s3p.cloud.cyfronet.pl/quickstart_en.html)
(Ceph), tested with the settings above:

| | |
|---|---|
| Endpoint | `https://s3p.cloud.cyfronet.pl` (DC-Podole, where new allocations go) |
| Region | `us-east-1` |
| Keys | generated at [storage-panel.cloud.cyfronet.pl](https://storage-panel.cloud.cyfronet.pl), *Credentials*, per group and data center |
| Bucket name | names are global: prefix it with the group, e.g. `plggxyz-yaptide` |

Plan for these before relying on it:

- **Grant.** The group needs an active PLGrid grant with resources in the "ACK Cyfronet Object Storage" service.
  When the allocation ends, writes stop at once (Flask can no longer store results) and the data is deleted 30 days
  later, unless a follow-up grant starts in time.
- **Keys belong to a person.** A key is tied to one user in one group (`plgs3p-<group>-<user>`), and access ends with
  that user's affiliation or group membership. Every member of the group has the same access to all of the group's
  buckets.
- **Object counts.** Cyfronet recommends at most 50 000 objects per bucket and advises against creating many objects
  under 1 MB (5 million objects per group). Each page is 2 objects per revision, most of them small (a simulation with
  a few estimators is tens of objects), so agree the expected volume with the administrators for a busy deployment.

## Storage Layout

```
simulations/<simulation id>/<estimator file name>/<page number>/<revision>/zarr.json
simulations/<simulation id>/<estimator file name>/<page number>/<revision>/c/0
```

- `zarr.json` — the array's metadata. Its `attributes.yaptide_page` holds the page as the JSON pages had it (name,
  unit, axes, metadata), without the values.
- `c/0` — one shard holding every chunk of the values, as float32 in the order pymchelper keeps them (flat). A
  page of dimension 0 has one value; a page without values has no shard.

Chunks hold 65 536 values (256 KiB) and are compressed with zstd (level 1). Where zstandard is missing the writer
falls back to gzip (level 1), which any Zarr reader also opens. Chunks of zeros only are left out of the shard (its
index marks them empty), so sparse results take little space. Any Zarr v3 reader opens a page; the UI reads them as
described in [Results Loading](/for_developers/frontend/results-loading/).

### Revisions

Every time a page is stored, it gets a new **revision**, a random 16-hex-digit name, so its objects go under a new
prefix. The database points the page at the new prefix only once all its objects are in the bucket, in the same
commit as the estimators. A reader therefore always gets either the old page or the new one, never a page half
written, and the old prefix is removed only after the commit.

## Writing Results

The merge of a direct simulation and the collect job of a batch simulation send the merged results, values
included, to `POST /results`. For each page, `store_results`:

1. waits for other results of the same simulation being stored (a PostgreSQL advisory lock), so two requests do not
   both create the estimators;
2. converts the page to Zarr (`result_format.page_files`) and puts its objects under a new revision; each upload
   carries its `Content-MD5`, so the bucket refuses a body that arrived changed;
3. points the page's `PageObject` row at the new prefix and empties `Page.compressed_data`;
4. commits the estimators and pages together, then removes the prefixes of the pages they replaced.

If the bucket fails on any page, nothing of these results is kept: the transaction is rolled back, the objects
already put are removed, and the request answers `500`. The simulation stays in its state.

## Reading Results

`GET /results` answers each stored page with its `page_number`, `name`, `dimensions`, `format` (`zarr-v3`), and
a signed link for each object in `files` (`url` is the link of `zarr.json`). See the
[Results API](/for_developers/api-reference/results/).

- **Links last 15 minutes** (`URL_SECONDS`). The UI fetches a page right after asking for it; a link that leaks stops
  working soon after, and a client that needs a page later asks `/results` again.
- **Links are signed for `BACKEND_EXTERNAL_URL`** (or `RESULTS_S3_PUBLIC_ENDPOINT`), at the path
  `/<bucket>/<key>`. Nginx passes `/yaptide-results/` to Garage with the `Host` header and the path unchanged, since
  the signature covers both. That route allows only `GET` (and `HEAD`), answers a browser's preflight (`OPTIONS`) itself, and adds the CORS
  headers.
- **The bucket allows no anonymous access.** Garage publishes no port; only Flask, inside the compose network,
  holds the keys. A request through nginx without a valid signature, or with another method, is refused (`403`).

A page stored before the bucket and not moved there yet still has its data in `Page.compressed_data` and goes to the
UI as the page itself, as before.

## Deleting

Deleting a simulation (`DELETE /user/simulations`) removes only its rows from the database. The database records the
simulation in `"DeletedSimulation"` and sends the engine a `DELETED` event, and the engine's `StorageCleaner` removes every object under `simulations/<id>/` and the
simulation's task archives, listed and deleted 500 keys per request with a patient client (2 minutes per request,
5 attempts), after checking that the simulation is gone from the database
([Engine](/for_developers/backend/engine/#storage-cleanup)). This holds for simulations of every platform. The row in
`"DeletedSimulation"` is cleared only after a successful removal, so a failed one, one where the cleaner kept the
objects because the id may come again (SQLite after the newest simulation was deleted, a database restored from an
older backup), or a delete while the engine is down, is removed later (the next sweep, or within the hour). `db_manage remove-simulation` removes the objects itself.

## Pages Stored Before the Bucket

Pages stored before this storage keep their gzip-compressed JSON in `Page.compressed_data`. Three `db_manage`
commands, run in the `yaptide_flask` container, move them; all take `--dry-run` and `--batch-size`:

```bash
docker exec yaptide_flask python -m yaptide.admin.db_manage copy-pages-to-storage
docker exec yaptide_flask python -m yaptide.admin.db_manage clear-pages-in-postgres --dry-run
docker exec yaptide_flask python -m yaptide.admin.db_manage clear-pages-in-postgres
```

1. **Back up first**: `scripts/backup.sh`, or at least a `pg_dump --format=custom`.
2. **`copy-pages-to-storage`** converts each page of a finished simulation (completed, failed or canceled) to Zarr,
   as new pages are stored, uploads it and checks every object in the bucket (size and MD5). It only reads the
   database: the pages are still served from it. The revision of a copy is taken from the page's id and its Zarr
   objects, so a repeated run finds the copies already made and uploads only what is missing, also after
   `move-pages-to-postgres`; it can be stopped and repeated at any time. Pages of running simulations are left to the backend, which may replace them; run again after they end.
3. **`clear-pages-in-postgres --dry-run`** lists any page without a matching copy.
4. **`clear-pages-in-postgres`** makes the copies the only ones: for each batch whose every page is verified in the
   bucket, in one transaction, it empties `compressed_data` and adds the `PageObject` row. A page the backend
   stored again meanwhile is left alone. From then on the pages are read from the bucket.

**Back:** `move-pages-to-postgres` reads every page kept in the bucket, converts it back to JSON (the values keep
float32 precision) and writes it into `Page.compressed_data`, removing its `PageObject` row; the objects stay in the
bucket. Run it before downgrading below migration `9e2b41c7d5a3`, which refuses while `PageObject` has rows, since
they are the only record of those pages.

## Backups

`scripts/backup.sh`, run on the host from the backend's repository directory, sends a `pg_dump` (custom format) and a
mirror of the result pages to a second S3 server. It reads `.env`:

| Variable | |
|---|---|
| `BACKUP_S3_ENDPOINT` | address of the backup S3 server, e.g. `https://s3.example.org` |
| `BACKUP_S3_BUCKET` | bucket for the backups, created beforehand |
| `BACKUP_S3_ACCESS_KEY`, `BACKUP_S3_SECRET_KEY` | keys allowed to list, read, write and delete in it |
| `BACKUP_S3_REGION` | only if the server wants one |

In the backup bucket: `postgres/daily/DATE.dump` (kept 14 days), `postgres/weekly/DATE.dump` (Sundays, kept 8 weeks),
`results/` (the pages, mirrored at every run) and `replaced/DATE/` (pages removed or replaced in Garage since the run
before, kept 14 days). It needs only Docker (rclone runs from the pinned `rclone/rclone` image). `.env` itself is not
backed up: keep a copy elsewhere, a restored Garage needs the same keys. Nightly, e.g.:

```
30 2 * * * cd /path/to/yaptide && scripts/backup.sh >> /var/log/yaptide-backup.log 2>&1
```

Restore (also on a new server, after `docker compose up -d postgresql garage`):

```
docker compose stop nginx yaptide_flask yaptide_simulation_worker yaptide_helper_worker
scripts/backup.sh restore 2026-10-17     # pg_restore of that dump, then the missing pages copied back into Garage
docker compose up -d
```

The restore asks for the database name, and first saves the database it replaces to `postgres/before-restore/`
(kept), to undo it with `pg_restore --clean`. The nightly run stops, before removing any backup, when the dump fails
or when the bucket has less than half of the pages mirrored (a lost Garage).
