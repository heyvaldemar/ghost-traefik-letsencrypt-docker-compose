# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

_(no unreleased changes yet)_

## [1.9.47] - 2026-12-29

### Changed

- **`ghost:6.85.1` moved to `ghost:6.85.2`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

## [1.9.46] - 2026-12-25

### Changed

- **`ghost:6.85.0` moved to `ghost:6.85.1`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

## [1.9.45] - 2026-12-22

### Security

- **`mysql:8.4-oracle` was rebuilt upstream**; the pin moved from `sha256:2eefa3710282…` to `sha256:40cbe63f35f4…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.9.44] - 2026-12-19

### Changed

- **`ghost:6.84.2` moved to `ghost:6.85.0`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

## [1.9.43] - 2026-12-18

### Changed

- **`ghost:6.84.1` moved to `ghost:6.84.2`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

### Security

- **`traefik:3.8` was rebuilt upstream**; the pin moved from `sha256:941d9c397e4e…` to `sha256:1701c98c915d…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.9.42] - 2026-12-17

### Changed

- **`ghost:6.84.0` moved to `ghost:6.84.1`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

## [1.9.41] - 2026-12-17

### Security

- **`traefik:3.8` was rebuilt upstream**; the pin moved from `sha256:dfa0119fead6…` to `sha256:941d9c397e4e…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.9.40] - 2026-12-15

### Changed

- **`ghost:6.83.0` moved to `ghost:6.84.0`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

### Security

- **`mysql:8.4-oracle` was rebuilt upstream**; the pin moved from `sha256:32e5836cf953…` to `sha256:2eefa3710282…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.9.39] - 2026-12-11

### Changed

- **`ghost:6.82.0` moved to `ghost:6.83.0`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

### Security

- **`traefik:3.8` was rebuilt upstream**; the pin moved from `sha256:e7db1d52872c…` to `sha256:dfa0119fead6…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.9.38] - 2026-12-10

### Security

- **`ghost:6.82.0` was rebuilt upstream**; the pin moved from `sha256:c4f0b76ce67a…` to `sha256:3a375b8c9d6e…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.9.37] - 2026-12-09

### Changed

- **`ghost:6.81.2` moved to `ghost:6.82.0`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

## [1.9.36] - 2026-12-09

### Security

- **`traefik:3.8` was rebuilt upstream**; the pin moved from `sha256:00c9734983e7…` to `sha256:e7db1d52872c…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.
- **`mysql:8.4-oracle` was rebuilt upstream**; the pin moved from `sha256:dda33f32f0a2…` to `sha256:32e5836cf953…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

### Fixed

- **ShellCheck 0.12.0 no longer fails this template's CI.** The test scripts had `grep -q` at the end of a pipe under `pipefail`. `grep -q` quits at the first match, the producer can then die of SIGPIPE, and the pipeline's exit code becomes a race: a check could fail or pass by timing. They now read the whole stream (`grep PATTERN >/dev/null`), which keeps the same meaning without the race (ShellCheck SC2337). The lint job runs ShellCheck 0.12.0 pinned by digest instead of `:stable`, so a new ShellCheck arrives as a refresh on a branch and not as a red main.

## [1.9.35] - 2026-12-06

### Changed

- **`ghost:6.81.1` moved to `ghost:6.81.2`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

## [1.9.34] - 2026-12-05

### Changed

- **`ghost:6.81.0` moved to `ghost:6.81.1`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

## [1.9.33] - 2026-12-05

### Changed

- **`ghost:6.80.0` moved to `ghost:6.81.0`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

## [1.9.32] - 2026-12-03

### Security

