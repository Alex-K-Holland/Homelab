# Homelab Shutdown & Restart Runbook
## December 2026 → ~May 2027 (about 5 months offline)

This runbook covers taking the whole homelab offline cleanly (OPNsense, Ruckus R710, TrueNAS, Proxmox `lab-node` with the data warehouse CTs) and bringing it back up in about 5 months. While the lab is down, Google Photos/Drive takes over from Nextcloud.

It is self-contained: where it disagrees with older pages in `docs/`, this file reflects the state on 2026-12-06.

**State going into shutdown (2026-12-06)**
| Component | State |
|---|---|
| OPNsense | Operational, routing + DHCP for VLAN 20 (`192.168.1.1`) |
| Ruckus R710 (Unleashed) | **Operational**, behind OPNsense via PoE injector on GS308E Port 7 |
| Mullvad WireGuard on OPNsense | **Not set up**. Still the next milestone when the lab comes back |
| TrueNAS SCALE | `ssd-pool` (RAIDZ2) + `hdd-pool` (RAIDZ1), both ZFS-encrypted; Nextcloud, Jellyfin, Tailscale apps |
| Proxmox `lab-node` | Single node. CT 210 `dw-postgres` (PG 17, `dw`) and CT 220 `dw-etl` **powered off** 2026-12-06; both have `onboot=1`. Nightly timer `dw-etl-daily.timer` **disabled** |
| Data warehouse site | Live at `floods.alexkholland.dev` (S3 + CloudFront, ~$0/mo); **stays up while the lab is off**, serving the final export `20261206T202107Z-e73` with a "pipeline paused" notice |
| Exporter IAM key (`svc/dw-etl-exporter`) | **Inactive** (not deleted) since 2026-12-06 |
| healthchecks.io check "floods" | **Paused** |

**Key principle:** the website and repo are portfolio pieces during the job search, so they stay live. Everything that *runs* (pipeline, monitoring, exporter credentials, auto-uploads) gets paused on purpose, so nothing alerts, fails quietly or fires on its own when power comes back.

---

## Phase 1: Before shutdown (do these in the week before)

### 1.1 Protect the data (most important part)
The NAS is currently the only copy of the photos and the warehouse backups. A failed drive in storage, or a lost encryption key, could lose that data for good.

- [x] **Encryption recovery keys off the NAS** (open since July). Put `dataset_ssd-pool_keys.json` and the `hdd-pool` key in your password manager **and** on a USB stick kept apart from the NAS. Open each copy to confirm it's readable.
- [x] **TrueNAS config backup:** System → General Settings → Manage Configuration → **Download File**, with **"Export Password Secret Seed"** checked. Store it with the keys. (If the USB boot SSD dies in storage, this file plus the keys is how you rebuild.)
- [ ] **Offline copy of Nextcloud photos** (`ssd-pool/apps/nextcloud-data`, ~26 GiB+) on an external drive. These are the files you can't get back.
- [x] **Run a final scrub** on both pools and confirm 0 errors before powering down.
- [x] **Final data warehouse backups** (done 2026-12-06, after the last pipeline run, ETL run 73 / export `e73`):
  - [x] Final `pg_dump` on CT 210, written to **`/mnt/backups/final/dw-shutdown-2026-12-06.dump`** (513,571,820 bytes, PG 17.12, custom format). It sits in `final/` and its name doesn't match `dw_*.dump`, so the nightly cron's 14-day prune can't delete it (see Phase 4, step 8).
  - [x] Copied off the NAS with `scp` to the workstation, `~/homelab-final-backups/`. sha256 matches on both ends (checksum file next to it), and `pg_restore --list` reads the copy.
  - [x] Manual **vzdump** ("Backup now") of CT 210 and CT 220 to `truenas-dw`, plus `pve-host-config.tgz`. Both archives and the tar are in `~/homelab-final-backups/` too, sha256-verified.
  - [ ] Optional: copy `~/homelab-final-backups/` to the external drive as well. Nothing else should write to that drive: it holds the only offline photo copy. Don't format or re-encrypt it.
