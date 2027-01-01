# Home Assistant App (Add-on): Proton Drive Backup

This app creates Home Assistant backups on a schedule and keeps copies of
them in your end-to-end encrypted Proton Drive. It is a port of the
[Google Drive Backup app](https://github.com/sabeechen/hassio-google-drive-backup);
the scheduling, retention, and Home Assistant integration are unchanged.

> **This is a third-party application not officially supported by Proton.** It is
> not affiliated with, endorsed by, or operated by Proton AG.

## Getting started

1. Install and start the app.
2. Open the Web UI and click **Sign in**. Open the Proton link it shows in any
   browser and complete sign-in (including 2-factor). The UI flips to **Signed
   in** automatically. See [AUTHENTICATION.md](AUTHENTICATION.md).

Once signed in, backups sync automatically.

## Language

The Web UI and the option names in the Configuration tab follow your Home
Assistant language when it's English, German, Spanish, French, Italian, Dutch,
Polish, Brazilian Portuguese, Czech, Swedish, Ukrainian or Malayalam. For any
other language the Configuration tab is in English, and the Web UI uses your
browser's language if it's one of those, otherwise English. On the extra
server (outside ingress) the Web UI follows your browser's language.

Some text stays in English: the add-on's log, messages from the Proton Drive
CLI, the add-on's Home Assistant notifications and sensor names, and error
messages that include details from the add-on (such as a server's reply).
Backup names are never translated.

## Options

### Core backup options

- `max_backups_in_ha` (default `4`): how many backups to keep in Home Assistant;
  the oldest is deleted first. `0` means never delete from Home Assistant (to
  keep no local copies, use `delete_after_upload` instead). Backups marked
  "keep forever" or ignored don't count toward this limit.
- `max_backups_in_proton_drive` (default `4`): how many backups to keep in
  Proton Drive; the oldest is deleted first. `0` means never delete from
  Proton Drive.
- `days_between_backups` (default `3`): how often to create a new backup. `0` disables automatic backups.
- `backup_name`: template for backup names (e.g. `{type} Backup {year}-{month}-{day}`).
- `backup_time_of_day`: `HH:MM` time of day to create backups. With it set, `days_between_backups` is
  rounded up to whole days (`0.5` means every day).
- `delete_after_upload`: delete a backup from Home Assistant once it reaches Proton Drive.
- `delete_before_new_backup`: purge old backups before creating a new one.
- `ignore_other_backups` / `ignore_upgrade_backups`: ignore backups not created by this app.

### Proton Drive options

- `enable_proton_upload` (default `true`): upload backups to Proton Drive. When
  `false`, the app only manages backups inside Home Assistant.
- `permanently_delete` (default `true`): when the app removes one of its own
  backups from Proton Drive (retention or a manual delete), also delete it
  from Proton Drive's trash. Trashed items keep counting toward your storage
  quota and Proton never empties the trash on its own, so without this old
  backups would silently eat your quota until you empty the trash yourself.
  Set to `false` to keep removed backups recoverable in the trash instead.
  Only the backup's own two files are ever purged this way — anything else the
  app moves to the trash (e.g. leftovers from an interrupted upload) stays
  recoverable there — and when the app can't positively re-identify the file
  in the trash (say, a same-named item is already there) it errs on the side
  of leaving it, so the trash can still grow a little in rare cases.
- `proton_folder_name` (default `Home Assistant Backups`): the folder created
  under the Proton Drive root (see `proton_root`). May be a nested path separated
  by `/` (e.g. `backups/ha` creates `backups` and `ha` inside it); each missing
  level is created as needed. Backups live in the last (leaf) folder. See
  [How backups are stored](#how-backups-are-stored) — this folder is managed by
  the app.
- `proton_root` (default `/my-files`): which part of Proton Drive the backup
  folder lives in. `/my-files` is the signed-in account's own drive;
  `/shared-with-me` stores backups in a folder shared with that account (e.g.
  one owned by a second, personal account that the backup account can write to).
- `proton_cli_path` (default `/usr/bin/proton-drive`): path to the bundled CLI.
- `proton_data_path` (default `/data/proton`): where the CLI session, keyring,
  and temporary transfer files are stored.
- `proton_drive_timeout_seconds` (default `180`): timeout for list/metadata operations.
- `proton_transfer_timeout_seconds` (default `3600`): timeout for uploads/downloads.

### Generational backups

`generational_days`, `generational_weeks`, `generational_months`,
`generational_years` and the related `generational_*` options enable a
grandfather-father-son retention scheme. See
[GENERATIONAL_BACKUP.md](GENERATIONAL_BACKUP.md).

Two things to know when any of these are set:

- `generational_days: 0` is treated as `1` — the newest backup is always kept.
  Any backup that isn't a daily/weekly/monthly/yearly keeper is deleted as soon
  as a newer backup exists, so with `days` at 0/1 yesterday's backup is usually
  the next to go.
- `max_backups_in_ha` / `max_backups_in_proton_drive` still apply. If the
  generational plan wants more slots than the max allows (days + weeks +
  months + years), the oldest keepers are deleted to stay under the max, so
  set the max at least that high.

### Web server / UI

- `ingress`: the UI is served through Home Assistant ingress by default. The
  ingress port only answers Home Assistant's ingress proxy; to call the API
  from scripts, use the extra server with `require_login` and an
  administrator's credentials.
- `expose_extra_server`, `port`, `use_ssl`, `certfile`, `keyfile`,
  `require_login`: optionally expose the UI directly on a port. With
  `require_login`, only Home Assistant administrators can sign in, as with
  ingress, and users limited to local access only from a private address. A
  reverse proxy on your network makes every request look local, and so can
  Docker when it relays a connection itself (for example from an IPv6 client
  when Home Assistant's network has no IPv6). Checking this needs Home
  Assistant itself running, so while it's down nobody can sign in to the
  extra server.
- Scripts calling the extra server's API must use POST for anything that
  changes something; read-only calls (`getstatus`, `getconfig`, `log`,
  `download`, `makeanissue`) also accept GET.
- Behind a reverse proxy, pass the browser's `Host` header through, port
  included (nginx: `proxy_set_header Host $http_host;`; `$host` drops the
  port). This includes a proxy in front of Home Assistant, since ingress
  passes the header on. Over plain HTTP the add-on checks it to tell its own
  page from other sites, and refuses the UI's actions otherwise; the add-on's
  log shows the headers of each request it refuses.
- Without `require_login`, anyone who can reach the port can create, download
  and delete backups and change the add-on's options. That always includes
  every other add-on, even when the port isn't published to your network, and
  a website you visit can do the same by tricking your browser (DNS
  rebinding). Without login the extra server also won't change
  `proton_cli_path` or `proton_data_path`; set those in the add-on's
  Configuration tab. Keep `require_login` on.

## How backups are stored

`proton_folder_name` names the folder backups go in, relative to the Proton Drive
root selected by `proton_root` — `/my-files` (the account's own files) by
default, or `/shared-with-me` when a shared folder is selected. A `/` (or `\`)
nests folders: `backups/ha` means the folder `ha` inside the folder `backups`,
and any level that doesn't exist yet is created. Each path segment is sanitised
individually (leading `-` is stripped, and empty or all-dot segments like `.`
and `..` are dropped); if nothing usable is left, the default
`Home Assistant Backups` is used.

Each backup becomes two files in that folder:

- `<slug>.tar` — the backup archive.
- `<slug>.metadata.json` — a small sidecar describing the backup (name, date,
  type, version, protected/retained flags, note). Proton Drive has no
  file-property API, so this sidecar is how the app tracks backups.

> **Warning: the configured folder is managed by the app — give it a folder of
> its own.** The two files above always come as a pair, so a `.tar` or
> `.metadata.json` sitting directly inside the folder without its partner is
> treated as a leftover from an interrupted upload or delete, and is cleaned up
> (moved to Proton Drive's **trash**, never permanently deleted — even with
> `permanently_delete` on). Point
> `proton_folder_name` at a folder dedicated to these backups, not at one that
> also holds your own files.
>
> What the app never touches:
>
> - **Sub-folders** inside the configured folder — they are ignored entirely,
>   along with everything in them.
> - **Anything outside** the configured folder — including the parent folders it
>   creates along a nested path, and any sibling files or folders next to them.

The Proton Drive CLI cannot stream, so each upload and download is staged
through a temporary file under `proton_data_path` (default `/data/proton/tmp`).
This means a transfer briefly needs free disk space equal to the size of the
backup being uploaded or downloaded, on top of the copy Home Assistant already
keeps. The temporary file is removed as soon as the transfer finishes.

## Security note: your Proton session lives in `/data` and is captured by backups

To stay signed in across restarts, the `proton-drive` CLI keeps its session in a
keyring under `proton_data_path` (default `/data/proton`). Home Assistant
includes every app's `/data` in a **full backup**, so the Proton session is
captured inside the backup archives this app creates — including the copies
it uploads to Proton Drive.

The copy stored in Proton Drive is end-to-end encrypted by Proton, so Proton (or
anyone seeing it at rest there) can't read it. The risk is local: an unencrypted
`.tar` you download, or that sits on your `/backup` share, would contain a
session that can access your Proton Drive.

**If this bothers you:**

1. Set a **`backup_password`**. This encrypts the whole archive, so the embedded
   session can't be read out of it. (Recommended regardless.)
2. Treat any backup `.tar` you download as sensitive, and keep your `/backup`
   share private.
3. After **restoring** a backup (especially onto a new machine), sign in to
   Proton again from the Web UI rather than relying on the restored session, and
   consider revoking old sessions from your Proton Account's security settings.

## When the Proton session expires, backups pause

While `enable_proton_upload` is on (the default) and the app is **not** signed
in to Proton, the destination counts as "not configured" and the app creates
**no new backups at all** — not even local Home Assistant ones. The session
normally survives restarts and upgrades, but it can lapse (you sign out, or
Proton invalidates it).

To warn you, the app (with `notify_for_stale_backups` on, the default) raises
a **prompt, dedicated notification** as soon as it detects this paused state —
"Proton Drive Backup is paused — sign in needed" — with a link to re-sign in. It
clears automatically once you're signed back in. The stale-backup sensor and
notification ship **on by default** too, as a longer-horizon safety net. To avoid
being caught out:

1. Leave `notify_for_stale_backups` and `enable_backup_stale_sensor` enabled, and
   optionally add an automation that alerts on `binary_sensor.backups_stale`.
2. Re-sign in from the Web UI's **Sign in** button when alerted (the paused
   notification links straight to it).
3. If you'd rather local backups keep running independently of Proton, either set
   `enable_proton_upload: false` (the app then manages Home Assistant backups
   only), or keep a separate Home Assistant scheduled-backup automation as a
   safety net.

## Limitations vs. the Google Drive app

- Authentication is interactive (a browser-based Proton sign-in) rather than
  OAuth. You start it from the Web UI's **Sign in** button.
- Only `amd64` and `aarch64` are supported (the Proton CLI ships only these).
- Proton Drive storage quota / free space is not surfaced in the UI.