- **`mysql:8.4-oracle` was rebuilt upstream**; the pin moved from `sha256:8c233bad33d5…` to `sha256:dda33f32f0a2…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

### Changed

- **Traefik 3.7 moved to 3.8.** Traefik 3.7 left support on 2026-11-23; 3.8.0 is the supported line. The pin moved from `3.7` to `3.8@sha256:00c9734983e7…` (the multi-arch index digest, checked against Docker Hub). Nothing in this template's Traefik configuration is on the 3.8 migration list: the changes are to the Kubernetes Gateway API and Ingress-NGINX providers, wildcard ACME hosts, BasicAuth passwords over 1024 bytes and path-sanitising edge cases. Deployment Verification runs the stack on it.

## [1.9.31] - 2026-12-02

### Changed

- **`ghost:6.79.0` moved to `ghost:6.80.0`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

## [1.9.30] - 2026-11-25

### Changed

- **`ghost:6.78.0` moved to `ghost:6.79.0`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

## [1.9.29] - 2026-11-25

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:b7b1b31e6440…` to `sha256:8301d6f60957…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.
- **`mysql:8.4-oracle` was rebuilt upstream**; the pin moved from `sha256:a81d043930e5…` to `sha256:8c233bad33d5…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.
- **`ghost:6.78.0` was rebuilt upstream**; the pin moved from `sha256:985ef9f30fb8…` to `sha256:350cc758211f…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.9.28] - 2026-11-18

### Changed

- **`ghost:6.77.0` moved to `ghost:6.78.0`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

## [1.9.27] - 2026-11-14

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:180aa0fae8ca…` to `sha256:b7b1b31e6440…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.9.26] - 2026-11-13

### Changed

- **`ghost:6.76.0` moved to `ghost:6.77.0`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

### Security

- **`ghost:6.76.0` was rebuilt upstream**; the pin moved from `sha256:dab62e61ad76…` to `sha256:37014cd0638a…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.9.25] - 2026-11-11

### Changed

- **`ghost:6.75.0` moved to `ghost:6.76.0`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:f4bb143d1135…` to `sha256:180aa0fae8ca…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

### Fixed

- **An index pushed again over the same build is no longer reported as drift.** The daily pin check compared each pin with the digest the tag's index has now and failed on any difference, so a publisher re-pushing the index over the very same images (a platform added, an attestation rewritten) turned it red for an image nobody rebuilt, and no pin would ever move to turn it green. It now also compares the linux/amd64 build under both digests, the one CI runs and proves: the same build passes with a notice naming both digests, a new build fails as drift exactly as before, and a build that cannot be read still fails.

## [1.9.24] - 2026-11-08

### Security

- **The database password is no longer on any command line.** The backup loop ran `mysqldump -p"…"`, and `ghost-restore-database.sh` handed the password to `docker exec -e MYSQL_PWD=…`. Both put the value in a process's arguments, and every user on the host reads those with `ps`: `/proc/<pid>/cmdline` is world-readable, and the host sees every container's processes. The client overwrites its copy once it has parsed it, but only after it was readable, and the overwrite leaves the password's length on show as a row of `x`. Now the client reads `MYSQL_PWD` from its environment, set inside the container, and the password never leaves the backups container. Verified on the pinned `mysql:8.4-oracle`: it reads the variable (a wrong value is refused with 1045) and prints no warning. CI proves it on every run: one backup is held open by a table lock while every command line on the runner and in the backups container is read, and a sampler reads every command line on the runner for the whole suite. Neither may contain the password, compared through a file so the value is never printed.

## [1.9.23] - 2026-11-06

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:92627e6a99f7…` to `sha256:f4bb143d1135…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.9.22] - 2026-11-06

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:68ae5fe5b64c…` to `sha256:92627e6a99f7…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.9.21] - 2026-11-06

### Changed

- **`ghost:6.74.0` moved to `ghost:6.75.0`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

## [1.9.20] - 2026-11-04

### Changed

- **`ghost:6.73.0` moved to `ghost:6.74.0`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

## [1.9.19] - 2026-11-04

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:e9338a01a433…` to `sha256:68ae5fe5b64c…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.
- **`mysql:8.4-oracle` was rebuilt upstream**; the pin moved from `sha256:a0225d1ea663…` to `sha256:a81d043930e5…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.9.18] - 2026-10-31

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:1336e85aaed2…` to `sha256:e9338a01a433…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.9.17] - 2026-10-28

### Security

- **`mysql:8.4-oracle` was rebuilt upstream**; the pin moved from `sha256:76f0358884cb…` to `sha256:a0225d1ea663…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.
- **`ghost:6.73.0` was rebuilt upstream**; the pin moved from `sha256:b5cf53a4fb7c…` to `sha256:3e62a20e7f17…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.9.16] - 2026-10-28

### Changed

- **`ghost:6.72.0` moved to `ghost:6.73.0`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

## [1.9.15] - 2026-10-27

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:c8a121e4bb13…` to `sha256:1336e85aaed2…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.9.14] - 2026-10-23

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:22a759fb803a…` to `sha256:c8a121e4bb13…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.9.13] - 2026-10-22

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:6d3e069ee484…` to `sha256:22a759fb803a…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.
- **`mysql:8.4-oracle` was rebuilt upstream**; the pin moved from `sha256:0f51e63e537a…` to `sha256:76f0358884cb…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.9.12] - 2026-10-22