- [ ] **Other config exports** (store with the TrueNAS config):
  - [ ] OPNsense: System → Configuration → Backups → **Download configuration** (encrypt it; it contains secrets).
  - [ ] Ruckus Unleashed: Admin & Services → Administration → **Backup** the config.
  - [x] Proxmox host: `tar czf pve-host-config.tgz /etc/pve /etc/network/interfaces /etc/apt/sources.list.d`, copied off (2026-12-06).
  - [ ] GS308E: write down the VLAN/port map (Phase 3) even if you also save a config file. Check it against the switch's actual settings while doing this; older pages in `docs/` disagree on whether the LAN is VLAN-tagged.

### 1.2 Data warehouse pipeline: pause it cleanly
Done 2026-12-06, in this order. Disabling the timer came first, before the last code and database changes, so no 03:30 UTC run could start halfway through them.

- [x] **Disabled the nightly timer on CT 220** so it doesn't fire a catch-up run when the CT boots in May:
  ```bash
  systemctl disable --now dw-etl-daily.timer
  systemctl list-timers --all | grep dw-etl     # no output = gone
  ```
- [x] **Year-rollover fix** (data-warehouse repo, PR #17, migration V009): headline periods are by decade (`1986-89`, `1990s` … `2020s`), and the open period is "the decade of the latest loss year", read from the data. A 2027 loss lands in the 2020s and the labels move on their own; no code change is needed at the new year.
- [x] **Last pipeline run by hand** (`systemctl start dw-etl-daily.service`, then `dw-etl transform --force` and the export): export `20261206T202107Z-e73` is live.
- [x] **Paused the healthchecks.io check "floods"**, *after* the last manual run (any ping un-pauses a paused check). Otherwise the dead-man's switch alerts every day for 5 months.
- [x] **Deactivated the exporter IAM key** (`svc/dw-etl-exporter`). No exports will run, and the key sits in `/etc/dw-etl.env` and inside the vzdump backups. It is **not** deleted. Deactivating it **replaces the 2027-03-02 rotation**: a fresh key is created at restart (Phase 5.2). The key is not managed in Terraform (`infra/aws/` creates the user, not the key), so there is no state drift.
  ```bash
  aws iam list-access-keys --user-name dw-etl-exporter --profile alex-ro
  aws iam update-access-key --user-name dw-etl-exporter \
    --access-key-id <key id> --status Inactive --profile alex
  ```
- [x] **Site notice**, deployed with `web/scripts/deploy.sh` after a `--dry-run` (PR #18): *"Data as of Dec 6, 2026 (FEMA claims through mid-Nov 2026). Pipeline paused until spring 2027."* It's one constant, `SITE_NOTICE` in `web/src/lib/site.ts`.
- [x] Repo `README.md` status line matches. No open issues in either repo.

### 1.3 Cloud, domain & accounts that keep running while you're away
- [ ] **AWS:** the $20 spend limit and alerts stay on. Check the account's plan/credit status so the project account won't lapse or close during the 5 months.
- [ ] **ACM cert:** renews automatically through DNS. **Don't touch the ACM validation CNAME** at Cloudflare.
- [ ] **Domain (`alexkholland.dev`, Namecheap):** check the expiry date and turn on auto-renew. The Cloudflare transfer opens around **2027-01-29** and can be done remotely if you want.
- [ ] **GitHub:** do the two open items now (they're quick): "Keep my email private" + "Block command line pushes that expose my email". Confirm the MIT license.
- [ ] **Tailscale:** in the admin console, **disable key expiry** for `truenas-scale` (and `lab-node` if it's on the tailnet). The default 180-day expiry would otherwise run out while it's in storage, and a headless node is a pain to re-auth.
- [ ] **Tailscale Mullvad add-on:** it keeps working on phone/desktop/laptop without the homelab. Decide whether to keep it for 5 months or cancel and re-buy later. *Don't* buy the standalone Mullvad account for OPNsense yet.

### 1.4 Switch your devices over to Google
- [ ] **Phone:** turn off Nextcloud auto-upload (otherwise it fails quietly and queues), then turn on Google Photos backup. Write down the date you switched; it's the cutoff for the return migration.
- [ ] **Desktop:** remove any `/mnt/nas-media` mount or fstab entry so boot doesn't hang waiting for the NAS.
- [ ] Remove Nextcloud / Jellyfin bookmarks from other people's devices if anyone else used them.

### 1.5 House network handoff (your housemates still need internet)
Right now the house Wi-Fi is the R710 **behind** OPNsense. If you pull OPNsense and the AP, everyone loses Wi-Fi.
- [ ] **Re-enable the Verizon gateway's Wi-Fi radios.**
- [ ] Give the Verizon Wi-Fi the **same SSID, password and security type** as the R710, so housemates' devices reconnect on their own.
- [ ] Tell housemates (and the subletter) beforehand. Check whether anyone has a device wired into the GS308E/JGS524 that needs to go straight into the Verizon gateway.
- [ ] Test from a phone after the switch: internet works, and `curl ipinfo.io` shows the expected network.

---

## Phase 2: Shutdown day (in this order)

Order: **compute before storage, storage before network.** (No UPS-triggered shutdown is configured; NUT is still a Phase 5.4 item, so all of this is manual.)

1. [x] **Data warehouse CTs** (2026-12-06, only after the vzdump was confirmed done): timer confirmed disabled, then `poweroff` over SSH, **CT 220 first, then CT 210**, so nothing writes to Postgres while it stops. Proxmox shows both `stopped`.
   ```bash
   ssh root@<dw-etl IP> poweroff       # CT 220
   ssh root@<dw-postgres IP> poweroff  # CT 210
   ```
2. [ ] **Proxmox:** shut down `lab-node` (the only node) from the UI, or `poweroff` on its console.
3. [ ] **TrueNAS:** stop the apps (Jellyfin, Nextcloud, Tailscale), then **System → Shut Down**. Don't export or disconnect the pools; a normal shutdown is right.
4. [ ] **Hand the network over:** confirm the Verizon Wi-Fi is up (Phase 1.5), then power off the R710 (unplug the PoE injector).
5. [ ] **OPNsense:** Power → Power Off from the GUI (don't pull the plug).
6. [ ] **Switches:** unplug the GS308E and JGS524.
7. [ ] **UPS:** let it **fully charge** first (it charges while plugged in, even with no load), then turn it off and unplug it.

---

## Phase 3: Packing & storage

- [ ] **Photograph all cabling** before unplugging anything, then **label both ends** of every cable.
- [ ] **GS308E port map** (tape a copy to the switch; check it against the switch first, see Phase 1.1):
  | Port | Connection | VLAN |
  |---|---|---|
  | 1 | Verizon uplink | 10 (WAN) |
  | 2 | OPNsense trunk | 1, 10, 20 |
  | 3–8 | LAN access (untagged) | 20 |
  | 5 | Desktop PC | 20 |
  | 7 | PoE injector → R710 | 20 |
- [ ] **Label the NAS boot SSD cable: "FRONT-PANEL USB HEADER ONLY."** If it goes in a rear USB port, the N100M won't see it at POST (the UEFI/CSM bug). This is the most likely "why won't it boot" moment in May.
- [ ] **NAS drives:** leave them in the chassis but make sure they're secure. If you remove any, label bay positions. Keep the chassis upright and padded, and don't move it until it has been powered off for a few minutes.
- [ ] Keep the USB-to-SATA adapter and the M.2 ASM1166 expander with the NAS.
- [ ] **Storage spot:** dry, temperature-stable, off the floor. Avoid unheated garages and attics. Humidity and condensation are what damage stored drives.
- [ ] **UPS battery:** sealed lead-acid batteries self-discharge in storage. If someone can plug the UPS in for a day about halfway through, that helps. Otherwise expect it may need a new battery in May.
- [ ] Put the off-NAS backup drive and the key USB **somewhere other than** the NAS box.

---

## While you're away (calendar)

| Date | Item | Needs the lab? |
|---|---|---|
| ~2027-01-29 | Domain transfer to Cloudflare becomes possible (optional) | No |
| 2027-03-02 | Exporter key rotation: **already covered**; the key is inactive and gets replaced at restart | No |
| Ongoing | AWS spend alerts, domain auto-renew, ACM auto-renew | No |
| Ongoing | Google Photos is the photo backup | No |
| Ongoing | The site keeps serving export `e73` with the paused notice; nothing to do | No |

---

## Phase 4: Coming back (bring-up order)

If gear was stored somewhere cold, **let it reach room temperature for a few hours** before powering on.

1. [ ] **UPS:** plug in, charge, run a **self-test**. Replace the battery if it fails or runtime looks short.
2. [ ] **Switches:** reconnect using the port map, then power on.
3. [ ] **OPNsense:** power on and confirm WAN up, DHCP serving VLAN 20, gateway `192.168.1.1`.
4. [ ] **R710:** reconnect the PoE injector, confirm the SSID broadcasts and clients get `192.168.1.x` leases from OPNsense.
5. [ ] **Turn the Verizon Wi-Fi off again** once the R710 is confirmed working (tell housemates first).
6. [ ] **TrueNAS:** boot SSD on the **front USB header**. Then check:
   - [ ] Both pools ONLINE and unlocked (if not, unlock with the saved keys).
   - [ ] **Run a scrub on both pools** before trusting them. Check SMART on all 8 drives.
   - [ ] Start apps: Tailscale → Nextcloud → Jellyfin. Confirm Nextcloud at `http://<tailscale-ip>:30027`.
7. [ ] **Proxmox:** power on `lab-node` **only after TrueNAS is up**. Confirm the static IP on `vmbr0` and that the NFS storage to TrueNAS is reachable.
8. [ ] **CT 210 and CT 220 start by themselves** (`onboot=1`). Check them right away:
   - [ ] `/mnt/backups` on CT 210 is mounted (`findmnt /mnt/backups`). If TrueNAS wasn't up when CT 210 booted, the mount is missing and the 06:00 UTC `pg_dump` would write into the container's own disk; remount (or restart the CT) before then.
   - [ ] **The pg_dump cron's prune:** CT 210 runs `pg_dump … -f /mnt/backups/dw_<date>.dump && find /mnt/backups -name "dw_*.dump" -mtime +14 -delete` at 06:00 UTC. On its first run after boot it deletes **every** December `dw_*.dump` (all are older than 14 days). That is expected. The final dump survives because it is in `final/` under a name that doesn't match `dw_*.dump`, and the off-NAS copy is in `~/homelab-final-backups/`. Leave `final/` alone.
   - [ ] On CT 220: `systemctl is-enabled dw-etl-daily.timer` still says `disabled`. Check `psql` connectivity to `dw` from CT 220.

---

## Phase 5: Catching up after bring-up

### 5.1 Updates (5 months' worth, one system at a time)
- [ ] **OPNsense:** a major release will likely have shipped. Back up the config first, then upgrade.
- [ ] **TrueNAS SCALE:** check the release notes and follow the supported upgrade path one release train at a time. Back up the config first. Re-check app health after each step.
- [ ] **Proxmox:** `apt update && apt full-upgrade` on `lab-node` (no-subscription repos), then inside CT 210/220 (including PostgreSQL 17 minor updates).
- [ ] **Tailscale:** re-auth any node whose key expired.

### 5.2 Bring the data warehouse back
Order matters: **new key first, timer last.** If the timer runs before a working key is in place, the export fails every night.

1. [ ] **New exporter key:** create a new access key for `svc/dw-etl-exporter` (`--profile alex`) and write it straight into `/etc/dw-etl.env` on CT 220 (root:etl 0640). Never print it. Leave the old inactive key for now; it's deleted in step 7.
2. [ ] **Pull the 5 months of FEMA changes by hand** (not from the timer), as `etl` on CT 220:
   ```bash
   dw-etl run --dataset declarations --incremental
   dw-etl run --dataset claims --incremental   # snapshot guard (95%) should pass: the data only grows
   dw-etl transform
   ```
   (`systemctl start dw-etl-daily.service` runs the same steps plus the export, and its ping un-pauses "floods"; fine once you're ready for alerts.)
3. [ ] **Export, expecting it to stop for review.** Five months of new provisional data move the open period's numbers (the **2020s, to date**), so the headline guard will likely exit 3. If 2030s losses ever appear, a new period row is a change too.
   ```bash
   dw-etl export --dry-run                      # review the headline diff
   dw-etl export --accept-headline-change       # after review
   ```
   The diff of a blocked export is also in `params.headline_diff` in `meta.etl_runs`.
4. [ ] **Site:** confirm the new `data/<run_id>/` and manifest went out and the site shows fresh numbers. Set `SITE_NOTICE` to `null` in `web/src/lib/site.ts`, update the README and `docs/website.md` status lines (and the headline range if it moved; `og-image.png` carries it too), merge, then `deploy.sh --dry-run` and deploy. Re-pin `tests/test_marts_prod.py` to the new snapshot.
5. [ ] **Re-enable the timer:** `systemctl enable --now dw-etl-daily.timer`, then `systemctl list-timers | grep dw-etl` shows the next 03:30 UTC run.
6. [ ] **Healthchecks:** the first ping un-pauses the check "floods". After the first nightly run, confirm the `hc-ping: start/success sent` journal lines.
7. [ ] **Delete the old, inactive exporter key** once a nightly export has succeeded with the new one. Then there is exactly one key, the active one.
8. [ ] **Backups running again:** the nightly `pg_dump` (Phase 4, step 8), daily ZFS snapshots, and the weekly vzdump (Sun 05:00 host time, pool `dw` → `truenas-dw`, **keep-weekly=4**). The retention counts weeks that have a backup, so the 2026-12-06 archives are pruned after about four weekly runs; the copies in `~/homelab-final-backups/` are the keepers.
9. [ ] Update the data-warehouse `README.md` / `docs/` and the project status report.

### 5.3 Move photos back from Google to Nextcloud
- [ ] Google Takeout (Photos only) covering the switch date → today.
- [ ] Same process as July: drop the `.json` sidecars (EXIF dates were fine last time; spot-check), then run **Czkawka** with the existing albums + `Camera` as reference folders to dedupe.
- [ ] Upload into Nextcloud `Camera` (or new album folders) through the web UI.
- [ ] Turn Nextcloud auto-upload back on, **then** turn off Google Photos backup.

### 5.4 Pick up where you left off
- [ ] **Next milestone: Mullvad WireGuard tunnel on OPNsense** (standalone Mullvad account, one slot on OPNsense, kill-switch rule), then cancel the Tailscale-Mullvad add-on.
- [ ] DNS/WebRTC leak tests (`dnsleaktest.com`, `browserleaks.com/webrtc`). Still outstanding.
- [ ] NUT/UPS config: confirm LCD load %, write `upsmon.conf`, `lab-node` as a secondary. (Not configured yet; until then shutdown is manual, as in Phase 2.)
- [ ] Carry-over backlog: `lab-backups` quota, purpose of the `cloud_data` dataset, SMB mount systemd unit, and the data warehouse backlog (county geometry < 300 KB for mobile `/map`, paginate `events.json`). Data warehouse: `core.dim_date` ends in 2035; extend it before then.