### Security

- **`ghost:6.72.0` was rebuilt upstream**; the pin moved from `sha256:22af7ae6ff77…` to `sha256:c0d83a8d4522…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.9.11] - 2026-10-21

### Security

- **`ghost:6.72.0` was rebuilt upstream**; the pin moved from `sha256:eaec76b048eb…` to `sha256:22af7ae6ff77…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.9.10] - 2026-10-20

### Changed

- **`ghost:6.71.0` moved to `ghost:6.72.0`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:0f6150202bc1…` to `sha256:6d3e069ee484…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.9.9] - 2026-10-20

### Security

- **`mysql:8.4-oracle` was rebuilt upstream**; the pin moved from `sha256:24989179f588…` to `sha256:0f51e63e537a…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.9.8] - 2026-10-16

### Changed

- **`ghost:6.70.0` moved to `ghost:6.71.0`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:575fa15b1350…` to `sha256:0f6150202bc1…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.9.7] - 2026-10-14

### Changed

- **`ghost:6.69.0` moved to `ghost:6.70.0`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

## [1.9.6] - 2026-10-13

### Security

- **`mysql:8.4-oracle` was rebuilt upstream**; the pin moved from `sha256:6ea90827b110…` to `sha256:24989179f588…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

### Added

- **CI fails on an anonymous volume.** A `VOLUME` an image declares and no mount covers becomes an anonymous volume: never backed up, and replaced by an empty one on `down`/`up`. The deployment verification now inspects every container it starts and fails on one, unless `.github/anonymous-volumes` lists it with the reason. GLPI's data lived in exactly such a volume from 2026-08-31 to 2026-10-11.

## [1.9.5] - 2026-10-09

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:b588cb566045…` to `sha256:575fa15b1350…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.9.4] - 2026-10-08

### Changed

- **`ghost:6.68.0` moved to `ghost:6.69.0`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

## [1.9.3] - 2026-10-07

### Changed

- **`ghost:6.67.0` moved to `ghost:6.68.0`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:24841fe2de73…` to `sha256:b588cb566045…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.9.2] - 2026-10-06

### Security

- **`ghost:6.67.0` was rebuilt upstream**; the pin moved from `sha256:428ce627d581…` to `sha256:9482099b1c87…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

### Fixed

- **`update.sh` no longer stops without a word when a release adds a variable and no compose file requires one.** The search for `${VAR:?}` came back empty, and under `pipefail` that empty result ended the script with status 1 right after it listed the new variables.
- **`update.sh` stops on a `.env` it cannot read, before the checkout.** It used to fall through: every new required variable read as "not set", or, with none, the tree moved to the new tag and `docker compose up` failed on the permission. Now it names the file, its owner and mode, and changes nothing.

## [1.9.1] - 2026-09-30

### Changed

- **`ghost:6.65.0` moved to `ghost:6.67.0`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

### Security

- **`mysql:8.4-oracle` was rebuilt upstream**; the pin moved from `sha256:0744ee5ef89c…` to `sha256:6ea90827b110…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.9.0] - 2026-09-26

### Added

- **Traefik's timeouts on the HTTPS entry point can be set from `.env`.**
  `TRAEFIK_READ_TIMEOUT`, `TRAEFIK_WRITE_TIMEOUT` and `TRAEFIK_IDLE_TIMEOUT`
  default to Traefik's own values (60s, 0s, 180s), so nothing changes unless
  you set them. Traefik reads its static configuration from one source, here
  the command in the compose file, and an override file can only replace that
  command whole; a variable is the way to tune it and keep taking updates.
  The same change was asked for in the [Keycloak template](https://github.com/heyvaldemar/keycloak-traefik-letsencrypt-docker-compose), and every template in the fleet gets it at once.

## [1.8.10] - 2026-09-25

### Security

- **`ghost:6.65.0` was rebuilt upstream**; the pin moved from `sha256:7797c81d1148…` to `sha256:90592b712b6b…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.8.9] - 2026-09-23

### Fixed

- **The restore scripts had never been run by CI, and could not have been.**
  They carried the database name, user and backup directory as literals, found
  their containers with a name filter that misses them under any `-p` but the
  default. The data restore ran `docker exec -it`, which refuses to start
  without a terminal, and cleared the directory with `rm -rf dir/*`, which
  leaves every dotfile of the newer state in place. Both scripts now take every
  path, name and credential from the running backups container, accept the
  backup file name as an argument, stop the application while they work and
  start it again whatever happens, and CI runs them: a marker written after a
  backup must be gone once that backup is restored, for the database and for
  the application data.

### Changed

- **The freshness check has its own workflow, Pin Freshness.** It ran inside Deployment Verification, whose badge is the one at the top of this README. Across the fleet, nine red runs in ten were a pin one version behind - which the fleet's triage moves within the day - and a reader cannot tell that from a stack that does not boot. The badge now says whether the stack boots. The job itself is unchanged.
- **`ghost:6.64.0` moved to `ghost:6.65.0`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

## [1.8.8] - 2026-09-22

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:1c32e7c36820…` to `sha256:24841fe2de73…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.
- **`mysql:8.4-oracle` was rebuilt upstream**; the pin moved from `sha256:85b9bf2e29cf…` to `sha256:0744ee5ef89c…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.8.7] - 2026-09-21

### Changed

- **The database backup no longer prints an error on every successful run.** `mysqldump` was asking for tablespace information the application user has no privilege to read, printing `Access denied; you need (at least one of) the PROCESS privilege(s)` each time, exiting 0, and writing a complete dump regardless. `--no-tablespaces` removes the request. Measured against the pinned image: both dumps hash identically, 1819 bytes each — the flag removes the error line and changes nothing else. An error in the log of an operation that succeeded is what teaches somebody to skim past the one that matters.

## [1.8.6] - 2026-09-19

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:f86a2cab1b5c…` to `sha256:1c32e7c36820…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.
- **`ghost:6.64.0` was rebuilt upstream**; the pin moved from `sha256:a31d03f1f629…` to `sha256:586821cfebac…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.8.5] - 2026-09-16

### Changed

- **`ghost:6.63.0` moved to `ghost:6.64.0`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

## [1.8.4] - 2026-09-12

### Security

- **`mysql:8.4-oracle` was rebuilt upstream**; the pin moved from `sha256:3466ba4a4828…` to `sha256:85b9bf2e29cf…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.8.3] - 2026-09-11

### Security

- **`ghost:6.63.0` was rebuilt upstream**; the pin moved from `sha256:69dec998a173…` to `sha256:e05bc1169fb2…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.8.2] - 2026-09-10

### Fixed

- **The archive is read back before it is called a backup.** The library
  tarball was renamed into place on tar's exit code alone. That code has never
  been a statement about whether the file it produced opens, and the gap is not
  theoretical: an archive truncated after tar had already exited still carries
  exit status 0, and the old condition promoted it, logged `Data backup OK`, and
  pruned older archives around it. Measured on a bench in the image this sidecar
  actually runs — a good archive passes, a blocked destination is refused by
  either condition, and a truncated one is caught only by the read-back.

  One `tar -tzf` between the write and the rename now decides it. The database
  dump is untouched: it is written as `pg_dump | gzip` under `set -o pipefail`,
  where a failure at either end of the pipe already fails the pipeline and
  nothing is renamed.

  Found by a new rule in [fleet-ops](https://github.com/heyvaldemar/fleet-ops)
  that asserts this property across every repository, written after one loop
  turned out to be missing it. Eighteen were.

## [1.8.1] - 2026-09-09

### Changed

- **`ghost:6.62.0` moved to `ghost:6.63.0`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

### Security

- **`mysql:8.4-oracle` was rebuilt upstream**; the pin moved from `sha256:b3b90af2a655…` to `sha256:3466ba4a4828…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.8.0] - 2026-09-07

### Added

- **`update.sh`: move between release tags on purpose.** It updates to the latest release (a combination this repository's CI has booted and smoke-tested), refuses to cross a major version unattended, refuses to run over local changes, and names any new required variable before anything has moved. `--dry-run` says what would happen.

  finished backup would have, and it is the newest one, which is exactly what
  the restore script and the end-to-end test pick. Every backup is now written
  to `<name>.partial` and renamed only after the dump succeeds, so the real
  name never exists unless the file behind it is complete. Verified by killing
  a dump in flight: before, the restore path selected a file that failed
  `gzip -t`; after, it finds nothing to select.

## [1.6.0] - 2026-09-04

### Added

- **A shutdown grace period for MySQL.** Docker stops a container with
  SIGTERM and ten seconds, then SIGKILL. That default is not always enough:
  PostgreSQL has a checkpoint to write, MariaDB has InnoDB to flush, and Redis
  saves its dataset on the way out. Killed halfway, the next start does crash
  recovery, and a Redis holding another application's file locks leaves them
  behind for a person to clear by hand. Sixty seconds now, overridable per
  service with `<PREFIX>_STOP_GRACE_PERIOD` in `.env`. The backup sidecar is
  deliberately left alone: its failure mode is a truncated dump file, which a
  longer grace period does not fix.

## [1.5.0] - 2026-09-03

### Added

- **Per-image version overrides.** Every pin in the `x-images` block is
  now `${<PREFIX>_IMAGE_TAG:-repo:${<PREFIX>_IMAGE_VERSION:-tag@sha256:digest}}`.
  Set `<PREFIX>_IMAGE_VERSION` in `.env` to run a different version of one
  image while every other pin stays as tested (Compose pulls that tag
  without a digest), or `<PREFIX>_IMAGE_TAG` to replace the whole
  reference as before. A deployment that sets neither is unchanged. The
  freshness job, the Trivy matrix and the fleet digest automation resolve
  the nested default before reading a pin. Needs Docker Compose v2.5 or
  newer (2022): v2.0 to v2.4 leave the inner `${...}` unexpanded and
  `docker compose up` fails with an invalid reference instead of
  deploying something unexpected.

### Changed

- `ghost` 6.61.0 to 6.62.0.

## [1.4.0] - 2026-09-02

### Security

- **Container hardening.** Every service runs with
  `security_opt: no-new-privileges:true` (no privilege escalation via
  setuid binaries even if a process escapes its initial capability
  set). Infrastructure containers (the reverse proxy, databases,
  caches, backups) drop every Linux capability and add back only what
  their entrypoints need (bind :80/:443, chown a data directory, drop to
  the service user). Application containers keep the default capability
  set: upstream images assume it, and a wrong guess there is a boot loop
  in production, not a hardening win. CI boots the stack under these
  settings on every push.

## [1.3.0] - 2026-09-02

### Added

- **Resource limits on every service, as `.env`-overridable defaults.**
  Each service now carries memory and CPU limits plus reservations
  (`<SERVICE>_MEMORY_LIMIT`, `_CPU_LIMIT`, `_MEMORY_RESERVATION`,
  `_CPU_RESERVATION`, defaults listed in `.env.example`). Set any of
  them in `.env` and the override survives every `git pull`. The
  defaults are what CI boots the stack under, so they are known to be
  enough for a fresh install; raise a limit if a service is OOM-killed
  under your real load (`docker inspect` shows `OOMKilled=true`).

## [1.2.1] - 2026-09-02

### Fixed

- `tests/e2e-backup-restore.sh` hardened against what the first CI runs
  across the fleet surfaced: no `grep -q` on a `docker logs` pipe (with
  `pipefail`, grep exiting early failed the whole pipeline on long
  logs); the dump content check scans the whole dump instead of its
  first 80 lines; content and restore are judged on a backup taken
  after the marker exists; containers are resolved through
  `docker compose ps -q` so a `container_name` override cannot break
  the lookup; the fake-old prune file uses `touch -t`, which BusyBox
  accepts.

## [1.2.0] - 2026-09-02

### Fixed

- **A file changing while the data archive is written no longer marks
  the backup as failed.** GNU `tar` exits 1 when a live application
  touched a file mid-read; the archive is complete and usable. The loop
  now treats exit 1 as success (noting it in the log line) and only a
  real `tar` failure (exit 2) produces `FAILED`. CI's archive check now
  reads the file name from the `backup OK` log line instead of racing an
  archive that may still be being written.

### Added

- **`tests/e2e-backup-restore.sh`**: seven end-to-end scenarios against
  the live stack, run by CI on every push and by you locally: the
  required-variable guard fires, a backup is produced, it is a readable
  archive with real dump content (and a readable data `tar.gz` where the
  stack has one), a database outage is reported as `FAILED`, **restore
 replaces database state** (a marker row inserted after the
  baseline backup is gone after restoring it), and pruning removes only
  old files.

## [1.1.0] - 2026-09-02

### Fixed

- **A failed database dump no longer produces a silent, corrupt backup.**
  The old loop piped the dump into `gzip` and only checked `gzip`'s exit
  status, so a dump that failed halfway (database down, wrong password,
  disk full) still left a small `.gz` that looked like a backup. The loop
  now runs with `pipefail`, logs `Database backup OK: <file> (<bytes>
  bytes)` or `Database backup FAILED` per cycle, keeps a failed dump as
  `<file>.failed` for diagnosis, and prunes only its own files. Retention
  set to `0` disables pruning instead of deleting everything.

### Added

- CI now waits for the first backup cycle and proves the produced
  archive is readable and contains a real dump header (plus a readable
  `tar.gz` for the data backup where the stack has one).

## [1.0.0] - 2026-08-31

First semver release. Brings this template to the fleet standard established
in [keycloak-traefik-letsencrypt-docker-compose](https://github.com/heyvaldemar/keycloak-traefik-letsencrypt-docker-compose)
v1.2.0.

### Security

- **Ghost bumped 5.94 → 6.61.0** (major bump; Ghost migrates its database
  forward on first start, back up before pulling). **Traefik bumped
  3.2 → 3.7** (3.2's Docker client cannot talk to Docker Engine 29).
- **All three images pinned by `tag@sha256:digest`** (`mysql:8.4-oracle`
  digest-pinned).
- **Credentials untracked from git.** The tracked `.env` carried
  generated-looking database passwords published on GitHub. Rotate them
  if reused. `.env` is now gitignored; compose fails fast on unset values.

### Changed

- **Image pins live in the compose file as interpolation defaults**
  (`x-images` block); `.env` carries only secrets, hostnames, and
  deliberate overrides. Backup-loop variables escaped (`$$VAR`).
- README rebuilt to the fleet evaluator-first structure.

### Added

- **Deployment Verification workflow**: shellcheck + actionlint; Trivy
  scans of all three pinned images; weekly `check-pin-freshness` (digest
  drift + Ghost and Traefik release lag); deploy-and-test that boots the
  full stack with ephemeral credentials and requires the front page to
  answer 200 through Traefik.

### Fixed

- Shellcheck findings in both restore scripts.

[Unreleased]: https://github.com/heyvaldemar/ghost-traefik-letsencrypt-docker-compose/compare/v1.9.47...HEAD
[1.9.47]: https://github.com/heyvaldemar/ghost-traefik-letsencrypt-docker-compose/compare/v1.9.46...v1.9.47
[1.9.46]: https://github.com/heyvaldemar/ghost-traefik-letsencrypt-docker-compose/compare/v1.9.45...v1.9.46
[1.9.45]: https://github.com/heyvaldemar/ghost-traefik-letsencrypt-docker-compose/compare/v1.9.44...v1.9.45
[1.9.44]: https://github.com/heyvaldemar/ghost-traefik-letsencrypt-docker-compose/compare/v1.9.43...v1.9.44
[1.9.43]: https://github.com/heyvaldemar/ghost-traefik-letsencrypt-docker-compose/compare/v1.9.42...v1.9.43
[1.9.42]: https://github.com/heyvaldemar/ghost-traefik-letsencrypt-docker-compose/compare/v1.9.41...v1.9.42
[1.9.41]: https://github.com/heyvaldemar/ghost-traefik-letsencrypt-docker-compose/compare/v1.9.40...v1.9.41
[1.9.40]: https://github.com/heyvaldemar/ghost-traefik-letsencrypt-docker-compose/compare/v1.9.39...v1.9.40
[1.9.39]: https://github.com/heyvaldemar/ghost-traefik-letsencrypt-docker-compose/compare/v1.9.38...v1.9.39
[1.9.38]: https://github.com/heyvaldemar/ghost-traefik-letsencrypt-docker-compose/compare/v1.9.37...v1.9.38
[1.9.37]: https://github.com/heyvaldemar/ghost-traefik-letsencrypt-docker-compose/compare/v1.9.36...v1.9.37
[1.9.36]: https://github.com/heyvaldemar/ghost-traefik-letsencrypt-docker-compose/compare/v1.9.35...v1.9.36
[1.9.35]: https://github.com/heyvaldemar/ghost-traefik-letsencrypt-docker-compose/compare/v1.9.34...v1.9.35
[1.9.34]: https://github.com/heyvaldemar/ghost-traefik-letsencrypt-docker-compose/compare/v1.9.33...v1.9.34
[1.9.33]: https://github.com/heyvaldemar/ghost-traefik-letsencrypt-docker-compose/compare/v1.9.32...v1.9.33
[1.9.32]: https://github.com/heyvaldemar/ghost-traefik-letsencrypt-docker-compose/compare/v1.9.31...v1.9.32
[1.9.31]: https://github.com/heyvaldemar/ghost-traefik-letsencrypt-docker-compose/compare/v1.9.30...v1.9.31
[1.9.30]: https://github.com/heyvaldemar/ghost-traefik-letsencrypt-docker-compose/compare/v1.9.29...v1.9.30
[1.9.29]: https://github.com/heyvaldemar/ghost-traefik-letsencrypt-docker-compose/compare/v1.9.28...v1.9.29
[1.9.28]: https://github.com/heyvaldemar/ghost-traefik-letsencrypt-docker-compose/compare/v1.9.27...v1.9.28
[1.9.27]: https://github.com/heyvaldemar/ghost-traefik-letsencrypt-docker-compose/compare/v1.9.26...v1.9.27
[1.9.26]: https://github.com/heyvaldemar/ghost-traefik-letsencrypt-docker-compose/compare/v1.9.25...v1.9.26
[1.9.25]: https://github.com/heyvaldemar/ghost-traefik-letsencrypt-docker-compose/compare/v1.9.24...v1.9.25
[1.9.24]: https://github.com/heyvaldemar/ghost-traefik-letsencrypt-docker-compose/compare/v1.9.23...v1.9.24
[1.9.23]: https://github.com/heyvaldemar/ghost-traefik-letsencrypt-docker-compose/compare/v1.9.22...v1.9.23
[1.9.22]: https://github.com/heyvaldemar/ghost-traefik-letsencrypt-docker-compose/compare/v1.9.21...v1.9.22
[1.9.21]: https://github.com/heyvaldemar/ghost-traefik-letsencrypt-docker-compose/compare/v1.9.20...v1.9.21
[1.9.20]: https://github.com/heyvaldemar/ghost-traefik-letsencrypt-docker-compose/compare/v1.9.19...v1.9.20
[1.9.19]: https://github.com/heyvaldemar/ghost-traefik-letsencrypt-docker-compose/compare/v1.9.18...v1.9.19
[1.9.18]: https://github.com/heyvaldemar/ghost-traefik-letsencrypt-docker-compose/compare/v1.9.17...v1.9.18
[1.9.17]: https://github.com/heyvaldemar/ghost-traefik-letsencrypt-docker-compose/compare/v1.9.16...v1.9.17
[1.9.16]: https://github.com/heyvaldemar/ghost-traefik-letsencrypt-docker-compose/compare/v1.9.15...v1.9.16
[1.9.15]: https://github.com/heyvaldemar/ghost-traefik-letsencrypt-docker-compose/compare/v1.9.14...v1.9.15
[1.9.14]: https://github.com/heyvaldemar/ghost-traefik-letsencrypt-docker-compose/compare/v1.9.13...v1.9.14
[1.9.13]: https://github.com/heyvaldemar/ghost-traefik-letsencrypt-docker-compose/compare/v1.9.12...v1.9.13
[1.9.12]: https://github.com/heyvaldemar/ghost-traefik-letsencrypt-docker-compose/compare/v1.9.11...v1.9.12
[1.9.11]: https://github.com/heyvaldemar/ghost-traefik-letsencrypt-docker-compose/compare/v1.9.10...v1.9.11
[1.9.10]: https://github.com/heyvaldemar/ghost-traefik-letsencrypt-docker-compose/compare/v1.9.9...v1.9.10
[1.9.9]: https://github.com/heyvaldemar/ghost-traefik-letsencrypt-docker-compose/compare/v1.9.8...v1.9.9
[1.9.8]: https://github.com/heyvaldemar/ghost-traefik-letsencrypt-docker-compose/compare/v1.9.7...v1.9.8
[1.9.7]: https://github.com/heyvaldemar/ghost-traefik-letsencrypt-docker-compose/compare/v1.9.6...v1.9.7
[1.9.6]: https://github.com/heyvaldemar/ghost-traefik-letsencrypt-docker-compose/compare/v1.9.5...v1.9.6
[1.9.5]: https://github.com/heyvaldemar/ghost-traefik-letsencrypt-docker-compose/compare/v1.9.4...v1.9.5
[1.9.4]: https://github.com/heyvaldemar/ghost-traefik-letsencrypt-docker-compose/compare/v1.9.3...v1.9.4
[1.9.3]: https://github.com/heyvaldemar/ghost-traefik-letsencrypt-docker-compose/compare/v1.9.2...v1.9.3
[1.9.2]: https://github.com/heyvaldemar/ghost-traefik-letsencrypt-docker-compose/compare/v1.9.1...v1.9.2
[1.9.1]: https://github.com/heyvaldemar/ghost-traefik-letsencrypt-docker-compose/compare/v1.9.0...v1.9.1
[1.9.0]: https://github.com/heyvaldemar/ghost-traefik-letsencrypt-docker-compose/compare/v1.8.10...v1.9.0
[1.8.8]: https://github.com/heyvaldemar/ghost-traefik-letsencrypt-docker-compose/compare/v1.8.7...v1.8.8
[1.8.7]: https://github.com/heyvaldemar/ghost-traefik-letsencrypt-docker-compose/compare/v1.8.6...v1.8.7
[1.8.6]: https://github.com/heyvaldemar/ghost-traefik-letsencrypt-docker-compose/compare/v1.8.5...v1.8.6
[1.8.5]: https://github.com/heyvaldemar/ghost-traefik-letsencrypt-docker-compose/compare/v1.8.4...v1.8.5
[1.8.4]: https://github.com/heyvaldemar/ghost-traefik-letsencrypt-docker-compose/compare/v1.8.3...v1.8.4
[1.8.3]: https://github.com/heyvaldemar/ghost-traefik-letsencrypt-docker-compose/compare/v1.8.2...v1.8.3
[1.8.1]: https://github.com/heyvaldemar/ghost-traefik-letsencrypt-docker-compose/compare/v1.8.0...v1.8.1
[1.8.0]: https://github.com/heyvaldemar/ghost-traefik-letsencrypt-docker-compose/compare/v1.7.0...v1.8.0
[1.7.0]: https://github.com/heyvaldemar/ghost-traefik-letsencrypt-docker-compose/compare/v1.6.0...v1.7.0
[1.6.0]: https://github.com/heyvaldemar/ghost-traefik-letsencrypt-docker-compose/compare/v1.5.0...v1.6.0
[1.5.0]: https://github.com/heyvaldemar/ghost-traefik-letsencrypt-docker-compose/compare/v1.4.0...v1.5.0
[1.4.0]: https://github.com/heyvaldemar/ghost-traefik-letsencrypt-docker-compose/compare/v1.3.0...v1.4.0
[1.3.0]: https://github.com/heyvaldemar/ghost-traefik-letsencrypt-docker-compose/compare/v1.2.1...v1.3.0
[1.2.1]: https://github.com/heyvaldemar/ghost-traefik-letsencrypt-docker-compose/compare/v1.2.0...v1.2.1
[1.2.0]: https://github.com/heyvaldemar/ghost-traefik-letsencrypt-docker-compose/compare/v1.1.0...v1.2.0
[1.1.0]: https://github.com/heyvaldemar/ghost-traefik-letsencrypt-docker-compose/compare/v1.0.0...v1.1.0
[1.0.0]: https://github.com/heyvaldemar/ghost-traefik-letsencrypt-docker-compose/releases/tag/v1.0.0
